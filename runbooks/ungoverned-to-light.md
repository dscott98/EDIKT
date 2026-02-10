# Runbook 1: Ungoverned to Light Governance Escalation

**Reference:** Operational Runbooks (Doc 10) Section 3
**Location:** `runbooks/ungoverned-to-light.md`

This runbook covers the end-to-end process of receiving an intent in ungoverned mode, beginning work without formal governance artifacts, discovering complexity that triggers escalation, and transitioning to light governance mode. It demonstrates that escalation from ungoverned to light governance is purely additive -- no reformatting of existing work is required -- and that the light governance artifact set is a proper subset of full governance.

---

## Prerequisites

Before starting this runbook, ensure:

- The EDIKT scaffold exists at the project root (`.edikt/`, `governance/`, `runs/` directories) per [Doc 1 Section 6.1].
- At least one agent is available to serve as Orchestrator and at least one as Builder [Doc 2 Section 2].
- The agent understands that ungoverned mode requires NO formal artifacts -- work may proceed immediately [Doc 3 Section 6.1].
- Git is initialized in the project repository.

---

## Step 1: Receive Intent in Ungoverned Mode

**Actor:** Orchestrator
**Purpose:** Accept a user request and determine initial governance mode. In this scenario, the work appears simple enough for ungoverned execution.

### 1.1 Evaluate the Incoming Request

When a user submits a request, the Orchestrator performs a preliminary assessment [Doc 2 Section 3]:

| Factor | Assessment |
|---|---|
| **Estimated scope** | Small -- appears to be a single-file change or minor feature. |
| **Cross-cutting concerns** | None identified at this point. |
| **Verification needs** | Informal review likely sufficient. |
| **Coordination required** | Single agent can handle the work. |

Based on these factors, the Orchestrator determines that ungoverned mode [Doc 3 Section 6.1] is appropriate.

### 1.2 Confirm Ungoverned Mode

The Orchestrator makes an explicit determination:

```
Governance mode: ungoverned
Rationale: Request appears to be a straightforward, single-scope change.
           No cross-agent coordination or formal verification required.
```

Checkpoint: The Orchestrator has assessed the request and selected ungoverned mode. No formal artifacts are created at this point -- this is by design [Doc 3 Section 6].

**Key principle:** In ungoverned mode, there is no run directory, no backlog, no event log, and no formal role separation. The agent simply does the work [Doc 3 Section 6.1].

---

## Step 2: Begin Ungoverned Work

**Actor:** Builder (or any agent, since role separation is not enforced in ungoverned mode)
**Purpose:** Start implementing the requested change without governance overhead.

### 2.1 Start Implementation

The agent begins working directly on the codebase. No commands are invoked, no artifacts are created, and no events are logged. This is intentional -- ungoverned mode exists for simple, low-risk work [Doc 9 Section 4].

```
# Example: Agent begins editing a configuration file
# No edikt commands needed -- just do the work
```

### 2.2 Track Progress Informally

In ungoverned mode, progress tracking is conversational:

- The agent communicates status directly to the user.
- No backlog items, status transitions, or event records exist.
- The agent uses its own judgment about completeness.

Checkpoint: Work has begun in ungoverned mode. No governance artifacts exist. This is the correct state for ungoverned execution.

---

## Step 3: Discover Complexity and Evaluate Escalation Signals

**Actor:** Builder (discovering) / Orchestrator (evaluating)
**Purpose:** Recognize that the work has grown beyond ungoverned scope and assess whether escalation is warranted.

### 3.1 Identify Escalation Triggers

During implementation, the agent encounters one or more escalation signals [Doc 3 Section 6.3]:

| Signal | Example | Threshold |
|---|---|---|
| **Scope expansion** | What appeared to be a single-file change now touches 4 files across 2 modules. | Work spans multiple components or modules. |
| **Dependency discovery** | The change requires a coordinated update to an API contract and its consumers. | Cross-cutting concerns emerge. |
| **Verification complexity** | The change has edge cases that require structured test coverage. | Informal review is insufficient. |
| **Multi-agent coordination** | A second agent is needed to handle a specialized subtask. | More than one agent required. |
| **Risk elevation** | The change affects a production-critical path or security boundary. | Failure impact is non-trivial. |

