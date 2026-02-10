# EDIKT Observability Spec

**Document:** 9 of 11 â€” Observability Spec  
**Purpose:** Define the telemetry model, event schemas, correlation strategy, and data handling policies for EDIKT operations â€” enabling any governed run to be fully reconstructed from its event logs and artifacts.  
**Depends On:** Documents 5 (Artifact Schema Catalog), 6 (Directive Phase Model), 8 (Command Catalog)  
**Status:** Draft

---

## 1. Overview

Observability in EDIKT serves a single overarching goal: **a governed run can be fully reconstructed from event logs and artifacts.** Every phase transition, every deliberation, every verification verdict, and every scope change is recorded as a structured event in an append-only JSONL log. These events, combined with the versioned YAML artifacts in the `runs/` directory, form a complete audit trail.

### 1.1 Design Principles

- **Append-only.** Events are never modified or deleted (until archival). Each event is a fact about something that happened.
- **Self-describing.** Every event carries enough context to be interpreted without reading the entire log. The `event_type` field determines the schema; the `run_id` and correlation fields place it in context.
- **Redaction-first.** Secrets, tokens, and credentials are never logged. The redaction policy (Â§7) is not optional â€” it is a hard constraint on every event emitter.
- **Langfuse-ready.** The event model is designed so that events can be projected into Langfuse traces and spans without transformation. The mapping is defined (Â§2) but Langfuse integration is not required for correctness â€” the JSONL logs are the source of truth.
- **Minimal cardinality.** Tag values are drawn from closed enumerations. Free-text fields exist only for human-readable context, never for filtering or correlation.

### 1.2 Relationship to Other Layers

| Layer | Observability Role |
|---|---|
| **Directive (Phase Model)** | Phase transition events record entry/exit from each phase. The Observability layer does not enforce phase gates â€” it records that they occurred. |
| **Deliberation (Councils)** | Council round and verdict events capture deliberation inputs, positions, and outcomes. |
| **Memory (Beads)** | Beads status transitions are captured via the phase transition and verify result events. Compaction events record when work items are archived. |
| **Commands** | Every command emits events as specified in the Command Catalog (Doc 8). This spec defines the schemas those events must conform to. |

---

## 2. Langfuse Integration Model

EDIKT's observability is designed to project cleanly onto Langfuse's trace/span/event hierarchy. This section defines the mapping. Langfuse integration is a future-mode capability â€” in the current procedural-first phase, the JSONL logs serve as the primary observability surface.

### 2.1 Mapping: EDIKT â†’ Langfuse

| EDIKT Concept | Langfuse Concept | Granularity |
|---|---|---|
| Governed run (`run_id`) | **Trace** | One trace per run. The trace spans the entire lifecycle from `edikt:start` to `edikt:certify` or run termination. |
| Phase (Observe â†’ Learn) | **Span** (top-level) | One span per phase within the trace. Nested under the run trace. Start/end times derived from `phase_transition` events. |
| Command invocation | **Span** (nested) | One span per command execution, nested under the active phase span. |
| Council session | **Span** (nested) | One span per council session, nested under the command span that invoked it. Contains child spans for each round. |
| Council round | **Span** (nested) | One span per deliberation round within a council session. |
| Individual event | **Event** (or **Generation**) | Langfuse events attached to the nearest enclosing span. Verification events, scope changes, and TSC mutations are events. |
| Work item lifecycle | **Span** (parallel) | One span per work item, running in parallel with phase spans. Linked to the run trace via `work_item_id`. |

### 2.2 Trace Metadata

When projecting to Langfuse, the following metadata is attached to the trace:

| Field | Source | Example |
|---|---|---|
| `trace_id` | `run_id` | `2025-06-15-edikt-bootstrap` |
| `name` | Target State title or run description | `"EDIKT Bootstrap Run"` |
| `metadata.mode` | Governance mode | `full` |
| `metadata.repo` | Repository identifier | `edikt-core` |
| `tags` | Derived from trace taxonomy (Â§3) | `["mode:full", "phase:verify"]` |

### 2.3 Span Correlation

Spans are correlated using a hierarchical ID scheme:

```
Trace:  run_id = "2025-06-15-edikt-bootstrap"
  â””â”€ Span: phase = "think"
       â””â”€ Span: command = "edikt:tsc" (invocation_id = "inv-001")
       â””â”€ Span: command = "edikt:council" (invocation_id = "inv-002")
            â””â”€ Span: council_session = "cs-2025-06-15-001"
                 â””â”€ Span: round = 1
                 â””â”€ Span: round = 2
  â””â”€ Span: phase = "plan"
       â””â”€ Span: command = "edikt:plan" (invocation_id = "inv-003")
  â””â”€ Span: work_item = "T001"   (parallel, cross-phase)
  â””â”€ Span: work_item = "T002"   (parallel, cross-phase)
```

---

## 3. Trace Taxonomy

