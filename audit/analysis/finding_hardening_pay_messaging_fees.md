# Finding Hardening — pay_messaging_fees Ambient Balance Accounting

## 1. Candidate Summary
`EndpointV2::pay_messaging_fees` reads:
- `TokenClient::new(env, &Self::native_token(env)).balance(&env.current_contract_address())`
- `TokenClient::new(env, &Self::zro(env).unwrap()).balance(&env.current_contract_address())`

and treats those balances as the current send’s supplied fees.

This is not message-local accounting:
- no payment delta is measured
- no sender-specific balance is tracked
- all remaining balance is refunded to the current `refund_address`

## 2. Exact Call Path
Atomic OApp path:
1. `OAppSender::__lz_send`
2. `OAppSender::__pay_native`
3. `OAppSender::__pay_zro`
4. `EndpointV2::send`
5. `SendLibClient::send`
6. `Uln302::send`
7. `Uln302::assign_executor`
8. `Uln302::assign_dvns`
9. `Uln302::quote_treasury`
10. `EndpointV2::pay_messaging_fees`

Direct endpoint path:
1. external token transfer to `EndpointV2`
2. `EndpointV2::send`
3. `SendLibClient::send`
4. `Uln302::send`
5. `EndpointV2::pay_messaging_fees`

Exact balance read point:
- `EndpointV2::pay_messaging_fees`
- before any recipient transfer
- `let mut native_fee_supplied = native_token_client.balance(&this_contract);`
- `let mut zro_fee_supplied = zro_client.balance(&this_contract);`

## 3. Source of Ambient Funds
Can already exist before current send:

`EndpointV2` mistaken transfers:
- supported by `EndpointV2::recover_token`
- `recover_token` test mints native tokens directly to the endpoint and later recovers them

Direct pre-funding:
- `EndpointV2::send` comment: "OApp sender needs to transfer the fees to the endpoint before sending the message"
- endpoint tests use `TestSetup::fund_endpoint_with_native`
- endpoint tests use `TestSetup::fund_endpoint_with_zro`

Separate pre-fund followed by later failed send:
- if token transfer and `EndpointV2::send` happen in separate transactions, failed `send` does not undo the earlier transfer
- the prefunded balance remains ambient

Successful overpayment through `EndpointV2::send`:
- does not persist as ambient balance
- `EndpointV2::pay_messaging_fees` refunds the full remainder to `refund_address`

Failed atomic `OAppSender::__lz_send` flow:
- weakest source
- if `EndpointV2::send` reverts, the prior `__pay_native` / `__pay_zro` call is in the same transaction flow and should revert with it

`Treasury`:
- not a source
- `Uln302::send` only appends `FeeRecipient { to: treasury_addr, amount: treasury_fee }`
- `Treasury::get_fee` is pure fee computation over `total_native_fee`, `native_fee_bp`, `fee_enabled`, `zro_fee_lib`

## 4. Underpayment Scenario
Minimal native path:
1. native tokens already sit at `EndpointV2`
2. attacker calls `EndpointV2::send`
3. attacker contributes less than current native recipients require, or contributes nothing
4. `Uln302::send` returns valid `native_fee_recipients`
5. `EndpointV2::pay_messaging_fees` reads total endpoint native balance
6. `EndpointError::InsufficientNativeFee` is avoided if ambient balance covers the deficit
7. recipients are paid

Same for ZRO:
1. ZRO already sits at `EndpointV2`
2. attacker calls `EndpointV2::send` with `pay_in_zro == true`
3. `EndpointV2::pay_messaging_fees` uses total endpoint ZRO balance
4. `EndpointError::InsufficientZroFee` is avoided if ambient ZRO covers the deficit

Economic shortfall lands on:
- the owner of mistaken transfers sitting in `EndpointV2`
- users who pre-funded `EndpointV2` separately for later sends
- the endpoint owner, if those balances were recoverable via `EndpointV2::recover_token`

