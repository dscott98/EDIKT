# edikt:council Command Spec

**Command:** `edikt:council`
**Primary Phase:** Think (primarily, but may be invoked in other phases)
**Source:** Doc 8 Section 2.5

---

## Intent

Invoke a council workflow for structured deliberation. This command assembles a panel of personas defined by a named council configuration, executes a multi-round deliberation workflow against a provided question and context, and produces a structured verdict. Councils are the mechanism for surfacing tension, challenging assumptions, and producing reasoned decisions within the EDIKT governance framework. The command supports both option-evaluation workflows (comparing discrete alternatives) and open deliberation workflows.

---

## Parameters

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `run_id` | string | Yes | -- | Unique identifier for the active run. Must reference an existing, active run directory. |
| `council_name` | string | Yes | -- | Name of the council to invoke. Must match an existing council directory in the governance configuration. The directory contains the council's persona definitions, tension pairs, and workflow references. |
| `workflow_id` | string | No | Council's `default_workflow` | Identifier of the workflow to execute. If omitted, the council's configured `default_workflow` is used. The workflow defines the round structure, convergence rules, and output schema. |
| `question` | string | Yes | -- | The question or decision prompt to be deliberated. This is presented to all personas as the central focus of the council session. |
| `context` | string | Yes | -- | Supporting context for the deliberation. May include background information, constraints, prior decisions, or references to artifacts. Provided to all personas alongside the question. |
| `options` | list | Conditional | -- | A list of discrete options to evaluate. Required when the workflow type is `option-evaluation`. Must contain at least 2 options (PRE-C6). Each option should be a clearly stated alternative. |
| `session_id` | string | No | Auto-generated | Unique identifier for this council session. If omitted, a session ID is generated automatically. Used to namespace the output artifacts and event log entries. Must not collide with an existing session ID for the same run and council. |

---

## Preconditions

| ID | Condition | Description |
|---|---|---|
| PRE-C1 | Run active | The run identified by `run_id` must exist and be in an active state. A terminated, paused, or non-existent run produces an immediate halt. |
| PRE-C2 | Council exists and is valid | A council directory matching `council_name` must exist in the governance configuration. The directory must contain valid persona definitions, tension pair declarations, and at least one workflow reference. Violation produces ERR_COUNCIL_NOT_FOUND. |
| PRE-C3 | Workflow exists and is applicable | The specified (or default) workflow must exist and must be applicable to the council's configuration. Workflow applicability depends on the council's persona count, role composition, and declared capabilities. Violation produces ERR_WORKFLOW_NOT_APPLICABLE. |
| PRE-C4 | Composition satisfiable | The council's composition requirements must be satisfiable: `min_personas` must be met by available persona definitions, all `required_roles` must be filled, and at least one declared tension pair must be present. Violation produces ERR_COMPOSITION_INVALID. |
| PRE-C5 | Governance mode compatible | The run's governance mode must be `light` or `full`. Council deliberation is not available outside governed runs. |
| PRE-C6 | Options provided for option-evaluation | If the workflow type is `option-evaluation`, the `options` parameter must be provided with at least 2 distinct options. Violation produces ERR_OPTIONS_REQUIRED. |

All preconditions are evaluated before deliberation begins. Failure at any precondition halts execution immediately.

---

## Produced Artifacts

| Artifact | Condition | Description |
|---|---|---|
| Council output file | Always | Structured output written to `runs/<run-id>/council-outputs/<session-id>.yml`. Contains the full deliberation record: per-round contributions, tension analyses, convergence assessments, and the final verdict. Validated against the workflow's output schema. |
| Council output directory | On demand | The `runs/<run-id>/council-outputs/` directory is created if it does not already exist. |
| Council round events | Always | One `council_round` event per deliberation round, logged to the directive event log. Each event records the round number, participating personas, key positions taken, and any noted divergences or convergences. |
| Council verdict event | Always | A `council_verdict` event logged to the directive event log upon deliberation completion. Records the final verdict, confidence level, dissenting positions (if any), and the session ID. |

