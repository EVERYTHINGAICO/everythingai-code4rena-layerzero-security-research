# Candidate Validation — Inbound Payload Hash Immutability

## 1. Hypothesis Under Test
- `EndpointV2::inbound()` may allow payload-hash overwrite on re-verification of an uncleared nonce.
- Question: does that become a real vulnerability, or is payload immutability intentionally delegated to the receive-library / DVN trust layer?

## 2. Exact Call Path
- `Uln302::verify(dvn, packet_header, payload_hash, confirmations)` stores DVN attestations at `UlnStorage::Confirmations { dvn, header_hash, payload_hash }` where `header_hash = keccak256(packet_header)` (`contracts/protocol/stellar/contracts/message-libs/uln-302/src/receive_uln.rs:23-27`, `contracts/protocol/stellar/contracts/message-libs/uln-302/src/storage.rs:43-45`).
- `Uln302::commit_verification(packet_header, payload_hash)`:
  - decodes `packet_header` into `PacketHeader { nonce, src_eid, sender, dst_eid, receiver }` via `packet_codec_v1::decode_packet_header(...)` (`contracts/protocol/stellar/contracts/message-libs/uln-302/src/receive_uln.rs:43-45`, `:147-159`, `contracts/protocol/stellar/contracts/message-libs/message-lib-common/src/packet_codec_v1.rs:70-84`)
  - checks `Uln302::verifiable_internal(uln_config, header_hash, payload_hash)` for that exact pair (`contracts/protocol/stellar/contracts/message-libs/uln-302/src/receive_uln.rs:47-52`, `:165-191`)
  - calls `LayerZeroEndpointV2Client::verify(&env.current_contract_address(), &Origin { src_eid, sender, nonce }, &receiver, payload_hash)` (`contracts/protocol/stellar/contracts/message-libs/uln-302/src/receive_uln.rs:59-65`)
- `EndpointV2::verify(receive_lib, origin, receiver, payload_hash)`:
  - checks `EndpointV2::is_valid_receive_library(...)`
  - checks `EndpointV2::initializable(...)`
  - checks `EndpointV2::verifiable(...)`
  - calls `EndpointV2::inbound(receiver, src_eid, sender, nonce, payload_hash)` (`contracts/protocol/stellar/contracts/endpoint-v2/src/endpoint_v2.rs:87-100`)

## 3. Re-verification Conditions for Same Nonce
- `EndpointV2::inbound()` can be reached again for the same `(receiver, src_eid, sender, nonce)` before `clear()` if `EndpointV2::verify()` is still callable.
- `EndpointV2::verify()` remains callable for the same nonce while `EndpointStorage::InboundPayloadHash { receiver, src_eid, sender, nonce }` exists, because `EndpointV2::verifiable()` returns true when `EndpointStorage::has_inbound_payload_hash(...)` is true even if `origin.nonce <= inbound_nonce` (`contracts/protocol/stellar/contracts/endpoint-v2/src/endpoint_v2.rs:174-179`).
- `EndpointV2::inbound()` itself allows the same nonce again when `nonce > inbound_nonce || EndpointStorage::has_inbound_payload_hash(...)` (`contracts/protocol/stellar/contracts/endpoint-v2/src/messaging_channel.rs:181-188`).
- Local tests explicitly encode this behavior:
  - `test_verify_overwrites_payload_hash_for_same_nonce`
  - `test_inbound_overwrites_same_nonce`
  - `test_inbound_allows_reverify_when_nonce_leq_inbound_and_payload_exists`
  (`contracts/protocol/stellar/contracts/endpoint-v2/src/tests/endpoint_v2/verify.rs:67-92`, `contracts/protocol/stellar/contracts/endpoint-v2/src/tests/messaging_channel/inbound.rs:47-75`, `:239-263`)

## 4. Can Payload Hash Be Overwritten?
- Yes.
- `EndpointV2::inbound()` performs no equality check against the existing stored hash.
- After passing its nonce gate, it unconditionally executes `EndpointStorage::set_inbound_payload_hash(..., payload_hash)` (`contracts/protocol/stellar/contracts/endpoint-v2/src/messaging_channel.rs:183-195`).
- Therefore an uncleared nonce's stored hash is mutable at the Endpoint layer.

