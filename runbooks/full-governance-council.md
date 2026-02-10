# Runbook 2: Full Governance + Council Option Evaluation

**Reference:** Operational Runbooks (Doc 10) Section 4
**Location:** `runbooks/full-governance-council.md`

This runbook covers the end-to-end full governance lifecycle with council deliberation using the option-evaluation workflow. It exercises all seven phases of the Observe-Think-Plan-Build-Execute-Verify-Learn cycle, demonstrates council-driven architectural decision-making, and concludes with certification. The illustrative scenario is a high-stakes storage migration from PostgreSQL, where the architecture council evaluates multiple backend options.

---

## Prerequisites

Before starting this runbook, ensure:

- The EDIKT scaffold exists in the repository (`edikt/` directory with required subdirectories) [Doc 1 SS6.1].
- `AGENTS.md` is present at the repository root [Doc 2 SS1].
- Governance standards exist in `governance/standards/` (`dor.md`, `dod.md`, `verifier-rubric.md`) [Doc 3 SS1].
- Templates exist in `edikt/directive/templates/` [Doc 1 SS6.1, Doc 5 SS2].
- Council definition exists: `edikt/deliberation/councils/architecture-council/council.yml` with at least `min_personas` persona files and one tension pair [Doc 7 SS2, SS5, SS6].
- Workflow definition exists: `edikt/deliberation/workflows/option-evaluation.yml` [Doc 7 SS3.4].
- The `option-evaluation` workflow is listed in the council's `applicable_workflows` [Doc 7 SS2.2].

---

## Illustrative Values

| Value | Example |
|---|---|
| `run_id` | `2025-07-10-storage-migration` |
| Intent | Migrate primary data store from PostgreSQL to a new storage backend |
| Governance mode | `full` |
| Council | `architecture-council` |
| Workflow | `option-evaluation` |
| Session ID | `architecture-council-001` |
| Options evaluated | DynamoDB, CockroachDB, Vitess |

---

## Step 1: Initialize Full Governance Run (Observe Phase)

**Actor:** Orchestrator
**Phase:** Observe [Doc 6 SS3.1]
**Command:** `edikt:start` [Doc 8 SS2.1]

The Orchestrator receives the intent and determines that a storage migration warrants full governance due to its irreversibility, multi-team impact, and budget implications. The Orchestrator invokes `edikt:start` to initialize the run.

```
edikt:start
  run_id: "2025-07-10-storage-migration"
  governance_mode: full
  intent: "Migrate primary data store from PostgreSQL to a new storage backend"
  scaffold_repo: false
```

**Precondition checks** [Doc 8 SS2.1, PRE-S1 through PRE-S3]:

- EDIKT scaffold exists -- pass.
- No run with this `run_id` exists -- pass.
- `run_id` matches pattern `^\d{4}-\d{2}-\d{2}-[a-z0-9-]+$` -- pass.

**Artifact -> `runs/2025-07-10-storage-migration/`** -- Run directory created [Doc 1 SS6.2].
**Artifact -> `runs/2025-07-10-storage-migration/target-state.yml`** -- Draft with `run_id`, `governance_mode`, and `title` populated; other fields at placeholder values [Doc 8 SS2.1].
**Artifact -> `runs/2025-07-10-storage-migration/tsc.yml`** -- Placeholder with empty `criteria` array [Doc 8 SS2.1].
**Event -> `events/directive-2025-07-10-storage-migration.jsonl`** -- First entry: `phase_transition` from `null` to `observe` [Doc 9 SS5.1].

**Checkpoint** Verify all four artifacts exist. `target-state.yml` has `title` and `governance_mode` set. `tsc.yml` has an empty `criteria` array. The directive event log contains exactly one `phase_transition` event.

---

## Step 2: Refine Target State (Observe -> Think)

**Actor:** Orchestrator
**Phase:** Observe -> Think [Doc 6 SS3.1, SS3.2]

The Orchestrator completes the Target State artifact [Doc 5 SS3] by populating context, constraints, assumptions, and desired outcomes:

