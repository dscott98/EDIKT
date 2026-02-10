# EDIKT Command Catalog

**Document:** 8 of 11 â€” Command Catalog  
**Purpose:** Define the complete interface for all EDIKT operations as command specs â€” the standardized commands that drive a governed run from initialization to certification.  
**Depends On:** Documents 1â€“7 (Repo Scaffold Spec, AGENTS.md, Governance Standards, Beads v0 Schema, Artifact Schema Catalog, Directive Phase Model, Council Module Spec)  
**Status:** Draft

---

## 1. Overview

EDIKT commands are the operational interface for governed work. Each command represents a discrete, well-bounded operation that produces specific artifacts, enforces preconditions, and guarantees postconditions. Commands are the verbs of the EDIKT system â€” they transform state in predictable, auditable ways.

**Design principles:**

- **Declarative, not imperative.** Commands specify *what* must be true when they complete, not *how* to achieve it. The executing agent (human or automated) determines the implementation approach.
- **Precondition-gated.** Every command declares what must be true before it can run. If preconditions are unmet, the command refuses to execute rather than producing invalid state.
- **Postcondition-guaranteed.** Every command declares what will be true after successful execution. If postconditions cannot be achieved, the command fails explicitly.
- **Idempotent where possible.** Running a command twice with the same inputs produces the same result or a safe no-op. Where true idempotency is not possible, the command's re-run behavior is explicitly defined.
- **Procedural-first.** These are specifications, not executable code. In the current phase, an agent or human reads the spec and performs the steps manually. When automation arrives, these specs become the contract the automation must satisfy â€” no spec changes needed.

### 1.1 Command Inventory

| Command | Primary Phase | Intent |
|---|---|---|
| `edikt:start` | Observe | Initialize a governed run |
| `edikt:tsc` | Think | Extract/refine Target State Criteria |
| `edikt:bind` | Think | Derive Binding Standard from TSC |
| `edikt:plan` | Plan | Produce plan and populate Beads backlog |
| `edikt:council` | Think (primarily) | Invoke a council workflow |
| `edikt:verify` | Verify | Execute verification against Binding Standard |
| `edikt:certify` | Learn | Generate certification packet |
| `edikt:learn` | Learn | Lessons learned, compaction, and run disposition |

### 1.2 Who Invokes Commands

Per AGENTS.md Â§2.1, only the **Orchestrator** may invoke `edikt:*` commands. Other roles may signal the Orchestrator to invoke a command (e.g., a Builder signals completion, prompting the Orchestrator to invoke `edikt:verify`), but the invocation authority rests solely with the Orchestrator.

**Exception:** The Human Stakeholder may direct the Orchestrator to invoke any command. This does not bypass preconditions â€” the Orchestrator still validates that preconditions are met before executing.

---

## 2. Command Specifications

### 2.1 `edikt:start` â€” Initialize Governed Run

**Intent:** Create the run directory, scaffold initial artifacts, and establish the governance context for a new governed execution.

**Primary Phase:** Observe

**Parameters:**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `run_id` | string | Yes | â€” | Unique identifier for the run. Must follow the run ID format: `<YYYY-MM-DD>-<short-slug>` (Repo Scaffold Spec Â§5.3). |
| `governance_mode` | enum | Yes | â€” | One of: `light`, `full`. Determines which artifacts are mandatory and which phase gates are enforced. |
| `intent` | string | Yes | â€” | Short description of the run's purpose. Becomes the Target State `title` in full governance or is recorded in the run's initial event in light governance. |
| `scaffold_repo` | boolean | No | `false` | If `true` and the EDIKT scaffold does not exist, run the full repo scaffold (Â§6.1 of Repo Scaffold Spec) before creating the run directory. If `false` and the scaffold is missing, fail with `ERR_NO_SCAFFOLD`. |

**Preconditions:**

| # | Condition | Test |
|---|---|---|
| PRE-S1 | The EDIKT scaffold exists in the repository (or `scaffold_repo` is `true`). | `edikt/` directory exists with required subdirectories, OR `scaffold_repo` is `true`. |
| PRE-S2 | No active run exists with the same `run_id`. | `runs/<run_id>/` does not exist. |
| PRE-S3 | The `run_id` conforms to the naming convention. | Matches pattern `^\d{4}-\d{2}-\d{2}-[a-z0-9-]+$`. |

**Produced Artifacts:**

| Artifact | Path | Governance Modes | Content |
|---|---|---|---|
| Run directory | `runs/<run-id>/` | Light, Full | Created with standard structure. |
| Target State (draft) | `runs/<run-id>/target-state.yml` | Full | Template copy with `run_id`, `governance_mode`, and `title` populated. All other fields at placeholder values. |
| TSC (placeholder) | `runs/<run-id>/tsc.yml` | Full | Template copy with `run_id` populated and empty `criteria` array. |
| Directive event log | `events/directive-<run-id>.jsonl` | Light, Full | First entry: `phase_transition` event recording `null â†’ observe`. |

**Postconditions:**

| # | Condition | Test |
|---|---|---|
| POST-S1 | `runs/<run-id>/` exists and contains the correct initial artifacts for the governance mode. | Directory and file existence check. |
| POST-S2 | A `phase_transition` event is logged recording the run initialization. | First entry in `events/directive-<run-id>.jsonl` has `event_type: phase_transition`, `from_phase: null`, `to_phase: observe`. |
| POST-S3 | If `scaffold_repo` was `true` and the scaffold did not exist: the full repo scaffold now exists and passes the validation checklist (Repo Scaffold Spec Â§10). | Scaffold validation passes. |

**Failure Modes:**

| Code | Condition | Resolution |
|---|---|---|
| `ERR_NO_SCAFFOLD` | EDIKT scaffold missing and `scaffold_repo` is `false`. | Re-invoke with `scaffold_repo: true` or manually scaffold the repo. |
| `ERR_DUPLICATE_RUN` | `runs/<run-id>/` already exists. | Choose a different `run_id` or resume the existing run. |
| `ERR_INVALID_RUN_ID` | `run_id` does not match the naming convention. | Correct the `run_id` format. |

**Stop Conditions:**

- Any precondition failure halts execution before any artifacts are created.
- If `scaffold_repo` is `true` and scaffolding fails partway through, no run directory is created. The partial scaffold should be cleaned up manually.

**Idempotency:**

