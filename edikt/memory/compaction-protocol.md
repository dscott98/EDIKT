# Compaction Protocol -- Operational Reference

**Source:** `_docs/edikt-beads-v0-schema.md` Section 11
**Purpose:** Define when and how completed Beads entities are compacted into summary snapshots, including triggers, candidacy criteria, snapshot format, cleanup rules, and reconstruction paths.

---

## 1. Compaction Triggers

Compaction reduces the active backlog by summarizing completed work items into archival snapshots. It is triggered under the following conditions:

| Trigger | Description |
|---------|-------------|
| `edikt:learn` command | The primary trigger. Compaction runs as part of the learning/archival phase. |
| Run close | At the end of a governed run, the Orchestrator invokes compaction to archive all completed work from the run. |
| Orchestrator discretion | The Orchestrator may invoke compaction at any time when the backlog has accumulated a significant number of completed items that are no longer needed for active reference. |

Compaction is never automatic. It is always initiated by an explicit command or Orchestrator decision.

---

## 2. Candidacy Criteria

An entity is eligible for compaction only if it meets **all** of the following criteria:

| # | Criterion | Rationale |
|---|-----------|-----------|
| C1 | Status is `done` (with `resolution: completed` or `resolution: abandoned`). | Only terminal entities are compacted. Active or failed items remain in the backlog. |
| C2 | No active (non-`done`) entity depends on this entity. | If another entity's `dependencies` array references this entity and that entity is not yet `done`, the compacted entity must remain accessible for dependency resolution. |
| C3 | The entity has been `done` for at least one session boundary. | Recently completed work may need near-term reference for context, verification follow-up, or related task execution. The one-session-boundary rule prevents premature compaction. |

**Evaluation order:** The Orchestrator evaluates all `done` entities in the backlog, filters by C1-C3, and produces the candidate list. Entities that fail any criterion are skipped and remain in the backlog.

---

## 3. Snapshot Format

### 3.1 File Naming

Compaction snapshots are stored in `.beads/compaction/` with the naming convention:

```
<YYYY-MM-DD>-<short-slug>.jsonl
```

- `YYYY-MM-DD` -- the date the compaction was performed.
- `short-slug` -- a brief, descriptive label for the compaction batch (e.g., `bootstrap-complete`, `sprint-2-cleanup`).

**Example:** `.beads/compaction/2025-06-20-bootstrap-complete.jsonl`

### 3.2 JSONL Structure

Each compaction snapshot file is a JSONL file where each line is a **summary record** for one compacted entity. The file contains one line per compacted entity, in no required order.

```
{"id":"T001","type":"task","title":"Author Definition of Ready","status":"done","resolution":"completed",...}
{"id":"T002","type":"task","title":"Author Definition of Done","status":"done","resolution":"completed",...}
{"id":"ST001","type":"subtask","title":"Draft R1-R3 conditions","status":"done","resolution":"completed",...}
```

Each line is a self-contained JSON object. No line references another line within the snapshot.

---

## 4. Snapshot Record Fields

Each summary record in a compaction snapshot contains the following fields. These match the specification in Doc 4 Section 11.2.

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Original entity ID (e.g., `T001`, `S003`). Preserved exactly as assigned during entity creation. Used as the lookup key when searching compaction snapshots. |
| `type` | enum | Entity type. One of: `epic`, `story`, `task`, `subtask`. Preserved from the original entity. |
| `title` | string | Entity title. The short human-readable title (<=120 characters) from the original entity. |
| `status` | string | Always `done`. Only terminal entities are compacted, and all compacted records carry `done` as their status. |
| `resolution` | string | Terminal resolution. One of: `completed` (work was finished and verified) or `abandoned` (work was intentionally stopped). |
| `purpose` | string | Original purpose statement. Explains why this work mattered -- its contribution to the parent entity or run. Preserved verbatim from the entity's last version. |
| `parent_id` | string or null | Parent entity ID (e.g., `S001` for a task within that story). `null` for Epics. Retained for hierarchy reconstruction. |
| `completed_at` | string (ISO-8601) | Timestamp of when the entity reached `done` status. Copied from the entity's resolution fields. |
| `output_artifacts` | array of objects | What was produced. Each entry: `{"description": "...", "path": "..."}`. Paths are preserved for traceability -- a reader can verify that the artifacts still exist at the declared locations. |
| `acceptance_criteria_summary` | string | Brief summary of verification results. Format examples: `"4/4 criteria passed"`, `"3/3 criteria passed"`, `"abandoned -- criteria no longer applicable"`. This replaces the full `acceptance_criteria` and `verifier_recipe` arrays to reduce snapshot size. |
| `verification_event_refs` | array of strings | Pointers to verification event entries in the event log files. Format: `"events/verify-<run-id>.jsonl#<entity-id>"`. These references enable full auditability by linking to the detailed verification records. |
| `lessons` | string or null | Any lessons learned captured during the `edikt:learn` phase. `null` if no lessons were recorded. Used for knowledge transfer and process improvement. |

---

## 5. Post-Compaction Cleanup

After a compaction snapshot is written and committed, the following cleanup steps are performed:

### 5.1 Remove Compacted Entity Files

The compacted entity's JSONL file is **removed** from `.beads/backlog/<type>/`. For example, if `T001` is compacted, the file `.beads/backlog/tasks/T001.jsonl` is deleted from the working tree.

The full file history (all append-only version lines) remains available through:
- Git history (`git log` and `git show` can retrieve any prior version of the file).
- The compaction snapshot's `verification_event_refs` (which link to the verification event logs).

### 5.2 Parent References Retained

Parent entities that referenced compacted children **retain** the child IDs in their `children` array. The `children` array is not modified during compaction. If a reader encounters a child ID that does not have a corresponding file in `.beads/backlog/`, they should look up the child's summary in the compaction snapshots in `.beads/compaction/`.

### 5.3 Commit with Descriptive Message

The compaction snapshot file creation and the backlog file removals are committed together with a descriptive commit message that references the compacted entity IDs. Example commit message:

```
beads: compact completed entities [T001, T002, ST001]

Snapshot: .beads/compaction/2025-06-20-bootstrap-complete.jsonl
Removed from backlog: T001.jsonl, T002.jsonl, ST001.jsonl
```

---

## 6. Reconstruction Path

If full history of a compacted entity is needed after compaction, three methods are available, ordered from least to most effort:

### 6.1 Method 1: Summary Read (Quick Reference)

Read the compaction snapshot line for the target entity ID.

**Steps:**
1. List files in `.beads/compaction/`.
2. Search each snapshot file for a line containing the entity ID.
3. Parse the matching JSON line to get the summary record.

**What you get:** Entity ID, type, title, resolution, purpose, parent linkage, completion timestamp, output artifact paths, acceptance criteria summary, verification references, and lessons learned.

**When to use:** When you need a quick overview of what the entity was, what it produced, and whether it passed verification.

### 6.2 Method 2: Verification Event Ref Follow (Audit Trail)

Follow the `verification_event_refs` from the summary record to the full verification event logs.

**Steps:**
1. Obtain the summary record via Method 1.
2. Parse the `verification_event_refs` array (e.g., `"events/verify-2025-06-15-edikt-bootstrap.jsonl#T001"`).
3. Open the referenced event log file.
4. Locate the entries for the target entity ID.

**What you get:** Full verification details including per-criterion pass/fail results, evidence, timestamps, and verifier identity.

**When to use:** When you need to understand how verification was conducted, what evidence was evaluated, or to audit the verification chain.

### 6.3 Method 3: Git History (Complete File Recovery)

Use Git to retrieve the original `.beads/backlog/<type>/<id>.jsonl` file from repository history.

**Steps:**
1. Run `git log --all -- .beads/backlog/<type>/<id>.jsonl` to find commits that touched the file.
2. Run `git show <commit>:.beads/backlog/<type>/<id>.jsonl` to retrieve the file contents at a specific commit.
3. Parse all lines of the recovered file to reconstruct the entity's full version history (every state transition, field change, and timestamp).

**What you get:** The complete append-only JSONL file with every version of the entity from creation through completion. This is the full, unabridged history.

**When to use:** When you need to reconstruct the exact sequence of state transitions, understand when and how fields changed, or recover the entity for re-analysis.

---

## 7. Example Compaction Snapshot Record

Below is an example of a single summary record line within a compaction snapshot file (`.beads/compaction/2025-06-20-bootstrap-complete.jsonl`):

```jsonl
{"id":"T001","type":"task","title":"Author Definition of Ready","status":"done","resolution":"completed","purpose":"Define the conditions a backlog item must meet before work begins, enabling Builders to raise readiness objections and Orchestrators to gate work assignment.","parent_id":"S001","completed_at":"2025-06-16T14:00:00Z","output_artifacts":[{"description":"Definition of Ready document","path":"governance/standards/dor.md"}],"acceptance_criteria_summary":"4/4 criteria passed","verification_event_refs":["events/verify-2025-06-15-edikt-bootstrap.jsonl#T001"],"lessons":null}
```

**Field-by-field breakdown:**

| Field | Value | Notes |
|-------|-------|-------|
| `id` | `"T001"` | Original task ID, preserved for lookup. |
| `type` | `"task"` | Entity type. |
| `title` | `"Author Definition of Ready"` | Human-readable title. |
| `status` | `"done"` | Always `done` in compaction records. |
| `resolution` | `"completed"` | Work was finished and verified. |
| `purpose` | `"Define the conditions..."` | Original purpose statement, verbatim. |
| `parent_id` | `"S001"` | This task belonged to Story S001. |
| `completed_at` | `"2025-06-16T14:00:00Z"` | When the entity reached `done`. |
| `output_artifacts` | `[{"description":"...","path":"governance/standards/dor.md"}]` | The artifact produced, with its file path. |
| `acceptance_criteria_summary` | `"4/4 criteria passed"` | All 4 acceptance criteria passed verification. |
| `verification_event_refs` | `["events/verify-2025-06-15-edikt-bootstrap.jsonl#T001"]` | Pointer to the verification event log entry. |
| `lessons` | `null` | No lessons were captured for this entity. |