### 3.2 Builder Signals Escalation Need

The Builder communicates the escalation signal to the Orchestrator [Doc 2 Section 7]:

```
Escalation signal detected:
  Trigger: scope_expansion
  Evidence: Initial request to update config now requires changes to
            4 source files, 2 test files, and 1 API contract.
  Recommendation: Escalate to light governance to track work items
                  and verify outcomes.
```

### 3.3 Orchestrator Confirms Escalation Decision

The Orchestrator evaluates the escalation signal and decides to escalate [Doc 2 Section 3]:

```
Escalation decision:
  From: ungoverned
  To: light
  Rationale: Scope has expanded beyond single-component change.
             Structured tracking will prevent drift and ensure
             all affected files are verified.
```

Checkpoint: Escalation has been decided. The transition from ungoverned to light governance is about to begin. No existing work needs to be reformatted or discarded.

**Key principle:** Escalation from ungoverned to light is purely additive [Doc 3 Section 6.3]. Work already completed remains valid. Governance artifacts are created around the existing work -- they do not replace it.

---

## Step 4: Initialize a Light Governance Run

**Actor:** Orchestrator
**Purpose:** Create the governance scaffold for light mode by invoking `edikt:start`.

### 4.1 Invoke `edikt:start`

The Orchestrator initializes a new governed run [Doc 8 Section 2.1]:

```
edikt:start
  project_name: "widget-config-update"
  governance_mode: light
  intent: "Update widget configuration system to support multi-module
           config inheritance, including API contract changes and
           test coverage."
  escalated_from: ungoverned
  escalation_trigger: scope_expansion
```

### 4.2 Validate Scaffold Creation

The `edikt:start` command creates the minimum directory structure [Doc 1 Section 6.1]:

```
runs/
  RUN-20260209-001/
    target-state.md        # To be populated in Step 5
    binding-standard.md    # To be populated in Step 6
    backlog/               # To be populated in Step 7
    events/
      directive-log.jsonl  # Event log initialized
```

Artifact: `runs/RUN-20260209-001/` directory exists with the above structure.

Event: The following event is appended to `runs/RUN-20260209-001/events/directive-log.jsonl` [Doc 9 Section 4]:

```jsonl
{"event_type":"run_started","run_id":"RUN-20260209-001","governance_mode":"light","timestamp":"2026-02-09T10:00:00Z","escalated_from":"ungoverned","escalation_trigger":"scope_expansion","intent":"Update widget configuration system to support multi-module config inheritance, including API contract changes and test coverage."}
```

Checkpoint: The run directory exists, the event log has been initialized with a `run_started` event, and the governance mode is recorded as `light`.

### 4.3 Understand the Light Governance Artifact Set

Light governance requires a proper subset of full governance artifacts [Doc 3 Section 6.2]:

| Artifact | Light Mode | Full Mode |
|---|---|---|
| Target State (target-state.md) | Required | Required |
| Binding Standard (binding-standard.md) | Required | Required |
| Backlog (backlog/) | Required | Required |
| Event Log (directive-log.jsonl) | Required | Required |
| Detailed DoR per item | Optional | Required |
| Architecture Decision Records | Optional | Required |
| Council deliberation records | Not used | Required |
| Verification rubric per criterion | Simplified | Full rubric |

---

## Step 5: Extract Target State Criteria

**Actor:** Orchestrator
**Purpose:** Define what success looks like for this run by invoking `edikt:tsc`.

### 5.1 Invoke `edikt:tsc`

The Orchestrator extracts Target State Criteria from the intent [Doc 8 Section 2.2], [Doc 5 Section 4]:

```
edikt:tsc
  run_id: RUN-20260209-001
  intent: "Update widget configuration system to support multi-module
           config inheritance, including API contract changes and
           test coverage."
```

### 5.2 Review Generated Criteria

The command produces criteria in `runs/RUN-20260209-001/target-state.md` [Doc 5 Section 3]:

```markdown
# Target State Criteria -- RUN-20260209-001

## TSC-001: Config Inheritance
Multi-module configuration inheritance is implemented such that
child modules inherit and can override parent configuration values.

## TSC-002: API Contract Update
The configuration API contract is updated to expose inheritance
relationships, and all existing consumers pass their test suites.

## TSC-003: Test Coverage
Unit and integration tests cover the new inheritance behavior,
including edge cases for override precedence and missing parent configs.
```

Artifact: `runs/RUN-20260209-001/target-state.md` exists with at least one TSC entry.

Event: A `tsc_extracted` event is appended [Doc 9 Section 4]:

```jsonl
{"event_type":"tsc_extracted","run_id":"RUN-20260209-001","criteria_count":3,"criteria_ids":["TSC-001","TSC-002","TSC-003"],"timestamp":"2026-02-09T10:05:00Z"}
```

Checkpoint: Target state criteria are defined. Each criterion is specific, measurable, and verifiable. The Orchestrator reviews the criteria for completeness before proceeding.

---

## Step 6: Derive Binding Standard

**Actor:** Orchestrator
**Purpose:** Establish the verification contract between Builder and Verifier by invoking `edikt:bind`.

### 6.1 Invoke `edikt:bind`

The Orchestrator derives a Binding Standard from the Target State Criteria [Doc 8 Section 2.3], [Doc 5 Section 5]:

```
edikt:bind
  run_id: RUN-20260209-001
```

### 6.2 Review Generated Binding Standard

The command produces `runs/RUN-20260209-001/binding-standard.md`:

```markdown
# Binding Standard -- RUN-20260209-001

## BS-001 (from TSC-001: Config Inheritance)
Verify: A child module configuration file that specifies a subset of
keys inherits all unspecified keys from its parent module. Override
values in the child take precedence.
Evidence: Test output showing parent values inherited and child
overrides applied.

## BS-002 (from TSC-002: API Contract Update)
Verify: The updated API endpoint returns inheritance metadata in its
response schema. All existing consumer test suites pass without
modification (backward compatibility).
Evidence: API response sample showing inheritance fields. CI test
results for all consumers.

## BS-003 (from TSC-003: Test Coverage)
Verify: Test suite includes at least: (a) basic inheritance,
(b) override precedence, (c) missing parent fallback, (d) circular
inheritance detection.
Evidence: Test file listing with named test cases covering each
scenario. All tests pass.
```

Artifact: `runs/RUN-20260209-001/binding-standard.md` exists with one binding entry per TSC.

Event: A `binding_standard_derived` event is appended [Doc 9 Section 4]:

```jsonl
{"event_type":"binding_standard_derived","run_id":"RUN-20260209-001","binding_count":3,"binding_ids":["BS-001","BS-002","BS-003"],"timestamp":"2026-02-09T10:10:00Z"}
```

Checkpoint: The Binding Standard is the verification contract. It defines exactly what the Verifier will check and what evidence the Builder must produce. Both Builder and Verifier should review and accept this contract before work planning begins.

---

## Step 7: Plan and Populate Backlog

**Actor:** Orchestrator
**Purpose:** Decompose the work into trackable items and populate the backlog by invoking `edikt:plan`.

### 7.1 Invoke `edikt:plan`

The Orchestrator creates the work plan [Doc 8 Section 2.4], [Doc 6 Section 3.3]:

```
edikt:plan
  run_id: RUN-20260209-001
```

### 7.2 Review Generated Backlog

The command populates `runs/RUN-20260209-001/backlog/` [Doc 4 Section 4]:

```
runs/RUN-20260209-001/backlog/
  T001.md   # Implement config inheritance engine
  T002.md   # Update API contract and consumer compatibility
  T003.md   # Write test suite for inheritance behavior
```

Each task file contains at minimum [Doc 4 Section 6]:

```markdown
# T001: Implement Config Inheritance Engine

**Status:** pending
**Assigned to:** Builder
**Criteria:** TSC-001
**Binding:** BS-001
**Dependencies:** none

## Description
Implement the configuration inheritance logic that allows child
modules to inherit and override parent configuration values.

## Acceptance
Per BS-001: child module inherits unspecified keys from parent,
overrides take precedence.
```