- **Not idempotent.** Running `edikt:start` twice with the same `run_id` fails with `ERR_DUPLICATE_RUN` on the second invocation. This is intentional â€” runs are unique.
- To resume a previously started run, the Orchestrator reads the existing run state directly; it does not re-invoke `edikt:start`.

---

### 2.2 `edikt:tsc` â€” Extract/Refine Target State Criteria

**Intent:** Derive or update the Target State Criteria (TSC) from the Target State artifact, producing a set of discrete, binary-testable criteria that define success.

**Primary Phase:** Think

**Parameters:**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `run_id` | string | Yes | â€” | The active run to operate on. |
| `mode` | enum | No | `create` | One of: `create` (initial TSC derivation), `update` (refine existing TSC, e.g., after a scope change). |
| `scope_change_ref` | string | No | `null` | If `mode` is `update`, the scope change ID (e.g., `SC001`) that motivates the update. Used for traceability. |

**Preconditions:**

| # | Condition | Test |
|---|---|---|
| PRE-T1 | The run exists and is active. | `runs/<run_id>/` exists. |
| PRE-T2 | The Target State is complete (all required fields populated per Artifact Schema Catalog Â§3.3). | Validate `runs/<run-id>/target-state.yml` against the schema. All required fields are non-empty. All outcomes have IDs, descriptions, and priorities. |
| PRE-T3 | If `mode` is `update`: the current TSC artifact exists. | `runs/<run-id>/tsc.yml` exists with `revision` â‰¥ 1 and at least one criterion. |
| PRE-T4 | If `scope_change_ref` is provided: the referenced scope change exists. | The `changes` array in `runs/<run-id>/scope-changes.yml` contains an entry with the matching `change_id`. |

**Produced Artifacts:**

| Artifact | Path | Content |
|---|---|---|
| TSC | `runs/<run-id>/tsc.yml` | If `create`: new artifact with `revision: 1`. If `update`: existing artifact with `revision` incremented by 1. |
| Directive event | `events/directive-<run-id>.jsonl` | Appended `tsc_created` (if `create`) or `tsc_changed` (if `update`) event. |

**Postconditions:**

| # | Condition | Test |
|---|---|---|
| POST-T1 | `tsc.yml` exists with all required fields valid per Artifact Schema Catalog Â§4.3. | Schema validation passes. |
| POST-T2 | Every `must_have` outcome in `target-state.yml` has at least one corresponding TSC criterion (via `source_outcome_ids`). | Cross-reference check: no `must_have` outcome is uncovered. |
| POST-T3 | Every criterion has `testable: true` and a non-empty `statement` with no subjective language (no "good", "appropriate", "reasonable", "adequate"). | Field validation on each criterion. |
| POST-T4 | `source_target_state_revision` matches the current `target-state.yml` revision. | Cross-artifact revision check. |
| POST-T5 | A `tsc_created` or `tsc_changed` event is logged. | Event exists in `events/directive-<run-id>.jsonl`. |

**Failure Modes:**

| Code | Condition | Resolution |
|---|---|---|
| `ERR_TARGET_STATE_INCOMPLETE` | Target State has missing required fields. | Complete the Target State before invoking `edikt:tsc`. |
| `ERR_SUBJECTIVE_CRITERIA` | One or more criteria contain subjective language that cannot be binary-tested. | Rewrite the criteria to be objectively measurable. |
| `ERR_UNCOVERED_OUTCOME` | A `must_have` outcome has no corresponding TSC criterion. | Add criteria covering the missing outcome. |
| `ERR_SCOPE_CHANGE_NOT_FOUND` | `scope_change_ref` does not match any entry in `scope-changes.yml`. | Verify the scope change ID or record the scope change first. |

**Stop Conditions:**

- If the Target State is incomplete, the command halts before producing any artifacts.
- If criteria cannot be made binary-testable, the command halts and surfaces the problematic criteria for revision.

**Idempotency:**

- **Create mode:** Not idempotent. If TSC already exist (`revision` â‰¥ 1 with criteria), `create` mode fails. Use `update` mode instead.
- **Update mode:** Safe to re-run. Produces a new revision with incremented version. However, running `update` without actual changes to the criteria is wasteful â€” the Orchestrator should confirm material changes exist before invoking.

---

### 2.3 `edikt:bind` â€” Derive Binding Standard

**Intent:** Derive or update the Binding Standard from TSC â€” the operational checklist that the Verifier uses to determine pass/fail for the run.

**Primary Phase:** Think

**Parameters:**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `run_id` | string | Yes | â€” | The active run to operate on. |
| `mode` | enum | No | `create` | One of: `create` (initial derivation), `update` (re-derive after TSC change). |

**Preconditions:**

| # | Condition | Test |
|---|---|---|
| PRE-B1 | The run exists and is active. | `runs/<run_id>/` exists. |
| PRE-B2 | TSC exist and are valid. | `runs/<run-id>/tsc.yml` exists, has `revision` â‰¥ 1, and passes schema validation. At least one criterion exists. |
| PRE-B3 | If `mode` is `update`: the current Binding Standard exists. | `runs/<run-id>/binding-standard.yml` exists with `revision` â‰¥ 1. |

**Produced Artifacts:**

| Artifact | Path | Content |
|---|---|---|
| Binding Standard | `runs/<run-id>/binding-standard.yml` | If `create`: new artifact with `revision: 1`. If `update`: existing artifact with `revision` incremented. |
| Scope Changes (initialized) | `runs/<run-id>/scope-changes.yml` | If `create` and file does not exist: new artifact with empty `changes` array. If already exists: untouched. |
| Directive event | `events/directive-<run-id>.jsonl` | Appended `phase_transition` or `scope_change` event as appropriate. |

**Postconditions:**

| # | Condition | Test |
|---|---|---|
| POST-B1 | `binding-standard.yml` exists and passes schema validation (Artifact Schema Catalog Â§5.3). | Schema validation passes. |
| POST-B2 | Every non-deferred TSC criterion appears in at least one verification group. | Cross-reference: no non-deferred criterion is uncovered. |
| POST-B3 | Every verification group has at least one verification step with `pass_condition` and `evidence_required` populated. | Field validation on all verification groups. |
| POST-B4 | `source_tsc_revision` matches the current `tsc.yml` revision. | Cross-artifact revision check. |
| POST-B5 | `scope-changes.yml` exists (initialized if this is the first `edikt:bind` in the run). | File existence check. |