## 5. Refund Misattribution Scenario
Minimal path:
1. ambient native or ZRO is already present at `EndpointV2`
2. attacker initiates a send whose required fees are lower than total ambient balance
3. `EndpointV2::pay_messaging_fees` pays recipients
4. `EndpointV2::pay_messaging_fees` transfers the entire leftover balance to attacker-chosen `refund_address`

Why this is third-party value:
- refund is computed from `balance(&this_contract) - sum(current recipients)`
- no code binds the refund to the current sender’s transfer amount

Strongest example:
- user A mistakenly transfers 100 native tokens to `EndpointV2`
- user B sends a message requiring 20 native tokens
- user B sets `refund_address = user B`
- `EndpointV2::pay_messaging_fees` pays 20 to recipients and refunds 80 to user B

## 6. Cross-User Griefing Scenario
Strong version:
1. user A pre-funds `EndpointV2` in transaction 1
2. user A plans to call `EndpointV2::send` in transaction 2
3. user B sends first and consumes or refunds away the ambient endpoint balance
4. user A’s later `EndpointV2::send` can fail with `EndpointError::InsufficientNativeFee` or `EndpointError::InsufficientZroFee`

Limits:
- this is strongest against direct endpoint integrations or any flow that pre-funds outside the same atomic call
- it is weaker against `OAppSender::__lz_send`, because `__pay_native` / `__pay_zro` and `EndpointV2::send` happen in one call flow

So:
- cross-user griefing survives for prefunded balances
- broad censorship of all correctly integrated OApps does not

## 7. Strongest Counterarguments
Counterargument: pooled endpoint balance is intended
- not supported by refund semantics
- pooled accounting would not refund the entire residual endpoint balance to the current `refund_address`

Counterargument: only trusted actors can create ambient balance
- false
- any address can transfer the native token or ZRO token to `EndpointV2`
- `EndpointV2::recover_token` exists precisely because stray balances can exist

Counterargument: successful sends leave no residue, so no exploitable pool exists
- incomplete
- direct transfers and separate pre-funding still create ambient balance
- failed later sends do not erase a prior separate transfer

Counterargument: only accounting mismatch, no value theft
- false
- refund path can transfer third-party ambient balance to the current `refund_address`

Counterargument: atomic `OAppSender::__lz_send` kills the issue
- only partially
- it weakens the griefing story for honest OApp wrappers
- it does not fix subsidy/refund theft from already-existing endpoint balances
- it does not fix direct endpoint integrations, which the endpoint comment and tests explicitly model

Counterargument: treasury or worker fee logic neutralizes this
- false
- `Uln302::send` computes exact recipients for the current packet
- `Treasury::get_fee` is not balance-based
- the issue is only in `EndpointV2::pay_messaging_fees`

## 8. Survives Judge Attack or Not
Survives

Strongest surviving claim:
- subsidy theft and refund misattribution from ambient endpoint balances are real

What does not survive in strongest form:
- "any later sender can block any exact-payment send"
- for atomic `OAppSender::__lz_send`, a caller who pays the full quoted amount in the same flow does not rely on prior ambient balance

Best hardened framing:
- `EndpointV2::pay_messaging_fees` is exploitable whenever `EndpointV2` already holds native or ZRO balance not attributable exclusively to the current send
- the exploit converts that ambient balance into fee subsidy and/or refund extraction for the current caller

## 9. Provisional Impact Characterization
Primary:
- subsidy theft
- refund theft
- message-local accounting break

Secondary:
- griefing / send failure for prefunded users or integrations that separate funding from `EndpointV2::send`

Not the best framing:
- protocol-wide censorship
- treasury mispricing
- worker fee corruption

## 10. What Still Needs Proof
Already proven by code:
- `EndpointV2::pay_messaging_fees` uses ambient endpoint balances
- refund is the full post-payment remainder
- `EndpointV2::recover_token` confirms stray endpoint balances are expected to exist
- endpoint tests explicitly model pre-funding the endpoint balance before `send`

Still useful to prove in a follow-up PoC:
- a two-user test where user A pre-funds `EndpointV2`, user B sends with `refund_address = user B`, and user B receives user A’s leftover value
- a separate test showing user B can consume ambient prefunding and make user A’s later direct `EndpointV2::send` fail
