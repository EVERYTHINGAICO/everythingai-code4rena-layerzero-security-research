# Repository Summary

## Project Purpose

LayerZero V2 on Stellar is a cross-chain messaging protocol that enables communication between Stellar and other blockchains. It is the Stellar/Soroban implementation of LayerZero's V2 protocol, built in Rust targeting the Soroban smart contract platform.

## Architectural Overview

The protocol follows a **modular, plugin-based architecture** with clear separation of concerns:

```
OApp (Application) → EndpointV2 (Hub) → MessageLib (ULN302) → Workers (DVN, Executor)
```

### Four-Step Message Lifecycle

1. **Send**: OApp → Endpoint.send() → SendLib.send() → DVN.assignJob() + Executor.assignJob()
2. **Verify**: DVN → ReceiveULN.verify() (attestation per DVN)
3. **Commit**: Anyone → ReceiveULN.commit_verification() → Endpoint.verify() (permissionless, quorum check)
4. **Execute**: Executor authorizes → OApp.lz_receive() → Endpoint.clear() (pull model)

## Main Subsystems

| Subsystem | Role | SLoC |
|-----------|------|------|
| **EndpointV2** | Central messaging hub: send, verify, clear, library management, nonce tracking | ~1,121 |
| **ULN-302** | Ultra Light Node: DVN-based verification, executor assignment, fee quoting | ~833 |
| **Common Macros** | Proc macros: storage generation, auth, TTL management, upgrade patterns | ~851 |
| **Utils** | RBAC, multisig, buffer I/O, TTL config, ownable, upgradeable | ~699 |
| **DVN** | Decentralized Verifier: multisig auth, Abstract Account, cross-chain attestation | ~336 |
| **Worker** | Base worker trait: pause, admin, ACL, fee config, message lib support | ~332 |
| **Message Lib Common** | Packet codec, worker option parsing, shared interfaces | ~247 |
| **Treasury** | Protocol fee collection and distribution | ~139 |
| **Fee Lib Interfaces** | Fee calculation trait definitions | ~71 |
| **Blocked Message Lib** | Sentinel library that blocks all operations | ~42 |

## Language / Tooling

- **Language**: Rust (edition 2021)
- **Platform**: Soroban (Stellar smart contracts)
- **Target**: `wasm32v1-none`
- **Rust Version**: 1.90.0
- **Build**: `stellar contract build`
- **Test**: `cargo test`

## Approximate Scoped Size

**~5,002 SLoC** across 83 Rust source files.

## Security-Critical Domains

- **Message verification flow**: DVN attestation → quorum check → commit to Endpoint
- **Fee payment and distribution**: Native token and ZRO token fee paths
- **Nonce management**: Pending inbound nonce list, drain logic, O(1) clear
- **DVN multisig authentication**: secp256k1 signatures, replay protection, __check_auth
- **Library management**: Default/OApp library selection, library registration

## State-Critical Domains

- **Inbound nonce + pending nonces**: Determines which messages can be cleared
- **Payload hash storage**: Maps nonce → hash; used for clear verification
- **Outbound nonce**: Monotonic counter per sender-destination path
- **DVN confirmation storage**: Tracks per-DVN attestation state
- **TTL management**: All storage entries have TTL; critical state must not expire

## Auth-Critical Domains

- **Endpoint owner**: Can register libraries, recover tokens, set ZRO — but MUST NOT censor
- **OApp delegate**: Can act on behalf of OApp for config, skip, nilify, burn, clear
- **ULN owner**: Can set default configs — but MUST NOT censor via native path
- **DVN multisig**: M-of-N secp256k1 quorum controls DVN operations
- **DVN admin**: Ed25519 admin can execute arbitrary signed payloads (except set_admin)
- **Worker admin**: Can configure fees, deposit address, ACL, option types
- **Treasury owner**: Can configure fees — but MUST NOT block messages via native fee path