**Failure Modes:**

| Code | Condition | Resolution |
|---|---|---|
| `ERR_NO_TSC` | TSC artifact is missing or has no criteria. | Run `edikt:tsc` first. |
| `ERR_TSC_INVALID` | TSC fails schema validation. | Fix the TSC artifact and re-run. |
| `ERR_UNCOVERED_CRITERION` | A non-deferred TSC criterion has no corresponding verification group. | Add verification groups to cover all criteria. |

**Stop Conditions:**

- If TSC are missing or invalid, the command halts before producing artifacts.
- If the Binding Standard cannot cover all non-deferred criteria, the command halts and surfaces the uncovered criteria.

**Idempotency:**

- **Create mode:** Not idempotent if a Binding Standard already exists. Use `update` mode for revisions.
- **Update mode:** Safe to re-run. Produces a new revision. The `source_tsc_revision` links the update to the specific TSC version.

---

### 2.4 `edikt:plan` â€” Produce Plan and Populate Backlog

**Intent:** Decompose the TSC into an executable Beads backlog â€” a structured set of epics, stories, tasks, and subtasks that, when completed, will satisfy all criteria.

**Primary Phase:** Plan

**Parameters:**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `run_id` | string | Yes | â€” | The active run to operate on. |
| `mode` | enum | No | `create` | One of: `create` (initial planning), `extend` (add tasks for new/modified TSC after a scope change). |
| `scope_change_ref` | string | No | `null` | If `mode` is `extend`, the scope change ID motivating the extension. |

**Preconditions:**

| # | Condition | Test |
|---|---|---|
| PRE-P1 | The run exists and is active. | `runs/<run_id>/` exists. |
| PRE-P2 | TSC and Binding Standard exist and are valid. | Both `tsc.yml` and `binding-standard.yml` pass schema validation. |
| PRE-P3 | Outer Loop checkpoint passes (pre-plan). | Orchestrator has confirmed strategic alignment â€” Target State and TSC are current. Logged as an `outer_loop_checkpoint` event with `result: aligned`. |
| PRE-P4 | If `mode` is `extend`: existing backlog items exist. | At least one entity exists in `.beads/backlog/`. |

**Produced Artifacts:**

| Artifact | Path | Content |
|---|---|---|
| Beads backlog items | `.beads/backlog/epics/`, `stories/`, `tasks/`, `subtasks/` | New JSONL entities per Beads v0 Schema Â§5. Each task meets DoR conditions R1â€“R6 (and R7â€“R9 in governed mode). |
| Directive event | `events/directive-<run-id>.jsonl` | Appended `phase_transition` event: `think â†’ plan` (or current phase â†’ plan for extensions). |

**Postconditions:**

| # | Condition | Test |
|---|---|---|
| POST-P1 | Backlog items exist in `.beads/backlog/` covering all non-deferred TSC criteria. | Every non-deferred TSC criterion is referenced by at least one task's `acceptance_criteria[].tsc_ref`. |
| POST-P2 | Every task meets Definition of Ready (conditions R1â€“R6; R7â€“R9 as applicable to governance mode). | DoR evaluation passes for all tasks. |
| POST-P3 | The dependency graph has no unresolvable cycles. | Tasks can be topologically sorted by `dependencies`. |
| POST-P4 | At least one task is `ready` and assignable (status `ready`, all dependencies either `done` or empty). | Existence check on assignable tasks. |
| POST-P5 | Each task references the current Binding Standard revision in `binding_standard_ref`. | Field check on all tasks in governed mode. |
| POST-P6 | A `phase_transition` event is logged. | Event exists in the directive event log. |

**Failure Modes:**

| Code | Condition | Resolution |
|---|---|---|
| `ERR_ALIGNMENT_FAILED` | Outer Loop checkpoint did not pass â€” strategic misalignment detected. | Resolve alignment issues (scope change, Target State update) before planning. |
| `ERR_TSC_UNCOVERED` | After planning, one or more non-deferred TSC criteria have no corresponding task. | Add tasks to cover the missing criteria. |
| `ERR_DOR_FAILED` | One or more tasks fail DoR validation. | Fix the failing tasks (add missing fields, clarify scope, write verifier recipes). |
| `ERR_CYCLIC_DEPENDENCY` | The dependency graph contains cycles that cannot be resolved. | Restructure tasks to break the cycle. |

**Stop Conditions:**

- If the Outer Loop checkpoint fails, planning halts before creating backlog items.
- If any task fails DoR, the command surfaces the failures. The Orchestrator fixes the items and re-validates rather than proceeding with non-ready tasks.

**Idempotency:**

- **Create mode:** Not idempotent. Running `create` when a backlog already exists risks duplicating entities. Use `extend` mode for subsequent planning passes.
- **Extend mode:** Safe to re-run. New entities are created with fresh IDs. Existing entities are not modified.

---

### 2.5 `edikt:council` â€” Invoke Council Workflow

**Intent:** Run a structured deliberation with a council of specialized personas, producing a machine-parseable recommendation for the Orchestrator.

**Primary Phase:** Think (primarily, but may be invoked in other phases at Orchestrator discretion)

**Parameters:**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `run_id` | string | Yes | â€” | The active run. |
| `council_name` | string | Yes | â€” | The council to invoke. Must match a directory in `edikt/deliberation/councils/`. |
| `workflow_id` | string | No | Council's `default_workflow` | The workflow to execute. Must be in the council's `applicable_workflows` list. |
| `question` | string | Yes | â€” | The specific question or decision to deliberate. |
| `context` | string | Yes | â€” | Background information, constraints, and relevant materials for the deliberation. |
| `options` | array of objects | Conditional | `null` | Required for `option-evaluation` workflow. Each option: `{ id, label, description }`. |
| `session_id` | string | No | Auto-generated | Unique identifier for this council session. Format: `<council-name>-<NNN>` (e.g., `security-review-001`). Auto-generated as the next sequential ID if not provided. |

**Preconditions:**