All events carry a set of tags drawn from closed enumerations. These tags enable filtering, aggregation, and dashboard construction.

### 3.1 Tag Definitions

| Tag | Type | Allowed Values | Required | Description |
|---|---|---|---|---|
| `mode` | enum | `ungoverned`, `light`, `full` | Yes | The governance mode of the run at the time the event was emitted. |
| `phase` | enum | `observe`, `think`, `plan`, `build`, `execute`, `verify`, `learn` | Yes | The active phase when the event was emitted. |
| `run_id` | string | Pattern: `YYYY-MM-DD-<slug>` | Yes | Unique identifier for the governed run. |
| `command` | enum | `edikt:start`, `edikt:tsc`, `edikt:bind`, `edikt:plan`, `edikt:council`, `edikt:verify`, `edikt:certify`, `edikt:learn` | Conditional | The command that produced the event. Required when the event is emitted during command execution. Omitted for events emitted outside command context (e.g., ad-hoc Outer Loop triggers). |
| `council` | string | Pattern: `<council-name>` (e.g., `architecture-council`) | Conditional | The council that produced the event. Required on `council_round` and `council_verdict` events. |
| `workflow` | enum | `quick_check`, `full_debate`, `option_evaluation`, `design_review`, `risk_assessment`, `post_incident` | Conditional | The council workflow in use. Required on `council_round` and `council_verdict` events. |
| `work_item_id` | string | Pattern: `^(E|S|T|ST)\d{3,}$` | Conditional | The Beads entity this event pertains to. Required on work-item-scoped events (e.g., `verify_result`). `null` for run-level events (e.g., run-level `phase_transition`). |
| `severity` | enum | `info`, `warn`, `error` | Yes | Event severity. Most events are `info`. `warn` for recoverable anomalies. `error` for failures that halt progress. |

### 3.2 Tag Propagation Rules

- **Inherited tags:** `mode`, `run_id`, and `phase` are inherited from the enclosing context. An event emitter does not need to look them up â€” they are set by the Orchestrator when the context is established.
- **Event-specific tags:** `command`, `council`, `workflow`, `work_item_id`, and `severity` are set by the event emitter based on the specific operation.
- **Tag immutability:** Once an event is written, its tags are immutable. If the run's governance mode changes (e.g., escalation from `light` to `full`), subsequent events carry the new mode â€” prior events retain the mode that was active when they were emitted.

---

## 4. Event Log Structure

### 4.1 Log File Conventions

Events are stored in JSONL files within the `events/` directory at the repository root, as defined in the Repo Scaffold Spec (Doc 1):

| Log File | Contents | Write Pattern |
|---|---|---|
| `events/directive-<run-id>.jsonl` | Phase transitions, TSC changes, scope changes, certification events | Appended by the Orchestrator during directive operations |
| `events/council-<run-id>.jsonl` | Council rounds and verdicts | Appended during `edikt:council` execution |
| `events/verify-<run-id>.jsonl` | Verification results (per-criterion and aggregate) | Appended during `edikt:verify` execution |

### 4.2 Common Event Envelope

Every event, regardless of type, conforms to this envelope:

```jsonl
{
  "event_type": "<event-type-enum>",
  "event_id": "<unique-event-id>",
  "timestamp": "<ISO-8601 with timezone>",
  "run_id": "<run-id>",
  "mode": "<ungoverned|light|full>",
  "phase": "<observe|think|plan|build|execute|verify|learn>",
  "command": "<edikt:command or null>",
  "work_item_id": "<entity-id or null>",
  "severity": "<info|warn|error>",
  "emitted_by": "<role: orchestrator|builder|verifier|council_member>",
  "payload": { }
}
```

**Field Details:**

| Field | Type | Required | Validation |
|---|---|---|---|
| `event_type` | enum | Yes | One of the defined event types (Â§5). |
| `event_id` | string | Yes | Globally unique within the run. Pattern: `evt-<run-id>-<sequence>` (e.g., `evt-2025-06-15-edikt-bootstrap-001`). Sequence is a zero-padded monotonically increasing integer. |
| `timestamp` | string | Yes | ISO-8601 with timezone (e.g., `2025-06-15T10:30:00Z`). |
| `run_id` | string | Yes | Must match the run's `run_id`. |
| `mode` | enum | Yes | Current governance mode at time of emission. |
| `phase` | enum | Yes | Current phase at time of emission. |
| `command` | string or null | No | The `edikt:*` command producing this event, if applicable. |
| `work_item_id` | string or null | No | The Beads entity ID, if the event is work-item-scoped. |
| `severity` | enum | Yes | `info`, `warn`, or `error`. |
| `emitted_by` | enum | Yes | The role that produced the event. |
| `payload` | object | Yes | Event-type-specific fields. Schema varies by `event_type`. |

### 4.3 Event ID Generation

