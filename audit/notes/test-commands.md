# Test Commands

## Prerequisites

- **Rust**: 1.90.0 with `wasm32v1-none` target
  - Automatically installed via `rust-toolchain.toml` when using rustup
- **Stellar CLI**: Required for building WASM contracts
  - Install: https://developers.stellar.org/docs/tools/developer-tools/cli/install-cli

## Build Commands

### Build all contracts to WASM
```bash
cd workspace/repo/2026-04-layerzero/contracts/protocol/stellar
stellar contract build
```

## Test Commands

### Run all tests
```bash
cd workspace/repo/2026-04-layerzero/contracts/protocol/stellar
cargo test
```

### Run tests for a specific contract
```bash
cd workspace/repo/2026-04-layerzero/contracts/protocol/stellar
cargo test -p endpoint-v2
cargo test -p uln-302
cargo test -p dvn
cargo test -p worker
cargo test -p utils
cargo test -p common-macros
cargo test -p treasury
```

### Run a specific test
```bash
cargo test -p endpoint-v2 -- test_name
```

### Run tests with output
```bash
cargo test -- --nocapture
```

## Environment Notes

- Workspace root: `contracts/protocol/stellar/`
- Workspace uses Cargo workspace manifest at root
- Tests include both unit tests and integration tests
- Integration tests are out of scope for findings but useful for understanding behavior

## Reproduction Notes

[Space for future reproduction notes during audit phase]

---

### PoC Environment Setup

[To be filled during audit phase when writing PoCs]

```bash
# Example PoC test structure:
# 1. Create test file in appropriate test directory
# 2. Import necessary test fixtures
# 3. Setup contract instances
# 4. Execute attack scenario
# 5. Assert invariant violation
```
