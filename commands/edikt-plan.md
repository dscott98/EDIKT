# edikt:plan Command Spec

**Command:** `edikt:plan`
**Primary Phase:** Plan
**Source:** Doc 8 Section 2.4

---

## Intent

Decompose the Target Success Criteria (TSC) into an executable Beads backlog. This command translates validated success criteria and the current Binding Standard into a structured set of work items (epics, stories, tasks, subtasks) that form the actionable plan for the run. In `create` mode, it produces a fresh backlog from the full TSC. In `extend` mode, it augments an existing backlog to incorporate scope changes or newly identified work without discarding prior planning.

---

## Parameters

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `run_id` | string | Yes | -- | Unique identifier for the active run. Must reference an existing, active run directory. |
| `mode` | enum: `create` \| `extend` | No | `create` | Backlog creation mode. `create` produces a new backlog from scratch. `extend` augments an existing backlog, preserving completed and in-progress items. |
| `scope_change_ref` | string | No | -- | Optional reference to a scope change document or event that triggered the `extend` invocation. Recorded in the directive event log for traceability. |

---

## Preconditions

| ID | Condition | Description |
|---|---|---|
| PRE-P1 | Run active | The run identified by `run_id` must exist and be in an active state. A terminated, paused, or non-existent run produces an immediate halt. |
| PRE-P2 | TSC and Binding Standard valid | Both `tsc.yml` and the current Binding Standard must be present, syntactically valid, and internally consistent. The TSC must contain at least one non-deferred criterion. The Binding Standard must be at its current revision. |
| PRE-P3 | Outer Loop pre-plan checkpoint passes | The Outer Loop alignment checkpoint for the Plan phase must pass before backlog generation begins. This ensures the run's intent, target state, and TSC remain coherent before committing to a plan. Failure produces ERR_ALIGNMENT_FAILED. |
| PRE-P4 | Existing backlog (if `mode=extend`) | When `mode=extend`, a valid existing backlog must be present in the run's `.beads/` directory. An `extend` invocation against an empty or missing backlog produces an error. |

All preconditions are evaluated before any backlog items are created. Failure at any precondition halts execution immediately.

---

## Produced Artifacts

| Artifact | Condition | Description |
|---|---|---|
| Beads backlog items | Always | A structured set of work items decomposed from the TSC. Items are organized as epics, stories, tasks, and subtasks within the `.beads/` directory. Each task carries a `tsc_ref` linking it to one or more TSC criteria, a `binding_standard_ref` to the applicable BS revision, and metadata satisfying the Definition of Ready (DoR). |
| Directive event log entry | Always | A `phase_transition` event recording the transition from Think to Plan. Includes `run_id`, `mode`, `scope_change_ref` (if provided), and a timestamp. |

---

## Postconditions

| ID | Condition | Description |
|---|---|---|
| POST-P1 | All non-deferred TSC criteria covered | Every TSC criterion not marked as deferred must be traceable to at least one task via its `tsc_ref` field. No criterion may be left unaddressed. Violation indicates ERR_TSC_UNCOVERED. |
| POST-P2 | All tasks meet Definition of Ready | Every task must satisfy DoR requirements R1 through R6. For governed tasks (those subject to full governance mode), requirements R7 through R9 must also be met. A task failing DoR is flagged with ERR_DOR_FAILED and surfaced for correction before the backlog is finalized. |
| POST-P3 | Dependency graph acyclic | The dependency relationships among all backlog items must form a directed acyclic graph (DAG). No circular dependencies are permitted. Violation produces ERR_CYCLIC_DEPENDENCY. |
| POST-P4 | At least one task ready and assignable | The backlog must contain at least one task with no unresolved dependencies, making it immediately assignable to a builder. This ensures the Build phase can begin without deadlock. |
| POST-P5 | Binding Standard reference current | Every task's `binding_standard_ref` must point to the current (latest) revision of the Binding Standard at the time of planning. Stale references are not permitted. |
| POST-P6 | Phase transition event logged | The directive event log contains the `phase_transition` event for the Think-to-Plan transition, with all required metadata (run_id, mode, timestamp, scope_change_ref if applicable). |

---

## Failure Modes

| Error Code | Trigger | Behavior |
|---|---|---|
| ERR_ALIGNMENT_FAILED | PRE-P3 violated: Outer Loop pre-plan checkpoint fails | Command halts before backlog creation. Returns error with details from the alignment check, indicating which aspect of intent/target-state/TSC coherence failed. The run remains in the Think phase. |
| ERR_TSC_UNCOVERED | POST-P1 violated: one or more non-deferred TSC criteria lack task coverage | Backlog generation completes but validation fails. The uncovered criteria are enumerated in the error response. The incomplete backlog is retained for inspection but marked as invalid until corrected. |
| ERR_DOR_FAILED | POST-P2 violated: one or more tasks do not meet Definition of Ready | Backlog generation completes but validation fails. Each non-compliant task is identified along with the specific DoR requirements it violates (R1-R6, R7-R9). The backlog is retained but the failing tasks are surfaced for remediation. |
| ERR_CYCLIC_DEPENDENCY | POST-P3 violated: dependency graph contains a cycle | Backlog generation completes but validation fails. The cycle is identified and reported (listing the involved task IDs). The backlog is retained for correction. |

---

## Stop Conditions

- **Outer Loop failure halts before backlog creation.** If PRE-P3 (alignment checkpoint) fails, no backlog items are created. The run remains in the Think phase, and the alignment failure details are returned for resolution before re-invocation.
- **DoR failures are surfaced for fix, not silently dropped.** When postcondition validation detects tasks that do not meet the Definition of Ready, the command does not silently accept them. The failures are enumerated and surfaced. The backlog exists but is marked as requiring remediation before the Build phase can proceed.
- **Precondition failures produce immediate halt.** PRE-P1, PRE-P2, and PRE-P4 failures halt before any planning work begins. No partial backlog is created.

---

## Idempotency

**Mode-dependent.**

- **`mode=create` is not idempotent.** Re-invoking `edikt:plan` with `mode=create` on a run that already has a backlog risks duplicating work items. The command does not automatically clear the existing backlog before creating a new one. If a fresh plan is needed, the existing backlog must be explicitly cleared or archived first.
- **`mode=extend` is safe to re-invoke.** Extending an existing backlog is additive and does not duplicate items that are already present. Re-running with the same `scope_change_ref` will not produce duplicate entries, as the extend logic checks for existing coverage before adding new items.
