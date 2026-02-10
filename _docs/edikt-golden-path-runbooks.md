# EDIKT Golden Path Runbooks

**Document:** 10 of 11
**Purpose:** Provide step-by-step validation scenarios that prove the EDIKT system works end-to-end.
**Depends On:** Documents 1â€“9 (Repo Scaffold Spec, AGENTS.md, Governance Standards, Beads v0 Schema, Artifact Schema Catalog, Directive Phase Model, Council Module Spec, Command Catalog, Observability Spec)
**Status:** Draft

> **Note:** These runbooks serve as validation during documentation. They prove that the specifications in Documents 1â€“9 are complete, consistent, and executable. They will be superseded by autonomous orchestration and are NOT the end-state interface.

---

## 1. How to Use This Document

Each runbook is a self-contained scenario. An agent unfamiliar with EDIKT should be able to follow any runbook and produce the correct artifacts without inventing structure, format, or process.

**Conventions used throughout:**

- **[Doc N Â§M]** â€” A reference to Document N, Section M. The agent should consult that section for the authoritative specification.
- **Checkpoint âœ“** â€” A verification point where the agent confirms expected state before proceeding.
- **Artifact â†’** â€” Indicates a file that must exist after the step completes.
- **Event â†’** â€” Indicates a JSONL event that must be appended after the step completes.
- Scenario-specific values (run IDs, work item IDs, etc.) are illustrative. Agents should substitute appropriate values for real runs.

---

## 2. Traceability Matrix

This matrix maps each runbook to the document sections it exercises, ensuring full coverage across Documents 1â€“9.

| Document | Runbook 1 | Runbook 2 | Runbook 3 | Runbook 4 | Runbook 5 |
|---|---|---|---|---|---|
| **Doc 1** â€“ Repo Scaffold Spec | Â§6.1 scaffold creation, Â§6.2 on-demand dirs, Â§9 governance modes | Â§6.1 scaffold (assumed), Â§6.2 council-outputs dir | Â§6.2 certifications dir | Â§6.2 on-demand dirs | Â§6.2 decisions dir |
| **Doc 2** â€“ AGENTS.md | Â§2 role definitions, Â§3 Orchestrator, Â§4 Builder | Â§2â€“Â§4 roles, Â§5 separation of duties, Â§6 Council Member | Â§4 Builder, Â§5 Verifier, Â§7 handoff protocols | Â§3 Orchestrator escalation, Â§4 Builder | Â§3 Orchestrator, Â§8 Human Stakeholder |
| **Doc 3** â€“ Governance Standards | Â§2 DoR, Â§6 escalation triggers, Â§6.2 artifact sets | Â§2 DoR, Â§3 DoD, Â§4 Verifier Rubric, Â§6 modes | Â§3 DoD, Â§4 Verifier Rubric, Â§7 remediation | Â§6.3 escalation triggers, Â§8 scope change protocol | Â§2 DoR, Â§3 DoD, Â§7 remediation protocol |
| **Doc 4** â€“ Beads v0 Schema | Â§4 entity types, Â§6 lifecycle | Â§4â€“Â§6 full entity lifecycle | Â§6 status transitions (in_review â†’ done) | Â§6 status transitions, Â§8 dependency updates | Â§11 compaction protocol |
| **Doc 5** â€“ Artifact Schema Catalog | Â§3 target-state, Â§4 tsc, Â§5 binding-standard | Â§3â€“Â§6 all schemas | Â§5 binding-standard, Â§7 certification | Â§4 tsc (revision), Â§6 scope-changes | Â§7 certification (review) |
| **Doc 6** â€“ Directive Phase Model | Â§3.1 Observe, Â§3.3 Plan, Â§3.5 Build | Â§3.1â€“Â§3.7 all phases | Â§3.6 Verify, Â§3.7 Learn | Â§3.2 Think (re-entry), Â§3.3 Plan (extend) | Â§3.7 Learn |
| **Doc 7** â€“ Council Module Spec | â€” | Â§2 council structure, Â§3 workflows (option-evaluation), Â§4 output schema | â€” | â€” | Â§3 workflows (post-incident) |
| **Doc 8** â€“ Command Catalog | Â§2.1 edikt:start, Â§2.2 edikt:tsc, Â§2.3 edikt:bind, Â§2.4 edikt:plan | Â§2.1â€“Â§2.5 start through council | Â§2.6 edikt:verify, Â§2.7 edikt:certify | Â§2.2 edikt:tsc (update), Â§2.3 edikt:bind (update), Â§2.4 edikt:plan (extend), Â§3.4 scope change sequence | Â§2.7 edikt:certify, Â§2.8 edikt:learn |
| **Doc 9** â€“ Observability Spec | Â§4 event schemas (phase_transition, tsc_created), Â§9 light mode events | Â§4â€“Â§5 all event types, Â§9 full mode events | Â§5.7 verify_result, Â§5.8 certification_issued | Â§5.4 scope_change, Â§5.3 tsc_changed | Â§8 retention, Â§8.4 summary event file |

---

## 3. Runbook 1: Ungoverned â†’ Light Governance Escalation

**Scenario:** A task begins as ungoverned work. During execution, the Orchestrator identifies escalation signals and transitions to light governance mid-flight, proving that escalation is additive and requires no reformatting.

**Illustrative Values:**

| Value | Example |
|---|---|
| `run_id` | `2025-07-01-api-refactor` |
| Intent | Refactor the authentication module to use JWT tokens |
| Initial mode | Ungoverned |
| Escalated mode | Light |

### 3.1 Preconditions

| # | Condition | Reference |
|---|---|---|
| P1 | The EDIKT scaffold exists in the repository (or the agent is prepared to create it). | Doc 1 Â§6.1 |
| P2 | `AGENTS.md` is present at the repository root. | Doc 2 Â§1 |
| P3 | `governance/standards/` contains `dor.md`, `dod.md`, and `verifier-rubric.md`. | Doc 3 Â§1 |
| P4 | Template files exist in `edikt/directive/templates/`. | Doc 1 Â§6.1, Doc 5 Â§2 |
| P5 | The Orchestrator role is active. | Doc 2 Â§3 |

### 3.2 Steps

#### Step 1: Receive Intent (Ungoverned)

**Role:** Orchestrator
**Phase:** Observe [Doc 6 Â§3.1]

The Orchestrator receives a request: "Refactor the authentication module to use JWT tokens."

The Orchestrator evaluates escalation signals [Doc 3 Â§6.3]:

- The task is a well-understood change â†’ suggests ungoverned.
- No irreversible changes, no external commitments â†’ no escalation signal.
- Single agent involved â†’ no coordination artifact needed.

**Decision:** Remain ungoverned.

**Checkpoint âœ“** The Orchestrator has explicitly decided on ungoverned mode. No run directory is created. No formal artifacts are required [Doc 3 Â§6.2].

---

#### Step 2: Begin Ungoverned Work

**Role:** Builder (Orchestrator transitions to Builder)
**Phase:** Build [Doc 6 Â§3.5]

The Builder begins work. Optionally, the Orchestrator creates Beads work items in `.beads/backlog/` for tracking, but this is not required in ungoverned mode [Doc 3 Â§6.2].

The Builder works on the refactor and discovers:

- The authentication module has three downstream consumers that depend on the current session format.
- Changing the token format is a breaking change for all consumers.
- A migration strategy is needed, and the wrong approach could break production services.

**Checkpoint âœ“** The Builder has identified complexity that was not apparent at the start. The Builder signals the Orchestrator [Doc 2 Â§7, escalation rules].

---

#### Step 3: Evaluate Escalation

**Role:** Orchestrator
**Phase:** Observe (re-entry) [Doc 6 Â§3.1]

The Orchestrator re-evaluates escalation signals [Doc 3 Â§6.3]:

- Task has multiple acceptance criteria (JWT format, migration, backward compatibility) â†’ **escalate to light governance**.
- Multiple downstream consumers affected â†’ moderate risk of rework.
- Previous attempt revealed hidden complexity â†’ escalation signal.

**Decision:** Escalate to light governance.

**Checkpoint âœ“** Escalation decision is recorded. The Orchestrator will now initialize a governed run.

---

#### Step 4: Initialize Light Governance Run

**Role:** Orchestrator
**Command:** `edikt:start` [Doc 8 Â§2.1]

Execute with parameters:

```
run_id: "2025-07-01-api-refactor"
governance_mode: light
intent: "Refactor authentication module to JWT tokens with backward-compatible migration"
scaffold_repo: false  (scaffold already exists per P1)
```

**Precondition checks** [Doc 8 Â§2.1, PRE-S1 through PRE-S3]:

- EDIKT scaffold exists â†’ pass.
- No run with this `run_id` exists â†’ pass.
- `run_id` matches pattern `^\d{4}-\d{2}-\d{2}-[a-z0-9-]+$` â†’ pass.

**Artifact â†’ `runs/2025-07-01-api-refactor/`** â€” Run directory created [Doc 1 Â§6.2].
**Event â†’ `events/directive-2025-07-01-api-refactor.jsonl`** â€” First entry: `phase_transition` from `null` to `observe` [Doc 9 Â§5.1].

**Checkpoint âœ“** Verify:

- `runs/2025-07-01-api-refactor/` exists.
- In light governance, `target-state.yml` is optional [Doc 3 Â§6.2]. It is NOT created by `edikt:start` in light mode [Doc 8 Â§2.1, produced artifacts table].
- Event log exists with the `phase_transition` entry.

> **Key validation point:** No previously-created ungoverned work needed reformatting. The run directory is purely additive [Doc 3 Â§6, Doc 1 Â§9].

---

#### Step 5: Extract Target State Criteria

**Role:** Orchestrator
**Command:** `edikt:tsc` [Doc 8 Â§2.2]

Execute with parameters:

```
run_id: "2025-07-01-api-refactor"
mode: create
```

The Orchestrator analyzes the intent and the Builder's findings to produce TSC. Example criteria:

```yaml
criteria:
  - id: "TSC001"
    statement: "All API endpoints accept and validate JWT tokens for authentication."
    category: "functionality"
    priority: must_have
    status: pending

  - id: "TSC002"
    statement: "A migration path exists that allows consumers to transition from session tokens to JWT without downtime."
    category: "migration"
    priority: must_have
    status: pending

  - id: "TSC003"
    statement: "Existing session-based authentication continues to function during the migration period."
    category: "backward-compatibility"
    priority: must_have
    status: pending
```

**Artifact â†’ `runs/2025-07-01-api-refactor/tsc.yml`** â€” TSC file with criteria [Doc 5 Â§4].
**Event â†’ `events/directive-2025-07-01-api-refactor.jsonl`** â€” Appended: `phase_transition` to `think`, then `tsc_created` [Doc 9 Â§5.2].

**Checkpoint âœ“** Verify:

- `tsc.yml` exists with at least one criterion.
- Every criterion has `id`, `statement`, `category`, `priority`, and `status` fields [Doc 5 Â§4].
- All criteria are binary-testable [Doc 3 Â§2, R3].

---

#### Step 6: Derive Binding Standard

**Role:** Orchestrator
**Command:** `edikt:bind` [Doc 8 Â§2.3]

Execute with parameters:

```
run_id: "2025-07-01-api-refactor"
mode: create
```

The Binding Standard maps each TSC criterion to verification methods:

```yaml
revision: 1
criteria_mappings:
  - tsc_id: "TSC001"
    verification_method: "content_check"
    details: "Inspect endpoint handlers. Verify JWT validation middleware is applied to all routes. Run test suite with JWT tokens."
    applicable_work_items: ["T001"]

  - tsc_id: "TSC002"
    verification_method: "manual_review"
    details: "Review migration guide artifact. Confirm it documents a zero-downtime transition plan with rollback steps."
    applicable_work_items: ["T002"]

  - tsc_id: "TSC003"
    verification_method: "content_check"
    details: "Verify dual-auth middleware accepts both session tokens and JWTs. Run test suite with session tokens against refactored endpoints."
    applicable_work_items: ["T001", "T003"]
```

**Artifact â†’ `runs/2025-07-01-api-refactor/binding-standard.yml`** â€” Binding Standard [Doc 5 Â§5].
**Event â†’ `events/directive-2025-07-01-api-refactor.jsonl`** â€” Appended: `phase_transition` to `plan` (if transitioning).

**Checkpoint âœ“** Verify:

- `binding-standard.yml` exists with a `revision` field and at least one mapping per TSC criterion.
- Every TSC criterion has a corresponding entry in the Binding Standard [Doc 5 Â§5].

---

#### Step 7: Plan and Populate Backlog

**Role:** Orchestrator
**Command:** `edikt:plan` [Doc 8 Â§2.4]

Execute with parameters:

```
run_id: "2025-07-01-api-refactor"
mode: create
```

The Orchestrator decomposes the work into Beads entities [Doc 4 Â§4]:

- **T001** â€” Implement JWT validation middleware.
- **T002** â€” Write migration guide for downstream consumers.
- **T003** â€” Implement dual-auth compatibility layer.

Each task must meet Definition of Ready [Doc 3 Â§2]: scope is bounded, acceptance criteria are binary-testable, verifier recipe is explicit, dependencies are declared, output artifacts are specified.

**Artifact â†’ `.beads/backlog/tasks/T001.jsonl`** â€” Task entity [Doc 4 Â§4.3].
**Artifact â†’ `.beads/backlog/tasks/T002.jsonl`** â€” Task entity.
**Artifact â†’ `.beads/backlog/tasks/T003.jsonl`** â€” Task entity.
**Event â†’ `events/directive-2025-07-01-api-refactor.jsonl`** â€” Appended: `phase_transition` to `plan` (if not already), then to `build` when planning completes.

**Checkpoint âœ“** Verify:

- Each `.jsonl` file exists and the latest line contains a valid Beads entity [Doc 4 Â§4.3].
- Each entity has `acceptance_criteria` with binary-testable statements [Doc 3 Â§2, R3].
- Each entity has a `verifier_recipe` [Doc 3 Â§2, R4].
- Dependencies are declared [Doc 3 Â§2, R5].

---

#### Step 8: Build, Verify, Learn

From this point, the run follows the standard light governance flow:

1. **Build** [Doc 6 Â§3.5]: Builder executes tasks T001â€“T003. Each task transitions through the Beads lifecycle: `ready` â†’ `in_progress` â†’ `in_review` [Doc 4 Â§6].

2. **Verify** [Doc 6 Â§3.6]: For each task, the Verifier executes `edikt:verify` [Doc 8 Â§2.6] against the Binding Standard. Separation of duties applies [Doc 2 Â§5, Doc 3 Â§3.1 D5]. Results are logged as `verify_result` events [Doc 9 Â§5.7].

3. **Learn** [Doc 6 Â§3.7]: The Orchestrator executes `edikt:learn` [Doc 8 Â§2.8] to capture lessons and compact completed work [Doc 4 Â§11].

**Checkpoint âœ“** (Final state):

- All tasks are in `done` status.
- `events/verify-2025-07-01-api-refactor.jsonl` contains `verify_result` entries for every acceptance criterion.
- In light governance, `edikt:certify` is optional [Doc 3 Â§6.2] â€” no certification packet is required.

### 3.3 Expected Final State