| # | Condition | Test |
|---|---|---|
| PRE-C1 | The run exists and is active. | `runs/<run_id>/` exists. |
| PRE-C2 | The named council exists and is valid. | `edikt/deliberation/councils/<council_name>/council.yml` exists and passes schema validation (Council Module Spec Â§2.2). |
| PRE-C3 | The workflow exists and is applicable. | The workflow file exists in `edikt/deliberation/workflows/` and is listed in the council's `applicable_workflows`. |
| PRE-C4 | Council composition can be satisfied. | The council has at least `min_personas` persona files, all `required_roles` are covered, and at least one tension pair exists. |
| PRE-C5 | Governance mode permits council invocation. | Mode is `light` or `full`. Councils are never invoked in ungoverned mode. |
| PRE-C6 | If workflow is `option-evaluation`: `options` parameter is provided with at least 2 options. | Options array has â‰¥ 2 entries. |

**Produced Artifacts:**

| Artifact | Path | Content |
|---|---|---|
| Council output | `runs/<run-id>/council-outputs/<session-id>.yml` | Structured council output per Council Module Spec Â§4 â€” includes verdict, confidence, per-persona analysis, dissent log, and any TSC recommendations. |
| Council event log | `events/council-<run-id>.jsonl` | Appended events: one `council_round` per round, one `council_verdict` for the final outcome. |
| Council outputs directory | `runs/<run-id>/council-outputs/` | Created on demand if it doesn't exist (Repo Scaffold Spec Â§6.2). |

**Postconditions:**

| # | Condition | Test |
|---|---|---|
| POST-C1 | Council output file exists and passes schema validation. | `runs/<run-id>/council-outputs/<session-id>.yml` exists with all required fields per the workflow's output schema (Council Module Spec Â§4). |
| POST-C2 | The output contains contributions from at least `min_personas` personas. | Persona count in the output â‰¥ council's `composition.min_personas`. |
| POST-C3 | At least one tension pair produced divergent analysis. | The output contains at least one dissent entry or explicitly notes a surprising unanimity. |
| POST-C4 | `council_round` events exist for every round in the workflow. | Event count matches the workflow's round count. |
| POST-C5 | A `council_verdict` event records the final outcome. | Event exists with `verdict`, `confidence`, and `session_id`. |

**Failure Modes:**

| Code | Condition | Resolution |
|---|---|---|
| `ERR_COUNCIL_NOT_FOUND` | Named council does not exist. | Check `edikt/deliberation/councils/` for available councils, or create the needed council per Council Module Spec Â§12. |
| `ERR_WORKFLOW_NOT_APPLICABLE` | Specified workflow is not in the council's `applicable_workflows`. | Choose an applicable workflow or update the council's configuration. |
| `ERR_COMPOSITION_INVALID` | Council cannot satisfy its composition rules (insufficient personas, missing required roles, no tension pairs). | Add persona files to the council. |
| `ERR_OPTIONS_REQUIRED` | `option-evaluation` workflow invoked without `options` parameter. | Provide at least 2 options. |
| `ERR_CONVERGENCE_DETECTED` | All personas converged on identical positions with no dissent. | The Orchestrator should note this as suspicious per Council Module Spec Â§11.3 and either accept with caveat or re-run with adjusted deliberation inputs. |

**Stop Conditions:**

- If the council or workflow is invalid, the command halts before any deliberation begins.
- If a persona cannot be enacted (e.g., its `may_address` boundaries don't cover the question's domain), that persona is excluded and the command logs a warning. If exclusion drops below `min_personas`, the command fails.

**Idempotency:**

- **Idempotent with different session IDs.** Re-running with a new `session_id` produces an additional council output alongside the original. Previous outputs are never overwritten.
- **Not idempotent with the same session ID.** If the session ID already exists, the command fails with `ERR_DUPLICATE_SESSION`. This prevents accidental overwriting of deliberation records.

---

### 2.6 `edikt:verify` â€” Execute Verification

**Intent:** Independently evaluate a work item's output artifacts against the Binding Standard and the item's acceptance criteria, producing authoritative pass/fail verdicts.

**Primary Phase:** Verify

**Parameters:**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `run_id` | string | Yes | â€” | The active run. |
| `work_item_id` | string | Yes | â€” | The Beads entity ID to verify (e.g., `T001`). |
| `is_remediation` | boolean | No | `false` | If `true`, only previously-failed criteria are re-verified (unless the remediation could have affected passing criteria). |

**Preconditions:**

| # | Condition | Test |
|---|---|---|
| PRE-V1 | The run exists and is active. | `runs/<run_id>/` exists. |
| PRE-V2 | The work item exists and is in `in_review` status. | `.beads/backlog/<type>/<work_item_id>.jsonl` exists; last line has `status: in_review`. |
| PRE-V3 | The Binding Standard exists and is current. | `runs/<run-id>/binding-standard.yml` exists. The work item's `binding_standard_ref` matches or is compatible with the current Binding Standard revision. |
| PRE-V4 | All output artifacts declared by the work item exist at their specified paths. | File-existence check on every `output_artifacts[].path`. (If any are missing, this is itself a verification failure on criterion D1, but the command still proceeds to record the failure.) |
| PRE-V5 | Outer Loop checkpoint passes (pre-verify). | Orchestrator has confirmed TSC and Binding Standard are current â€” no pending scope changes affect the criteria under verification. |
| PRE-V6 | Separation of duties is satisfied. | The agent entering the Verifier role is not the same agent that acted as Builder for this work item (AGENTS.md Â§5, SD1). In single-session operation: an explicit role switch to Verifier is declared and logged. |

**Produced Artifacts:**

| Artifact | Path | Content |
|---|---|---|
| Verification events | `events/verify-<run-id>.jsonl` | One `verify_result` event per acceptance criterion, plus an aggregate verdict event. |
| Directive event | `events/directive-<run-id>.jsonl` | Appended `phase_transition` event if this is the first verification in a new Verify phase. |

**Postconditions:**

| # | Condition | Test |
|---|---|---|
| POST-V1 | Every acceptance criterion has a recorded verdict of `pass` or `fail`. | No criterion is unresolved. |
| POST-V2 | Every `fail` verdict includes specific, actionable remediation instructions and evidence references. | Each `fail` event has non-empty `remediation_instruction` and `evidence` fields. |
| POST-V3 | Every `pass` verdict includes evidence references. | Each `pass` event has non-empty `evidence` field. |
| POST-V4 | All verdicts are logged in `events/verify-<run-id>.jsonl`. | Event entries exist for every criterion. |
| POST-V5 | The Orchestrator has been notified of the aggregate verdict. | Command returns the aggregate result: `all_pass` or `failed` with the list of failed criteria. |