```yaml
run_id: "2025-07-10-storage-migration"
title: "Primary Data Store Migration"
governance_mode: full
context:
  current_state: >
    Application uses PostgreSQL 14 for all persistent data.
    ~500GB dataset, ~2000 QPS read, ~200 QPS write.
  desired_outcome: >
    Migrate to a storage backend that supports horizontal scaling
    and reduces operational overhead.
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

**Artifact -> `runs/2025-07-10-storage-migration/target-state.yml`** -- Updated from draft to complete [Doc 5 SS3].
**Event -> `events/directive-2025-07-10-storage-migration.jsonl`** -- `phase_transition` from `observe` to `think` [Doc 9 SS5.1].

**Checkpoint** `target-state.yml` has `context`, `outcomes`, and all required fields populated. Every outcome has an `id`, `description`, and `priority`. The phase transition event records `observe -> think`.

---

## Step 3: Extract TSC

**Actor:** Orchestrator
**Phase:** Think [Doc 6 SS3.2]
**Command:** `edikt:tsc` [Doc 8 SS2.2]

The Orchestrator analyzes the Target State and derives binary-testable criteria:

```
edikt:tsc
  run_id: "2025-07-10-storage-migration"
  mode: create
```

Produced criteria:

```yaml
revision: 1
criteria:
  - id: "TSC001"
    statement: >
      The selected storage backend supports horizontal read scaling
      to at least 10x current QPS (20,000 QPS read).
    outcome_ref: "OC1"
    category: "scalability"
    priority: must_have
    status: pending

  - id: "TSC002"
    statement: >
      Migration achieves zero data loss as verified by row-count
      and checksum comparison between source and target.
    outcome_ref: "OC1"
    category: "data-integrity"
    priority: must_have
    status: pending

  - id: "TSC003"
    statement: >
      Cutover read-only downtime does not exceed 5 minutes as
      measured from the application's perspective.
    outcome_ref: "OC2"
    category: "availability"
    priority: must_have
    status: pending

  - id: "TSC004"
    statement: >
      Annual operational cost of the new backend does not exceed
      current PostgreSQL cost plus $50K.
    outcome_ref: "OC2"
    category: "cost"
    priority: must_have
    status: pending

  - id: "TSC005"
    statement: >
      An operational runbook exists covering backup, restore, scaling,
      and incident response for the new backend.
    outcome_ref: "OC3"
    category: "operations"
    priority: should_have
    status: pending
```

**Artifact -> `runs/2025-07-10-storage-migration/tsc.yml`** -- Populated with revision 1 and five criteria [Doc 5 SS4].
**Event -> `events/directive-2025-07-10-storage-migration.jsonl`** -- `tsc_created` event appended [Doc 9 SS5.2].

**Checkpoint** Every criterion has `id`, `statement`, `outcome_ref`, `category`, `priority`, and `status` fields [Doc 5 SS4]. All criteria are binary-testable [Doc 3 SS2, R3]. Every outcome in the Target State has at least one criterion referencing it. No subjective language appears in any criterion statement [Doc 8 SS2.2, POST-T3].

---

## Step 4: Council Deliberation -- Option Evaluation

**Actor:** Orchestrator (convening council)
**Phase:** Think [Doc 6 SS3.2]
**Command:** `edikt:council` [Doc 8 SS2.5]

Before deriving the Binding Standard, the Orchestrator identifies that the choice of storage backend is a multi-option architectural decision best suited for council deliberation. The Orchestrator evaluates the routing table [Doc 7 SS6] and matches RT003 (choice between discrete, comparable alternatives), which recommends the `option-evaluation` workflow.

```
edikt:council
  run_id: "2025-07-10-storage-migration"
  council_name: "architecture-council"
  workflow_id: "option-evaluation"
  session_id: "architecture-council-001"
  question: "Which storage backend should replace PostgreSQL as the primary data store?"
  context: "<contents of target-state.yml and tsc.yml>"
  options:
    - id: "opt-dynamodb"
      label: "Amazon DynamoDB"
      description: "Fully managed NoSQL. Scales horizontally. Pay-per-request pricing."
    - id: "opt-cockroachdb"
      label: "CockroachDB"
      description: "Distributed SQL. PostgreSQL-compatible wire protocol. Self-hosted or managed."
    - id: "opt-vitess"
      label: "Vitess (sharded MySQL)"
      description: "Horizontal scaling for MySQL. Used by YouTube. Requires schema adaptation."
