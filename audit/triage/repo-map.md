# Subsystem-Oriented Repository Map

## 1. Message Origination Subsystem

**Purpose**: Handles outbound cross-chain message creation, fee quoting, and nonce management.

```
OApp → EndpointV2.quote() / send()
         → MessageLibManager.get_send_library()
         → SendLib(ULN302).quote() / send()
             → Executor.assignJob() / get_fee()
             → DVN.assignJob() / get_fee()
             → Treasury.get_fee()
         → EndpointV2.pay_messaging_fees()
```

**Key files**:
- `endpoint_v2.rs` — quote(), send(), pay_messaging_fees()
- `send_uln.rs` — ISendLib impl, fee quoting, job assignment
- `messaging_channel.rs` — outbound nonce management
- `worker_options.rs` — option parsing for executor/DVN

## 2. Message Verification Subsystem

**Purpose**: Handles DVN attestation collection, quorum validation, and payload commitment.

```
DVN → ReceiveULN.verify(dvn, packet_header, payload_hash, confirmations)
       → stores confirmation per DVN

Anyone → ReceiveULN.commit_verification(packet_header, payload_hash)
          → checks all required DVNs verified
          → checks optional DVN threshold met
          → Endpoint.verify(receive_lib, origin, receiver, payload_hash)
              → validates receive library
              → calls inbound() to update nonce state
              → stores payload hash
```

**Key files**:
- `receive_uln.rs` — verify(), commit_verification(), verifiable_internal()
- `messaging_channel.rs` — inbound(), insert_and_drain_pending_nonces()
- `endpoint_v2.rs` — verify()

## 3. Message Execution Subsystem

**Purpose**: Handles pull-based message delivery to OApps.

```
Executor auth → OApp.lz_receive(origin, guid, message, extra_data)
                  → Endpoint.clear(caller, origin, receiver, guid, message)
                       → require_oapp_auth()
                       → clear_payload() — verify hash, remove from storage
```

**Key files**:
- `endpoint_v2.rs` — clear(), lz_receive_alert()
- `messaging_channel.rs` — clear_payload()
- `messaging_composer.rs` — compose message handling

## 4. Message Recovery Subsystem

**Purpose**: Handles nonce manipulation for stuck or unwanted messages.

```
OApp/Delegate → skip(nonce)     — skip next expected nonce
              → nilify(nonce)   — mark as nilified (requires re-verify)
              → burn(nonce)     — permanently mark as unexecutable
```

**Key files**:
- `messaging_channel.rs` — skip(), nilify(), burn()

## 5. Library Management Subsystem

**Purpose**: Controls which message libraries process messages for each OApp/EID pair.

```
Endpoint Owner → register_library()
               → set_default_send_library() / set_default_receive_library()

OApp/Delegate  → set_send_library() / set_receive_library()
               → set_config() — forwarded to active library
```

**Key files**:
- `message_lib_manager.rs` — full library lifecycle management

## 6. DVN Authorization Subsystem

**Purpose**: Manages DVN multisig-based authorization via Abstract Account pattern.

```
Admin submits tx with DVN auth:
  → Soroban calls __check_auth(signature_payload, auth_data, auth_contexts)
       → VID validation
       → Expiration check
       → Admin Ed25519 signature (bypassed for set_admin)
       → Replay protection (used_hash)
       → M-of-N secp256k1 multisig verification
```

**Key files**:
- `dvn/auth.rs` — __check_auth implementation
- `utils/multisig.rs` — secp256k1 signature verification
- `dvn/dvn.rs` — execute_transaction, hash_call_data

## 7. Worker Configuration Subsystem

**Purpose**: Provides shared configuration for DVN and Executor workers.

```
Owner/Multisig → set_paused, set_admin, set_supported_message_lib, set_allowlist, set_denylist
Admin          → set_default_multiplier_bps, set_deposit_address, set_worker_fee_lib, set_price_feed
```

**Key files**:
- `worker/worker.rs` — Worker trait with all config functions
- `worker/storage.rs` — Worker state

## 8. Storage and TTL Subsystem

**Purpose**: Manages persistent state with TTL-based lifecycle.

```
common-macros/storage.rs → generates storage accessors with TTL auto-extension
utils/ttl_configurable.rs → TTL parameter management (threshold, extend_to)
common-macros/contract_ttl.rs → contract instance TTL management
```

**Key files**:
- `common-macros/storage.rs` — proc macro for storage code generation
- `utils/ttl_configurable.rs` — TTL config get/set
- `common-macros/contract_ttl.rs` — instance TTL extension
