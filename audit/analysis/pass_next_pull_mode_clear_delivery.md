# Pull-Mode Delivery / Clear Review

## 1. Files Reviewed
- `contracts/protocol/stellar/contracts/endpoint-v2/src/endpoint_v2.rs`
- `contracts/protocol/stellar/contracts/endpoint-v2/src/messaging_composer.rs`
- `contracts/protocol/stellar/contracts/endpoint-v2/src/messaging_channel.rs`
- `contracts/protocol/stellar/contracts/endpoint-v2/src/interfaces/layerzero_endpoint_v2.rs`
- `contracts/protocol/stellar/contracts/endpoint-v2/src/interfaces/layerzero_receiver.rs`
- `contracts/protocol/stellar/contracts/endpoint-v2/src/interfaces/layerzero_composer.rs`
- `contracts/protocol/stellar/contracts/endpoint-v2/src/interfaces/messaging_composer.rs`
- `contracts/protocol/stellar/contracts/endpoint-v2/src/storage.rs`
- `contracts/protocol/stellar/contracts/endpoint-v2/src/tests/endpoint_v2/clear.rs`
- `contracts/protocol/stellar/contracts/endpoint-v2/src/tests/messaging_composer/clear_compose.rs`

## 2. Exact Clear / Delivery Path
- Receive-side commitment path:
- `EndpointV2::verify`
- `EndpointV2::inbound`
- `EndpointStorage::set_inbound_payload_hash`
- Pull-mode delivery path:
- `ILayerZeroEndpointV2::clear`
- `EndpointV2::clear`
- `EndpointV2::require_oapp_auth`
- `build_payload`
- `EndpointV2::clear_payload`
- `EndpointStorage::remove_inbound_payload_hash`
- Compose path is separate:
- `IMessagingComposer::send_compose`
- `EndpointV2::send_compose`
- `EndpointStorage::set_compose_queue`
- `IMessagingComposer::clear_compose`
- `EndpointV2::clear_compose`
- `EndpointStorage::set_compose_queue`
- `ILayerZeroReceiver::lz_receive` and `ILayerZeroComposer::lz_compose` are interface definitions only in this surface; `EndpointV2::clear` does not invoke either one

## 3. Auth Boundary Analysis
- `EndpointV2::clear` is gated by `EndpointV2::require_oapp_auth`
- `EndpointV2::require_oapp_auth` requires:
- `caller == receiver`
- or `EndpointV2::delegate(env, receiver).as_ref() == Some(caller)`
- then `caller.require_auth()`
- Result:
- unauthorized third party cannot clear
- delegate can clear only for the `receiver` whose delegate slot points to that delegate
- composer has no special rights in `EndpointV2::clear`
- `EndpointV2::clear_compose` is separately gated by `composer.require_auth()`
- `EndpointV2::clear_compose` does not consult OApp delegate state
- Result:
- receiver/delegate path and composer path are disjoint
- no receiver/composer auth confusion in the reviewed code

## 4. Payload / Nonce Binding Analysis
- `EndpointV2::verify` commits `(receiver, origin.src_eid, origin.sender, origin.nonce, payload_hash)` through `EndpointV2::inbound`
- `EndpointV2::clear` reconstructs `payload = build_payload(env, guid, message)`
- `EndpointV2::clear_payload` requires:
- `nonce <= EndpointV2::inbound_nonce(env, receiver, src_eid, sender)`
- `keccak256(env, payload) == EndpointV2::inbound_payload_hash(env, receiver, src_eid, sender, nonce)`
- `EndpointV2::clear_payload` then deletes exactly `EndpointStorage::InboundPayloadHash { receiver, src_eid, sender, nonce }`
- Result:
- `clear()` is bound to receiver identity
- `clear()` is bound to origin path `(src_eid, sender, nonce)`
- `clear()` is bound to the exact `guid` and `message` pair through `build_payload` + `keccak256`
- same nonce with different payload cannot be cleared
- same payload against different receiver/origin path cannot be cleared
- same message cannot be cleared twice because the first clear removes the stored hash
- `EndpointV2::clear` does not mutate `EndpointStorage::InboundNonce`
- nonce progression remains verify-side only
- compose path binding:
- `EndpointV2::send_compose` keys storage by `(from, to, guid, index)`
- `EndpointV2::clear_compose` reads `EndpointV2::compose_queue(env, from, composer, guid, index)`
- `EndpointV2::clear_compose` requires `keccak256(env, message)` to match that exact slot
- successful compose clear writes the received marker into the same `(from, composer, guid, index)` slot

