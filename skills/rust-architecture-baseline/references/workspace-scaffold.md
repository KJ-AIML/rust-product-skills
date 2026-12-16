# Workspace Scaffold & `xtask verify` Reference

Use this layout when initializing any new Rust product workspace.

## 1. Toolchain & Clippy Config

### `rust-toolchain.toml`
Pin the toolchain version explicitly so local builds and CI match:

```toml
[toolchain]
channel = "1.96.0"
components = ["clippy", "rustfmt"]
```

`rust-toolchain.toml` pins the version, **not the host**. On Windows, check `rustup show` before the first build: a `x86_64-pc-windows-gnu` default host fails on `dlltool`/`aws-lc-rs` links. Fix it once with `rustup set default-host x86_64-pc-windows-msvc` (or per shell: `RUSTUP_TOOLCHAIN=1.96.0-x86_64-pc-windows-msvc`), and record which one the project uses in the README so humans and agents build the same way.

In CI, install the pinned toolchain with `rustup toolchain install <ver> --profile minimal --component clippy,rustfmt --no-self-update`. Without `--no-self-update`, rustup updates itself and looks for its own binary in `$CARGO_HOME/bin`; a pipeline that moves `CARGO_HOME` into the workspace (for caching) then fails with `rustup is not installed at …`.

### `clippy.toml`
Disallow panicking helpers even in tests (return `Result<(), String>` or use `let Some(...) = ... else { ... }` in test code):

```toml
avoid-breaking-exported-api = false
allow-unwrap-in-tests = false
allow-expect-in-tests = false
allow-panic-in-tests = false
```

## 2. Root `Cargo.toml`

```toml
[workspace]
resolver = "3"
members = [
  "crates/<prefix>-primitives",
  "crates/<prefix>-spec",
  "crates/<prefix>-domain",
  "crates/<prefix>-store",
  "crates/<prefix>-engine",
  "crates/<prefix>-integrations",
  "xtask",
]

[workspace.package]
version = "0.1.0"
edition = "2024"
license = "MIT"
rust-version = "1.96"

[workspace.lints.rust]
unsafe_code = "forbid"
unused_must_use = "deny"

[workspace.lints.clippy]
unwrap_used = "deny"
expect_used = "deny"
panic = "deny"
todo = "deny"
unimplemented = "deny"
unreachable = "deny"
dbg_macro = "deny"
as_conversions = "deny"
```

Every member crate inherits lints via:

```toml
[lints]
workspace = true
```

## 3. Safe `catch_unwind` Future Boundary (Zero `unsafe`)

Inside `L4 engine`, wrap `Engine::execute` dispatch in a small `Unpin` wrapper around `Pin<Box<dyn Future<Output = T> + Send>>`:

```rust
struct CatchUnwindFut<F>(F);

impl<F: Future + Unpin> Future for CatchUnwindFut<F> {
    type Output = Result<F::Output, ()>;

    fn poll(mut self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output> {
        let fut = Pin::new(&mut self.0);
        match std::panic::catch_unwind(std::panic::AssertUnwindSafe(|| fut.poll(cx))) {
            Ok(Poll::Ready(out)) => Poll::Ready(Ok(out)),
            Ok(Poll::Pending) => Poll::Pending,
            Err(_) => Poll::Ready(Err(())),
        }
    }
}
```

## 4. `xtask` Verification Gates (`cargo run -p xtask -- verify`)

Include an `xtask/` binary crate depending on `cargo_metadata` that runs these gates in order. Add every gate in Task 1, before feature code: a gate added later meets a codebase that already breaks it.

0. **`fmt`** — Runs `cargo fmt --all -- --check`. Format from the first commit. Adopting this gate on an existing, never-formatted repo means one dedicated formatting commit with nothing else in it — never `cargo fmt` as a side effect of another change (it can rewrite dozens of files and bury the real diff).
1. **`layers`** — Parses `cargo metadata` and asserts each crate's direct workspace and external dependencies obey the `L0`–`L5` table (including forbidding `gpui` / `tray-icon` in `L0`–`L5` for Profile C).
2. **`purity`** — Walks `.rs` files in `L0`–`L5` and rejects forbidden tokens (`std::fs`, `std::process`, `std::net`, `tokio::`, `reqwest::`, `sqlx::`, `tauri::`, `gpui::`, `tray_icon::`) outside their permitted layers. Normalize path separators (`\` → `/`) so checks behave identically on Windows, macOS, and Linux.
3. **`codegen`** *(Profiles A/B with TypeScript UI)* — Runs `ts-rs` export tests on `L0`/`L1` with `TS_RS_EXPORT_DIR` pointing at `<frontend>/src/generated` and generates a deterministic `index.ts` barrel. Omit this gate in **Profile C (Native GPUI)**, where the UI consumes `L0`/`L1` Rust types directly at compile time.
   - Tip: annotate `u64`/`i64` fields with `#[ts(type = "number")]` when JSON transports them as JS numbers, and mark partial patch fields with `#[ts(optional)]`.
4. **`lints`** — Runs `cargo clippy --workspace --all-targets -- -D warnings`.
5. **`tests`** — Runs `cargo test --workspace` (and for Postgres profiles, an `rls` gate verifying tenant policies on every migration) **with its own empty temp dir, which must be empty again afterwards**. Tests that create files use `tempfile::TempDir` guards (a dev-dependency) so they clean up even on failure; ad-hoc `std::env::temp_dir().join(...)` helpers leak a folder per run (hundreds pile up in the developer's `%TEMP%`/`/tmp`).

   ```rust
   fn tests(root: &Path) -> Result<(), String> {
       let scratch = root.join("target").join("test-tmp");
       if scratch.exists() {
           std::fs::remove_dir_all(&scratch).map_err(|e| e.to_string())?;
       }
       std::fs::create_dir_all(&scratch).map_err(|e| e.to_string())?;
       let tmp = scratch.to_string_lossy().into_owned();
       // std::env::temp_dir() reads TMP/TEMP on Windows and TMPDIR on Unix.
       run(root, "cargo", &["test", "--workspace", "-q"], &[("TMP", &tmp), ("TEMP", &tmp), ("TMPDIR", &tmp)])?;
       let left: Vec<String> = std::fs::read_dir(&scratch)
           .map(|rd| rd.flatten().map(|e| e.file_name().to_string_lossy().into_owned()).collect())
           .unwrap_or_default();
       if left.is_empty() { Ok(()) } else { Err(format!("tests left files in their temp dir: {left:?}")) }
   }
   ```

The `codegen` gate must **fail** when the committed bindings are stale (snapshot `src/generated`, regenerate, compare), not silently rewrite them — otherwise CI passes with TypeScript that no longer matches Rust.
