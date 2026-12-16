# In-Scope Files Inventory

## Endpoint V2 (Central Messaging Hub)

| File | SLoC | Hotspot |
|------|------|---------|
| endpoint_v2.rs | 238 | [HOT] |
| message_lib_manager.rs | 234 | [HOT] |
| messaging_channel.rs | 214 | [HOT] |
| events.rs | 190 | |
| messaging_composer.rs | 72 | |
| interfaces/message_lib_manager.rs | 65 | |
| interfaces/layerzero_endpoint_v2.rs | 58 | |
| storage.rs | 46 | |
| interfaces/messaging_channel.rs | 34 | |
| interfaces/send_lib.rs | 31 | |
| errors.rs | 29 | |
| util.rs | 28 | |
| interfaces/message_lib.rs | 25 | |
| interfaces/messaging_composer.rs | 20 | |
| interfaces/layerzero_receiver.rs | 16 | |
| interfaces/mod.rs | 16 | |
| lib.rs | 16 | |
| interfaces/layerzero_composer.rs | 14 | |

## ULN-302 (Message Verification Library)

| File | SLoC | Hotspot |
|------|------|---------|
| send_uln.rs | 264 | [HOT] |
| types.rs | 148 | [HOT] |
| receive_uln.rs | 117 | [HOT] |
| uln302.rs | 76 | [HOT] |
| events.rs | 74 | |
| storage.rs | 27 | |
| errors.rs | 25 | |
| interfaces/send_uln.rs | 18 | |
| lib.rs | 17 | |
| interfaces/receive_uln.rs | 13 | |
| interfaces/mod.rs | 4 | |

## Common Macros

| File | SLoC | Hotspot |
|------|------|---------|
| storage.rs | 368 | [HOT] |
| upgradeable.rs | 82 | |
| lz_contract.rs | 70 | |
| lib.rs | 65 | |
| rbac.rs | 65 | |
| contract_ttl.rs | 60 | |
| auth.rs | 44 | |
| utils.rs | 40 | |
| error.rs | 31 | |
| ttl_configurable.rs | 13 | |
| ttl_extendable.rs | 13 | |

## Utils

| File | SLoC | Hotspot |
|------|------|---------|
| rbac.rs | 170 | [HOT] |
| multisig.rs | 136 | [HOT] |
| buffer_reader.rs | 121 | [HOT] |
| ownable.rs | 92 | |
| ttl_configurable.rs | 84 | |
| buffer_writer.rs | 76 | |
| errors.rs | 61 | |
| upgradeable.rs | 48 | |
| lib.rs | 17 | |
| option_ext.rs | 17 | |
| auth.rs | 14 | |
| bytes_ext.rs | 13 | |
| ttl_extendable.rs | 6 | |

## DVN Worker

| File | SLoC | Hotspot |
|------|------|---------|
| dvn.rs | 133 | [HOT] |
| auth.rs | 96 | [HOT] |
| interfaces/dvn.rs | 48 | |
| lib.rs | 17 | |
| storage.rs | 15 | |
| errors.rs | 13 | |
| events.rs | 12 | |
| interfaces/mod.rs | 2 | |

## Worker (Base Trait)

| File | SLoC | Hotspot |
|------|------|---------|
| worker.rs | 210 | [HOT] |
| events.rs | 61 | |
| storage.rs | 32 | |
| errors.rs | 20 | |
| lib.rs | 9 | |

## Message Lib Common

| File | SLoC | Hotspot |
|------|------|---------|
| worker_options.rs | 115 | [HOT] |
| packet_codec_v1.rs | 48 | [HOT] |
| interfaces/dvn.rs | 25 | |
| interfaces/executor.rs | 21 | |
| errors.rs | 18 | |
| lib.rs | 9 | |
| interfaces/mod.rs | 6 | |
| interfaces/treasury.rs | 5 | |

## Treasury

| File | SLoC | Hotspot |
|------|------|---------|
| treasury.rs | 73 | [HOT] |
| events.rs | 23 | |
| lib.rs | 15 | |
| storage.rs | 13 | |
| errors.rs | 8 | |
| interfaces/zro_fee_lib.rs | 5 | |
| interfaces/mod.rs | 2 | |

## Blocked Message Lib

| File | SLoC | Hotspot |
|------|------|---------|
| lib.rs | 42 | |

## Fee Lib Interfaces

| File | SLoC | Hotspot |
|------|------|---------|
| price_feed.rs | 23 | |
| executor_fee_lib.rs | 21 | |
| dvn_fee_lib.rs | 20 | |
| lib.rs | 7 | |

---

**Total in-scope files**: 83
**Total in-scope SLoC**: ~5,002
**Files marked [HOT]**: 18