**Verification Event Schema:**

Each criterion produces a `verify_result` event:

```jsonl
{
  "event_type": "verify_result",
  "timestamp": "<ISO-8601>",
  "run_id": "<run-id>",
  "work_item_id": "<entity-id>",
  "criterion_id": "<criterion-id or index>",
  "criterion_text": "<the acceptance criterion statement>",
  "result": "pass | fail",
  "evidence": "<specific reference â€” file paths, line numbers, observed output>",
  "remediation_instruction": "<what must change to pass â€” only if fail>",
  "verifier_role": "verifier",
  "is_remediation_reverify": false
}
```

**Failure Modes:**

| Code | Condition | Resolution |
|---|---|---|
| `ERR_NOT_IN_REVIEW` | Work item is not in `in_review` status. | Ensure the Builder has signaled completion and the Orchestrator has transitioned the item to `in_review`. |
| `ERR_BINDING_STANDARD_STALE` | The work item's `binding_standard_ref` doesn't match the current Binding Standard revision, and a scope change has occurred since the item was assigned. | Re-evaluate: either update the work item's reference and re-verify, or process the scope change through the work item first. |
| `ERR_SEPARATION_VIOLATED` | The Verifier role is not distinct from the Builder for this item. | Perform an explicit role switch or assign a different agent. |
| `ERR_ALIGNMENT_FAILED` | Pre-verify Outer Loop checkpoint detected stale criteria. | Resolve the scope change before proceeding with verification. |

**Stop Conditions:**

- If the work item is not in `in_review` status, the command refuses to execute.
- If separation of duties cannot be satisfied, the command refuses to execute.
- The command does **not** stop on individual criterion failures â€” it evaluates all criteria and reports the aggregate result. Stopping at the first failure would hide additional issues that need remediation.

**Idempotency:**

- **Safe to re-run.** Re-running `edikt:verify` on the same work item produces additional `verify_result` events. Previous events are not modified (append-only log). The most recent set of events represents the current verification state.
- If the work item has already transitioned to `done`, re-verification is a no-op: the command confirms the existing pass verdict and logs a note.

---

### 2.7 `edikt:certify` â€” Generate Certification Packet

**Intent:** Evaluate whether all TSC criteria are satisfied (or acceptably deferred), compile the certification artifact, and close the governed run.

**Primary Phase:** Learn

**Parameters:**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `run_id` | string | Yes | â€” | The run to certify. |
| `allow_exceptions` | boolean | No | `false` | If `true`, the run may be certified with `should_have` or `nice_to_have` criteria deferred, provided all `must_have` criteria pass. If `false`, all criteria must pass. |

**Preconditions:**

| # | Condition | Test |
|---|---|---|
| PRE-CE1 | The run exists. | `runs/<run_id>/` exists. |
| PRE-CE2 | All `must_have` TSC criteria have verification results of `passed`. | Cross-reference `tsc.yml` `must_have` criteria against `events/verify-<run-id>.jsonl` â€” every must-have criterion ID appears with a `pass` result. |
| PRE-CE3 | Zero TSC criteria have a final status of `failed`. | Criteria are either `passed` or `deferred` (with rationale). None are `failed`. |
| PRE-CE4 | If `allow_exceptions` is `false`: all criteria (regardless of priority) have status `passed`. | No deferred criteria exist. |
| PRE-CE5 | If `allow_exceptions` is `true`: every deferred criterion has a documented rationale. | Each deferred criterion has a non-empty `notes` field explaining the deferral. |
| PRE-CE6 | All backlog items linked to this run are in terminal state (`done`). | No `in_progress`, `in_review`, `ready`, or `blocked` items remain for this run. |
| PRE-CE7 | The Learn phase exit criteria are met or in progress (this command is typically the final act of Learn). | LE-E1 and LE-E2 are satisfied (Directive Phase Model Â§3.7). |

**Produced Artifacts:**

| Artifact | Path | Content |
|---|---|---|
| Certification | `governance/certifications/<run-id>/certification.yml` | Complete certification artifact per Artifact Schema Catalog Â§7. |
| Certification README | `governance/certifications/<run-id>/README.md` | Human-readable summary of the certification. |
| Directive event | `events/directive-<run-id>.jsonl` | Appended `certification_issued` event. |

**Postconditions:**

| # | Condition | Test |
|---|---|---|
| POST-CE1 | `governance/certifications/<run-id>/certification.yml` exists and passes schema validation. | Schema validation passes per Artifact Schema Catalog Â§7.3. |
| POST-CE2 | Certification status is one of: `certified` (all pass), `certified_with_exceptions` (must-haves pass, some deferred), `not_certified` (should not reach here given preconditions, but included for completeness). | `certification_status` field is valid. |
| POST-CE3 | Every TSC criterion is represented in the `criteria_results` array with correct `final_status`. | Criterion count matches. |
| POST-CE4 | `sign_off` includes the Orchestrator's approval. | At least one sign-off entry with `role: orchestrator`. |
| POST-CE5 | A `certification_issued` event is logged. | Event exists in the directive event log. |
| POST-CE6 | The certification directory exists at `governance/certifications/<run-id>/`. | Directory and file existence check. |

**Failure Modes:**

| Code | Condition | Resolution |
|---|---|---|
| `ERR_MUST_HAVE_FAILED` | One or more `must_have` criteria are not `passed`. | Complete verification or remediation on the failed must-have criteria before certifying. |
| `ERR_CRITERIA_FAILED` | A criterion has `failed` status (not deferred, not passed). | Remediate or formally defer the criterion with documented rationale. |
| `ERR_WORK_INCOMPLETE` | Backlog items linked to this run are not all in terminal state. | Complete or formally abandon all remaining work items. |
| `ERR_EXCEPTIONS_NOT_ALLOWED` | Deferred criteria exist but `allow_exceptions` is `false`. | Either complete the deferred criteria or re-invoke with `allow_exceptions: true`. |

**Stop Conditions:**

- If any `must_have` criterion is not `passed`, certification halts. No partial certification is produced.
- If `allow_exceptions` is `false` and any criterion is not `passed`, certification halts.

**Idempotency:**

