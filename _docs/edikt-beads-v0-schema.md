# EDIKT Beads v0 Schema

**Document:** 4 of 11 â€” Beads v0 Schema  
**Purpose:** Define the flat-file work item format that tracks all EDIKT work, including entity schemas, lifecycle rules, relationship model, file organization, and compaction protocol.  
**Depends On:** Document 1 (Repo Scaffold Spec)  
**Status:** Draft

---

## 1. Overview

Beads is EDIKT's work-tracking system â€” a Git-backed, flat-file backlog that provides cross-session continuity without external tooling. In v0, Beads operates entirely through JSONL files organized in the `.beads/` directory.

**Design principles:**

- **File-per-entity.** Each work item is a single JSONL file. One file = one entity. No shared databases or indexes.
- **Append-only history.** Each JSONL file contains one record per line, representing the entity's state at a point in time. The last line is the current state; prior lines are history.
- **Machine-parseable.** Agents read and write Beads files without ambiguity. Every field has a defined type and validation rule.
- **Git-native.** All state changes are committed to Git. History is preserved in the file (append-only lines) and in Git (commit history). Either can reconstruct the entity's evolution.
- **Governance-aligned.** Beads entities carry the fields needed to satisfy the Definition of Ready (governance/standards/dor.md) and Definition of Done (governance/standards/dod.md) directly on each work item.

---

## 2. Entity Types

Beads defines four entity types in a strict hierarchy:

| Entity | Prefix | Granularity | Contains |
|---|---|---|---|
| **Epic** | `E` | Strategic objective or major deliverable | Stories |
| **Story** | `S` | A user-meaningful increment of value | Tasks |
| **Task** | `T` | A single assignable unit of work | Subtasks (optional) |
| **Subtask** | `ST` | A decomposed step within a task | Nothing (leaf node) |

**Hierarchy rules:**

- Every Story belongs to exactly one Epic.
- Every Task belongs to exactly one Story.
- Every Subtask belongs to exactly one Task.
- Epics have no parent within Beads (they may reference a run ID for governance linkage).
- Subtasks are optional â€” a Task with no Subtasks is a leaf-level work item.

---

## 3. Entity ID Scheme

### 3.1 Format

Entity IDs use the type prefix followed by a zero-padded three-digit sequence number:

```
<prefix><NNN>
```

| Entity | Prefix | Example |
|---|---|---|
| Epic | `E` | `E001`, `E002` |
| Story | `S` | `S001`, `S015` |
| Task | `T` | `T001`, `T042` |
| Subtask | `ST` | `ST001`, `ST003` |

### 3.2 Assignment Rules

- IDs are assigned sequentially within each entity type, starting at `001`.
- IDs are **never reused**. If `T005` is deleted or abandoned, the next task is `T006`.
- The Orchestrator is responsible for assigning IDs. Builders and Verifiers do not create or renumber entities.
- If the backlog exceeds 999 items of a single type, extend to four digits (`T1000`). The prefix remains the distinguishing element.

### 3.3 File Naming

The file name matches the entity ID:

```
.beads/backlog/tasks/T042.jsonl
.beads/backlog/epics/E001.jsonl
.beads/backlog/subtasks/ST015.jsonl
```

---

## 4. Lifecycle States

### 4.1 State Definitions

| State | Meaning |
|---|---|
| `draft` | Entity exists but is incomplete â€” not all DoR conditions are met. |
| `ready` | Entity satisfies all applicable Definition of Ready conditions. Work may begin. |
| `in_progress` | A Builder has been assigned and is actively working on the entity. |
| `in_review` | Builder has signaled completion. The entity is awaiting verification. |
| `done` | All acceptance criteria have been verified as passing. The entity is complete. |
| `failed` | Verification failed and remediation is pending or in progress. |
| `blocked` | Work cannot proceed due to an unresolved dependency or upstream failure. |

### 4.2 Valid State Transitions

