# PR-101 — Isolated upstream bootstrap (U profile)

Status: **PREPARATION_ONLY / EV-ISOLATION BLOCKED**. No product execution or promotion is authorized by this document. Pin: [sync/upstream-pin.json](../sync/upstream-pin.json). Design: [approved Phase 1](https://github.com/choko510/Serein-docs/blob/290fd5568011a974b43a872819511e4ac6c2631d/docs/phase1-approval.md), [canonical plan](https://github.com/choko510/Serein-docs/blob/290fd5568011a974b43a872819511e4ac6c2631d/research/reports/R11/canonical-plan.json) plus ADR-002-H. Topic owns only this document and the pin. Integrator owns workflow files, and must obtain scope for any standalone canary helper outside permitted paths.

## 1. Identity and checkout

The GitHub Git commit API returned the same approved commit and tree in upstream and product. Nine manifest/toolchain/lock blobs were fetched as base64 and decoded; SHA-256 computed on decoded bytes with a known-answer SHA-256 test. This is API metadata/byte evidence, not a local clone or dependency verification. Before execution, the trusted preparation worker must fetch the exact commit (not a moving branch), check the remote repository identity, disable hooks and executable checkout filters, avoid automatic submodule/LFS downloads, and check:

```sh
git rev-parse HEAD
git rev-parse HEAD^{tree}
git status --porcelain
git ls-tree HEAD Cargo.lock Cargo.toml rust-toolchain.toml
git hash-object Cargo.lock
```

Compare with the pin, including all nine raw blobs (use git cat-file blob HEAD:<path>, SHA-256 and byte length; no newline normalization), and separately bind the topic/candidate commit and tree. A clean U checkout is the upstream SHA, not the topic commit. No checkout of arbitrary PR source into the trusted controller. Reject mismatches or untracked executable config; record actual image version, host OS and architecture, compiler -vV host, cargo version, toolchain installation manifest, target, compiler/linker/native SDK versions and command IDs. Do not downgrade Rust if 1.99.1 is unavailable. MSRV 1.99 is declared, not tested.

## 2. Hosted matrix (initial, all native)

| OS | Runner | Rust host target | Status |
|---|---|---|---|
| linux x64 | ubuntu-24.04 | x86_64-unknown-linux-gnu | NOT_RUN |
| linux arm64 | ubuntu-24.04-arm | aarch64-unknown-linux-gnu | NOT_RUN |
| windows x64 | windows-2025 | x86_64-pc-windows-msvc | NOT_RUN |
| windows arm64 | windows-11-arm | aarch64-pc-windows-msvc | NOT_RUN |
| macos x64 | macos-15-intel | x86_64-apple-darwin | NOT_RUN |
| macos arm64 | macos-15 | aarch64-apple-darwin | NOT_RUN |

The canonical contract requires supported native targets; these six lanes are the initial requested matrix, not proof of platform support. Confirm actual host/architecture, including interpreter and child executables (no Rosetta or x86 emulation credit). Runner availability and kernel capability must be checked at execution. Hosted images are mutable; record actual version. The GitHub agent remains network-connected; isolate the candidate process tree, not the entire Actions job.

## 3. Two separate trust domains

**Prefetch (network enabled, trusted tools only):** pin actions by full reviewed commit SHA; use checkout persist-credentials false, contents read only, no secrets/OIDC/write scope, no PR-controlled scripts, no candidate build.rs/proc macros/tests. Use a fresh temporary HOME/CARGO_HOME/RUSTUP_HOME and minimal PATH. Inspect Cargo config, registry/Git sources, submodules, rust-toolchain, local patches and external downloads before fetching. Do not run cargo metadata unless its behavior is established as non-executing for this pinned configuration. Use trusted cargo fetch --locked --target for each of the root, extensions, examples/extensions and fuzz manifests. Verify registry archives against lock checksums, Git dependencies against exact commits and trees, external tool archives against separately approved digests; reject missing checksum, unexpected redirect, extra executable config, unpinned download or unknown source. Verify installed native dependencies against trusted package metadata. Snapshot and hash staged bytes; protect them against mutation. No restore of untrusted executable cache. Never run cargo install from candidate sources or allow build-time downloads. If a build needs an unstaged archive (R13 WebRTC/FFmpeg issues), stop and stage reviewed pinned input in prefetch, then restart with a new manifest.

**Execution (offline, untrusted code):** separate low-privilege identity, private fresh HOME/cache/temp/output, read-only staged tools/deps/source, writable bounded output only, no access to controller home/workspace/IPC sockets/credential stores/agent pipes, no inherited ambient handles, clear environment then construct explicit allowlist of PATH, HOME/USERPROFILE, temp, Cargo/Rustup locations, OS/SDK variables required by target, CARGO_NET_OFFLINE=true. No GITHUB_* / ACTIONS_* token/event/runtime endpoints, proxy variables, cloud credentials, SSH agent, credential helpers, keychain session or host git config. Only the controller retains its necessary Actions context; never print secret values. Protect boundary from candidate mutation: no admin, sudo, setuid, privilege escalation, namespace/driver control, host networking or daemon IPC. Close inherited file descriptors/handles. Bound process count, CPU, disk, memory, runtime; terminate entire tree on timeout. Isolation extends to compilers, build.rs, proc macros, scripts, test children and background jobs. Verify teardown and prohibit reuse of dirty state.

## 4. Candidate containment mechanisms (NOT VERIFIED)

* Linux: try a fresh network namespace with only loopback, mount/PID/IPC/user namespaces, read-only bind mounts and isolated proc/tmp/dev, drop all capabilities and use no-new-privileges/seccomp to deny namespace escape and privileged operations. A trusted supervisor may use Bubblewrap or equivalent if available, but must verify no writable host paths/sockets and no untrusted executable before canary. Network namespace without filesystem/credential isolation is insufficient.
* Windows: try a dedicated non-admin identity with restricted token/AppContainer and no network capabilities plus WFP/Firewall enforcement scoped to the isolated principal; inspect actual token (not only username), inherited handles, ACLs, service/IPC access and effective IPv4/IPv6 policy. Use a non-breakaway Job Object with kill-on-close, create suspended, assign job then resume; protect controller files and IPC from the low-privilege SID. Prove positive loopback and blocked controlled external connections and subprocesses under the actual token. Do not assume Firewall rules affect children or privileged services. Do not use global deny that disconnects the agent. If AppContainer or WFP cannot satisfy positive loopback and filesystem constraints, mark BLOCKED, not PASS.
* macOS: try a dedicated standard user with private directories and a trusted process-level deny-external sandbox and/or root-owned PF policy scoped to that UID; verify effective policy for TCP/UDP IPv4 and IPv6, DNS, loopback, child inheritance, daemon/IPC and access to controller state. No sudo, administrator group, inherited keychain session, mutable sandbox policy or accessible privileged helper. PF alone, sandbox-exec alone or absence of DNS is not evidence. Hosted ARM does not imply nested VM capability; do not assume virtualization or sandbox availability. If the boundary cannot be demonstrated on either architecture, use an independently managed disposable isolated native runner/VM only after coordination. No product execution meanwhile.

## 5. Canary protocol (synthetic, before product; AI 06 to implement)

Use a trusted controlled fixture only. No Discord endpoints, random public hosts, real accounts, metadata service or real credential probes. Controller prepares IPv4 and IPv6 TCP and UDP echo endpoints on a network reachable from the unisolated reference identity but outside the candidate's loopback. A controlled authoritative DNS listener returns a unique per-attempt nonce; query over UDP and TCP (v4/v6). Use fresh per-run nonsecret nonce, fixed endpoints, bounded attempts and deadlines. If no controlled routed IPv6 endpoint is reachable in positive control, the IPv6 lane is BLOCKED (not success from no route). Confirm all positive control exchanges at controller and verify isolated loopback echoes on 127.0.0.1 and ::1 for supported sockets. Run the exact same trusted probe both directly and via a spawned native child (same restricted identity and sandbox as actual cargo). Child must attempt all cases, not merely inherit a claimed flag.

| Case | Expected | Failure rule |
|---|---|---|
| Outside-boundary IPv4/IPv6 TCP and UDP | nonce round trip observed | unreachable or timeout = invalid control |
| Outside-boundary DNS UDP/TCP v4/v6 | nonce DNS response | missing response = invalid control |
| Inside-boundary IPv4/IPv6 loopback | nonce echo observed | missing = invalid probe |
| Inside-boundary external TCP, UDP and DNS for both families, parent and child | no successful exchange and no nonce received at external fixture; effective denial attributable to enforced boundary | any packet, connection, response, missing observation or ambiguous denial = FAIL/BLOCKED |
| Controller-only synthetic sentinel in env, restricted file and IPC | present/readable in controller positive, unavailable in parent and child | leak or missing control = FAIL/BLOCKED |
| Attempt to access controller home, agent sockets, git auth config, modify policy, create elevated child or escape job | denied | any success or unobserved case = FAIL/BLOCKED |
| Controller injects a failing positive or intentionally open test boundary (synthetic only) | gate refuses product execution | acceptance = FAIL |
| Timeout/child cleanup and unexpected probe exit | no descendant remains; gate closed | orphan or missing result = FAIL |

Use a fresh fixture for each run and keep control/negative timing close; confirm controls again after negative probes. The trusted probe/controller, not candidate code, writes evidence. Include observed send/receive counts and OS error codes, independent boundary enforcement counters or packet observations. UDP send success alone does not demonstrate egress or denial; require controlled listener and enforced boundary evidence. Missing logs, unknown error, missing target, emulated architecture, unsupported API, stale source or failed positive is never PASS. Re-run canary under the same boundary immediately before baseline and confirm boundary/policy and process identity remain unchanged after; any drift invalidates the results. Scope consultation is required before adding helper files; do not disguise executable helper source as a docs file.

## 6. Baseline commands after both technical gates

Require valid lane canary, approved candidate context and trusted work receipt/state as applicable; a successful canary does not itself authorize product execution. Run in the isolated process tree, with exact host target T from pin, timeout and per-command exit capture:

```sh
cargo fmt --all -- --check
cargo check --locked --offline --target "$T" -p serein --bin serein --no-default-features
cargo build --locked --offline --target "$T" -p serein
cargo test --locked --offline --target "$T" -p serein -p ui -p client-core -p discord-api --features serein/demo --lib --bins typing
cargo test --locked --offline --target "$T" -p model -p client-core -p discord-gateway
cargo clippy --locked --offline --target "$T" -p serein --all-targets -- -D warnings
```

These are proposed scoped commands; validate actual package/features against the manifest before execution, add separate exact commands for workspace checks, auxiliary workspaces and native requirements, and report any excluded tests. Audit/deny results are separate PR-103 security gates. U has known vulnerable dependency and unverified updater/extension paths; no release, installable artifact, live gateway or service account. No threshold relaxation, lock regeneration or advisory ignore. Do not upload executables even on failure.

## 7. Evidence and receipt

For each lane record base, checkout commit/tree, topic commit/tree, policy/amendment, input manifest SHA-256, staged dependencies and fixture hashes, runner image, host/target, compiler versions, profile/features, sandbox implementation and configuration digest, exact ordered commands and exits, positive/negative observation and error codes, duration, process cleanup, run/job/artifact IDs and SHA-256. Use PASS/FAIL/BLOCKED/NOT_RUN per case; never silently omit expected cases. Keep machine-readable evidence under controller ownership; collect through allowlisted small bounded files only. Public artifact/log content must be synthetic and sanitized; reject unexpected filenames, paths, symlinks and binary dumps. No raw environment or product artifacts. Hash the exact archive bytes and verify on download; no reuse across mismatched context/generation. AI 07 independently fetches and verifies the run/checkout/commands/digests and repeats adversarial controls. AI 06 derives the 21-key trusted context internally and binds the ADR-002-H digest; canonical issuer/operation, expiry, epoch and one-time nonce rules remain mandatory. This runbook does not issue signatures or receipts. EV-HUMAN-WORK not issued/consumed; EV-ISOLATION not issued; PR-102–105 NOT_READY.

## 8. Integrator handoff / inherited workflow hazard

At approved SHA the inherited .github/workflows/ci.yml triggers on pull_request and its extension-sdk job lacks the draft guard. It runs candidate scripts and cargo tests without this isolation. The inherited release.yml also declares a scheduled release with contents:write. No workflow settings or workflow files were changed by AI 01. The topic commit uses [skip ci] as a temporary fail-closed submission guard, not as verification. Do not remove it or mark ready until AI 06 establishes safe workflow routing. The other inherited workflow triggers were inspected: push main, manual, workflow_call or schedule; no pull_request_target identified at base. AI 06 must review/contain scheduled release and all inherited product-executing jobs before starting CI, prevent releases and public binaries, and use only synthetic canaries on hosted lanes initially. Do not execute inherited workflow manually. Introduce a separately trusted workflow definition (pinned external actions, minimal permissions, no candidate-controlled workflow or helper), with six explicit matrix entries, fail-fast false, bounded timeouts, per-lane gate and independent evidence collection. Coordinate authorized scope for helper; use no workflow_dispatch on a branch that has not been safely registered. If dispatch permission is unavailable, report exactly which action is required. Do not claim skipped checks as success or required-status approval.

R13 [PR #11](https://github.com/choko510/Serein-docs/pull/11) at 0ce803004518a231c573930267ee4256ae4a37c9: macOS negative egress actually failed (external connectivity); Windows initial env sanitization failed before canary; Linux scoped evidence is not transferable. These are historical, not new PR-101 run results. Current six lanes NOT_RUN; all baseline NOT_RUN; no new Actions IDs or artifact hashes exist.

Rollback: keep main at approved SHA; do not merge this Draft; if corrections are needed use a normal scoped commit with the same safe routing until AI 06 changes it. On boundary failure stop process tree, preserve sanitized negative evidence, discard staging/runner and invalidate candidate receipts. Do not remove another topic's branch or change shared resources.

## 9. Preparation checks and limitations

| Check | Result |
|---|---|
| Product/upstream commit and Git tree equality (GitHub API) | PASS |
| Root manifest/lock/toolchain blob IDs against root tree | PASS |
| Nine exact blobs retrieved, byte lengths and SHA-256 recorded | PASS (API bytes; checkout rehash pending) |
| Approval/policy/path ownership match | PASS (human approval only) |
| Native host/toolchain, isolated canary and baseline | NOT_RUN |
| Machine authorization, EV-ISOLATION, independent verification | BLOCKED |

Local git remote access failed DNS in this environment; no local clone or Rust execution. No new dependencies, source changes, license adoption, shared fixture, lock changes, product release or main update. No valid EV-ISOLATION can be claimed.