```

**Precondition checks** [Doc 8 SS2.5, PRE-C1 through PRE-C6]:

| # | Check | Result |
|---|---|---|
| PRE-C1 | Run exists and is in think phase | Pass |
| PRE-C2 | Council `architecture-council` exists in `edikt/deliberation/councils/` | Pass [Doc 7 SS2] |
| PRE-C3 | Workflow `option-evaluation` is listed in `applicable_workflows` | Pass [Doc 7 SS3.4] |
| PRE-C4 | Council has >= `min_personas`, all `required_roles`, at least one tension pair | Pass [Doc 7 SS5, SS6] |
| PRE-C5 | Governance mode is `full` | Pass |
| PRE-C6 | `options` has >= 2 entries | Pass (3 entries) |

**Deliberation proceeds per the option-evaluation workflow** [Doc 7 SS3.4]:

| Round | Name | Interaction Model | Purpose |
|---|---|---|---|
| Round 1 | Individual Scoring | Parallel | Each persona independently scores each option against weighted criteria on a 1-5 scale with one-sentence rationale per score. |
| Round 2 | Calibration and Final Scores | Sequential | Personas see all Round 1 scores, may adjust with rationale. Moderator computes weighted averages and produces final ranking. |

If scoring divergence exceeds 2 points on any criterion between any two personas, the moderator calls Round 3 for targeted discussion on the divergent criteria [Doc 7 SS3.4, completion criteria].

**Artifact -> `runs/2025-07-10-storage-migration/council-outputs/architecture-council-001.yml`** -- Council output file [Doc 7 SS4]. Directory created on demand [Doc 1 SS6.2].

The output includes [Doc 7 SS4.1]:

- `verdict.decision`: `"option_id: opt-cockroachdb"` -- CockroachDB selected.
- `verdict.confidence`: `"high"` -- All personas converged after calibration.
- `dissent_log`: One entry from simplicity-advocate preferring DynamoDB for lower operational complexity.
- `workflow_details.scoring_matrix`: Full weighted scores per option per persona [Doc 7 SS4.2].
- `tsc_recommendations`: One recommendation -- "Add criterion for PostgreSQL wire-protocol compatibility to protect existing application code."

**Event -> `events/council-2025-07-10-storage-migration.jsonl`**:

- One `council_round` event per round (2 total, or 3 if divergence triggered Round 3) [Doc 9 SS5.5].
- One `council_verdict` event recording the final outcome [Doc 9 SS5.6].

**Checkpoint** Verify:

- Council output file exists at `runs/2025-07-10-storage-migration/council-outputs/architecture-council-001.yml` and contains all required fields [Doc 7 SS4.1].
- Output includes contributions from at least `min_personas` personas [Doc 8 SS2.5, POST-C2].
- At least one tension pair produced divergent analysis (simplicity-advocate vs. extensibility-architect) [Doc 8 SS2.5, POST-C3].
- Council event log contains `council_round` events for every round and one `council_verdict` event.

---

## Step 5: Process TSC Recommendations (if any)

**Actor:** Orchestrator
**Phase:** Think [Doc 6 SS3.2]

The council recommended adding a PostgreSQL wire-protocol compatibility criterion. The Orchestrator evaluates this recommendation [Doc 7 SS8.2] and determines it is a valid addition.

**Command:** `edikt:tsc` [Doc 8 SS2.2]

```
edikt:tsc
  run_id: "2025-07-10-storage-migration"
  mode: update