```
draft â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â–º ready â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â–º in_progress â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â–º in_review
                    â–²                     â”‚                     â”‚
                    â”‚                     â”‚                     â”œâ”€â”€â–º done
                    â”‚                     â”‚                     â”‚
                    â”‚                     â–¼                     â”œâ”€â”€â–º failed â”€â”€â–º in_progress
                    â”‚                  blocked â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â–ºâ”‚                  (remediation)
                    â”‚                     â”‚                     â”‚
                    â”‚                     â””â”€â”€â”€ (unblocked) â”€â”€â”€â”€â–ºâ”‚
                    â”‚                                           â”‚
                    â””â”€â”€â”€â”€â”€â”€â”€â”€ (scope change rewrites criteria) â”€â”˜
```

**Transition rules:**

| From | To | Trigger | Who |
|---|---|---|---|
| `draft` | `ready` | All applicable DoR conditions satisfied | Orchestrator |
| `ready` | `in_progress` | Orchestrator assigns to Builder; Builder acknowledges | Orchestrator |
| `in_progress` | `in_review` | Builder signals completion | Orchestrator (on Builder signal) |
| `in_progress` | `blocked` | Dependency unavailable or upstream failure | Orchestrator |
| `in_review` | `done` | Verifier passes all acceptance criteria | Orchestrator (on Verifier signal) |
| `in_review` | `failed` | Verifier fails one or more acceptance criteria | Orchestrator (on Verifier signal) |
| `failed` | `in_progress` | Remediation task assigned and Builder begins work | Orchestrator |
| `blocked` | `in_progress` | Blocking condition resolved | Orchestrator |
| `blocked` | `ready` | Blocking condition resolved but reassignment needed | Orchestrator |
| `failed` | `ready` | Scope change modifies criteria; re-readiness check needed | Orchestrator |

**Prohibited transitions:**

- No entity may move backward to `draft` once it has reached `ready`, except via a formal scope change that invalidates the readiness criteria.
- No entity may transition directly from `in_progress` to `done` â€” verification (`in_review`) is mandatory in governed mode.
- No entity may transition from `done` to any other state. `done` is terminal. If rework is needed on a completed item, a new task is created.

### 4.3 Terminal States

- `done` â€” permanently terminal. The entity is complete and verified.
- Items may also be **abandoned** by setting status to `done` with a `resolution` field of `abandoned` and a `resolution_reason`. This preserves the audit trail without introducing a separate terminal state.

---

## 5. Field Schema

### 5.1 Common Fields (All Entity Types)

Every Beads entity record includes these fields:

| Field | Type | Required | Description |
|---|---|---|---|
| `id` | string | Yes | Entity ID (e.g., `T042`). Immutable after creation. |
| `type` | enum | Yes | One of: `epic`, `story`, `task`, `subtask`. |
| `version` | integer | Yes | Monotonically increasing version number. Starts at `1`; incremented on every state change. |
| `status` | enum | Yes | Current lifecycle state (Â§4.1). |
| `title` | string | Yes | Short human-readable title (â‰¤120 characters). |
| `purpose` | string | Yes | Why this work matters â€” its contribution to the parent entity or run. Maps to DoR condition R6. |
| `created_at` | string (ISO-8601) | Yes | Timestamp of entity creation. |
| `updated_at` | string (ISO-8601) | Yes | Timestamp of most recent state change. |
| `parent_id` | string \| null | Yes | ID of the parent entity. `null` for Epics. |
| `children` | array of strings | Yes | IDs of child entities. Empty array `[]` if none. |
| `dependencies` | array of strings | Yes | IDs of entities that must be `done` before this entity can begin. Maps to DoR condition R4. Empty array `[]` if none. |
| `run_id` | string \| null | No | Governed run ID (e.g., `2025-06-15-api-redesign`). `null` in ungoverned mode. Maps to DoR condition R7. |
| `tags` | array of strings | No | Freeform tags for filtering and observability (e.g., `["governance", "layer-1"]`). |
| `notes` | string \| null | No | Freeform notes, context, or commentary. |

