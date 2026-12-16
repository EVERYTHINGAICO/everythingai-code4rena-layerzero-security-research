# Candidate Validation — DVN Admin/Auth Boundary

## 1. Hypothesis Under Test
`LzDVN::set_admin_by_admin` and related admin-auth paths might bypass the multisig-backed `__check_auth` model in a way that materially weakens DVN security beyond intended role separation.

## 2. Exact Privileged Surface
Direct admin auth via `require_admin_auth::<Self>`:
- `LzDVN::set_admin_by_admin`
- `IDVN::set_dst_config`
- `Worker::set_default_multiplier_bps`
- `Worker::set_deposit_address`
- `Worker::set_supported_option_types`
- `Worker::set_worker_fee_lib`
- `Worker::set_price_feed`

Multisig / self-auth via `#[only_auth]` -> `utils::auth::require_auth::<Self>` -> `env.current_contract_address().require_auth()` -> `LzDVN::__check_auth`:
- `IDVN::execute_transaction`
- `IDVN::set_upgrader`
- `Worker::set_paused`
- `Worker::set_admin`
- `Worker::set_supported_message_lib`
- `Worker::set_allowlist`
- `Worker::set_denylist`
- `MultiSig::set_signer`
- `MultiSig::set_threshold`
- upgrade path validated by `LzDVN::extract_upgrade_calls`

Storage touched by privileged paths:
- `WorkerStorage::Admins`
- `DvnStorage::DstConfig`
- `WorkerStorage::DefaultMultiplierBps`
- `WorkerStorage::DepositAddress`
- `WorkerStorage::SupportedOptionTypes`
- `WorkerStorage::WorkerFeeLib`
- `WorkerStorage::PriceFeed`
- `WorkerStorage::Paused`
- `WorkerStorage::MessageLibs`
- `WorkerStorage::Allowlist`
- `WorkerStorage::Denylist`
- `DvnStorage::Upgrader`
- `MultiSigStorage::Signers`
- `MultiSigStorage::Threshold`
- `DvnStorage::UsedHash`

## 3. Auth Model Matrix
`LzDVN::set_admin_by_admin`:
- auth model: direct admin auth
- check: `require_admin_auth::<Self>(env, caller)`
- multisig required: no
- admin sender signature required: no

`IDVN::set_dst_config`, `Worker::set_default_multiplier_bps`, `Worker::set_deposit_address`, `Worker::set_supported_option_types`, `Worker::set_worker_fee_lib`, `Worker::set_price_feed`:
- auth model: direct admin auth
- check: `require_admin_auth::<Self>`
- multisig required: no
- admin sender signature required: no

`IDVN::execute_transaction`, `IDVN::set_upgrader`, `Worker::set_paused`, `Worker::set_supported_message_lib`, `Worker::set_allowlist`, `Worker::set_denylist`, upgrade flow:
- auth model: self-auth custom account
- check: `LzDVN::__check_auth`
- multisig required: yes via `Self::verify_signatures`
- admin sender signature required: yes via `LzDVN::verify_admin_signature`

`Worker::set_admin`:
- auth model: self-auth custom account
- check: `LzDVN::__check_auth`
- multisig required: yes via `Self::verify_signatures`
- admin sender signature required: no, because `__check_auth` special-cases `set_admin`

`MultiSig::set_signer`, `MultiSig::set_threshold`:
- auth model: self-auth custom account
- check: `multisig::enforce_multisig_auth::<Self>` -> contract self-auth -> `LzDVN::__check_auth`
- multisig required: yes
- admin sender signature required: yes, because these are not `set_admin`

## 4. set_admin_by_admin Walkthrough
Code path:
- `LzDVN::set_admin_by_admin`
- `worker::set_admin_by_admin::<Self>`
- `worker::require_admin_auth::<Self>`
- `worker::set_admin_no_auth::<Self>`

Checks:
- `caller.require_auth()`
- `Self::is_admin(env, caller)`

