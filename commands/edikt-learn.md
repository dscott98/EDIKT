# edikt:learn Command Spec

**Command:** `edikt:learn`
**Primary Phase:** Learn
**Source:** Doc 8 Section 2.8

---

## Intent

Capture lessons learned, execute compaction of completed work, and determine run disposition. This command closes the governance loop by reflecting on the run's outcomes: extracting lessons from the build-verify cycle, compacting completed beads into archival snapshots, updating TSC statuses to reflect verification outcomes, and producing a disposition recommendation (certify, iterate, or pause). The Learn phase ensures that knowledge is not lost between runs and that the artifact space remains manageable.

---

## Parameters

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `run_id` | string | Yes | -- | Unique identifier for the run. The run must exist, though it need not be in an active state (completed or paused runs may also undergo learning). |
| `action` | enum: `full` \| `compact_only` \| `lessons_only` | No | `full` | Controls which aspects of the Learn phase are executed. `full` performs both lessons capture and compaction, then determines disposition. `compact_only` performs compaction without lessons capture. `lessons_only` captures lessons without compaction. |

---

## Preconditions

| ID | Condition | Description |
|---|---|---|
| PRE-L1 | Run exists | The run identified by `run_id` must exist. Unlike most commands, the run need not be strictly active -- a completed or paused run may undergo learning. However, the run directory and its artifacts must be intact. |
| PRE-L2 | All planned tasks in terminal or stable state | Every task in the backlog must be in a terminal state (`done`, `verified`, `cancelled`) or a stable state (`blocked` with documented reason, `deferred` with rationale). No tasks may be `in_progress` or `in_review`. Violation produces ERR_WORK_IN_FLIGHT. |
| PRE-L3 | Verification results recorded | Verification results must exist for all tasks that reached the verify stage. The Learn phase relies on verification outcomes to update TSC statuses and determine disposition. Violation produces ERR_MISSING_VERIFICATION. |

All preconditions are evaluated before any learning artifacts are created. Failure at any precondition halts execution immediately.

---

## Produced Artifacts

| Artifact | Condition | Description |
|---|---|---|
| Compaction snapshots | `action=full` or `action=compact_only` | Archival snapshots of completed beads, written to `.beads/compaction/`. Each snapshot captures the final state of a completed work item and its artifacts. Compacted entities are removed from the active backlog after snapshot creation, per Doc 4 Section 11 compaction rules. |
| Updated TSC statuses | `action=full` or `action=lessons_only` | A new revision of `tsc.yml` with criterion statuses updated to reflect verification outcomes. Criteria whose tasks passed verification are marked accordingly; criteria with failed or incomplete verification are flagged. |
| Architecture Decision Records (ADRs) | `action=full` or `action=lessons_only` | Lessons learned that constitute architectural or governance decisions are captured as ADRs in `governance/decisions/`. Not all lessons produce ADRs; only those with structural or precedent-setting implications. |
| Directive event log entry | Always | A `phase_transition` event recording the transition into the Learn phase. Includes `run_id`, `action`, and a timestamp. |

---

## Postconditions

| ID | Condition | Description |
|---|---|---|
| POST-L1 | Lessons capture evidence exists (if applicable) | When `action=full` or `action=lessons_only`, at least one lessons-learned artifact must be produced (ADR, updated TSC commentary, or explicit "no lessons" determination with justification). The Learn phase must not silently skip lessons capture. |
| POST-L2 | Compaction snapshots exist and backlog cleaned (if applicable) | When `action=full` or `action=compact_only`, compaction snapshots must exist in `.beads/compaction/` for all eligible completed entities. Compacted entities must be removed from the active backlog. Entities with active dependents (i.e., other non-terminal tasks that depend on them) are excluded from compaction. |
| POST-L3 | TSC statuses reflect verification outcomes | The updated `tsc.yml` must accurately reflect the verification outcomes for each criterion. Criteria verified as passing must show a passing status. Criteria with failed or incomplete verification must show the corresponding status. No criterion may have a status that contradicts its verification record. |
| POST-L4 | Disposition determined | A run disposition must be determined and recorded: `certify` (all TSC criteria met, run complete), `iterate` (some criteria unmet, another cycle needed), or `pause` (external blockers or deliberate hold). The disposition is based on the aggregate TSC status and any governance constraints. |
| POST-L5 | Phase transition event logged | The directive event log contains the `phase_transition` event for the transition into the Learn phase, with all required metadata. |

---

## Failure Modes

| Error Code | Trigger | Behavior |
|---|---|---|
| ERR_WORK_IN_FLIGHT | PRE-L2 violated: one or more tasks are in `in_progress` or `in_review` state | Command halts before any learning artifacts are created. Returns error identifying the tasks that are still in flight. All in-flight work must reach a terminal or stable state before the Learn phase can proceed. |
| ERR_MISSING_VERIFICATION | PRE-L3 violated: verification results are absent for tasks that reached the verify stage | Command halts before any learning artifacts are created. Returns error identifying the tasks lacking verification results. Verification must be completed (or the tasks must be explicitly cancelled/deferred) before learning. |

---

## Stop Conditions

- **In-flight work halts the Learn phase.** If PRE-L2 detects tasks that are `in_progress` or `in_review`, no learning artifacts are created. The rationale is that lessons and compaction based on incomplete work would be premature and potentially inaccurate.
- **Compaction will not remove entities with active dependents.** During compaction, if a completed entity has non-terminal dependents (other tasks that depend on it and are not yet done/cancelled/deferred), the entity is excluded from compaction. This prevents breaking dependency chains. The exclusion is logged but does not halt the command.
- **Missing verification halts before artifact creation.** If PRE-L3 detects missing verification for tasks that should have been verified, the command halts. This ensures that disposition determination is based on complete data.

---

## Idempotency

**Action-dependent.**

- **Compaction is idempotent.** Re-invoking compaction on a run where compaction has already been performed is a no-op: entities already compacted will not be re-snapshotted, and entities already removed from the backlog will not be processed again. The compaction logic checks for existing snapshots before acting.
- **Lessons capture is additive.** Re-invoking lessons capture may produce additional ADRs or TSC commentary if new insights are identified. Previously captured lessons are not overwritten or removed. This supports iterative reflection.
- **Disposition re-evaluates current state.** Re-invoking disposition determination produces a fresh evaluation based on the current TSC statuses and governance state. A previously determined disposition is replaced if the underlying state has changed (e.g., after additional verification or remediation in an iterate cycle).
