---
name: planning-rust-builds
description: >-
  Use when a Rust product design doc is approved and an implementation plan is needed, or when
  scaffolding a layered Rust workspace, CI, xtask verification gates, and first vertical slice.
---

# Planning Rust Builds

## Overview

Turn an approved design doc (`ADR-001`) into a concrete, verifiable task sequence where each task names its exact files, interfaces, verification command, and failure modes. Use the template in [references/plan-template.md](./references/plan-template.md).

## Planning Scope

- Cover **Phase 1 and Phase 2** only—never write a sprawling 80-task roadmap upfront.
- Phase 2 must end with an automated end-to-end test and a runnable vertical slice demo.

## Required Plan Header

Every build plan begins with four short blocks:
1. **Global Constraints:** Pinned Rust toolchain, edition 2024, workspace deny lints, storage profile (`Postgres + RLS` vs. `SQLite / Atomic JSON`), and engine rules `R1..Rn`.
2. **Plan-Level Decisions (`[call]`):** Concrete naming choices (repo name, crate prefix, env var prefix, dev ports, bundle ID) surfaced so the user can veto early.
3. **Review Focus (Top 5 Failure Modes):** The five real-world bugs most likely to bite this product, each paired with the exact task & test that guards it.
4. **Verification Command:** The single command (`cargo run -p xtask -- verify` + frontend typecheck/build) that defines green.

## Standard Task Order

Follow the dependency DAG bottom-up so every task compiles and passes tests immediately:

1. **Workspace Scaffold:** Root `Cargo.toml`, `rust-toolchain.toml`, `clippy.toml`, `.gitattributes`, `.gitignore`, `ADR-001` copied to `docs/decisions/`.
2. **`xtask verify` Harness:** Implement `fmt`, `layers`, `purity`, `codegen` (fails on stale bindings), `lints`, and `tests` (isolated temp dir that must end empty; tests use `tempfile::TempDir`) before writing feature code. See `rust-architecture-baseline` → `workspace-scaffold.md`.
3. **`L0 primitives` + `L1 spec`:** Value types, `CommandId`, `AccessPolicy`, DTOs, `ts-rs` export annotations.
4. **`L2 domain`:** Pure parsers, validators, rule enforcement (`R1..Rn`), and deterministic unit tests.
5. **`L3 store`:** Persistence trait + concrete adapter (`Postgres`/`SQLite`/`JsonFileStore`) + `MemoryStore` + round-trip tests (plus `rls` gate for multi-tenant Postgres).
6. **`L4 engine`:** Port traits, `CommandRegistry`, `Engine::execute` (`CatchUnwind` + centralized audit log), and scripted mock-rig tests covering happy paths, retries, panics, and every anti-goal rule.
7. **`L5 integrations`:** Concrete external adapters (HTTP/SOCKS, subprocesses, OS APIs) with timeouts and output size caps.
8. **App Shell(s):** Thin HTTP/MCP server, CLI binary, Tauri v2 desktop app, or Native GPUI desktop + tray app wiring L0–L5.
9. **Frontend / Native UI (if applicable):** React + Vite + Tailwind v4 consuming `src/generated/` (`ts-rs`) + browser preview bridge, **or** Native GPUI views using `gpui-tokens.md` + `L0`/`L1` Rust types directly.
10. **CI & Release Verification:** End-to-end smoke check, release bundle check, and final `cargo run -p xtask -- verify`. If the product will be deployed (container, CI/CD, cluster), plan that as its own phase with `shipping-a-rust-product` — do not improvise it inside task 10.

**Brownfield (an existing UI or prototype):** insert a *contract task* before task 3 — inventory every call and data shape the existing UI makes, write it down as the `L1 spec` DTOs, and make `ts-rs` emit types the UI can adopt with minimal edits. The UI is the fixed side; the backend fits it, not the other way round.

**Before any handoff** (plan to the user, branch to review, runbook to another team): get one independent review with fresh context — a subagent or person who did not write it, given the files rather than your conclusions. Fix what it finds before handing off.

## Common Cross-Platform & Rust 2024 Gotchas

