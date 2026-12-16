# Immutability / Upgrade Boundary Review

## 1. Files Reviewed
- `contracts/protocol/stellar/contracts/common-macros/src/upgradeable.rs`
- `contracts/protocol/stellar/contracts/common-macros/src/lz_contract.rs`
- `contracts/protocol/stellar/contracts/common-macros/src/auth.rs`
- `contracts/protocol/stellar/contracts/common-macros/src/rbac.rs`
- `contracts/protocol/stellar/contracts/utils/src/upgradeable.rs`
- `contracts/protocol/stellar/contracts/utils/src/ownable.rs`
- `contracts/protocol/stellar/contracts/utils/src/multisig.rs`
- `contracts/protocol/stellar/contracts/endpoint-v2/src/lib.rs`
- `contracts/protocol/stellar/contracts/endpoint-v2/src/endpoint_v2.rs`
- `contracts/protocol/stellar/contracts/endpoint-v2/src/storage.rs`
- `contracts/protocol/stellar/contracts/message-libs/uln-302/src/lib.rs`
- `contracts/protocol/stellar/contracts/message-libs/uln-302/src/uln302.rs`
- `contracts/protocol/stellar/contracts/message-libs/uln-302/src/storage.rs`
- `contracts/protocol/stellar/contracts/message-libs/treasury/src/lib.rs`
- `contracts/protocol/stellar/contracts/message-libs/treasury/src/treasury.rs`
- `contracts/protocol/stellar/contracts/message-libs/treasury/src/storage.rs`
- `contracts/protocol/stellar/contracts/workers/dvn/src/lib.rs`
- `contracts/protocol/stellar/contracts/workers/dvn/src/dvn.rs`

## 2. Exact Initialization / Immutability Path
- `common_macros::generate_lz_contract`
- default `#[lz_contract]` expansion emits:
- `#[soroban_sdk::contract]`
- `#[common_macros::ttl_configurable]`
- `#[common_macros::ttl_extendable]`
- `#[common_macros::ownable]`
- it does **not** emit `#[common_macros::upgradeable]` unless `upgradeable(...)` is explicitly present
- `common_macros::generate_upgradeable_impl`
- emits `impl utils::upgradeable::Upgradeable` or `impl utils::upgradeable::UpgradeableRbac` only when `#[upgradeable]` is present
- `utils::upgradeable::Upgradeable`
- exposes public `upgrade` and `migrate`
- `utils::upgradeable::upgrade`
- calls `env.deployer().update_current_contract_wasm`
- `EndpointV2`
- declared as `#[lz_contract]`
- constructor: `EndpointV2::__constructor`
- init path: `Self::init_owner` + `EndpointStorage::set_eid` + `EndpointStorage::set_native_token`
- no `upgrade` / `migrate` implementation is generated
- `Uln302`
- declared as `#[lz_contract]`
- constructor: `Uln302::__constructor`
- init path: `Self::init_owner` + `UlnStorage::set_endpoint` + `UlnStorage::set_treasury`
- no `upgrade` / `migrate` implementation is generated
- `Treasury`
- declared as `#[lz_contract]`
- constructor: `Treasury::__constructor`
- init path: `Self::init_owner`
- no `upgrade` / `migrate` implementation is generated
- `LzDVN`
- declared as `#[lz_contract(multisig, upgradeable(no_migration))]`
- constructor: `LzDVN::__constructor`
- init path: `multisig::init_multisig` + `init_worker::<Self>` + `DvnStorage::set_vid`
- `upgrade` / `migrate` are intentionally generated here

## 3. One-Time Init Enforcement
- `utils::ownable::OwnableInitializer::init_owner`
- `assert_with_error!(env, !OwnableStorage::has_owner(env), OwnableError::OwnerAlreadySet)`
- applies to:
- `EndpointV2::__constructor`
- `Uln302::__constructor`
- `Treasury::__constructor`
- `utils::multisig::init_multisig`
- `assert_with_error!(env, !MultiSigStorage::has_signers(env), MultiSigError::AlreadyInitialized)`
- applies to:
- `LzDVN::__constructor`
- Core constructor-set instance fields have no second-init helper:
- `EndpointStorage::Eid`
- `EndpointStorage::NativeToken`
- `UlnStorage::Endpoint`
- `UlnStorage::Treasury`
- `DvnStorage::Vid`
- `__constructor` is the constructor entrypoint, not a normal post-deploy admin function