| Artifact | Path | Status |
|---|---|---|
| Run directory | `runs/2025-07-01-api-refactor/` | Exists |
| TSC | `runs/2025-07-01-api-refactor/tsc.yml` | All criteria `passed` |
| Binding Standard | `runs/2025-07-01-api-refactor/binding-standard.yml` | Revision 1 |
| Scope changes | `runs/2025-07-01-api-refactor/scope-changes.yml` | Not created (no scope changes occurred) |
| Beads tasks | `.beads/backlog/tasks/T001â€“T003.jsonl` | All `done` |
| Directive event log | `events/directive-2025-07-01-api-refactor.jsonl` | Phase transitions recorded |
| Verify event log | `events/verify-2025-07-01-api-refactor.jsonl` | All criteria `pass` |
| Certification | â€” | Not required in light mode |

### 3.4 What This Runbook Validates

- Ungoverned mode requires no formal artifacts [Doc 3 Â§6.2].
- Escalation from ungoverned to light is purely additive â€” no reformatting [Doc 1 Â§9, Doc 3 Â§6].
- Light governance minimum command sequence operates correctly [Doc 8 Â§3.6].
- Light governance artifact set is a proper subset of full governance [Doc 3 Â§6.2].
- Event logging in light mode emits the required minimum events [Doc 9 Â§9].

---

## 4. Runbook 2: Full Governance + Council Option Evaluation

**Scenario:** A high-stakes architectural decision requires full governance with a council deliberation using the option-evaluation workflow. This runbook exercises the complete phase model, council module, and all artifact schemas.

**Illustrative Values:**

| Value | Example |
|---|---|
| `run_id` | `2025-07-10-storage-migration` |
| Intent | Migrate primary data store from PostgreSQL to a new storage backend |
| Mode | Full |
| Council | `architecture-council` |
| Workflow | `option-evaluation` |
| Session ID | `architecture-council-001` |

### 4.1 Preconditions

| # | Condition | Reference |
|---|---|---|
| P1 | EDIKT scaffold exists. | Doc 1 Â§6.1 |
| P2 | `AGENTS.md` is present. | Doc 2 Â§1 |
| P3 | Governance standards exist. | Doc 3 Â§1 |
| P4 | Templates exist in `edikt/directive/templates/`. | Doc 1 Â§6.1, Doc 5 Â§2 |
| P5 | Council definition exists: `edikt/deliberation/councils/architecture-council.yml` with at least `min_personas` persona files and one tension pair. | Doc 7 Â§2, Â§5, Â§6 |
| P6 | Workflow definition exists: `edikt/deliberation/workflows/option-evaluation.yml`. | Doc 7 Â§3.4 |
| P7 | The `option-evaluation` workflow is listed in the council's `applicable_workflows`. | Doc 7 Â§2.2 |

### 4.2 Steps

#### Step 1: Initialize Full Governance Run

**Role:** Orchestrator
**Phase:** Observe [Doc 6 Â§3.1]
**Command:** `edikt:start` [Doc 8 Â§2.1]

```
run_id: "2025-07-10-storage-migration"
governance_mode: full
intent: "Migrate primary data store from PostgreSQL to a new storage backend"
scaffold_repo: false
```

**Artifact â†’ `runs/2025-07-10-storage-migration/`** â€” Run directory.
**Artifact â†’ `runs/2025-07-10-storage-migration/target-state.yml`** â€” Draft with `run_id`, `governance_mode`, and `title` populated; other fields at placeholder values [Doc 8 Â§2.1].
**Artifact â†’ `runs/2025-07-10-storage-migration/tsc.yml`** â€” Placeholder with empty `criteria` array [Doc 8 Â§2.1].
**Event â†’ `events/directive-2025-07-10-storage-migration.jsonl`** â€” `phase_transition` from `null` to `observe`.

**Checkpoint âœ“** Verify all four artifacts exist. `target-state.yml` has `title` and `governance_mode` set. `tsc.yml` has an empty `criteria` array.

---

#### Step 2: Refine Target State

**Role:** Orchestrator
**Phase:** Observe â†’ Think [Doc 6 Â§3.1, Â§3.2]

The Orchestrator completes the Target State artifact [Doc 5 Â§3]:

```yaml
run_id: "2025-07-10-storage-migration"
title: "Primary Data Store Migration"
governance_mode: full
context:
  current_state: "Application uses PostgreSQL 14 for all persistent data. ~500GB dataset, ~2000 QPS read, ~200 QPS write."
  desired_outcome: "Migrate to a storage backend that supports horizontal scaling and reduces operational overhead."
  constraints:
    - "Zero data loss during migration."
    - "Maximum 5 minutes of read-only downtime during cutover."
    - "Budget: $50K/year maximum operational cost increase."
  assumptions:
    - "Current schema can be adapted to the target storage model."
    - "Team has 2 engineers available for 6 weeks."
outcomes:
  - id: "OC1"
    description: "New storage backend is operational and serving production traffic."
    priority: must_have
  - id: "OC2"
    description: "Migration is completed within budget and timeline constraints."
    priority: must_have
  - id: "OC3"
    description: "Operational runbook exists for the new backend."
    priority: should_have
```

**Artifact â†’ `runs/2025-07-10-storage-migration/target-state.yml`** â€” Updated from draft to complete [Doc 5 Â§3].
**Event â†’ `events/directive-...jsonl`** â€” `phase_transition` from `observe` to `think`.

**Checkpoint âœ“** `target-state.yml` has `context`, `outcomes`, and all required fields populated [Doc 5 Â§3].

---

#### Step 3: Extract TSC

**Role:** Orchestrator
**Command:** `edikt:tsc` [Doc 8 Â§2.2]

```
run_id: "2025-07-10-storage-migration"
mode: create
```

Produce binary-testable criteria derived from the Target State:

```yaml
criteria:
  - id: "TSC001"
    statement: "The selected storage backend supports horizontal read scaling to at least 10x current QPS (20,000 QPS read)."
    outcome_ref: "OC1"
    category: "scalability"
    priority: must_have
    status: pending

  - id: "TSC002"
    statement: "Migration achieves zero data loss as verified by row-count and checksum comparison between source and target."
    outcome_ref: "OC1"
    category: "data-integrity"
    priority: must_have
    status: pending

  - id: "TSC003"
    statement: "Cutover read-only downtime does not exceed 5 minutes as measured from the application's perspective."
    outcome_ref: "OC2"
    category: "availability"
    priority: must_have
    status: pending

  - id: "TSC004"
    statement: "Annual operational cost of the new backend does not exceed current PostgreSQL cost plus $50K."
    outcome_ref: "OC2"
    category: "cost"
    priority: must_have
    status: pending

  - id: "TSC005"
    statement: "An operational runbook exists covering backup, restore, scaling, and incident response for the new backend."
    outcome_ref: "OC3"
    category: "operations"
    priority: should_have
    status: pending
```

**Artifact â†’ `runs/.../tsc.yml`** â€” Populated criteria [Doc 5 Â§4].
**Event â†’** `tsc_created` [Doc 9 Â§5.2].

**Checkpoint âœ“** Every criterion has `id`, `statement`, `outcome_ref`, `category`, `priority`, `status`. All are binary-testable. Every outcome in the Target State has at least one criterion referencing it.

---

#### Step 4: Council Deliberation â€” Option Evaluation

**Role:** Orchestrator
**Phase:** Think [Doc 6 Â§3.2]
**Command:** `edikt:council` [Doc 8 Â§2.5]

Before deriving the Binding Standard, the Orchestrator identifies that the choice of storage backend is a multi-option architectural decision best suited for council deliberation.

```
run_id: "2025-07-10-storage-migration"
council: "architecture-council"
workflow: "option-evaluation"
session_id: "architecture-council-001"
question: "Which storage backend should replace PostgreSQL as the primary data store?"
context: "<contents of target-state.yml and tsc.yml>"
options:
  - id: "opt-dynamodb"
    name: "Amazon DynamoDB"
    description: "Fully managed NoSQL. Scales horizontally. Pay-per-request pricing."
  - id: "opt-cockroachdb"
    name: "CockroachDB"
    description: "Distributed SQL. PostgreSQL-compatible wire protocol. Self-hosted or managed."
  - id: "opt-vitess"
    name: "Vitess (sharded MySQL)"
    description: "Horizontal scaling for MySQL. Used by YouTube. Requires schema adaptation."
```

