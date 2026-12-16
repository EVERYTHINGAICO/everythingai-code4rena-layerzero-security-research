# Protocol Invariants Checklist

All invariants below are sourced from the contest README. Review status to be filled during audit phase.

## Endpoint Invariants

- [ ] Endpoint owner should not be able to censor messages
- [ ] Endpoint is immutable (no upgrade mechanism)
- [ ] Only delegate or OApp can set configs for OApp

## ULN Invariants

- [ ] ULN is immutable (no upgrade mechanism)
- [ ] ULN owner should not be able to censor messages through native path

## DVN Invariants

- [ ] DVN is secured through its multisig
- [ ] DVN cannot suffer a replay attack
- [ ] Only Admin can execute arbitrary signed payloads through DVN
- [ ] DVN can set Admin through signed payload without Admin's permission

## Owner / Admin Invariants

- [ ] Owner should not be able to block user messages

## Treasury Invariants

- [ ] Treasury is immutable (no upgrade mechanism)
- [ ] Treasury owner config should not be able to block user messages when using native token fee path

## Derived Invariants (Hypothesis — inferred from architecture)

- [ ] Outbound nonce is strictly monotonically increasing per path
- [ ] Inbound nonce only advances forward (never decreases)
- [ ] Pending inbound nonce list never exceeds 256 entries
- [ ] Payload hash stored during verify matches payload provided during clear
- [ ] A cleared message cannot be cleared again (payload hash removed after clear)
- [ ] A nilified message cannot be executed (requires re-verification)
- [ ] A burned message can never be verified or executed again
- [ ] commit_verification is permissionless (no auth required)
- [ ] DVN used_hash prevents replay of the same call data
- [ ] Fee amounts are non-negative throughout all paths
- [ ] Refund of excess fees always occurs
- [ ] TTL expiration of critical state (Endpoint, ULN) does not permanently break protocol

---

**Legend**: `[ ]` = Not yet reviewed | `[x]` = Confirmed holds | `[!]` = Potentially violated