## 5. Strongest Real Candidate Issues
- Premature clear by `receiver` or its delegate before local business logic execution
- Does not survive:
- `EndpointV2::clear` is explicitly pull mode
- only `receiver` or its configured delegate can trigger it
- reviewed code does not promise endpoint-enforced execution-before-clear
- this is receiver-controlled consumption, not unauthorized delivery
- Receiver/composer confusion
- Does not survive:
- `EndpointV2::clear` and `EndpointV2::clear_compose` operate on different storage keys and different auth principals
- no code path converts a verified inbound packet into a compose clear or vice versa
- ABA handling failure in this surface
- Does not survive here:
- `ILayerZeroReceiver::lz_receive` and `ILayerZeroComposer::lz_compose` are not invoked by `EndpointV2::clear`
- the pull-mode clear path is only payload-consumption bookkeeping
- no endpoint-side reentrancy-sensitive delivery step exists in these reviewed functions

## 6. Refuted Concerns
- Unauthorized clear / delivery:
- killed by `EndpointV2::require_oapp_auth`
- `tests/endpoint_v2/clear.rs:test_clear_failure_unauthorized_caller`
- `tests/endpoint_v2/clear.rs:test_clear_failure_wrong_delegate`
- Delegate abuse outside the receiver’s scope:
- killed by `EndpointV2::delegate(env, receiver)` lookup inside `EndpointV2::require_oapp_auth`
- `tests/endpoint_v2/clear.rs:test_clear_success_delegate_can_clear` shows only the configured receiver delegate succeeds
- Premature clear by non-owner path:
- killed by `caller.require_auth()` after identity check
- Double clear / double execution:
- killed by `EndpointV2::clear_payload` removing `InboundPayloadHash`
- second clear fails `EndpointError::PayloadHashNotFound`
- `tests/endpoint_v2/clear.rs:test_clear_failure_duplicate_clear`
- Different payload against same nonce:
- killed by `keccak256(build_payload(guid, message)) == stored payload hash`
- `tests/endpoint_v2/clear.rs:test_clear_failure_wrong_payload_hash`
- Payload-consumption mismatch:
- killed by exact stored-hash comparison in `EndpointV2::clear_payload`
- Nonce advancement with delivery inconsistency:
- killed by `EndpointV2::clear_payload` not mutating `InboundNonce`
- verify-side only advancement in `EndpointV2::inbound` / `EndpointV2::insert_and_drain_pending_nonces`
- `tests/endpoint_v2/clear.rs:test_clear_does_not_change_inbound_nonce`
- Clearing an unverified or not-yet-committed nonce:
- killed by `nonce <= inbound_nonce` and stored-hash existence check in `EndpointV2::clear_payload`
- `tests/messaging_channel/clear_payload.rs:test_clear_payload_not_stored`
- `tests/messaging_channel/clear_payload.rs:test_clear_payload_payload_hash_not_found_when_nonce_is_checkpointed_but_missing`
- Message delivery to the wrong logical recipient:
- killed by `receiver` being part of the storage key for `InboundPayloadHash`
- wrong receiver path cannot satisfy `EndpointV2::clear_payload`
- Wrong composer clearing another composer’s queue:
- killed by `EndpointV2::compose_queue(env, from, composer, guid, index)` keying
- `tests/messaging_composer/clear_compose.rs:test_clear_compose_not_found_when_wrong_composer_and_does_not_mutate`
- Double compose clear:
- killed by received-marker overwrite in `EndpointV2::clear_compose`
- `tests/messaging_composer/clear_compose.rs:test_clear_compose_not_found_when_already_cleared`

## 7. Verdict
- No real issue found

## 8. If A Candidate Exists, Exact Broken Assumption
- None
