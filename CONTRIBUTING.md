# Contributing to tutti-scala

## What belongs here

Reading the two file formats of the Scala program, and nothing else. The tunings they are read into,
`Temperament` and `KeyMapping`, and the maths of a tuning belong to
[tutti-music](https://github.com/tutti-audio/tutti-units). This crate takes bytes and opens no file.

## Checks

```bash
cargo fmt --all --check
cargo clippy --all-targets --locked -- -D warnings
cargo test --locked
RUSTDOCFLAGS="-D warnings" cargo doc --no-deps --locked
cargo deny check
ci/check-revisions.sh Cargo.lock
ci/check-revisions-test.sh
```

`.github/workflows/ci.yml` also builds for `wasm32-unknown-unknown`, `x86_64-unknown-none` and
`thumbv7em-none-eabihf`. The last two have no std, so keep it out. CI checks the lower bound of each
dependency and the list of files in the package, too.

The README's Rust example is compiled and run by `cargo test`.

## Dependencies

The sibling tutti-audio repositories are git dependencies, pinned by revision. `Cargo.lock`
takes one revision of each repository, or the types do not unify; `ci/check-revisions.sh`
checks it.

## Minimum Rust version

Rust 1.100, the toolchain `rust-toolchain.toml` pins. Raising it is a minor release.

## Releasing

The sibling crates are git dependencies until they are published, and crates.io refuses a
crate with a git dependency, so tutti-units' crates are published first.
