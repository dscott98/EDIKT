# edikt:tsc Command Spec

**Command:** `edikt:tsc`
**Primary Phase:** Think
**Source:** Doc 8 Section 2.2

---

## Intent

Derive or update the Target Success Criteria (TSC) from the Target State. The TSC translates the desired outcomes defined in the Target State into binary-testable criteria that can be objectively verified. In `create` mode, a new tsc.yml is generated from the current Target State. In `update` mode, an existing TSC is revised in response to scope changes while preserving criterion traceability.

---

## Parameters

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `run_id` | string | Yes | -- | Identifier of the active run whose TSC is being created or updated. |
| `mode` | enum: `create` \| `update` | No | `create` | Operation mode. `create` generates a new tsc.yml from the Target State. `update` revises an existing tsc.yml, typically in response to a scope change. |
| `scope_change_ref` | string | No | -- | Reference identifier for a specific scope change entry. Required contextually when `mode=update` to trace which change prompted the TSC revision. Must reference an existing entry in scope-changes.yml. |

---

## Preconditions

| ID | Condition | Description |
|---|---|---|
| PRE-T1 | Run active | The run identified by `run_id` must exist and be in an active state (not archived, not failed). The run directory `runs/<run-id>/` must be present with a valid directive event log. |
| PRE-T2 | Target State complete (per Doc 5 Section 3.3) | The target-state.yml must satisfy the completeness criteria defined in Doc 5 Section 3.3. This includes: all required sections populated, every `must_have` outcome articulated with sufficient specificity, and no unresolved placeholder content. An incomplete Target State produces ERR_TARGET_STATE_INCOMPLETE. |
| PRE-T3 | If `mode=update`: TSC exists | When operating in update mode, a valid tsc.yml must already exist in the run directory. Cannot update what does not exist. |
| PRE-T4 | If `scope_change_ref` provided: referenced change exists | When a `scope_change_ref` is specified, the referenced scope change must exist in scope-changes.yml. Violation produces ERR_SCOPE_CHANGE_NOT_FOUND. |

All preconditions are evaluated before TSC derivation begins.

---

## Produced Artifacts

| Artifact | Condition | Description |
|---|---|---|
| `tsc.yml` | Always | New TSC file (in `create` mode) or updated revision of the existing TSC (in `update` mode). Contains binary-testable criteria organized by outcome, with revision metadata. |
| Directive event: `tsc_created` | `mode=create` | Event logged to the directive event log recording TSC creation, including timestamp, source Target State revision, and criteria count. |
| Directive event: `tsc_changed` | `mode=update` | Event logged to the directive event log recording TSC update, including timestamp, scope_change_ref (if provided), previous revision, new revision, and a summary of changes. |

---

## Postconditions

| ID | Condition | Description |
|---|---|---|
| POST-T1 | tsc.yml valid (per Doc 8 Section 4.3) | The produced tsc.yml conforms to the structural and content validation rules defined in Doc 8 Section 4.3. All required fields present, schema valid, no structural errors. |
| POST-T2 | Every `must_have` outcome has at least 1 criterion | Each outcome marked as `must_have` in the Target State is covered by one or more criteria in the TSC. No `must_have` outcome may be left without a corresponding testable criterion. Violation produces ERR_UNCOVERED_OUTCOME. |
| POST-T3 | Criteria are binary-testable, no subjective language | Every criterion in the TSC must be evaluable as pass or fail with no ambiguity. Subjective terms (e.g., "reasonable", "appropriate", "good") are prohibited. Violation produces ERR_SUBJECTIVE_CRITERIA. |
| POST-T4 | Revision match | The revision number in tsc.yml is consistent with the directive event log. For `create`: revision is 1. For `update`: revision is incremented by exactly 1 from the previous revision. |
| POST-T5 | Event logged | The appropriate directive event (`tsc_created` or `tsc_changed`) is present in the event log with correct metadata. |

---

## Failure Modes

| Error Code | Trigger | Behavior |
|---|---|---|
| ERR_TARGET_STATE_INCOMPLETE | PRE-T2 violated: Target State does not satisfy Doc 5 Section 3.3 completeness criteria | Command halts. Returns error identifying which completeness criteria are not met (e.g., missing outcomes, unresolved placeholders). No tsc.yml is created or modified. |
| ERR_SUBJECTIVE_CRITERIA | POST-T3 violated: one or more criteria contain subjective language | Command halts after derivation but before final write. Returns error listing the offending criteria and the subjective terms detected. The tsc.yml is not persisted in its invalid state. |
| ERR_UNCOVERED_OUTCOME | POST-T2 violated: a `must_have` outcome has no corresponding criterion | Command halts. Returns error listing the uncovered outcomes. The tsc.yml is not persisted in its incomplete state. |
| ERR_SCOPE_CHANGE_NOT_FOUND | PRE-T4 violated: `scope_change_ref` does not match any entry in scope-changes.yml | Command halts before TSC derivation. Returns error identifying the unresolved reference. |

---

## Stop Conditions

- **Incomplete Target State halts execution.** If the Target State does not pass the completeness check defined in Doc 5 Section 3.3, the command stops before any TSC derivation begins. This prevents generating criteria from an underspecified source.
- **Non-binary criteria halt execution.** If the derivation process produces criteria that fail the binary-testability check (POST-T3), the command stops before persisting the result. The invalid TSC is discarded, and the error report identifies which criteria need revision.

---

## Idempotency

- **`mode=create`: Not idempotent.** Running `create` when a tsc.yml already exists will fail or produce a conflict. The TSC must be created exactly once from a given Target State revision.
- **`mode=update`: Safe to re-run.** Applying the same scope change reference to an already-updated TSC will detect that the change has been incorporated and produce no additional modifications. The revision number remains stable, and no duplicate directive events are logged.
