# edikt:start Command Spec

**Command:** `edikt:start`
**Primary Phase:** Observe
**Source:** Doc 8 Section 2.1

---

## Intent

Create a new run directory, scaffold initial artifacts, and establish the governance context for an EDIKT run. This command is the entry point for every governed workflow. It transitions the run from a null state into the Observe phase, producing the foundational directory structure and initial artifact set required by downstream commands.

---

## Parameters

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `run_id` | string | Yes | -- | Unique identifier for the run. Must conform to the run-id format defined in PRE-S3. |
| `governance_mode` | enum: `light` \| `full` | Yes | -- | Governance fidelity level. `full` mode scaffolds target-state.yml and tsc.yml; `light` mode produces a minimal artifact set. |
| `intent` | string | Yes | -- | Human-readable statement of the run's purpose. Recorded in the directive event log as the initial intent. |
| `scaffold_repo` | boolean | No | `false` | When `true`, initializes the scaffold repository structure if one does not already exist. When `false`, the scaffold must already be present. |

---

## Preconditions

| ID | Condition | Description |
|---|---|---|
| PRE-S1 | Scaffold exists or `scaffold_repo=true` | Either a valid scaffold directory structure already exists at the expected location, or the `scaffold_repo` parameter is set to `true` to trigger scaffold creation. Violation produces ERR_NO_SCAFFOLD. |
| PRE-S2 | No duplicate `run_id` | No existing run directory may share the provided `run_id`. The `runs/` directory is checked for a matching subdirectory. Violation produces ERR_DUPLICATE_RUN. |
| PRE-S3 | `run_id` format valid | The `run_id` must conform to the allowed format (alphanumeric, hyphens, underscores; no whitespace or special characters). Violation produces ERR_INVALID_RUN_ID. |

All preconditions are evaluated before any artifacts are created. Failure at any precondition halts execution immediately.

---

## Produced Artifacts

| Artifact | Condition | Description |
|---|---|---|
| `runs/<run-id>/` directory | Always | The run directory, containing all artifacts and state for this run. |
| `target-state.yml` | `governance_mode=full` | Draft target state document, scaffolded with required sections but awaiting population. Created in draft status. |
| `tsc.yml` | `governance_mode=full` | Placeholder Target Success Criteria file. Contains structural skeleton but no criteria content until `edikt:tsc` is invoked. |
| Directive event log entry | Always | A `phase_transition` event recording the transition from `null` to `observe`. Includes the `intent` parameter value, `run_id`, `governance_mode`, and a timestamp. |

---

## Postconditions

| ID | Condition | Description |
|---|---|---|
| POST-S1 | Directory exists with correct artifacts | The `runs/<run-id>/` directory exists and contains the artifact set appropriate for the specified `governance_mode`. In `full` mode: target-state.yml and tsc.yml are present. In `light` mode: minimal artifact set is present. |
| POST-S2 | `phase_transition` logged | The directive event log contains a `phase_transition` event recording `null` to `observe`, timestamped, with the run's `intent` and `governance_mode`. This satisfies the Observe phase entry criteria. |
| POST-S3 | Scaffold valid if created | If `scaffold_repo=true` was specified and the scaffold was newly created, the resulting scaffold structure passes validation checks (correct directory layout, required template files present). |

---

## Failure Modes

| Error Code | Trigger | Behavior |
|---|---|---|
| ERR_NO_SCAFFOLD | PRE-S1 violated: no scaffold exists and `scaffold_repo=false` | Command halts before any artifact creation. Returns error with guidance to either provide a scaffold or set `scaffold_repo=true`. |
| ERR_DUPLICATE_RUN | PRE-S2 violated: `runs/<run-id>/` already exists | Command halts before any artifact creation. Returns error identifying the conflicting run directory. |
| ERR_INVALID_RUN_ID | PRE-S3 violated: `run_id` does not match the allowed format | Command halts before any artifact creation. Returns error describing the format requirements. |

---

## Stop Conditions

- **Precondition failure halts before artifact creation.** All three preconditions (PRE-S1, PRE-S2, PRE-S3) are evaluated before any filesystem writes occur. A failure at any precondition produces an immediate halt with the corresponding error code. No partial state is left behind.
- **Partial scaffold cleaned up.** If `scaffold_repo=true` is set and scaffold creation begins but fails midway (e.g., filesystem error, permission denied), any partially created scaffold artifacts are removed. The system must not leave an incomplete scaffold that could pass PRE-S1 on a subsequent invocation.

---

## Idempotency

**Not idempotent.** A second invocation with the same `run_id` will fail with ERR_DUPLICATE_RUN. This is by design: each run is a unique governance context, and duplicate run identifiers would create ambiguity in the directive event log and artifact provenance chain.

To re-create a run with the same intent, the previous run directory must first be explicitly removed or archived.