```

The Orchestrator adds the new criterion to the TSC:

```yaml
  - id: "TSC006"
    statement: >
      The selected storage backend supports the PostgreSQL wire protocol,
      allowing existing application queries to run without rewriting.
    outcome_ref: "OC1"
    category: "compatibility"
    priority: must_have
    status: pending
```

**Artifact -> `runs/2025-07-10-storage-migration/tsc.yml`** -- Revision incremented to 2. New criterion TSC006 added. Existing criteria TSC001-TSC005 unchanged.
**Event -> `events/directive-2025-07-10-storage-migration.jsonl`** -- `tsc_changed` event with `change_type: criteria_added` [Doc 9 SS5.3].

**Checkpoint** TSC revision is now 2. TSC006 exists with all required fields. Existing criteria are unchanged. A `tsc_changed` event is logged referencing the council recommendation as the trigger. If no recommendations were made by the council, this step is skipped.

---

## Step 6: Derive Binding Standard

**Actor:** Orchestrator
**Phase:** Think [Doc 6 SS3.2]
**Command:** `edikt:bind` [Doc 8 SS2.3]

```
edikt:bind
  run_id: "2025-07-10-storage-migration"
  mode: create
```

The Binding Standard maps each TSC criterion to specific verification methods, informed by the council's verdict (CockroachDB was selected):

```yaml
revision: 1
source_tsc_revision: 2
criteria_mappings:
  - tsc_id: "TSC001"
    verification_method: "content_check"
    details: >
      Review CockroachDB cluster configuration. Verify node count and
      topology support 20,000+ QPS read. Cross-reference with load
      test results artifact.
    applicable_work_items: ["T001", "T002"]

  - tsc_id: "TSC002"
    verification_method: "content_check"
    details: >
      Compare row counts and checksums between PostgreSQL source and
      CockroachDB target after migration. Verify migration validation
      report artifact shows zero discrepancies.
    applicable_work_items: ["T005"]

  - tsc_id: "TSC003"
    verification_method: "manual_review"
    details: >
      Review cutover execution log. Verify the elapsed time between
      entering read-only mode and resuming normal operations is <= 5 minutes.
    applicable_work_items: ["T007"]

  - tsc_id: "TSC004"
    verification_method: "content_check"
    details: >
      Review cost projection artifact. Compare projected annual
      CockroachDB operational cost against current PostgreSQL cost + $50K ceiling.
    applicable_work_items: ["T001"]

  - tsc_id: "TSC005"
    verification_method: "content_check"
    details: >
      Verify operational runbook artifact exists and covers: backup,
      restore, horizontal scaling, and incident response procedures.
    applicable_work_items: ["T008"]

  - tsc_id: "TSC006"
    verification_method: "content_check"
    details: >
      Run existing application test suite against CockroachDB endpoint.
      Verify all queries execute without wire-protocol errors.
    applicable_work_items: ["T003"]
```

**Artifact -> `runs/2025-07-10-storage-migration/binding-standard.yml`** -- Created with revision 1 [Doc 5 SS5].
**Artifact -> `runs/2025-07-10-storage-migration/scope-changes.yml`** -- Initialized with empty `changes` array [Doc 8 SS2.3].
**Event -> `events/directive-2025-07-10-storage-migration.jsonl`** -- `phase_transition` to `plan` appended.

**Checkpoint** Every TSC criterion (TSC001-TSC006) has a corresponding entry in the Binding Standard. `source_tsc_revision` matches the current TSC revision (2). `scope-changes.yml` exists (required in full governance) [Doc 3 SS6.2]. Verification methods are specific and actionable, not vague.

---

## Step 7: Plan and Populate Backlog

**Actor:** Orchestrator
**Phase:** Plan [Doc 6 SS3.3]
**Command:** `edikt:plan` [Doc 8 SS2.4]

```
edikt:plan
  run_id: "2025-07-10-storage-migration"
  mode: create
