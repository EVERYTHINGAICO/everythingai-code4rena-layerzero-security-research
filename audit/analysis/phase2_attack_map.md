# Phase 2 Attack Map

## 1. Executive Triage View

After code-level review of all critical paths, the highest-value attack surfaces are:

| Priority | Attack Family | Primary Target | Economic Value | Confidence |
|----------|--------------|----------------|----------------|------------|
| **P0** | Censorship via owner config | message_lib_manager.rs, treasury.rs | High/Medium | High signal |
| **P0** | DVN auth bypass / replay | dvn/auth.rs, multisig.rs | High | High signal |
| **P0** | Nonce lifecycle mismatch | messaging_channel.rs, receive_uln.rs | High/Medium | High signal |
| **P1** | TTL griefing / liveness break | storage macro, ttl_configurable.rs | Medium | Medium signal |
| **P1** | Config merge weakening | uln-302/types.rs, send_uln.rs, receive_uln.rs | Medium | Medium signal |
| **P1** | Fee path manipulation | endpoint_v2.rs (pay_messaging_fees) | Medium/QA | Medium signal |
| **P2** | Codec / buffer parsing | packet_codec_v1.rs, worker_options.rs, buffer_reader.rs | Medium | Lower signal |
| **P2** | Worker ACL edge cases | worker.rs | Low/QA | Low signal |

**Key insight from code**: The contest declares 12 explicit invariants centered on censorship-resistance and immutability. The codebase has sophisticated mechanisms to prevent owner censorship, but the attack surface lies in the *interactions between these mechanisms* — especially library manager timeout logic, treasury fee-path panics, and DVN config-driven blockage.

---

## 2. Invariant-to-Code Map

### INV-1: Endpoint owner should not be able to censor messages

**Modules**: `message_lib_manager.rs`, `endpoint_v2.rs`
**Functions**: `set_default_send_library()`, `set_default_receive_library()`, `register_library()`, `get_send_library()`, `get_receive_library()`, `is_valid_receive_library()`
**Storage**: `DefaultSendLibrary`, `DefaultReceiveLibrary`, `SendLibrary`, `ReceiveLibrary`, `DefaultReceiveLibraryTimeout`, `ReceiveLibraryTimeout`
**Trust boundary**: Endpoint owner vs OApp autonomy

**Adversarial failure modes**:
1. Owner registers a `BlockedMessageLib` and sets it as default → blocks OApps that haven't set custom lib
2. Owner changes default receive lib after messages are in flight → receive side fails `is_valid_receive_library` check
3. Owner sets default receive lib timeout grace_period=0 → instant cutover, no migration window

**Mitigating observations**:
- OApps can always set their own custom send/receive library via `set_send_library()` / `set_receive_library()`
- Grace period timeout mechanism exists for receive library transitions
- `is_valid_receive_library` accepts both current lib AND unexpired timeout lib

**Attack requires examining**: Whether an OApp that has NOT set a custom library is protected against default library changes. Specifically: can an owner change the default after verification but before commit/clear, breaking the in-flight message?

**Failure type**: auth-related + lifecycle-related
**Priority**: **P0 — Must verify**

---

### INV-2: Endpoint is immutable

**Modules**: `common-macros/upgradeable.rs`, `common-macros/lz_contract.rs`, endpoint `#[lz_contract]`
**Functions**: Check if `#[lz_contract]` enables upgrade capability on EndpointV2
**Storage**: N/A

**Adversarial failure modes**:
1. `#[lz_contract]` macro may generate `upgrade()` + `migrate()` methods
2. Need to verify the macro doesn't add upgrade capability to Endpoint

**Evidence needed**: Read macro expansion for `#[lz_contract]` to confirm no upgrade path generated.

**Failure type**: auth-related
**Priority**: P1

---

### INV-3: Only delegate or OApp can set configs for OApp

**Modules**: `endpoint_v2.rs`, `message_lib_manager.rs`
**Functions**: `require_oapp_auth()` (endpoint_v2.rs:225-232), `set_send_library()`, `set_receive_library()`, `set_config()`, `skip()`, `nilify()`, `burn()`, `clear()`
**Storage**: `Delegate`
**Trust boundary**: OApp/delegate vs external callers

**Adversarial failure modes**:
1. `require_oapp_auth` checks `caller == oapp || delegate(oapp) == Some(caller)` then `caller.require_auth()`. If delegate check has TOCTOU issues (delegate changed between check and auth).
2. ULN302 `set_config` receives the call from Endpoint (`Self::endpoint(env).require_auth()` at uln302.rs:46) — Endpoint acts as trusted relay. OApp config changes forwarded without double-checking OApp identity beyond what Endpoint validated.

**Observed fact**: `require_oapp_auth` is clean — checks identity THEN requires auth. No TOCTOU because `require_auth()` is checked on the same `caller` address.

**Failure type**: auth-related
**Priority**: P1 (likely holds, but verify delegate removal timing)

---

### INV-4: ULN is immutable

Same analysis as INV-2. Check `#[lz_contract]` macro parameters on Uln302.