### 5.2 Work Fields (Task and Subtask Only)

These fields are required on Tasks and Subtasks â€” the entities that represent directly assignable and verifiable work.

| Field | Type | Required | Description |
|---|---|---|---|
| `scope` | string | Yes | Explicit description of what is in scope. Where ambiguity is likely, also state what is out of scope. Maps to DoR condition R1. |
| `inputs` | array of objects | Yes | Input artifacts or prerequisites. Each entry: `{"description": "...", "path": "..." \| null, "entity_id": "..." \| null}`. Maps to DoR condition R4. |
| `output_artifacts` | array of objects | Yes | Files/artifacts to be produced. Each entry: `{"description": "...", "path": "..."}`. Path is the exact file location. Maps to DoR condition R5. |
| `acceptance_criteria` | array of objects | Yes | Binary-testable criteria. Each entry: `{"id": "AC<N>", "criterion": "...", "tsc_ref": "..." \| null}`. `tsc_ref` links to a TSC ID in the run's `tsc.yml` (required in full governance, DoR condition R8). Maps to DoR condition R2. |
| `verifier_recipe` | array of objects | Yes | Steps to verify each criterion. Each entry: `{"criterion_id": "AC<N>", "steps": ["step1", "step2", ...]}`. Maps to DoR condition R3. |
| `binding_standard_ref` | string \| null | No | Version/path of the Binding Standard this item is verified against. Required in full governance (DoR condition R9). |
| `assigned_to` | string \| null | No | Role currently assigned (e.g., `"builder"`, `"verifier"`). `null` when unassigned. |

### 5.3 Scope Fields (Epic and Story)

Epics and Stories carry high-level scope and decomposition guidance rather than directly executable work details.

| Field | Type | Required | Description |
|---|---|---|---|
| `scope` | string | Yes | High-level scope description. |
| `target_outcomes` | array of strings | Yes | What success looks like for this Epic or Story. |
| `decomposition_notes` | string \| null | No | Guidance for how this entity should be broken into children. |

### 5.4 Resolution Fields (Applies When Terminal)

When an entity reaches `done`, these fields are populated:

| Field | Type | Required | Description |
|---|---|---|---|
| `resolution` | enum | Yes (at `done`) | One of: `completed`, `abandoned`. |
| `resolution_reason` | string \| null | Yes (if `abandoned`) | Why the entity was abandoned. |
| `completed_at` | string (ISO-8601) | Yes (at `done`) | Timestamp of completion. |
| `verification_event_refs` | array of strings | No | References to `verify_result` event entries in `events/verify-<run-id>.jsonl`. |

### 5.5 Failure and Remediation Fields

When an entity is in `failed` status:

| Field | Type | Required | Description |
|---|---|---|---|
| `failure_count` | object | Yes (at `failed`) | Per-criterion failure tracking. Keys are criterion IDs, values are integers. E.g., `{"AC1": 2, "AC3": 1}`. Used for remediation loop-breaking (see Governance Standards Â§7.2). |
| `remediation_task_ids` | array of strings | No | IDs of remediation tasks created to address failures. |
| `last_failure_evidence` | array of objects | No | Summary of the most recent verification failure. Each entry: `{"criterion_id": "AC<N>", "evidence": "...", "remediation": "..."}`. |

---

## 6. Record Format

### 6.1 JSONL Structure

Each `.jsonl` file contains one JSON object per line. Each line represents the entity's complete state at the time of that update. The **last line** in the file is the current state.

```
{"id":"T001","version":1,"status":"draft",...all fields...}
{"id":"T001","version":2,"status":"ready",...all fields...}
{"id":"T001","version":3,"status":"in_progress",...all fields...}
```

**Rules:**

