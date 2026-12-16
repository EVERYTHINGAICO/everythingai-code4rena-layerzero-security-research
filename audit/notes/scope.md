# Scope Definition

## Contest

- **Name**: LayerZero - Stellar Endpoint
- **Platform**: Code4rena
- **Start**: April 1, 2026 20:00 UTC
- **End**: April 14, 2026 20:00 UTC
- **Prize Pool**: $101,000 USDC

## Repository

- **URL**: https://github.com/code-423n4/2026-04-layerzero
- **Branch**: main
- **Commit**: `faf1c699c0c204832980b67e56ce6056e032d9ce`

## Scoped Root Path

```
contracts/protocol/stellar/
```

All in-scope files reside under this path. The scope comprises **83 Rust source files** totaling **~5,002 SLoC**.

## Audit Preparation Objective

This workspace was created for the **preparation phase only**. The goal is to establish a structured, reproducible laboratory so that vulnerability analysis can begin immediately under controlled conditions.

## Phase Exclusions

This preparation phase **explicitly excludes**:
- Vulnerability analysis
- Findings generation
- Exploit design
- Proof-of-concept creation
- Severity assessment of real issues

## Scope Handling Rules

1. Files listed in `scope.txt` are in-scope for findings.
2. Files listed in `out_of_scope.txt` are ineligible for awards.
3. Test files (`**/tests/*`, `**/integration_tests/*`, `**/integration-tests/*`) within in-scope directories are out of scope.
4. Out-of-scope files may still be read for architectural context during analysis.
5. Publicly known issues are ineligible (none declared for this contest).

## Scoped Subsystems

| Subsystem | Path | Approx SLoC |
|-----------|------|-------------|
| Common Macros | `contracts/common-macros/src/` | ~851 |
| Endpoint V2 | `contracts/endpoint-v2/src/` | ~1,121 |
| ULN-302 Message Lib | `contracts/message-libs/uln-302/src/` | ~833 |
| Message Lib Common | `contracts/message-libs/message-lib-common/src/` | ~247 |
| Treasury | `contracts/message-libs/treasury/src/` | ~139 |
| Blocked Message Lib | `contracts/message-libs/blocked-message-lib/src/` | ~42 |
| Utils | `contracts/utils/src/` | ~699 |
| DVN Worker | `contracts/workers/dvn/src/` | ~336 |
| Worker (base) | `contracts/workers/worker/src/` | ~332 |
| Fee Lib Interfaces | `contracts/workers/fee-lib-interfaces/src/` | ~71 |
