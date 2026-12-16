# Residual Hotspot Sweep

## 1. Files Reviewed
- `contracts/protocol/stellar/contracts/common-macros/src/storage.rs`
- `contracts/protocol/stellar/contracts/utils/src/rbac.rs`
- `contracts/protocol/stellar/contracts/workers/worker/src/worker.rs`
- `contracts/protocol/stellar/contracts/message-libs/treasury/src/treasury.rs`
- `contracts/protocol/stellar/contracts/message-libs/blocked-message-lib/src/lib.rs`

## 2. Top Security-Relevant Functions Per File

### `common-macros/src/storage.rs`
- `generate_storage`
- `gen_accessor_methods`
- `gen_key`
- `parse_storage_type`
- `parse_no_ttl_extension`

### `utils/src/rbac.rs`
- `grant_role`
- `revoke_role`
- `renounce_role`
- `set_role_admin`
- `remove_role_admin`
- `grant_role_no_auth`
- `revoke_role_no_auth`
- `set_role_admin_no_auth`
- `remove_role_admin_no_auth`
- `ensure_if_authorizer_or_role_admin`

### `workers/worker/src/worker.rs`
- `set_paused`
- `set_admin`
- `set_supported_message_lib`
- `set_allowlist`
- `set_denylist`
- `set_default_multiplier_bps`
- `set_deposit_address`
- `set_supported_option_types`
- `set_worker_fee_lib`
- `set_price_feed`
- `init_worker`
- `require_admin_auth`
- `assert_acl`
- `assert_not_paused`
- `assert_supported_message_lib`
- `set_admin_by_admin`

### `message-libs/treasury/src/treasury.rs`
- `__constructor`
- `set_native_fee_bp`
- `set_fee_enabled`
- `set_zro_fee_lib`
- `withdraw_token`
- `calculate_native_fee`
- `expect_zro_fee_lib_client`
- `get_fee`

### `message-libs/blocked-message-lib/src/lib.rs`
- `set_config`
- `get_config`
- `is_supported_eid`
- `version`
- `message_lib_type`
- `quote`
- `send`

## 3. Real Candidate Issues Found
- None from this sweep.

## 4. Strongest Refuted Concerns
- `init_worker` has no internal one-time guard, but the reachable production call sites are `LzDVN::__constructor` and `LzExecutor::__constructor`; no second public init path surfaced from `worker.rs`.
- `grant_role_no_auth`, `revoke_role_no_auth`, `set_role_admin_no_auth`, and `remove_role_admin_no_auth` bypass checks by design, but the external entrypoints in `rbac.rs` are `grant_role`, `revoke_role`, `renounce_role`, `set_role_admin`, and `remove_role_admin`, which enforce `caller.require_auth()`, `ensure_if_authorizer_or_role_admin`, or `#[only_auth]`.
- `BlockedMessageLib::is_supported_eid`, `BlockedMessageLib::version`, and `BlockedMessageLib::message_lib_type` make the library assignable, but `BlockedMessageLib::set_config`, `BlockedMessageLib::get_config`, `BlockedMessageLib::quote`, and `BlockedMessageLib::send` all unconditionally revert; this is an intentional blocklist / circuit-breaker surface, not an auth gap.
- `Treasury::set_native_fee_bp`, `Treasury::set_fee_enabled`, `Treasury::set_zro_fee_lib`, and `Treasury::withdraw_token` are explicit `#[only_auth]` owner policy surfaces; no hidden upgrade, accounting bypass, or adversarial fee extraction path surfaced from `treasury.rs` itself.
- `generate_storage` and `gen_accessor_methods` mechanically generate typed storage accessors and TTL extension hooks; no storage-key collision, silent privilege broadening, or state-confusion path surfaced from the macro logic itself.

## 5. Whether Any New Serious Lead Exists
- No

## 6. If Yes, Exact Next Target
- None

## 7. If No, Best Remaining Submission Candidate
- `EndpointV2::pay_messaging_fees` ambient-balance accounting: fee sufficiency is checked against `TokenClient::balance(&env.current_contract_address())` instead of value attributable to the current send, enabling ambient-balance-dependent subsidization and refund coupling.
