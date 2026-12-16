# Send ULN / Worker Options Review

## 1. Files Reviewed
- `contracts/protocol/stellar/contracts/message-libs/uln-302/src/send_uln.rs`
- `contracts/protocol/stellar/contracts/message-libs/message-lib-common/src/worker_options.rs`
- `contracts/protocol/stellar/contracts/message-libs/message-lib-common/src/packet_codec_v1.rs`
- `contracts/protocol/stellar/contracts/message-libs/uln-302/src/types.rs`
- `contracts/protocol/stellar/contracts/message-libs/treasury/src/treasury.rs`
- `contracts/protocol/stellar/contracts/workers/executor/src/executor.rs`
- `contracts/protocol/stellar/contracts/workers/executor-fee-lib/src/executor_fee_lib.rs`
- `contracts/protocol/stellar/contracts/workers/executor-fee-lib/src/executor_option.rs`
- `contracts/protocol/stellar/contracts/workers/dvn-fee-lib/src/dvn_fee_lib.rs`
- `contracts/protocol/stellar/contracts/message-libs/uln-302/src/tests/send_uln302/quote.rs`
- `contracts/protocol/stellar/contracts/message-libs/uln-302/src/tests/send_uln302/send.rs`
- `contracts/protocol/stellar/contracts/message-libs/message-lib-common/src/tests/worker_options/extract_type_3_options.rs`
- `contracts/protocol/stellar/contracts/message-libs/message-lib-common/src/tests/worker_options/split_worker_options.rs`
- `contracts/protocol/stellar/contracts/workers/executor-fee-lib/src/tests/executor_option.rs`

## 2. Exact Option Parsing Path
- `Uln302::quote`
- `Uln302::send`
- `prepare_packet_and_options`
- `worker_options::split_worker_options`
- `worker_options::extract_type_3_options`
- `worker_options::convert_legacy_options`
- `worker_options::append_dvn_option`
- `packet_codec_v1::encode_packet_header`
- `packet_codec_v1::payload_hash`
- Executor-side interpretation:
- `Uln302::quote_executor`
- `Uln302::assign_executor`
- `LzExecutor::get_fee`
- `ExecutorFeeLib::get_fee`
- `decode_executor_options`
- `executor_option::parse_executor_options`
- `next_executor_option`
- `decode_lz_receive_option`
- `decode_native_drop_option`
- `decode_lz_compose_option`
- DVN-side interpretation:
- `Uln302::quote_dvns`
- `Uln302::assign_dvns`
- `LzDVN::get_fee`
- `LzDVN::assign_job`
- `DvnFeeLib::get_fee`

## 3. Fee Attribution Path
- `Uln302::quote`
- `Uln302::quote_executor`
- `Uln302::quote_dvns`
- `Uln302::quote_treasury`
- `Treasury::get_fee`
- `Uln302::send`
- `Uln302::assign_executor`
- `Uln302::assign_dvns`
- `Uln302::quote_treasury`
- `FeesAndPacket { native_fee_recipients, zro_fee_recipients, encoded_packet }`
- Worker-selection source of truth:
- executor: `Uln302::effective_executor_config`
- DVNs: `Uln302::effective_send_uln_config`
- Options do not choose workers
- Options only become per-worker payload bytes passed into already-selected workers

## 4. Worker Selection / Enforcement Analysis
- Executor selection is structural:
- `Uln302::effective_executor_config` selects exactly one executor from config
- `Uln302::quote_executor` and `Uln302::assign_executor` always call that executor
- missing executor options do not omit the executor
- with the real executor path, empty executor options are rejected by `executor_option::parse_executor_options` via `ExecutorFeeLibError::NoOptions`
- DVN selection is structural:
- `Uln302::effective_send_uln_config` selects required and optional DVN addresses
- `Uln302::quote_dvns` and `Uln302::assign_dvns` iterate `required_dvns.iter().chain(optional_dvns.iter())`
- every configured DVN is charged / assigned regardless of whether a matching DVN option exists
- missing DVN options become `bytes!(env)` through `dvn_options.get(idx as u32).unwrap_or(bytes!(env))`
- current DVN implementation treats any non-empty DVN options as invalid:
- `DvnFeeLib::get_fee` requires `params.options.is_empty()`
- result:
- sender cannot omit a required DVN by omitting its option bytes
- sender cannot select a different worker set through option ordering or duplication
- sender can only provide worker-local payload bytes to the already-configured executor/DVNs

