---
name: shipping-a-rust-product
description: >-
  Use when a verified Rust product (xtask verify green) needs to run somewhere real: a container
  image, a CI/CD pipeline, a deploy stack (Kubernetes/k3s, Terraform, secrets from a vault), a
  first environment, or a handoff runbook for the infra team that will apply it — or when a
  deployment is being reviewed, debugged, or promoted to the next environment.
---

# Shipping a Rust Product

## Overview

`xtask verify` proves the code. Shipping proves the product runs in someone else's environment, under their names, their secrets model and their review. Most of the cost is not Rust: it is naming, ordering and access. Do it in this order, one environment at a time.

**Gates.** Enter this skill once `xtask verify` is green. Steps 0–4 build and test artifacts locally and may start right away; nothing is applied, deployed or handed to another team before step 5's plan is approved. Record the shipping decisions in a short deploy ADR (`docs/decisions/ADR-00N-deploy.md`), like any other design decision. If asked to "ship to production this week", offer the first environment this week and production after it has run clean.

## The Path

| Step | Do | Done when |
| :--- | :--- | :--- |
| 0 | **Learn the house.** Read 2–3 existing projects' pipelines and the infra repo: pipeline variable names, environment and agent names, image and namespace names, how secrets reach the cluster, where state lives, who applies. | A naming table exists with every name sourced from an existing project (`[existing]`), not invented. |
| 1 | **Container.** Multi-stage build, distroless `nonroot` runtime, base images pinned by digest, read-only root, separate `runtime` and test/mock targets, OCI `revision` label, `.dockerignore` excluding `.env*`, `target/`, `node_modules/`. | Image starts, `/healthz` answers, runs as non-root on a read-only root. |
| 2 | **Pipeline.** Same `xtask verify` as the laptop, as a stage that cannot be skipped. Build and deploy only from the main branch after verify. Tag with the exact build id; deploy that tag (never `latest`), wait for rollout, then check health including dependent state. Serialize deploys (exclusive lock); protect the branch; PRs run verify only. | A local lint of the YAML passes and the names match step 0. |
| 3 | **Deploy stack** (in the infra repo's layout). Secrets from the vault through the house mechanism (e.g. External Secrets) into read-only files; one replica + `Recreate` for embedded state; `ReadWriteOncePod` volume with `prevent_destroy`; default-deny ingress; Pod Security `restricted`, no service-account token, service links off; the image tag ignored by IaC (the pipeline owns it); a pinned Service IP if routes target IPs. | `terraform validate` passes; resources match the house stacks. |
| 4 | **Prove it locally** on the cluster's exact version: `docker compose` smoke (image + mock dependency) and a throwaway k3s-in-Docker applying the real stack, then the pipeline's deploy step (`set image`, rollout, health). | Both smoke tests green, including the network path the real ingress uses. |
| 5 | **Plan for infra.** Start with the smallest environment (DEV). List decisions with a recommended default each, a read-only "Phase 0" check script, and phases with *Needs* and *Done when*. Include a credential lifecycle (owner, expiry, how to rotate — vault value → force secret sync → consumer re-reads) and a backup decision for any persistent state (none / snapshot job / export), with what is lost if the volume is. | Infra approves the plan. |
| 6 | **Independent review** of the stack, pipeline and plan by a fresh-context reviewer. | Findings fixed or recorded. |
| 7 | **Handoff runbook** — whoever holds the credentials runs it; nothing secret is passed to you. Use [references/handoff-runbook-template.md](./references/handoff-runbook-template.md): every step has copy-paste commands and an **Expected** line. | Runbook merged; infra runs it. |
| 8 | **After go-live:** verify on the live system (running image tag, health from inside the cluster, the real hostname), fold every as-run deviation back into the runbook, record lessons. Promote to the next environment only after the first has run clean. | Runbook v1.1 matches what was done. |

## Rules

- **Names come from the house, not from taste.** A variable key, Environment, namespace or image name that differs from the existing projects will be sent back. Copy the pattern exactly; propose improvements separately.
- **Secrets never pass through you, a chat, IaC variables or state.** The infra team writes them into the vault from files; IaC only grants access. A plan that needs a secret in `tfvars` is the wrong plan.
- **The pipeline owns the image tag.** IaC ignores the container image after the first apply; deploying by editing a tag in `tfvars` silently rolls back the next apply.
- **Least privilege by default.** The CI identity gets push on the registry only; the deploy agent gets a namespaced role where the house allows (if the house pattern is a cluster-admin agent, accept it for the first environment, record it as a risk, and propose the scoped role before production); checks on a *shared* service connection apply to every project using it — put them only on resources that are yours alone.
- **Egress follows the house.** Default-deny is for ingress. Restrict egress only if the cluster already does it for other apps (then allow DNS plus the named external hosts the way they do); a lone egress policy that the house cannot maintain breaks on the first IP change.
- **Read every plan for destroys.** A shared stack (secret store, ingress) applied without its real variables can propose deleting other teams' resources. Target the new resource and stop on anything unexpected.

## Pitfalls Already Paid For

| Symptom | Cause → Fix |
| :--- | :--- |
| Image name ends in `:123:123`, build fails | The registry variable already carries `:$(BuildId)`; the YAML appended it again. Use the variable as-is and assert it ends with the build id in the deploy step. |
| App refuses to start in the cluster: bad `<APP>_PORT` | Kubernetes injects service-link vars (`<SERVICE>_PORT=tcp://…`) that collide with the app's own. Set `enableServiceLinks: false` and the port explicitly. |
| Pod rejected by Pod Security `restricted` | The provider writes `runAsNonRoot: false` at container level unless set. Set the security context on the container too, not only the pod. |
| NetworkPolicy test flaky right after pods start | The policy controller adds a new pod to the allow-set seconds later. Probe with long-lived pods and retry until the allowed path answers before asserting the denied ones. |
| Pinned Service IP collides with an auto-assigned one | Kubernetes keeps only the first 256 addresses of a /16 service range clear (e.g. `10.43.0.16–10.43.0.254`). Pin inside that band; changing it replaces the Service — update the route in the same step. |
| First pipeline run cannot even be queued | The deploy target (environment resource / agent) is resolved when the YAML compiles, even with the deploy stage skipped. Register the agent before the first run. |
| CI fails right after installing Rust | `rustup` self-update with a relocated `CARGO_HOME`. Install with `--no-self-update`. |
| PR validation fails on an already-merged fix | The PR branch predates the fix; CI uses the branch's YAML. Merge the target branch in and push. |
| A pipeline created before the merge deploys too early | Creating the pipeline definition makes the next push to main run every stage before the deployment exists. Create it after the merge, then queue the first run with Deploy deselected. |
| First rollout times out on a fresh cluster | A cold local-path provisioner pulls its helper image first. Give the first rollout minutes, not seconds. |
| Git to the hosted repo fails with "connection reset" | The corporate network path (VPN/WARP) is off. Check it before debugging git. |

## Red Flags

| Thought | Reality |
| :--- | :--- |
| "I'll name it sensibly now and align later" | Alignment after review is a full rename round across pipeline, stack and docs. Survey first. |
| "Deploy straight to the shared production cluster" | Start where failure is cheap (DEV), prove the whole path, then promote. |
| "The plan is approved, so the runbook can be written from memory" | Read the infra repo's current files and runbooks; versions, hosts and scopes drift (agent download hosts move, PAT scopes change). |
| "Green pipeline, so it is deployed" | Check the running pod's image tag and health from inside the cluster. A 302 from an access proxy proves nothing about the origin. |