Bypasses:
- `LzDVN::__check_auth`
- `LzDVN::verify_admin_signature`
- `Self::hash_call_data`
- `DvnStorage::UsedHash`
- `Self::verify_signatures`

State mutation:
- only `WorkerStorage::Admins`

Non-mutations:
- no change to `MultiSigStorage::Signers`
- no change to `MultiSigStorage::Threshold`
- no change to `DvnStorage::UsedHash`
- no arbitrary call execution

## 5. Real Security Asymmetry or Not
Real asymmetry:
- yes

Security-relevant invariant break:
- not shown

Why:
- `WorkerStorage::Admins` is intentionally not governed exclusively by multisig; both `Worker::set_admin` and `LzDVN::set_admin_by_admin` can mutate it.
- The multisig-controlled plane remains separate: `MultiSig::set_signer`, `MultiSig::set_threshold`, `IDVN::execute_transaction`, `IDVN::set_upgrader`, `Worker::set_paused`, `Worker::set_supported_message_lib`, `Worker::set_allowlist`, and `Worker::set_denylist` still require the self-auth path.
- `LzDVN::__check_auth` explicitly treats `set_admin` differently from every other self-call. `test_check_auth_set_admin_bypasses_admin_verification` confirms that this is deliberate parity behavior, not an accidental omission.

Relevant invariants:
- "`MultiSig::set_signer` and `MultiSig::set_threshold` are multisig-controlled" holds.
- "`IDVN::execute_transaction` requires multisig and a current admin sender" holds.
- "`WorkerStorage::Admins` can be changed without multisig quorum" also holds, by design.
- "`DVN is secured through its multisig`" is true only for the self-auth surface, not for all operational configuration.

## 6. Strongest Real Attack Scenario
Compromise one current admin key:
- call `LzDVN::set_admin_by_admin` to add an attacker-controlled admin or remove honest admins
- retain admin-plane control over `IDVN::set_dst_config`, `Worker::set_default_multiplier_bps`, `Worker::set_deposit_address`, `Worker::set_supported_option_types`, `Worker::set_worker_fee_lib`, and `Worker::set_price_feed`
- if desired, remove the last honest admin; `test_set_admin_remove_last_admin` shows this is allowed

Impact boundary:
- no path to `MultiSigStorage::Signers`
- no path to `MultiSigStorage::Threshold`
- no path to `IDVN::execute_transaction`
- no path to `Worker::set_supported_message_lib`
- no path to `Worker::set_allowlist`
- no path to `Worker::set_denylist`
- no path to `Worker::set_paused`

This is privilege persistence inside the admin plane, not takeover of the multisig plane.

## 7. Strongest Counterargument
The hypothesis dies on the actual trust boundary:
- `LzDVN` is not modeled as "all privileged actions are multisig-backed"
- it is modeled as "multisig/self-auth controls owner actions, admin controls operational worker configuration"

Recovery path:
- even if an admin removes every admin from `WorkerStorage::Admins`, the signer quorum can still call `Worker::set_admin` through `LzDVN::__check_auth`
- `__check_auth` explicitly skips `verify_admin_signature` for `set_admin`
- therefore a hostile admin cannot permanently lock the signer quorum out of admin recovery

No auth bypass:
- the direct admin path never reaches `IDVN::execute_transaction`
- the direct admin path never reaches `MultiSig::set_signer` or `MultiSig::set_threshold`
- the direct admin path never weakens `Self::verify_signatures` for DVN multisig approvals

## 8. Verdict
Refuted

The code exposes a deliberate dual-control model:
- direct admin auth for operational worker configuration and admin-list management
- multisig/self-auth for signer governance and owner-grade actions

`LzDVN::set_admin_by_admin` is asymmetric, but it does not break the multisig security boundary. It only exercises authority already delegated to the admin role.

## 9. If Confirmed, Broken Invariant
Not applicable.