Event IDs follow this format: `evt-<run-id>-<NNN>` where `<NNN>` is a zero-padded, monotonically increasing integer scoped to the log file. Each log file (`directive-*`, `council-*`, `verify-*`) maintains its own sequence counter. To determine the next sequence number, read the last line of the target log file and increment.

If the log file does not exist (first event for this run in this log), the sequence starts at `001`.

---

## 5. Event Type Schemas

Each event type defines the structure of the `payload` field. All other fields follow the common envelope (Â§4.2).

### 5.1 `phase_transition`

**Purpose:** Records when the run or a work item transitions between phases.

**Log File:** `events/directive-<run-id>.jsonl`

**Payload Schema:**

| Field | Type | Required | Description |
|---|---|---|---|
| `from_phase` | enum or null | Yes | The phase being exited. `null` if this is the initial phase entry (run start). |
| `to_phase` | enum | Yes | The phase being entered. |
| `trigger` | string | Yes | What caused the transition (e.g., `"exit_criteria_met"`, `"orchestrator_decision"`, `"scope_change_requires_rethink"`). |
| `entry_criteria_status` | object | Yes | Key-value map of entry criteria IDs to `pass`/`fail`/`waived`. |
| `exit_criteria_status` | object or null | Yes | Key-value map of exit criteria IDs to `pass`/`fail` for the phase being exited. `null` for initial entry. |
| `notes` | string or null | No | Human-readable context for the transition. |

**Example:**

```jsonl
{
  "event_type": "phase_transition",
  "event_id": "evt-2025-06-15-edikt-bootstrap-001",
  "timestamp": "2025-06-15T10:00:00Z",
  "run_id": "2025-06-15-edikt-bootstrap",
  "mode": "full",
  "phase": "observe",
  "command": "edikt:start",
  "work_item_id": null,
  "severity": "info",
  "emitted_by": "orchestrator",
  "payload": {
    "from_phase": null,
    "to_phase": "observe",
    "trigger": "run_initialized",
    "entry_criteria_status": {},
    "exit_criteria_status": null,
    "notes": "Governed run initialized. Mode: full."
  }
}
```

### 5.2 `tsc_created`

**Purpose:** Records when a Target State Criteria artifact is created for the first time.

**Log File:** `events/directive-<run-id>.jsonl`

**Payload Schema:**

| Field | Type | Required | Description |
|---|---|---|---|
| `tsc_revision` | integer | Yes | The revision number of the created TSC (always `1` for creation). |
| `criteria_count` | integer | Yes | Number of criteria in the TSC. |
| `must_have_count` | integer | Yes | Number of `must_have` criteria. |
| `should_have_count` | integer | Yes | Number of `should_have` criteria. |
| `nice_to_have_count` | integer | Yes | Number of `nice_to_have` criteria. |
| `source_target_state_revision` | integer | Yes | The Target State revision the TSC was derived from. |
| `criteria_ids` | array of strings | Yes | List of all criterion IDs (e.g., `["TSC001", "TSC002"]`). |

**Example:**

```jsonl
{
  "event_type": "tsc_created",
  "event_id": "evt-2025-06-15-edikt-bootstrap-003",
  "timestamp": "2025-06-15T10:20:00Z",
  "run_id": "2025-06-15-edikt-bootstrap",
  "mode": "full",
  "phase": "think",
  "command": "edikt:tsc",
  "work_item_id": null,
  "severity": "info",
  "emitted_by": "orchestrator",
  "payload": {
    "tsc_revision": 1,
    "criteria_count": 7,
    "must_have_count": 6,
    "should_have_count": 1,
    "nice_to_have_count": 0,
    "source_target_state_revision": 1,
    "criteria_ids": ["TSC001", "TSC002", "TSC003", "TSC004", "TSC005", "TSC006", "TSC007"]
  }
}
```

### 5.3 `tsc_changed`

**Purpose:** Records when an existing TSC artifact is updated (criteria added, modified, or removed).

**Log File:** `events/directive-<run-id>.jsonl`

**Payload Schema:**

| Field | Type | Required | Description |
|---|---|---|---|
| `previous_revision` | integer | Yes | The TSC revision before the change. |
| `new_revision` | integer | Yes | The TSC revision after the change. |
| `scope_change_ref` | string or null | No | The `change_id` from `scope-changes.yml` that triggered this update, if applicable. |
| `criteria_added` | array of strings | Yes | IDs of newly added criteria. Empty array if none. |
| `criteria_modified` | array of strings | Yes | IDs of criteria whose statements or priorities changed. Empty array if none. |
| `criteria_removed` | array of strings | Yes | IDs of removed criteria. Empty array if none. |
| `new_criteria_count` | integer | Yes | Total criteria count after the change. |
| `rationale` | string | Yes | Why the TSC was changed. |

**Example:**

