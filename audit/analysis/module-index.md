# Module Index

## Endpoint V2 — Central Messaging Hub

| Module | Path | Role | Relevance | Notes |
|--------|------|------|-----------|-------|
| endpoint_v2.rs | endpoint-v2/src/ | Core: quote, send, verify, clear, fee payment | **Critical** | Main entry point for all messaging |
| message_lib_manager.rs | endpoint-v2/src/ | Library registration, selection per OApp/EID | **High** | Controls which libs process messages |
| messaging_channel.rs | endpoint-v2/src/ | Nonce tracking, payload hash, skip/nilify/burn | **Critical** | Inbound nonce + pending list logic |
| messaging_composer.rs | endpoint-v2/src/ | Compose queue for multi-stage execution | **Medium** | Compose message send/delivery |
| storage.rs | endpoint-v2/src/ | Storage key definitions | **High** | All persistent state keys |
| events.rs | endpoint-v2/src/ | Event structures | Low | Informational |
| errors.rs | endpoint-v2/src/ | Error enum | Low | Error code reference |
| util.rs | endpoint-v2/src/ | compute_guid, build_payload, keccak256 | **High** | GUID uniqueness, payload integrity |
| interfaces/*.rs | endpoint-v2/src/interfaces/ | Trait definitions for all endpoint interfaces | **Medium** | Interface contracts |

## ULN-302 — Message Verification Library

| Module | Path | Role | Relevance | Notes |
|--------|------|------|-----------|-------|
| send_uln.rs | uln-302/src/ | ISendLib: quote/send, executor/DVN assignment | **Critical** | Fee calculation, job assignment |
| receive_uln.rs | uln-302/src/ | Verify DVN attestations, commit verification | **Critical** | Quorum validation, commit flow |
| uln302.rs | uln-302/src/ | Shared config: set_config for OApps | **High** | Config merging logic |
| types.rs | uln-302/src/ | UlnConfig, ExecutorConfig, validation | **High** | Config structures and validation |
| storage.rs | uln-302/src/ | Storage key definitions | Medium | State layout |
| events.rs | uln-302/src/ | Event structures | Low | |
| errors.rs | uln-302/src/ | Error enum | Low | |

## DVN Worker — Decentralized Verifier

| Module | Path | Role | Relevance | Notes |
|--------|------|------|-----------|-------|
| dvn.rs | dvn/src/ | Core: execute_transaction, get_fee, assign_job | **Critical** | External call dispatch |
| auth.rs | dvn/src/ | __check_auth: Abstract Account, multisig | **Critical** | Auth bypass = full compromise |
| storage.rs | dvn/src/ | VID, dst_config, upgrader, used_hash | **High** | Replay protection state |
| errors.rs | dvn/src/ | Error enum | Low | |
| events.rs | dvn/src/ | Event structures | Low | |

## Worker — Base Worker Trait

| Module | Path | Role | Relevance | Notes |
|--------|------|------|-----------|-------|
| worker.rs | worker/src/ | Pause, admin, ACL, fee config, message lib support | **High** | Shared by DVN and Executor |
| storage.rs | worker/src/ | Admin list, ACL, pause state | Medium | |
| errors.rs | worker/src/ | Error enum | Low | |
| events.rs | worker/src/ | Event structures | Low | |

## Common Macros — Procedural Macros

| Module | Path | Role | Relevance | Notes |
|--------|------|------|-----------|-------|
| storage.rs | common-macros/src/ | Storage access code generation | **High** | Generates all storage accessors + TTL extension |
| auth.rs | common-macros/src/ | Auth macro generation | **High** | Generates only_auth, require_auth patterns |
| rbac.rs | common-macros/src/ | RBAC macro generation | Medium | Role-based access macros |
| upgradeable.rs | common-macros/src/ | Upgrade pattern macros | Medium | upgrade + migrate pattern |
| lz_contract.rs | common-macros/src/ | Contract decorator macro | Medium | Combines ownable/multisig/upgradeable |
| contract_ttl.rs | common-macros/src/ | Contract TTL management | Medium | Instance TTL auto-extension |
| ttl_configurable.rs | common-macros/src/ | TTL config macro | Medium | |
| ttl_extendable.rs | common-macros/src/ | TTL extension macro | Medium | |
| error.rs | common-macros/src/ | Error macro | Low | |
| utils.rs | common-macros/src/ | Macro utilities | Low | |
| lib.rs | common-macros/src/ | Macro exports | Low | |

## Utils — Shared Utilities

| Module | Path | Role | Relevance | Notes |
|--------|------|------|-----------|-------|
| multisig.rs | utils/src/ | M-of-N secp256k1 multisig verification | **Critical** | DVN security depends on this |
| rbac.rs | utils/src/ | Role-based access control | **High** | Used across contracts |
| ownable.rs | utils/src/ | Single-owner pattern | **High** | Endpoint, ULN, Treasury ownership |
| ttl_configurable.rs | utils/src/ | TTL parameter management | **High** | TTL griefing surface |
| buffer_reader.rs | utils/src/ | Binary deserialization | **High** | Parsing untrusted data |
| buffer_writer.rs | utils/src/ | Binary serialization | Medium | Encoding for hashing |
| upgradeable.rs | utils/src/ | Upgrade logic | Medium | |
| auth.rs | utils/src/ | Auth trait definition | Medium | |
| bytes_ext.rs | utils/src/ | Bytes utilities | Low | |
| option_ext.rs | utils/src/ | Option helpers | Low | |
| errors.rs | utils/src/ | Error definitions | Low | |
| ttl_extendable.rs | utils/src/ | TTL extension trait | Low | |

## Message Lib Common — Shared Library Code

| Module | Path | Role | Relevance | Notes |
|--------|------|------|-----------|-------|
| packet_codec_v1.rs | message-lib-common/src/ | Packet encoding/decoding | **High** | Codec correctness critical |
| worker_options.rs | message-lib-common/src/ | Worker option parsing | **High** | Option splitting, validation |
| errors.rs | message-lib-common/src/ | Error definitions | Low | |
| interfaces/*.rs | message-lib-common/src/interfaces/ | DVN, Executor, Treasury interfaces | Medium | Cross-contract call shapes |

## Treasury — Fee Collection

| Module | Path | Role | Relevance | Notes |
|--------|------|------|-----------|-------|
| treasury.rs | treasury/src/ | Fee calculation, ZRO fee lib | **Medium** | Fee path censorship surface |
| storage.rs | treasury/src/ | Storage keys | Low | |
| events.rs | treasury/src/ | Event structures | Low | |
| errors.rs | treasury/src/ | Error enum | Low | |

## Fee Lib Interfaces

| Module | Path | Role | Relevance | Notes |
|--------|------|------|-----------|-------|
| dvn_fee_lib.rs | fee-lib-interfaces/src/ | DVN fee lib trait | Low | Interface only |
| executor_fee_lib.rs | fee-lib-interfaces/src/ | Executor fee lib trait | Low | Interface only |
| price_feed.rs | fee-lib-interfaces/src/ | Price feed trait | Low | Interface only |
