# Title

`EndpointV2::pay_messaging_fees` settles and refunds against total endpoint balance instead of current-send payment

# Summary

`EndpointV2::send` calls `EndpointV2::pay_messaging_fees` after `SendLibClient::send` returns the current message’s `native_fee_recipients` and `zro_fee_recipients`.

`EndpointV2::pay_messaging_fees` does not measure what the current sender contributed for the current send. It reads `TokenClient::balance(&env.current_contract_address())` for native fees and `zro_client.balance(&env.current_contract_address())` for ZRO fees, pays the current recipients from that total balance, and then refunds the entire post-payment remainder to the current `refund_address`.

Executed native and ZRO tests show this breaks message-local accounting whenever `EndpointV2` already holds ambient balance before the current `send`. In that state, the current send can settle against prior endpoint-held value, and the leftover remainder is routed to the current `refund_address`. In prefunded/direct-endpoint flows, another sender can also consume that prefunded balance first and make the prefunder’s later direct `EndpointV2::send` fail.

This claim is narrow:
- ambient native or ZRO endpoint balance must already exist
- the proven griefing variant is limited to prefunded/direct-endpoint flows
- this is not a blanket claim against all atomic `OAppSender::__lz_send` integrations

# Root Cause

In `contracts/protocol/stellar/contracts/endpoint-v2/src/endpoint_v2.rs`:
- `EndpointV2::send` calls `EndpointV2::pay_messaging_fees` at lines 77-79
- `EndpointV2::pay_messaging_fees` starts at line 244
- native fee sufficiency is derived from `native_token_client.balance(&this_contract)` at line 256
- all remaining native balance is refunded to `refund_address` at lines 270-271
- ZRO fee sufficiency is derived from `zro_client.balance(&this_contract)` at line 283
- all remaining ZRO balance is refunded to `refund_address` at lines 299-300

The accounting mistake is using `EndpointV2`’s total token holdings as the current message’s supplied fee. The function does not snapshot pre-send balances, compute the current sender’s payment delta, or track sender-scoped deposits before refunding.

# Impact

- Message-local accounting break:
  the current `EndpointV2::send` can succeed based on ambient endpoint balance rather than value attributable to the current send
- Refund coupling:
  after paying the current message’s recipients, the entire residual native/ZRO balance is transferred to the current `refund_address`
- Prefunded/direct-endpoint griefing:
  if a user pre-funds `EndpointV2` and sends later, another sender can consume that balance first; the prefunder’s later direct `EndpointV2::send` then fails

What is proven:
- native path: later failure is `EndpointError::InsufficientNativeFee`
- ZRO path: later failure is `EndpointError::ZeroZroFee` after the prior prefunded ZRO balance is fully drained

# Internal Preconditions

- `EndpointV2::send` is called
- `SendLibClient::send` returns fee recipients for the current message
- `EndpointV2::pay_messaging_fees` is reached
- `EndpointV2` already holds ambient native or ZRO balance before the current `send`
- for ZRO, `EndpointV2::zro` is configured and `MessagingParams.pay_in_zro == true`

# External Preconditions

- at least one prior transfer or prefunding action places native or ZRO balance into `EndpointV2` before the current `send`
- for the griefing variant, the prefunder relies on that pre-existing direct endpoint balance in a later transaction instead of atomically funding and sending in one isolated flow

# Attack Path

1. User A transfers native or ZRO to `EndpointV2` before calling `EndpointV2::send`.
2. User B calls `EndpointV2::send` with `refund_address = user_b`.
3. `SendLibClient::send` returns the current message’s fee recipients.
4. `EndpointV2::pay_messaging_fees` reads `native_token_client.balance(&this_contract)` or `zro_client.balance(&this_contract)` instead of current-send-local payment.
5. `EndpointV2::pay_messaging_fees` pays the current recipients from that total endpoint balance.
6. `EndpointV2::pay_messaging_fees` transfers the entire remaining balance to `user_b`’s `refund_address`.
7. If User A later calls direct `EndpointV2::send` relying on the prefunded balance, the later call fails because the earlier sender already consumed the shared endpoint balance.

# Proof

Executed proof artifacts:

- `test_send_uses_ambient_native_balance_and_refunds_remainder_to_current_caller`
  proves `EndpointV2::send` can consume prefunded native balance belonging to a prior endpoint balance, pay the current native fee recipient, refund the remaining native balance to the current `refund_address`, and end with zero native balance left at `EndpointV2`

- `test_send_can_consume_prefunded_native_balance_before_prefunder_calls`
  proves one sender can consume prefunded native balance first and make the prefunder’s later direct `EndpointV2::send` fail with `EndpointError::InsufficientNativeFee`

- `test_pay_native_fees_with_refund`
  proves `EndpointV2::pay_messaging_fees` itself refunds remaining native endpoint balance to the provided `refund_address`

- `test_send_uses_ambient_zro_balance_and_refunds_remainder_to_current_caller`
  proves `EndpointV2::send` can consume prefunded ZRO balance belonging to a prior endpoint balance, pay the current ZRO fee recipient, refund the remaining ZRO balance to the current `refund_address`, and end with zero ZRO balance left at `EndpointV2`

- `test_send_can_consume_prefunded_zro_balance_before_prefunder_calls`
  proves one sender can consume prefunded ZRO balance first and make the prefunder’s later direct `EndpointV2::send` fail with `EndpointError::ZeroZroFee`

- `test_pay_zro_fees_with_refund`
  proves `EndpointV2::pay_messaging_fees` itself refunds remaining ZRO endpoint balance to the provided `refund_address`

# Why This Is More Than Expected Pooled Accounting

Expected pooled accounting could explain paying recipients from a shared balance.

It does not explain refunding the entire residual contract balance to the current `refund_address`.

`EndpointV2::pay_messaging_fees` does exactly that:
- native path: lines 256 and 270-271
- ZRO path: lines 283 and 299-300

The executed native and ZRO `EndpointV2::send` tests show the current send can zero out prior endpoint-held balance and route the leftover remainder to the current caller’s chosen `refund_address`. That is not current-message-isolated accounting.

# Strongest Counterargument

The intended integration path is atomic fee payment followed by `EndpointV2::send`, so ambient endpoint balance may be uncommon in practice. If integrators always transfer the exact fee immediately before `send` and do not rely on prefunded/direct-endpoint balances, the proven bug may have limited reach.

# Why The Counterargument Fails

It narrows reach, but it does not remove the bug.

The contract code still:
- checks fee sufficiency against total endpoint balance
- pays the current message from that shared balance
- refunds the entire remainder to the current `refund_address`

The executed tests prove this behavior on both native and ZRO paths. So the surviving claim is not “all integrations are broken”; it is that any integration or operational flow that allows ambient endpoint balance before `EndpointV2::send` loses message-local accounting isolation and refund isolation.

# Recommended Mitigation

- make `EndpointV2::pay_messaging_fees` settle only against value attributable to the current send
- snapshot starting native/ZRO balances and use only the positive delta introduced for the current send
- or pass explicit current-send payment amounts into `EndpointV2::pay_messaging_fees`
- refund only the current sender’s overpayment, never the contract’s total residual balance

# Affected Files / Functions

- `contracts/protocol/stellar/contracts/endpoint-v2/src/endpoint_v2.rs`
  - `EndpointV2::send`
  - `EndpointV2::pay_messaging_fees`
