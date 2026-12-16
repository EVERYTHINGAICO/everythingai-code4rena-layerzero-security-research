# Adversarial Testing Last Pass

## 1. Existing Relevant Tests Found
- [`send.rs`](UPSTREAM_REPO/2026-04-layerzero/contracts/protocol/stellar/contracts/endpoint-v2/src/tests/endpoint_v2/send.rs): `test_send_uses_ambient_native_balance_and_refunds_remainder_to_current_caller`
- [`send.rs`](UPSTREAM_REPO/2026-04-layerzero/contracts/protocol/stellar/contracts/endpoint-v2/src/tests/endpoint_v2/send.rs): `test_send_can_consume_prefunded_native_balance_before_prefunder_calls`
- [`pay_messaging_fees.rs`](UPSTREAM_REPO/2026-04-layerzero/contracts/protocol/stellar/contracts/endpoint-v2/src/tests/endpoint_v2/pay_messaging_fees.rs): direct `EndpointV2::pay_messaging_fees` ZRO refund and insufficiency coverage
- [`decode_packet_header.rs`](UPSTREAM_REPO/2026-04-layerzero/contracts/protocol/stellar/contracts/message-libs/message-lib-common/src/tests/packet_codec_v1/decode_packet_header.rs): malformed header rejection coverage
- [`split_worker_options.rs`](UPSTREAM_REPO/2026-04-layerzero/contracts/protocol/stellar/contracts/message-libs/message-lib-common/src/tests/worker_options/split_worker_options.rs): base `worker_options::split_worker_options` parsing coverage

## 2. Test Plan Chosen
- `EndpointV2::send`: prove ZRO-path ambient-balance settlement and refund coupling
- `EndpointV2::send`: prove prefunded/direct-endpoint ZRO balance can be consumed before the prefunder’s later call
- `Uln302::quote`: prove truncated Type 3 executor options are rejected, not silently underparsed
- No fuzz/property target added: no existing fuzz harness surfaced quickly; deterministic adversarial tests had higher value

## 3. Tests Added
- [`send.rs`](UPSTREAM_REPO/2026-04-layerzero/contracts/protocol/stellar/contracts/endpoint-v2/src/tests/endpoint_v2/send.rs): `test_send_uses_ambient_zro_balance_and_refunds_remainder_to_current_caller`
- [`send.rs`](UPSTREAM_REPO/2026-04-layerzero/contracts/protocol/stellar/contracts/endpoint-v2/src/tests/endpoint_v2/send.rs): `test_send_can_consume_prefunded_zro_balance_before_prefunder_calls`
- [`quote.rs`](UPSTREAM_REPO/2026-04-layerzero/contracts/protocol/stellar/contracts/message-libs/uln-302/src/tests/send_uln302/quote.rs): `test_quote_with_truncated_type3_executor_option_reverts`

## 4. Commands Executed
- `cargo test -p endpoint-v2 test_send_uses_ambient_zro_balance_and_refunds_remainder_to_current_caller -- --nocapture`
- `cargo test -p endpoint-v2 test_send_can_consume_prefunded_zro_balance_before_prefunder_calls -- --nocapture`
- `cargo test -p uln302 test_quote_with_truncated_type3_executor_option_reverts -- --nocapture`
- Initial development rerun: `cargo test -p endpoint-v2 test_send_can_consume_prefunded_zro_balance_before_prefunder_calls -- --nocapture`
  Result before assertion fix: failed with `left: Error(Contract, #24)` vs asserted `right: Error(Contract, #7)`
  Meaning: drained ZRO balance hits `EndpointError::ZeroZroFee`, not `EndpointError::InsufficientZroFee`

## 5. Results
- `test_send_uses_ambient_zro_balance_and_refunds_remainder_to_current_caller`: passed
  Proves `EndpointV2::send` can settle a ZRO-fee send from ambient endpoint ZRO balance without new ZRO from the current sender, and the leftover ZRO is transferred to the current `refund_address`
- `test_send_can_consume_prefunded_zro_balance_before_prefunder_calls`: passed
  Proves a prefunded/direct-endpoint ZRO balance can be consumed by another sender first, and the prefunder’s later `EndpointV2::send` reverts with `EndpointError::ZeroZroFee` after the ambient balance is drained
- `test_quote_with_truncated_type3_executor_option_reverts`: passed
  Proves truncated Type 3 executor options are rejected in `Uln302::quote` with `BufferReaderError::InvalidLength`

## 6. Any New Serious Candidate
- No

## 7. Candidates Strengthened
- `EndpointV2::pay_messaging_fees` ambient-balance accounting: strengthened
  Native-path proof already existed; these tests extend the same issue to the `EndpointV2::send` ZRO path
  Executed proof now covers message-local accounting break, ambient-balance-dependent subsidization, refund coupling to the current `refund_address`, and prefunded/direct-endpoint griefing on ZRO

## 8. Candidates Killed
- `worker_options` / `send_uln` malformed truncated Type 3 option acceptance: killed
  `Uln302::quote` rejects truncated executor options before any fee attribution or worker-coverage confusion can survive

## 9. If No New Serious Lead Exists, Say So Clearly
- No new serious lead survived this last-pass adversarial testing battery
- The best remaining submission candidate is still `EndpointV2::pay_messaging_fees` ambient-balance accounting
