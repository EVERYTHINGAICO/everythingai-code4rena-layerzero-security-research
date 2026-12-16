# Proof Pack — pay_messaging_fees Ambient Balance Accounting

## 1. Candidate Statement
`EndpointV2::pay_messaging_fees` settles native/ZRO send fees from `EndpointV2`'s total token balances, not from value attributable to the current send.

Narrow claim:
- message-local accounting break
- ambient-balance-dependent subsidization
- refund misattribution
- cross-user griefing only for prefunded/direct-endpoint flows

## 2. Exact Root Cause Links
Primary root cause:
- `contracts/protocol/stellar/contracts/endpoint-v2/src/endpoint_v2.rs:244`
  - `EndpointV2::pay_messaging_fees`
- `contracts/protocol/stellar/contracts/endpoint-v2/src/endpoint_v2.rs:256`
  - `let mut native_fee_supplied = native_token_client.balance(&this_contract);`
- `contracts/protocol/stellar/contracts/endpoint-v2/src/endpoint_v2.rs:270`
  - refunds all remaining native balance to `refund_address`
- `contracts/protocol/stellar/contracts/endpoint-v2/src/endpoint_v2.rs:283`
  - `let mut zro_fee_supplied = zro_client.balance(&this_contract);`
- `contracts/protocol/stellar/contracts/endpoint-v2/src/endpoint_v2.rs:299`
  - refunds all remaining ZRO balance to `refund_address`

Send-path entry:
- `contracts/protocol/stellar/contracts/endpoint-v2/src/endpoint_v2.rs:63`
  - `EndpointV2::send`
- `contracts/protocol/stellar/contracts/endpoint-v2/src/endpoint_v2.rs:74`
  - receives `FeesAndPacket { native_fee_recipients, zro_fee_recipients, .. }`
- `contracts/protocol/stellar/contracts/endpoint-v2/src/endpoint_v2.rs:79`
  - calls `EndpointV2::pay_messaging_fees`

Current-message recipient construction:
- `contracts/protocol/stellar/contracts/message-libs/uln-302/src/send_uln.rs:60`
  - `Uln302::send`
- `contracts/protocol/stellar/contracts/message-libs/uln-302/src/send_uln.rs:67`
  - `Uln302::assign_executor`
- `contracts/protocol/stellar/contracts/message-libs/uln-302/src/send_uln.rs:77`
  - `Uln302::assign_dvns`
- `contracts/protocol/stellar/contracts/message-libs/uln-302/src/send_uln.rs:92`
  - `Uln302::quote_treasury`
- `contracts/protocol/stellar/contracts/message-libs/uln-302/src/send_uln.rs:113`
  - returns explicit fee recipients only; no balance accounting here

Non-root-cause fee math:
- `contracts/protocol/stellar/contracts/message-libs/treasury/src/treasury.rs:117`
  - `Treasury::get_fee`
- computes fee from `total_native_fee`, `native_fee_bp`, `fee_enabled`, `zro_fee_lib`
- no treasury-side balance dependence

## 3. Minimal Preconditions
Required:
- `EndpointV2::send` is callable
- `SendLibClient::send` returns non-negative `FeeRecipient` amounts
- `EndpointV2` already holds native or ZRO balance not attributable exclusively to the current send

Not required:
- no malformed library behavior
- no treasury mispricing
- no special `worker_options` behavior

Weakest precondition set that still proves the bug:
- one prior/direct transfer of native tokens into `EndpointV2`
- one later `EndpointV2::send` call by another sender

## 4. Minimal Reproducible Scenario
Native path, using existing endpoint test harness and `MockSendLib`:

1. `TestSetup::setup_default_send_lib(dst_eid=2, native_fee=20, zro_fee=0)`
2. user A calls `TestSetup::fund_endpoint_with_native(&prefunder, 100)`
3. user B calls `EndpointV2::send` with:
   - no new native funding
   - `refund_address = user_b_refund`
4. `MockSendLib::send` returns `native_fee_recipients = [FeeRecipient { to: fee_recipient, amount: 20 }]`
5. `EndpointV2::pay_messaging_fees` reads `native_token_client.balance(&this_contract) == 100`
6. `EndpointV2::pay_messaging_fees` pays 20 to `fee_recipient`
7. `EndpointV2::pay_messaging_fees` refunds 80 to `user_b_refund`

What this proves:
- current send succeeded without current-message-local funding
- recipient payment and refund were coupled to pre-existing endpoint balance
- `refund_address` received value not attributable to the current sender

Prefunding/direct-endpoint griefing variant:
1. user A pre-funds `EndpointV2` with exactly 50 native
2. user B sends first, consuming that 50 via `EndpointV2::pay_messaging_fees`
3. user A then calls `EndpointV2::send` without re-funding
4. user A gets `EndpointError::InsufficientNativeFee`

## 5. Best Available Proof Form
Best form available in this repo:
- runnable endpoint tests

Proof artifact added:
- `contracts/protocol/stellar/contracts/endpoint-v2/src/tests/endpoint_v2/send.rs`
  - `test_send_uses_ambient_native_balance_and_refunds_remainder_to_current_caller`
  - `test_send_can_consume_prefunded_native_balance_before_prefunder_calls`

Why this is the best proof form:
- it exercises `EndpointV2::send`
- it exercises `EndpointV2::pay_messaging_fees`
- it avoids unrelated ULN complexity by using the existing `MockSendLib`
- the root cause is in endpoint accounting, so mock send-lib coverage is sufficient

Test execution status during this pass:
- exact command executed:
  - `cargo test -p endpoint-v2 test_send_can_consume_prefunded_native_balance_before_prefunder_calls -- --nocapture`
  - result: passed
- exact command executed:
  - `cargo test -p endpoint-v2 test_send_uses_ambient_native_balance_and_refunds_remainder_to_current_caller -- --nocapture`
  - result: passed

So the proof is:
- runnable in-repo test artifact: yes
- both targeted regression tests executed successfully in this pass: yes

## 6. What Is Still Unproven
Still not fully proven in this pass:
- a symmetric executed ZRO PoC, though the same root cause exists at `EndpointV2::pay_messaging_fees` lines 275-301

Remaining weakness in the candidate:
- ambient endpoint balance must already exist
- strongest practical impact depends on whether direct endpoint prefunding or stray endpoint balances are realistic in production

What is now proven by executed tests:
- the accounting bug itself
- a sender can consume another user’s prefunded native endpoint balance and make the prefunder’s later direct `EndpointV2::send` fail with `EndpointError::InsufficientNativeFee`
- a sender can trigger a send using pre-existing native endpoint balance and route the post-payment remainder to the current `refund_address`
- native-fee settlement and refunding are not isolated to current-message contribution

## 7. Whether Submission Is Justified
Yes, but only as a narrow claim

## 8. If Submitted, The Narrowest Safe Claim
`EndpointV2::pay_messaging_fees` uses `EndpointV2`'s total native/ZRO token balances to determine fee sufficiency and refunds, instead of value attributable to the current send. If ambient endpoint balance already exists, the current send can settle against that prior balance and route the post-payment remainder to the current `refund_address`. This supports a narrow finding for message-local accounting failure, ambient-balance-dependent subsidization, and refund misattribution. Cross-user griefing should be stated only for prefunded/direct-endpoint flows.
