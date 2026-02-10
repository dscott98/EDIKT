# Beads v0 Schema -- Operational Reference

**Source:** `_docs/edikt-beads-v0-schema.md`
**Purpose:** Agent-facing operational reference for reading, writing, and validating Beads work items. Covers entity schemas, lifecycle rules, parent-child invariants, JSONL examples, and governance cross-references.

---

## Table of Contents

1. [Entity Types and Hierarchy](#1-entity-types-and-hierarchy)
2. [Entity ID Scheme](#2-entity-id-scheme)
3. [Lifecycle States](#3-lifecycle-states)
4. [Field Schemas](#4-field-schemas)
5. [Record Format and Write Protocol](#5-record-format-and-write-protocol)
6. [File Organization](#6-file-organization)
7. [Parent-Child Invariants (PC1--PC5)](#7-parent-child-invariants-pc1pc5)
8. [Example JSONL Records](#8-example-jsonl-records)
9. [DoR and DoD Governance Cross-Reference](#9-dor-and-dod-governance-cross-reference)
10. [Role Permissions](#10-role-permissions)
11. [Compaction Protocol Summary](#11-compaction-protocol-summary)

---

## 1. Entity Types and Hierarchy

Beads defines four entity types in a strict hierarchy:

| Entity       | Prefix | Granularity                              | Contains               |
|--------------|--------|------------------------------------------|------------------------|
| **Epic**     | `E`    | Strategic objective or major deliverable  | Stories                |
| **Story**    | `S`    | A user-meaningful increment of value      | Tasks                  |
| **Task**     | `T`    | A single assignable unit of work          | Subtasks (optional)    |
| **Subtask**  | `ST`   | A decomposed step within a task           | Nothing (leaf node)    |

**Hierarchy rules:**

- Every Story belongs to exactly one Epic.
- Every Task belongs to exactly one Story.
- Every Subtask belongs to exactly one Task.
- Epics have no parent within Beads (they may reference a `run_id` for governance linkage).
- Subtasks are optional -- a Task with no Subtasks is a leaf-level work item.

---

## 2. Entity ID Scheme

### Format

```
<prefix><NNN>
```

| Entity   | Prefix | Examples          |
|----------|--------|-------------------|
| Epic     | `E`    | `E001`, `E002`    |
| Story    | `S`    | `S001`, `S015`    |
| Task     | `T`    | `T001`, `T042`    |
| Subtask  | `ST`   | `ST001`, `ST003`  |

### Assignment Rules

- IDs are assigned sequentially within each entity type, starting at `001`.
- IDs are **never reused**. If `T005` is deleted or abandoned, the next task is `T006`.
- The **Orchestrator** is responsible for assigning IDs. Builders and Verifiers do not create or renumber entities.
- If the backlog exceeds 999 items of a single type, extend to four digits (`T1000`). The prefix remains the distinguishing element.

### File Naming

The file name matches the entity ID:

```
.beads/backlog/tasks/T042.jsonl
.beads/backlog/epics/E001.jsonl
.beads/backlog/subtasks/ST015.jsonl
```

---

## 3. Lifecycle States

### 3.1 State Definitions

| State          | Meaning                                                                                  |
|----------------|------------------------------------------------------------------------------------------|
| `draft`        | Entity exists but is incomplete -- not all DoR conditions are met.                       |
| `ready`        | Entity satisfies all applicable Definition of Ready conditions. Work may begin.          |
| `in_progress`  | A Builder has been assigned and is actively working on the entity.                       |
| `in_review`    | Builder has signaled completion. The entity is awaiting verification.                    |
| `done`         | All acceptance criteria have been verified as passing. The entity is complete.            |
| `failed`       | Verification failed and remediation is pending or in progress.                           |
| `blocked`      | Work cannot proceed due to an unresolved dependency or upstream failure.                 |

### 3.2 Valid State Transitions

```
draft ----------> ready ----------> in_progress ----------> in_review
                    ^                     |                     |
                    |                     |                     |--> done
                    |                     |                     |
                    |                     v                     |--> failed --> in_progress
                    |                  blocked ------------------>|              (remediation)
                    |                     |                     |
                    |                     +--- (unblocked) ---->|
                    |                                           |
                    +-------- (scope change rewrites criteria) -+
```

### 3.3 Transition Rules

| From           | To             | Trigger                                                    | Who                           |
|----------------|----------------|------------------------------------------------------------|-------------------------------|
| `draft`        | `ready`        | All applicable DoR conditions satisfied                    | Orchestrator                  |
| `ready`        | `in_progress`  | Orchestrator assigns to Builder; Builder acknowledges      | Orchestrator                  |
| `in_progress`  | `in_review`    | Builder signals completion                                 | Orchestrator (on Builder signal) |
| `in_progress`  | `blocked`      | Dependency unavailable or upstream failure                 | Orchestrator                  |
| `in_review`    | `done`         | Verifier passes all acceptance criteria                    | Orchestrator (on Verifier signal) |
| `in_review`    | `failed`       | Verifier fails one or more acceptance criteria             | Orchestrator (on Verifier signal) |
| `failed`       | `in_progress`  | Remediation task assigned and Builder begins work          | Orchestrator                  |
| `blocked`      | `in_progress`  | Blocking condition resolved                                | Orchestrator                  |
| `blocked`      | `ready`        | Blocking condition resolved but reassignment needed        | Orchestrator                  |
| `failed`       | `ready`        | Scope change modifies criteria; re-readiness check needed  | Orchestrator                  |

### 3.4 Prohibited Transitions

- No entity may move backward to `draft` once it has reached `ready`, except via a formal scope change that invalidates the readiness criteria.
- No entity may transition directly from `in_progress` to `done` -- verification (`in_review`) is mandatory in governed mode.
- No entity may transition from `done` to any other state. `done` is terminal. If rework is needed on a completed item, a new task is created.

### 3.5 Terminal States

- `done` -- permanently terminal. The entity is complete and verified.
- Items may also be **abandoned** by setting status to `done` with a `resolution` field of `abandoned` and a `resolution_reason`. This preserves the audit trail without introducing a separate terminal state.

---

## 4. Field Schemas

### 4.1 Common Fields (All Entity Types)

Every Beads entity record includes these fields:

| Field          | Type                | Required | Description                                                                                       |
|----------------|---------------------|----------|---------------------------------------------------------------------------------------------------|
| `id`           | string              | Yes      | Entity ID (e.g., `T042`). Immutable after creation.                                              |
| `type`         | enum                | Yes      | One of: `epic`, `story`, `task`, `subtask`.                                                      |
| `version`      | integer             | Yes      | Monotonically increasing version number. Starts at `1`; incremented on every state change.       |
| `status`       | enum                | Yes      | Current lifecycle state (see Section 3.1).                                                        |
| `title`        | string              | Yes      | Short human-readable title (<=120 characters).                                                   |
| `purpose`      | string              | Yes      | Why this work matters -- its contribution to the parent entity or run. Maps to DoR condition R6. |
| `created_at`   | string (ISO-8601)   | Yes      | Timestamp of entity creation.                                                                     |
| `updated_at`   | string (ISO-8601)   | Yes      | Timestamp of most recent state change.                                                            |
| `parent_id`    | string or null      | Yes      | ID of the parent entity. `null` for Epics.                                                       |
| `children`     | array of strings    | Yes      | IDs of child entities. Empty array `[]` if none.                                                 |
| `dependencies` | array of strings    | Yes      | IDs of entities that must be `done` before this entity can begin. Maps to DoR condition R4.      |
| `run_id`       | string or null      | No       | Governed run ID (e.g., `2025-06-15-api-redesign`). `null` in ungoverned mode. Maps to DoR R7.   |
| `tags`         | array of strings    | No       | Freeform tags for filtering and observability (e.g., `["governance", "layer-1"]`).               |
| `notes`        | string or null      | No       | Freeform notes, context, or commentary.                                                           |

### 4.2 Work Fields (Task and Subtask Only)

These fields are required on Tasks and Subtasks -- the entities that represent directly assignable and verifiable work.

| Field                  | Type                | Required | Description                                                                                                                                                                          |
|------------------------|---------------------|----------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `scope`                | string              | Yes      | Explicit description of what is in scope. Where ambiguity is likely, also state what is out of scope. Maps to DoR condition R1.                                                      |
| `inputs`               | array of objects    | Yes      | Input artifacts or prerequisites. Each entry: `{"description": "...", "path": "..." or null, "entity_id": "..." or null}`. Maps to DoR condition R4.                                |
| `output_artifacts`     | array of objects    | Yes      | Files/artifacts to be produced. Each entry: `{"description": "...", "path": "..."}`. Path is the exact file location. Maps to DoR condition R5.                                      |
| `acceptance_criteria`  | array of objects    | Yes      | Binary-testable criteria. Each entry: `{"id": "AC<N>", "criterion": "...", "tsc_ref": "..." or null}`. `tsc_ref` links to a TSC ID in the run's `tsc.yml` (DoR R8). Maps to DoR R2. |
| `verifier_recipe`      | array of objects    | Yes      | Steps to verify each criterion. Each entry: `{"criterion_id": "AC<N>", "steps": ["step1", "step2", ...]}`. Maps to DoR condition R3.                                                |
| `binding_standard_ref` | string or null      | No       | Version/path of the Binding Standard this item is verified against. Required in full governance (DoR condition R9).                                                                   |
| `assigned_to`          | string or null      | No       | Role currently assigned (e.g., `"builder"`, `"verifier"`). `null` when unassigned.                                                                                                   |

### 4.3 Scope Fields (Epic and Story)

Epics and Stories carry high-level scope and decomposition guidance rather than directly executable work details.

| Field                   | Type              | Required | Description                                                        |
|-------------------------|-------------------|----------|--------------------------------------------------------------------|
| `scope`                 | string            | Yes      | High-level scope description.                                      |
| `target_outcomes`       | array of strings  | Yes      | What success looks like for this Epic or Story.                    |
| `decomposition_notes`   | string or null    | No       | Guidance for how this entity should be broken into children.       |

### 4.4 Resolution Fields (Applies When Terminal)

When an entity reaches `done`, these fields are populated:

| Field                       | Type                | Required               | Description                                                                                 |
|-----------------------------|---------------------|------------------------|---------------------------------------------------------------------------------------------|
| `resolution`                | enum                | Yes (at `done`)        | One of: `completed`, `abandoned`.                                                           |
| `resolution_reason`         | string or null      | Yes (if `abandoned`)   | Why the entity was abandoned.                                                               |
| `completed_at`              | string (ISO-8601)   | Yes (at `done`)        | Timestamp of completion.                                                                     |
| `verification_event_refs`   | array of strings    | No                     | References to `verify_result` event entries in `events/verify-<run-id>.jsonl`.              |

### 4.5 Failure and Remediation Fields

When an entity is in `failed` status:

| Field                     | Type              | Required             | Description                                                                                                                                            |
|---------------------------|-------------------|----------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------|
| `failure_count`           | object            | Yes (at `failed`)    | Per-criterion failure tracking. Keys are criterion IDs, values are integers. E.g., `{"AC1": 2, "AC3": 1}`. Used for remediation loop-breaking.        |
| `remediation_task_ids`    | array of strings  | No                   | IDs of remediation tasks created to address failures.                                                                                                  |
| `last_failure_evidence`   | array of objects  | No                   | Summary of the most recent verification failure. Each entry: `{"criterion_id": "AC<N>", "evidence": "...", "remediation": "..."}`.                     |

### 4.6 Field Applicability Summary

| Field Group        | Epic | Story | Task | Subtask |
|--------------------|------|-------|------|---------|
| Common (4.1)       | Yes  | Yes   | Yes  | Yes     |
| Work (4.2)         | No   | No    | Yes  | Yes     |
| Scope (4.3)        | Yes  | Yes   | No   | No      |
| Resolution (4.4)   | Yes  | Yes   | Yes  | Yes     |
| Failure (4.5)      | Yes  | Yes   | Yes  | Yes     |

---

## 5. Record Format and Write Protocol

### 5.1 JSONL Structure

Each `.jsonl` file contains one JSON object per line. Each line represents the entity's complete state at the time of that update. The **last line** in the file is the current state.

```
{"id":"T001","version":1,"status":"draft",...all fields...}
{"id":"T001","version":2,"status":"ready",...all fields...}
{"id":"T001","version":3,"status":"in_progress",...all fields...}
```

**Rules:**

- Every line is a complete, self-contained JSON object -- no references to prior lines.
- The `version` field increments by 1 with each new line.
- The `updated_at` field reflects when the line was written.
- Fields that have not changed are still present in every line (full snapshot, not delta).
- Lines are append-only. Existing lines are never modified or deleted (until compaction).

### 5.2 Write Protocol

1. Read the file and parse the last line to get the current state.
2. Apply the state change to produce a new complete record.
3. Increment `version` by 1.
4. Set `updated_at` to the current ISO-8601 timestamp.
5. Append the new record as a new line at the end of the file.
6. Commit to Git.

**Concurrency note:** In v0 (single-agent, sequential operation), write conflicts are not expected. If multi-agent operation is introduced before Beads tooling, agents must coordinate writes through the Orchestrator to avoid concurrent appends.

---

## 6. File Organization

### 6.1 Directory Structure

```
.beads/
+-- backlog/
|   +-- epics/
|   |   +-- <epic-id>.jsonl
|   +-- stories/
|   |   +-- <story-id>.jsonl
|   +-- tasks/
|   |   +-- <task-id>.jsonl
|   +-- subtasks/
|       +-- <subtask-id>.jsonl
+-- templates/
|   +-- epic.jsonl
|   +-- story.jsonl
|   +-- task.jsonl
|   +-- subtask.jsonl
+-- compaction/
    +-- <snapshot-id>.jsonl
```

### 6.2 Placement Rules

| Artifact         | Location                                    |
|------------------|---------------------------------------------|
| Active Epic      | `.beads/backlog/epics/E001.jsonl`           |
| Active Story     | `.beads/backlog/stories/S001.jsonl`         |
| Active Task      | `.beads/backlog/tasks/T001.jsonl`           |
| Active Subtask   | `.beads/backlog/subtasks/ST001.jsonl`       |
| Entity template  | `.beads/templates/<type>.jsonl`             |
| Compaction snap  | `.beads/compaction/<snapshot-id>.jsonl`      |

### 6.3 Querying the Backlog

Without dedicated tooling, agents query the backlog by:

1. **List entities:** `ls .beads/backlog/<type>/` to enumerate all entities of a type.
2. **Read current state:** Parse the **last line** of the target `.jsonl` file.
3. **Read history:** Parse all lines of the `.jsonl` file in order.
4. **Filter by status:** Read the last line of each file in a directory and filter by the `status` field.
5. **Resolve dependencies:** Read the `dependencies` array, then look up each referenced entity's current state to check if all are `done`.
6. **Traverse hierarchy:** Follow `parent_id` upward or `children` downward to navigate the entity tree.

---

## 7. Parent-Child Invariants (PC1--PC5)

These invariants must hold at all times. The Orchestrator is responsible for maintaining them.

### 7.1 Invariant Table

| #   | Invariant                  | Description                                                                                      |
|-----|----------------------------|--------------------------------------------------------------------------------------------------|
| PC1 | **Bidirectional linkage**  | If entity A lists B in `children`, then B's `parent_id` is A. Both directions must be consistent.|
| PC2 | **Type hierarchy**         | Epics contain Stories, Stories contain Tasks, Tasks contain Subtasks. No skipping levels. A Task cannot be a direct child of an Epic. |
| PC3 | **Single parent**          | Each entity has at most one parent (or null for Epics). No entity appears in multiple parents' `children` arrays. |
| PC4 | **No orphan children**     | If an entity has a `parent_id`, the parent entity must exist. Deleting a parent requires first reassigning or removing all children. |
| PC5 | **Cascade awareness**      | A parent cannot be `done` while any child is not `done` (or `abandoned`). An Epic is not complete until all its Stories are. |

### 7.2 Enforcement Rules

**PC1 -- Bidirectional linkage:**
- When creating a child entity, the Orchestrator must: (1) create the child file with `parent_id` set to the parent's ID, then (2) update the parent file by appending a new version with the child's ID added to `children`. Both updates are committed together.
- Validation: for any entity with `parent_id` set, check that the parent's `children` array contains this entity's ID. For any entity listing children, check each child's `parent_id` matches.

**PC2 -- Type hierarchy:**
- Permitted parent-child type pairs: Epic->Story, Story->Task, Task->Subtask.
- Validation: when setting `parent_id`, verify the parent's `type` is exactly one level above.

**PC3 -- Single parent:**
- An entity ID must appear in at most one parent's `children` array across the entire backlog.
- Validation: scan for duplicate membership across parent entities when adding a child.

**PC4 -- No orphan children:**
- If an entity references a `parent_id`, the corresponding file must exist in `.beads/backlog/<parent-type>/`.
- When abandoning a parent, all children must first be resolved (set to `done` with `resolution: abandoned` or reassigned).

**PC5 -- Cascade awareness:**
- Before transitioning a parent to `done`, verify that every entity in its `children` array has `status: done`.
- Children with `resolution: abandoned` count as `done` for cascade purposes.

### 7.3 Relationship Maintenance

When creating a child entity:

1. Create the child file with `parent_id` set to the parent's ID.
2. Update the parent file by appending a new version with the child's ID added to `children`.
3. Both updates are committed together.

When abandoning or removing a child:

1. Set the child's status to `done` with `resolution: abandoned`.
2. Optionally remove the child ID from the parent's `children` array (or leave it -- the child's terminal state makes it inert).

---

## 8. Example JSONL Records

All examples below are realistic single-line JSONL records. In actual `.jsonl` files, each record occupies exactly one line.

### 8.1 Epic

```jsonl
{"id":"E001","type":"epic","version":1,"status":"draft","title":"Operational Substrate","purpose":"Make EDIKT runnable in Claude Code via runbooks and templates -- the foundation everything else builds on.","created_at":"2025-06-15T10:00:00Z","updated_at":"2025-06-15T10:00:00Z","parent_id":null,"children":["S001","S002","S003"],"dependencies":[],"run_id":"2025-06-15-edikt-bootstrap","tags":["epic-0","foundation"],"notes":null,"scope":"All scaffolding, governance standards, and agent definitions needed for manual governed execution.","target_outcomes":["A governed run can be executed manually without inventing structure.","All artifact templates and governance standards are in place."],"decomposition_notes":"Break into: repo scaffold setup, governance standards authoring, AGENTS.md creation."}
```

**Field group breakdown for Epic:** Common fields (4.1) + Scope fields (4.3). No Work fields.

### 8.2 Story

```jsonl
{"id":"S001","type":"story","version":1,"status":"ready","title":"Establish Governance Standards","purpose":"Define DoR, DoD, and Verifier Rubric so that all subsequent work has explicit quality gates.","created_at":"2025-06-15T10:05:00Z","updated_at":"2025-06-15T10:30:00Z","parent_id":"E001","children":["T001","T002","T003"],"dependencies":[],"run_id":"2025-06-15-edikt-bootstrap","tags":["governance","standards"],"notes":null,"scope":"Author governance/standards/dor.md, dod.md, and verifier-rubric.md with full content per the Documentation Requirements.","target_outcomes":["An agent can determine if any backlog item is Ready or Done using the authored standards alone.","A Verifier can execute verification using only the standards and the Binding Standard."],"decomposition_notes":null}
```

**Field group breakdown for Story:** Common fields (4.1) + Scope fields (4.3). No Work fields.

### 8.3 Task

```jsonl
{"id":"T001","type":"task","version":1,"status":"ready","title":"Author Definition of Ready","purpose":"Define the conditions a backlog item must meet before work begins, enabling Builders to raise readiness objections and Orchestrators to gate work assignment.","created_at":"2025-06-15T10:10:00Z","updated_at":"2025-06-15T10:35:00Z","parent_id":"S001","children":[],"dependencies":[],"run_id":"2025-06-15-edikt-bootstrap","tags":["governance","dor"],"notes":null,"scope":"Author the Definition of Ready section in governance/standards/dor.md. In scope: required conditions (R1-R6), conditional conditions for governed mode (R7-R9), readiness objection protocol. Out of scope: Definition of Done, Verifier Rubric (separate tasks).","inputs":[{"description":"EDIKT Work Plan S9.1 (DoR requirements)","path":null,"entity_id":null},{"description":"Documentation Requirements S3 (Governance Standards acceptance criteria)","path":null,"entity_id":null}],"output_artifacts":[{"description":"Definition of Ready document","path":"governance/standards/dor.md"}],"acceptance_criteria":[{"id":"AC1","criterion":"governance/standards/dor.md exists and contains conditions R1-R6 as individually numbered, binary-testable conditions.","tsc_ref":null},{"id":"AC2","criterion":"Conditions R7-R9 are present and clearly labeled as applicable only in governed mode (light and/or full).","tsc_ref":null},{"id":"AC3","criterion":"A readiness objection protocol is defined specifying: who raises, what information is provided, who resolves, and what happens to the item's status.","tsc_ref":null},{"id":"AC4","criterion":"Each condition includes a 'Test' column or description that specifies how an agent determines pass/fail for that condition.","tsc_ref":null}],"verifier_recipe":[{"criterion_id":"AC1","steps":["Confirm file exists at governance/standards/dor.md.","Verify the file contains conditions numbered R1 through R6.","For each condition, confirm it is expressed as a binary-testable statement (can be evaluated to pass or fail without subjective judgment)."]},{"criterion_id":"AC2","steps":["Locate conditions R7, R8, and R9 in the document.","Confirm each is annotated with the governance mode(s) where it applies.","Verify R7 specifies 'Light, Full' and R8-R9 specify 'Full'."]},{"criterion_id":"AC3","steps":["Locate the readiness objection protocol section.","Confirm it specifies: (a) the Builder raises the objection, (b) the failing condition numbers are cited, (c) the Orchestrator resolves, (d) the item remains in Draft status until resolved."]},{"criterion_id":"AC4","steps":["For each condition R1-R9, confirm a test/evaluation method is provided.","Verify each test is specific enough that two independent agents would reach the same pass/fail conclusion."]}],"binding_standard_ref":null,"assigned_to":null}
```

**Field group breakdown for Task:** Common fields (4.1) + Work fields (4.2). No Scope fields (4.3).

### 8.4 Subtask

```jsonl
{"id":"ST001","type":"subtask","version":1,"status":"ready","title":"Draft R1-R3 conditions with test descriptions","purpose":"Produce the first half of the required DoR conditions to enable parallel review.","created_at":"2025-06-15T10:15:00Z","updated_at":"2025-06-15T10:40:00Z","parent_id":"T001","children":[],"dependencies":[],"run_id":"2025-06-15-edikt-bootstrap","tags":["governance","dor"],"notes":"R1 = scope bounded, R2 = binary AC, R3 = verifier recipe explicit.","scope":"Draft conditions R1, R2, and R3 for the Definition of Ready, each with a test description. Out of scope: R4-R9, readiness objection protocol.","inputs":[{"description":"EDIKT Work Plan S9.1","path":null,"entity_id":null}],"output_artifacts":[{"description":"Partial draft of dor.md covering R1-R3","path":"governance/standards/dor.md"}],"acceptance_criteria":[{"id":"AC1","criterion":"Conditions R1, R2, and R3 are present in governance/standards/dor.md with titles, descriptions, and test methods.","tsc_ref":null},{"id":"AC2","criterion":"Each condition's test method is specific enough for independent agent evaluation without clarifying questions.","tsc_ref":null}],"verifier_recipe":[{"criterion_id":"AC1","steps":["Open governance/standards/dor.md.","Confirm R1, R2, R3 are each present with a title, a description, and a test method."]},{"criterion_id":"AC2","steps":["Read each test method for R1-R3.","Assess whether the test is specific and unambiguous -- could two agents independently evaluate it and agree?"]}],"binding_standard_ref":null,"assigned_to":"builder"}
```

**Field group breakdown for Subtask:** Common fields (4.1) + Work fields (4.2). No Scope fields (4.3).

### 8.5 State Transition Example (Multi-Line JSONL)

A task file (`.beads/backlog/tasks/T001.jsonl`) with two versions showing the `ready` to `in_progress` transition:

```jsonl
{"id":"T001","type":"task","version":1,"status":"ready","title":"Author Definition of Ready","purpose":"Define the conditions a backlog item must meet before work begins.","created_at":"2025-06-15T10:10:00Z","updated_at":"2025-06-15T10:35:00Z","parent_id":"S001","children":[],"dependencies":[],"run_id":"2025-06-15-edikt-bootstrap","tags":["governance","dor"],"notes":null,"scope":"Author DoR conditions R1-R9 and readiness objection protocol.","inputs":[],"output_artifacts":[{"description":"Definition of Ready document","path":"governance/standards/dor.md"}],"acceptance_criteria":[{"id":"AC1","criterion":"File exists with R1-R6 as binary-testable conditions.","tsc_ref":null}],"verifier_recipe":[{"criterion_id":"AC1","steps":["Confirm file exists.","Verify R1-R6 present."]}],"binding_standard_ref":null,"assigned_to":null}
{"id":"T001","type":"task","version":2,"status":"in_progress","title":"Author Definition of Ready","purpose":"Define the conditions a backlog item must meet before work begins.","created_at":"2025-06-15T10:10:00Z","updated_at":"2025-06-15T11:00:00Z","parent_id":"S001","children":[],"dependencies":[],"run_id":"2025-06-15-edikt-bootstrap","tags":["governance","dor"],"notes":null,"scope":"Author DoR conditions R1-R9 and readiness objection protocol.","inputs":[],"output_artifacts":[{"description":"Definition of Ready document","path":"governance/standards/dor.md"}],"acceptance_criteria":[{"id":"AC1","criterion":"File exists with R1-R6 as binary-testable conditions.","tsc_ref":null}],"verifier_recipe":[{"criterion_id":"AC1","steps":["Confirm file exists.","Verify R1-R6 present."]}],"binding_standard_ref":null,"assigned_to":"builder"}
```

**What changed between versions:** `version` incremented (1 -> 2), `updated_at` changed, `status` changed (`ready` -> `in_progress`), `assigned_to` populated (`null` -> `"builder"`). All other fields remain present and unchanged.

### 8.6 Terminal State Example (Task Completed)

```jsonl
{"id":"T001","type":"task","version":4,"status":"done","title":"Author Definition of Ready","purpose":"Define the conditions a backlog item must meet before work begins.","created_at":"2025-06-15T10:10:00Z","updated_at":"2025-06-16T14:00:00Z","parent_id":"S001","children":[],"dependencies":[],"run_id":"2025-06-15-edikt-bootstrap","tags":["governance","dor"],"notes":null,"scope":"Author DoR conditions R1-R9 and readiness objection protocol.","inputs":[],"output_artifacts":[{"description":"Definition of Ready document","path":"governance/standards/dor.md"}],"acceptance_criteria":[{"id":"AC1","criterion":"File exists with R1-R6 as binary-testable conditions.","tsc_ref":null}],"verifier_recipe":[{"criterion_id":"AC1","steps":["Confirm file exists.","Verify R1-R6 present."]}],"binding_standard_ref":null,"assigned_to":"verifier","resolution":"completed","resolution_reason":null,"completed_at":"2025-06-16T14:00:00Z","verification_event_refs":["events/verify-2025-06-15-edikt-bootstrap.jsonl#T001"]}
```

### 8.7 Failed State Example

```jsonl
{"id":"T005","type":"task","version":3,"status":"failed","title":"Author Verifier Rubric","purpose":"Define the rubric Verifiers use to evaluate work items.","created_at":"2025-06-15T11:00:00Z","updated_at":"2025-06-16T16:30:00Z","parent_id":"S001","children":[],"dependencies":["T001"],"run_id":"2025-06-15-edikt-bootstrap","tags":["governance","verifier"],"notes":"AC2 failed: rubric did not include scoring thresholds.","scope":"Author governance/standards/verifier-rubric.md.","inputs":[{"description":"DoR and DoD documents","path":"governance/standards/","entity_id":null}],"output_artifacts":[{"description":"Verifier Rubric document","path":"governance/standards/verifier-rubric.md"}],"acceptance_criteria":[{"id":"AC1","criterion":"File exists at governance/standards/verifier-rubric.md.","tsc_ref":null},{"id":"AC2","criterion":"Rubric includes scoring thresholds for pass/fail determination.","tsc_ref":null}],"verifier_recipe":[{"criterion_id":"AC1","steps":["Confirm file exists."]},{"criterion_id":"AC2","steps":["Verify scoring thresholds are present."]}],"binding_standard_ref":null,"assigned_to":"builder","failure_count":{"AC2":1},"remediation_task_ids":["T006"],"last_failure_evidence":[{"criterion_id":"AC2","evidence":"No scoring thresholds found in document. Only qualitative guidance present.","remediation":"Add explicit numeric or binary thresholds for each rubric dimension."}]}
```

---

## 9. DoR and DoD Governance Cross-Reference

### 9.1 Definition of Ready (DoR) Coverage

This table maps each DoR condition to the Beads field(s) that satisfy it, enabling agents to validate readiness programmatically.

| DoR Condition                          | Beads Field(s)                                  | Field Section | Entity Types       | Governance Mode |
|----------------------------------------|-------------------------------------------------|---------------|--------------------|-----------------|
| R1: Scope is bounded                   | `scope`                                         | 4.2, 4.3      | All                | All             |
| R2: Acceptance criteria are binary-testable | `acceptance_criteria`                       | 4.2           | Task, Subtask      | All             |
| R3: Verifier recipe is explicit        | `verifier_recipe`                               | 4.2           | Task, Subtask      | All             |
| R4: Dependencies are declared          | `dependencies` (4.1), `inputs` (4.2)            | 4.1, 4.2      | All (deps); T/ST (inputs) | All       |
| R5: Output artifacts are specified     | `output_artifacts`                              | 4.2           | Task, Subtask      | All             |
| R6: Purpose is stated                  | `purpose`                                       | 4.1           | All                | All             |
| R7: Linked to an active run            | `run_id`                                        | 4.1           | All                | Light, Full     |
| R8: AC trace to TSC                    | `acceptance_criteria[].tsc_ref`                 | 4.2           | Task, Subtask      | Full            |
| R9: Binding Standard ref is current    | `binding_standard_ref`                          | 4.2           | Task, Subtask      | Full            |

### 9.2 Definition of Done (DoD) Coverage

This table maps each DoD condition to the Beads field(s) or mechanism that satisfies it.

| DoD Condition                          | Beads Field(s) / Mechanism                                                                            | Field Section |
|----------------------------------------|-------------------------------------------------------------------------------------------------------|---------------|
| D1: All output artifacts exist         | `output_artifacts[].path` -- Verifier checks file existence                                           | 4.2           |
| D2: All AC pass verification           | `acceptance_criteria` evaluated per `verifier_recipe`; results in event logs                          | 4.2           |
| D3: Verification is recorded           | `verification_event_refs`                                                                             | 4.4           |
| D4: No unresolved remediation          | `failure_count` (all zeroed or absent); `remediation_task_ids` items all `done`                       | 4.5           |
| D5: Builder and Verifier are distinct  | Enforced by role protocol (AGENTS.md), not a Beads field                                              | N/A           |
| D6: Binding Standard criteria satisfied| `binding_standard_ref` + verification events                                                          | 4.2, 4.4      |
| D7: Scope changes recorded             | `run_id` links to `runs/<run-id>/scope-changes.yml`                                                  | 4.1           |

### 9.3 Readiness Validation Checklist (For Agents)

To validate that a Task or Subtask satisfies DoR, check:

1. `scope` is non-empty and describes boundaries (R1).
2. `acceptance_criteria` is non-empty; each entry has `id` and `criterion` that is binary-testable (R2).
3. `verifier_recipe` is non-empty; each entry maps to a criterion via `criterion_id` (R3).
4. `dependencies` lists all prerequisite entity IDs; `inputs` describes all input artifacts (R4).
5. `output_artifacts` is non-empty; each entry has `description` and `path` (R5).
6. `purpose` is non-empty (R6).
7. (Governed) `run_id` is non-null and references an active run (R7).
8. (Full governance) Every `acceptance_criteria` entry has a non-null `tsc_ref` (R8).
9. (Full governance) `binding_standard_ref` is non-null and references a current standard (R9).

### 9.4 Done Validation Checklist (For Agents)

To validate that a Task or Subtask satisfies DoD, check:

1. Every `output_artifacts[].path` file exists on disk (D1).
2. All `acceptance_criteria` have been evaluated per `verifier_recipe` and passed (D2).
3. `verification_event_refs` is non-empty (D3).
4. `failure_count` is absent or all values are zero; all `remediation_task_ids` entities are `done` (D4).
5. The entity was built and verified by different roles (D5 -- enforced by protocol).
6. (Full governance) `binding_standard_ref` criteria are satisfied per verification events (D6).
7. (Governed) Any scope changes are recorded in the run's `scope-changes.yml` (D7).

---

## 10. Role Permissions

Per AGENTS.md, only the Orchestrator manages Beads backlog items.

| Operation       | Orchestrator | Builder                    | Verifier                     | Council Member |
|-----------------|--------------|----------------------------|------------------------------|----------------|
| Create entity   | Yes          | No                         | No                           | No             |
| Update status   | Yes          | No                         | No                           | No             |
| Update fields   | Yes          | No                         | No                           | No             |
| Read entity     | Yes          | Yes (assigned items)       | Yes (items under review)     | No             |
| Assign to role  | Yes          | No                         | No                           | No             |

The Builder signals the Orchestrator when work is complete; the Orchestrator performs the status transition. The Verifier signals results; the Orchestrator records the verdict and transitions status.

---

## 11. Compaction Protocol Summary

### When to Compact

Compaction is triggered by the `edikt:learn` command, typically at run close or at Orchestrator discretion. Candidates must meet all criteria:

- Status is `done` (with `resolution: completed` or `resolution: abandoned`).
- No active (non-`done`) entity depends on this entity.
- The entity has been `done` for at least one session boundary.

### Compaction Output

A compaction snapshot is a single JSONL file in `.beads/compaction/` named `<YYYY-MM-DD>-<short-slug>.jsonl`.

**Summary record fields:**

| Field                          | Type              | Description                                               |
|--------------------------------|-------------------|-----------------------------------------------------------|
| `id`                           | string            | Original entity ID.                                       |
| `type`                         | enum              | Entity type.                                              |
| `title`                        | string            | Entity title.                                             |
| `status`                       | string            | Always `done`.                                            |
| `resolution`                   | string            | `completed` or `abandoned`.                               |
| `purpose`                      | string            | Original purpose statement.                               |
| `parent_id`                    | string or null    | Parent entity ID.                                         |
| `completed_at`                 | string (ISO-8601) | When the entity was completed.                            |
| `output_artifacts`             | array of objects  | What was produced (paths for traceability).                |
| `acceptance_criteria_summary`  | string            | Brief summary (e.g., "4/4 criteria passed").              |
| `verification_event_refs`      | array of strings  | Pointers to verification events for full auditability.    |
| `lessons`                      | string or null    | Any lessons learned captured during `edikt:learn`.        |

### Post-Compaction Cleanup

1. Compacted entity files are removed from `.beads/backlog/<type>/`. Full history remains in Git and in the compaction snapshot's `verification_event_refs`.
2. Parent entities that referenced compacted children retain the child IDs in their `children` array.
3. The compaction snapshot file is committed with a descriptive commit message.

### Reconstructing Compacted History

1. **Summary:** Read the compaction snapshot line for that entity ID.
2. **Full audit trail:** Follow `verification_event_refs` to the event logs.
3. **Complete file history:** Use `git log` and `git show` to retrieve the original `.jsonl` from Git history.