---

## Postconditions

| ID | Condition | Description |
|---|---|---|
| POST-C1 | Output valid per workflow schema | The council output file at `runs/<run-id>/council-outputs/<session-id>.yml` must validate against the schema defined by the executed workflow. All required fields must be populated. |
| POST-C2 | Minimum persona contributions met | At least `min_personas` (as defined in the council configuration) must have contributed substantive positions during the deliberation. A persona that was assembled but contributed no substantive content does not count toward this minimum. |
| POST-C3 | Tension pair divergence noted | At least one declared tension pair must have produced divergent positions, or unanimity must be explicitly noted and justified. The purpose of tension pairs is to surface disagreement; if no divergence occurs, the deliberation must document why. Violation suggests ERR_CONVERGENCE_DETECTED. |
| POST-C4 | Round events match workflow rounds | The number of `council_round` events in the directive event log must match the number of rounds defined (or dynamically executed) by the workflow. No rounds may be skipped or duplicated. |
| POST-C5 | Verdict event recorded | A `council_verdict` event must be present in the directive event log with the correct `session_id`, `run_id`, and timestamp. |

---

## Failure Modes

| Error Code | Trigger | Behavior |
|---|---|---|
| ERR_COUNCIL_NOT_FOUND | PRE-C2 violated: no matching council directory exists | Command halts before deliberation. Returns error identifying the requested `council_name` and available councils. |
| ERR_WORKFLOW_NOT_APPLICABLE | PRE-C3 violated: workflow does not exist or is not compatible with the council | Command halts before deliberation. Returns error identifying the workflow and the incompatibility reason (e.g., insufficient personas for required roles). |
| ERR_COMPOSITION_INVALID | PRE-C4 violated: council composition requirements cannot be satisfied | Command halts before deliberation. Returns error detailing which composition requirement failed (min_personas not met, required_role unfilled, or no tension pairs defined). |
| ERR_OPTIONS_REQUIRED | PRE-C6 violated: option-evaluation workflow invoked without sufficient options | Command halts before deliberation. Returns error indicating that at least 2 options are required for the selected workflow type. |
| ERR_CONVERGENCE_DETECTED | POST-C3 violated: no tension pair produced divergent positions without justification | Deliberation completes but postcondition validation flags a potential quality issue. The output is retained but annotated with a convergence warning. This indicates the council may not have effectively surfaced disagreement. |
| ERR_DUPLICATE_SESSION | Session ID collision: a council output with the same `session_id` already exists for this run | Command halts before deliberation. Returns error identifying the conflicting session. A new session ID must be provided or auto-generation must be used. |

---

## Stop Conditions

- **Invalid council or workflow halts before deliberation.** If PRE-C2 or PRE-C3 fails, no personas are assembled and no deliberation occurs. The run state is unchanged.
- **Persona exclusion below minimum fails composition.** If persona assembly results in fewer than `min_personas` viable participants (due to exclusions, unavailability, or configuration errors), the command halts with ERR_COMPOSITION_INVALID before the first round begins.
- **Duplicate session halts immediately.** If the provided `session_id` collides with an existing council output, the command halts before deliberation to prevent overwriting prior results.
- **Individual round failures do not halt the full deliberation.** If a single persona fails to contribute in a given round, the deliberation continues as long as `min_personas` is still met. The missing contribution is noted in the round event.

---

## Idempotency

**Session-dependent.**

- **Idempotent with different session IDs.** Invoking the command multiple times with different `session_id` values (including auto-generated ones) produces independent council sessions. Each session is a separate deliberation with its own output file and event log entries. This is safe and expected for iterative deliberation.
- **Not idempotent with the same session ID.** Re-invoking with an identical `session_id` for the same run and council produces ERR_DUPLICATE_SESSION. Council outputs are immutable once written; a new session must be created for re-deliberation.