| Symptom | Root Cause & Fix |
| :--- | :--- |
| `expected identifier, found reserved keyword 'gen'` | `gen` is a reserved keyword in Rust Edition 2024. Use `epoch`, `generation`, or `rev`. |
| `clippy::collapsible-if` fails under `-D warnings` | Edition 2024 enables `let`-chains. Collapse nested `if` + `if let` blocks cleanly. |
| `clippy::unreachable` on `#[tauri::command]` | Isolate thin Tauri IPC wrappers inside `mod ipc { #![allow(clippy::unreachable)] ... }`. |
| `gpui` macOS build fails: `cannot execute tool 'metal' due to missing Metal Toolchain` | Newer Xcode splits offline `metal` into an optional component. Enable `gpui = { version = "...", features = ["runtime_shaders"] }` so Metal compiles shaders at runtime on macOS (no-op on Windows). |
| `tray-icon` panics on macOS startup or triggers `deprecated` warning | Create `TrayIconBuilder` strictly on the main thread inside `Application::new().run(...)`, and use `.with_icon_templated(icon)` instead of deprecated `.with_icon_as_template(true)`. It is macOS-only: gate it with `#[cfg(target_os = "macos")]` and call `.with_icon(icon)` elsewhere. |
| `sysinfo` 0.40+ `System::new()` type mismatch | `sysinfo 0.40+` returns `Result<System, sysinfo::Error>` from `System::new()`; propagate with `?` / `map_err` instead of treating it as infallible. |
| `clippy::as_conversions` on GPUI `px(...)` / `relative(...)` widths | Never cast `f64 as f32`; scale percentages via integer steps (`u16` → `f32::from(...)`) and use `.into_any_element()` on heterogeneous `Div` / `Stateful<Div>` branches. |
| Console window flashes on Windows GUI app | Set `#![cfg_attr(target_os = "windows", windows_subsystem = "windows")]` on the GUI binary and `.creation_flags(0x0800_0000)` (`CREATE_NO_WINDOW`) on background helper `Command`s under `#[cfg(windows)]`. |
| `dlltool` / `getrandom` or `aws-lc-rs` / `nasm` link error on Windows | Use `x86_64-pc-windows-msvc` target and prefer `reqwest` `native-tls` (Schannel) on Windows when C/ASM toolchains aren't guaranteed. |
| `xtask` gate passes on Linux/macOS, fails on Windows | Normalize all paths with `.replace('\\', "/")` inside `xtask`. |
| Shell/SQL scripts break after Git checkout | Enforce `*.sh`, `*.sql`, `*.rs`, `*.toml` as `text eol=lf` in `.gitattributes`. |
| `ts-rs` exports `u64`/`i64` as `bigint` in TS | Annotate JSON-number fields with `#[ts(type = "number")]` and patch fields with `#[ts(optional)]`. |
| Every cargo command on Windows needs `RUSTUP_TOOLCHAIN=…-msvc`, or links fail | The machine's rustup default host is GNU; `rust-toolchain.toml` pins the version, not the host. `rustup set default-host x86_64-pc-windows-msvc` once, and note it in the README. |
| CI: `error: rustup is not installed at '<workspace>/.cargo'` right after installing the toolchain | `rustup toolchain install` self-updates and looks for itself in `$CARGO_HOME/bin`; the pipeline moved `CARGO_HOME` for caching. Add `--no-self-update`. |
| `cargo fmt` on an older repo rewrites dozens of unrelated files | The repo was never formatted because no gate checked it. Add the `fmt` gate from Task 1; on an existing repo, land formatting as its own commit. |
| Hundreds of `<prefix>-*` folders in `%TEMP%` / `/tmp` | Test helpers build paths with `std::env::temp_dir()` and never delete them. Use `tempfile::TempDir` guards; the `tests` gate runs in an isolated temp dir and fails on leftovers. |
| PR validation fails on a fix that is already merged | The PR branch was cut before the fix, and CI runs the *branch's* pipeline YAML. Merge (or rebase onto) the target branch and push. |
