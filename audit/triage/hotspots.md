# Audit Hotspots

Likely high-value review zones based on architecture, functionality, and contest-declared focus areas. No bugs are asserted — these are prioritization indicators.

## Tier 1 — Highest Priority

### H1: DVN __check_auth (auth.rs)
- **Rationale**: Single point of authorization for all DVN operations. Combines VID, expiration, admin signature, replay protection, and multisig. Any bypass = full DVN compromise.
- **Focus**: Signature validation ordering, replay protection completeness, admin bypass for set_admin, upgrade context validation.

### H2: Inbound Nonce and Pending Nonces (messaging_channel.rs)
- **Rationale**: Core ordering mechanism. Bounded at 256 entries. Handles insert, drain, skip, nilify, burn. Off-by-one or boundary errors could block or allow unauthorized message processing.
- **Focus**: insert_and_drain_pending_nonces boundary conditions, binary_search correctness, drain loop termination, nonce == inbound_nonce edge cases.

### H3: commit_verification (receive_uln.rs)
- **Rationale**: Permissionless function that bridges DVN attestations to Endpoint state. Quorum check logic is security-critical.
- **Focus**: verifiable_internal correctness, optional DVN threshold counting, confirmation cleanup, double-commit prevention.

### H4: Fee Payment and Distribution (endpoint_v2.rs)
- **Rationale**: Balance-based fee detection. Race condition mitigations for ZRO token change. Refund logic.
- **Focus**: Balance manipulation via direct transfers, insufficient fee edge cases, ZRO race condition comment at line 279, overflow in fee accumulation.

## Tier 2 — High Priority

### H5: Multisig Verification (utils/multisig.rs)
- **Rationale**: Underpins DVN security. secp256k1 M-of-N signature verification.
- **Focus**: Signer ordering enforcement, duplicate signature detection, threshold validation, recovery correctness.

### H6: Packet Codec (message-lib-common/packet_codec_v1.rs)
- **Rationale**: Encodes/decodes packets crossing trust boundaries. Incorrect encoding = wrong receiver, wrong nonce.
- **Focus**: Field ordering, length handling, bytes32 padding/truncation.

### H7: Worker Options Parsing (message-lib-common/worker_options.rs)
- **Rationale**: Splits binary options blob into executor and DVN options. Malformed input could cause unexpected behavior.
- **Focus**: Length validation, option type boundaries, index-based DVN option mapping.

### H8: Library Manager — Library Selection (message_lib_manager.rs)
- **Rationale**: Determines which library processes each message. Incorrect selection = wrong verification path.
- **Focus**: Default vs OApp library precedence, library validity checking, blocked library handling.

### H9: Buffer Reader (utils/buffer_reader.rs)
- **Rationale**: Parses binary data from potentially untrusted sources.
- **Focus**: Bounds checking, remaining bytes validation, type size assumptions.

## Tier 3 — Medium Priority

### H10: TTL Configuration (utils/ttl_configurable.rs + common-macros/storage.rs)
- **Rationale**: TTL griefing is contest-declared focus. If critical storage expires, protocol may break.
- **Focus**: TTL extension thresholds, upper cap enforcement, extension during high-traffic vs low-traffic.

### H11: RBAC (utils/rbac.rs)
- **Rationale**: Role management for workers. Incorrect RBAC = privilege escalation.
- **Focus**: Role assignment/revocation, role checking in sensitive operations.

### H12: Treasury Fee Calculation (treasury/treasury.rs)
- **Rationale**: Treasury fee path must not block messages. Censorship vector.
- **Focus**: Fee return values, panic conditions, ZRO fee lib interaction.

### H13: Messaging Composer (endpoint-v2/messaging_composer.rs)
- **Rationale**: Compose queue for multi-stage execution. Less critical but state-affecting.
- **Focus**: Compose message hash validation, compose queue ordering.

### H14: OApp Config Merging (uln-302/types.rs)
- **Rationale**: OApp configs merge with defaults. Incorrect merging could weaken security.
- **Focus**: apply_default_config logic, validate_at_least_one_dvn, validate_oapp_config.
