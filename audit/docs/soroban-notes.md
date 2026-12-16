# Soroban-Specific Review Checklist

Reference checklist for Soroban/Stellar-specific behaviors that differ from EVM and require attention during audit.

## 1. Reentrancy Prohibition

- [ ] Verify no contract self-calls exist in any call path
- [ ] Verify Abstract Account pattern correctly avoids reentrancy for DVN
- [ ] Verify Abstract Account pattern correctly avoids reentrancy for Executor (context-only)
- [ ] Verify pull-mode delivery (OApp → Endpoint.clear()) maintains Endpoint accessibility
- [ ] Verify ABA messaging pattern works correctly (OApp receives and sends in same tx)
- [ ] Check for hidden reentrancy-like patterns (e.g., cross-contract callback loops)

## 2. Storage TTL Management

- [ ] Verify all critical storage entries have TTL extension on access
- [ ] Check TTL threshold vs extend_to values for adequacy
- [ ] Verify TTL upper cap enforcement (e.g., 1 year max)
- [ ] Assess griefing vectors via TTL expiration of Endpoint/ULN state
- [ ] Check if `inbound_nonce` and `pending_inbound_nonces` have adequate TTL protection
- [ ] Check if `payload_hash` entries have adequate TTL protection
- [ ] Verify contract instance TTL is managed (common-macros/contract_ttl.rs)
- [ ] Assess cost implications of TTL extension during high-volume periods

## 3. Storage Read Limits (200 per transaction)

- [ ] Verify pending inbound nonce list bounded at 256 entries
- [ ] Assess worst-case storage reads in verify() + insert_and_drain_pending_nonces()
- [ ] Assess worst-case storage reads in clear() path
- [ ] Check if DVN quorum verification stays within 200 read limit
- [ ] Verify no operation can be DoS'd by exhausting read budget

## 4. Address Format (bytes32 ↔ Stellar)

- [ ] Verify bytes32 → C-address conversion correctness in receive_uln.rs
- [ ] Verify contract-first detection logic for native drop / OFT receiver (context-only)
- [ ] Check that M-addresses are correctly excluded
- [ ] Verify sender address validation (only C-addresses allowed in send_uln.rs)
- [ ] Assess address type confusion vectors

## 5. Authentication Model

- [ ] Verify `require_auth()` is called on all expected callers
- [ ] Verify `#[only_auth]` macro generates correct owner/multisig checks
- [ ] Verify `require_oapp_auth()` correctly checks OApp and delegate
- [ ] Verify DVN `__check_auth` validates all 5 security properties:
  - VID match
  - Expiration not passed
  - Admin Ed25519 signature (except set_admin)
  - Hash not replayed
  - M-of-N secp256k1 signatures valid
- [ ] Check that `Context::Contract` validation is sufficient (address + function name)

## 6. Soroban-Specific Crypto

- [ ] Verify `env.crypto().secp256k1_recover()` usage in multisig is correct
- [ ] Verify `env.crypto().ed25519_verify()` usage in DVN admin auth is correct
- [ ] Verify `env.crypto().keccak256()` is used consistently for hashing
- [ ] Check signature malleability considerations for secp256k1

## 7. Token Operations

- [ ] Verify `TokenClient` usage follows Soroban token interface correctly
- [ ] Check balance-based fee detection for manipulation vectors
- [ ] Verify transfer operations handle insufficient balance correctly
- [ ] Check if token operations can panic in ways that DoS the protocol

## 8. Error Handling

- [ ] Verify `assert_with_error!` macro panics correctly (does not silently continue)
- [ ] Check that panics in cross-contract calls are handled appropriately
- [ ] Verify error codes are unique and informative
- [ ] Check that `unwrap()` / `unwrap_or_panic()` calls are on guaranteed-present values

## 9. Data Serialization

- [ ] Verify `contracttype` derived types serialize/deserialize consistently
- [ ] Check XDR serialization used in DVN hash_call_data
- [ ] Verify buffer_reader/writer handle all primitive types correctly
- [ ] Check for endianness assumptions in binary encoding

## 10. Soroban-Specific Gotchas

- [ ] No `msg.sender` equivalent — all auth via `require_auth()`
- [ ] No `block.timestamp` precision guarantees — uses `env.ledger().timestamp()`
- [ ] Transaction atomicity — entire tx succeeds or fails (no partial execution)
- [ ] Contract size limits — check if complex operations approach limits
- [ ] Memory limits — check for unbounded allocations in loops
- [ ] Event emission — verify events don't contain sensitive data