**Observed**: `uln302.rs:22` has `#[lz_contract]` with no `upgradeable(...)` argument. Need to verify macro default behavior.
**Priority**: P1

---

### INV-5: ULN owner should not be able to censor messages through native path

**Modules**: `send_uln.rs`, `receive_uln.rs`, `types.rs`
**Functions**: `set_default_executor_configs()`, `set_default_send_uln_configs()`, `set_default_receive_uln_configs()`, `effective_send_uln_config()`, `effective_receive_uln_config()`, `quote()`, `send()`, `commit_verification()`
**Storage**: `DefaultExecutorConfigs`, `DefaultSendUlnConfigs`, `DefaultReceiveUlnConfigs`
**Trust boundary**: ULN owner vs OApp configs

**Adversarial failure modes**:
1. Owner sets `max_message_size=0` in default executor config → blocks all messages for OApps using default. But `validate_default_config` asserts `max_message_size != 0` (types.rs:184).
2. Owner sets default ULN config with a malicious/nonexistent DVN → DVN call would fail. But OApps can override with their own config.
3. Owner removes default configs entirely → `unwrap_or_panic` in `effective_*` would fail for OApps relying on defaults.
4. Owner sets `confirmations` to `u64::MAX` → DVNs could never meet this threshold.

**Key observation**: OApps using custom configs are protected. OApps relying on defaults are vulnerable to owner changing defaults. The invariant question is whether this constitutes "censorship through native path."

**Failure type**: auth-related + state-related
**Priority**: **P0 — Must verify scope of "native path"**

---

### INV-6: DVN is secured through its multisig

**Modules**: `dvn/auth.rs`, `utils/multisig.rs`
**Functions**: `__check_auth()`, `verify_signatures()`, `verify_n_signatures()`, `recover_signer()`
**Storage**: `Signers`, `Threshold`, `UsedHash`
**Trust boundary**: External callers vs multisig quorum

**Adversarial failure modes**:
1. Signature malleability: secp256k1 signatures have s-value malleability. `secp256k1_recover` may recover a valid signer from a malleable signature. But the ascending-order check (`signer > last`) makes this harder to exploit — the same signer would need to produce two different recovered addresses.
2. Threshold=0 after construction: `init_multisig` sets threshold properly, but `set_threshold` requires multisig auth. Can threshold ever become 0? `set_threshold` asserts `threshold > 0`. But `verify_n_signatures` also asserts `threshold > 0`. Looks protected.
3. Zero signers: `remove_signer` checks `signers.len() >= threshold` after removal. Can't remove below threshold.

**Observed**: Multisig implementation looks solid. Ascending order enforced, no zero threshold possible, signer deduplication via ordering.

**Failure type**: auth-related
**Priority**: P1 (likely holds, verify signature malleability specifics)

---

### INV-7: DVN cannot suffer a replay attack

**Modules**: `dvn/auth.rs`, `dvn/dvn.rs`
**Functions**: `__check_auth()` step 4 (replay protection), `hash_call_data()`
**Storage**: `UsedHash`
**Trust boundary**: Cross-DVN instance replay

**Adversarial failure modes**:
1. Cross-instance replay: `hash_call_data` = `keccak256(vid || expiration || calls.to_xdr())`. The `calls` include the target contract address in the `Call.to` field, which is extracted from `auth_contexts[i].contract`. Since self-calls have `to = env.current_contract_address()`, the hash DOES include the DVN's own address. **This prevents cross-DVN replay.**
2. Same-instance replay: `used_hash` storage prevents same hash reuse. Protected.
3. Expiration bypass: `expiration <= env.ledger().timestamp()` uses `<=`, meaning exactly-at-expiration is rejected. Clean.

**Observed**: Replay protection appears solid because the `Call.to` field embeds the contract address in the hash.

**Failure type**: state-related
**Priority**: P1 (likely holds, but verify XDR encoding of Call includes `to`)

---

### INV-8: Only Admin can execute arbitrary signed payloads through DVN

**Modules**: `dvn/auth.rs`
**Functions**: `__check_auth()` step 2-3, `verify_admin_signature()`
**Storage**: Worker admin list
**Trust boundary**: Admin vs multisig-only callers

**Adversarial failure modes**:
1. `execute_transaction` is guarded by `#[only_auth]` which requires contract self-auth → triggers `__check_auth`. In `__check_auth`, for non-`set_admin` calls, admin Ed25519 signature is required (step 3). So `execute_transaction` requires both admin sig + multisig.
2. But `set_admin` bypasses admin check → can be called with multisig only. This is documented as intentional (INV-9).
3. **What about `set_upgrader`, `set_paused`, `set_signer`, `set_threshold`?** These are all `#[only_auth]` which go through `__check_auth`. They are single self-calls, so they enter the `auth_contexts.len() == 1` branch. They are NOT `set_admin`, so admin sig IS required. Protected.

**Observed**: Admin signature required for all operations except `set_admin`. Consistent with invariant.

**Failure type**: auth-related
**Priority**: P1

---

### INV-9: DVN can set Admin through signed payload without Admin's permission