## 5. Strongest Real Candidate Issues
- `Worker::set_supported_option_types` / `Worker::get_supported_option_types` are not consulted by `Uln302::quote`, `Uln302::send`, `LzExecutor::get_fee`, or `ExecutorFeeLib::get_fee`
- This does not survive as a concrete vulnerability in the reviewed path:
- malformed executor options still fail in `executor_option::parse_executor_options`
- unknown worker ids still fail in `worker_options::extract_type_3_options`
- required-worker selection still comes from `effective_executor_config` / `effective_send_uln_config`
- no fee under-attribution or worker omission follows from the unused metadata alone
- Out-of-range or unused DVN option indices are silently ignored because `Uln302::quote_dvns` / `Uln302::assign_dvns` only look up indices for configured DVNs
- This does not survive as a concrete vulnerability:
- ignored extra DVN options do not suppress any configured DVN
- configured DVNs are still all charged / assigned
- current `DvnFeeLib::get_fee` rejects non-empty options for any configured DVN that actually receives them

## 6. Refuted Concerns
- Malformed worker options being accepted:
- `worker_options::split_worker_options` rejects too-short inputs
- `worker_options::extract_type_3_options` rejects `option_size == 0`
- `worker_options::extract_type_3_options` rejects unknown `worker_id`
- `worker_options::convert_legacy_options` rejects wrong legacy sizes and overflow
- executor-side malformed option payloads are rejected by:
- `decode_lz_receive_option`
- `decode_native_drop_option`
- `decode_lz_compose_option`
- tests:
- `send_uln302/quote.rs:test_quote_with_bad_options`
- `send_uln302/send.rs:test_send_with_bad_options`
- `message-lib-common/src/tests/worker_options/extract_type_3_options.rs:test_extract_type_3_options_rejects_zero_option_size`
- `message-lib-common/src/tests/worker_options/extract_type_3_options.rs:test_extract_type_3_options_rejects_unknown_worker_id`
- `workers/executor-fee-lib/src/tests/executor_option.rs:test_parse_executor_options_rejects_invalid_lz_receive_payload_length`
- `workers/executor-fee-lib/src/tests/executor_option.rs:test_parse_executor_options_rejects_invalid_native_drop_payload_length`
- `workers/executor-fee-lib/src/tests/executor_option.rs:test_parse_executor_options_rejects_invalid_lz_compose_payload_length`
- Duplicated options creating weaker effective behavior:
- executor duplicates are aggregated upward in `executor_option::parse_executor_options`
- duplicate `lz_receive` increases `total_gas` / `total_value`
- duplicate `lz_compose` increases `num_lz_compose`
- duplicate `ordered execution` only sets `ordered = true`
- DVN duplicates for the same `dvn_idx` are concatenated by `worker_options::append_dvn_option`
- no duplicate path reduces fee or drops a configured worker
- tests:
- `workers/executor-fee-lib/src/tests/executor_option.rs:test_parse_executor_options_accumulates_multiple_lz_receive_gas_and_value`
- `workers/executor-fee-lib/src/tests/executor_option.rs:test_parse_executor_options_counts_multiple_lz_compose`
- Fee under-attribution to required workers:
- killed by `Uln302::quote_dvns` / `Uln302::assign_dvns` iterating every configured DVN, not just those with option bytes
- tests:
- `send_uln302/quote.rs:test_quote_with_missing_dvn_options`
- `send_uln302/send.rs:test_send_with_missing_dvn_options`
- Missing executor options making the system think execution is covered:
- killed on the real executor path by `ExecutorFeeLibError::NoOptions`
- the ULN dummy-worker tests only prove the ULN layer forwards empty bytes; they do not prove the real executor accepts them
- Ambiguous worker selection or omission:
- killed by `Uln302::effective_executor_config` and `Uln302::effective_send_uln_config`
- options never modify these configs
- Parser/quote/send mismatch:
- `Uln302::quote` and `Uln302::send` share `prepare_packet_and_options`
- same `executor_options`, same `dvn_options`, same `packet_header`, same `payload_hash`
- test:
- `send_uln302/send.rs:test_send_derives_from_quote`
- Ordering-sensitive worker assignment:
- executor bytes preserve encounter order through `worker_options::extract_type_3_options`
- DVN bytes preserve per-index encounter order through `worker_options::append_dvn_option`
- cross-worker ordering cannot alter the configured worker set

## 7. Verdict
- No real issue found

## 8. If A Candidate Exists, Exact Broken Assumption
- None