**Precondition checks** [Doc 8 Â§2.5, PRE-C1 through PRE-C6]:

- Run exists and is in think phase â†’ pass.
- Council `architecture-council` exists in `edikt/deliberation/councils/` â†’ pass [Doc 7 Â§2].
- Workflow `option-evaluation` exists and is listed in `applicable_workflows` â†’ pass [Doc 7 Â§3.4].
- Council composition satisfies `min_personas`, all `required_roles`, at least one tension pair â†’ pass [Doc 7 Â§5, Â§6].
- Governance mode is `full` â†’ pass.
- `options` has â‰¥ 2 entries â†’ pass.

**Deliberation proceeds per the option-evaluation workflow** [Doc 7 Â§3.4]:

- **Round 1 â€” Independent Scoring:** Each persona scores each option against weighted criteria [Doc 7 Â§3.4, round 1].
- **Round 2 â€” Discuss Outliers:** Personas examine scoring divergences [Doc 7 Â§3.4, round 2].
- **Round 3 â€” Final Scoring:** Personas submit revised scores [Doc 7 Â§3.4, round 3].

**Artifact â†’ `runs/2025-07-10-storage-migration/council-outputs/architecture-council-001.yml`** â€” Council output [Doc 7 Â§4]. Directory created on demand [Doc 1 Â§6.2].

The output includes [Doc 7 Â§4.1]:

- `verdict.decision`: `"option_id: opt-cockroachdb"`
- `verdict.confidence`: `"high"`
- `dissent_log`: Any persona dissents (e.g., simplicity-advocate prefers DynamoDB for ops simplicity).
- `workflow_details.scoring_matrix`: Full weighted scores per option per persona [Doc 7 Â§4.2].
- `tsc_recommendations`: May recommend TSC additions (e.g., "Add criterion for PostgreSQL wire-protocol compatibility").

**Event â†’ `events/council-2025-07-10-storage-migration.jsonl`**:

- One `council_round` event per round (3 total) [Doc 9 Â§5.5].
- One `council_verdict` event [Doc 9 Â§5.6].

**Checkpoint âœ“** Verify:

- Council output file exists and contains all required fields [Doc 7 Â§4.1].
- Output includes contributions from at least `min_personas` personas [Doc 8 Â§2.5, POST-C2].
- At least one tension pair produced divergent analysis [Doc 8 Â§2.5, POST-C3].
- Event log contains 3 `council_round` events and 1 `council_verdict` event.

---

#### Step 5: Process TSC Recommendations (if any)

**Role:** Orchestrator

If the council recommended TSC changes, the Orchestrator evaluates them. For example, if the council recommended adding a PostgreSQL compatibility criterion:

**Command:** `edikt:tsc` [Doc 8 Â§2.2]

```
run_id: "2025-07-10-storage-migration"
mode: update
```

Add the new criterion. This produces a `tsc_changed` event [Doc 9 Â§5.3].

**Checkpoint âœ“** If TSC was updated: `tsc.yml` has a new revision, and a `tsc_changed` event is logged. If no changes were recommended, this step is skipped.

---

#### Step 6: Derive Binding Standard

**Role:** Orchestrator
**Command:** `edikt:bind` [Doc 8 Â§2.3]

```
run_id: "2025-07-10-storage-migration"
mode: create
```

Map each TSC criterion to specific verification methods, informed by the council's verdict (CockroachDB was selected).

**Artifact â†’ `runs/.../binding-standard.yml`** [Doc 5 Â§5].

**Checkpoint âœ“** Every TSC criterion has a corresponding entry. Verification methods are specific and actionable.

---

#### Step 7: Plan and Populate Backlog

**Role:** Orchestrator
**Command:** `edikt:plan` [Doc 8 Â§2.4]

```
run_id: "2025-07-10-storage-migration"
mode: create
```

Decompose into Beads entities. Example hierarchy [Doc 4 Â§4]:

- **E001** (Epic): Storage Migration
  - **S001** (Story): Set up CockroachDB cluster
    - **T001** (Task): Provision CockroachDB nodes
    - **T002** (Task): Configure replication and zones
  - **S002** (Story): Migrate schema and data
    - **T003** (Task): Adapt schema for CockroachDB
    - **T004** (Task): Build data migration pipeline
    - **T005** (Task): Execute migration with validation
  - **S003** (Story): Cutover and validation
    - **T006** (Task): Implement dual-write layer
    - **T007** (Task): Execute cutover
  - **S004** (Story): Operational readiness
    - **T008** (Task): Write operational runbook

**Artifact â†’ `.beads/backlog/epics/E001.jsonl`** [Doc 4 Â§4.1].
**Artifact â†’ `.beads/backlog/stories/S001â€“S004.jsonl`** [Doc 4 Â§4.2].
**Artifact â†’ `.beads/backlog/tasks/T001â€“T008.jsonl`** [Doc 4 Â§4.3].

**Checkpoint âœ“** Every entity meets DoR [Doc 3 Â§2]. Every task has binary acceptance criteria, a verifier recipe, declared dependencies, and specified output artifacts.

---

#### Step 8: Build â†’ Verify â†’ Learn Cycle

**Phases:** Build â†’ Execute â†’ Verify â†’ Learn [Doc 6 Â§3.5â€“Â§3.7]

For each task:

1. **Builder** executes the task. Status: `ready` â†’ `in_progress` [Doc 4 Â§6].
2. Builder signals completion. Status: `in_progress` â†’ `in_review`.
3. **Verifier** executes `edikt:verify` [Doc 8 Â§2.6]. Separation of duties enforced [Doc 2 Â§5].
4. If all criteria pass: status â†’ `done`. If any fail: enter remediation [Doc 3 Â§7].
5. `verify_result` events logged [Doc 9 Â§5.7].

After all tasks complete, the Orchestrator executes `edikt:learn` [Doc 8 Â§2.8] for lessons and compaction.

**Checkpoint âœ“** All tasks in `done` status. All verification events recorded. Lessons captured.

---

#### Step 9: Certification

**Role:** Orchestrator
**Command:** `edikt:certify` [Doc 8 Â§2.7]

```
run_id: "2025-07-10-storage-migration"
allow_exceptions: true  (TSC005 is should_have and may be deferred)
```

**Precondition checks** [Doc 8 Â§2.7, PRE-CE1 through PRE-CE5]:

- All `must_have` criteria (TSC001â€“TSC004) have `passed` verification â†’ pass.
- No criteria are in `failed` status â†’ pass.
- If TSC005 is deferred: deferral rationale is documented â†’ pass.

**Artifact â†’ `runs/.../certification.yml`** [Doc 5 Â§7].
**Artifact â†’ `governance/certifications/2025-07-10-storage-migration.yml`** â€” Archived copy [Doc 1 Â§6.2].
**Event â†’ `events/directive-...jsonl`** â€” `certification_issued` event [Doc 9 Â§5.8].

**Checkpoint âœ“** (Final):

- Certification artifact exists with correct TSC summary.
- All `must_have` criteria show `passed`.
- Any deferred criteria have documented rationale.
- `certification_issued` event is logged.

### 4.3 Expected Final State

| Artifact | Path | Status |
|---|---|---|
| Run directory | `runs/2025-07-10-storage-migration/` | Complete |
| Target State | `runs/.../target-state.yml` | Fully populated |
| TSC | `runs/.../tsc.yml` | All `must_have` passed; `should_have` passed or deferred |
| Binding Standard | `runs/.../binding-standard.yml` | Current revision |
| Scope changes | `runs/.../scope-changes.yml` | Exists (required in full; may be empty) |
| Council output | `runs/.../council-outputs/architecture-council-001.yml` | Complete |
| Certification | `runs/.../certification.yml` | Issued |
| Archived cert | `governance/certifications/2025-07-10-storage-migration.yml` | Exists |
| Beads entities | `.beads/backlog/epics/E001.jsonl`, stories, tasks | All `done` |
| Directive events | `events/directive-...jsonl` | All phase transitions + certification |
| Council events | `events/council-...jsonl` | 3 rounds + 1 verdict |
| Verify events | `events/verify-...jsonl` | All criteria `pass` |

