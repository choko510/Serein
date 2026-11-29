# Development bootstrap (PR-101)

[ADR-DEV-001](https://github.com/choko510/Serein-docs/blob/dec7fd937d0ca01c84bb906f16ee219834d5e585/docs/adr/ADR-DEV-001-practical-development.md) supersedes the former isolation-first procedure. Windows x64 is the primary development target. All topics may start now; six-OS canaries, receipts and independent verification are not development gates.

## Source baseline

[upstream-pin.json](../sync/upstream-pin.json) records the original upstream commit/tree, nine manifest/lock/toolchain file identities, and Rust 1.99.1 (declared MSRV 1.99). It is an upstream reference, not a requirement that topic branches retain identical locks after authorized changes. Keep upstream read-only; use the current topic or integration checkout for development. Review the diff against upstream before changing the pin. Shared manifests, locks, CI and patch registration belong to the Integrator.

## Windows x64 setup

Install Git, rustup, Visual Studio 2022 or newer C++ Build Tools (MSVC x64/x86 and Windows SDK), CMake, libclang (LLVM) and WebView2 Runtime. Use x64 Developer PowerShell if the normal shell cannot locate MSVC. Upstream README also requires the standard C/C++ toolchain for bundled BoringSSL.

From the repository root in PowerShell:

```powershell
rustup toolchain install 1.99.1-x86_64-pc-windows-msvc --profile minimal --component rustfmt --component clippy
rustc -Vv
cargo -V
cmake --version
git rev-parse HEAD
cargo fetch --locked
cargo check --locked -p serein --bin serein
cargo build --locked -p serein --features demo
cargo run --locked -p serein --features demo -- --demo
```

Use an x64 MSVC host toolchain (check the host line of rustc -Vv); do not silently change the pinned Rust version or regenerate Cargo.lock to fix missing tools. If libclang is not discovered, set LIBCLANG_PATH to the installed LLVM bin directory containing libclang.dll. Install other native dependencies only when the actual compiler error identifies them. Normal builds can fetch pinned dependencies; after a successful fetch use --offline if needed. Linux/macOS developers may follow the upstream README and platform support guide instead.

## Smoke check and debugging

Use the built-in demo, without real accounts or credentials, while known security issues remain. Check that the main window opens, sample channels/messages render, basic navigation and settings work, and closing/reopening does not crash. Do not interpret demo success as live Discord compatibility.

For a reproducible build failure or startup issue, run the failing command again and capture its output locally:

```powershell
cargo build --locked -p serein --features demo 2>&1 | Tee-Object -FilePath build.log
$LASTEXITCODE
$env:RUST_BACKTRACE = '1'
cargo run --locked -p serein --features demo -- --demo 2>&1 | Tee-Object -FilePath demo.log
$LASTEXITCODE
Remove-Item Env:RUST_BACKTRACE -ErrorAction SilentlyContinue
```

Report checkout SHA, OS/architecture, exact command, exit code, steps and relevant error lines. Inspect/redact logs before sharing; no credentials, cookies, private messages or private paths. Default source builds use the separate development-data directory, but do not assume this is a security sandbox. Do not test with real accounts until known serious issues are addressed.

## Normal CI (Integrator handoff)

AI 06 owns workflow changes. Proposed minimal PR checks: windows-2025 x64, checkout with persist-credentials false, read-only contents permission, no secrets, pinned Rust 1.99.1 and native dependencies above. Run `cargo check --locked -p serein --bin serein` and `cargo build --locked -p serein --features demo`; add focused tests for changed code. Use standard disposable hosted runners, no public executable artifacts or release jobs. Existing tests remain available; do not hide failures. Linux checks are optional when useful. Do not require full workspace/OS/feature matrices for everyday PRs.

The inherited release.yml has a scheduled release and write permission. The extension-catalog and package workflows also need review for writeback/publication triggers. The Integrator/owner must stop inherited automatic release, distribution and writeback; this topic does not modify workflow files or repo settings. Do not manually dispatch packaging/release workflows. Ordinary read-only PR checks can run without the former isolation gate; remove the temporary skip-ci practice. No main push or release is authorized.

## Verification

Initial upstream commit/tree and nine file hashes were retrieved via GitHub API in the preceding commit. The current update preserves those values and removes outdated execution gates. Local Rust and native startup are not verified; the development host and CI must report actual results. Previous isolation design remains in Git history, not an active requirement.