Artifact: `runs/RUN-20260209-001/backlog/T001.md`, `T002.md`, and `T003.md` exist, each with status `pending`.

Event: A `plan_created` event is appended [Doc 9 Section 4]:

```jsonl
{"event_type":"plan_created","run_id":"RUN-20260209-001","task_count":3,"task_ids":["T001","T002","T003"],"timestamp":"2026-02-09T10:15:00Z"}
```

### 7.3 Incorporate Prior Ungoverned Work

Because this run was escalated from ungoverned mode, work already completed must be acknowledged [Doc 3 Section 6.3]:

1. Review what was accomplished in ungoverned mode before escalation.
2. If any ungoverned work corresponds to a backlog task, update that task's status to reflect progress (e.g., `in_progress` with a note about prior work).
3. Do NOT reformat or discard ungoverned work. The escalation is additive.

```
# Example: If the config inheritance engine was partially built
# during ungoverned mode, update T001:
T001 status: in_progress
Note: "Partial implementation completed during ungoverned phase.
       Config file parsing and parent lookup implemented.
       Remaining: override precedence logic and fallback handling."
```

Checkpoint: The backlog is populated, prior ungoverned work is acknowledged, and all tasks have clear assignments and criteria references.

---

## Step 8: Build, Verify, Learn Cycle

**Actor:** Builder (build), Verifier (verify), Orchestrator (learn)
**Purpose:** Execute the light governance work cycle for each backlog item.

### 8.1 Build Phase -- Execute a Task

**Actor:** Builder

The Builder picks up a task and begins implementation [Doc 6 Section 3.5], [Doc 2 Section 4]:

```
# Builder works on T001: Implement Config Inheritance Engine
# Status transition: pending -> in_progress
```

Event: A `status_changed` event is appended [Doc 9 Section 4]:

```jsonl
{"event_type":"status_changed","run_id":"RUN-20260209-001","entity_id":"T001","from_status":"pending","to_status":"in_progress","timestamp":"2026-02-09T10:20:00Z"}
```

The Builder implements the change, produces the required artifacts, and prepares evidence for verification per BS-001.

When the Builder considers the task complete:

```
# Builder marks T001 ready for review
# Status transition: in_progress -> in_review
```

Event:

```jsonl
{"event_type":"status_changed","run_id":"RUN-20260209-001","entity_id":"T001","from_status":"in_progress","to_status":"in_review","timestamp":"2026-02-09T11:30:00Z"}
```

### 8.2 Verify Phase -- Verify a Task

**Actor:** Verifier (must be a different agent than the Builder, per separation of duties [Doc 2 Section 5])

The Verifier invokes `edikt:verify` to assess the completed task [Doc 8 Section 2.6]:

```
edikt:verify
  run_id: RUN-20260209-001
  entity_id: T001
  binding_id: BS-001
```

The Verifier checks the work against the Binding Standard:

| Check | Result |
|---|---|
| Child module inherits unspecified keys from parent | Pass |
| Override values in child take precedence | Pass |
| Evidence: test output provided | Pass |

Verdict: **pass** (binary -- no partial passes allowed [Doc 3 Section 4.1])

Event: A `verify_result` event is appended [Doc 9 Section 4]:

```jsonl
{"event_type":"verify_result","run_id":"RUN-20260209-001","entity_id":"T001","binding_id":"BS-001","verdict":"pass","evidence":"Test output confirms inheritance and override behavior.","timestamp":"2026-02-09T11:45:00Z"}
```

Status transition:

```jsonl
{"event_type":"status_changed","run_id":"RUN-20260209-001","entity_id":"T001","from_status":"in_review","to_status":"done","timestamp":"2026-02-09T11:45:00Z"}
```

### 8.3 Repeat for Remaining Tasks

Repeat Steps 8.1 and 8.2 for T002 and T003. Each task follows the same build-verify cycle:

1. Builder transitions task from `pending` to `in_progress`.
2. Builder implements and transitions to `in_review`.
3. Verifier invokes `edikt:verify` with the corresponding binding ID.
4. On pass: task transitions to `done`.
5. On fail: task returns to `in_progress` for remediation (see [Doc 3 Section 7] for remediation protocol).

### 8.4 Learn Phase -- Capture Run Lessons

**Actor:** Orchestrator

After all tasks are verified, invoke `edikt:learn` to capture lessons [Doc 8 Section 2.8], [Doc 6 Section 3.7]:

```
edikt:learn
  run_id: RUN-20260209-001
  action: full
```

This produces lessons-learned artifacts documenting:

- What went well in the run.
- What prompted the escalation from ungoverned to light.
- Whether the light governance level was appropriate or if further escalation was needed.
- Recommendations for future similar work.

Event:

```jsonl
{"event_type":"learn_completed","run_id":"RUN-20260209-001","lessons_count":2,"timestamp":"2026-02-09T14:00:00Z"}
```

Checkpoint: All tasks are `done`, verification events exist for each task, and lessons have been captured.

---

## Step 9: Validate the Completed Escalation

**Actor:** Orchestrator
**Purpose:** Confirm that the ungoverned-to-light escalation produced a valid, complete governed run.

### 9.1 Final Artifact Inventory

Verify the following artifacts exist [Doc 3 Section 6.2]:

| Artifact | Path | Required |
|---|---|---|
| Run directory | `runs/RUN-20260209-001/` | Yes |
| Target State | `runs/RUN-20260209-001/target-state.md` | Yes |
| Binding Standard | `runs/RUN-20260209-001/binding-standard.md` | Yes |
| Backlog tasks | `runs/RUN-20260209-001/backlog/T001.md` ... | Yes |
| Event log | `runs/RUN-20260209-001/events/directive-log.jsonl` | Yes |

### 9.2 Final Event Inventory

Verify the event log contains the minimum required events for a light governance run [Doc 9 Section 4]:

| Event Type | Count | Purpose |
|---|---|---|
| `run_started` | 1 | Run initialization with escalation metadata |
| `tsc_extracted` | 1 | Target State Criteria defined |
| `binding_standard_derived` | 1 | Binding Standard created |
| `plan_created` | 1 | Backlog populated |
| `status_changed` | >= 6 | At least 2 transitions per task (pending to in_progress, in_progress to in_review or done) |
| `verify_result` | >= 3 | One verification per task |
| `learn_completed` | 1 | Lessons captured |

### 9.3 Confirm Additive Nature of Escalation

Verify that:

- No ungoverned-phase work was discarded or reformatted during escalation.
- The governance artifacts were created around the existing work.
- The light governance artifact set is a proper subset of what full governance would require (no ADR directory required, no council records, no detailed DoR per item).

Checkpoint: The escalation is complete. The run is valid under light governance rules. All required artifacts and events exist.

---

## Summary Checklist

| Step | Key Output | Validation |
|---|---|---|
| 1. Receive Intent | Governance mode determination (ungoverned) | Orchestrator assessed scope and selected ungoverned |
| 2. Begin Ungoverned Work | Implementation progress | No governance artifacts exist (correct for ungoverned) |
| 3. Discover Complexity | Escalation signal with evidence | Escalation trigger identified and communicated |
| 4. Initialize Run (`edikt:start`) | Run directory, event log with `run_started` | Scaffold exists, governance mode is `light` |
| 5. Extract TSC (`edikt:tsc`) | `target-state.md` with criteria | Criteria are specific and verifiable |
| 6. Derive Binding (`edikt:bind`) | `binding-standard.md` with bindings | One binding per TSC, evidence requirements clear |
| 7. Plan (`edikt:plan`) | Populated backlog, prior work acknowledged | Tasks have criteria refs, ungoverned work preserved |
| 8. Build-Verify-Learn | Completed tasks, verification events, lessons | All tasks `done`, all verifications `pass`, lessons captured |
| 9. Validate Escalation | Artifact and event inventories confirmed | Light governance artifact set is complete and minimal |
