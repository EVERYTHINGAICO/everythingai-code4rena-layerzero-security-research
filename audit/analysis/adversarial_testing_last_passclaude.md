# Adversarial Testing — Last Pass

**Date**: 2026-04-05  
**Scope**: packet_codec_v1, buffer_reader/writer, worker_options, send_uln (pay_messaging_fees via code review only)  
**Repo**: `2026-04-layerzero` @ `faf1c699c0c204832980b67e56ce6056e032d9ce`

---

## Tests Added

### Test File 1: `message-lib-common/src/tests/packet_codec_v1/adversarial_roundtrip.rs`

3 tests targeting signed/unsigned confusion and endianness correctness at numeric boundaries.

| Test | Scenario | Result |
|------|----------|--------|
| `test_full_packet_roundtrip_with_msb_set_values` | Full encode→decode with nonce=0x8000000000000001, src_eid=0x80000001, dst_eid=0xFFFFFFFE, sender=[0x80;32], receiver=[0xFF;32]. Verifies header, GUID, and message survive. | **PASS** |
| `test_encode_decode_nonce_sweep_adversarial_boundaries` | Property-style sweep of 10 adversarial nonce values (0, 1, 0xFF, 0xFFFF, u32::MAX, u32::MAX+1, MSB-only, i64::MAX, u64::MAX-1, u64::MAX). Encode→decode roundtrip for each. | **PASS** |
| `test_full_packet_roundtrip_all_zeros` | All-zero nonce, eids, sender, receiver. Verifies no sentinel-value confusion. | **PASS** |

### Test File 2: `message-lib-common/src/tests/worker_options/adversarial_options.rs`

5 tests targeting malicious cross-chain option parsing.

