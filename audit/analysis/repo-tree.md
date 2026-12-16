# Repository Tree

## Top-Level Structure

```
2026-04-layerzero/
├── README.md                    # Contest README with scope and rules
├── scope.txt                    # Machine-readable in-scope file list
├── out_of_scope.txt             # Machine-readable out-of-scope file list
├── 4naly3er-report.md           # Automated analysis report
├── package.json
├── pnpm-lock.yaml
├── pnpm-workspace.yaml
├── eslint.config.js
├── prettier.config.js
├── turbo.jsonc
├── configs/                     # Project configuration
├── contracts/                   # Smart contracts (primary code)
├── packages/                    # Shared packages (out of scope)
├── tooling-configs/             # Tooling configuration (out of scope)
└── tools/                       # Development tools (out of scope)
```

## Scoped Root: `contracts/protocol/stellar/`

```
contracts/protocol/stellar/
├── Cargo.toml                   # Workspace manifest
├── docs/
│   ├── layerzero-v2-on-stellar.md
│   ├── oapp-guide.md
│   ├── oft-guide.md
│   └── error-spec.md
└── contracts/
    ├── common-macros/           # Proc macros for storage, auth, TTL, upgrades
    ├── endpoint-v2/             # Central messaging hub
    ├── message-libs/
    │   ├── blocked-message-lib/ # Blocked lib sentinel
    │   ├── message-lib-common/  # Shared codec, worker options, interfaces
    │   ├── treasury/            # Protocol fee collection
    │   └── uln-302/             # Ultra Light Node verification library
    ├── utils/                   # Shared utilities (RBAC, multisig, buffer, TTL)
    └── workers/
        ├── dvn/                 # Decentralized Verifier Network
        ├── fee-lib-interfaces/  # Fee library trait definitions
        └── worker/              # Worker base trait (pause, admin, ACL, fee config)
```

## Endpoint V2 (Core Hub)

```
endpoint-v2/src/
├── lib.rs                       # Contract entry, type definitions
├── endpoint_v2.rs               # ILayerZeroEndpointV2: quote, send, verify, clear
├── message_lib_manager.rs       # Library registration, default/OApp lib selection
├── messaging_channel.rs         # Nonce tracking, payload hash, skip/nilify/burn
├── messaging_composer.rs        # Compose message queue for multi-stage execution
├── storage.rs                   # Storage key definitions
├── events.rs                    # Event structures
├── errors.rs                    # Error enum
├── util.rs                      # compute_guid, build_payload, keccak256
└── interfaces/
    ├── mod.rs
    ├── layerzero_endpoint_v2.rs # Main endpoint trait
    ├── message_lib_manager.rs   # Lib manager trait
    ├── messaging_channel.rs     # Channel trait
    ├── messaging_composer.rs    # Composer trait
    ├── message_lib.rs           # Base lib trait
    ├── send_lib.rs              # Send lib trait
    ├── layerzero_receiver.rs    # Receiver trait (OApp implements)
    └── layerzero_composer.rs    # Composer trait (OApp implements)
```

## ULN-302 (Message Library)

```
uln-302/src/
├── lib.rs                       # Contract entry, type definitions
├── uln302.rs                    # Shared ULN logic, config management
├── send_uln.rs                  # ISendLib: quote, send, assign executor/DVN jobs
├── receive_uln.rs               # IReceiveUln: verify, commit_verification
├── types.rs                     # UlnConfig, ExecutorConfig, OApp configs
├── storage.rs                   # Storage key definitions
├── events.rs                    # Event structures
├── errors.rs                    # Error enum
└── interfaces/
    ├── mod.rs
    ├── send_uln.rs              # Send ULN trait
    └── receive_uln.rs           # Receive ULN trait
```

## DVN Worker

```
dvn/src/
├── lib.rs                       # Contract entry, type definitions
├── dvn.rs                       # IDVN: execute_transaction, ILayerZeroDVN: get_fee, assign_job
├── auth.rs                      # __check_auth: Abstract Account, multisig verification
├── storage.rs                   # Storage key definitions
├── events.rs                    # Event structures
├── errors.rs                    # Error enum
└── interfaces/
    ├── mod.rs
    └── dvn.rs                   # DVN interface trait
```

## Utils

```
utils/src/
├── lib.rs
├── auth.rs                      # Auth trait definition
├── rbac.rs                      # Role-based access control
├── ownable.rs                   # Single-owner pattern
├── multisig.rs                  # M-of-N secp256k1 multisig
├── upgradeable.rs               # Upgrade logic
├── ttl_configurable.rs          # TTL parameter management
├── ttl_extendable.rs            # TTL extension trait
├── buffer_reader.rs             # Binary deserialization
├── buffer_writer.rs             # Binary serialization
├── bytes_ext.rs                 # Bytes utilities
├── option_ext.rs                # Option utilities
└── errors.rs                    # Error definitions
```

## Out-of-Scope Directories (for reference)

```
contracts/protocol/stellar/contracts/
├── oapps/                       # OApp, OFT implementations (134 files)
├── workers/executor/            # Executor worker (12 files)
├── workers/executor-fee-lib/    # Executor fee calculations (8 files)
├── workers/executor-helper/     # Executor helper (5 files)
├── workers/dvn-fee-lib/         # DVN fee calculations (5 files)
├── workers/price-feed/          # Price feed (9 files)
├── message-libs/simple-message-lib/  # Simple message lib (7 files)
├── layerzero-views/             # View helpers (9 files)
├── upgrader/                    # Upgrade orchestrator (3 files)
└── macro-integration-tests/     # Macro tests (129 files)
```
