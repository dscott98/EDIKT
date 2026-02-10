# edikt:bind Command Spec

**Command:** `edikt:bind`
**Primary Phase:** Think
**Source:** Doc 8 Section 2.3

---

## Intent

Derive a Binding Standard from the Target Success Criteria (TSC). The Binding Standard translates each TSC criterion into concrete verification groups containing actionable verification steps, each with explicit pass conditions and evidence requirements. This command bridges the gap between "what must be true" (TSC) and "how we prove it" (Binding Standard), ensuring that every non-deferred criterion has a verifiable path to confirmation.

---

## Parameters

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `run_id` | string | Yes | -- | Identifier of the active run whose Binding Standard is being created or updated. |
| `mode` | enum: `create` \| `update` | No | `create` | Operation mode. `create` generates a new binding-standard.yml from the current TSC. `update` revises an existing Binding Standard, typically in response to TSC changes propagated from scope changes. |

---

## Preconditions

| ID | Condition | Description |
|---|---|---|
| PRE-B1 | Run active | The run identified by `run_id` must exist and be in an active state. The run directory `runs/<run-id>/` must be present with a valid directive event log. |
| PRE-B2 | TSC valid | A valid tsc.yml must exist in the run directory and pass the validation rules defined in Doc 8 Section 4.3. An absent TSC produces ERR_NO_TSC; a present but invalid TSC produces ERR_TSC_INVALID. |
| PRE-B3 | If `mode=update`: Binding Standard exists | When operating in update mode, a valid binding-standard.yml must already exist in the run directory. Cannot update what does not exist. |

All preconditions are evaluated before Binding Standard derivation begins.

---

## Produced Artifacts

| Artifact | Condition | Description |
|---|---|---|
| `binding-standard.yml` | Always | New Binding Standard file (in `create` mode) or updated revision of the existing Binding Standard (in `update` mode). Contains verification groups organized by TSC criterion, each with verification steps, pass conditions, and evidence requirements. |
| `scope-changes.yml` | `mode=create` (first bind) | Initialized scope changes tracking file. Created if it does not already exist. Provides the registry for tracking downstream scope modifications that may trigger TSC and Binding Standard updates. |
| Directive event | Always | Event logged to the directive event log recording the Binding Standard creation or update, including timestamp, source TSC revision, verification group count, and revision metadata. |

---

## Postconditions

| ID | Condition | Description |
|---|---|---|
| POST-B1 | Binding Standard valid (per Doc 8 Section 5.3) | The produced binding-standard.yml conforms to the structural and content validation rules defined in Doc 8 Section 5.3. All required fields present, schema valid, no structural errors. |
| POST-B2 | Every non-deferred TSC criterion covered by at least 1 verification group | Each criterion in the TSC that is not explicitly deferred must appear in at least one verification group in the Binding Standard. This is the core consistency constraint: no testable criterion may lack a verification path. Violation produces ERR_UNCOVERED_CRITERION. |
| POST-B3 | Verification steps have `pass_condition` and `evidence_required` | Every verification step within every verification group must define both a `pass_condition` (the binary condition for step success) and an `evidence_required` field (what artifact or observation constitutes proof). Steps missing either field render the Binding Standard invalid. |
| POST-B4 | Revision match | The revision number in binding-standard.yml is consistent with the directive event log. For `create`: revision is 1. For `update`: revision is incremented by exactly 1 from the previous revision. |
| POST-B5 | scope-changes.yml exists | After command completion, the scope-changes.yml file exists in the run directory. If it was created during this invocation (first bind), it contains a valid empty-state structure. If it already existed, it is unchanged. |

---

## Failure Modes

| Error Code | Trigger | Behavior |
|---|---|---|
| ERR_NO_TSC | PRE-B2 violated: no tsc.yml found in the run directory | Command halts before any derivation. Returns error indicating that the TSC must be created first via `edikt:tsc`. |
| ERR_TSC_INVALID | PRE-B2 violated: tsc.yml exists but fails validation per Doc 8 Section 4.3 | Command halts before any derivation. Returns error identifying the specific validation failures in the TSC. The TSC must be corrected before binding can proceed. |
| ERR_UNCOVERED_CRITERION | POST-B2 violated: one or more non-deferred TSC criteria lack a verification group | Command halts after derivation but before final write. Returns error listing the uncovered criteria. The binding-standard.yml is not persisted in its incomplete state. |

---

## Stop Conditions

- **Missing or invalid TSC halts execution.** If tsc.yml is absent (ERR_NO_TSC) or fails validation (ERR_TSC_INVALID), the command stops before any Binding Standard derivation begins. This prevents generating verification structures from a flawed or nonexistent criteria set.
- **Uncovered criteria halts execution.** If the derivation process produces a Binding Standard that leaves any non-deferred TSC criterion without a verification group (POST-B2 violation), the command stops before persisting the result. The invalid Binding Standard is discarded, and the error report identifies which criteria need coverage.

---

## Idempotency

- **`mode=create`: Not idempotent.** Running `create` when a binding-standard.yml already exists will fail or produce a conflict. The Binding Standard must be created exactly once from a given TSC revision.
- **`mode=update`: Safe to re-run.** Applying an update when the Binding Standard already reflects the current TSC state will detect that no changes are needed and produce no additional modifications. The revision number remains stable, and no duplicate directive events are logged.
