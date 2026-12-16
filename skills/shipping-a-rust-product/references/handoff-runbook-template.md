# <Product> <ENV> go-live — handoff runbook (<DOC-ID>)

| | |
| :--- | :--- |
| **Document** | <DOC-ID> · v1.0 · <date> · handoff |
| **For** | <infra owner> — runs every step that needs infra credentials |
| **From** | <app owner> — verifies the app at the end |
| **Plan** | <plan doc>, approved |
| **Already merged** | <app repo PR (pipeline)> · <infra repo PR (stacks)> |

Why a handoff: every credential this needs is already the infra team's. Nothing secret is shared with the app side, and steps that could affect other teams are run by the person who holds their real variables.

> ⚠️ **Each step has an Expected line. If the output differs, stop and send it back** — never apply over a plan you did not expect.

## Overview

| Step | What | Where | Needs |
| :--- | :--- | :--- | :--- |
| 0 | Read-only checks | infra laptop | kubeconfig, SSH |
| 1 | Vault + secrets (written from files) | cloud | IaC creds, the secrets |
| 2 | Secret-store wiring | shared stack | its **real** variables |
| 3 | CI/CD resources (variables, connection, environment, agent, checks) | CI system + node | admin, short-lived registration token |
| 4 | Create the pipeline (after the app PR is merged), first run with Deploy deselected | CI system | step 3 |
| 5 | App stack | infra repo | step 4's build id, a free pinned IP |
| 6 | Access/SSO first, then the public route | edge/proxy | — |
| 7 | Full run + verification | CI + browser | — |
| 8 | Hand back + inventory | chat + infra docs | — |

Names used everywhere below: *(table of every name, each matching the house pattern)*

## Step 0 · Read-only checks
`bash deploy/<env>/phase0-check.sh` — prints PASS/STOP lines; stops at once if the cluster is not the expected one.
Expected: no STOP line; one free pinned IP noted.

## Step N · <title>
```bash
<exact commands>
```
Expected: **<n> to add, 0 to change, 0 to destroy** — <resources>.

> ⚠️ <anything here that can affect other teams, and how to avoid it>

*(repeat for every step)*

## If something goes wrong

| Symptom | Likely cause | Fix |
| :--- | :--- | :--- |

## Removing it again
<route → access app → app stack (lift prevent_destroy) → secret wiring → vault → CI resources>. Nothing else is touched.

## Completion checklist
- [ ] 0 … - [ ] 7 · Done by / Verified by / build id · pinned IP · deviations from an Expected line

---
**After go-live:** bump to v1.1 and fold in every deviation, marked **v1.1**, with a pointer to the infra team's own record.