```jsonl
{
  "event_type": "tsc_changed",
  "event_id": "evt-2025-06-15-edikt-bootstrap-012",
  "timestamp": "2025-06-17T09:00:00Z",
  "run_id": "2025-06-15-edikt-bootstrap",
  "mode": "full",
  "phase": "think",
  "command": "edikt:tsc",
  "work_item_id": null,
  "severity": "info",
  "emitted_by": "orchestrator",
  "payload": {
    "previous_revision": 1,
    "new_revision": 2,
    "scope_change_ref": "SC001",
    "criteria_added": ["TSC008"],
    "criteria_modified": ["TSC003"],
    "criteria_removed": [],
    "new_criteria_count": 8,
    "rationale": "Scope change SC001 added a new requirement for council audit logging. TSC003 refined to specify JSONL format."
  }
}
```

### 5.4 `scope_change`

**Purpose:** Records when a formal scope change is proposed and resolved.

**Log File:** `events/directive-<run-id>.jsonl`

**Payload Schema:**

| Field | Type | Required | Description |
|---|---|---|---|
| `change_id` | string | Yes | The unique ID of the scope change (matches `scope-changes.yml`). |
| `action` | enum | Yes | `proposed`, `approved`, `rejected`, `deferred`. |
| `source` | string | Yes | Who or what triggered the change (e.g., `"builder_escalation"`, `"verifier_escalation"`, `"human_stakeholder"`, `"council_recommendation"`). |
| `summary` | string | Yes | Brief description of the change. |
| `affected_tsc_ids` | array of strings | Yes | TSC criteria affected by this change. Empty array if the change adds new criteria not yet created. |
| `affected_work_item_ids` | array of strings | Yes | Beads entities affected. Empty array if none yet exist. |
| `resolution_notes` | string or null | No | Explanation of the approval/rejection/deferral decision. Required when `action` is not `proposed`. |

**Example:**

```jsonl
{
  "event_type": "scope_change",
  "event_id": "evt-2025-06-15-edikt-bootstrap-010",
  "timestamp": "2025-06-16T14:00:00Z",
  "run_id": "2025-06-15-edikt-bootstrap",
  "mode": "full",
  "phase": "build",
  "command": null,
  "work_item_id": null,
  "severity": "warn",
  "emitted_by": "orchestrator",
  "payload": {
    "change_id": "SC001",
    "action": "approved",
    "source": "builder_escalation",
    "summary": "Builder identified that council deliberation outputs need audit logging not covered by current TSC.",
    "affected_tsc_ids": ["TSC003"],
    "affected_work_item_ids": ["T003", "T004"],
    "resolution_notes": "Approved. New TSC criterion to be added for council audit logging. Affected tasks will be re-evaluated after TSC update."
  }
}
```

### 5.5 `council_round`

**Purpose:** Records a single round of deliberation within a council session.

**Log File:** `events/council-<run-id>.jsonl`

**Payload Schema:**

| Field | Type | Required | Description |
|---|---|---|---|
| `session_id` | string | Yes | The council session ID (e.g., `cs-2025-06-15-001`). |
| `council_name` | string | Yes | The council that deliberated. |
| `workflow_id` | string | Yes | The workflow governing the deliberation. |
| `round_number` | integer | Yes | The round number within the session (1-indexed). |
| `total_rounds` | integer or null | No | Total planned rounds (if known). `null` for convergence-based workflows. |
| `positions` | array of objects | Yes | Each persona's position for this round. See sub-schema below. |
| `convergence_detected` | boolean | Yes | Whether all personas converged on the same position. |
| `facilitator_notes` | string or null | No | Notes from the facilitator persona (if one exists in the council). |

**Positions sub-schema:**

| Field | Type | Required | Description |
|---|---|---|---|
| `persona_name` | string | Yes | The persona's identifier. |
| `signal` | enum | Yes | `go`, `no_go`, `conditional`, or workflow-specific signals (e.g., score values for option evaluation). |
| `rationale` | string | Yes | The persona's reasoning. |
| `concern` | string or null | No | Any concern raised. |

**Example:**

```jsonl
{
  "event_type": "council_round",
  "event_id": "evt-2025-06-15-edikt-bootstrap-006",
  "timestamp": "2025-06-15T11:00:00Z",
  "run_id": "2025-06-15-edikt-bootstrap",
  "mode": "full",
  "phase": "think",
  "command": "edikt:council",
  "work_item_id": null,
  "severity": "info",
  "emitted_by": "orchestrator",
  "payload": {
    "session_id": "cs-2025-06-15-001",
    "council_name": "architecture-council",
    "workflow_id": "quick_check",
    "round_number": 1,
    "total_rounds": 1,
    "positions": [
      {
        "persona_name": "simplicity-advocate",
        "signal": "conditional",
        "rationale": "JSONL is defensible but adds cognitive overhead for manual operation.",
        "concern": "Readability during the procedural-first phase."
      },
      {
        "persona_name": "extensibility-architect",
        "signal": "go",
        "rationale": "Append-only history is a strong foundation for future tooling.",
        "concern": null
      },
      {
        "persona_name": "resilience-engineer",
        "signal": "go",
        "rationale": "Append-only prevents data loss from write failures mid-update.",
        "concern": null
      }
    ],
    "convergence_detected": false,
    "facilitator_notes": null
  }
}
```

