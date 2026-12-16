# Contest Brief: LayerZero - Stellar Endpoint

## Overview

LayerZero V2 on Stellar enables cross-chain messaging between Stellar and other blockchains. Built on Soroban using Rust, it implements a modular, plugin-based architecture maintaining compatibility with LayerZero's V2 protocol while adapting to Stellar-specific constraints.

## Prize Structure

| Category | Amount |
|----------|--------|
| HM Awards | Up to $89,760 USDC |
| QA Awards | $3,740 USDC |
| Judge Awards | $7,000 USDC |
| Scout Awards | $500 USDC |
| **Total** | **$101,000 USDC** |

If no valid High or Medium findings, HM pool is $0.

## Key Protocol Values

- **Permissionlessness**: Open access to messaging
- **Immutability**: Core contracts (Endpoint, ULN, Treasury) are immutable
- **Censorship-resistance**: Owner/admin cannot block user messages

## Message Lifecycle

1. **Send**: OApp calls EndpointV2 with message parameters
2. **Verify**: DVNs verify messages and submit validation to ULN302
3. **Commit**: Permissionless call — ULN302 asserts quorum requirements, commits payload hash to Endpoint
4. **Execute**: Pull model — OApp calls `Endpoint.clear()` to receive verified message

## Stellar-Specific Adaptations

1. **bytes32 addresses**: Variable-length Stellar addresses mapped to fixed bytes32; all OApp addresses treated as contract addresses (C-addresses)
2. **TTL-based storage**: Hybrid self-extension + client-extension strategy; configurable TTL parameters
3. **200 storage read limit**: Eager inbound nonce with bounded pending nonce list (max 256) instead of lazy probing
4. **No reentrancy**: Abstract Account pattern for DVN/Executor; pull-mode message delivery (OApp → Endpoint.clear())

## Contest-Declared Focus Areas

1. DVN / ULN interaction security
2. Soroban storage and TTL handling (griefing via TTL expiration)
3. Censorship resistance on native payment path
4. Soroban-specific behavior (no reentrancy, 200 read limit, TTL edge cases)
5. bytes32 address format conversion correctness
6. Abstract Account pattern security (`__check_auth`)
7. Pull-mode message delivery correctness

## Judging Notes

- High/Medium downgraded to Low/QA are ineligible for awards
- Low/QA cannot be upgraded to High/Medium
- No publicly known issues declared
- Previous audit reports are in draft phase (unavailable)