```

The Orchestrator decomposes the work into a Beads entity hierarchy [Doc 4 SS4]:

| Entity | Type | Description | Dependencies |
|---|---|---|---|
| E001 | Epic | Storage Migration | -- |
| S001 | Story | Set up CockroachDB cluster | -- |
| T001 | Task | Provision CockroachDB nodes and configure topology | -- |
| T002 | Task | Configure replication and zone constraints | T001 |
| S002 | Story | Migrate schema and data | S001 |
| T003 | Task | Adapt application schema for CockroachDB compatibility | T001 |
| T004 | Task | Build data migration pipeline | T001, T003 |
| T005 | Task | Execute migration with validation (row counts + checksums) | T004 |
| S003 | Story | Cutover and validation | S002 |
| T006 | Task | Implement dual-write compatibility layer | T003 |
| T007 | Task | Execute cutover with downtime measurement | T005, T006 |
| S004 | Story | Operational readiness | S001 |
| T008 | Task | Write operational runbook (backup, restore, scaling, incident response) | T002 |

Each task must meet Definition of Ready [Doc 3 SS2]: scope is bounded (R1), acceptance criteria are binary-testable (R3), verifier recipe is explicit (R4), dependencies are declared (R5), output artifacts are specified (R6).

**Artifact -> `.beads/backlog/epics/E001.jsonl`** -- Epic entity [Doc 4 SS4.1].
**Artifact -> `.beads/backlog/stories/S001-S004.jsonl`** -- Story entities [Doc 4 SS4.2].
**Artifact -> `.beads/backlog/tasks/T001-T008.jsonl`** -- Task entities [Doc 4 SS4.3].
**Event -> `events/directive-2025-07-10-storage-migration.jsonl`** -- `phase_transition` from `plan` to `build` appended.

**Checkpoint** Verify:

- Every `.jsonl` file exists and the latest line contains a valid Beads entity [Doc 4 SS4.3].
- Every entity has `acceptance_criteria` with binary-testable statements [Doc 3 SS2, R3].
- Every entity has a `verifier_recipe` [Doc 3 SS2, R4].
- Dependencies are declared and the dependency graph has no cycles [Doc 8 SS2.4, POST-P3].
- Every non-deferred TSC criterion is referenced by at least one task's `acceptance_criteria[].tsc_ref` [Doc 8 SS2.4, POST-P1].
- Each task references the current Binding Standard revision [Doc 8 SS2.4, POST-P5].

---

## Step 8: Build -> Execute -> Verify -> Learn Cycle

**Phases:** Build -> Execute -> Verify -> Learn [Doc 6 SS3.5-SS3.7]

For each task, the cycle proceeds as follows:

### 8.1 Build Phase

**Actor:** Builder [Doc 2 SS4]

The Builder executes tasks according to their dependency order. For each task:

1. Orchestrator assigns the task. Status transitions: `ready` -> `in_progress` [Doc 4 SS6].
2. Builder produces the output artifacts specified in the task definition.
3. Builder signals completion to the Orchestrator. Status transitions: `in_progress` -> `in_review` [Doc 4 SS6].

The Builder must stay within the declared scope [Doc 2 SS4]. If the Builder discovers something outside scope, the Builder escalates to the Orchestrator rather than making scope decisions unilaterally [Doc 2 SS7].

### 8.2 Verify Phase

**Actor:** Verifier [Doc 2 SS5]
**Command:** `edikt:verify` [Doc 8 SS2.6]

For each task in `in_review` status:

```
edikt:verify
  run_id: "2025-07-10-storage-migration"
  work_item_id: "T001"
  is_remediation: false