## 4. Practical Upgradeability Analysis
- `EndpointV2`, `Uln302`, and `Treasury` do not opt into `#[upgradeable]`
- consequence:
- no `utils::upgradeable::Upgradeable` impl
- no generated public `upgrade`
- no generated public `migrate`
- no reachable call to `env.deployer().update_current_contract_wasm`
- narrow search over these contract modules only found `__constructor`; no `upgrade`, `migrate`, or `update_current_contract_wasm`
- `LzDVN` differs materially:
- `#[lz_contract(multisig, upgradeable(no_migration))]`
- `common_macros::generate_upgradeable_impl` emits `impl utils::upgradeable::Upgradeable for LzDVN`
- `utils::upgradeable::Upgradeable::upgrade` is protected by `#[only_auth]`
- because `LzDVN` uses `#[multisig]`, `utils::auth::require_auth::<Self>` resolves to self-auth via the DVN custom-account/multisig path
- `utils::upgradeable::Upgradeable::migrate` is also reachable after `upgrade`
- `upgradeable(no_migration)` only supplies a no-op `UpgradeableInternal::__migrate`; it does not remove the upgrade path
- Practical immutability of constructor-set critical addresses:
- `Uln302::endpoint` reads `UlnStorage::Endpoint`
- `Uln302` has no setter for `UlnStorage::Endpoint`
- `Uln302` has no setter for `UlnStorage::Treasury`
- `EndpointStorage::Eid` and `EndpointStorage::NativeToken` are set in `EndpointV2::__constructor` and have no setter
- Treasury mutability that does **not** equal upgradeability:
- `Treasury::set_native_fee_bp`
- `Treasury::set_fee_enabled`
- `Treasury::set_zro_fee_lib`
- these change runtime config, but they do not expose `upgrade`, `migrate`, or constructor re-entry
- same distinction applies to Endpoint/ULN config setters

## 5. Strongest Real Candidate Issues
- No real candidate survived for the tested invariant set `Endpoint is immutable / ULN is immutable / Treasury is immutable`
- The only contract in the reviewed set with an actual upgrade path is `LzDVN`
- That path is explicit at the source level, not macro-hidden:
- `#[lz_contract(multisig, upgradeable(no_migration))]`
- No source-level safe-looking macro combination on `EndpointV2`, `Uln302`, or `Treasury` silently expands into upgrade reachability

## 6. Refuted Concerns
- Re-initialization of `EndpointV2`, `Uln302`, or `Treasury`
- killed by:
- `OwnableInitializer::init_owner`
- constructor-only `__constructor`
- no public wrapper exposing `init_owner`
- Second initialization with different privileged values
- killed by:
- `OwnableStorage::has_owner`
- no second constructor reachability
- Upgrade path reachability on `EndpointV2`, `Uln302`, `Treasury`
- killed by:
- absence of `#[upgradeable]`
- absence of generated `impl utils::upgradeable::Upgradeable`
- no `upgrade` / `migrate` methods in these contract modules
- Storage-flag bypass for upgrades on immutable contracts
- killed by:
- no `UpgradeableStorage::Migrating` surface is reachable because `Upgradeable` is not implemented there
- Macro-generated auth gap
- killed by:
- `common_macros::generate_lz_contract` only emits `#[common_macros::upgradeable]` when explicitly requested
- `common_macros::prepend_only_auth_check` only prepends `utils::auth::require_auth::<Self>` to functions that already exist
- there are no upgrade functions to protect on `EndpointV2`, `Uln302`, or `Treasury`
- Owner/admin-only migration path that effectively acts as upgradeability on immutable contracts
- killed by:
- no `migrate` export
- no direct `update_current_contract_wasm`
- mutable config methods like `Treasury::set_zro_fee_lib`, `EndpointV2::set_zro`, and ULN config setters are explicit config surfaces, not hidden code-replacement paths
- Unequal protection among the immutable-set contracts
- `EndpointV2`, `Uln302`, and `Treasury` are equally protected against wasm upgrade reachability
- `LzDVN` is the explicit outlier by design

## 7. Verdict
- No real issue found

## 8. If A Candidate Exists, Exact Broken Invariant
- None