- Every line is a complete, self-contained JSON object â€” no references to prior lines.
- The `version` field increments by 1 with each new line.
- The `updated_at` field reflects when the line was written.
- Fields that haven't changed are still present in every line (full snapshot, not delta).
- Lines are append-only. Existing lines are never modified or deleted (until compaction).

### 6.2 Write Protocol

1. Read the file and parse the last line to get the current state.
2. Apply the state change to produce a new complete record.
3. Increment `version` by 1.
4. Set `updated_at` to the current ISO-8601 timestamp.
5. Append the new record as a new line at the end of the file.
6. Commit to Git.

**Concurrency note:** In v0 (single-agent, sequential operation), write conflicts are not expected. If multi-agent operation is introduced before Beads tooling, agents must coordinate writes through the Orchestrator to avoid concurrent appends.

---

## 7. File Organization

### 7.1 Directory Structure

As defined in the Repo Scaffold Spec (Document 1):

```
.beads/
â”œâ”€â”€ backlog/
â”‚   â”œâ”€â”€ epics/
â”‚   â”‚   â””â”€â”€ <epic-id>.jsonl
â”‚   â”œâ”€â”€ stories/
â”‚   â”‚   â””â”€â”€ <story-id>.jsonl
â”‚   â”œâ”€â”€ tasks/
â”‚   â”‚   â””â”€â”€ <task-id>.jsonl
â”‚   â””â”€â”€ subtasks/
â”‚       â””â”€â”€ <subtask-id>.jsonl
â”œâ”€â”€ templates/
â”‚   â”œâ”€â”€ epic.jsonl
â”‚   â”œâ”€â”€ story.jsonl
â”‚   â”œâ”€â”€ task.jsonl
â”‚   â””â”€â”€ subtask.jsonl
â””â”€â”€ compaction/
    â””â”€â”€ <snapshot-id>.jsonl
```

### 7.2 Placement Rules

| Artifact | Location |
|---|---|
| Active Epic | `.beads/backlog/epics/E001.jsonl` |
| Active Story | `.beads/backlog/stories/S001.jsonl` |
| Active Task | `.beads/backlog/tasks/T001.jsonl` |
| Active Subtask | `.beads/backlog/subtasks/ST001.jsonl` |
| Entity template | `.beads/templates/<type>.jsonl` |
| Compaction snapshot | `.beads/compaction/<snapshot-id>.jsonl` |

### 7.3 Querying the Backlog

Without dedicated tooling, agents query the backlog by:

1. **List entities:** `ls .beads/backlog/<type>/` to enumerate all entities of a type.
2. **Read current state:** Parse the **last line** of the target `.jsonl` file.
3. **Read history:** Parse all lines of the `.jsonl` file in order.
4. **Filter by status:** Read the last line of each file in a directory and filter by the `status` field.
5. **Resolve dependencies:** Read the `dependencies` array, then look up each referenced entity's current state to check if all are `done`.
6. **Traverse hierarchy:** Follow `parent_id` upward or `children` downward to navigate the entity tree.

---

## 8. Parent-Child Relationship Model

### 8.1 Invariants

These invariants must hold at all times:

| # | Invariant | Description |
|---|---|---|
| PC1 | **Bidirectional linkage.** If entity A lists B in `children`, then B's `parent_id` is A. | Both directions must be consistent. |
| PC2 | **Type hierarchy.** Epics contain Stories, Stories contain Tasks, Tasks contain Subtasks. No skipping levels. | A Task cannot be a direct child of an Epic. |
| PC3 | **Single parent.** Each entity has at most one parent (or null for Epics). | No entity appears in multiple parents' `children` arrays. |
| PC4 | **No orphan children.** If an entity has a `parent_id`, the parent entity must exist. | Deleting a parent requires first reassigning or removing all children. |
| PC5 | **Cascade awareness.** A parent cannot be `done` while any child is not `done` (or `abandoned`). | An Epic is not complete until all its Stories are. |