```

The Verifier follows the Verification Procedure [Doc 3 SS4.2]:

1. **Intake:** Receive the task's acceptance criteria, verifier recipe, and Binding Standard reference.
2. **Precondition check:** All output artifacts exist (criterion D1).
3. **Per-criterion evaluation:** Execute verifier recipe for each acceptance criterion. Produce a `pass` or `fail` verdict with evidence.
4. **Aggregate verdict:** If all criteria pass, the task passes. If any fail, the task fails.
5. **Record results:** Log `verify_result` events to `events/verify-2025-07-10-storage-migration.jsonl` [Doc 9 SS5.7].

Separation of duties applies: the Verifier must be distinct from the Builder for each task [Doc 2 SS5, Doc 3 SS3.1 D5].

If a task fails verification:

1. The Orchestrator creates a remediation task or directs the Builder to fix the specific failure [Doc 3 SS7].
2. The Builder applies the fix.
3. The task returns to `in_review`.
4. The Verifier re-verifies with `is_remediation: true`.

If a task passes: status transitions to `done` [Doc 4 SS6].

### 8.3 Event Logging During Build -> Verify

For each verified task, the following events are produced:

- `phase_transition` events as phases change [Doc 9 SS5.1].
- `verify_result` events per acceptance criterion with `pass`/`fail`, evidence, and remediation instructions if applicable [Doc 9 SS5.7].

### 8.4 Learn Phase (Iterative)

After all tasks in a given iteration complete, the Orchestrator invokes `edikt:learn`:

```
edikt:learn
  run_id: "2025-07-10-storage-migration"
  action: full
```

This captures lessons learned, updates TSC statuses to reflect verification outcomes, and executes compaction on eligible entities [Doc 8 SS2.8, Doc 4 SS11].

**Checkpoint** All eight tasks (T001-T008) are in `done` status. `events/verify-2025-07-10-storage-migration.jsonl` contains `verify_result` entries for every acceptance criterion across all tasks. Lessons are captured. Compaction snapshots exist for eligible entities.

---

## Step 9: Certification

**Actor:** Orchestrator
**Phase:** Learn [Doc 6 SS3.7]
**Command:** `edikt:certify` [Doc 8 SS2.7]

```
edikt:certify
  run_id: "2025-07-10-storage-migration"
  allow_exceptions: true
```

The `allow_exceptions: true` parameter permits certification even if the `should_have` criterion TSC005 (operational runbook) has been deferred, provided all `must_have` criteria pass [Doc 8 SS2.7].

**Precondition checks** [Doc 8 SS2.7, PRE-CE1 through PRE-CE7]:

| # | Check | Result |
|---|---|---|
| PRE-CE1 | Run exists | Pass |
| PRE-CE2 | All `must_have` criteria (TSC001-TSC004, TSC006) have `passed` verification | Pass |
| PRE-CE3 | No criteria have `failed` status | Pass |
| PRE-CE4 | (Skipped because `allow_exceptions` is `true`) | -- |
| PRE-CE5 | If TSC005 is deferred: deferral rationale is documented | Pass |
| PRE-CE6 | All backlog items in terminal state (`done`) | Pass |
| PRE-CE7 | Learn phase exit criteria met | Pass |

The certification artifact [Doc 5 SS7] records:

```yaml
run_id: "2025-07-10-storage-migration"
certification_status: "certified_with_exceptions"
timestamp: "2025-07-28T16:00:00Z"
criteria_results:
  - tsc_id: "TSC001"
    final_status: passed
    evidence_ref: "events/verify-2025-07-10-storage-migration.jsonl#evt-...-012"
  - tsc_id: "TSC002"
    final_status: passed
    evidence_ref: "events/verify-2025-07-10-storage-migration.jsonl#evt-...-018"
  - tsc_id: "TSC003"
    final_status: passed
    evidence_ref: "events/verify-2025-07-10-storage-migration.jsonl#evt-...-022"
  - tsc_id: "TSC004"
    final_status: passed
    evidence_ref: "events/verify-2025-07-10-storage-migration.jsonl#evt-...-014"
  - tsc_id: "TSC005"
    final_status: deferred
    notes: >
      Operational runbook deferred to follow-up sprint. Deferral approved
      by stakeholder due to team capacity constraints. TSC005 is should_have.
  - tsc_id: "TSC006"
    final_status: passed
    evidence_ref: "events/verify-2025-07-10-storage-migration.jsonl#evt-...-016"
scope_changes: []
council_sessions:
  - session_id: "architecture-council-001"
    verdict: "option_id: opt-cockroachdb"
    confidence: "high"
