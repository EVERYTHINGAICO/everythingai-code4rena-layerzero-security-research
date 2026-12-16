# Attack Surface Map

## 1. Configuration and Privilege Surfaces

- **Endpoint owner**: `recover_token`, `set_zro`, library registration/default setting
- **ULN owner**: `set_default_executor_configs`, `set_default_send_uln_configs`, `set_default_receive_uln_configs`
- **Treasury owner**: Fee configuration, ZRO fee lib setting
- **Worker owner/multisig**: `set_paused`, `set_admin`, `set_supported_message_lib`, `set_allowlist`, `set_denylist`
- **Worker admin**: `set_default_multiplier_bps`, `set_deposit_address`, `set_worker_fee_lib`, `set_price_feed`, `set_supported_option_types`
- **OApp delegate**: Can act on behalf of OApp for config, skip, nilify, burn, clear

**Key question**: Can any privileged role censor messages or steal funds through configuration manipulation?

## 2. Authentication / Authorization Surfaces

- `require_auth()` calls on sender, receive_lib, send_lib, executor, DVN
- `require_oapp_auth()`: caller must be OApp or its delegate
- `#[only_auth]` macro: restricts to contract owner (ownable) or multisig quorum
- DVN `__check_auth`: VID check, expiration, admin Ed25519 signature, replay protection, M-of-N secp256k1
- Worker admin auth: `require_admin_auth` — is_admin check + require_auth

**Key question**: Are there paths where auth checks can be bypassed or confused?

## 3. Message Lifecycle Surfaces

- **Send path**: OApp → Endpoint.send() → SendLib.send() → DVN.assignJob() + Executor.assignJob()
- **Verify path**: DVN → ReceiveULN.verify() (stores confirmation per DVN)
- **Commit path**: Anyone → ReceiveULN.commit_verification() (permissionless, checks quorum)
- **Clear path**: OApp → Endpoint.clear() (pull model, verifies payload hash)
- **Skip/nilify/burn**: OApp/delegate can manipulate nonce state

**Key question**: Can message ordering be disrupted? Can messages be replayed, skipped without authorization, or permanently blocked?

## 4. Cross-Module Trust Boundaries

- Endpoint trusts registered receive libraries to call `verify()`
- ULN302 trusts registered DVNs for attestation
- ULN302 trusts Endpoint for EID validation
- Workers trust registered message libraries for `assign_job()` calls
- OApps trust Endpoint for clear validation
- Fee recipients trust fee distribution logic

**Key question**: Can a compromised or malicious component in one module affect another?

## 5. Storage / State Mutation Surfaces

- **Inbound nonce + pending nonces**: Core ordering state, bounded at 256
- **Payload hash storage**: Set during verify, removed during clear
- **Outbound nonce**: Monotonic increment per path
- **DVN confirmations**: Set during verify, removed during commit
- **Used hash (DVN)**: Replay protection storage
- **TTL on all entries**: Entries can expire and become inaccessible

**Key question**: Can TTL expiration be weaponized to grief core protocol state? Can state transitions be forced into inconsistent states?

## 6. Upgrade / Immutability Surfaces

- Endpoint declared **immutable** (no upgrade mechanism observed in scoped code)
- ULN declared **immutable**
- Treasury declared **immutable**
- DVN: upgradeable via `upgrade` + `migrate` pattern, guarded by multisig + upgrader validation
- Workers: upgrade patterns via `#[lz_contract]` macro options

**Key question**: Are immutability claims enforced? Can DVN upgrade auth be bypassed?

## 7. Encoding / Decoding Boundaries

- **packet_codec_v1**: Encodes/decodes packet headers and full packets (binary format)
- **worker_options**: Splits options into executor and DVN options (binary parsing)
- **buffer_reader/writer**: Generic binary I/O (reads u8, u16, u32, u64, u128, bytes, Address)
- **bytes32 ↔ Address conversion**: `AddressPayload::ContractIdHash` and `AddressPayload::AccountIdPublicKeyEd25519`
- **XDR serialization**: Used for hash computation in DVN

**Key question**: Are there off-by-one errors, unchecked lengths, or type confusion in binary parsing?

## 8. Fee / Treasury Surfaces

- **Native fee path**: Workers fee + treasury fee → distributed via token transfers
- **ZRO fee path**: Optional ZRO token for treasury fee payment
- **Fee recipient validation**: Treasury uses contract address as fixed recipient (prevents uninitialized account DoS)
- **Fee amount assertions**: `fee >= 0` checks throughout
- **Refund logic**: Excess fees refunded to `refund_address`
- **Balance-based fee detection**: `native_token_client.balance()` used to determine supplied fees

**Key question**: Can fee calculations overflow? Can the balance-based approach be manipulated via front-running or token transfers?

## 9. Worker / DVN / ULN Interaction Surfaces

- DVN `assign_job`: Called by ULN302 during send; requires send_lib auth + supported_message_lib check
- DVN `verify`: Called by DVN itself (via __check_auth + execute_transaction dispatch) to ULN302
- ULN `commit_verification`: Permissionless — anyone can trigger if quorum met
- Worker ACL: Denylist > allowlist precedence; empty allowlist = allow all
- Worker pause: Blocks `get_fee` and `assign_job` but not existing jobs

**Key question**: Can DVN-ULN interaction be manipulated to accept invalid proofs or block valid ones?

## 10. Soroban-Environment-Specific Constraints

- **No reentrancy**: Soroban prohibits self-calls and reentrant calls; Abstract Account pattern used instead
- **200 read limit**: Pending inbound nonce bounded at 256 entries to stay within limits
- **TTL expiration**: All storage has TTL; hybrid extension strategy mitigates but may have edge cases
- **Contract-first address resolution**: bytes32 resolved as C-address first, then G-address
- **No native `msg.sender`**: All auth via `require_auth()` Soroban primitive
- **Atomic transactions**: No partial execution; entire tx succeeds or fails

**Key question**: Are there edge cases where Soroban constraints create unexpected behavior not present in EVM implementations?