| Test | Scenario | Result |
|------|----------|--------|
| `test_type3_option_size_exceeds_remaining_buffer_panics` | option_size=200 but only 2 bytes of data. Must panic (BufferReaderError::InvalidLength #1000). | **PASS** |
| `test_type3_option_size_u16_max_panics` | option_size=65535 (u16::MAX) with 1 byte of data. Must panic cleanly. | **PASS** |
| `test_type3_dvn_option_max_dvn_idx_succeeds` | DVN option with dvn_idx=255 (u8::MAX). Verifies Map<u32,Bytes> handles large key values. | **PASS** |
| `test_legacy_type2_minimum_receiver_1_byte_left_padded` | Legacy type 2 with 1-byte receiver. Verifies left-padding produces correct 32-byte output. | **PASS** |
| `test_type3_trailing_garbage_after_valid_option_panics` | Valid option + 1 trailing garbage byte (worker_id=0). Must panic. | **PASS** |

### Test File 3: `utils/src/tests/adversarial_buffer.rs`

9 tests targeting buffer_reader boundary conditions and overflow protection.

| Test | Scenario | Result |
|------|----------|--------|
| `test_read_exact_buffer_length_succeeds` | Read exactly buffer.len() bytes from pos=0. | **PASS** |
| `test_read_one_past_end_panics` | Read buffer.len()+1 bytes. Must panic. | **PASS** |
| `test_sequential_reads_then_one_more_panics` | 3 sequential reads exhausting buffer, then 1 more byte. | **PASS** |
| `test_seek_to_end_then_read_zero_bytes_succeeds` | Seek to end, read 0 bytes (edge case). | **PASS** |
| `test_seek_past_buffer_end_panics` | Seek to position > buffer.len(). Must panic. | **PASS** |
| `test_rewind_past_zero_panics` | Rewind more than current position. Must panic. | **PASS** |
| `test_read_bytes_overflow_is_caught` | pos=10, len=u32::MAX-5. Tests that pos+len integer overflow panics. | **PASS** |
| `test_empty_buffer_read_zero_succeeds` | Empty buffer, read 0 bytes. | **PASS** |
| `test_empty_buffer_read_one_panics` | Empty buffer, read 1 byte. Must panic. | **PASS** |

---

## Commands Run

```bash
# Build & run adversarial tests (message-lib-common)
cargo test -p message-lib-common adversarial
# Result: 8 passed, 0 failed

# Build & run adversarial tests (utils)
cargo test -p utils adversarial
# Result: 9 passed, 0 failed

# Full regression (message-lib-common)
cargo test -p message-lib-common
# Result: 67 passed, 0 failed (no regressions)

# Full regression (utils)
cargo test -p utils
# Result: 247 passed, 0 failed (no regressions)
```

---

## Pass/Fail Summary

| Crate | Adversarial Tests | Full Suite | Regressions |
|-------|-------------------|------------|-------------|
| message-lib-common | 8/8 PASS | 67/67 PASS | None |
| utils | 9/9 PASS | 247/247 PASS | None |
| **Total** | **17/17 PASS** | **314/314 PASS** | **None** |

---

## Fuzz Target (Property-style)

`test_encode_decode_nonce_sweep_adversarial_boundaries` serves as a manual property test, sweeping 10 carefully chosen boundary nonce values through encode→decode roundtrip. All 10 values survived intact. A future proptest/cargo-fuzz harness could expand this to random nonce/eid combinations, but the boundary values tested here cover the highest-risk region (MSB transitions, u32↔u64 boundaries, zero, max).

---

## New Serious Candidate

**None found.** All adversarial scenarios were handled correctly by the existing code.

---

## What Got Strengthened

1. **packet_codec_v1 encode/decode**: Confirmed no signed/unsigned confusion at MSB boundaries. Nonce sweep covers all byte-width transitions (u8→u16→u32→u64). All-zero and all-max roundtrips clean. **Hypothesis VH-09 (buffer reader OOB) and codec truncation concerns are KILLED.**

2. **worker_options parsing**: Confirmed that malicious option_size values (exceeding buffer, u16::MAX) are caught by BufferReader bounds checking before any data is processed. Trailing garbage after valid options is also caught. DVN index at u8::MAX works correctly. **The worker_options parser is robust against crafted cross-chain inputs.**

3. **buffer_reader bounds checking**: All boundary conditions (exact-length, one-past-end, sequential exhaustion, seek/rewind limits) produce clean panics with correct error codes. **Integer overflow in `pos + len` is caught** — verified that both test profile (debug overflow checks) and release profile (`overflow-checks = true` in workspace Cargo.toml) protect against wrap-around bypass of the `buffer.len() >= end` assertion. This is defense-in-depth that holds.

## What Got Killed

| Hypothesis | Status | Evidence |
|-----------|--------|----------|
| VH-09: Buffer reader OOB | **KILLED** | 9 adversarial tests confirm all boundary conditions panic correctly. overflow-checks=true in release profile prevents wrap-around. |
| Packet codec signed/unsigned confusion | **KILLED** | MSB-set values (0x80...) roundtrip cleanly. No truncation at any byte-width boundary. |
| Worker options buffer overread via crafted option_size | **KILLED** | BufferReader::read_bytes panics before any data is read when option_size exceeds buffer. |

## What Was NOT Tested (Out of Scope for Unit Tests)

1. **pay_messaging_fees**: Requires full contract deployment with TokenClient mocking. Code review confirms: balance-based fee detection is sound (balance read → iterate recipients → assert sufficient → transfer → refund remainder). The front-running concern (balance changes between quote and execution) is inherent to the balance-sniffing pattern but is mitigated by Soroban's atomic transactions — no state change between balance read and transfers within a single tx. **No new candidate from code review.**

2. **send_uln cross-contract flows**: assign_executor and assign_dvns require deployed DVN/executor contracts. The sender C-address validation (`matches!(packet.sender.to_payload(), Some(AddressPayload::ContractIdHash(_)))`) was verified by reading the code — it correctly rejects G-addresses. Unit-testable paths were covered via worker_options and packet_codec tests.

---

## Files Modified (Test-Only)

| File | Action |
|------|--------|
| `message-lib-common/src/tests/packet_codec_v1/adversarial_roundtrip.rs` | **Created** — 3 tests |
| `message-lib-common/src/tests/packet_codec_v1/mod.rs` | **Modified** — added `mod adversarial_roundtrip` |
| `message-lib-common/src/tests/worker_options/adversarial_options.rs` | **Created** — 5 tests |
| `message-lib-common/src/tests/worker_options/mod.rs` | **Modified** — added `mod adversarial_options` |
| `utils/src/tests/adversarial_buffer.rs` | **Created** — 9 tests |
| `utils/src/tests/mod.rs` | **Modified** — added `mod adversarial_buffer` |