### 4.4 What This Runbook Validates

- Full governance exercises all seven phases [Doc 6 Â§3.1â€“Â§3.7].
- Council option-evaluation workflow produces structured, scored output [Doc 7 Â§3.4, Â§4.2].
- Council recommendations can feed back into TSC updates [Doc 7 Â§4.1, `tsc_recommendations`].
- Full artifact set is produced [Doc 3 Â§6.2].
- Certification with exceptions works correctly [Doc 8 Â§2.7].
- All event types are emitted in full mode [Doc 9 Â§9].

---

## 5. Runbook 3: Verification â†’ Certification Packet Issuance

**Scenario:** A run with three tasks encounters a verification failure on one task, requiring remediation and re-verification before the run can be certified. This runbook focuses specifically on the Verify and Learn phases and the remediation protocol.

**Illustrative Values:**

| Value | Example |
|---|---|
| `run_id` | `2025-07-15-config-hardening` |
| Mode | Full |
| Tasks | T001 (pass), T002 (fail â†’ remediate â†’ pass), T003 (pass) |

### 5.1 Preconditions

| # | Condition | Reference |
|---|---|---|
| P1 | A full governance run `2025-07-15-config-hardening` is active with completed Think and Plan phases. | Doc 6 Â§3.2, Â§3.3 |
| P2 | TSC and Binding Standard exist and are current. | Doc 5 Â§4, Â§5 |
| P3 | Three tasks (T001, T002, T003) exist in `.beads/backlog/tasks/` in `in_review` status. | Doc 4 Â§6 |
| P4 | The Builder has completed all work and signaled completion for each task. | Doc 2 Â§7 |
| P5 | All output artifacts declared by each task exist at their specified paths. | Doc 8 Â§2.6, PRE-V4 |

### 5.2 Steps

#### Step 1: Verify T001 (Pass)

**Role:** Verifier
**Phase:** Verify [Doc 6 Â§3.6]
**Command:** `edikt:verify` [Doc 8 Â§2.6]

```
run_id: "2025-07-15-config-hardening"
work_item_id: "T001"
is_remediation: false
```

**Precondition checks** [Doc 8 Â§2.6, PRE-V1 through PRE-V6]:

- Run exists â†’ pass.
- T001 is in `in_review` â†’ pass.
- Binding Standard exists and is current â†’ pass.
- Output artifacts exist â†’ pass.
- Outer Loop checkpoint passes â†’ pass.
- Separation of duties: Verifier is distinct from Builder â†’ pass [Doc 2 Â§5].

The Verifier follows the Verification Procedure [Doc 3 Â§4.2]:

1. **Intake:** Receive T001's acceptance criteria, verifier recipe, Binding Standard reference.
2. **Precondition check:** All output artifacts exist â†’ pass (criterion D1).
3. **Per-criterion evaluation:** Execute verifier recipe for each criterion.
   - AC1: `pass` â€” evidence: file path, content verified.
   - AC2: `pass` â€” evidence: test output, expected behavior confirmed.
4. **Aggregate verdict:** All pass â†’ T001 passes.
5. **Record results.**

**Event â†’ `events/verify-2025-07-15-config-hardening.jsonl`**:

- `verify_result` for AC1: `pass` with evidence [Doc 9 Â§5.7].
- `verify_result` for AC2: `pass` with evidence.

**Post-verification:** Orchestrator transitions T001 to `done` [Doc 6 Â§3.6, post-verification actions].

**Checkpoint âœ“** T001 is `done`. Two `verify_result` events logged, both `pass`.

---

#### Step 2: Verify T002 (Fail)

**Role:** Verifier
**Command:** `edikt:verify` [Doc 8 Â§2.6]

```
run_id: "2025-07-15-config-hardening"
work_item_id: "T002"
is_remediation: false
```

The Verifier evaluates T002's criteria:

1. **Per-criterion evaluation:**
   - AC1: `pass` â€” evidence documented.
   - AC2: `fail` â€” evidence: "Configuration file `security.yml` sets `tls_minimum_version: 1.1`, but the criterion requires `tls_minimum_version: 1.2`. File path: `config/security.yml`, line 14."
   - AC3: `pass` â€” evidence documented.
2. **Aggregate verdict:** AC2 failed â†’ T002 fails verification.

Each `fail` verdict includes [Doc 3 Â§4.2, Step 3]:

- **Evidence:** Specific file, line, observed value.
- **Remediation instruction:** "Change `tls_minimum_version` from `1.1` to `1.2` in `config/security.yml` line 14."

**Event â†’ `events/verify-...jsonl`**:

- `verify_result` for AC1: `pass`.
- `verify_result` for AC2: `fail` with `remediation_instruction` [Doc 9 Â§5.7].
- `verify_result` for AC3: `pass`.

**Post-verification:** Orchestrator receives the failure. T002 remains in `in_review` (or transitions back to `in_progress` for remediation) [Doc 6 Â§3.6, post-verification actions].

**Checkpoint âœ“** T002 is NOT `done`. `verify_result` events include one `fail` with specific evidence and remediation instruction.

---

#### Step 3: Remediation

**Role:** Orchestrator â†’ Builder
**Phase:** Build (re-entry for remediation) [Doc 6 Â§3.5]

The Orchestrator creates a remediation task or directs the Builder to fix the specific failure [Doc 3 Â§7]:

1. Remediation is scoped to the failed criterion: change `tls_minimum_version` to `1.2`.
2. The Builder makes the fix.
3. The Builder signals completion.
4. T002 returns to `in_review` status.

**Checkpoint âœ“** The specific fix is applied. T002 is back in `in_review`.

---

#### Step 4: Re-verify T002 (Pass)

**Role:** Verifier
**Command:** `edikt:verify` [Doc 8 Â§2.6]

```
run_id: "2025-07-15-config-hardening"
work_item_id: "T002"
is_remediation: true
```

With `is_remediation: true`, the Verifier re-evaluates the previously-failed criteria (and optionally confirms passing criteria are unaffected):

- AC2 (previously failed): `pass` â€” evidence: "`tls_minimum_version: 1.2` confirmed at `config/security.yml` line 14."

The `verify_result` event for this re-verification includes [Doc 9 Â§5.7]:

```jsonl
{
  "is_remediation_reverify": true,
  "previous_failure_count": 1
}
```

**Aggregate verdict:** All criteria now pass â†’ T002 passes.

**Post-verification:** T002 â†’ `done`.

**Checkpoint âœ“** T002 is `done`. Re-verification events logged with `is_remediation_reverify: true`.

---

#### Step 5: Verify T003 (Pass)

**Role:** Verifier
**Command:** `edikt:verify`

(Same pattern as Step 1. All criteria pass. T003 â†’ `done`.)

**Checkpoint âœ“** T003 is `done`.

---

#### Step 6: Pre-Certification Review

**Role:** Orchestrator
**Phase:** Learn [Doc 6 Â§3.7]

Before certification, the Orchestrator reviews:

- All tasks (T001, T002, T003) are `done`.
- All TSC criteria have passing verification results across the task set.
- No unresolved remediation remains [Doc 3 Â§3.2, D4].
- `scope-changes.yml` exists (required in full governance, even if empty) [Doc 3 Â§6.2].

**Command:** `edikt:learn` [Doc 8 Â§2.8]

```
run_id: "2025-07-15-config-hardening"
action: full
```