## 5. Where Immutability Is Actually Enforced
- Not in `EndpointV2::inbound()`.
- Not in `EndpointV2::verify()`.
- Not in `Uln302::commit_verification()` as an endpoint-facing equality check.
- `Uln302::commit_verification()` only enforces that enough DVNs attested the exact queried `(header_hash, payload_hash)` pair (`contracts/protocol/stellar/contracts/message-libs/uln-302/src/receive_uln.rs:47-52`, `:165-191`).
- `Uln302::verify()` stores confirmations independently per `(dvn, header_hash, payload_hash)`, so conflicting payload hashes for the same `header_hash` can coexist in storage (`contracts/protocol/stellar/contracts/message-libs/uln-302/src/receive_uln.rs:23-27`, `contracts/protocol/stellar/contracts/message-libs/uln-302/src/storage.rs:43-45`).
- Canonical packet construction on the send side yields a unique pair for a legitimate outbound packet:
  - `packet_header = packet_codec_v1::encode_packet_header(packet)`
  - `payload_hash = packet_codec_v1::payload_hash(packet)`
  (`contracts/protocol/stellar/contracts/message-libs/uln-302/src/send_uln.rs:365-380`, `contracts/protocol/stellar/contracts/message-libs/message-lib-common/src/packet_codec_v1.rs:49-59`, `:86-94`)
- So immutability is enforced only by the receive-library trust model: DVNs are expected to attest the canonical payload hash for the decoded packet header. It is not re-enforced by the Endpoint contract.

## 6. Strongest Real Attack Scenario
- Same `packet_header` / same nonce receives two different payload-hash quorums:
  - quorum attests `(header_hash, payload_hash_A)`
  - `Uln302::commit_verification(packet_header, payload_hash_A)` succeeds
  - before `EndpointV2::clear()`, quorum attests `(header_hash, payload_hash_B)`
  - `Uln302::commit_verification(packet_header, payload_hash_B)` also succeeds
  - `EndpointV2::inbound()` overwrites `InboundPayloadHash[nonce]` from `payload_hash_A` to `payload_hash_B`
- A pending executor / OApp flow built around `payload_hash_A` can now fail to clear, because `EndpointV2::clear_payload()` compares the reconstructed payload hash against the current stored value (`contracts/protocol/stellar/contracts/endpoint-v2/src/messaging_channel.rs:208-225`).
- Affected message states:
  - committed-but-uncleared nonces only
  - not already-cleared nonces
  - not burned nonces

## 7. Strongest Counterargument
- This scenario requires a Byzantine ULN verification quorum, not a merely honest-but-racing path.
- For a legitimate outbound packet, `send_uln::prepare_packet_and_options()` computes exactly one canonical `packet_header` and one canonical `payload_hash` from one `OutboundPacket` (`contracts/protocol/stellar/contracts/message-libs/uln-302/src/send_uln.rs:365-380`).
- `packet_codec_v1::payload_hash(packet)` is `keccak256(build_payload(guid, message))`, so once the packet is fixed, the payload hash is fixed (`contracts/protocol/stellar/contracts/message-libs/message-lib-common/src/packet_codec_v1.rs:86-94`).
- An honest `Uln302` path cannot manufacture a second legitimate hash for the same packet identity on its own; it can only forward what DVNs attest.
- If the configured DVN quorum can attest conflicting payload hashes for the same `packet_header`, that same quorum could already commit an arbitrary first payload hash. The overwrite does not create a new trust break beyond "the receive-library authentication quorum is compromised."

## 8. Verdict
- Refuted
- Narrow conclusion:
  - `EndpointV2::inbound()` does allow overwrite of an uncleared nonce's stored payload hash.
  - Endpoint-layer immutability is not enforced.
  - This does not become a standalone vulnerability under the intended model, because exploiting the overwrite requires the same trusted DVN quorum whose attestations are already the sole source of receive-side authenticity in `Uln302`.
  - No honest / legitimate `Uln302` path produces two different payload hashes for the same canonical packet.
  - If conflicting hashes reach `EndpointV2::inbound()`, the proof-validation layer is already broken first.

## 9. If Confirmed, Broken Invariant
- None.
- The candidate is not confirmed as a distinct vulnerability.
- The actual invariant is:
  - Endpoint stores the latest payload hash for a nonce while that nonce remains uncleared.
  - Payload immutability is assumed from the receive-library / DVN validation layer, not enforced by Endpoint storage logic.
