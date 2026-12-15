# Ultraplan Guide — Production Orchestration with Ruflo

**The *run-it-for-real* doc.** How to take a Ruflo swarm from a demo to production: plan the work as a hierarchy, pick the topology and consensus that fit the job, scale without drifting, and keep cost and evidence under control.

> **Scope note.** "Ultraplan" is the name of this guide's method, not a Ruflo command. There is no `ruflo ultraplan`. Every command below exists in Ruflo's CLI ([`v3/@claude-flow/cli/src/commands/`](https://github.com/ruvnet/ruflo/blob/main/v3/@claude-flow/cli/src/commands)), checked against the source in December 2026. Where the README and the code disagree, this guide follows the code and says so.

---

## 1. The Ultraplan in one picture

```
                 ┌──────────────────────────────┐
 Tier 0  GOAL    │ One objective + acceptance   │  ← you write this
                 │ test + budget + stop rule    │
                 └──────────────┬───────────────┘
                                │
 Tier 1  QUEEN   ┌──────────────▼───────────────┐
 (strategic)     │ Decomposes goal into 3–7     │  hive-mind init
                 │ workstreams, owns state      │  (hierarchical / hierarchical-mesh)
                 └───┬──────────┬──────────┬────┘
                     │          │          │
 Tier 2  LEADS   ┌───▼──┐   ┌───▼──┐   ┌───▼──┐
 (tactical)      │ WS-A │   │ WS-B │   │ WS-C │       one swarm per workstream
                 └─┬──┬─┘   └─┬──┬─┘   └─┬──┬─┘      (max 6–8 agents each)
                   │  │       │  │       │  │
 Tier 3  WORKERS   ▼  ▼       ▼  ▼       ▼  ▼        researcher, coder, analyst,
                  specialised, short tasks          tester, reviewer…
                                │
 Gate            ┌──────────────▼───────────────┐
                 │ Verify → consensus → accept  │  hive-mind task --require-consensus
                 └──────────────────────────────┘
```

Three rules make it work:

1. **One goal, one owner.** A single coordinator at each tier checks every output against the goal. This is Ruflo's own anti-drift guidance.
2. **Small teams, many of them.** Scale by adding *workstreams* (more Tier-2 swarms), not by putting 30 agents in one swarm.
3. **Nothing is done until it passes a gate.** An acceptance test, a reviewer, and (for high-stakes decisions) consensus.

---

## 2. Phase 0: write the plan before you spawn anything

Ruflo's own docs say it plainly: *more agents are not automatically cheaper.* Measure **cost per accepted result**. Before running any command, fill in this card:

```yaml
# ultraplan.yaml  (a planning artefact for humans, not a Ruflo config file)
goal: "One sentence. What exists when we're done?"
acceptance_test: "How a reviewer can prove it's done (tests, reconciled totals, signed-off doc)"
budget_usd: { daily: 25, hard_stop: true }
stop_rule: "Stop after N cycles or when acceptance_test passes, whichever comes first"
workstreams:
  - id: WS-A
    outcome: "…"
    independent: true        # can it run in parallel without touching the same files/data?
    agents: [coordinator, researcher, analyst, reviewer]
  - id: WS-B
    outcome: "…"
    depends_on: [WS-A]
risk_level: low | medium | high   # drives the consensus choice in §4
human_gates: ["before any external send", "before any data write to source systems"]
```

**Decomposition test:** if two workstreams edit the same file or the same dataset, merge them or put them in sequence. Parallel work only helps when the pieces really are independent.

---

## 3. Phase 1: pick the topology

| Topology (`--topology`) | Use when | Avoid when |
|---|---|---|
| `hierarchical` *(swarm default)* | Clear goal, clear roles, coding or analysis with one source of truth | Exploratory research with no clear answer yet |
| `hierarchical-mesh` *(hive-mind default; README calls it "Hybrid")* | Multi-domain work: queen sets direction, workers share findings with each other | Small jobs (< 6 agents); the overhead isn't worth it |
| `mesh` | Large parallel refactors and redundant research, where peers check each other | You need one authoritative state |
| `ring` | Strict pipelines: extract → transform → validate → report | Steps that can run in parallel |
| `star` | One coordinator fanning out identical jobs (e.g. one worker per carrier, per lane, per file) | Workers that need to talk to each other |
| `adaptive` / `pheromone-adaptive` | Load that changes during the run; let Ruflo reshape the team | First production runs, before you have a baseline |

**Default recommendation:** `hierarchical` + `--strategy specialized` + 6–8 agents per swarm. This is Ruflo's anti-drift configuration. Only move off it when you have a measured reason.

```bash
# One workstream swarm, anti-drift defaults
npx ruflo@latest swarm init --topology hierarchical --max-agents 8 --strategy specialized

# Valid --strategy values: specialized, balanced, adaptive, research,
# development, testing, optimization, maintenance, analysis
```

---

## 4. Phase 2: stand up the hierarchy (queen + collective memory)

```bash
npx ruflo@latest hive-mind init \
  --topology hierarchical-mesh \
  --consensus raft \
  --max-agents 15 \
  --memory-backend hybrid          # agentdb | sqlite | hybrid

npx ruflo@latest hive-mind spawn "<objective from ultraplan.yaml>" --count 4 --role specialist
npx ruflo@latest hive-mind status --detailed
```

### Choosing consensus by risk

| `--consensus` | Tolerates | Use for |
|---|---|---|
| `raft` | f < n/2 failures; leader holds the authoritative state | **Default for production.** Coding and analysis where you want one consistent answer |
| `byzantine` *(hive-mind default)* | f < n/3 faulty **or wrong** agents; needs a 2/3 supermajority | High-stakes decisions: award recommendations, compliance calls, anything that goes to an executive |
| `quorum` | Configurable threshold | When you want "majority of reviewers agree" without BFT cost |
| `gossip` | Eventually consistent | Large research swarms where speed beats agreement |
| `crdt` | Network partitions | Distributed or federated shared state |

Gate an individual task on consensus:

```bash
npx ruflo@latest hive-mind task "Recommend award split for Lane Group 3" \
  --priority high --require-consensus
```

> **Docs vs code:** the README shows `hive-mind spawn … --queen-type strategic|tactical|adaptive`. The current `spawn` command does **not** define that flag (its options are `--count`, `--role`, `--type`, `--prefix`, `--claude`, `--objective`, `--model`, `--dry-run`, …). Treat queen type as a design concept, set through the objective wording and the topology, until the flag ships.

### Collective memory TTLs (plan around them)

| Type | TTL | Put here |
|---|---|---|
| `knowledge`, `result`, `consensus`, `system` | permanent | Final answers, decisions, reference data |
| `context` | 1 h | Working notes for the current cycle |
| `task` | 30 min | Per-task scratch |
| `error` | 24 h | Failures, for the next cycle to learn from |
| `metric` | 1 h | Throughput and cost readings |

Anything a later run must see goes in `knowledge` or `result`. Don't leave it in `context`.

---

## 5. Phase 3: run it the anti-drift way

- **Short cycles.** Each task should finish in minutes, not hours, and end with a `post-task` checkpoint.
- **One shared memory namespace** per Ultraplan, so every agent reads the same facts.
- **Route by task type** (Ruflo's routing table):

| Task type | Team |
|---|---|
| Bug fix | coordinator, researcher, coder, tester |
| Feature | coordinator, architect, coder, tester, reviewer |
| Refactor | coordinator, architect, coder, reviewer |
| Performance | coordinator, perf-engineer, coder |
| Security | coordinator, security-architect, auditor |

- **Ask the router before you guess:** `npx ruflo@latest hooks route "<task>" --include-explanation`
- **Watch the run live:** `.claude/helpers/swarm-monitor.sh --watch`

---

## 6. Phase 4: scale

Scale in this order. Stop at the first step that gets you to your throughput target.

| Step | Lever | Command / setting |
|---|---|---|
| 1 | Cheaper models for simple steps | `hooks route` (Thompson-sampling model router picks the cheapest tier that passes) |
| 2 | More workers in an existing swarm (up to ~8) | `hive-mind spawn … --count N` |
| 3 | More workstreams (new Tier-2 swarms) | one `swarm init` per independent workstream |
| 4 | Let Ruflo resize the team | `swarm init --auto-scale` (default on), or `--topology adaptive` once you have a baseline |
| 5 | Background and recurring work | `npx ruflo@latest daemon start`; define budget and stop rule first |
| 6 | Across machines and teams | `npx ruflo federation …` (membership-gated; see `docs/ruflo-explained.md` §14) |

**Don't:** raise `--max-agents` past ~15 in one swarm. Coordination overhead and drift grow faster than throughput.

---

## 7. Production guardrails (non-negotiable)

**Budget with a hard stop:**

```bash
npx ruflo@latest cost budget set --daily 25 --weekly 120 --hard-stop
npx ruflo@latest cost report --days 7     # which agent types and tools spent the money
```

**Health and integrity:**

```bash
npx ruflo@latest doctor                    # environment and dependency checks
npx ruflo@latest security scan --depth full
npx ruflo@latest verify                    # installed bytes match the signed witness
```

**Access control:** if the MCP server is reachable over HTTP/WebSocket, set `RUFLO_HIVE_BOOTSTRAP_SECRET` (16+ chars). If you bridge stdio onto a network, set `RUFLO_HIVE_REQUIRE_AUTH=1`.

**Human gates:** agents propose; people approve anything that sends externally, writes to systems of record, or commits money.

**Receipts:** for every accepted result, keep tool name, input scope, result, timestamp, cost, and test evidence. If you can't reproduce it in a fresh session, it isn't production-ready.

---

## 8. Worked example: logistics and trade operations

An Ultraplan for a **global freight RFP evaluation** (the same shape works for freight audit, tariff exposure, or carrier QBRs).

```yaml
goal: "Award recommendation for 2027 ocean + air lanes, with savings vs 2026 baseline"
acceptance_test: "Every lane has a scored recommendation; savings reconcile to the baseline file within 0.5%; category manager signs off"
budget_usd: { daily: 40, hard_stop: true }
risk_level: high          # this goes to executives → byzantine at the award gate
human_gates: ["before any carrier communication", "before award recommendation is shared"]
workstreams:
  - id: WS-A  Baseline         # 2026 spend by lane, mode, carrier
    topology: ring             # extract → normalise → validate → publish
  - id: WS-B  Bid normalisation
    topology: star             # one worker per bidder file, identical job
    depends_on: [WS-A]
  - id: WS-C  Service & risk   # OTD, claims, capacity, financial health, tariff/route exposure
    topology: mesh             # researchers cross-check each other
  - id: WS-D  Scoring & award scenarios
    topology: hierarchical
    depends_on: [WS-B, WS-C]
```

```bash
npx ruflo@latest cost budget set --daily 40 --hard-stop
npx ruflo@latest hive-mind init --topology hierarchical-mesh --consensus raft --max-agents 15
npx ruflo@latest swarm init --topology ring  --max-agents 4 --strategy analysis      # WS-A
npx ruflo@latest swarm init --topology star  --max-agents 8 --strategy specialized   # WS-B
npx ruflo@latest swarm init --topology mesh  --max-agents 5 --strategy research      # WS-C
npx ruflo@latest swarm init --topology hierarchical --max-agents 6 --strategy analysis # WS-D
npx ruflo@latest hive-mind task "Produce award scenarios A/B/C with savings and risk" \
  --priority critical --require-consensus
```

**What stays human:** carrier contact, award decisions, anything shared with suppliers, and sign-off on the savings baseline. Agents do the extraction, normalisation, cross-checking and first-draft scoring.

**Data hygiene:** keep rate files and contract terms in a local memory backend (`--memory-backend sqlite` or `hybrid`). Don't route confidential commercial data through federation or public relays.

---

## 9. Pre-flight checklist

- [ ] `ultraplan.yaml` written: goal, acceptance test, budget, stop rule, workstreams
- [ ] Workstreams are actually independent (no shared files or datasets in parallel)
- [ ] Topology chosen per workstream; ≤ 8 agents each
- [ ] Consensus matches risk (`raft` default, `byzantine` for executive-level decisions)
- [ ] `cost budget set … --hard-stop` in place
- [ ] `doctor` and `security scan` clean
- [ ] Human gates named and owned
- [ ] Single-agent baseline run recorded for cost-per-accepted-result comparison
- [ ] Receipts captured for every accepted result

---

**Related:** [User Guide](https://github.com/ruvnet/ruflo/blob/main/docs/USERGUIDE.md) (every command) · [RuFlo Explained](https://github.com/ruvnet/ruflo/blob/main/docs/ruflo-explained.md) (concepts, cost, federation) · [Team Gateway Checklist](https://github.com/ruvnet/ruflo/blob/main/docs/TEAM-GATEWAY-CHECKLIST.md) (before-merge gates)
