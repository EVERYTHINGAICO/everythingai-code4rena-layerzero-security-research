# Primary Review Targets

## Tier 1 — Critical Path (Review First)

### Endpoint V2 Core
- `endpoint_v2.rs` — send, verify, clear, fee payment logic
- `messaging_channel.rs` — inbound/outbound nonce, pending nonces, skip/nilify/burn, clear_payload
- `message_lib_manager.rs` — library registration, default/OApp lib selection, validation

### ULN-302 Verification
- `send_uln.rs` — quote, send, executor/DVN assignment, fee collection
- `receive_uln.rs` — DVN verify, commit_verification, quorum validation
- `types.rs` — UlnConfig validation, config merging (OApp + default)

### DVN Authentication
- `dvn.rs` — execute_transaction dispatch, fee/job interface
- `auth.rs` — __check_auth: VID, expiration, admin sig, replay protection, multisig

## Tier 2 — High-Value Supporting Code

### Security Primitives
- `utils/multisig.rs` — M-of-N secp256k1 signature verification
- `utils/rbac.rs` — Role-based access control implementation
- `utils/ownable.rs` — Ownership management, transfer

### Data Handling
- `message-lib-common/packet_codec_v1.rs` — Packet encoding/decoding
- `message-lib-common/worker_options.rs` — Option parsing and splitting
- `utils/buffer_reader.rs` — Binary deserialization from untrusted input

### State Management
- `common-macros/storage.rs` — Storage accessor generation with TTL
- `utils/ttl_configurable.rs` — TTL parameter management
- `endpoint-v2/storage.rs` — Endpoint storage key definitions

## Tier 3 — Supporting Context

### Worker Infrastructure
- `worker/worker.rs` — Pause, admin, ACL, fee config
- `worker/storage.rs` — Worker state layout

### Fee Handling
- `treasury/treasury.rs` — Fee calculation, native/ZRO path
- `endpoint_v2.rs:pay_messaging_fees` — Fee distribution and refund

### Remaining
- `messaging_composer.rs` — Compose queue
- `common-macros/auth.rs`, `upgradeable.rs`, `lz_contract.rs` — Macro generated patterns
- `utils/buffer_writer.rs`, `upgradeable.rs` — Supporting utilities
- `blocked-message-lib/lib.rs` — Sentinel library
- `fee-lib-interfaces/` — Trait definitions only
