# Bytes32 Conversion Boundary Review

## 1. Files Reviewed
- `contracts/protocol/stellar/contracts/utils/src/bytes_ext.rs`
- `contracts/protocol/stellar/contracts/utils/src/buffer_writer.rs`
- `contracts/protocol/stellar/contracts/utils/src/buffer_reader.rs`
- `contracts/protocol/stellar/contracts/endpoint-v2/src/util.rs`
- `contracts/protocol/stellar/contracts/message-libs/message-lib-common/src/packet_codec_v1.rs`
- `contracts/protocol/stellar/contracts/endpoint-v2/src/interfaces/layerzero_receiver.rs`
- `contracts/protocol/stellar/contracts/endpoint-v2/src/interfaces/layerzero_composer.rs`
- `contracts/protocol/stellar/contracts/endpoint-v2/src/interfaces/send_lib.rs`
- `contracts/protocol/stellar/contracts/endpoint-v2/src/interfaces/layerzero_endpoint_v2.rs`
- `contracts/protocol/stellar/contracts/message-libs/uln-302/src/send_uln.rs`
- `contracts/protocol/stellar/contracts/message-libs/uln-302/src/receive_uln.rs`
- `contracts/protocol/stellar/contracts/oapps/oapp/src/oapp_sender.rs`
- `contracts/protocol/stellar/contracts/oapps/oapp/src/oapp_receiver.rs`

## 2. Exact Encode / Decode Functions
Full Stellar `Address` <-> typed bytes:
- `BufferWriter::write_address`
- `BufferReader::read_address`
- `BufferWriter::decompose_address`
- `BufferReader::compose_address`

Payload-only `Address` -> `bytes32`:
- `BufferWriter::write_address_payload`
- `packet_codec_v1::encode_packet_header`
- `endpoint_v2::util::compute_guid`

Raw `bytes32` reads from packet:
- `BufferReader::read_bytes_n`
- `packet_codec_v1::decode_packet_header`

Raw `bytes32` -> Stellar `Address` decode:
- `Uln302::decode_packet_header_with_config`
  - `Address::from_payload(env, AddressPayload::ContractIdHash(header.receiver.clone()))`

No packet-side decode for sender:
- `PacketHeader.sender` stays `BytesN<32>`
- `Origin.sender` stays `BytesN<32>`
- `ILayerZeroReceiver::next_nonce` takes `&BytesN<32>`
- `OAppReceiver::allow_initialize_path` compares raw bytes32
- `clear_payload_and_transfer` compares raw bytes32

## 3. Canonicalization Analysis
Typed address codec:
- canonical and one-to-one
- `BufferWriter::write_address` writes `(type byte, 32-byte payload)`
- `BufferReader::read_address` reconstructs by explicit type byte
- `bytes_ext::BytesExt::to_array` rejects length mismatch; no truncation

Packet codec:
- intentionally lossy for Stellar address type
- `BufferWriter::write_address_payload` drops the account-vs-contract type byte
- packet sender/receiver fields are only raw 32-byte payloads

Why this does not become aliasing on the live path:
- `prepare_packet_and_options` rejects non-contract Stellar senders
  - `matches!(packet.sender.to_payload(), Some(AddressPayload::ContractIdHash(_)))`
- so every Stellar-local sender that enters `packet_codec_v1::encode_packet_header` is already contract-only
- inbound sender is never re-decoded into `Address`; it remains raw `BytesN<32>` and is only equality-compared against configured peer bytes
- inbound receiver is always decoded as `ContractIdHash`, consistently in `Uln302::decode_packet_header_with_config`

Net effect:
- no code path interprets the same packet sender bytes32 once as account and elsewhere as contract
- no code path has two alternative decoders for packet receiver bytes32

## 4. Rejected vs Accepted Edge Cases
Rejected:
- non-32-byte packet sender/receiver fields
  - `packet_codec_v1::decode_packet_header` enforces fixed 81-byte header
- non-contract Stellar source sender
  - `prepare_packet_and_options` rejects it with `Uln302Error::InvalidSenderAddress`
- typed-address truncation
  - `BytesExt::to_array` rejects wrong length
- invalid typed address payload byte
  - `BufferReader::compose_address` rejects unknown payload type

Accepted:
- arbitrary 32-byte receiver payload in packet header
  - `Uln302::decode_packet_header_with_config` always treats it as `AddressPayload::ContractIdHash`
- arbitrary 32-byte peer value in OApp storage
  - `OAppCore::set_peer` stores raw `BytesN<32>` with no Stellar-specific validation

Why accepted cases do not produce a protocol bug here:
- arbitrary receiver bytes32 can blackhole only the message intentionally addressed to that bytes32
- arbitrary peer bytes32 can misconfigure an app, but `OAppReceiver::allow_initialize_path` and `clear_payload_and_transfer` still require exact raw bytes equality
- there is no accepted alternate encoding that makes two distinct bytes32 values collide

## 5. Strongest Real Candidate Issues
No real candidate survived.

Closest edge case:
- `OAppCore::set_peer` accepts any raw `BytesN<32>`
- `Uln302::decode_packet_header_with_config` later interprets destination receiver bytes32 as `ContractIdHash`

Why it dies:
- this is operator misconfiguration, not address aliasing
- one bytes32 value maps to exactly one interpreted destination contract hash on Stellar
- there is no ambiguity between two different bytes32 values
- no auth check is bypassed; receive-side peer checks are raw equality on `origin.sender`

## 6. Refuted Concerns
Address aliasing:
- no two different bytes32 values map to the same effective Stellar address in reviewed paths

Non-canonical encodings:
- none in typed address codec
- packet payload-only encoding is deliberate and consistently interpreted

Receiver/sender confusion:
- sender bytes32 is never decoded as `Address`
- receiver bytes32 is always decoded as `ContractIdHash`

Silent truncation / padding:
- none in core address boundary
- `BytesExt::to_array` rejects wrong length
- packet fields are fixed-size `BytesN<32>`

Invalid-but-accepted alternate receiver forms:
- no alternate forms
- any 32-byte value becomes one contract-hash address, consistently

One bytes32 decoding differently across modules:
- not found
- reviewed modules use consistent raw-bytes or `ContractIdHash` semantics

Auth boundary confusion:
- not found
- `OAppReceiver::allow_initialize_path` and `clear_payload_and_transfer` compare `origin.sender` directly to stored peer bytes
- `prepare_packet_and_options` blocks account senders on Stellar

Message delivery to wrong contract due to aliasing:
- not found
- only explicit/misconfigured receiver bytes32 can route to its matching contract hash

## 7. Verdict
No real issue found

## 8. If A Candidate Exists, Exact Broken Assumption
Not applicable.