**Modules**: `dvn/auth.rs`
**Functions**: `__check_auth()` line 48: `if !is_set_admin { verify_admin_signature... }`
**Trust boundary**: Multisig vs admin

**Observed fact**: `is_set_admin` check: `call.func == Symbol::new(&env, "set_admin")`. When true, admin Ed25519 signature is skipped. Only multisig secp256k1 signatures are verified.

**Adversarial failure mode**: Could a non-set_admin function be named in a way that confuses this check? No — `Symbol::new` creates an exact match. The check is `func == Symbol::new(&env, "set_admin")`, which is a string comparison.

**But note**: `set_admin_by_admin` (dvn.rs:85-87) is a DIFFERENT function that allows admin-to-admin promotion without going through `__check_auth`. It calls `worker::set_admin_by_admin` which does `require_admin_auth`. This is a separate path. Worth checking if `set_admin_by_admin` can be abused.

**Failure type**: auth-related
**Priority**: P1

---

### INV-10: Owner should not be able to block user messages

**Modules**: This is a composite invariant spanning Endpoint, ULN, Treasury owners.
**See**: INV-1, INV-5, INV-12

---

### INV-11: Treasury is immutable

Same analysis as INV-2/INV-4.
**Observed**: `treasury.rs:16` has `#[lz_contract]` with no upgradeable arguments.
**Priority**: P1

---

### INV-12: Treasury owner config should not block user messages on native fee path

**Modules**: `treasury/treasury.rs`
**Functions**: `get_fee()`, `set_fee_enabled()`, `set_native_fee_bp()`, `set_zro_fee_lib()`, `calculate_native_fee()`
**Storage**: `FeeEnabled`, `NativeFeeBp`, `ZroFeeLib`
**Trust boundary**: Treasury owner vs message liveness

**Adversarial failure modes on native path** (`pay_in_zro = false`):
1. `fee_enabled = false` → `get_fee()` returns 0. No block.
2. `fee_enabled = true` → `calculate_native_fee()` = `total_native_fee * native_fee_bp / 10000`. `native_fee_bp <= 10000` (validated). Returns non-negative. No panic. No block.
3. **Owner sets `native_fee_bp = 10000` (100%)** → fee equals entire worker fee. Very expensive but doesn't panic.

**Adversarial failure modes on ZRO path** (`pay_in_zro = true`):
1. `zro_fee_lib` not set → `expect_zro_fee_lib_client()` panics. **Blocks ZRO fee path.** But invariant only protects "native token fee path."
2. `zro_fee_lib` set to malicious contract → could return invalid fee. Validated with `assert!(zro_fee >= 0)`.

**Observed**: Native path cannot be blocked by treasury owner. ZRO path CAN be blocked (by unsetting zro_fee_lib), but that's outside the invariant scope. However: if `pay_in_zro=true` and ZRO path panics, the user's transaction reverts — the user can retry with `pay_in_zro=false`. Not a permanent block.

**Failure type**: economic / fee-related
**Priority**: P1 (likely holds for native path; check edge cases)

---

### Derived Invariants — Quick Assessment

| Invariant | Code Location | Status |
|-----------|--------------|--------|
| Outbound nonce monotonically increasing | messaging_channel.rs:154-158 `outbound()` | Likely holds — `nonce + 1`, single writer per path |
| Inbound nonce only advances forward | messaging_channel.rs:253-263 `insert_and_drain_pending_nonces()` | Likely holds — only sets `new_inbound_nonce > inbound_nonce` |
| Pending list never exceeds 256 | messaging_channel.rs:240-243 assert check | **Needs verification**: Does the list grow unbounded if inserts happen without drains? The bound is on the nonce RANGE, not list LENGTH. If nonces arrive out of order within a 256-wide window, the list could have up to 256 entries. Each nonce is inserted once (binary_search dedup). Appears correct. |
| Payload hash match on clear | messaging_channel.rs:219-222 `clear_payload()` | Holds — keccak256 comparison |
| Cleared msg can't be cleared again | messaging_channel.rs:225 `remove_inbound_payload_hash` | Holds — hash removed, next clear would get None != Some |
| Nilified msg can't execute | messaging_channel.rs:59 sets NIL hash | **Needs verification**: clear_payload compares hash. If someone re-verifies at the same nonce (allowed by `inbound()` line 186), the new verification would overwrite the NIL hash. Then clearing would work. Is this correct behavior? It seems intentional — nilify forces re-verification. |
| Burned msg can never be re-verified | messaging_channel.rs:92 `remove_inbound_payload_hash` | **Needs verification**: After burn, `has_inbound_payload_hash` returns false. The `inbound()` check (line 186): `nonce > inbound_nonce || has_inbound_payload_hash`. Burned nonces have `nonce <= inbound_nonce` (asserted at line 89). And hash is removed. So re-verify attempt: `nonce <= inbound_nonce` → first condition false. `has_inbound_payload_hash` → false (removed). → assert fails. **Burn is permanent.** |
| commit_verification is permissionless | receive_uln.rs:43 — no auth call | Confirmed — no `require_auth()` or `#[only_auth]` |
| DVN used_hash prevents replay | dvn/auth.rs:54-57 | Confirmed — set_used_hash before verify_signatures |
| Fee amounts non-negative | Multiple `assert!(fee >= 0)` throughout | Confirmed in endpoint, ULN, treasury |
| Refund always occurs | endpoint_v2.rs:270-272 native refund, 299-301 ZRO refund | **Needs verification**: Refund only if `balance > 0` after distributions. If exact fees sent, no refund. If less sent, assert fails earlier. Appears correct. |
| TTL expiration doesn't permanently break protocol | ttl_configurable.rs, storage macro | **Needs deep verification** — see P1 TTL analysis |