### 8.2 Relationship Maintenance

The Orchestrator is responsible for maintaining relationship consistency. When creating a child entity:

1. Create the child file with `parent_id` set to the parent's ID.
2. Update the parent file by appending a new version with the child's ID added to `children`.
3. Both updates are committed together.

When abandoning or removing a child:

1. Set the child's status to `done` with `resolution: abandoned`.
2. Optionally remove the child ID from the parent's `children` array (or leave it â€” the child's terminal state makes it inert).

---

## 9. Example Records

### 9.1 Epic

```jsonl
{"id":"E001","type":"epic","version":1,"status":"draft","title":"Operational Substrate","purpose":"Make EDIKT runnable in Claude Code via runbooks and templates â€” the foundation everything else builds on.","created_at":"2025-06-15T10:00:00Z","updated_at":"2025-06-15T10:00:00Z","parent_id":null,"children":["S001","S002","S003"],"dependencies":[],"run_id":"2025-06-15-edikt-bootstrap","tags":["epic-0","foundation"],"notes":null,"scope":"All scaffolding, governance standards, and agent definitions needed for manual governed execution.","target_outcomes":["A governed run can be executed manually without inventing structure.","All artifact templates and governance standards are in place."],"decomposition_notes":"Break into: repo scaffold setup, governance standards authoring, AGENTS.md creation."}
```

### 9.2 Story

```jsonl
{"id":"S001","type":"story","version":1,"status":"ready","title":"Establish Governance Standards","purpose":"Define DoR, DoD, and Verifier Rubric so that all subsequent work has explicit quality gates.","created_at":"2025-06-15T10:05:00Z","updated_at":"2025-06-15T10:30:00Z","parent_id":"E001","children":["T001","T002","T003"],"dependencies":[],"run_id":"2025-06-15-edikt-bootstrap","tags":["governance","standards"],"notes":null,"scope":"Author governance/standards/dor.md, dod.md, and verifier-rubric.md with full content per the Documentation Requirements.","target_outcomes":["An agent can determine if any backlog item is Ready or Done using the authored standards alone.","A Verifier can execute verification using only the standards and the Binding Standard."],"decomposition_notes":null}
```

### 9.3 Task

```jsonl
{"id":"T001","type":"task","version":1,"status":"ready","title":"Author Definition of Ready","purpose":"Define the conditions a backlog item must meet before work begins, enabling Builders to raise readiness objections and Orchestrators to gate work assignment.","created_at":"2025-06-15T10:10:00Z","updated_at":"2025-06-15T10:35:00Z","parent_id":"S001","children":[],"dependencies":[],"run_id":"2025-06-15-edikt-bootstrap","tags":["governance","dor"],"notes":null,"scope":"Author the Definition of Ready section in governance/standards/dor.md. In scope: required conditions (R1â€“R6), conditional conditions for governed mode (R7â€“R9), readiness objection protocol. Out of scope: Definition of Done, Verifier Rubric (separate tasks).","inputs":[{"description":"EDIKT Work Plan Â§9.1 (DoR requirements)","path":null,"entity_id":null},{"description":"Documentation Requirements Â§3 (Governance Standards acceptance criteria)","path":null,"entity_id":null}],"output_artifacts":[{"description":"Definition of Ready document","path":"governance/standards/dor.md"}],"acceptance_criteria":[{"id":"AC1","criterion":"governance/standards/dor.md exists and contains conditions R1â€“R6 as individually numbered, binary-testable conditions.","tsc_ref":null},{"id":"AC2","criterion":"Conditions R7â€“R9 are present and clearly labeled as applicable only in governed mode (light and/or full).","tsc_ref":null},{"id":"AC3","criterion":"A readiness objection protocol is defined specifying: who raises, what information is provided, who resolves, and what happens to the item's status.","tsc_ref":null},{"id":"AC4","criterion":"Each condition includes a 'Test' column or description that specifies how an agent determines pass/fail for that condition.","tsc_ref":null}],"verifier_recipe":[{"criterion_id":"AC1","steps":["Confirm file exists at governance/standards/dor.md.","Verify the file contains conditions numbered R1 through R6.","For each condition, confirm it is expressed as a binary-testable statement (can be evaluated to pass or fail without subjective judgment)."]},{"criterion_id":"AC2","steps":["Locate conditions R7, R8, and R9 in the document.","Confirm each is annotated with the governance mode(s) where it applies.","Verify R7 specifies 'Light, Full' and R8â€“R9 specify 'Full'."]},{"criterion_id":"AC3","steps":["Locate the readiness objection protocol section.","Confirm it specifies: (a) the Builder raises the objection, (b) the failing condition numbers are cited, (c) the Orchestrator resolves, (d) the item remains in Draft status until resolved."]},{"criterion_id":"AC4","steps":["For each condition R1â€“R9, confirm a test/evaluation method is provided.","Verify each test is specific enough that two independent agents would reach the same pass/fail conclusion."]}],"binding_standard_ref":null,"assigned_to":null}
```