Lessons captured, compaction executed [Doc 4 Â§11], summary event file optionally generated [Doc 9 Â§8.4].

**Checkpoint âœ“** Lessons recorded. Compaction complete.

---

#### Step 7: Certify

**Role:** Orchestrator
**Command:** `edikt:certify` [Doc 8 Â§2.7]

```
run_id: "2025-07-15-config-hardening"
allow_exceptions: false
```

All criteria pass â†’ certification issued.

**Artifact â†’ `runs/.../certification.yml`** [Doc 5 Â§7].
**Artifact â†’ `governance/certifications/2025-07-15-config-hardening.yml`**.
**Event â†’ `certification_issued`** [Doc 9 Â§5.8].

**Checkpoint âœ“** Certification artifact records:

- `total_criteria`: count of all TSC criteria.
- `passed`: count matches total (no exceptions).
- Per-criterion summary with evidence references.

### 5.3 Expected Final State

| Artifact | Path | Status |
|---|---|---|
| T001 | `.beads/backlog/tasks/T001.jsonl` | `done` |
| T002 | `.beads/backlog/tasks/T002.jsonl` | `done` (after remediation) |
| T003 | `.beads/backlog/tasks/T003.jsonl` | `done` |
| Verify events | `events/verify-...jsonl` | Includes initial T002 fail + remediation re-verify pass |
| Certification | `runs/.../certification.yml` | Issued, all criteria passed |
| Summary events | `events/summary-...jsonl` | Optional, if generated by `edikt:learn` |

### 5.4 What This Runbook Validates

- Verification follows the five-step procedure [Doc 3 Â§4.2].
- Binary verdicts are enforced â€” no partial passes [Doc 3 Â§4.1, principle 3].
- Failed criteria produce specific evidence and remediation instructions [Doc 3 Â§4.1, principle 4].
- Remediation cycle works: fail â†’ fix â†’ re-verify â†’ pass [Doc 3 Â§7, Doc 8 Â§3.5].
- `is_remediation_reverify` and `previous_failure_count` are tracked [Doc 9 Â§5.7].
- Certification requires all criteria to pass (or be acceptably deferred) [Doc 8 Â§2.7].
- Separation of duties is maintained throughout verification [Doc 2 Â§5].

---

## 6. Runbook 4: Scope Change with Explicit TSC Evolution

**Scenario:** During a governed run's Build phase, the Builder discovers that new requirements must be added. This triggers the scope change sequence, including TSC update, Binding Standard update, and plan extension.

**Illustrative Values:**

| Value | Example |
|---|---|
| `run_id` | `2025-07-20-payment-gateway` |
| Mode | Full |
| Scope change | New PCI compliance requirement discovered mid-build |
| `scope_change_ref` | `SC001` |

### 6.1 Preconditions

| # | Condition | Reference |
|---|---|---|
| P1 | A full governance run is active in the Build phase. | Doc 6 Â§3.5 |
| P2 | TSC, Binding Standard, and backlog exist from the initial Plan phase. | Doc 5 Â§4, Â§5; Doc 4 |
| P3 | At least one task is `in_progress`. | Doc 4 Â§6 |
| P4 | `scope-changes.yml` exists (required in full governance, currently empty). | Doc 3 Â§6.2, Doc 5 Â§6 |

### 6.2 Steps

#### Step 1: Builder Identifies Scope Change

**Role:** Builder
**Phase:** Build [Doc 6 Â§3.5]

While implementing payment processing (task T003), the Builder discovers that the payment gateway requires PCI DSS compliance for tokenization â€” a requirement not captured in the original TSC.

The Builder escalates to the Orchestrator [Doc 2 Â§7]: "PCI DSS compliance for card tokenization is required by the payment gateway. This is not covered by existing TSC."

**Checkpoint âœ“** The Builder has escalated rather than making scope decisions unilaterally [Doc 2 Â§4, Builder constraints].

---

#### Step 2: Orchestrator Records Scope Change

**Role:** Orchestrator
**Phase:** Build â†’ Think (re-entry) [Doc 6 Â§3.2, re-entry for scope changes]

The Orchestrator records the scope change in `scope-changes.yml` [Doc 5 Â§6]:

```yaml
changes:
  - id: "SC001"
    timestamp: "2025-07-22T10:30:00Z"
    source: "builder_escalation"
    summary: "Payment gateway requires PCI DSS compliance for card tokenization. Not captured in original TSC."
    action: "approved"
    affected_tsc_ids: []  # new criteria will be added
    affected_work_item_ids: ["T003"]
    resolution_notes: "Approved. New TSC criteria to be added for PCI compliance. T003 scope to be expanded and new tasks created."
```

**Artifact â†’ `runs/.../scope-changes.yml`** â€” Updated [Doc 5 Â§6].
**Event â†’ `events/directive-...jsonl`** â€” `scope_change` event with `action: approved` [Doc 9 Â§5.4].

**Checkpoint âœ“** Scope change recorded with all required fields. `scope_change` event logged with severity `warn` [Doc 9 Â§5.4].

---

#### Step 3: Update TSC

**Role:** Orchestrator
**Command:** `edikt:tsc` [Doc 8 Â§2.2]

Following the scope change sequence [Doc 8 Â§3.4]:

```
run_id: "2025-07-20-payment-gateway"
mode: update
scope_change_ref: "SC001"
```

Add new criteria:

```yaml
  - id: "TSC006"
    statement: "Card tokenization uses a PCI DSS Level 1 certified tokenization provider."
    outcome_ref: "OC1"
    category: "compliance"
    priority: must_have
    status: pending

  - id: "TSC007"
    statement: "No raw card numbers are stored, logged, or transmitted by application code."
    outcome_ref: "OC1"
    category: "compliance"
    priority: must_have
    status: pending
```

**Artifact â†’ `runs/.../tsc.yml`** â€” New revision with added criteria.
**Event â†’** `tsc_changed` event [Doc 9 Â§5.3] with `change_type: criteria_added`, referencing `SC001`.

**Checkpoint âœ“** TSC revision incremented. New criteria reference the scope change. Existing criteria are unchanged.

---

#### Step 4: Update Binding Standard

**Role:** Orchestrator
**Command:** `edikt:bind` [Doc 8 Â§2.3]

```
run_id: "2025-07-20-payment-gateway"
mode: update
```

Add verification methods for the new TSC criteria:

```yaml
  - tsc_id: "TSC006"
    verification_method: "content_check"
    details: "Verify payment integration configuration references a PCI DSS Level 1 certified provider. Cross-reference provider name against the PCI Council's list of validated service providers."
    applicable_work_items: ["T003", "T009"]

  - tsc_id: "TSC007"
    verification_method: "content_check"
    details: "Search codebase for raw card number patterns (regex for 13-19 digit sequences). Verify logging configuration excludes payment fields. Review data flow diagram."
    applicable_work_items: ["T003", "T010"]
```

**Artifact â†’ `runs/.../binding-standard.yml`** â€” New revision.

**Checkpoint âœ“** Binding Standard revision incremented. New criteria have verification mappings. Existing mappings are unchanged.

---

#### Step 5: Extend Plan

**Role:** Orchestrator
**Command:** `edikt:plan` [Doc 8 Â§2.4]

```
run_id: "2025-07-20-payment-gateway"
mode: extend
scope_change_ref: "SC001"
```

Create new tasks to cover the new TSC criteria:

- **T009** (Task): Integrate PCI-certified tokenization provider.
- **T010** (Task): Audit codebase for raw card number exposure.

Update T003's acceptance criteria to incorporate the PCI requirement.

**Artifact â†’ `.beads/backlog/tasks/T009.jsonl`** â€” New task [Doc 4 Â§4.3].
**Artifact â†’ `.beads/backlog/tasks/T010.jsonl`** â€” New task.
**Artifact â†’ `.beads/backlog/tasks/T003.jsonl`** â€” Updated (new line appended with revised acceptance criteria) [Doc 4 Â§6].