### 5.6 `council_verdict`

**Purpose:** Records the final verdict of a council session after all rounds are complete.

**Log File:** `events/council-<run-id>.jsonl`

**Payload Schema:**

| Field | Type | Required | Description |
|---|---|---|---|
| `session_id` | string | Yes | The council session ID. |
| `council_name` | string | Yes | The council that deliberated. |
| `workflow_id` | string | Yes | The workflow used. |
| `verdict` | enum | Yes | `go`, `no_go`, `conditional`, or `no_consensus`. |
| `verdict_rationale` | string | Yes | Summary of how the verdict was reached. |
| `total_rounds` | integer | Yes | Number of rounds conducted. |
| `signal_tally` | object | Yes | Aggregate of signals (e.g., `{"go": 2, "conditional": 1}`). |
| `dissent_record` | array of objects | No | Personas who dissented from the verdict. Each entry: `{"persona_name": "...", "signal": "...", "rationale": "..."}`. |
| `tsc_recommendations` | array of strings | No | TSC criteria the council recommends adding or modifying. |
| `conditions` | array of strings | No | Conditions attached to a `conditional` verdict. |

**Example:**

```jsonl
{
  "event_type": "council_verdict",
  "event_id": "evt-2025-06-15-edikt-bootstrap-007",
  "timestamp": "2025-06-15T11:05:00Z",
  "run_id": "2025-06-15-edikt-bootstrap",
  "mode": "full",
  "phase": "think",
  "command": "edikt:council",
  "work_item_id": null,
  "severity": "info",
  "emitted_by": "orchestrator",
  "payload": {
    "session_id": "cs-2025-06-15-001",
    "council_name": "architecture-council",
    "workflow_id": "quick_check",
    "verdict": "conditional",
    "verdict_rationale": "Majority go with one conditional signal. JSONL accepted for Beads entities with the condition that human-readable summaries are provided via compaction snapshots.",
    "total_rounds": 1,
    "signal_tally": {"go": 2, "no_go": 0, "conditional": 1},
    "dissent_record": [
      {
        "persona_name": "simplicity-advocate",
        "signal": "conditional",
        "rationale": "Readability concern for manual operation phase."
      }
    ],
    "tsc_recommendations": [],
    "conditions": ["Compaction protocol must produce human-readable summaries of completed work."]
  }
}
```

### 5.7 `verify_result`

**Purpose:** Records the pass/fail verdict for a single acceptance criterion during verification.

**Log File:** `events/verify-<run-id>.jsonl`

**Payload Schema:**

| Field | Type | Required | Description |
|---|---|---|---|
| `criterion_id` | string | Yes | The acceptance criterion ID being verified (e.g., `AC1`, `TSC001`). |
| `criterion_text` | string | Yes | The full text of the criterion being evaluated. |
| `result` | enum | Yes | `pass` or `fail`. |
| `evidence` | string | Yes | Specific, verifiable evidence supporting the verdict â€” file paths, line numbers, observed output, command results. |
| `remediation_instruction` | string or null | Conditional | What must change to achieve a pass. Required when `result` is `fail`. Must be `null` when `result` is `pass`. |
| `verifier_role` | string | Yes | Always `verifier`. Confirms separation of duties. |
| `is_remediation_reverify` | boolean | Yes | `true` if this verification follows a remediation cycle. |
| `previous_failure_count` | integer | No | Number of previous failures for this criterion on this work item. Present when `is_remediation_reverify` is `true`. |
| `binding_standard_ref` | string | No | The Binding Standard revision used for this verification. |

**Example:**

```jsonl
{
  "event_type": "verify_result",
  "event_id": "evt-2025-06-15-edikt-bootstrap-020",
  "timestamp": "2025-06-18T14:30:00Z",
  "run_id": "2025-06-15-edikt-bootstrap",
  "mode": "full",
  "phase": "verify",
  "command": "edikt:verify",
  "work_item_id": "T001",
  "severity": "info",
  "emitted_by": "verifier",
  "payload": {
    "criterion_id": "AC1",
    "criterion_text": "governance/standards/dor.md exists and contains conditions R1â€“R6 as individually numbered, binary-testable conditions.",
    "result": "pass",
    "evidence": "File governance/standards/dor.md exists. Contains conditions R1 through R6. Each is numbered and phrased as a binary-testable statement. Verified by content inspection.",
    "remediation_instruction": null,
    "verifier_role": "verifier",
    "is_remediation_reverify": false,
    "binding_standard_ref": "1"
  }
}
```

### 5.8 `certification_issued`

**Purpose:** Records when a governed run is formally certified.

**Log File:** `events/directive-<run-id>.jsonl`

**Payload Schema:**

