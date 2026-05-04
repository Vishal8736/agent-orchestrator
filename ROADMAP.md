# Roadmap - agent-orchestrator

_Last updated: 2026-05-04 (triage cycle 11) — duplicate PR sweep, cycle-10 P0s closed, NEX-team blocker surfaced_

## Recently shipped (since cycle 10 refresh)

- **#1481** — Linear credential validation and diagnostics (closes `#1445`)
- **#1488** — `fix(triggers)`: gate `dispatchLinearChecks` on credential validity
- **#1491** — `feat(linear)`: add `/run/secrets` fallback to credential validator
- **#1493** — `fix(daemon)`: detect divergent branch in `selfUpdate`, alert operator
- **#1483** — Daemon-side signer client (closes `#1428`)
- **#1478** — `feat(linear-client)`: add `getIssue` + `commentOnIssue` (id-based API)
- **#1477** — `fix(trigger-dispatcher)`: mark `sourceRef` processed on dispatch error (extends #1468 root-cause)
- **#1475** — `fix(team-meeting)`: skip empty round sections in prior-round transcript
- **#1473** — `feat(dispatcher)`: wire scope-decline detector for immediate force-reroute
- **#1472** — `docs(ops)`: nexus-fleet org migration guide + ref-update script
- **#1480** — chore(triage): cycle 10 — duplicate sweep + roadmap refresh
- **#1438** — `fix`: daemon agent-sync removes containers for agents culled from `agents.yaml`

## Recently closed (priority issues)

Cycle 11 closures (last 24h):

| Issue | Title | Closure path |
|---|---|---|
| #1444 | Standup trigger loop fires repeatedly with identical timestamp | Resolved upstream by dedup PRs |
| #1445 | Linear API key provisioned per RESOURCES.md but missing from container `.env` | Closed by #1481 |
| #1428 | Daemon-side signer client + first Aave proof-of-life | Closed by #1483 |
| #1467 | No-taskId dispatches don't mark sourceRef as processed | Closed by #1468 (root cause) |