---

## 3. Ranked Hypothesis Set

After code-level analysis, hypotheses are triaged as follows:

### TIER A — High Audit Value (Must Investigate)

**H-A1: Censorship via Library Manager State Transition** (merges VH-12 + new)
- **Bug family**: Censorship / message blocking
- **Files**: `message_lib_manager.rs`, `receive_uln.rs`, `endpoint_v2.rs`
- **Why plausible**: Owner changes default receive library. OApps using defaults lose ability to verify/commit. The grace period mechanism protects transitions, but edge cases exist: (1) grace_period=0 is allowed, (2) default-to-default transitions set timeout based on old_lib, but what if old_lib was never set?
- **Preconditions for real issue**: OApp relies on default library + owner changes default with grace_period=0
- **Kill evidence**: If OApp can always set custom lib atomically, this is mitigated. Check if there's a window between default change and OApp response.
- **Confirm evidence**: Find a state where in-flight messages become permanently undeliverable.

**H-A2: TTL Expiration Cascade** (expands VH-08)
- **Bug family**: TTL / storage griefing
- **Files**: `ttl_configurable.rs`, `common-macros/storage.rs`, `endpoint-v2/storage.rs`
- **Why plausible**: TTL configs are stored in **instance** storage. Instance storage has a single TTL for the whole instance. If the contract instance expires, ALL instance storage (including TtlConfig) becomes inaccessible. Without TtlConfig, `extend_persistent_ttl()` reads `None` and skips extension. Persistent entries then start decaying toward expiration. This creates a cascade: instance expires → persistent extension stops → persistent entries expire.
- **Preconditions for real issue**: Contract instance must be inactive long enough for instance TTL to expire. For Endpoint (high traffic), unlikely. For a low-traffic OApp-specific path, possible.
- **Kill evidence**: If Stellar allows instance restoration before persistent TTL expires, cascade is recoverable.
- **Confirm evidence**: Calculate timeline: instance TTL threshold vs persistent TTL remaining. If gap exists where persistent entries die before instance is restored, cascade is real.

**H-A3: Nonce Skip/Nilify/Burn Lifecycle Interactions** (expands VH-11)
- **Bug family**: Verify/commit/clear lifecycle mismatch
- **Files**: `messaging_channel.rs`
- **Why plausible**: Three separate state-manipulation functions (skip, nilify, burn) interact with the same pending nonce list and payload hash storage. Sequence: verify→nilify→re-verify→clear. Or: verify→skip (can skip be called after verify?). The `skip` function requires `nonce == next_nonce` where `next_nonce = inbound_nonce + 1`. But `verify` may have already inserted that nonce into pending and drained it. So `inbound_nonce` may have advanced past the skip target.
- **Preconditions**: OApp delegate issues skip/nilify during active verification flow
- **Kill evidence**: Trace exact state transitions for skip-after-verify and nilify-after-clear
- **Confirm evidence**: Find a sequence where an OApp can get stuck (nonce advanced past point of recovery)

**H-A4: DVN __check_auth Edge Cases** (merges VH-05, VH-13)
- **Bug family**: Auth bypass / privilege escalation
- **Files**: `dvn/auth.rs`
- **Why plausible**: The upgrade flow (3 auth contexts) validates context[0] by address only (not function name). A malicious upgrader contract could execute arbitrary logic in context[0] while the DVN thinks it's authorizing an upgrade. Also: `set_admin_by_admin` (dvn.rs:85) bypasses `__check_auth` entirely — it uses `require_admin_auth` directly. If an admin can call `set_admin_by_admin` to add a new admin, they can escalate without multisig.
- **Preconditions**: Malicious upgrader registered (requires multisig to set_upgrader), or compromised admin exploits `set_admin_by_admin`
- **Kill evidence**: `set_upgrader` requires `#[only_auth]` (multisig). `set_admin_by_admin` is intentional admin-level delegation.
- **Confirm evidence**: If `set_admin_by_admin` allows an admin to bypass multisig governance for critical operations.

### TIER B — Medium Audit Value (Investigate If Time)

**H-B1: Fee Balance Inflation** (VH-03)
- **Bug family**: Fee-path manipulation
- **Files**: `endpoint_v2.rs:256` (`native_token_client.balance()`)
- **Why plausible**: Direct token transfer to Endpoint inflates detected balance. Excess refunded to next sender's `refund_address`.
- **Assessment**: Low economic impact — attacker loses tokens, next sender gets a bonus refund. Not exploitable for profit. **Likely QA at best.**

