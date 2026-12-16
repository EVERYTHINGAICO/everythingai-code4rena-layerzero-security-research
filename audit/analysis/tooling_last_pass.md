# Tooling-Assisted Last Pass

## 1. Commands Executed
1. `cargo test --workspace -- --nocapture`
2. `cargo clippy --workspace --all-targets --all-features -- -W clippy::all`
3. `cargo audit`
4. `rg -n "unwrap\(|expect\(|panic!|todo!|unimplemented!|unsafe|balance\(|refund|nonce|payload_hash|clear\(|verify\(|commit|set_admin|set_signer|set_threshold|extend_ttl|require_.*auth|__check_auth" contracts`
5. `rg -n "TODO|FIXME|XXX|HACK|NOTE|SAFETY|invariant|assume|should never|unreachable" contracts`

## 2. Command Failures / Unavailable Tools
- `cargo test --workspace -- --nocapture`
  - interrupted after the trybuild tail stalled at `test tests/ui/contract_impl/pass/basic.rs [should pass] ...`
  - exit code `1` was from manual `^C`, not an observed contract test failure
- `cargo audit`
  - unavailable in this environment
  - output: `error: no such command: audit`
- `rg -n "unwrap\(|expect\(|panic!|todo!|unimplemented!|unsafe|balance\(|refund|nonce|payload_hash|clear\(|verify\(|commit|set_admin|set_signer|set_threshold|extend_ttl|require_.*auth|__check_auth" contracts`
  - output was very large and truncated by tooling

## 3. High-Signal Findings From Tooling
- `cargo test --workspace -- --nocapture`
  - no new failing behavior surfaced from `contracts/common-macros/src/storage.rs`
  - no new failing behavior surfaced from `contracts/utils/src/rbac.rs`
  - no new failing behavior surfaced from `contracts/workers/worker/src/worker.rs`
  - no new failing behavior surfaced from `contracts/message-libs/treasury/src/treasury.rs`
  - no new failing behavior surfaced from `contracts/message-libs/blocked-message-lib/src/lib.rs`
  - visible target-file-related panics were expected negative tests / auth rejections / `#[should_panic]` cases
- `cargo clippy --workspace --all-targets --all-features -- -W clippy::all`
  - exit code `0`
  - warnings were test/style only
  - no security-relevant clippy output landed in `contracts/common-macros/src/storage.rs`
  - no security-relevant clippy output landed in `contracts/utils/src/rbac.rs`
  - no security-relevant clippy output landed in `contracts/workers/worker/src/worker.rs`
  - no security-relevant clippy output landed in `contracts/message-libs/treasury/src/treasury.rs`
  - no security-relevant clippy output landed in `contracts/message-libs/blocked-message-lib/src/lib.rs`
- `rg -n "unwrap\(|expect\(|panic!|todo!|unimplemented!|unsafe|balance\(|refund|nonce|payload_hash|clear\(|verify\(|commit|set_admin|set_signer|set_threshold|extend_ttl|require_.*auth|__check_auth" contracts`
  - `contracts/common-macros/src/storage.rs`: `generate_storage`, `gen_accessor_methods`
  - `contracts/utils/src/rbac.rs`: `grant_role`, `revoke_role`, `set_role_admin`, `remove_role_admin`, `grant_role_no_auth`, `revoke_role_no_auth`, `set_role_admin_no_auth`, `remove_role_admin_no_auth`
  - `contracts/workers/worker/src/worker.rs`: `set_admin`, `require_admin_auth`, `set_admin_by_admin`, `set_admin_no_auth`
  - `contracts/message-libs/treasury/src/treasury.rs`: `withdraw_token`, `get_fee`
  - `contracts/message-libs/blocked-message-lib/src/lib.rs`: `set_config`, `get_config`, `quote`, `send`
- `rg -n "TODO|FIXME|XXX|HACK|NOTE|SAFETY|invariant|assume|should never|unreachable" contracts`
  - no production `TODO` / `FIXME` / `HACK` hit in the five target files

## 4. Top 3 Concrete Candidate Leads
1. `contracts/workers/worker/src/worker.rs::set_admin_no_auth`
   - zero-admin state is explicitly allowed
   - closest residual operational edge from the target set
2. No new serious lead from `contracts/common-macros/src/storage.rs`
3. No new serious lead from `contracts/utils/src/rbac.rs`, `contracts/message-libs/treasury/src/treasury.rs`, or `contracts/message-libs/blocked-message-lib/src/lib.rs`

## 5. Leads Rejected Immediately
- `contracts/common-macros/src/storage.rs::generate_storage`
  - mechanical typed storage codegen only
- `contracts/common-macros/src/storage.rs::gen_accessor_methods`
  - emits getter/setter/remover/`has`/TTL helper logic only
  - no auth surface
- `contracts/utils/src/rbac.rs::grant_role`
  - gates on `caller.require_auth()` and `ensure_if_authorizer_or_role_admin`
- `contracts/utils/src/rbac.rs::revoke_role`
  - gates on `caller.require_auth()` and `ensure_if_authorizer_or_role_admin`
- `contracts/utils/src/rbac.rs::set_role_admin`
  - `#[only_auth]`
- `contracts/utils/src/rbac.rs::remove_role_admin`
  - `#[only_auth]`
- `contracts/utils/src/rbac.rs::grant_role_no_auth`
  - internal helper only
- `contracts/utils/src/rbac.rs::revoke_role_no_auth`
  - internal helper only
- `contracts/utils/src/rbac.rs::set_role_admin_no_auth`
  - internal helper only
- `contracts/utils/src/rbac.rs::remove_role_admin_no_auth`
  - internal helper only
- `contracts/workers/worker/src/worker.rs::set_admin_no_auth`
  - allows zero-admin state
  - not enough for HM/M from this file alone because `contracts/workers/worker/src/worker.rs::set_admin` is still `#[only_auth]` and remains an authorizer-controlled recovery path
- `contracts/message-libs/treasury/src/treasury.rs::withdraw_token`
  - explicit `#[only_auth]` owner drain surface
- `contracts/message-libs/treasury/src/treasury.rs::get_fee`
  - quote-only fee logic
  - no new accounting break beyond the already surviving `EndpointV2::pay_messaging_fees` issue
- `contracts/message-libs/blocked-message-lib/src/lib.rs::set_config`
  - unconditional `panic_with_error!`
- `contracts/message-libs/blocked-message-lib/src/lib.rs::get_config`
  - unconditional `panic_with_error!`
- `contracts/message-libs/blocked-message-lib/src/lib.rs::quote`
  - unconditional `panic_with_error!`
- `contracts/message-libs/blocked-message-lib/src/lib.rs::send`
  - unconditional `panic_with_error!`

## 6. Best Next Candidate To Validate
- No new serious candidate remains inside the five residual hotspot files
- repo-wide, the best remaining submission candidate is still `contracts/endpoint-v2/src/endpoint_v2.rs::pay_messaging_fees`

## 7. If No Serious Lead Exists, Say So Clearly
- No new serious lead exists in `contracts/common-macros/src/storage.rs`, `contracts/utils/src/rbac.rs`, `contracts/workers/worker/src/worker.rs`, `contracts/message-libs/treasury/src/treasury.rs`, or `contracts/message-libs/blocked-message-lib/src/lib.rs`
