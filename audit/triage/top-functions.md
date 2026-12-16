# Top Functions for Review

Likely important entrypoints and state-changing functions. Labeled as **preliminary** — deeper inspection during audit phase will refine this list.

## EndpointV2 — State-Changing Entrypoints

| Function | File | Type | Notes |
|----------|------|------|-------|
| `send()` | endpoint_v2.rs | External | Main send entry; nonce increment, fee payment |
| `verify()` | endpoint_v2.rs | External | Called by receive lib; stores payload hash |
| `clear()` | endpoint_v2.rs | External | Pull-mode clear; payload hash verification |
| `quote()` | endpoint_v2.rs | View | Fee quoting; no state change but validates config |
| `skip()` | messaging_channel.rs | External | Skip nonce; advances pending list |
| `nilify()` | messaging_channel.rs | External | Nilify nonce; sets nil payload hash |
| `burn()` | messaging_channel.rs | External | Burn nonce; removes payload hash permanently |
| `set_delegate()` | endpoint_v2.rs | External | Sets OApp delegate |
| `register_library()` | message_lib_manager.rs | External | Owner-only lib registration |
| `set_default_send_library()` | message_lib_manager.rs | External | Owner-only default lib |
| `set_send_library()` | message_lib_manager.rs | External | OApp/delegate lib override |
| `set_config()` | message_lib_manager.rs | External | OApp/delegate config forwarding |
| `send_compose()` | messaging_composer.rs | External | Compose message queue |
| `clear_compose()` | messaging_composer.rs | External | Clear compose message |
| `pay_messaging_fees()` | endpoint_v2.rs | Internal | Fee distribution and refund |
| `inbound()` | messaging_channel.rs | Internal | Stores payload hash, updates nonces |
| `clear_payload()` | messaging_channel.rs | Internal | Verifies and removes payload hash |
| `insert_and_drain_pending_nonces()` | messaging_channel.rs | Internal | Nonce list management |

## ULN-302 — State-Changing Functions

| Function | File | Type | Notes |
|----------|------|------|-------|
| `send()` | send_uln.rs | External | ISendLib; assigns jobs, collects fees |
| `quote()` | send_uln.rs | View | Fee calculation |
| `verify()` | receive_uln.rs | External | DVN attestation storage |
| `commit_verification()` | receive_uln.rs | External | Permissionless quorum commit |
| `set_default_executor_configs()` | send_uln.rs | External | Owner config |
| `set_default_send_uln_configs()` | send_uln.rs | External | Owner config |
| `set_default_receive_uln_configs()` | receive_uln.rs | External | Owner config |
| `set_executor_config()` | send_uln.rs | Internal | OApp config |
| `set_send_uln_config()` | send_uln.rs | Internal | OApp config |
| `set_receive_uln_config()` | receive_uln.rs | Internal | OApp config |
| `verifiable_internal()` | receive_uln.rs | Internal | Quorum check logic |

## DVN — State-Changing Functions

| Function | File | Type | Notes |
|----------|------|------|-------|
| `__check_auth()` | auth.rs | External (Soroban) | Abstract Account auth |
| `execute_transaction()` | dvn.rs | External | Dispatches arbitrary calls |
| `assign_job()` | dvn.rs | External | Job assignment from send lib |
| `get_fee()` | dvn.rs | External | Fee calculation |
| `set_dst_config()` | dvn.rs | External | Admin config |
| `set_admin_by_admin()` | dvn.rs | External | Admin management |
| `hash_call_data()` | dvn.rs | View | Hash for signing |

## Worker — State-Changing Functions

| Function | File | Type | Notes |
|----------|------|------|-------|
| `set_paused()` | worker.rs | External | Pause/unpause |
| `set_admin()` | worker.rs | External | Admin management |
| `set_supported_message_lib()` | worker.rs | External | Lib support |
| `set_allowlist()` | worker.rs | External | ACL allowlist |
| `set_denylist()` | worker.rs | External | ACL denylist |
| `set_deposit_address()` | worker.rs | External | Fee recipient |
| `set_worker_fee_lib()` | worker.rs | External | Fee lib config |

## Utils — Critical Functions

| Function | File | Type | Notes |
|----------|------|------|-------|
| `verify_signatures()` | multisig.rs | Internal | M-of-N secp256k1 (preliminary) |
| `init_multisig()` | multisig.rs | Internal | Multisig setup (preliminary) |
| `transfer_ownership()` | ownable.rs | External | Ownership transfer (preliminary) |