| Field | Type | Required | Description |
|---|---|---|---|
| `certification_revision` | integer | Yes | The revision of the certification artifact. |
| `total_criteria` | integer | Yes | Total number of TSC criteria. |
| `passed_count` | integer | Yes | Number of criteria with `passed` status. |
| `failed_count` | integer | Yes | Number of criteria with `failed` status (should be `0` for a valid certification). |
| `deferred_count` | integer | Yes | Number of criteria with `deferred` status. |
| `exceptions` | array of strings | Yes | List of exception descriptions for deferred criteria. Empty array if none. |
| `sign_off` | array of objects | Yes | Each entry: `{"role": "...", "verdict": "approved|rejected", "timestamp": "..."}`. |
| `certification_path` | string | Yes | Path to the `certification.yml` artifact. |

**Example:**

```jsonl
{
  "event_type": "certification_issued",
  "event_id": "evt-2025-06-15-edikt-bootstrap-030",
  "timestamp": "2025-06-20T16:30:00Z",
  "run_id": "2025-06-15-edikt-bootstrap",
  "mode": "full",
  "phase": "learn",
  "command": "edikt:certify",
  "work_item_id": null,
  "severity": "info",
  "emitted_by": "orchestrator",
  "payload": {
    "certification_revision": 1,
    "total_criteria": 7,
    "passed_count": 6,
    "failed_count": 0,
    "deferred_count": 1,
    "exceptions": ["TSC006 (should_have) deferred: example instances exist in documentation but were not extracted and validated as standalone YAML files."],
    "sign_off": [
      {"role": "orchestrator", "verdict": "approved", "timestamp": "2025-06-20T16:00:00Z"},
      {"role": "human_stakeholder", "verdict": "approved", "timestamp": "2025-06-20T16:30:00Z"}
    ],
    "certification_path": "runs/2025-06-15-edikt-bootstrap/certification.yml"
  }
}
```

---

## 6. Correlation Model

The correlation model defines how events link to runs, phases, artifacts, and each other. This is critical for reconstructing a governed run from its event logs.

### 6.1 Primary Correlation Keys

| Key | Scope | Description |
|---|---|---|
| `run_id` | Global | Every event belongs to exactly one run. All events for a run share the same `run_id`. |
| `work_item_id` | Work item | Links events to a specific Beads entity. `null` for run-level events. |
| `session_id` (in payload) | Council session | Links `council_round` and `council_verdict` events within the same deliberation session. |
| `event_id` | Event | Globally unique within the run. Used for cross-referencing in other artifacts (e.g., `verification_event_refs` in `certification.yml`). |

### 6.2 Cross-Artifact References

Events reference artifacts and artifacts reference events, forming a bidirectional traceability web:

| From | To | Reference Field | Example |
|---|---|---|---|
| `tsc_changed` event | `scope-changes.yml` | `payload.scope_change_ref` | `"SC001"` |
| `verify_result` event | Binding Standard | `payload.binding_standard_ref` | `"1"` (revision) |
| `certification.yml` | Verification events | `verification_event_refs` | `["events/verify-<run-id>.jsonl#TSC001"]` |
| Beads entity | Verification events | `last_failure_evidence[].criterion_id` | `"AC1"` |
| `scope_change` event | TSC criteria | `payload.affected_tsc_ids` | `["TSC003"]` |
| `scope_change` event | Beads entities | `payload.affected_work_item_ids` | `["T003", "T004"]` |

### 6.3 Event Reference Format

When an artifact references a specific event in a log file, the format is:

```
events/<log-file>.jsonl#<event_id>
```

For example: `events/verify-2025-06-15-edikt-bootstrap.jsonl#evt-2025-06-15-edikt-bootstrap-020`

When a more compact reference is acceptable (e.g., in TSC criteria references within certification), the format may use the criterion ID as a shorthand:

```
events/verify-<run-id>.jsonl#TSC001
```

This shorthand references the most recent `verify_result` event for that criterion.

### 6.4 Reconstruction Algorithm

To reconstruct a governed run from its event logs:

1. **Collect all log files** for the `run_id`: `events/directive-<run-id>.jsonl`, `events/council-<run-id>.jsonl`, `events/verify-<run-id>.jsonl`.
2. **Merge and sort** all events by `timestamp` (secondary sort by `event_id` for events with identical timestamps).
3. **Replay phase transitions** to establish the timeline: extract all `phase_transition` events to build the phase sequence with timestamps.
4. **Attach events to phases** by matching each event's `phase` and `timestamp` to the phase transition timeline.
5. **Group work-item events** by `work_item_id` to reconstruct each entity's lifecycle.
6. **Group council events** by `session_id` to reconstruct each deliberation.
7. **Cross-reference artifacts:** Load the YAML artifacts from `runs/<run-id>/` and match their revisions to the corresponding `tsc_created`, `tsc_changed`, and `certification_issued` events.

---

