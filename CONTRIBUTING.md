# Contributing to Milo

Thank you for your interest in contributing to Milo! We welcome contributions to help make Aptos the easiest and most gas-efficient chain for Zero-Knowledge applications.

## Development Workflow

### Prerequisites
- [Rust](https://rustup.rs/) (edition 2021, stable)
- [Aptos CLI](https://aptos.dev/tools/aptos-cli/) (`v9.6.0` or higher)

### Building
```bash
cargo build --release
```

### Running Tests
Run the Rust integration test suite:
```bash
cargo test
```

Run the Move verifier unit & benchmark tests:
```bash
cd move
aptos move test
```

Run the end-to-end pipeline verification script:
```bash
./scripts/e2e_test.sh
```

## Pull Requests & Issues
1. Fork the repo and create your feature branch: `git checkout -b feat/my-new-feature`.
2. Ensure tests pass before opening a PR.
3. Open a PR with a clear description of the problem solved.

## License
By contributing, you agree that your contributions will be licensed under the [Apache-2.0 License](LICENSE).
