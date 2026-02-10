# Runbook 5: Post-Mortem to Compaction

**Reference:** Operational Runbooks (Doc 10) Section 7
**Location:** `runbooks/post-mortem-compaction.md`

This runbook covers the end-to-end process from post-incident review through lessons capture, compaction execution, and reconstruction verification. It is invoked after an incident, failure, or significant anomaly has been identified during a governed run. The goal is to extract durable lessons, compact completed work into archival snapshots, and verify that compacted history remains recoverable from Git.

---

## Prerequisites

Before starting this runbook, ensure:

- The run has reached a stable state (no work items `in_progress` or `in_review`).
- The incident or anomaly has been identified and its scope is understood.
- The orchestrator has access to the directive event log for the affected run.
- Git history is intact for the affected repository.

---

## Step 1: Orchestrator Initiates Post-Mortem

**Actor:** Orchestrator
**Purpose:** Review the event log, identify incidents, and establish the scope of the post-mortem review.

### 1.1 Review Event Logs

Examine the directive event log for the affected run to identify:

- Events with `severity: error` or `severity: warn` that indicate the incident.
- The timeline of events leading up to and following the incident.
- Which commands, phases, and work items were active at the time of the incident.
- Any `governance_violation`, `redaction_violation`, or `alignment_check_failed` events.

```
# Locate the event log for the run
runs/<run-id>/events/

# Review events chronologically, filtering for warnings and errors
```

### 1.2 Identify Incident Boundaries

Determine:

| Boundary | Description |
|---|---|
| **Incident start** | The earliest event that indicates the onset of the anomaly or failure. |
| **Incident end** | The event where the incident was resolved or the system reached a stable state. |
| **Blast radius** | Which work items, criteria, agents, and artifacts were affected. |
| **Root cause hypothesis** | An initial hypothesis for the root cause, to be validated in council deliberation. |

### 1.3 Prepare Post-Mortem Brief

Document the incident boundaries and root cause hypothesis in a brief for the council. This brief should be factual and evidence-referenced (event IDs, timestamps, file paths) -- not speculative.

---

## Step 2: Council Deliberation -- Post-Incident Review

**Actor:** Orchestrator (convening council)
**Purpose:** Conduct a structured post-incident review through council deliberation.

### 2.1 Convene the Council

Invoke `edikt:council` with the `post_incident` workflow:

```
edikt:council
  run_id: <run-id>
  workflow: post_incident
  topic: "Post-incident review: <brief description of incident>"
  context:
    incident_start: <timestamp>
    incident_end: <timestamp>
    affected_items: [<work-item-ids>]
    root_cause_hypothesis: "<initial hypothesis>"
```

### 2.2 Council Deliberation Process

The `post_incident` workflow structures the deliberation as follows:

| Round | Focus | Expected Output |
|---|---|---|
| **Round 1: Facts** | Establish the factual timeline. Each council member reviews the evidence and confirms or corrects the timeline. | Agreed-upon incident timeline with event references. |
| **Round 2: Root Cause Analysis** | Identify the root cause(s). Distinguish between proximate causes (what happened) and systemic causes (why it happened). | Root cause determination with supporting evidence. |
| **Round 3: Remediation & Prevention** | Propose remediation for the immediate issue and preventive measures to avoid recurrence. | Actionable recommendations with ownership and priority. |

### 2.3 Record Council Decision

The council produces a decision record containing:

- Root cause determination (validated or revised from initial hypothesis).
- Remediation actions (immediate fixes).
- Preventive measures (systemic improvements).
- Lessons to be captured in Step 3.

---

## Step 3: Capture Lessons Learned

**Actor:** Orchestrator or designated Learn-phase agent
**Purpose:** Formalize the council's findings into durable knowledge artifacts.

### 3.1 Execute Lessons Capture

Invoke `edikt:learn` with `action:full` to capture lessons and prepare for compaction:

```
edikt:learn
  run_id: <run-id>
  action: full
```

This produces:

| Artifact | Description |
|---|---|
| **Architecture Decision Records (ADRs)** | For lessons that constitute architectural or governance decisions. Written to `governance/decisions/`. Each ADR documents the context, decision, and consequences. |
| **Updated TSC commentary** | For lessons that affect success criteria interpretation or future verification approach. |
| **Compaction snapshot lessons** | Lessons relevant to specific work items are attached to those items' compaction snapshots (created in Step 4). |

### 3.2 Validate Lessons Artifacts

Verify that:

- At least one lessons-learned artifact was produced (ADR, TSC update, or explicit "no lessons" determination with justification).
- ADRs reference the council decision that motivated them.
- Lessons are actionable and specific -- not vague platitudes.

---

## Step 4: Execute Compaction

**Actor:** Orchestrator or designated Learn-phase agent
**Purpose:** Compact completed entities into archival snapshots and clean up the active backlog, per Doc 4 Section 11 compaction protocol.

### 4.1 Candidacy Check

Determine which entities are eligible for compaction:

| Criterion | Rule |
|---|---|
| **Terminal state** | Entity must be in a terminal state: `done`, `verified`, `cancelled`, or `deferred`. Entities in `in_progress`, `in_review`, `blocked`, or `pending` are NOT eligible. |
| **No active dependents** | Entity must not have non-terminal dependents (other entities that depend on it and are still active). Compacting an entity with active dependents would break dependency chains. |
| **Verification complete** | For entities that went through verification, the verification record must be present and complete. Entities with missing verification are excluded. |

List candidate entities and confirm eligibility before proceeding.

### 4.2 Snapshot Creation

For each eligible entity, create a compaction snapshot:

```
.beads/compaction/<entity-id>/
  snapshot.yml      # Full entity state at time of compaction
  artifacts.yml     # References to all produced artifacts (paths + Git revisions)
  verification.yml  # Verification results summary
  lessons.yml       # Lessons learned attached to this entity (if any)
```

Each snapshot captures:

| Field | Description |
|---|---|
| `entity_id` | The compacted entity identifier. |
| `entity_type` | Epic, Story, Task, or Subtask. |
| `final_status` | Terminal status at time of compaction. |
| `compaction_timestamp` | ISO 8601 timestamp of compaction. |
| `artifact_refs` | Array of `{path, revision}` references to all produced artifacts. |
| `verification_summary` | Pass/fail counts and references to verification events. |
| `lessons` | Lessons learned entries, if any. |
| `git_commit_range` | The Git commit range covering this entity's lifecycle (first commit to last commit). |

### 4.3 Cleanup

After snapshots are created and validated:

1. **Remove compacted entities from the active backlog.** The entity is no longer tracked in the live backlog -- its authoritative record is now the compaction snapshot.
2. **Log compaction events.** For each compacted entity, log a `compaction_completed` event to the directive event log with the entity ID, snapshot path, and timestamp.
3. **Verify cleanup.** Confirm that compacted entities no longer appear in the active backlog and that their snapshots exist at the expected paths.

---

## Step 5: Reconstruction Verification

**Actor:** Orchestrator or designated verifier
**Purpose:** Demonstrate that the full history of a compacted entity can be recovered from Git, confirming that compaction does not destroy information.

### 5.1 Select a Compacted Entity for Verification

Choose at least one entity compacted in Step 4 as a reconstruction target. For critical incidents, verify reconstruction for all affected entities.

### 5.2 Recover History from Git

Use Git log and Git show to reconstruct the entity's full lifecycle from version control:

```bash
# Step A: Retrieve the commit range from the compaction snapshot
# The snapshot contains git_commit_range with first and last commits

# Step B: List all commits that touched the entity's artifacts
git log --oneline --all -- <artifact-path-1> <artifact-path-2> ...

# Example:
git log --oneline --all -- "runs/<run-id>/backlog/<entity-id>/*"
```

```bash
# Step C: Show the content of the entity at specific points in its lifecycle
# View the entity at its creation
git show <first-commit>:<artifact-path>

# View the entity at its final state before compaction
git show <last-commit>:<artifact-path>

# View intermediate states if needed
git show <mid-commit>:<artifact-path>
```

```bash
# Step D: Reconstruct the verification record
git log --oneline --all -- "runs/<run-id>/events/*" | grep <entity-id>

# View a specific verification event
git show <commit>:<event-path>
```

### 5.3 Validate Reconstruction Completeness

Confirm that the Git-recovered history matches the compaction snapshot:

| Check | Validation |
|---|---|
| **Entity lifecycle** | All state transitions (created, in_progress, in_review, verified, done) are recoverable from Git commits. |
| **Artifact content** | Every artifact referenced in `artifacts.yml` is retrievable via `git show <revision>:<path>`. |
| **Verification record** | Verification events for the entity are present in Git history and match the `verification.yml` summary. |
| **Lessons** | Any lessons attached to the entity are present in Git history. |

### 5.4 Record Reconstruction Result

Log the reconstruction verification outcome:

```yaml
event_type: reconstruction_verified
entity_id: <entity-id>
snapshot_path: .beads/compaction/<entity-id>/
git_commit_range: <first-commit>..<last-commit>
result: pass  # or fail
evidence: >
  All artifacts recoverable via git show. Entity lifecycle
  reconstructed from 7 commits spanning 2025-03-15 to 2025-03-18.
  Verification events confirmed present in event log history.
```

If reconstruction fails (any artifact or event cannot be recovered), the compaction for that entity MUST be rolled back: restore the entity to the active backlog and investigate the Git history gap before re-attempting compaction.

---

## Step 6: (Optional) Human Stakeholder Review

**Actor:** Orchestrator (facilitating) + Human stakeholders
**Purpose:** Present the post-mortem findings, lessons learned, and compaction results to human stakeholders for review and approval.

### 6.1 Prepare Review Package

Assemble the following for stakeholder review:

| Artifact | Purpose |
|---|---|
| Council decision record | Root cause, remediation, and preventive measures. |
| ADRs produced in Step 3 | Architectural or governance decisions resulting from the incident. |
| Compaction summary | List of compacted entities, snapshot locations, and cleanup confirmation. |
| Reconstruction verification result | Evidence that compacted history is recoverable. |

### 6.2 Conduct Review

Present the package to stakeholders. Record any additional actions, objections, or approvals.

### 6.3 Update Governance Artifacts

If the stakeholder review produces additional requirements:

- Create follow-up tasks in the backlog for the next run iteration.
- Update ADRs if stakeholder feedback modifies decisions.
- Log a `stakeholder_review_completed` event to the directive event log.

---

## Summary Checklist

| Step | Key Output | Validation |
|---|---|---|
| 1. Orchestrator Initiates Post-Mortem | Incident brief with timeline and blast radius | Event log reviewed, boundaries identified |
| 2. Council Deliberation | Root cause, remediation, preventive measures | Council decision record produced |
| 3. Capture Lessons Learned | ADRs, TSC updates, compaction snapshot lessons | At least one lessons artifact exists |
| 4. Execute Compaction | Compaction snapshots, cleaned backlog | Snapshots exist, backlog cleaned, events logged |
| 5. Reconstruction Verification | Git-based recovery of compacted entity history | `git log`/`git show` recovers all artifacts and events |
| 6. (Optional) Stakeholder Review | Review package, stakeholder approval | Review recorded, follow-up actions captured |
