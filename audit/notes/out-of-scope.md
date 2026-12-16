# Out-of-Scope Files

## Declared Out-of-Scope (per contest rules)

| Category | Path/Pattern | File Count |
|----------|-------------|------------|
| Test files in scoped dirs | `**/tests/*`, `**/integration_tests/*`, `**/integration-tests/*` | ~170 |
| OApps | `contracts/oapps/*` | ~134 |
| Executor worker | `contracts/workers/executor/*` | ~12 |
| Executor fee lib | `contracts/workers/executor-fee-lib/*` | ~8 |
| Executor helper | `contracts/workers/executor-helper/*` | ~5 |
| DVN fee lib | `contracts/workers/dvn-fee-lib/*` | ~5 |
| Price feed | `contracts/workers/price-feed/*` | ~9 |
| Simple message lib | `contracts/message-libs/simple-message-lib/*` | ~7 |
| LayerZero views | `contracts/layerzero-views/*` | ~9 |
| Upgrader | `contracts/upgrader/*` | ~3 |
| Macro integration tests | `contracts/macro-integration-tests/*` | ~129 |
| Packages | `packages/*` | ~58 |
| Tools | `tools/*` | ~29 |
| Configs | `configs/*` | ~1 |
| Tooling configs | `tooling-configs/*` | ~16 |

## Context-Only Files

The following out-of-scope directories may be read during the audit phase for architectural context, interface understanding, and cross-module interaction analysis:

- **`contracts/oapps/`** — Understanding OApp integration patterns (how OApps call Endpoint)
- **`contracts/workers/executor/`** — Understanding executor Abstract Account pattern and interaction with Endpoint
- **`contracts/workers/executor-fee-lib/`** — Fee calculation reference
- **`contracts/workers/dvn-fee-lib/`** — DVN fee calculation reference
- **`contracts/workers/price-feed/`** — Price feed interface implementation
- **`contracts/upgrader/`** — Understanding upgrade flow validated in DVN auth
- **Test files** — Understanding expected behaviors and edge cases

## Note

Out-of-scope does **not** mean irrelevant. These files provide critical context for understanding trust assumptions, interface contracts, and cross-module data flows. They should be consulted during analysis but cannot be the subject of findings.
