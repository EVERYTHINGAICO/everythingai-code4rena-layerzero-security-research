# Candidate Validation — ULN Config Merge Weakening

## 1. Hypothesis Under Test
`OAppUlnConfig::apply_default_config` in `types.rs` may combine defaults and overrides so that the effective ULN verification requirements become weaker than intended.

## 2. Relevant Config Structures
`types::UlnConfig`:
- `confirmations: u64`
- `required_dvns: Vec<Address>`
- `optional_dvns: Vec<Address>`
- `optional_dvn_threshold: u32`

`types::OAppUlnConfig`:
- `use_default_confirmations: bool`
- `use_default_required_dvns: bool`
- `use_default_optional_dvns: bool`
- `uln_config: UlnConfig`

Storage:
- `UlnStorage::DefaultSendUlnConfigs`
- `UlnStorage::DefaultReceiveUlnConfigs`
- `UlnStorage::OAppSendUlnConfigs`
- `UlnStorage::OAppReceiveUlnConfigs`

Callers that consume the effective config:
- `Uln302::quote_dvns`
- `Uln302::assign_dvns`
- `Uln302::decode_packet_header_with_config`
- `Uln302::verifiable_internal`

## 3. Exact Merge / Resolution Logic
Default validation:
- `UlnConfig::validate_default_config`
- `UlnConfig::validate_required_dvns`
- `UlnConfig::validate_optional_dvns`
- `UlnConfig::validate_at_least_one_dvn`

OApp override validation:
- `OAppUlnConfig::validate_oapp_config`

Effective config derivation:
- `OAppUlnConfig::apply_default_config`
- `IReceiveUln302::effective_receive_uln_config`
- `ISendUln302::effective_send_uln_config`

Persistence paths:
- `Uln302::set_send_uln_config`
- `Uln302::set_receive_uln_config`
- `IMessageLib::set_config`
- `EndpointV2::set_config`

Auth boundary:
- `EndpointV2::set_config` calls `Self::require_oapp_auth(env, caller, oapp)` before `MessageLibClient::set_config`
- weaker OApp config can only be installed by the OApp or its delegate
- weaker default config can only be installed by ULN owner through `ISendUln302::set_default_send_uln_configs` or `IReceiveUln302::set_default_receive_uln_configs`

Merge semantics in `OAppUlnConfig::apply_default_config`:
- `confirmations`: choose exactly one of `{ default.confirmations, custom.confirmations }`
- `required_dvns`: choose exactly one of `{ default.required_dvns, custom.required_dvns }`
- `optional_dvns` and `optional_dvn_threshold`: choose exactly one pair of `{ default.optional_dvns, default.optional_dvn_threshold }` or `{ custom.optional_dvns, custom.optional_dvn_threshold }`

Killed cases:
- no additive union of DVN lists
- no partial threshold-only override
- no partial optional-list override with default threshold
- no partial required-list append/subtract merge

Validation that blocks malformed partial overrides:
- if `use_default_confirmations == true`, `validate_oapp_config` requires `uln_config.confirmations == 0`
- if `use_default_required_dvns == true`, `validate_oapp_config` requires `uln_config.required_dvns.is_empty()`
- if `use_default_optional_dvns == true`, `validate_oapp_config` requires `uln_config.optional_dvns.is_empty()` and `uln_config.optional_dvn_threshold == 0`
- after storage write, `set_send_uln_config` and `set_receive_uln_config` immediately call `effective_*_uln_config`
- `effective_*_uln_config` then calls `UlnConfig::validate_at_least_one_dvn`
- invalid effective configs revert the transaction; they do not persist

## 4. Effective Security Properties After Merge
What can become weaker:
- `confirmations` can be lower than the default
- `required_dvns` can be smaller than the default
- `optional_dvn_threshold` can be smaller than the default
- an OApp can replace default DVNs with a weaker custom set

Why that is not a merge bug:
- every weakening above requires `use_default_* == false` for the affected field group
- `apply_default_config` does not silently lower anything; it applies the exact selected branch
- `optional_dvns` and `optional_dvn_threshold` move together, so threshold semantics cannot degrade from mixed-source mismatch
- `effective_send_uln_config` and `effective_receive_uln_config` use the merged config directly; there is no later hidden normalization that would further lower requirements

Receive-side enforcement:
- `Uln302::decode_packet_header_with_config` -> `IReceiveUln302::effective_receive_uln_config`
- `Uln302::verifiable_internal` requires `all_required_verified`
- `Uln302::verifiable_internal` also requires `optional_threshold_met`
- `Uln302::verified` compares each stored confirmation count against the merged `confirmations`

Send-side enforcement:
- `Uln302::quote_dvns` and `Uln302::assign_dvns` iterate the merged DVN set and pass the merged `confirmations` to each DVN

## 5. Strongest Real Weakening Scenario
Authorized OApp downgrade:
- call `EndpointV2::set_config`
- route to `Uln302::set_send_uln_config` or `Uln302::set_receive_uln_config`
- set `use_default_confirmations = false` with `uln_config.confirmations = 0`
- set `use_default_required_dvns = false` with a smaller `required_dvns`
- set `use_default_optional_dvns = false` with a smaller optional quorum

Result:
- `effective_send_uln_config` or `effective_receive_uln_config` is weaker than the default

Why this does not confirm the hypothesis:
- the weaker config is exactly the caller-specified config
- the weakening is not caused by accidental merge interaction
- `EndpointV2::set_config` requires OApp auth

Most plausible “surprising” operator mistake:
- operator expects `use_default_required_dvns = false` to add to the default list
- `apply_default_config` instead replaces the entire required set

Why this still does not confirm the hypothesis:
- `OAppUlnConfig` names the semantics explicitly as `use_default_*`
- `validate_oapp_config` forces ignored custom fields to be empty/zero
- the code never advertises additive merge semantics

## 6. Strongest Counterargument
The hypothesis dies on exact replacement semantics:
- `OAppUlnConfig::apply_default_config` is branch selection, not field blending
- `required_dvns` comes wholly from one side
- `optional_dvns` and `optional_dvn_threshold` come wholly from one side
- `confirmations` comes wholly from one side

The code that kills threshold-mismatch weakening:
- `OAppUlnConfig::validate_oapp_config`
- `OAppUlnConfig::apply_default_config`

The code that kills malformed effective configs:
- `UlnConfig::validate_default_config`
- `UlnConfig::validate_required_dvns`
- `UlnConfig::validate_optional_dvns`
- `UlnConfig::validate_at_least_one_dvn`
- `Uln302::set_send_uln_config`
- `Uln302::set_receive_uln_config`
- `ISendUln302::effective_send_uln_config`
- `IReceiveUln302::effective_receive_uln_config`

## 7. Verdict
Refuted

`types::OAppUlnConfig::apply_default_config` can produce an effective ULN config weaker than the default only when an authorized actor explicitly selects weaker custom values for that field group. The merge logic does not silently dilute DVN membership, lower thresholds through mixed-source composition, or reduce confirmations by accident.

## 8. If Confirmed, Broken Invariant
Not applicable.
