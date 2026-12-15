# Ruflo Ultraplan: Production Multi-Agent Orchestration

Advanced patterns for running Ruflo multi-agent systems in production — hierarchical planning, orchestration patterns, failure recovery, scaling, and cost control.

> **How to read the commands.** "Ultraplan" is this guide's name for a method, not a Ruflo command — there is no `ruflo ultraplan`. Every `npx ruflo …` line below was checked against Ruflo's CLI source ([`v3/@claude-flow/cli/src/commands`](https://github.com/ruvnet/ruflo/tree/main/v3/@claude-flow/cli/src/commands)) in December 2026. Patterns Ruflo has no single command for (sagas, circuit breakers, event buses, locks) are marked **Pattern** and show how to build them from real commands. `config set` accepts any key, but only keys Ruflo reads take effect — this guide uses none that it doesn't.

## Table of Contents

- [Plan Before You Spawn](#plan-before-you-spawn)
- [Hierarchical Planning Architecture](#hierarchical-planning-architecture)
- [Multi-Step Task Decomposition](#multi-step-task-decomposition)
- [Complex Swarm Orchestration Patterns](#complex-swarm-orchestration-patterns)
- [Failure Recovery and Resilience](#failure-recovery-and-resilience)
- [Production Deployment Patterns](#production-deployment-patterns)
- [Scaling Strategies](#scaling-strategies)
- [Observability and Monitoring](#observability-and-monitoring)
- [Cost Optimization](#cost-optimization)
- [Advanced Memory Strategies](#advanced-memory-strategies)
- [Cross-Swarm Communication](#cross-swarm-communication)
- [Worked Example: Logistics RFP Evaluation](#worked-example-logistics-rfp-evaluation)
- [Pre-Flight Checklist](#pre-flight-checklist)
- [Quick Reference](#quick-reference)

---

## Plan Before You Spawn

More agents are not automatically cheaper. Measure **cost per accepted result** — model usage, tool charges, retries, and human review time. Before running any command, fill in a plan card:

```yaml
# ultraplan.yaml — a planning artefact for humans, not a Ruflo config file
goal: "One sentence. What exists when we're done?"
acceptance_test: "How a reviewer proves it's done (tests pass, totals reconcile, sign-off)"
budget_usd: { daily: 25, hard_stop: true }
stop_rule: "Stop after N cycles or when acceptance_test passes, whichever comes first"
risk_level: low | medium | high      # drives the consensus choice
human_gates: ["before any external send", "before writes to systems of record"]
workstreams:
  - id: WS-A
    outcome: "…"
    independent: true                # can it run in parallel without touching the same files/data?
  - id: WS-B
    outcome: "…"
    depends_on: [WS-A]
```

**Decomposition test** — if two workstreams edit the same file or dataset, merge them or run them in sequence. Parallelism only pays when the pieces are truly independent.

---

## Hierarchical Planning Architecture

### Three-Level Planning Hierarchy

| Level | Ruflo role | Model tier | Responsibility |
|-------|-----------|-----------|----------------|
| Strategic | Hive-mind queen | Opus | Goals, acceptance criteria, workstream split, budget |
| Tactical | One swarm per workstream (coordinator) | Sonnet | Task sequencing, dependency resolution, output review |
| Operational | Workers | Haiku / Agent Booster | Individual edits, transforms, tests |

Model tiers are chosen per task by Ruflo's router — ask it rather than guessing:

```bash
npx ruflo hooks route "Design API schema for order tracking" --include-explanation
```

> **Docs vs code:** Ruflo's README shows `hive-mind spawn --queen-type strategic|tactical|adaptive`. The current `spawn` command does not define that flag. Treat queen type as a design concept — set it through the objective you give and the topology you pick.

### Planning DAG Structure

Ruflo has no `plan` command. Build a dependency graph with `task create --dependencies`, which holds a task until the listed task IDs complete:

```bash
npx ruflo task create -t research       -d "Design API schema"              # → returns a task ID, e.g. T1
npx ruflo task create -t implementation -d "Build backend"  --dependencies T1
npx ruflo task create -t implementation -d "Build frontend" --dependencies T1
npx ruflo task create -t testing        -d "Integration tests" --dependencies T2,T3
npx ruflo task list
```

Or run a whole multi-stage flow from a template or file:

```bash
npx ruflo workflow run -t development --task "Build order tracking feature" --max-agents 4
npx ruflo workflow run -f ./workflow.yaml --dry-run      # validate before running
```

In Claude Code, ask in natural language:

```text
Use Ruflo to plan "order tracking": design the API schema first, then backend and frontend
in parallel, then integration tests. Use a hierarchical swarm with at most 4 agents.
```

Key principles:
- **Topological ordering** — Tasks start only after every dependency completes
- **Critical path** — The longest dependency chain sets the minimum completion time
- **Parallelism extraction** — Independent branches run concurrently

### Example: Full-Stack Feature Implementation

```text
Strategic queen (hive-mind, Opus)
├── Splits the feature into domains
├── Sets acceptance criteria
└── Sets budget (cost budget set)

Tactical coordinators (one swarm per domain, Sonnet)
├── Frontend → component tree, state management
├── Backend  → API routes, data models, services
└── Infra    → deployment config, monitoring

Operational workers (Haiku / Agent Booster)
├── Individual file edits
├── Unit test generation
├── Lint and format fixes
└── Documentation updates
```

---

## Multi-Step Task Decomposition

### SPARC Decomposition Pattern

| Phase | Agent role | Output |
|-------|-----------|--------|
| **S**pecification | Architect | Acceptance criteria, constraints, interfaces |
| **P**seudocode | Analyst | High-level algorithmic design |
| **A**rchitecture | Architect | Component boundaries, data flow |
| **R**efinement | Coder | Implementation with iterative improvement |
| **C**ompletion | Tester + Reviewer | Tests, review, documentation |

SPARC ships as a workflow template:

```bash
npx ruflo workflow template show sparc
npx ruflo workflow run -t sparc --task "Implement user authentication with OAuth2"
```

### Recursive Decomposition

**Pattern** — Ruflo does not split tasks automatically by size. Create a parent task, then child tasks with `--parent`:

```bash
npx ruflo task create -t refactoring -d "Refactor payment processing module"     # → T10
npx ruflo task create -t refactoring -d "Refactor card gateway adapter" --parent T10
npx ruflo task create -t refactoring -d "Refactor refund service"       --parent T10
```

Split a task when:
- **Size** — Expected output exceeds ~500 lines
- **Complexity** — Cyclomatic complexity > 15
- **Domain boundaries** — It crosses a service or module interface
- **File boundaries** — Changes span many files (one agent per file)

Stop at two or three levels; deeper trees cost more in coordination than they save.

### Task Dependency Management

```bash
npx ruflo task create -t implementation -d "Implement API"  --dependencies T1
npx ruflo task status T2
npx ruflo task assign T2 --agent coder-1
npx ruflo task retry T2
npx ruflo task cancel T4
```

---

## Complex Swarm Orchestration Patterns

### Choosing a Topology

| `--topology` | Use when | Avoid when |
|---|---|---|
| `hierarchical` *(swarm default)* | Clear goal, clear roles, one source of truth | Open-ended research |
| `hierarchical-mesh` *(hive-mind default)* | Multi-domain work — queen sets direction, workers share findings | Small jobs under ~6 agents |
| `mesh` | Large parallel refactors, peer cross-checking | You need one authoritative state |
| `ring` | Strict sequential pipelines | Steps that could run in parallel |
| `star` | One coordinator fanning out identical jobs | Workers that must talk to each other |
| `hybrid` / `pheromone-adaptive` | Load that changes during the run | First production runs, before you have a baseline |

**Default:** `hierarchical` + `--strategy specialized` + 6–8 agents. This is Ruflo's anti-drift configuration — move off it only for a measured reason.

### Pipeline Pattern

Sequential stages with a specialised agent at each — use a `ring` topology:

```bash
npx ruflo swarm init --topology ring --max-agents 5 --strategy specialized
npx ruflo workflow run -f ./pipeline.yaml
```

```text
Input → [Parser] → [Analyzer] → [Transformer] → [Validator] → Output
```

### Fan-Out/Fan-In Pattern

One coordinator, many identical workers, one aggregation step — use `star`:

```bash
npx ruflo swarm init --topology star --max-agents 8 --strategy specialized
npx ruflo task create -t security -d "Audit /orders endpoints"    # one task per slice
npx ruflo task create -t security -d "Audit /billing endpoints"
npx ruflo task create -t review   -d "Merge and de-duplicate findings" --dependencies T1,T2
```

```text
                ┌─ [Worker 1] ─┐
                ├─ [Worker 2] ─┤
[Coordinator] ──├─ [Worker 3] ─┼── [Aggregator] → Result
                ├─ [Worker 4] ─┤
                └─ [Worker N] ─┘
```

### Saga Pattern

**Pattern** — long-running work with compensating actions for partial failure. Ruflo has no saga topology; define each forward step and its compensation as tasks, and checkpoint with `session save` after each step.

| Step | Forward action | Compensating action |
|------|---------------|-------------------|
| 1 | Provision infrastructure | Tear down resources |
| 2 | Configure services | Roll back configuration |
| 3 | Deploy application | Undeploy and restore previous |
| 4 | Verify health | Generate failure report |

If step 3 fails, run compensations in reverse: undeploy → roll back → tear down. Keep a human gate before any compensation that touches production.

### Consensus-Driven Decision Making

Consensus is set on the hive mind and requested per task:

```bash
npx ruflo hive-mind init --consensus byzantine --max-agents 7
npx ruflo hive-mind task -d "Choose microservices vs monolith for this project" --priority high --require-consensus
npx ruflo hive-mind consensus --action list
```

| `--consensus` | Tolerates | Use for |
|---|---|---|
| `raft` | f < n/2 failures; leader holds authoritative state | **Default for production** — one consistent answer |
| `byzantine` *(hive-mind default)* | f < n/3 faulty *or wrong* agents; 2/3 supermajority | High-stakes calls: architecture, security, executive recommendations |
| `quorum` | Configurable threshold | Majority agreement without BFT cost |
| `gossip` | Eventually consistent | Large research swarms |
| `crdt` | Network partitions | Distributed shared state |

> There is no `weighted` consensus option in the current CLI. To weight a role, give it more voters.

### Nested Swarms

Scale by adding **workstreams**, not agents: one hive-mind queen on top, one small swarm per independent workstream underneath.

```bash
npx ruflo hive-mind init --topology hierarchical-mesh --consensus raft --max-agents 15
npx ruflo swarm init --topology hierarchical --max-agents 6 --strategy development   # workstream A
npx ruflo swarm init --topology mesh         --max-agents 5 --strategy research      # workstream B
```

Keep each child swarm at 8 agents or fewer, and cap total spend with a shared budget (see [Cost Optimization](#cost-optimization)).

---

## Failure Recovery and Resilience

### Agent Failure Modes

| Failure mode | Detection | Impact |
|-------------|-----------|--------|
| Timeout | Wall-clock exceeded (`task create --timeout`) | Task stalls |
| Crash | Agent exits non-zero | Task lost |
| Divergence | Output drifts from the goal | Wasted tokens |
| Resource exhaustion | Context full, rate limited, budget hit | Cannot proceed |

### Recovery Strategies

Escalate in this order:

| Step | Action | Command |
|---|---|---|
| 1 | **Retry** — same task, same agent | `npx ruflo task retry <id>` |
| 2 | **Restore** — return to last good state | `npx ruflo session restore <session-id>` |
| 3 | **Reassign** — different agent or type | `npx ruflo task assign <id> --agent <agent>` |
| 4 | **Downgrade** — cheaper model at budget pressure | `npx ruflo cost budget set … --fallback-model <model>` |
| 5 | **Skip** — cancel, continue non-blocking dependents | `npx ruflo task cancel <id>` |

Anti-drift measures that prevent most divergence: a hierarchical coordinator that reviews every output, short task cycles, `post-task` hook checkpoints, and one shared memory namespace per plan.

### Circuit Breaker Pattern

**Pattern** — stop calling a failing dependency until it recovers.

- **Closed** — Normal operation; count failures
- **Open** — Fail fast; make no calls
- **Half-open** — Allow a few test calls to check recovery

Ruflo's nearest built-in is the budget hard stop, which refuses new subagents once spend hits the limit:

```bash
npx ruflo cost budget set --daily 50 --hard-stop
```

For external services, implement the breaker in the tool or MCP server the agents call, not in Ruflo config.

### Checkpoint and Resume

```bash
npx ruflo session save --name "pre-deploy" --include-memory --include-tasks
npx ruflo session list
npx ruflo session restore <session-id>
npx ruflo session export --latest --include-memory --output pre-deploy.json
npx ruflo swarm stop --save-state
```

---

## Production Deployment Patterns

### Environment Configuration

Keep dev, staging, and production apart with separate project directories (each with its own `.claude-flow/` state) and separate budgets. Real settings that matter:

| Setting | How | Dev | Production |
|---|---|---|---|
| Spend cap | `cost budget set --daily N --hard-stop` | Low cap, soft | Hard stop |
| Max agents | `config set swarm.maxAgents N` | 4–6 | 8–15 |
| Memory store location | `config set memory.persistPath <dir>` | Local | Backed-up path |
| Hive access over HTTP/WebSocket | `RUFLO_HIVE_BOOTSTRAP_SECRET` (16+ chars) | Optional | Required |
| Stdio bridged to network | `RUFLO_HIVE_REQUIRE_AUTH=1` | — | Required |

Health and integrity before every production run:

```bash
npx ruflo doctor
npx ruflo security scan --depth full
npx ruflo verify
```

### CI/CD Integration

```yaml
# .github/workflows/ruflo-review.yml
name: AI Code Review
on: pull_request

jobs:
  review:
    runs-on: ubuntu-latest
    container:
      image: node:22
    steps:
      - uses: actions/checkout@v4
      - run: npx ruflo@latest doctor
      - run: npx ruflo@latest cost budget set --daily 5 --hard-stop
      - run: npx ruflo@latest workflow run -t code-review --task "Review this PR for bugs, security issues, and style" --timeout 300
```

Gate merges with the repository's own rules (see the upstream [Team Gateway Checklist](https://github.com/ruvnet/ruflo/blob/main/docs/TEAM-GATEWAY-CHECKLIST.md)). Agents review; people approve.

### Rate Limiting and Cost Controls

```bash
npx ruflo cost budget set --daily 50 --weekly 250 --monthly 900 --hard-stop
npx ruflo cost budget get
npx ruflo config set swarm.maxAgents 8
```

At 100% of the smallest window, `--hard-stop` refuses new subagents. `--fallback-model` names the model a gateway falls back to when a per-model budget runs out.

---

## Scaling Strategies

Scale in this order and stop at the first step that meets your throughput target:

| Step | Lever | Command |
|---|---|---|
| 1 | Cheaper models for simple steps | `npx ruflo hooks route "<task>"` — router picks the cheapest tier that passes |
| 2 | More workers in a swarm (up to ~8) | `npx ruflo swarm scale --agents 8` |
| 3 | More workstreams | One `swarm init` per independent workstream |
| 4 | Let Ruflo resize the team | `swarm init --auto-scale` (default on) |
| 5 | Background and recurring work | `npx ruflo daemon start` — set budget and stop rule first |
| 6 | Across machines and teams | `npx ruflo federation …` — membership-gated |

Don't raise `--max-agents` past ~15 in a single swarm; coordination overhead and drift grow faster than throughput.

### Horizontal Scaling

Ruflo has no built-in load balancer. Scale across machines with **federation** (membership-gated; see the upstream [RuFlo Explained §14](https://github.com/ruvnet/ruflo/blob/main/docs/ruflo-explained.md)), or run separate project directories per workload with separate budgets. Keep confidential data off federation and public relays.

### Vertical Scaling

Get more out of each agent before adding agents:
- Route routine edits to Agent Booster or Haiku via `hooks route`
- Keep tasks small so each fits comfortably in context
- Store reusable findings in memory instead of re-deriving them (`memory store`, `memory search`)
- Compress large swarm messages: `npx ruflo swarm compress-message`

---

## Observability and Monitoring

### Key Metrics

| Metric | Target | Alert threshold | Where to read it |
|--------|--------|----------------|------------------|
| Task completion rate | >95% | <90% | `npx ruflo status tasks` |
| Agent health | All active | Any stalled | `npx ruflo status agents` |
| Swarm state | Running | Degraded | `npx ruflo swarm status` |
| Hive consensus | Converges | Stuck proposals | `npx ruflo hive-mind consensus --action list` |
| Spend | Within budget | >80% of window | `npx ruflo cost report --days 1` |
| Cost per accepted result | Baseline | >2× baseline | `cost report` ÷ accepted results |

### Live Monitoring

```bash
npx ruflo hive-mind status --detailed --watch
npx ruflo process monitor
npx ruflo process logs
.claude/helpers/swarm-monitor.sh --watch
```

### Decision Audit Trail

There is no `audit` command. Keep receipts instead: for every accepted result, store the tool, input scope, result, timestamp, cost, and test evidence.

```bash
npx ruflo memory store -k "receipts/feature-auth/2026-12-15" \
  --value "accepted: tests 42/42, reviewer=AB, cost=$3.10" \
  --namespace receipts --provenance system_observation
npx ruflo session export --latest --format json --output audit-2026-12-15.json
```

If you can't reproduce a result in a fresh session, it isn't production-ready.

---

## Cost Optimization

### Model Tier Selection Strategy

```text
Start at the lowest viable tier
         │
         ▼
┌─ Agent Booster ──┐
│ Simple transforms│──success──→ Done (no LLM call)
└────────┬─────────┘
         │ too complex
         ▼
┌─── Haiku ────────┐
│ Summarise, parse │──success──→ Done
└────────┬─────────┘
         │ too complex
         ▼
┌─── Sonnet ───────┐
│ Complex reasoning│──success──→ Done
└────────┬─────────┘
         │ too complex
         ▼
┌─── Opus ─────────┐
│ Strategic plans  │──success──→ Done
└──────────────────┘
```

Ruflo's router (Thompson sampling) learns which tier passes for each task type. Check its choice with `npx ruflo hooks route "<task>" --include-explanation`.

### Budget Management

```bash
npx ruflo cost budget set --daily 25 --hard-stop
npx ruflo cost report --days 7        # which agent types and tools spent the money
npx ruflo cost report --json
```

Run each new task once with a single agent and once with a small team. Keep whichever gives the better accepted result at the right cost.

### Batch Processing

There is no `batch` command. Fan out with a `star` swarm and one task per item:

```bash
npx ruflo swarm init --topology star --max-agents 5 --strategy specialized
for f in src/services/*.ts; do
  npx ruflo task create -t documentation -d "Add JSDoc to exported functions in $f"
done
```

---

## Advanced Memory Strategies

### Collective Memory Types

The hive mind keeps typed memory with fixed lifetimes — plan around them:

| Type | TTL | Put here |
|---|---|---|
| `knowledge`, `result`, `consensus`, `system` | Permanent | Final answers, decisions, reference data |
| `context` | 1 h | Working notes for the current cycle |
| `task` | 30 min | Per-task scratch |
| `error` | 24 h | Failures, for the next cycle to learn from |
| `metric` | 1 h | Throughput and cost readings |

Anything a later run must see goes in `knowledge` or `result`, never `context`.

### Memory Partitioning

Namespaces are set per entry — there is no separate `namespace create`:

```bash
npx ruflo memory store -k "auth/jwt-pattern" --value "RS256, 15-min access tokens" --namespace project-auth
npx ruflo memory store -k "style/naming" --value "kebab-case files" --namespace org-standards
npx ruflo memory store -k "scratch/todo" --value "check refresh flow" --namespace session-scratch --ttl 86400
npx ruflo memory search -q "token expiry" --namespace project-auth
```

### Memory Lifecycle

```bash
npx ruflo memory stats
npx ruflo memory cleanup
npx ruflo memory compress
npx ruflo memory distill
npx ruflo memory backup
npx ruflo hive-mind optimize-memory
```

---

## Cross-Swarm Communication

### Broadcast Pattern

There is no `events` command. Within a hive, broadcast to every agent:

```bash
npx ruflo hive-mind broadcast -m "Staging deploy 1.2.3 complete — start post-deploy checks" --priority high
```

Across separate hives or machines, use federation; for scheduled follow-ups, use `npx ruflo daemon start`.

### Shared State

There is no `state lock` command. Share state through memory:

```bash
npx ruflo memory store -k "config/version" --value "v2" --namespace shared
npx ruflo memory store -k "locks/db-migration" --value "held by swarm-A" --namespace shared --no-upsert
npx ruflo memory delete -k "locks/db-migration" --namespace shared
```

`--no-upsert` refuses to overwrite an existing key, which gives a simple claim-once lock. For real mutual exclusion across machines, use a proper lock service.

### Orchestration vs Choreography

| Approach | Use case | Ruflo setup |
|----------|----------|-------------|
| Orchestration | Well-defined workflows, strict ordering | `hierarchical` swarm or `workflow run` |
| Choreography | Loosely coupled, event-driven work | `mesh` swarm + shared memory namespace |
| Hybrid | Complex systems with both | `hierarchical-mesh` hive mind |

---

## Worked Example: Logistics RFP Evaluation

An Ultraplan for a **global freight RFP evaluation** (the same shape works for freight audit, tariff exposure, or carrier QBRs).

```yaml
goal: "Award recommendation for 2027 ocean + air lanes, with savings vs the 2026 baseline"
acceptance_test: "Every lane scored; savings reconcile to the baseline file within 0.5%; category manager signs off"
budget_usd: { daily: 40, hard_stop: true }
risk_level: high          # goes to executives → byzantine consensus at the award gate
human_gates: ["before any carrier communication", "before the award recommendation is shared"]
workstreams:
  - id: WS-A  Baseline          # 2026 spend by lane, mode, carrier
    topology: ring              # extract → normalise → validate → publish
  - id: WS-B  Bid normalisation
    topology: star              # one worker per bidder file
    depends_on: [WS-A]
  - id: WS-C  Service & risk    # OTD, claims, capacity, financial health, tariff/route exposure
    topology: mesh              # researchers cross-check each other
  - id: WS-D  Scoring & award scenarios
    topology: hierarchical
    depends_on: [WS-B, WS-C]
```

```bash
npx ruflo cost budget set --daily 40 --hard-stop
npx ruflo hive-mind init --topology hierarchical-mesh --consensus byzantine --max-agents 15 --memory-backend sqlite
npx ruflo swarm init --topology ring         --max-agents 4 --strategy analysis      # WS-A
npx ruflo swarm init --topology star         --max-agents 8 --strategy specialized   # WS-B
npx ruflo swarm init --topology mesh         --max-agents 5 --strategy research      # WS-C
npx ruflo swarm init --topology hierarchical --max-agents 6 --strategy analysis      # WS-D
npx ruflo hive-mind task -d "Produce award scenarios A/B/C with savings and risk" --priority critical --require-consensus
```

**What stays human** — carrier contact, award decisions, anything shared with suppliers, and sign-off on the savings baseline. Agents do extraction, normalisation, cross-checking, and first-draft scoring.

**Data hygiene** — keep rate files and contract terms in a local memory backend (`sqlite`). Don't route confidential commercial data through federation or public relays.

---

## Pre-Flight Checklist

- [ ] Plan card written — goal, acceptance test, budget, stop rule, workstreams
- [ ] Workstreams truly independent (no shared files or datasets in parallel)
- [ ] Topology chosen per workstream; ≤ 8 agents each
- [ ] Consensus matches risk — `raft` by default, `byzantine` for executive-level calls
- [ ] `cost budget set … --hard-stop` in place
- [ ] `doctor` and `security scan` clean
- [ ] Human gates named and owned
- [ ] Single-agent baseline recorded for cost-per-accepted-result comparison
- [ ] Receipts captured for every accepted result

---

## Related Guides

- [Ruflo User Guide](https://github.com/ruvnet/ruflo/blob/main/docs/USERGUIDE.md) — Every command and flag (upstream)

---

## Quick Reference

```bash
npx ruflo init --full                                   # set up project
npx ruflo doctor                                        # health check
npx ruflo cost budget set --daily 50 --hard-stop        # spend cap
npx ruflo hive-mind init --consensus raft               # queen + collective memory
npx ruflo swarm init --topology hierarchical --max-agents 8 --strategy specialized
npx ruflo hive-mind status --detailed                   # watch the run
npx ruflo session save --name "checkpoint"              # checkpoint
npx ruflo swarm stop --save-state                       # stop, keeping state
npx ruflo hive-mind shutdown --save-state               # stop the hive
```