- **Idempotent.** Re-running `edikt:certify` on an already-certified run produces the same certification artifact (same content, new timestamp on the event). The existing certification file is overwritten only if the state has changed since the last certification.
- If the run state has changed (e.g., a deferred criterion was subsequently completed), re-running produces an updated certification reflecting the new state.

---

### 2.8 `edikt:learn` â€” Lessons Learned and Compaction

**Intent:** Capture lessons from the run, execute compaction on completed work items, and determine the run's disposition (certify, iterate, or pause).

**Primary Phase:** Learn

**Parameters:**

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `run_id` | string | Yes | â€” | The active run. |
| `action` | enum | No | `full` | One of: `full` (lessons + compaction + disposition), `compact_only` (execute compaction without lessons capture), `lessons_only` (capture lessons without compaction). |

**Preconditions:**

| # | Condition | Test |
|---|---|---|
| PRE-L1 | The run exists. | `runs/<run_id>/` exists. |
| PRE-L2 | All planned tasks for the current iteration have reached a terminal or stable state. | No work item is in `in_progress` or `in_review` without resolution. Items are `done`, `failed` (with completed remediation or documented as stuck), or `blocked` (with acknowledged dependency). |
| PRE-L3 | All verification results are recorded. | `events/verify-<run-id>.jsonl` contains results for all verified tasks. |

**Produced Artifacts:**

| Artifact | Path | Conditions |
|---|---|---|
| Compaction snapshot(s) | `.beads/compaction/<YYYY-MM-DD>-<slug>.jsonl` | If `action` is `full` or `compact_only`, and eligible entities exist (Beads v0 Schema Â§11.1). |
| Updated TSC statuses | `runs/<run-id>/tsc.yml` (new revision) | TSC criterion statuses updated to reflect verification outcomes. |
| ADRs | `governance/decisions/<NNN>-<slug>.md` | If significant lessons warrant a formal decision record. |
| Directive event | `events/directive-<run-id>.jsonl` | `phase_transition` event recording entry to Learn phase. |

**Postconditions:**

| # | Condition | Test |
|---|---|---|
| POST-L1 | If lessons captured: at least one of the following exists â€” an ADR, a lessons field in compaction snapshots, or a certification README with a lessons section. | Evidence of lessons capture exists. |
| POST-L2 | If compaction executed: compaction snapshot(s) exist in `.beads/compaction/` for all eligible entities. Compacted entity files are removed from `.beads/backlog/`. | Snapshot existence check. Compacted entities no longer in backlog. |
| POST-L3 | TSC statuses in `tsc.yml` reflect the current verification outcomes. | Each criterion's `status` matches the aggregate of its verification results. |
| POST-L4 | Run disposition is determined and recorded: one of `certify` (triggers `edikt:certify`), `iterate` (next iteration begins), or `pause` (state preserved for later resumption). | Disposition is logged in the directive event log. |
| POST-L5 | `phase_transition` event is logged for the Learn phase. | Event exists. |

**Failure Modes:**

| Code | Condition | Resolution |
|---|---|---|
| `ERR_WORK_IN_FLIGHT` | Work items are still `in_progress` or `in_review`. | Resolve all in-flight work before entering Learn. |
| `ERR_MISSING_VERIFICATION` | Verification results are missing for completed work items. | Run `edikt:verify` on items that need verification. |

**Stop Conditions:**

- If work items are still in-flight, the command halts and surfaces which items need resolution.
- Compaction will not remove entities that have active dependents, even if marked `done` â€” the compaction eligibility rules (Beads v0 Schema Â§11.1) are enforced strictly.

**Idempotency:**

- **Compaction is idempotent.** Re-running compaction when all eligible entities are already compacted is a safe no-op (nothing to compact).
- **Lessons capture is additive.** Re-running may produce additional ADRs or notes, but does not overwrite existing ones.
- **Disposition determination re-evaluates current state.** If the state has changed (e.g., more work was completed), re-running may yield a different disposition.

---

## 3. Command Sequencing Rules

### 3.1 Canonical Sequence

The standard command sequence for a full governance run follows the Inner Loop phase sequence:

```
edikt:start                     â† Observe
    â†“
edikt:tsc                       â† Think
    â†“
edikt:bind                      â† Think
    â†“
[edikt:council] (optional)      â† Think
    â†“
edikt:plan                      â† Plan
    â†“
[Builder produces artifacts]    â† Build + Execute
    â†“
edikt:verify (per work item)    â† Verify
    â†“
edikt:learn                     â† Learn
    â†“
edikt:certify                   â† Learn (if criteria met)
```

### 3.2 Predecessor Rules

Each command requires specific predecessor commands to have completed. These rules enforce the phase-gate model through command ordering.

| Command | Must Follow | May Not Precede |
|---|---|---|
| `edikt:start` | Nothing (first command) | â€” |
| `edikt:tsc` | `edikt:start` | â€” |
| `edikt:bind` | `edikt:tsc` | â€” |
| `edikt:plan` | `edikt:bind` | â€” |
| `edikt:council` | `edikt:start` (minimum) | â€” |
| `edikt:verify` | `edikt:plan` (at least one task must exist and be in `in_review`) | `edikt:certify` |
| `edikt:learn` | At least one `edikt:verify` invocation | â€” |
| `edikt:certify` | `edikt:learn` (or concurrent with it) | â€” |

### 3.3 Repeatable Commands

Some commands may be invoked multiple times within a single run:

| Command | Repeatable? | When |
|---|---|---|
| `edikt:start` | No | One initialization per run. |
| `edikt:tsc` | Yes | `update` mode after scope changes. |
| `edikt:bind` | Yes | `update` mode after TSC changes. |
| `edikt:plan` | Yes | `extend` mode after scope changes add new criteria. |
| `edikt:council` | Yes | Multiple deliberations may occur throughout a run, each with a distinct `session_id`. |
| `edikt:verify` | Yes | Once per work item (or multiple times for remediation cycles). |
| `edikt:learn` | Yes | May run after each iteration or at run close. |
| `edikt:certify` | Yes | Idempotent re-runs. Typically once, but may re-run if deferred criteria are subsequently completed. |

### 3.4 Scope Change Sequence

When a scope change occurs mid-run, the command sequence forks from the normal flow:

```
[Scope change trigger detected]
    â†“
Record in scope-changes.yml (Orchestrator, manual)
    â†“
edikt:tsc (mode: update, scope_change_ref: SC00N)
    â†“
edikt:bind (mode: update)
    â†“
edikt:plan (mode: extend, scope_change_ref: SC00N)
    â†“
[Resume normal Build â†’ Verify â†’ Learn flow]
```