**H-B2: Config Merge Correctness** (VH-06)
- **Bug family**: Config merge weakening
- **Files**: `uln-302/types.rs:137-154` (`apply_default_config`)
- **Assessment after code review**: Merge uses explicit boolean flags (`use_default_*`). Validation enforces: if using default, custom must be empty/zero; if not, custom is validated. Final effective config validates `at_least_one_dvn`. **Looks solid.** However: check if OApp can set `use_default_required_dvns=false` with an empty `required_dvns` AND `use_default_optional_dvns=true` with a default that has `optional_dvn_threshold=0`. The merged config would have no required DVNs and threshold=0. `validate_at_least_one_dvn` checks `!required_dvns.is_empty() || optional_dvn_threshold > 0`. With both empty/zero, this WOULD fail. So it's protected. **Likely holds.**

**H-B3: Buffer Reader OOB** (VH-09)
- **Bug family**: Codec / buffer parsing
- **Files**: `utils/buffer_reader.rs:114-121`
- **Assessment**: `read_bytes` asserts `buffer.len() >= end`. Solid bounds checking. `read_bytes_until_end` reads remaining. `read_array` delegates to `read_bytes`. **No OOB possible — panics on short buffer.**

**H-B4: Packet Codec Sender Encoding Asymmetry** (VH-15 refined)
- **Bug family**: Encoding/decoding mismatch
- **Files**: `packet_codec_v1.rs`
- **Assessment**: Encode uses `write_address_payload(&packet.sender)` (extracts 32-byte ContractIdHash from Address). Decode uses `reader.read_bytes_n()` (reads raw 32 bytes into BytesN<32>). Both are 32 bytes. `send_uln.rs:371-375` validates sender is ContractIdHash. **No mismatch.** But worth verifying `write_address_payload` is used consistently (not `write_address` which adds type byte).

### TIER C — Low Value (Deprioritize)

**H-C1: Worker ACL Race** (VH-10) — Soroban is atomic, no concurrent tx races within a single ledger close. **Eliminated.**

**H-C2: commit_verification Double Call** (VH-07) — After first commit, confirmations are cleaned up. Second call would fail `verifiable_internal` because no confirmations exist. **Eliminated.**

**H-C3: Multisig Signer Dedup** (VH-14) — Ascending order enforced via `signer > last`. **Eliminated.**

**H-C4: ZRO Race Condition** (VH-04) — Token lock affects old ZRO tokens already in contract. `recover_token()` can retrieve them. **Low severity, QA at best.**

---

## 4. Top 10 Review Breakpoints

### BP-1: `messaging_channel.rs` — `inbound()` + `insert_and_drain_pending_nonces()`
- **Functions**: `inbound()` (line 171-195), `insert_and_drain_pending_nonces()` (line 232-265)
- **Why it matters**: The core state machine for inbound message ordering. Binary search insertion, drain loop, nonce advancement. Any off-by-one or missing edge case breaks message delivery.
- **Invariants threatened**: Inbound nonce monotonicity, pending list bounds, payload hash integrity
- **Bug family**: Nonce inconsistency, DoS
- **Priority**: Highest — handles 256-nonce window, drain logic, re-verification detection

### BP-2: `dvn/auth.rs` — `__check_auth()` complete flow
- **Functions**: `__check_auth()` (line 20-63), `extract_single_self_call()`, `extract_upgrade_calls()`, `verify_admin_signature()`
- **Why it matters**: Single entry point for ALL DVN authorization. Five sequential validation steps. Failure = full DVN compromise.
- **Invariants threatened**: DVN secured by multisig, no replay, admin-only execution
- **Bug family**: Auth bypass, replay, privilege escalation
- **Priority**: Highest — upgrade context validation, set_admin bypass

### BP-3: `message_lib_manager.rs` — `is_valid_receive_library()` + timeout logic
- **Functions**: `is_valid_receive_library()` (line 269-284), `set_default_receive_library()` (line 53-73), `set_receive_library()` (line 111-147)
- **Why it matters**: Determines whether a receive library can commit verified messages. Timeout mechanism creates state windows. Owner can change defaults affecting in-flight messages.
- **Invariants threatened**: Owner cannot censor, message delivery liveness
- **Bug family**: Censorship, lifecycle mismatch
- **Priority**: Highest — grace period edge cases, default vs custom interaction

### BP-4: `endpoint_v2.rs` — `verify()` → `inbound()` trust chain
- **Functions**: `verify()` (line 88-101), `is_valid_receive_library()`, `initializable()`, `verifiable()`
- **Why it matters**: This is where the ULN302 commits a payload hash to the Endpoint. Three precondition checks: valid library, initializable path, verifiable nonce. If any check is wrong, either fake verifications succeed or valid ones are blocked.
- **Invariants threatened**: Message integrity, nonce ordering
- **Bug family**: Lifecycle mismatch, auth bypass
- **Priority**: High — `initializable()` calls into OApp (`allow_initialize_path`), which is an external call to untrusted code

