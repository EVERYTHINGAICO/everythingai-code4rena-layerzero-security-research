# Messaging Channel — Adversarial State Machine Review

## 1. Files Reviewed
- `contracts/protocol/stellar/contracts/endpoint-v2/src/messaging_channel.rs`
- `contracts/protocol/stellar/contracts/endpoint-v2/src/endpoint_v2.rs`
- `contracts/protocol/stellar/contracts/endpoint-v2/src/storage.rs`
- `contracts/protocol/stellar/contracts/endpoint-v2/src/util.rs`

## 2. Core Storage and State Variables
- `EndpointStorage::InboundNonce { receiver, src_eid, sender } -> u64` is the receive-side progression cursor. It is "the max index of the longest gapless sequence" and starts at `0` (`storage.rs:32-39`, `messaging_channel.rs:119-126`).
- `EndpointStorage::PendingInboundNonces { receiver, src_eid, sender } -> Vec<u64>` stores sorted out-of-order nonces waiting for a gap to close (`storage.rs:27-30`, `messaging_channel.rs:128-130`, `:232-264`).
- `EndpointStorage::InboundPayloadHash { receiver, src_eid, sender, nonce } -> BytesN<32>` is the only per-message receive-side payload state (`storage.rs:37-39`, `messaging_channel.rs:133-141`).
- There is no distinct storage key for "DVN verified only", "committed", "cleared", "skipped", "nilified", or "burned". Those states are inferred from `InboundNonce`, `PendingInboundNonces`, and presence/value/absence of `InboundPayloadHash`.
- `EMPTY_PAYLOAD_HASH_BYTES` is forbidden input to `EndpointV2::inbound()` (`messaging_channel.rs:12-13`, `:179`).
- `NIL_PAYLOAD_HASH_BYTES` is the nilification sentinel written by `EndpointV2::nilify()` (`messaging_channel.rs:15-16`, `:59`, `:272-275`).
- `EndpointV2::clear()` reconstructs the clearable payload as `build_payload(guid, message)` and compares `keccak256(payload)` against `InboundPayloadHash` (`endpoint_v2.rs:106-111`, `util.rs:43-57`, `messaging_channel.rs:208-225`).

State encoding

- Unverified / absent: `nonce > InboundNonce`, `InboundPayloadHash` absent.
- Committed but not yet executable: `InboundPayloadHash` present, `nonce > InboundNonce`, `nonce` usually present in `PendingInboundNonces`.
- Committed and executable: `InboundPayloadHash` present and not `NIL_PAYLOAD_HASH_BYTES`, `nonce <= InboundNonce`.
- Nilified: `InboundPayloadHash == NIL_PAYLOAD_HASH_BYTES`; nonce may be pending or already `<= InboundNonce`.
- Terminal no-payload nonce: `nonce <= InboundNonce`, `InboundPayloadHash` absent. This covers skipped, cleared, and burned nonces. Storage alone does not distinguish them.

## 3. Exact Transition Functions
- `EndpointV2::verify()` -> `EndpointV2::inbound()` (`endpoint_v2.rs:87-100`, `messaging_channel.rs:171-195`)
- `EndpointV2::clear()` -> `EndpointV2::clear_payload()` (`endpoint_v2.rs:103-111`, `messaging_channel.rs:208-225`)
- `EndpointV2::skip()` (`messaging_channel.rs:23-34`)
- `EndpointV2::nilify()` (`messaging_channel.rs:36-69`)
- `EndpointV2::burn()` (`messaging_channel.rs:71-102`)
- `EndpointV2::insert_and_drain_pending_nonces()` (`messaging_channel.rs:228-264`)
- Read-side gates that constrain reachability:
  - `EndpointV2::initializable()` (`endpoint_v2.rs:168-172`)
  - `EndpointV2::verifiable()` (`endpoint_v2.rs:174-179`)

## 4. Receive-Side State Machine
1. Off-endpoint verified only
- Not stored in endpoint state.
- Endpoint state begins only when `EndpointV2::verify()` succeeds.

2. `unverified`
- Storage: no `InboundPayloadHash`.
- Reachable from initial state, after `clear_payload()`, after `burn()`, or after `skip()` for the skipped nonce.

3. `committed_pending`
- Entry: `EndpointV2::verify()` or `EndpointV2::nilify()` with `nonce > InboundNonce`.
- Storage:
  - `InboundPayloadHash[nonce] = actual_hash` or `NIL`.
  - `nonce` inserted into `PendingInboundNonces` unless already present.
  - `InboundNonce` advances only if the insert closes the front gap.

4. `committed_executable`
- Entry: `EndpointV2::verify()` when draining makes `nonce <= InboundNonce`, or a later drain closes earlier gaps for a nonce with a real payload hash.
- Storage:
  - `InboundPayloadHash[nonce]` present and not `NIL`.
  - `nonce <= InboundNonce`.