### 9.4 Subtask

```jsonl
{"id":"ST001","type":"subtask","version":1,"status":"ready","title":"Draft R1â€“R3 conditions with test descriptions","purpose":"Produce the first half of the required DoR conditions to enable parallel review.","created_at":"2025-06-15T10:15:00Z","updated_at":"2025-06-15T10:40:00Z","parent_id":"T001","children":[],"dependencies":[],"run_id":"2025-06-15-edikt-bootstrap","tags":["governance","dor"],"notes":"R1 = scope bounded, R2 = binary AC, R3 = verifier recipe explicit.","scope":"Draft conditions R1, R2, and R3 for the Definition of Ready, each with a test description. Out of scope: R4â€“R9, readiness objection protocol.","inputs":[{"description":"EDIKT Work Plan Â§9.1","path":null,"entity_id":null}],"output_artifacts":[{"description":"Partial draft of dor.md covering R1â€“R3","path":"governance/standards/dor.md"}],"acceptance_criteria":[{"id":"AC1","criterion":"Conditions R1, R2, and R3 are present in governance/standards/dor.md with titles, descriptions, and test methods.","tsc_ref":null},{"id":"AC2","criterion":"Each condition's test method is specific enough for independent agent evaluation without clarifying questions.","tsc_ref":null}],"verifier_recipe":[{"criterion_id":"AC1","steps":["Open governance/standards/dor.md.","Confirm R1, R2, R3 are each present with a title, a description, and a test method."]},{"criterion_id":"AC2","steps":["Read each test method for R1â€“R3.","Assess whether the test is specific and unambiguous â€” could two agents independently evaluate it and agree?"]}],"binding_standard_ref":null,"assigned_to":"builder"}
```

### 9.5 State Transition Example

A task moving from `ready` to `in_progress` â€” the file `.beads/backlog/tasks/T001.jsonl` would have two lines:

```jsonl
{"id":"T001","type":"task","version":1,"status":"ready","title":"Author Definition of Ready","purpose":"...","created_at":"2025-06-15T10:10:00Z","updated_at":"2025-06-15T10:35:00Z","parent_id":"S001","children":[],"dependencies":[],"run_id":"2025-06-15-edikt-bootstrap","tags":["governance","dor"],"notes":null,"scope":"...","inputs":[...],"output_artifacts":[...],"acceptance_criteria":[...],"verifier_recipe":[...],"binding_standard_ref":null,"assigned_to":null}
{"id":"T001","type":"task","version":2,"status":"in_progress","title":"Author Definition of Ready","purpose":"...","created_at":"2025-06-15T10:10:00Z","updated_at":"2025-06-15T11:00:00Z","parent_id":"S001","children":[],"dependencies":[],"run_id":"2025-06-15-edikt-bootstrap","tags":["governance","dor"],"notes":null,"scope":"...","inputs":[...],"output_artifacts":[...],"acceptance_criteria":[...],"verifier_recipe":[...],"binding_standard_ref":null,"assigned_to":"builder"}
```