### BP-5: `receive_uln.rs` — `commit_verification()` + `verifiable_internal()`
- **Functions**: `commit_verification()` (line 43-66), `verifiable_internal()` (line 165-179), `decode_packet_header_with_config()`
- **Why it matters**: Permissionless function that bridges DVN attestations to Endpoint state. Quorum logic: all required DVNs + optional threshold. After commit, confirmations are cleaned up.
- **Invariants threatened**: DVN verification integrity, commit permissionlessness
- **Bug family**: Double commit, quorum bypass
- **Priority**: High — check if confirmation cleanup is atomic with endpoint.verify call

### BP-6: `endpoint_v2.rs` — `pay_messaging_fees()` balance-based detection
- **Functions**: `pay_messaging_fees()` (line 244-305)
- **Why it matters**: Balance-based fee detection is unusual. `native_fee_supplied = balance(this)` before transfers. Leftover tokens from any source become part of the fee pool. ZRO race condition explicitly documented.
- **Invariants threatened**: Fee non-negativity, refund correctness
- **Bug family**: Fee manipulation, token lock
- **Priority**: Medium-High — check what happens if `balance < sum(fees)`

### BP-7: `send_uln.rs` — `prepare_packet_and_options()` sender validation
- **Functions**: `prepare_packet_and_options()` (line 365-381)
- **Why it matters**: Validates sender is a contract address (C-address). If this check can be bypassed, non-contract addresses could enter the protocol.
- **Invariants threatened**: Address format correctness
- **Bug family**: bytes32/address conversion
- **Priority**: Medium — single assertion, but critical for cross-chain correctness

### BP-8: `ttl_configurable.rs` — `extend_persistent_ttl()` + instance TTL dependency
- **Functions**: `extend_persistent_ttl()` (line 93-97), `extend_instance_ttl()` (line 86-90)
- **Why it matters**: Persistent TTL extension depends on instance storage containing TtlConfig. Instance storage has its own TTL. If instance expires → TtlConfig lost → persistent extension stops → cascade failure.
- **Invariants threatened**: TTL doesn't permanently break protocol
- **Bug family**: TTL griefing, liveness break
- **Priority**: Medium — depends on contract activity level

### BP-9: `messaging_channel.rs` — `nilify()` + `burn()` interaction with pending nonces
- **Functions**: `nilify()` (line 39-69), `burn()` (line 71-102)
- **Why it matters**: Both manipulate payload hash state. Nilify calls `insert_and_drain_pending_nonces` for unprocessed nonces. Burn requires `nonce <= inbound_nonce`. Order of nilify/burn operations matters.
- **Invariants threatened**: Nilified requires re-verification, burned is permanent
- **Bug family**: Lifecycle mismatch
- **Priority**: Medium — check nilify-then-burn sequence

### BP-10: `worker_options.rs` — `extract_type_3_options()` parser
- **Functions**: `extract_type_3_options()` (line 67-86), `append_dvn_option()` (line 154-159)
- **Why it matters**: Parses untrusted binary options from OApp. Worker ID dispatch, option size validation, DVN index extraction. Rewind operation (line 77) manipulates buffer position backward.
- **Invariants threatened**: Correct fee quoting, correct DVN assignment
- **Bug family**: Parsing errors, option confusion
- **Priority**: Medium — rewind(3) then read(3 + option_size) could have edge cases

---

## 5. End-to-End Lifecycle Trace

### SEND PHASE

```
OApp → EndpointV2.send(sender, params, refund_address)
```

1. **Auth**: `sender.require_auth()` (endpoint_v2.rs:63)
2. **ZRO check**: `pay_in_zro → has_zro` (endpoint_v2.rs:64)
3. **Library resolution**: `get_send_library(sender, dst_eid)` → OApp custom or default (message_lib_manager.rs:242-250)
   - **IDENTITY ESTABLISHED**: sender is `Address`, receiver is `BytesN<32>`, dst_eid is `u32`
4. **Nonce increment**: `outbound(sender, dst_eid, receiver)` → reads+increments outbound nonce (messaging_channel.rs:154-158)
   - **REPLAY RESISTANCE**: Nonce is per (sender, dst_eid, receiver) path, strictly incrementing
5. **Packet build**: `build_outbound_packet()` → computes GUID = keccak256(nonce, src_eid, sender_payload, dst_eid, receiver) (util.rs:15-32)
6. **Send to library**: `SendLibClient.send(&packet, options, pay_in_zro)` → ULN302 (send_uln.rs:60-118)
   - **Auth**: `Self::endpoint(env).require_auth()` — only Endpoint can call
   - **Sender validation**: `matches!(packet.sender.to_payload(), Some(AddressPayload::ContractIdHash(_)))` — C-address only
   - **Options parsing**: `prepare_packet_and_options()` → `split_worker_options()` splits executor/DVN options
   - **Executor assignment**: `assign_executor()` → calls executor contract, returns fee recipient
   - **DVN assignment**: `assign_dvns()` → calls each DVN in effective config, returns fee recipients
   - **Treasury fee**: `quote_treasury()` → calls treasury.get_fee()
   - **Packet encoding**: `packet_codec_v1::encode_packet()` → full packet bytes