sign_off:
  - role: orchestrator
    timestamp: "2025-07-28T16:00:00Z"
    approval: true
```

**Artifact -> `governance/certifications/2025-07-10-storage-migration/certification.yml`** -- Certification packet [Doc 5 SS7].
**Artifact -> `governance/certifications/2025-07-10-storage-migration/README.md`** -- Human-readable summary [Doc 8 SS2.7].
**Event -> `events/directive-2025-07-10-storage-migration.jsonl`** -- `certification_issued` event appended [Doc 9 SS5.8].

**Checkpoint** (Final):

- Certification artifact exists at `governance/certifications/2025-07-10-storage-migration/certification.yml` with correct TSC summary.
- All `must_have` criteria show `passed`.
- Deferred criterion TSC005 has documented rationale in `notes` field.
- `certification_issued` event is logged with `certification_status: certified_with_exceptions`.
- The certification directory and README exist.

---

## Expected Final State

| Artifact | Path | Status |
|---|---|---|
| Run directory | `runs/2025-07-10-storage-migration/` | Complete |
| Target State | `runs/.../target-state.yml` | Fully populated |
| TSC | `runs/.../tsc.yml` | Revision 2; all `must_have` passed; TSC005 deferred |
| Binding Standard | `runs/.../binding-standard.yml` | Revision 1 |
| Scope changes | `runs/.../scope-changes.yml` | Exists (empty -- no scope changes occurred) |
| Council output | `runs/.../council-outputs/architecture-council-001.yml` | Complete with scoring matrix |
| Certification | `governance/certifications/2025-07-10-storage-migration/certification.yml` | `certified_with_exceptions` |
| Certification README | `governance/certifications/2025-07-10-storage-migration/README.md` | Exists |
| Beads entities | `.beads/backlog/epics/E001.jsonl`, stories, tasks | All `done` |
| Directive events | `events/directive-2025-07-10-storage-migration.jsonl` | All phase transitions + tsc_created + tsc_changed + certification_issued |
| Council events | `events/council-2025-07-10-storage-migration.jsonl` | 2-3 council_round events + 1 council_verdict |
| Verify events | `events/verify-2025-07-10-storage-migration.jsonl` | All criteria `pass` |
| Compaction snapshots | `.beads/compaction/` | Eligible entities archived |

---

## Event Type Coverage

This runbook exercises the following event types, demonstrating all event types emitted in full governance mode [Doc 9 SS9]:

| Event Type | Step | Log File |
|---|---|---|
| `phase_transition` | Steps 1, 2, 6, 7, 8, 9 | `events/directive-*.jsonl` |
| `tsc_created` | Step 3 | `events/directive-*.jsonl` |
| `tsc_changed` | Step 5 | `events/directive-*.jsonl` |
| `council_round` | Step 4 | `events/council-*.jsonl` |
| `council_verdict` | Step 4 | `events/council-*.jsonl` |
| `verify_result` | Step 8 | `events/verify-*.jsonl` |
| `certification_issued` | Step 9 | `events/directive-*.jsonl` |

---

## What This Runbook Validates

- Full governance exercises all seven phases: Observe, Think, Plan, Build, Execute, Verify, Learn [Doc 6 SS3.1-SS3.7].
- Council option-evaluation workflow produces structured, scored output with weighted totals and rankings [Doc 7 SS3.4, SS4.2].
- Council recommendations (TSC additions) can feed back into TSC updates through the standard `edikt:tsc update` path [Doc 7 SS4.1, `tsc_recommendations`].
- The full artifact set required by full governance is produced [Doc 3 SS6.2].
- Certification with exceptions works correctly -- `should_have` criteria may be deferred with documented rationale while `must_have` criteria must all pass [Doc 8 SS2.7].
- All event types are emitted in full mode [Doc 9 SS9].
- Separation of duties is maintained during verification [Doc 2 SS5].
- Council composition and diversity requirements are validated before deliberation begins [Doc 7 SS5].
- The Binding Standard correctly references the TSC revision that includes council-recommended changes.
