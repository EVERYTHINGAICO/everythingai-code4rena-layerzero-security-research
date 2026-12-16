# Title

`EndpointV2::pay_messaging_fees` settles sends from ambient endpoint balances instead of current-message payment

# Summary

`EndpointV2::pay_messaging_fees` checks fee sufficiency with `TokenClient::balance(&env.current_contract_address())` for both native and ZRO fees, then refunds the full post-payment remainder to the current `refund_address`.

Because the function does not measure the funds attributable to the current send, any pre-existing native or ZRO balance already held by `EndpointV2` can be used to:
- subsidize an underpaid send,
- refund third-party value to the current `refund_address`,
- and, in prefunded/direct-endpoint flows, be consumed before another sender’s later call.

This is a message-local accounting break. The claim requires ambient endpoint balance to already exist. It is not a blanket claim against all atomic `OAppSender::__lz_send` integrations.

# Root Cause

`EndpointV2::pay_messaging_fees` uses contract-level token balances as the source of truth for “fee supplied”:
- `native_token_client.balance(&this_contract)`
- `zro_client.balance(&this_contract)`

It does not:
- snapshot pre-send balance,
- compute the current sender’s payment delta,
- track sender-specific deposits,
- or bind refunds to the current sender’s actual contribution.

The exact accounting mistake is treating `EndpointV2`’s total token holdings as the current message’s payment.

# Impact

Subsidy theft:
- if `EndpointV2` already holds ambient native or ZRO balance, a sender can provide less than the required fee and still pass if the ambient balance covers the deficit

Refund theft:
- if ambient balance exceeds the current message’s required fee, `EndpointV2::pay_messaging_fees` refunds the leftover value to the current `refund_address`, even when that leftover did not originate from the current sender

Cross-user griefing:
- weaker
- survives for prefunded/direct-endpoint flows where one user transfers tokens to `EndpointV2` before calling `EndpointV2::send` in a later transaction
- does not support a blanket claim against atomic `OAppSender::__lz_send` flows

# Internal Preconditions

- `EndpointV2::send` reaches `EndpointV2::pay_messaging_fees`
- `SendLibClient::send` returns valid `native_fee_recipients` and/or `zro_fee_recipients`
- `EndpointV2` already holds ambient native or ZRO balance not attributable exclusively to the current send

# External Preconditions

At least one of:
- a user directly transferred native or ZRO tokens to `EndpointV2`
- an integration pre-funded `EndpointV2` before calling `EndpointV2::send`
- mistaken token transfers accumulated at `EndpointV2`

Supporting code evidence:
- `EndpointV2::recover_token` exists specifically to recover tokens held by `EndpointV2`
- endpoint tests model fee funding by transferring tokens into `EndpointV2` before `send`

# Attack Path

Refund theft / subsidy theft:
1. native or ZRO tokens already sit at `EndpointV2`
2. attacker calls `EndpointV2::send` for a message whose fee is smaller than the ambient balance, or underpays relative to the required fee
3. `Uln302::send` returns the current message’s fee recipients
4. `EndpointV2::pay_messaging_fees` reads the total endpoint balance with `TokenClient::balance(&this_contract)`
5. recipients are paid from that total balance
6. the leftover balance is transferred to attacker-controlled `refund_address`

Prefunding griefing:
1. user A transfers tokens to `EndpointV2` in advance
2. user B sends first and consumes or refunds that ambient balance away
3. user A’s later direct `EndpointV2::send` can fail with `EndpointError::InsufficientNativeFee` or `EndpointError::InsufficientZroFee`

# Why This Is Not Just Expected Pooled Accounting

Expected pooled accounting would not refund the entire residual endpoint balance to the current `refund_address`.

`EndpointV2::pay_messaging_fees` does exactly that:
- it pays the current message’s recipients
- then transfers all remaining `native_fee_supplied` to `refund_address`
- then transfers all remaining `zro_fee_supplied` to `refund_address` when `pay_in_zro == true`

That behavior is incompatible with a safe pooled-balance model because unrelated endpoint-held value becomes withdrawable by the current sender.

# Strongest Counterargument

The intended integration path is `OAppSender::__lz_send`, which:
- calls `OAppSender::__pay_native`
- calls `OAppSender::__pay_zro`
- then calls `EndpointV2::send`

In that atomic flow, an honest caller paying the quoted amount does not rely on prior ambient balance, so broad cross-user censorship is overstated.

# Why The Counterargument Does Not Kill The Claim

It only weakens the broadest griefing theory.

It does not fix the core bug in `EndpointV2::pay_messaging_fees`:
- fee sufficiency is still checked against `TokenClient::balance(&this_contract)`
- refunds are still based on the endpoint’s total post-payment remainder

So the surviving claim remains:
- if ambient endpoint balance already exists, the current sender can consume it as fee subsidy and/or extract it through `refund_address`

This remains true even if most honest integrations use `OAppSender::__lz_send`.

# Recommended Mitigation

Make `EndpointV2::pay_messaging_fees` settle only against funds attributable to the current send.

Examples:
- snapshot pre-send native and ZRO balances, then use only the positive delta created by the current payment
- or replace ambient-balance accounting with explicit sender-scoped deposit accounting
- refund only the current sender’s overpayment, never the contract’s total residual balance

# Affected Files / Functions

- `UPSTREAM_REPO/2026-04-layerzero/contracts/protocol/stellar/contracts/endpoint-v2/src/endpoint_v2.rs`
  - `EndpointV2::send`
  - `EndpointV2::pay_messaging_fees`
- `UPSTREAM_REPO/2026-04-layerzero/contracts/protocol/stellar/contracts/oapps/oapp/src/oapp_sender.rs`
  - `OAppSender::__lz_send`
  - `OAppSender::__pay_native`
  - `OAppSender::__pay_zro`
- `UPSTREAM_REPO/2026-04-layerzero/contracts/protocol/stellar/contracts/message-libs/uln-302/src/send_uln.rs`
  - `Uln302::send`
  - `Uln302::assign_executor`
  - `Uln302::assign_dvns`
  - `Uln302::quote_treasury`

## Severity Considerations (Non-final)

This goes up if:
- direct `EndpointV2::send` integration or separate pre-funding is realistic in production
- mistaken endpoint token balances are likely to occur and remain recoverable only later
- ambient balances can be meaningfully large

This goes down if:
- all real integrations always use atomic `OAppSender::__lz_send`
- endpoint balances cannot practically accumulate outside the current transaction
- direct endpoint sends are not a supported or realistic integration path in practice