**Checkpoint âœ“** New tasks meet DoR [Doc 3 Â§2]. T003's updated acceptance criteria include PCI compliance. Dependencies between T009, T010, and T003 are declared.

---

#### Step 6: Resume Build â†’ Verify â†’ Learn

The run resumes the normal flow [Doc 8 Â§3.4]:

1. Builder completes T009, T010, and the updated T003.
2. Verifier verifies each against the updated Binding Standard.
3. New TSC criteria (TSC006, TSC007) are verified through the new tasks.

**Checkpoint âœ“** All tasks including new ones are `done`. All TSC criteria including TSC006 and TSC007 have `pass` verdicts.

---

#### Step 7: Certify with Scope Change Audit

**Role:** Orchestrator
**Command:** `edikt:certify` [Doc 8 Â§2.7]

The certification artifact [Doc 5 Â§7] records:

- The scope change (SC001) and its resolution.
- All criteria including those added post-scope-change.
- Full traceability from scope change â†’ TSC update â†’ new tasks â†’ verification.

**Checkpoint âœ“** Certification references SC001. All criteria (original and added) show `passed`.

### 6.3 Expected Final State

| Artifact | Path | Status |
|---|---|---|
| Scope changes | `runs/.../scope-changes.yml` | SC001 recorded with `approved` action |
| TSC | `runs/.../tsc.yml` | Revised; TSC006 + TSC007 added, all `passed` |
| Binding Standard | `runs/.../binding-standard.yml` | Revised; mappings for TSC006 + TSC007 added |
| New tasks | `.beads/backlog/tasks/T009.jsonl`, `T010.jsonl` | `done` |
| Updated task | `.beads/backlog/tasks/T003.jsonl` | `done` (revised scope) |
| Directive events | `events/directive-...jsonl` | `scope_change` event + phase transitions |
| Certification | `runs/.../certification.yml` | Issued with scope change audit trail |

### 6.4 What This Runbook Validates

- The scope change sequence [Doc 8 Â§3.4] executes correctly: record â†’ TSC update â†’ Binding Standard update â†’ plan extend â†’ resume.
- TSC evolution preserves existing criteria while adding new ones [Doc 5 Â§4].
- Binding Standard update is additive [Doc 5 Â§5].
- Plan extension creates new tasks without disturbing existing ones [Doc 8 Â§2.4].
- `scope_change` events are emitted with correct payloads [Doc 9 Â§5.4].
- Scope changes are traceable through the full artifact chain.
- Builder escalation protocol works correctly [Doc 2 Â§7].

---

## 7. Runbook 5: Post-Mortem â†’ Lessons â†’ Compaction

**Scenario:** After a completed run that experienced difficulties (verification failures, a scope change, and a near-miss), the Orchestrator conducts a thorough post-mortem using the `post-incident` council workflow, captures lessons learned, and executes the compaction protocol.

**Illustrative Values:**

| Value | Example |
|---|---|
| `run_id` | `2025-07-25-search-reindex` |
| Mode | Full |
| Council | `operations-council` (or applicable council with `post-incident` workflow) |
| Workflow | `post-incident` |
| Session ID | `operations-council-001` |
| Learn action | `full` |

### 7.1 Preconditions

| # | Condition | Reference |
|---|---|---|
| P1 | A full governance run has completed: all tasks are `done`, all TSC criteria are `passed`, certification has been issued. | Doc 6 Â§3.7, Doc 8 Â§2.7 |
| P2 | The run experienced notable events: at least one verification failure + remediation cycle, and/or a scope change. | (Scenario premise) |
| P3 | A council with the `post-incident` workflow exists. | Doc 7 Â§2, Â§3 |
| P4 | Event logs exist for the run: `events/directive-...jsonl`, `events/verify-...jsonl`, and optionally `events/council-...jsonl`. | Doc 9 Â§4 |

### 7.2 Steps

#### Step 1: Orchestrator Initiates Post-Mortem

**Role:** Orchestrator
**Phase:** Learn [Doc 6 Â§3.7]

The Orchestrator reviews the run's history by examining:

- The event logs for verification failures and remediation cycles.
- The scope change records.
- The certification artifact for any deferred criteria or exceptions.
- The time and effort spent on remediation vs. original estimates.

The Orchestrator determines that a structured post-mortem would be valuable because:

- T004 failed verification twice before passing (remediation loop nearly triggered escalation at the 3rd failure threshold [Doc 3 Â§7.2]).
- A scope change (SC001) was discovered late and could have been anticipated.

**Checkpoint âœ“** Orchestrator has reviewed event logs and identified specific incidents to examine.

---

#### Step 2: Council Deliberation â€” Post-Incident Review

**Role:** Orchestrator
**Command:** `edikt:council` [Doc 8 Â§2.5]

```
run_id: "2025-07-25-search-reindex"
council: "operations-council"
workflow: "post-incident"
session_id: "operations-council-001"
question: "What went wrong during the search reindex run, and how do we prevent similar issues in future runs?"
context: |
  Run summary:
  - T004 failed verification twice due to incomplete index mapping configuration.
  - SC001 added mid-build when we discovered the search index requires explicit field mappings for nested objects.
  - Total remediation cost: ~2 days of additional work.
  Key events: [relevant event log excerpts]
```

The post-incident workflow [Doc 7 Â§3] proceeds through its rounds. The council examines:

- Root causes of the T004 verification failures.
- Whether SC001 could have been detected in the Think or Plan phases.
- Process improvements for future runs.

**Artifact â†’ `runs/.../council-outputs/operations-council-001.yml`** â€” Post-incident council output [Doc 7 Â§4].
**Event â†’ `events/council-...jsonl`** â€” `council_round` and `council_verdict` events.

The council output includes:

- **Verdict:** Findings and recommendations.
- **Dissent log:** Any disagreements about root causes or recommendations.
- **TSC recommendations:** Suggestions for future runs (not modifying the current run's TSC, which is already certified).

**Checkpoint âœ“** Council output exists with post-incident analysis. Events logged.

---

#### Step 3: Capture Lessons Learned

**Role:** Orchestrator
**Command:** `edikt:learn` [Doc 8 Â§2.8]

```
run_id: "2025-07-25-search-reindex"
action: full
```

The `edikt:learn` command with `action: full` executes both lessons capture and compaction [Doc 8 Â§2.8].

**Lessons captured include:**

1. **From the council's findings:** Process improvements, TSC recommendations for future runs.
2. **From the remediation cycle:** T004's failure pattern suggests the verifier recipe for index mapping tasks needs more explicit precondition checks.
3. **From the scope change:** Nested object handling should be part of a standard checklist for search index work.

Lessons are recorded as:

- An ADR (Architectural Decision Record) in `governance/decisions/` if the lessons represent a durable process decision [Doc 1 Â§6.2].
- Updates to compaction snapshots [Doc 4 Â§11].

**Artifact â†’ `governance/decisions/ADR-NNNN-search-index-checklist.md`** â€” Decision to add search index checklist to future TSC templates.

**Checkpoint âœ“** Lessons are recorded in durable artifacts, not just in the conversation. Future runs can discover these lessons during their Observe phase [Doc 6 Â§3.1].

---

#### Step 4: Execute Compaction

**Role:** Orchestrator (as part of `edikt:learn` with `action: full`)

The compaction protocol [Doc 4 Â§11] archives completed work items:

1. Work items in `done` status are compacted into a summary snapshot.
2. The full JSONL history of each work item is preserved (append-only).
3. A compaction snapshot provides a human-readable summary of the completed work [Doc 4 Â§11].

**Artifact â†’ `.beads/snapshots/`** â€” Compaction snapshot(s) [Doc 4 Â§11].

**Checkpoint âœ“** Compaction snapshots exist. Original `.jsonl` files are preserved (append-only, never deleted).

---

#### Step 5: Generate Summary Event File (Optional)

**Role:** Orchestrator

As part of post-run cleanup, the Orchestrator may generate a summary event file [Doc 9 Â§8.4]:

```
Path: events/summary-2025-07-25-search-reindex.jsonl
```

This file contains a curated subset of the full event logs: key phase transitions, verification verdicts, council verdicts, the scope change, and the certification event.

**Artifact â†’ `events/summary-2025-07-25-search-reindex.jsonl`** [Doc 9 Â§8.4].

**Checkpoint âœ“** Summary file exists and contains milestone events. The full event logs are retained alongside it.

---

#### Step 6: Human Stakeholder Review

**Role:** Human Stakeholder [Doc 2 Â§8]

The Orchestrator presents the post-mortem findings to the Human Stakeholder:

- Council analysis and recommendations.
- Lessons learned and the resulting ADR.
- Certification artifact confirming the run's successful completion despite difficulties.

The Human Stakeholder may:

- Accept the findings.
- Request additional analysis.
- Direct process changes based on the lessons.

**Checkpoint âœ“** Human Stakeholder has reviewed the post-mortem output. Any additional directives are recorded.

### 7.3 Expected Final State

| Artifact | Path | Status |
|---|---|---|
| Council output | `runs/.../council-outputs/operations-council-001.yml` | Post-incident analysis complete |
| ADR | `governance/decisions/ADR-NNNN-...md` | Process improvement recorded |
| Compaction snapshots | `.beads/snapshots/` | Completed work archived |
| Summary events | `events/summary-...jsonl` | Key milestones extracted |
| Full event logs | `events/directive-...jsonl`, `events/verify-...jsonl`, `events/council-...jsonl` | Retained in full |

### 7.4 What This Runbook Validates

- The Learn phase captures durable lessons, not ephemeral notes [Doc 6 Â§3.7].
- Post-incident council workflow operates correctly post-certification [Doc 7 Â§3].
- `edikt:learn` with `action: full` performs both lessons and compaction [Doc 8 Â§2.8].
- Compaction protocol archives without destroying history [Doc 4 Â§11].
- Summary event files provide quick run reconstruction [Doc 9 Â§8.4].
- ADRs are created in the correct location [Doc 1 Â§6.2].
- Lessons feed forward: future runs can discover them in Observe phase [Doc 6 Â§3.1].

---

## 8. Cross-Runbook Coverage Verification

The following checklist confirms that all specifications from Documents 1â€“9 are exercised at least once across the five runbooks.

### 8.1 Command Coverage

| Command | Runbook(s) |
|---|---|
| `edikt:start` | RB1 (Step 4), RB2 (Step 1) |
| `edikt:tsc` (create) | RB1 (Step 5), RB2 (Step 3) |
| `edikt:tsc` (update) | RB2 (Step 5), RB4 (Step 3) |
| `edikt:bind` (create) | RB1 (Step 6), RB2 (Step 6) |
| `edikt:bind` (update) | RB4 (Step 4) |
| `edikt:plan` (create) | RB1 (Step 7), RB2 (Step 7) |
| `edikt:plan` (extend) | RB4 (Step 5) |
| `edikt:council` | RB2 (Step 4), RB5 (Step 2) |
| `edikt:verify` | RB1 (Step 8), RB2 (Step 8), RB3 (Steps 1â€“5) |
| `edikt:certify` | RB2 (Step 9), RB3 (Step 7), RB4 (Step 7) |
| `edikt:learn` | RB1 (Step 8), RB2 (Step 8), RB3 (Step 6), RB5 (Step 3) |

### 8.2 Governance Mode Coverage

| Mode | Runbook(s) |
|---|---|
| Ungoverned | RB1 (Steps 1â€“2) |
| Light | RB1 (Steps 4â€“8) |
| Full | RB2, RB3, RB4, RB5 |

### 8.3 Phase Coverage

| Phase | Runbook(s) |
|---|---|
| Observe | RB1 (Steps 1, 3, 4), RB2 (Step 1) |
| Think | RB2 (Steps 2â€“5), RB4 (Step 2â€“4) |
| Plan | RB1 (Step 7), RB2 (Step 7), RB4 (Step 5) |
| Build | RB1 (Step 8), RB2 (Step 8), RB4 (Steps 1, 6) |
| Execute | RB2 (Step 8), RB4 (Step 6) |
| Verify | RB1 (Step 8), RB2 (Step 8), RB3 (Steps 1â€“5) |
| Learn | RB2 (Step 8), RB3 (Step 6), RB5 (Steps 1â€“5) |

### 8.4 Event Type Coverage

| Event Type | Runbook(s) |
|---|---|
| `phase_transition` | RB1, RB2, RB3, RB4, RB5 |
| `tsc_created` | RB1 (Step 5), RB2 (Step 3) |
| `tsc_changed` | RB2 (Step 5), RB4 (Step 3) |
| `scope_change` | RB4 (Step 2) |
| `council_round` | RB2 (Step 4), RB5 (Step 2) |
| `council_verdict` | RB2 (Step 4), RB5 (Step 2) |
| `verify_result` | RB1 (Step 8), RB2 (Step 8), RB3 (Steps 1â€“5) |
| `certification_issued` | RB2 (Step 9), RB3 (Step 7), RB4 (Step 7) |

### 8.5 Artifact Schema Coverage

| Schema | Runbook(s) |
|---|---|
| `target-state.yml` | RB2 (Steps 1â€“2) |
| `tsc.yml` | RB1 (Step 5), RB2 (Step 3), RB4 (Step 3) |
| `binding-standard.yml` | RB1 (Step 6), RB2 (Step 6), RB4 (Step 4) |
| `scope-changes.yml` | RB4 (Step 2) |
| `certification.yml` | RB2 (Step 9), RB3 (Step 7), RB4 (Step 7) |
| Council output | RB2 (Step 4), RB5 (Step 2) |
| Beads entities (JSONL) | RB1 (Step 7), RB2 (Step 7), RB4 (Step 5) |
| Compaction snapshots | RB5 (Step 4) |

### 8.6 Council Workflow Coverage

| Workflow | Runbook(s) |
|---|---|
| `option_evaluation` | RB2 (Step 4) |
| `post_incident` | RB5 (Step 2) |

> **Note:** The remaining workflows (`quick_check`, `full_debate`, `design_review`, `risk_assessment`) are defined in the Council Module Spec [Doc 7 Â§3] but are not exercised in these runbooks. They follow the same invocation pattern as `option_evaluation` â€” the command interface (`edikt:council`) and event schemas are identical. Coverage of `option_evaluation` and `post_incident` validates the command mechanics; the remaining workflows differ only in round structure and output details.

---

## 9. Validation Checklist

This document satisfies its acceptance criteria if:

- [ ] Runbooks exist for all five scenarios: (1) ungoverned â†’ light escalation, (2) full governance + council option evaluation, (3) verification â†’ certification, (4) scope change with TSC evolution, (5) post-mortem â†’ lessons â†’ compaction
- [ ] Every runbook defines: preconditions, step-by-step instructions, expected artifacts at each step, verification checkpoints, and expected final state
- [ ] Every step references the specification it exercises (Document number and section)
- [ ] An agent unfamiliar with EDIKT can follow any runbook and produce the correct artifacts without inventing structure
- [ ] All commands from the Command Catalog (Doc 8) are exercised at least once across the runbook set (Â§8.1)
- [ ] All governance modes are exercised: ungoverned, light, full (Â§8.2)
- [ ] All seven phases are exercised: observe, think, plan, build, execute, verify, learn (Â§8.3)
- [ ] All eight event types are exercised (Â§8.4)
- [ ] All artifact schemas from the Artifact Schema Catalog (Doc 5) are exercised (Â§8.5)
- [ ] The traceability matrix (Â§2) maps every runbook to the document sections it exercises, and all Documents 1â€“9 have at least one section exercised
