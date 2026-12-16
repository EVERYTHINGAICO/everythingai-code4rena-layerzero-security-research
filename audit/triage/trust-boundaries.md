# Trust Boundaries

## 1. Owner / Admin Roles

### Endpoint Owner
- **Can**: Register libraries, set default send/receive libraries, recover tokens, set ZRO address
- **Cannot (invariant)**: Censor messages, modify verified payloads, block OApp operations
- **Trust assumption**: Owner is trusted for initial setup but cannot abuse ongoing operations

### ULN Owner
- **Can**: Set default executor configs, set default send/receive ULN configs
- **Cannot (invariant)**: Censor messages through native fee path
- **Trust assumption**: Default configs provide reasonable security baseline; OApp overrides are validated

### Treasury Owner
- **Can**: Configure fee parameters, set ZRO fee lib
- **Cannot (invariant)**: Block user messages when using native token fee path
- **Trust assumption**: Fee configuration cannot create DoS conditions on native path

### DVN Multisig (Owner equivalent)
- **Can**: Set admin, pause, set supported message libs, manage ACL, upgrade contract, execute arbitrary transactions
- **Cannot (invariant)**: Replay signed payloads, bypass multisig quorum
- **Trust assumption**: M-of-N signers are independent and non-colluding up to threshold-1

### DVN Admin
- **Can**: Set destination configs, set fee multipliers, set deposit address, set price feed, execute signed payloads
- **Cannot**: Set admin without multisig (set_admin bypasses admin check but still requires multisig)
- **Trust assumption**: Admin has operational control but not ownership-level control

### Worker Admin
- **Can**: Set fee config, deposit address, supported option types, worker fee lib, price feed
- **Cannot**: Pause/unpause, manage other admins, manage message lib support (requires owner)
- **Trust assumption**: Admin is trusted for operational configuration

## 2. Delegate / OApp Boundaries

### OApp
- **Can**: Send messages, set configs, set delegate, clear messages, skip/nilify/burn nonces
- **Trust assumption**: OApp is the originator and receiver of messages; it controls its own configuration

### Delegate
- **Can**: Act on behalf of OApp for: set_send_library, set_receive_library, set_config, skip, nilify, burn, clear
- **Cannot**: Send messages on behalf of OApp (OApp itself must call send)
- **Trust assumption**: Delegate is appointed by OApp and acts in OApp's interest
- **Boundary enforcement**: `require_oapp_auth()` checks `caller == oapp || delegate(oapp) == Some(caller)`

## 3. DVN / ULN Relationships

### DVN → ULN (Verification)
- DVN calls `ReceiveULN.verify()` with attestation
- **Trust**: ULN trusts DVN identity (verified via `dvn.require_auth()`) but not DVN correctness (requires quorum)
- **Boundary**: Single DVN attestation is necessary but not sufficient; quorum must be met

### ULN → DVN (Job Assignment)
- ULN calls `DVN.assign_job()` during send flow
- **Trust**: DVN trusts that the calling ULN is a supported message lib (`assert_supported_message_lib`)
- **Boundary**: DVN only accepts jobs from registered libraries

### ULN → Endpoint (Commit)
- ULN calls `Endpoint.verify()` after quorum is met
- **Trust**: Endpoint trusts that the calling ULN is a valid receive library for the receiver
- **Boundary**: `is_valid_receive_library()` check in Endpoint.verify()

## 4. External Caller Assumptions

### Permissionless Callers
- `commit_verification()` is permissionless — anyone can trigger if quorum conditions are met
- `lz_receive_alert()` requires executor auth but is informational
- View functions are unrestricted

### OApp Callers
- OApps interact through well-defined interfaces (send, clear, lz_receive)
- OApp address is derived from bytes32 as C-address (contract address only)
- M-addresses (exchange sub-accounts) are not supported

## 5. Fee-Path Assumptions

### Native Fee Path
- Workers (executor, DVN) receive fees directly from Endpoint
- Treasury receives fee on native path if `pay_in_zro = false`
- Fee amounts are validated non-negative (`>= 0`)
- **Critical assumption**: Fee path must never panic/revert in a way that blocks message sending

### ZRO Fee Path
- Treasury receives fee in ZRO token if `pay_in_zro = true`
- ZRO token address can be changed by Endpoint owner
- **Race condition guard**: `zro_fee_supplied > 0` assertion when `pay_in_zro = true`
- **Invariant**: Treasury cannot block messages on native fee path (ZRO fee path is optional)

### Fee Recipient
- Treasury fee recipient is always the treasury contract address (not configurable by admin)
- **Rationale**: Prevents DoS via uninitialized recipient address on Stellar

## 6. Contract-to-Contract Interaction Assumptions

### Endpoint ↔ ULN302
- Bidirectional: Endpoint calls ULN for send; ULN calls Endpoint for verify
- Mutual auth: `endpoint().require_auth()` in ULN send; `receive_lib.require_auth()` + library validation in Endpoint verify

### ULN302 ↔ Workers
- ULN calls workers for fee quoting and job assignment
- Workers validate calling library via `assert_supported_message_lib`

### DVN Abstract Account
- DVN is called by Soroban runtime for `__check_auth`, not by other contracts directly
- `execute_transaction` dispatches calls to external contracts (including ULN.verify)
- **Key boundary**: DVN auth validates self-calls only; external dispatch is authorized if auth passes

### Executor Abstract Account (out of scope but relevant)
- Executor authorizes OApp's `lz_receive` via `__check_auth`
- Executor is not in call stack during execution (avoids reentrancy for ABA pattern)
