---
name: starting-a-rust-product
description: >-
  Use when a user proposes a new Rust product, backend service, CLI tool, Tauri v2, or native GPUI
  desktop application ("new product", "new service", "build a Rust version", "let's start") and
  needs a structured path from problem discovery to a verified, layered implementation — including
  a backend for an existing UI or prototype, and shipping it to a real environment.
---

# Starting a Rust Product

## Overview

Products share a proven Rust architectural baseline and quality gates, not a feature set. Every product starts from its own concrete user pain and makes its own product-level calls.

## Lifecycle Map

| Stage | Goal | Skill | Output | Gate |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Discover the real pain | `discovering-product-pain` | Plain-language playback, lean core, top anti-goal | User confirms playback |
| 2 | Write the design doc | `writing-rust-design-docs` | `docs/decisions/ADR-001-<product>-design.md` | User approves design & rules `R1..Rn` |
| 3 | Plan the first build slice | `planning-rust-builds` | `docs/plans/YYYY-MM-DD-<product>-p1-plan.md` | User approves plan & execution mode |
| 4 | Scaffold & build core | `rust-architecture-baseline` | Layered Cargo workspace (`L0`–`L5`), `xtask verify`, first vertical slice | `cargo run -p xtask -- verify` passes |
| 5 | Craft the UI (if applicable) | `modern-ui-design` | React + Vite + Tailwind v4 UI (`ts-rs`) **or** Native GPUI desktop view (`gpui-tokens.md`) | Visual check & build/typecheck pass |
| 6 | Ship (if deployed) | `shipping-a-rust-product` | Container, CI/CD, deploy stack, local cluster smoke test, handoff runbook — first environment only | The team that runs it signs off; first deploy verified on the live system |

## Brownfield Entry: An Existing UI or Prototype

When a UI, prototype or visualization already exists and the job is "the Rust backend for it", the path changes in two places:

1. **Discovery reads the artifact first.** Run the existing UI, list every screen, call and data shape it uses, and play that back as the v1 core. The pain question still applies ("what is wrong with the prototype's data today?"), but the UI is evidence, not a wish list.
2. **The contract is fixed by the UI.** The design doc records the existing contract as `[existing]` decisions; the plan's first build task turns it into `L1 spec` DTOs whose `ts-rs` output the UI can adopt with minimal edits, and a mock of the data source so the UI runs against the real server before real data exists.

Everything after that (layers, `xtask verify`, rules `R1..Rn`) is unchanged.

## Gate Rules

- **One gate at a time.** Do not send the design doc and implementation plan in the same message; scope corrections during design review invalidate a premature plan.
- **No premature scaffolding.** Do not initialize crates or install dependencies before the design and plan are agreed—unless the user explicitly grants autonomous execution ("build it end to end, make the calls yourself").
- **Autonomous fast-track.** When the user explicitly delegates all decisions, still follow the same internal order (record assumptions & rules `R1..Rn` in an ADR, scaffold `L0`–`L5` + `xtask verify`, implement vertical slice, verify visually and mechanically) and summarize every key call at the end.
- **Baseline vs. product decisions.** Carry over architectural invariants (layering, purity, deny lints, panic boundaries, engine-owned audit). Never copy another product's domain assumptions.
- **Learn the house before naming anything that leaves the repo.** Pipeline variables, environment names, image and namespace names, secret stores and who applies infrastructure are the organization's, not the product's. Survey how existing projects do it (their pipelines and infra repo) before the first CI file or deploy name — renaming after review costs a full round.
- **Fresh eyes before every handoff.** Before a plan, branch or runbook goes to someone else, one independent reviewer with fresh context checks it against the real files. Fix what it finds first.

## Red Flags

| Thought | Reality |
| :--- | :--- |
| "Same Rust stack, so I can scaffold immediately" | The stack is shared; the problem, anti-goals, and storage profile are not. Clarify the pain first. |
| "Sending ADR + plan together saves time" | Scope shifts during ADR review waste the entire plan. Keep gates separate unless explicitly told to run end to end. |
| "It's a small local utility, skip architecture gates" | Layer drift and `.unwrap()` panics creep in fastest on small tools. `L0`–`L5` + `xtask` takes minutes to set up and pays off immediately. |
| "User said 'go write the doc', so the design is approved" | That approves drafting the document, not its contents. Wait for review before planning. |
| "The UI already exists, so skip discovery and just build endpoints" | The UI fixes the contract, not the scope. Read it, play the data needs back, and confirm the v1 core before designing. |
| "Our own naming is cleaner than the team's" | Infra reviews against the house style. Copy the existing projects' names exactly; improve them in a separate, agreed change. |
| "Verify passes, so it's ready to deploy" | Verify proves the code. Shipping needs a container, a pipeline, a deploy stack and a smoke test on the real cluster version — use `shipping-a-rust-product`. |