5. `cleared`
- Entry: `EndpointV2::clear()`.
- Storage:
  - `InboundPayloadHash[nonce]` removed.
  - `InboundNonce` unchanged.

6. `skipped`
- Entry: `EndpointV2::skip()`.
- Storage:
  - no `InboundPayloadHash` ever written for that nonce.
  - `InboundNonce` advances through the skipped nonce via `insert_and_drain_pending_nonces()`.

7. `nilified`
- Entry: `EndpointV2::nilify()`.
- Storage:
  - `InboundPayloadHash[nonce] = NIL`.
  - nonce may remain pending or may already be `<= InboundNonce`.
- Exit:
  - `EndpointV2::verify()` can overwrite `NIL` with a real hash.
  - `EndpointV2::burn()` can remove `NIL` permanently once `nonce <= InboundNonce`.

8. `burned`
- Entry: `EndpointV2::burn()`.
- Storage:
  - `InboundPayloadHash[nonce]` removed.
  - `InboundNonce` unchanged.
- Terminal: no later `verify()` or `clear()` path remains for that nonce.

## 5. Adversarial Transition Analysis
`EndpointV2::verify()` -> `EndpointV2::inbound()`

- Trigger: authenticated `receive_lib` only (`endpoint_v2.rs:88-94`).
- Preconditions:
  - `EndpointV2::is_valid_receive_library(...)`
  - `EndpointV2::initializable(...)`
  - `EndpointV2::verifiable(...)`
  - `payload_hash != EMPTY`
- Storage mutations:
  - may call `insert_and_drain_pending_nonces()`
  - writes `InboundPayloadHash[nonce] = payload_hash`
- Repeatability:
  - yes, but only while `InboundPayloadHash[nonce]` still exists (`endpoint_v2.rs:175-179`, `messaging_channel.rs:183-188`)
  - after `clear_payload()` or `burn()`, replay is blocked because `nonce <= InboundNonce` and `InboundPayloadHash` is absent
- Front-run / bypass:
  - no unauthorized caller path
  - no bypass around ordering window: `nonce` must satisfy `origin.nonce > InboundNonce && <= InboundNonce + 256` or already have payload state (`endpoint_v2.rs:175-179`)
- Consistency:
  - monotonic for `InboundNonce`
  - payload hash is mutable before clear/burn; endpoint does not enforce equality on re-verify

`EndpointV2::clear()` -> `EndpointV2::clear_payload()`

- Trigger: `receiver` or its delegate only (`endpoint_v2.rs:106-110`).
- Preconditions:
  - `nonce <= InboundNonce`
  - `keccak256(build_payload(guid, message)) == InboundPayloadHash[nonce]`
- Storage mutations:
  - removes `InboundPayloadHash[nonce]`
- Repeatability:
  - no; second clear fails `PayloadHashNotFound`
- Front-run / bypass:
  - no unauthorized caller path
  - bad `guid` or `message` cannot clear another payload because hash must match exactly
- Consistency:
  - does not change `InboundNonce`
  - cannot reopen a replay window because `verifiable()` and `inbound()` both require an extant payload hash for `nonce <= InboundNonce`

`EndpointV2::skip()`

- Trigger: `receiver` or its delegate only (`messaging_channel.rs:26-33`).
- Preconditions:
  - `nonce == InboundNonce + 1`
- Storage mutations:
  - inserts/drains through `insert_and_drain_pending_nonces()`
  - never writes `InboundPayloadHash`
- Repeatability:
  - no; once advanced, the skipped nonce is no longer `InboundNonce + 1`
- Front-run / bypass:
  - cannot skip arbitrary future nonce; only the next expected nonce
- Consistency:
  - permanently advances ordering without executable payload state for that nonce
  - later `verify()` is impossible for the skipped nonce because `nonce <= InboundNonce` and `InboundPayloadHash` is absent

`EndpointV2::nilify()`

- Trigger: `receiver` or its delegate only (`messaging_channel.rs:39-68`).
- Preconditions:
  - provided `payload_hash` must equal current `InboundPayloadHash`
  - and either `nonce > InboundNonce` or `InboundPayloadHash` already exists
- Storage mutations:
  - may call `insert_and_drain_pending_nonces()`
  - writes `InboundPayloadHash[nonce] = NIL`
- Repeatability:
  - yes; it can rewrite `NIL` to `NIL`, or rewrite an existing real hash to `NIL`
- Front-run / bypass:
  - no unauthorized caller path
  - can be used proactively on an unverified future nonce by passing `payload_hash = None`
- Consistency:
  - does not strand the nonce permanently because later `verify()` is still allowed while the `NIL` payload exists
  - can intentionally advance ordering without a real payload, but only under OApp control

`EndpointV2::burn()`