## 7. Redaction and Never-Log Policy

This policy is a hard constraint. Violation of this policy is a system defect, not a configuration issue.

### 7.1 Never-Log Categories

The following data categories must **never** appear in any event payload, artifact, log file, or Langfuse trace:

| Category | Examples | Rationale |
|---|---|---|
| **Authentication tokens** | API keys, JWT tokens, OAuth tokens, bearer tokens | Credential exposure enables unauthorized access. |
| **Service account credentials** | Cloudflare Access service tokens (`CF-Access-Client-Id`, `CF-Access-Client-Secret`), Langfuse API keys | Infrastructure credential exposure. |
| **Secrets and passwords** | Database passwords, SSH keys, encryption keys, `.env` file contents | Direct security compromise. |
| **Cloudflare Access headers** | `CF-Access-Jwt-Assertion`, `CF-Access-Client-Id`, `CF-Access-Client-Secret` | Specific to the self-hosted Langfuse deployment. These headers are authentication material. |
| **Raw sensitive documents** | Full text of user-uploaded confidential documents | Privacy and data minimization. Store references and content hashes, not raw content. |
| **Personally identifiable information (PII)** | Email addresses, phone numbers, physical addresses (unless they are the documented agent role identifiers) | Data minimization principle. |

### 7.2 Redaction Rules

When an event emitter encounters data that falls into a never-log category:

1. **Do not log the value.** Replace it with a redaction marker: `"[REDACTED:<category>]"` (e.g., `"[REDACTED:api_key]"`, `"[REDACTED:cf_access_token]"`).
2. **Log a reference if needed.** If the existence of the credential is relevant to the event (e.g., "authentication succeeded"), log the fact, not the credential. Example: `"auth_method": "cf_access_service_token"` rather than logging the token value.
3. **Hash if traceability is needed.** If two events need to reference the same redacted value for correlation, use a one-way hash: `"credential_hash": "sha256:<first-8-chars>"`. Never log enough of the hash to reverse it.

### 7.3 Environment Variable Protection

Events must not log the contents of environment variables. If a command reads configuration from environment variables, the event should log the variable *name* (e.g., `"config_source": "LANGFUSE_API_URL"`) but never the variable *value*.

### 7.4 Artifact Content in Events

Events should reference artifacts by path and revision, not by embedding artifact content:

- **Correct:** `"tsc_path": "runs/2025-06-15-edikt-bootstrap/tsc.yml", "tsc_revision": 2`
- **Incorrect:** `"tsc_content": { ... full YAML content ... }`

The exception is small, non-sensitive summary data (e.g., `criteria_count`, `signal_tally`) that is included in the payload for convenience without reproducing the full artifact.

### 7.5 Verification Evidence

Verification evidence (`verify_result.evidence` field) may reference file contents but should do so via path and line number, not by embedding large blocks of content:

- **Correct:** `"evidence": "File governance/standards/dor.md exists. Lines 10-45 contain conditions R1â€“R6."`
- **Incorrect:** `"evidence": "File contents: # Definition of Ready\n\n## R1: Scope Bounded\n... [entire file]"`

Short excerpts (under 200 characters) are acceptable when they demonstrate a specific pass/fail condition.

---

## 8. Retention and Archival

### 8.1 Active Retention

During an active run, all event log files are retained in the `events/` directory and committed to Git. They are append-only â€” no events are modified or deleted during the run lifecycle.

### 8.2 Post-Certification Archival

After a run is certified (or terminated without certification), the event logs transition to archival status:

| Action | Timing | Details |
|---|---|---|
| **Freeze logs** | At certification or run termination | No further events are appended. The log files become read-only. |
| **Git preservation** | Permanent | Event logs remain in Git history permanently. Git provides the append-only guarantee retroactively â€” even if a file were deleted from the working tree, its history is preserved. |
| **Compaction (optional)** | Post-certification, at Orchestrator discretion | A summary event file may be generated that condenses the full log into key milestones: phase transitions, verification verdicts, and certification. The full log is retained; the summary is a convenience artifact. |

### 8.3 Langfuse Retention

When Langfuse integration is active, traces are subject to the Langfuse instance's own retention policy. The JSONL logs in Git are the canonical source â€” Langfuse traces are a derived view and may be purged independently.

### 8.4 Summary Event File

The optional summary event file follows this convention:

- **Path:** `events/summary-<run-id>.jsonl`
- **Contents:** A curated subset of events from the full logs â€” typically phase transitions, the final verification verdicts (one per criterion), council verdicts, and the certification event.
- **Purpose:** Quick reconstruction of the run's key decisions without parsing the full log.
- **Generation:** Produced by `edikt:learn` as an optional postcondition, or manually by the Orchestrator.

---

## 9. Observability by Governance Mode

Not all governance modes require the same level of event granularity:

