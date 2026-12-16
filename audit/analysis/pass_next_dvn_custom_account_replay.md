# DVN Custom Account / Replay Review

## 1. Files Reviewed
- `contracts/protocol/stellar/contracts/workers/dvn/src/auth.rs`
- `contracts/protocol/stellar/contracts/workers/dvn/src/dvn.rs`
- `contracts/protocol/stellar/contracts/workers/dvn/src/storage.rs`
- `contracts/protocol/stellar/contracts/utils/src/multisig.rs`
- `contracts/protocol/stellar/contracts/utils/src/auth.rs`
- `contracts/protocol/stellar/contracts/workers/dvn/src/interfaces/dvn.rs`
- `contracts/protocol/stellar/contracts/workers/dvn/src/tests/auth.rs`
- `contracts/protocol/stellar/contracts/utils/src/tests/multisig.rs`

## 2. Exact Auth Path
- `LzDVN::__check_auth`
- `LzDVN::extract_single_self_call`
- `LzDVN::extract_upgrade_calls`
- `LzDVN::verify_admin_signature`
- `LzDVN::hash_call_data`
- `DvnStorage::used_hash`
- `DvnStorage::set_used_hash`
- `MultiSig::verify_signatures`
- `MultiSig::verify_n_signatures`

## 3. Signed Payload Structure
- `TransactionAuthData { vid, expiration, signatures, sender }`
- `Sender::Admin(BytesN<32>, BytesN<64>)`
- `LzDVN::verify_admin_signature` verifies the Ed25519 signature over `signature_payload`
- `LzDVN::hash_call_data` computes the secp256k1 digest as `keccak256(vid || expiration || calls.to_xdr(env))`
- `Call { to, func, args }` is the exact operation body committed into the secp256k1 digest

## 4. Domain Separation / Nonce Binding Analysis
- Same-action replay on the same DVN instance is blocked by `DvnStorage::UsedHash { hash }` in `LzDVN::__check_auth`
- Freshness is bounded by `expiration <= env.ledger().timestamp()` in `LzDVN::__check_auth`
- Operation-type reuse is blocked because `LzDVN::extract_single_self_call` / `LzDVN::extract_upgrade_calls` rebuild `Call { to, func, args }` from the actual `auth_contexts`, and `LzDVN::hash_call_data` signs that exact serialized call vector
- Cross-contract reuse is blocked because `Call.to` is part of `calls.to_xdr(env)`; a different DVN contract address produces a different hash even if `vid`, `func`, and `args` match
- Stale removed-admin reuse is blocked because `LzDVN::verify_admin_signature` checks `Self::is_admin(env, &admin_address)` at execution time
- Stale removed-signer reuse is blocked because `MultiSig::verify_n_signatures` checks recovered signers against `MultiSigStorage::signers(env)` at execution time
- `set_admin` is the only path that bypasses `LzDVN::verify_admin_signature`; it still remains bound to the exact self-call through `LzDVN::extract_single_self_call` and `LzDVN::hash_call_data`
- The secp256k1 digest does not commit to a signer-set version, threshold version, or explicit network id; only `vid`, `expiration`, and serialized `Call` data are committed

## 5. Strongest Real Candidate Issues
- Closest candidate: stale partial secp256k1 approvals can survive until `expiration` and are checked against the current `MultiSigStorage::threshold(env)` rather than a signing-time threshold snapshot
- Why it does not survive as a concrete vulnerability here:
- `MultiSig::verify_signatures` is explicitly current-state authorization, not signer-epoch authorization
- `IDVN::hash_call_data` and `TransactionAuthData` do not claim signer-set-version binding
- After a threshold reduction, the now-sufficient signer subset is sufficient because the current multisig policy changed, not because replay protection failed
- No concrete same-contract bypass exists without an authorized threshold/signers change first
- Cross-network/domain concern for `set_admin`: the secp256k1 digest lacks explicit network separation, but the repo does not show a concrete path that gives two deployments the same `vid`, the same `Call.to` contract address, and the same active signer set in a way that turns this into an exploitable replay

## 6. Refuted Concerns
- Reuse for the same action twice on the same DVN:
- `LzDVN::__check_auth` stores `DvnStorage::set_used_hash(&hash, &true)` and `tests/auth.rs:test_check_auth_hash_already_used_fails` confirms `DvnError::HashAlreadyUsed`
- Reuse for a different action:
- `LzDVN::hash_call_data` commits to `calls.to_xdr(env)`, which includes `Call.func` and `Call.args`
- Reuse across DVN contracts:
- `LzDVN::extract_single_self_call` requires `ctx.contract == env.current_contract_address()`, and that address is included in `Call.to`
- Reuse after admin removal:
- `LzDVN::verify_admin_signature` rejects if `Self::is_admin(env, &admin_address)` is false
- Reuse after signer removal:
- `MultiSig::verify_n_signatures` rejects recovered signers not present in `MultiSigStorage::signers(env)`
- Auth-context substitution:
- `LzDVN::extract_single_self_call` and `LzDVN::extract_upgrade_calls` reject non-self or malformed context trees with `DvnError::InvalidAuthContext`, `DvnError::InvalidUpgradeContext`, or `DvnError::NonContractInvoke`

## 7. Verdict
- No real issue found

## 8. If A Candidate Exists, Exact Broken Assumption
- None
