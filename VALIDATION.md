# Validation record

On 2026-12-16, the two targeted native-path tests were rerun against the recorded LayerZero workspace:

```text
cargo test -p endpoint-v2 test_send_uses_ambient_native_balance_and_refunds_remainder_to_current_caller -- --nocapture
test result: ok. 1 passed; 0 failed

cargo test -p endpoint-v2 test_send_can_consume_prefunded_native_balance_before_prefunder_calls -- --nocapture
test result: ok. 1 passed; 0 failed
```

These tests support the narrow native-path accounting claim. They do not establish High or Medium severity, override the official Code4rena report, or prove that every integration path is affected.