| Event Type | Ungoverned | Light | Full |
|---|---|---|---|
| `phase_transition` | Not emitted | Emitted for mandatory phases (Plan, Build, Verify) | Emitted for all phases |
| `tsc_created` | Not emitted | Emitted | Emitted |
| `tsc_changed` | Not emitted | Emitted | Emitted |
| `scope_change` | Not emitted | Emitted | Emitted |
| `council_round` | Not emitted | Emitted if councils are used | Emitted |
| `council_verdict` | Not emitted | Emitted if councils are used | Emitted |
| `verify_result` | Not emitted | Emitted | Emitted |
| `certification_issued` | Not emitted | Not emitted (no certification in light mode) | Emitted |

In **ungoverned mode**, no structured events are emitted. The Orchestrator may still take informal notes, but these are not required to conform to the event schemas.

In **light mode**, the minimum viable audit trail is maintained: TSC and verification events are always emitted. Council events are emitted when councils are used. Phase transitions are emitted for the mandatory phase gates.

In **full mode**, all events are emitted for all operations. This is the default and the mode that supports complete run reconstruction.

---

## 10. Event Emission Responsibility

This section maps which role is responsible for emitting each event type, and during which command:

| Event Type | Emitting Role | Emitting Command(s) | Notes |
|---|---|---|---|
| `phase_transition` | Orchestrator | Any command that causes a phase change | Run-level and work-item-level transitions. |
| `tsc_created` | Orchestrator | `edikt:tsc` (create mode) | Emitted once per TSC creation. |
| `tsc_changed` | Orchestrator | `edikt:tsc` (update mode) | Emitted on each TSC revision. |
| `scope_change` | Orchestrator | Outside command context, or during any command that processes a scope change | Emitted when a scope change is proposed and again when resolved. |
| `council_round` | Orchestrator | `edikt:council` | One event per round per session. |
| `council_verdict` | Orchestrator | `edikt:council` | One event per session (final verdict). |
| `verify_result` | Verifier | `edikt:verify` | One event per criterion per verification pass. |
| `certification_issued` | Orchestrator | `edikt:certify` | One event per certification. |

**Important:** The Verifier emits `verify_result` events directly. All other events are emitted by the Orchestrator. This maintains the separation of duties â€” the Verifier's observations are recorded independently of the Orchestrator's narrative.

---

## 11. Observability File Layout

As defined in the Repo Scaffold Spec (Doc 1), the observability layer has the following file structure:

```
edikt/
â””â”€â”€ observability/
    â”œâ”€â”€ trace-taxonomy.yml          # Tag definitions and allowed values (Â§3)
    â”œâ”€â”€ event-schemas/              # JSONL schema per event type (Â§5)
    â”‚   â”œâ”€â”€ phase-transition.schema.yml
    â”‚   â”œâ”€â”€ tsc-change.schema.yml   # Covers both tsc_created and tsc_changed
    â”‚   â”œâ”€â”€ scope-change.schema.yml
    â”‚   â”œâ”€â”€ council-round.schema.yml
    â”‚   â”œâ”€â”€ council-verdict.schema.yml
    â”‚   â”œâ”€â”€ verify-result.schema.yml
    â”‚   â””â”€â”€ certification-issued.schema.yml
    â””â”€â”€ redaction-policy.md         # Never-log rules (Â§7)

events/                             # Runtime event logs (per-run)
â”œâ”€â”€ directive-<run-id>.jsonl
â”œâ”€â”€ council-<run-id>.jsonl
â”œâ”€â”€ verify-<run-id>.jsonl
â””â”€â”€ summary-<run-id>.jsonl          # Optional post-certification summary
```

The `edikt/observability/` directory contains the **definitions** (schemas, taxonomy, policy). The `events/` directory contains the **runtime data** (actual event logs produced during runs).

---

## 12. Validation Checklist

This document satisfies its acceptance criteria if:

- [ ] Langfuse integration model defines how traces, spans, and events map to EDIKT operations (Â§2)
- [ ] Trace taxonomy defines tags (`mode`, `phase`, `council`, `workflow`, `run_id`) with allowed values as closed enumerations (Â§3)
- [ ] Event JSONL schema is defined for each event type: `phase_transition`, `tsc_created`, `tsc_changed`, `scope_change`, `council_round`, `council_verdict`, `verify_result`, `certification_issued` (Â§5)
- [ ] Correlation model defines how events link to runs, phases, and artifacts, including cross-artifact reference format and reconstruction algorithm (Â§6)
- [ ] Redaction/never-log policy covers tokens, credentials, secrets, and Cloudflare Access headers with specific redaction rules (Â§7)
- [ ] Retention and archival guidance covers active retention, post-certification archival, and Langfuse retention (Â§8)
- [ ] Example event records are provided for every event type (Â§5, embedded in each schema section)
- [ ] A governed run can be fully reconstructed from event logs and artifacts using the reconstruction algorithm (Â§6.4)
- [ ] No sensitive data appears in any example log or trace (Â§7 compliance across all examples)