### 3.5 Remediation Sequence

When verification fails:

```
edikt:verify â†’ result: failed
    â†“
[Orchestrator creates remediation task(s)]
    â†“
[Builder executes remediation]
    â†“
edikt:verify (same work_item_id, is_remediation: true)
    â†“
[If pass: proceed. If fail: repeat or escalate per Governance Standards Â§7.2]
```

### 3.6 Light Governance Minimum Sequence

In light governance, the minimum viable command sequence is:

```
edikt:start (governance_mode: light)
    â†“
edikt:tsc
    â†“
edikt:bind
    â†“
edikt:plan
    â†“
[Build]
    â†“
edikt:verify
    â†“
edikt:learn
```

The `edikt:council` and `edikt:certify` commands are optional in light governance.

---

## 4. Parameter Specifications Summary

This section consolidates all parameter types and validation rules across commands.

### 4.1 Common Parameter Types

| Type | Format | Validation |
|---|---|---|
| `run_id` | `<YYYY-MM-DD>-<short-slug>` | Matches `^\d{4}-\d{2}-\d{2}-[a-z0-9-]+$`. |
| `work_item_id` | `<prefix><NNN>` | Matches `^(E\|S\|T\|ST)\d{3,}$`. |
| `session_id` | `<council-name>-<NNN>` | Matches `^[a-z0-9-]+-\d{3,}$`. |
| `scope_change_ref` | `SC<NNN>` | Matches `^SC\d{3,}$`. |
| `governance_mode` | enum | One of: `light`, `full`. |

### 4.2 Enumerated Parameters

| Parameter | Valid Values |
|---|---|
| `governance_mode` | `light`, `full` |
| `edikt:tsc.mode` | `create`, `update` |
| `edikt:bind.mode` | `create`, `update` |
| `edikt:plan.mode` | `create`, `extend` |
| `edikt:learn.action` | `full`, `compact_only`, `lessons_only` |

---

## 5. Idempotency Summary

| Command | Idempotent? | Re-run Behavior |
|---|---|---|
| `edikt:start` | No | Fails with `ERR_DUPLICATE_RUN`. |
| `edikt:tsc` (create) | No | Fails if TSC already exist. |
| `edikt:tsc` (update) | Yes | Produces new revision. |
| `edikt:bind` (create) | No | Fails if Binding Standard already exists. |
| `edikt:bind` (update) | Yes | Produces new revision. |
| `edikt:plan` (create) | No | Risks duplicating entities. |
| `edikt:plan` (extend) | Yes | Creates new entities only. |
| `edikt:council` | Yes (new session ID) | Produces additional output. Fails with same session ID. |
| `edikt:verify` | Yes | Produces additional events. Previous events preserved. |
| `edikt:certify` | Yes | Overwrites certification only if state changed. |
| `edikt:learn` | Yes | Compaction is no-op if already done. Lessons are additive. |

---

## 6. Error Code Registry

All error codes across commands, consolidated for reference:

| Code | Command(s) | Meaning |
|---|---|---|
| `ERR_NO_SCAFFOLD` | `start` | EDIKT scaffold missing. |
| `ERR_DUPLICATE_RUN` | `start` | Run ID already exists. |
| `ERR_INVALID_RUN_ID` | `start` | Run ID format invalid. |
| `ERR_TARGET_STATE_INCOMPLETE` | `tsc` | Target State has missing fields. |
| `ERR_SUBJECTIVE_CRITERIA` | `tsc` | Criteria contain subjective language. |
| `ERR_UNCOVERED_OUTCOME` | `tsc` | Must-have outcome has no criterion. |
| `ERR_SCOPE_CHANGE_NOT_FOUND` | `tsc`, `plan` | Referenced scope change does not exist. |
| `ERR_NO_TSC` | `bind` | TSC artifact missing. |
| `ERR_TSC_INVALID` | `bind` | TSC fails schema validation. |
| `ERR_UNCOVERED_CRITERION` | `bind` | Non-deferred criterion has no verification group. |
| `ERR_ALIGNMENT_FAILED` | `plan`, `verify` | Outer Loop checkpoint failed. |
| `ERR_TSC_UNCOVERED` | `plan` | TSC criterion has no corresponding task. |
| `ERR_DOR_FAILED` | `plan` | Task fails Definition of Ready. |
| `ERR_CYCLIC_DEPENDENCY` | `plan` | Dependency graph has unresolvable cycles. |
| `ERR_COUNCIL_NOT_FOUND` | `council` | Named council does not exist. |
| `ERR_WORKFLOW_NOT_APPLICABLE` | `council` | Workflow not in council's applicable list. |
| `ERR_COMPOSITION_INVALID` | `council` | Council composition rules unsatisfied. |
| `ERR_OPTIONS_REQUIRED` | `council` | Option-evaluation invoked without options. |
| `ERR_CONVERGENCE_DETECTED` | `council` | All personas converged (suspicious). |
| `ERR_DUPLICATE_SESSION` | `council` | Session ID already exists. |
| `ERR_NOT_IN_REVIEW` | `verify` | Work item not in `in_review` status. |
| `ERR_BINDING_STANDARD_STALE` | `verify` | Binding Standard revision mismatch. |
| `ERR_SEPARATION_VIOLATED` | `verify` | Builder/Verifier separation not met. |
| `ERR_MUST_HAVE_FAILED` | `certify` | Must-have criteria not all passed. |
| `ERR_CRITERIA_FAILED` | `certify` | A criterion has `failed` status. |
| `ERR_WORK_INCOMPLETE` | `certify` | Backlog items not in terminal state. |
| `ERR_EXCEPTIONS_NOT_ALLOWED` | `certify` | Deferred criteria exist without `allow_exceptions`. |
| `ERR_WORK_IN_FLIGHT` | `learn` | Work items still in progress. |
| `ERR_MISSING_VERIFICATION` | `learn` | Verification results missing. |

---

## 7. Command-to-Phase Mapping

This matrix shows which Directive phase each command operates in and which phases must be complete before the command can execute:

| Command | Primary Phase | Requires Phase(s) Complete |
|---|---|---|
| `edikt:start` | Observe | â€” |
| `edikt:tsc` | Think | Observe (run exists, Target State drafted) |
| `edikt:bind` | Think | Think (TSC exist) |
| `edikt:plan` | Plan | Think (TSC + Binding Standard exist) |
| `edikt:council` | Think (primary) | Observe (run exists) |
| `edikt:verify` | Verify | Plan (work items exist), Build/Execute (artifacts produced) |
| `edikt:certify` | Learn | Verify (all criteria evaluated), Learn (lessons captured) |
| `edikt:learn` | Learn | Verify (results recorded for current iteration) |

---

## 8. Command-to-Artifact Matrix

This matrix shows which artifacts each command produces (P), consumes (C), or updates (U):

| Artifact | `start` | `tsc` | `bind` | `plan` | `council` | `verify` | `certify` | `learn` |
|---|---|---|---|---|---|---|---|---|
| `target-state.yml` | P (draft) | C | â€” | â€” | C | â€” | C | â€” |
| `tsc.yml` | P (placeholder) | P/U | C | C | C | C | C | U |
| `binding-standard.yml` | â€” | â€” | P/U | C | â€” | C | C | â€” |
| `scope-changes.yml` | â€” | â€” | P (init) | C | â€” | â€” | C | C |
| `certification.yml` | â€” | â€” | â€” | â€” | â€” | â€” | P | â€” |
| Beads backlog items | â€” | â€” | â€” | P | â€” | C | C | U |
| Council outputs | â€” | â€” | â€” | â€” | P | â€” | â€” | C |
| `events/directive-*.jsonl` | P | P | P | P | â€” | P | P | P |
| `events/verify-*.jsonl` | â€” | â€” | â€” | â€” | â€” | P | C | C |
| `events/council-*.jsonl` | â€” | â€” | â€” | â€” | P | â€” | â€” | C |
| Compaction snapshots | â€” | â€” | â€” | â€” | â€” | â€” | â€” | P |
| ADRs | â€” | â€” | â€” | â€” | â€” | â€” | â€” | P |
| Certification README | â€” | â€” | â€” | â€” | â€” | â€” | P | â€” |
| Deliverable artifacts | â€” | â€” | â€” | â€” | â€” | C | â€” | â€” |

---

## 9. Role-to-Command Permissions

Per AGENTS.md Â§2.1, only the Orchestrator invokes commands. This table clarifies role interactions during command execution:

| Command | Invoking Role | Active Executing Role(s) | Notes |
|---|---|---|---|
| `edikt:start` | Orchestrator | Orchestrator | Orchestrator creates the run structure. |
| `edikt:tsc` | Orchestrator | Orchestrator | May consult Human Stakeholder for intent clarification. |
| `edikt:bind` | Orchestrator | Orchestrator | Derivation is mechanical from TSC. |
| `edikt:plan` | Orchestrator | Orchestrator | Decomposition and DoR validation. |
| `edikt:council` | Orchestrator | Council Members | Orchestrator prepares inputs; Council Members deliberate; Orchestrator processes output. |
| `edikt:verify` | Orchestrator | Verifier | Orchestrator initiates; Verifier executes the rubric; results flow back to Orchestrator. |
| `edikt:certify` | Orchestrator | Orchestrator | May require Human Stakeholder sign-off for exceptions. |
| `edikt:learn` | Orchestrator | Orchestrator | Lessons may incorporate input from all roles. |

---

## 10. Relationship to Other Documents

| Document | Relationship |
|---|---|
| **Repo Scaffold Spec (Doc 1)** | Defines where all command artifacts are stored. `edikt:start` creates the scaffold and run directory. Command specs live in `commands/`. |
| **AGENTS.md (Doc 2)** | Defines who may invoke commands (Orchestrator only). Role transitions during command execution follow the handoff protocol. |
| **Governance Standards (Doc 3)** | Commands enforce DoR (`edikt:plan`), DoD (`edikt:verify`, `edikt:certify`), and Separation of Duties (`edikt:verify`). Remediation Protocol governs the verify â†’ build â†’ verify loop. |
| **Beads v0 Schema (Doc 4)** | `edikt:plan` creates Beads entities. `edikt:verify` evaluates them. `edikt:learn` compacts them. All commands read/write the backlog. |
| **Artifact Schema Catalog (Doc 5)** | Commands produce and validate artifacts against these schemas. `edikt:tsc`, `edikt:bind`, and `edikt:certify` directly produce catalog artifacts. |
| **Directive Phase Model (Doc 6)** | Commands map to phases. Preconditions enforce phase gate entry criteria. Postconditions enforce exit criteria. The phase-artifact matrix (Doc 6 Â§6) aligns with the command-artifact matrix (Â§8). |
| **Council Module Spec (Doc 7)** | `edikt:council` invokes councils per this spec. Council composition, workflow, and output schemas are defined there. |
| **Observability Spec (Doc 9)** | Event logging across all commands follows the event taxonomy. Commands produce events that feed the observability pipeline. |
| **Golden Path Runbooks (Doc 10)** | Runbooks orchestrate these commands in step-by-step sequences. Each runbook step maps to a command invocation. |

---

## 11. Validation Checklist

This document satisfies its acceptance criteria if:

- [ ] Specs exist for all eight commands: `edikt:start`, `edikt:tsc`, `edikt:bind`, `edikt:plan`, `edikt:council`, `edikt:verify`, `edikt:certify`, `edikt:learn`
- [ ] Every command spec defines: intent, required inputs (parameters), produced artifacts, preconditions, postconditions, failure modes, and stop conditions
- [ ] Command sequencing rules define which commands can follow which, including the canonical sequence, scope change sequence, and remediation sequence (Â§3)
- [ ] Parameter specifications define types, formats, and validation rules for all parameters (Â§4)
- [ ] Idempotency expectations are explicit for every command, including re-run behavior (Â§5)
- [ ] An agent can execute any command given only this spec and the referenced schemas â€” no design decisions are needed
- [ ] Command specs are sufficient to implement as Claude Code commands without additional design decisions
- [ ] Error codes are unique, descriptive, and mapped to specific failure conditions with documented resolutions (Â§6)
- [ ] The command-to-phase mapping is consistent with the Directive Phase Model (Â§7)
- [ ] The command-to-artifact matrix is consistent with the Artifact Schema Catalog and Phase-Artifact Matrix (Â§8)