- Trigger: `receiver` or its delegate only (`messaging_channel.rs:72-101`).
- Preconditions:
  - `InboundPayloadHash[nonce] == payload_hash`
  - `nonce <= InboundNonce`
- Storage mutations:
  - removes `InboundPayloadHash[nonce]`
- Repeatability:
  - no; second burn fails `PayloadHashNotFound`
- Front-run / bypass:
  - no unauthorized caller path
- Consistency:
  - permanently kills that nonce because `verifiable()` and `inbound()` cannot re-open a nonce `<= InboundNonce` without an existing payload hash
  - later nonces stay valid because `InboundNonce` never regresses

`EndpointV2::insert_and_drain_pending_nonces()`

- Trigger: internal only.
- Preconditions:
  - `new_nonce > InboundNonce`
  - `new_nonce <= InboundNonce + 256`
- Storage mutations:
  - inserts into sorted `PendingInboundNonces` if absent
  - drains consecutive front entries
  - sets `InboundNonce` only when a strictly larger gapless prefix is formed
- Repeatability:
  - duplicate insert is a no-op
- Front-run / bypass:
  - no external entrypoint
- Consistency:
  - `InboundNonce` is monotonic
  - `PendingInboundNonces` stays sorted and de-duplicated
  - out-of-order committed hashes can exist safely before they become executable

## 6. Top Concrete Candidate Issues
- No confirmed vulnerability found in this state machine.
- Candidate: replay after `clear_payload()` or `burn()`.
  - Refuted. `EndpointV2::verifiable()` only re-allows `nonce <= InboundNonce` when `InboundPayloadHash` exists, and `EndpointV2::inbound()` has the same condition (`endpoint_v2.rs:175-179`, `messaging_channel.rs:183-188`, `:224-225`).
- Candidate: unauthorized nonce advancement via `skip()`, `nilify()`, or `burn()`.
  - Refuted. All three require `EndpointV2::require_oapp_auth(...)` through their public entrypoints (`messaging_channel.rs:26-27`, `:48`, `:81`).
- Candidate: out-of-order commits can poison later delivery permanently.
  - Refuted. Out-of-order nonces are parked in `PendingInboundNonces`; later gap closure drains them and advances `InboundNonce`. Missing earlier nonces can also be intentionally resolved by OApp-controlled `skip()` or `nilify()` (`messaging_channel.rs:31`, `:57`, `:232-264`).
- Candidate: mismatch between `InboundNonce` and payload availability is inconsistent.
  - Refuted. The design explicitly allows `nonce <= InboundNonce` with no payload hash for skipped, cleared, and burned nonces, and with `NIL` for nilified nonces. The endpoint uses payload-hash presence, not nonce alone, to decide executability and replayability.

## 7. Refuted Concerns
- "Later messages become irreversibly blocked if one earlier message is missing."
  - False. The block is temporary and intentional until the gap is resolved by normal verify, `skip()`, or `nilify()`. The only hard bound is the 256-window, which is a bounded-liveness tradeoff, not a permanent strand.
- "A cleared nonce can be recommitted because `InboundNonce` stays advanced."
  - False. After clear, the stored hash is gone; both `EndpointV2::verifiable()` and `EndpointV2::inbound()` reject recommit for `nonce <= InboundNonce` without an existing payload hash.
- "A burned nonce can be replayed because burn only deletes storage."
  - False. The delete is exactly what closes the last re-verify path for a nonce already `<= InboundNonce`.
- "Skip creates an unsafe hole that lets an attacker inject a later payload."
  - False. Skip is OApp-authorized and only advances the next expected nonce. It does not let an external party write a payload or bypass `receive_lib` authentication.

## 8. Verdict
- No real vulnerability found in `messaging_channel.rs`.
- The receive-side nonce / payload state machine is monotonic, authorization-safe, and internally consistent.
- `InboundNonce` can intentionally advance without an executable payload for a nonce, but only through explicit OApp-controlled transitions (`skip()`, `nilify()`, `burn()` after commitment). That is design, not an unauthorized desynchronization.
- The only mutable pre-execution state is `InboundPayloadHash` for a nonce that still exists in storage. That does not create a replay or blockage issue inside this file.

## 9. Strongest Next Hypothesis If No Issue Is Found
- `EndpointV2::inbound()` permits re-verification of an uncleared nonce with a different `payload_hash` as long as `InboundPayloadHash[nonce]` already exists (`messaging_channel.rs:183-195`).
- Next hypothesis:
  - if any receive library can validly reach `EndpointV2::verify()` twice for the same `(receiver, src_eid, sender, nonce)` with inconsistent payload hashes, the endpoint will overwrite the old hash rather than enforce immutability.
  - That would not be a `messaging_channel.rs` authorization or replay bug by itself; it would be a library-layer or proof-layer invariant failure.