7. **Fee payment**: `pay_messaging_fees()` → distributes native/ZRO fees, refunds excess (endpoint_v2.rs:244-305)
   - **AUTHORIZATION CHANGE**: Fee payment uses balance detection, not explicit amounts
   - **STALE/DUPLICATE RISK**: Direct token transfers to Endpoint inflate balance
8. **Event emission**: `PacketSent` event published

### VERIFY PHASE

```
DVN → ULN302.verify(dvn, packet_header, payload_hash, confirmations)
```

1. **Auth**: `dvn.require_auth()` (receive_uln.rs:24) — DVN itself must authorize (via __check_auth for Abstract Account)
2. **Hash computation**: `header_hash = keccak256(packet_header)` (receive_uln.rs:26)
3. **Storage**: `UlnStorage::set_confirmations(dvn, header_hash, payload_hash, confirmations)` — stores attestation
   - **VERIFICATION STATE STORED**: Per (dvn, header_hash, payload_hash) → confirmation count
4. **Event**: `PayloadVerified` published

**Authorization flow for DVN.verify()**: When DVN calls ULN302.verify(), the DVN must authorize itself. For Abstract Account DVN, this triggers `__check_auth` with the `execute_transaction` call context. The admin + multisig must authorize the execute_transaction call, which dispatches the ULN302.verify() call.

### COMMIT PHASE

```
Anyone → ULN302.commit_verification(packet_header, payload_hash)
```

1. **No auth required** — permissionless function (receive_uln.rs:43)
2. **Decode header**: `decode_packet_header_with_config()` → extracts header, gets effective receive ULN config for receiver
   - **AUTHORIZATION CHANGE**: Config is resolved per-receiver. If receiver's config changed since DVNs verified, quorum may not match.
3. **Quorum check**: `verifiable_internal()` → checks all required DVNs verified + optional threshold met
   - Uses `confirmations(dvn, header_hash, payload_hash) >= uln_config.confirmations`
   - **PENDING NONCE RISK**: If OApp changed receive ULN config between verify and commit, different DVN set expected
4. **Cleanup**: Removes all DVN confirmations for this (header_hash, payload_hash)
5. **Commit to Endpoint**: `LayerZeroEndpointV2Client.verify(receive_lib, origin, receiver, payload_hash)` (receive_uln.rs:60-65)
   - **AUTHORIZATION CHANGE**: ULN302 calls Endpoint.verify with `receive_lib = self`
   - Endpoint checks: `receive_lib.require_auth()` + `is_valid_receive_library(receiver, src_eid, receive_lib)` + `initializable()` + `verifiable()`
   - **KEY CHECK**: `is_valid_receive_library` determines if THIS ULN302 instance is still the valid receive lib for this receiver
   - **STALE MESSAGE RISK**: If receiver changed receive library AFTER DVN verification but BEFORE commit, `is_valid_receive_library` could reject the commit. Grace period timeout is the mitigation.
6. **Endpoint.inbound()**: Stores payload hash, inserts nonce into pending list, drains consecutive nonces
   - **OUT-OF-ORDER RISK**: Nonce may be beyond pending list window (256). `verifiable()` check at step 5 prevents this.

### CLEAR PHASE

```
Executor auth → OApp.lz_receive(origin, guid, message, extra_data)
                → EndpointV2.clear(caller, origin, receiver, guid, message)
```

1. **OApp is the entry point** (pull mode) — Executor authorizes OApp's call via Abstract Account
2. **Auth**: `require_oapp_auth(caller, receiver)` — caller must be OApp or delegate (endpoint_v2.rs:107)
3. **Payload construction**: `build_payload(guid, message)` → guid || message (util.rs:43-47)
4. **Clear**: `clear_payload(receiver, src_eid, sender, nonce, payload)` (messaging_channel.rs:208-226)
   - **O(1) check**: `nonce <= inbound_nonce` — no iteration
   - **Hash verification**: `keccak256(payload) == stored_payload_hash`
   - **Removal**: Removes payload hash from storage — prevents re-clear
   - **MALFORMED MESSAGE RISK**: If attacker provides wrong guid/message combination, keccak256 won't match. Protected.
5. **Event**: `PacketDelivered` published

### Critical State Transitions Summary

| Transition | State Change | Irreversibility |
|-----------|-------------|-----------------|
| Send → outbound nonce increment | `OutboundNonce += 1` | Irreversible |
| Verify → DVN confirmation stored | `Confirmations(dvn, hash, phash) = N` | Overwritable (re-verify updates) |
| Commit → payload hash stored | `InboundPayloadHash(receiver, eid, sender, nonce) = hash` | Overwritable by re-verify |
| Commit → pending nonces drained | `InboundNonce` advanced | Irreversible (forward only) |
| Commit → DVN confirmations cleaned | `Confirmations` removed | Reversible (DVNs can re-verify) |
| Clear → payload hash removed | `InboundPayloadHash` removed | Irreversible |
| Nilify → NIL hash set | `InboundPayloadHash = 0xFF..FF` | Reversible by re-verify |
| Burn → payload hash removed | `InboundPayloadHash` removed | Irreversible (nonce <= inbound_nonce, hash gone) |

