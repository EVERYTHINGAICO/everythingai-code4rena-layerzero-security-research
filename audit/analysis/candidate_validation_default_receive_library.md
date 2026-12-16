Verdict: Refuted

Code path

- `Uln302::verify()` stores confirmations in the current ULN instance's storage via `UlnStorage::set_confirmations(...)` (`contracts/protocol/stellar/contracts/message-libs/uln-302/src/receive_uln.rs:23-27`).
- `Uln302::commit_verification()` checks that same instance's confirmations and then calls `LayerZeroEndpointV2Client::verify(&env.current_contract_address(), ...)` (`contracts/protocol/stellar/contracts/message-libs/uln-302/src/receive_uln.rs:43-65`).
- `EndpointV2::verify()` accepts the commit only if `EndpointV2::is_valid_receive_library()` approves `receive_lib` at commit time (`contracts/protocol/stellar/contracts/endpoint-v2/src/endpoint_v2.rs:88-100`).
- For a default-backed OApp, `get_receive_library()` resolves to the current default, and `is_valid_receive_library()` only accepts either that current default or the active default timeout library (`contracts/protocol/stellar/contracts/endpoint-v2/src/message_lib_manager.rs:253-283`).
- `set_default_receive_library(src_eid, new_lib, 0)` overwrites `default_receive_library` and sets `default_receive_library_timeout` to `None`, so the old default library immediately loses commit authority (`contracts/protocol/stellar/contracts/endpoint-v2/src/message_lib_manager.rs:53-72`).

Assessment

- The immediate effect is real: an old `ULN_A::commit_verification()` call will revert in `EndpointV2::verify()` after a zero-grace default switch if the receiver still resolves through the default path.
- This is not permanent orphaning. Once a payload has been committed, `EndpointV2::clear()` -> `clear_payload()` is library-independent (`contracts/protocol/stellar/contracts/endpoint-v2/src/endpoint_v2.rs:106-111`, `contracts/protocol/stellar/contracts/endpoint-v2/src/messaging_channel.rs:208-225`).
- Re-verification under the new library is architecturally sufficient. `Uln302::verify()` has no freshness check; a new `ULN_B` instance can accumulate its own confirmations for the same packet and later call `commit_verification()` (`contracts/protocol/stellar/contracts/message-libs/uln-302/src/receive_uln.rs:23-27`, `contracts/protocol/stellar/contracts/message-libs/uln-302/src/receive_uln.rs:43-65`). `ULN_A` confirmations are not reused by `ULN_B`, but the packet is still re-verifiable from scratch.
- There is no materially weaker default->default protection than custom->custom protection:
  - `set_default_receive_library(..., grace_period)` already provides inline grace for default->default rotation (`contracts/protocol/stellar/contracts/endpoint-v2/src/message_lib_manager.rs:53-72`).
  - `set_receive_library(..., grace_period)` provides the same inline grace when both old and new libraries are custom (`contracts/protocol/stellar/contracts/endpoint-v2/src/message_lib_manager.rs:111-147`).
  - Both models also have a separate timeout setter: owner-side `set_default_receive_lib_timeout()` for default-backed paths and OApp-side `set_receive_library_timeout()` for custom-backed paths (`contracts/protocol/stellar/contracts/endpoint-v2/src/message_lib_manager.rs:75-86`, `contracts/protocol/stellar/contracts/endpoint-v2/src/message_lib_manager.rs:153-171`).
- The code indicates this is intended transition behavior, not an invariant break. `set_receive_library()` explicitly documents the zero-grace fallback flow for default-involved transitions: switch with `grace_period = 0`, then configure timeout separately if needed (`contracts/protocol/stellar/contracts/endpoint-v2/src/message_lib_manager.rs:130-139`).

Why the hypothesis does not hold as a bug

- Broken invariant: none. The implemented invariant is "receive-library validity is checked against the current resolved library/timeout at commit time," not "old-library attestations remain committable across admin rotations."
- Even for a default-backed OApp, the old path is recoverable without owner cooperation:
  - the OApp can call `set_receive_library(..., Some(current_default), 0)` to pin the current default as a custom library; then
  - call `set_receive_library_timeout(..., Timeout { lib: old_default, ... })`.
- This works because `set_receive_library_timeout()` only requires the current resolved library to be non-default and `timeout.lib` to be a valid receive library; it does not require `timeout.lib` to have been the OApp's prior custom library (`contracts/protocol/stellar/contracts/endpoint-v2/src/message_lib_manager.rs:153-171`).

Best characterization

- Recoverable admin-controlled delivery delay / censorship power for OApps that keep relying on owner-controlled defaults.
- Not permanent orphaning.
- Not a distinct Stellar-only or default->default invariant break.

Strongest counterargument

- A passive default-backed OApp can be selectively delayed immediately after the owner's zero-grace switch: `ULN_A::commit_verification()` now fails in `EndpointV2::verify()`, and `ULN_B` cannot reuse `ULN_A`'s stored confirmations.

Why that counterargument still does not confirm the bug

- That delay is exactly the trust model of default receive libraries. The owner already controls the default receive library and its timeout; zero-grace rotation does not create a new authority edge, it exercises an existing one.
- The protocol exposes explicit recovery paths instead of guaranteeing old-library commitability across default migrations.