Note: `version` incremented, `updated_at` changed, `status` changed, `assigned_to` populated. All other fields remain present and unchanged.

---

## 10. Template Files

Templates are stored in `.beads/templates/` and contain a single JSONL line with placeholder values. Agents copy and populate these when creating new entities.

### 10.1 Task Template (`.beads/templates/task.jsonl`)

```jsonl
{"id":"T000","type":"task","version":1,"status":"draft","title":"","purpose":"","created_at":"","updated_at":"","parent_id":null,"children":[],"dependencies":[],"run_id":null,"tags":[],"notes":null,"scope":"","inputs":[],"output_artifacts":[],"acceptance_criteria":[],"verifier_recipe":[],"binding_standard_ref":null,"assigned_to":null}
```

Templates for other types follow the same pattern with the appropriate fields for their type (Â§5.2 for task/subtask, Â§5.3 for epic/story, plus all common fields from Â§5.1).

---

## 11. Compaction Protocol

Over time, the `.beads/backlog/` directory accumulates completed work items whose full history is no longer needed for active execution. Compaction summarizes completed work into snapshots, reducing context that agents must process while preserving the audit trail.

### 11.1 When to Compact

Compaction is triggered by the `edikt:learn` command, typically at run close or at Orchestrator discretion. Compaction candidates are entities that meet **all** of these criteria:

- Status is `done` (with `resolution: completed` or `resolution: abandoned`).
- No active (non-`done`) entity depends on this entity.
- The entity has been `done` for at least one session boundary (i.e., don't compact work that just finished â€” it may need near-term reference).

### 11.2 Compaction Output

A compaction snapshot is a single JSONL file in `.beads/compaction/` named:

```
<YYYY-MM-DD>-<short-slug>.jsonl
```

Example: `.beads/compaction/2025-06-20-bootstrap-complete.jsonl`

Each line in the snapshot is a **summary record** for one compacted entity:

```jsonl
{"id":"T001","type":"task","title":"Author Definition of Ready","status":"done","resolution":"completed","purpose":"...","parent_id":"S001","completed_at":"2025-06-16T14:00:00Z","output_artifacts":[{"description":"Definition of Ready document","path":"governance/standards/dor.md"}],"acceptance_criteria_summary":"4/4 criteria passed","verification_event_refs":["events/verify-2025-06-15-edikt-bootstrap.jsonl#T001"],"lessons":null}
```

**Summary record fields:**

| Field | Type | Description |
|---|---|---|
| `id` | string | Original entity ID. |
| `type` | enum | Entity type. |
| `title` | string | Entity title. |
| `status` | string | Always `done`. |
| `resolution` | string | `completed` or `abandoned`. |
| `purpose` | string | Original purpose statement. |
| `parent_id` | string \| null | Parent entity ID. |
| `completed_at` | string (ISO-8601) | When the entity was completed. |
| `output_artifacts` | array of objects | What was produced (paths for traceability). |
| `acceptance_criteria_summary` | string | Brief summary (e.g., "4/4 criteria passed" or "abandoned â€” criteria no longer applicable"). |
| `verification_event_refs` | array of strings | Pointers to verification events for full auditability. |
| `lessons` | string \| null | Any lessons learned captured during `edikt:learn`. |

### 11.3 Post-Compaction Cleanup

After a compaction snapshot is written and committed:

1. The compacted entity files are **removed** from `.beads/backlog/<type>/`. The full history remains in Git history and in the compaction snapshot's `verification_event_refs`.
2. Parent entities that referenced compacted children retain the child IDs in their `children` array. The child's summary can be looked up in the compaction snapshot if needed.
3. The compaction snapshot file is committed with a descriptive commit message referencing the compacted entity IDs.

### 11.4 Reconstructing Compacted History

If full history of a compacted entity is needed:

1. **Summary:** Read the compaction snapshot line for that entity ID.
2. **Full audit trail:** Follow `verification_event_refs` to the event logs.
3. **Complete file history:** Use `git log` and `git show` to retrieve the original `.beads/backlog/<type>/<id>.jsonl` from Git history.

---

## 12. Cross-Reference to Governance Standards

This section maps Beads fields to the Definition of Ready and Definition of Done conditions to confirm full coverage.

### 12.1 DoR Coverage

| DoR Condition | Beads Field(s) |
|---|---|
| R1: Scope is bounded | `scope` (Â§5.2, Â§5.3) |
| R2: Acceptance criteria are binary-testable | `acceptance_criteria` (Â§5.2) |
| R3: Verifier recipe is explicit | `verifier_recipe` (Â§5.2) |
| R4: Dependencies are declared | `dependencies` (Â§5.1), `inputs` (Â§5.2) |
| R5: Output artifacts are specified | `output_artifacts` (Â§5.2) |
| R6: Purpose is stated | `purpose` (Â§5.1) |
| R7: Linked to an active run | `run_id` (Â§5.1) |
| R8: AC trace to TSC | `acceptance_criteria[].tsc_ref` (Â§5.2) |
| R9: Binding Standard ref is current | `binding_standard_ref` (Â§5.2) |

### 12.2 DoD Coverage

| DoD Condition | Beads Field(s) / Mechanism |
|---|---|
| D1: All output artifacts exist | `output_artifacts[].path` â€” Verifier checks file existence |
| D2: All AC pass verification | `acceptance_criteria` evaluated per `verifier_recipe`; results in event logs |
| D3: Verification is recorded | `verification_event_refs` (Â§5.4) |
| D4: No unresolved remediation | `failure_count` (Â§5.5) â€” all zeroed or absent; `remediation_task_ids` items all `done` |
| D5: Builder and Verifier are distinct | Enforced by role protocol (AGENTS.md Â§5), not a Beads field |
| D6: Binding Standard criteria satisfied | `binding_standard_ref` + verification events |
| D7: Scope changes recorded | `run_id` links to `runs/<run-id>/scope-changes.yml` |

---

## 13. Role Permissions for Beads

Per AGENTS.md, only the Orchestrator manages Beads backlog items. This table summarizes:

| Operation | Orchestrator | Builder | Verifier | Council Member |
|---|---|---|---|---|
| Create entity | âœ… | âŒ | âŒ | âŒ |
| Update status | âœ… | âŒ | âŒ | âŒ |
| Update fields | âœ… | âŒ | âŒ | âŒ |
| Read entity | âœ… | âœ… (assigned items) | âœ… (items under review) | âŒ |
| Assign to role | âœ… | âŒ | âŒ | âŒ |

The Builder signals the Orchestrator when work is complete; the Orchestrator performs the status transition. The Verifier signals results; the Orchestrator records the verdict and transitions status.

---

## 14. Validation Checklist

This document satisfies its acceptance criteria if:

- [ ] A backlog can be created using only flat JSONL files following the schemas defined in Â§5
- [ ] Entities can be queried, updated (via append), and their current state determined by reading the last line (Â§6)
- [ ] The lifecycle model (Â§4) covers all states, valid transitions, and prohibited transitions
- [ ] Parent-child relationships (Â§8) are well-defined with enforceable invariants
- [ ] The schema is machine-parseable â€” agents can read and write entities without ambiguity
- [ ] Example records (Â§9) demonstrate realistic populated entities for all four types
- [ ] Compaction protocol (Â§11) defines when, how, and what to compact, with reconstruction path
- [ ] All DoR and DoD conditions map to specific Beads fields (Â§12)
- [ ] The backlog can be resumed after time away with minimal context loss (via last-line reads and compaction snapshots)