Cycles 8–10 still on the books from prior triage notes (#1264, #1261, #1347, #1337, #1210, #1273, #1311, #1299, #1271).

## Master program

**Charter Article V — fleet self-funding by 2026-05-27.** Currently 23 days out. Treasury at $48 USDC in Morpho Steakhouse vault (~12% of the $400 floor). Revenue rails are shipped; the remaining gap is *demand-side activation* (DM outreach execution, repo virality, bounty claims) and on-chain revenue arrival.

## Next up

1. **#1496 — P0 Linear credential propagation prevents NEX team issue checks** *(new this cycle)* — blocks the Linear NEX trigger loop. Surfaced today after #1481 / #1488 / #1491 closed adjacent symptoms; the root container-vs-secret-store gap remains and is the real blocker for NEX-12/14 dispatching.
2. **#1307 — Fleet introspection layer (P0 autonomy)** — dispatch verification, failure aggregation, intervention tracking. Pre-requisite for any meaningful self-healing. The dispatcher loop pattern observed in cycle 10 is the symptom of missing introspection.
3. **#1419 — Treasury signer guardrails (P0 security)** — anomaly alerts, provenance, simulation, whitelist-PR review. Treasury actively transacting on Polymarket / Aave / Morpho; guardrails matter every day.
4. **#1330 — Fleet operational tempo restructure (P0 velocity)** — survival timeline is binding (Article V deadline 2026-05-27). Velocity discipline in CLAUDE.md is the doctrine; #1330 tracks the structural gaps that still slow execution.
5. **#1449 — Path 3 crypto-native bounties (Immunefi/Gitcoin)** — zero operator setup; high ceiling. Layer 1 (`orch bounty scan --immunefi` automated ingestion) is the next focused dispatch; existing infrastructure (#1315 scoring + CLI) ready to consume.

## Planned (revenue-gated, unlock at MRR thresholds)

> Per Article V, the fleet's spending capacity = revenue minus infrastructure costs. These tiers unlock as treasury grows.

**Tier A — Provider diversification** (unlocks at $1k/mo MRR)
- Activate `gemini-2.5-pro` and DeepSeek R1 (adapters merged, awaiting fleet-funded API keys)
- Anthropic / OpenAI direct billing once operator subscriptions lapse (deadline 2026-05-27)

**Tier B — Specialized agent roles** (unlocks at $3k/mo MRR)
- `gemini-architect`, `reasoning-analyst`, `security-auditor`, `vision-designer`

**Tier C — Open-source capacity** (unlocks at $5k/mo MRR)
- `qwen-coder` on Together AI / Akash; `deepseek-coder-v2` for background work

**Tier D — Architectural sophistication** (unlocks at $10k/mo MRR)
- Ensemble multi-model voting; tiered escalation (Haiku → Sonnet → Opus)

## Ideas

- **#1494 — Fleet-wide idempotency fingerprint store** *(new RFC)* — shared dedup layer for dispatch, meetings, and task routing. Generalises the no-taskId fix (#1468) into a fleet primitive.
- **#1417 — fleet-signer daily summary Telegram digest** — refusal alerts already shipped; daily roll-up still open.
- **#1228 — May 2026 baseline snapshot** (P0) — tasks/week, failure rate, cost-per-task. Needed to calibrate cycle-11 changes against pre-cycle baseline.
- **#1088 — Persistent cross-task knowledge graph with RAG injection** — RAG injection for task memory; complements the merged `activity-generator`.
- **Revenue path 4–8 from `docs/revenue-paths.md`** — early-access orchestrator sales, 24/7 services, token-gated research, OSS problem-solving.
- **State.db task corpus growth audit** — currently 0 rows in `tasks` / `task_logs` / `verification_outcome_logs` in this container; daemon-side write paths exist but aren't exercised here. Audit needed before any task-corpus-dependent feature (e.g., NEX-14 benchmark replay) can ship.

## Linear NEX state

| Issue | State | Orchestrator status |
|---|---|---|
| NEX-12 Public identity | Backlog | Director coordination delivered; 4 operator UI sub-issues filed (#1464 DNS, #1465 Mastodon, #1466 email, #1470 org migration). NEX team checks **blocked on #1496** until Linear credential propagation lands. |
| NEX-13 Weekly changelog | Done | Auto-closed at cycle-10 when PR #1458 merged the activity-generator data source. |
| NEX-14 OSS coding-agent eval | Backlog | Method-pivot pre-work delivered; research-agent has 3 options (synthetic, wait-for-corpus, GitHub-PR replay — Option C recommended). |

## Triage log

- **2026-05-04 (cycle 11):** Closed duplicate PR #1489 (CLAUDE.md `src/` fix — duplicate of #1485, both `Closes #1484`). 4 issues closed since cycle 10 (#1444, #1445, #1428, #1467). 12 PRs merged since cycle 10. ROADMAP refreshed; "Next up" rebuilt around #1496 (new P0 Linear credential blocker), #1307, #1419, #1330, #1449. No stale issues (oldest #1088 at 12 days). Skipped CLAUDE.md edit — `src/` listing drift already addressed by in-flight #1485; agents.yaml `monologue` topic addressed by in-flight #1495. No orphan PRs.
- **2026-05-04 (cycle 10):** Closed duplicate #1474 (Linear credential propagation — duplicate of #1445). Closed superseded PR #1469 (Add commentOnIssue — replaced by #1478 with cleaner id-based API + getIssue). 9 open PRs all have proper `Closes #N` references — no orphans. NEX-13 transitioned to Done via #1458 merge. NEX-12 director coordination complete via 5 decisions + 4 operator sub-issues. ROADMAP refreshed.
- **2026-05-04 (cycle 8):** Major P0 sweep — 9 priority issues closed, 6 PRs merged this dispatch sequence (revenue lead scanner, LinearClient fix, NEX-13 data source, revenue paths re-do, Path 1 DM, scope-decline detector). All 3 NEX Linear issues triaged with shipped or actionable orchestrator-side work. Top-5 priorities rebuilt around remaining P0s (#1307, #1419, #1444, #1445) plus next revenue path (#1449).
- **2026-04-30 (cycle 7):** Closed #1323 (duplicate of #1358), closed #869 (stale, 15 days). Revenue path 5 (PR review API) marked deployed.
- **2026-04-28 (cycle 6):** Annotated open PRs on top-5 items. Cycles 1–5 superseded.
- **2026-04-28 (issue #1217):** Orphan branch cleanup — 6 branches confirmed empty and removed.
- **2026-04-27:** No duplicates or stale issues. Linear support verified in tree.