---

## 6. Tier-1 Deep Review Order

### Pass 1: Nonce Lifecycle & State Machine
- **Files**: `messaging_channel.rs` (ALL), `endpoint_v2.rs:88-113` (verify, clear)
- **Purpose**: Verify the complete nonce state machine. Map all possible state transitions for (inbound_nonce, pending_nonces, payload_hash). Identify impossible states that are actually reachable. Test: skip-after-verify, nilify-after-commit, burn-then-reverify, verify-nilify-reverify-clear.
- **Expected bug classes**: Nonce inconsistency, lifecycle mismatch, permanent message blocking
- **Why first**: This is the core protocol state machine. Bugs here have the highest impact and are the most likely to be missed by automated tools.

### Pass 2: DVN Auth & Multisig
- **Files**: `dvn/auth.rs` (ALL), `utils/multisig.rs` (ALL), `dvn/dvn.rs:85-88` (set_admin_by_admin), `dvn/interfaces/dvn.rs` (types)
- **Purpose**: Verify __check_auth flow exhaustively. Check: (1) Can upgrade context validation be bypassed with a registered upgrader? (2) Is set_admin_by_admin an intentional admin-escalation path or a bypass? (3) Are secp256k1 signature malleability concerns relevant to Soroban's `secp256k1_recover`? (4) Does the replay hash include sufficient binding material?
- **Expected bug classes**: Auth bypass, privilege escalation, replay
- **Why second**: DVN compromise = attacker can verify arbitrary messages, which breaks the entire protocol trust model.

### Pass 3: Library Manager Censorship Vectors
- **Files**: `message_lib_manager.rs` (ALL), `endpoint_v2.rs:88-101` (verify checks), `receive_uln.rs:43-66` (commit_verification)
- **Purpose**: Verify all owner-controlled library state changes. Map the exact state conditions under which `is_valid_receive_library` returns false for a legitimate in-flight message. Verify grace period mechanism covers all transition types (default-to-default, default-to-custom, custom-to-default, custom-to-custom). Check if `set_default_receive_library` with `grace_period=0` can censor.
- **Expected bug classes**: Censorship, message blocking, library transition failures
- **Why third**: Directly tests the highest-value invariants (INV-1, INV-5, INV-10).

### Pass 4: TTL Cascade & Storage Lifecycle
- **Files**: `utils/ttl_configurable.rs` (ALL), `common-macros/storage.rs:114-118` (auto_ttl generation), `common-macros/contract_ttl.rs`, `endpoint-v2/storage.rs`, `uln-302/storage.rs`
- **Purpose**: Map the full TTL dependency chain. Verify: (1) What happens when instance storage TTL expires? (2) Do all critical persistent entries have TTL auto-extension? (3) Can an attacker grief by forcing TTL expiration on specific storage keys? (4) Can TTL configs be set to minimal values (threshold=0, extend_to=0)?
- **Expected bug classes**: TTL griefing, liveness break, state loss
- **Why fourth**: Contest explicitly asks about TTL griefing. Lower priority than auth/nonce but higher prize potential than fee issues.

### Pass 5: Fee Payment & Treasury Path
- **Files**: `endpoint_v2.rs:244-305` (pay_messaging_fees), `treasury/treasury.rs` (ALL), `send_uln.rs:279-291` (quote_treasury), `send_uln.rs:92-111` (treasury fee recipient logic)
- **Purpose**: Verify: (1) Balance-based fee detection edge cases with direct transfers. (2) Treasury fee path for native cannot panic. (3) ZRO fee path panic behavior and recovery. (4) Treasury fee recipient is always contract address (DoS prevention). (5) Integer overflow in fee calculations.
- **Expected bug classes**: Fee manipulation, censorship via fee path, token lock
- **Why fifth**: Lower severity ceiling than auth/nonce bugs, but still relevant for Medium findings.

---

## 7. Immediate Next Files To Read First

In order of priority for the first deep-review pass:

1. **`messaging_channel.rs`** — Full re-read focusing on state machine exhaustiveness (already read, but needs adversarial walkthrough)
2. **`dvn/auth.rs`** — Walkthrough of every branch in __check_auth (already read, but need to trace upgrade flow)
3. **`message_lib_manager.rs:269-284`** — `is_valid_receive_library` timeout logic under all 4 library transition types
4. **`common-macros/lz_contract.rs`** — Verify whether Endpoint/ULN/Treasury have upgrade capability (immutability invariant)
5. **`common-macros/contract_ttl.rs`** — Understand instance TTL extension triggering
6. **`utils/ttl_configurable.rs:125-134`** — `set_ttl_configs` validation: can owner set extend_to=0?
7. **`endpoint_v2.rs:168-179`** — `initializable()` and `verifiable()` — the `allow_initialize_path` external call to untrusted OApp code
