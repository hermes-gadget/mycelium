# CI Fix Report

Date: 2026-08-29

## Failure

GitHub Actions run `32644498577` failed in the Clippy step at commit
`f66ae496c89d5d4d321d2cc38d8f7776d612eda1`. The build, firmware SDK ABI, and
test steps were skipped after that failure.

CI had updated to Rust/Clippy 1.98.0, which enabled the
`chunks_exact_to_as_chunks` lint under `-D warnings`. The worktree initially
used a stale Rust 1.97.0 installation, so the first local Clippy run did not
reproduce the newer lint. Updating the local stable toolchain to the same
1.98.0 release reproduced the CI findings.

## Fix

Replaced all three constant-size `chunks_exact` iterators reported by Clippy
with their equivalent `as_chunks` forms:

- RGB565 byte-order conversion in `core/display/src/framebuffer.rs`
- framebuffer PNG encoding in `core/display/src/window.rs`
- GPS waypoint pair conversion in `core/bridge/src/ffi.rs`

The substitutions preserve the existing behavior. Display RGB565 inputs are
already validated or allocated as complete two-byte pixels, and the waypoint
slice is constructed with exactly `point_count * 2` elements. No dependencies,
unsafe pointer operations, FFI signatures, or project structure were changed.

## Verification

All checks passed locally with Rust 1.98.0:

- `cargo fmt --all -- --check`
- `cargo clippy --workspace --all-targets -- -D warnings`
- `cargo build --workspace`
- `cargo test --workspace` (227 tests passed)
- `./firmware-sdk/tests/check_abi.sh`

The replacement GitHub Actions run is triggered and verified after this report
and the code changes are pushed to `origin/master`.
