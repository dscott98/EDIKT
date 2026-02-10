# edikt:verify Command Spec

**Command:** `edikt:verify`
**Primary Phase:** Verify
**Source:** Doc 8 Section 2.6

---

## Intent

Independently evaluate work item artifacts against the Binding Standard and acceptance criteria. This command performs criterion-by-criterion verification of a completed work item, producing pass/fail verdicts with evidence for every acceptance criterion. Verification is structurally separated from building: the verifier role must be distinct from the builder role (separation of duties, per AGENTS.md Section 5, SD1). The command evaluates all criteria regardless of individual failures, producing a complete verification record rather than stopping at the first failure.

---

## Parameters

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `run_id` | string | Yes | -- | Unique identifier for the active run. Must reference an existing, active run directory. |
| `work_item_id` | string | Yes | -- | Identifier of the work item (task or subtask) to verify. The work item must be in `in_review` status. |
| `is_remediation` | boolean | No | `false` | Indicates whether this verification is a re-verification following remediation of previously failed criteria. When `true`, the verification events are tagged as remediation re-verifications, enabling traceability from original failure through remediation to re-verification. |

---

## Preconditions

| ID | Condition | Description |
|---|---|---|
| PRE-V1 | Run active | The run identified by `run_id` must exist and be in an active state. A terminated, paused, or non-existent run produces an immediate halt. |
| PRE-V2 | Work item in `in_review` status | The work item identified by `work_item_id` must have a status of `in_review`. Work items in other states (e.g., `in_progress`, `done`, `blocked`) cannot be verified. Violation produces ERR_NOT_IN_REVIEW. |
| PRE-V3 | Binding Standard exists and is current | The Binding Standard must be present and at its current revision. Verification against a stale Binding Standard is not permitted, as the criteria and quality gates may have changed. Violation produces ERR_BINDING_STANDARD_STALE. |
| PRE-V4 | Output artifacts exist at declared paths | All output artifacts declared by the work item must exist at their declared filesystem paths. Verification cannot proceed against missing artifacts. |
| PRE-V5 | Outer Loop pre-verify checkpoint passes | The Outer Loop alignment checkpoint for the Verify phase must pass before verification begins. This ensures the run's governance context remains valid. Violation produces ERR_ALIGNMENT_FAILED. |
| PRE-V6 | Separation of duties: verifier distinct from builder | The agent or role performing verification must be distinct from the agent or role that built the work item's artifacts. This is a mandatory governance control (AGENTS.md Section 5, SD1). Violation produces ERR_SEPARATION_VIOLATED. |

All preconditions are evaluated before any verification events are generated. Failure at any precondition halts execution immediately.

---

## Produced Artifacts

| Artifact | Condition | Description |
|---|---|---|
| Verify result events | Always | One `verify_result` event per acceptance criterion, logged to the directive event log. Each event contains the full verification event schema (see below). |
| Aggregate verdict event | Always | A single aggregate event summarizing the overall verification outcome (pass/fail) across all criteria. Includes counts of passed and failed criteria and references to individual verify_result events. |
| Directive event log entry | First verify in run | A `phase_transition` event recording the transition into the Verify phase. Only generated on the first verification invocation within the run. |

### Verification Event Schema

Each `verify_result` event conforms to the following schema:

| Field | Type | Description |
|---|---|---|
| `event_type` | string | Fixed value: `verify_result` |
| `timestamp` | ISO 8601 | Time the verification judgment was recorded. |
| `run_id` | string | The run in which verification occurred. |
| `work_item_id` | string | The work item being verified. |
| `criterion_id` | string | Identifier of the specific acceptance criterion being evaluated. |
| `criterion_text` | string | Full text of the acceptance criterion as stated in the work item or TSC. |
| `result` | enum: `pass` \| `fail` | The verification judgment for this criterion. |
| `evidence` | string | Factual evidence supporting the judgment. Required for both pass and fail results. For pass: describes what was observed that satisfies the criterion. For fail: describes what was observed that violates the criterion. |
| `remediation_instruction` | string \| null | When `result=fail`: specific, actionable instruction for remediating the failure. When `result=pass`: null. Remediation instructions activate the remediation protocol per the Verifier Rubric. |
| `verifier_role` | string | The role identifier of the verifying agent. Must differ from the builder role (PRE-V6). |
| `is_remediation_reverify` | boolean | `true` if this event is a re-verification following remediation; `false` for initial verification. Mirrors the `is_remediation` parameter. |

---

## Postconditions

| ID | Condition | Description |
|---|---|---|
| POST-V1 | Every acceptance criterion has a verdict | Every acceptance criterion defined for the work item must have a corresponding `verify_result` event with a `pass` or `fail` result. No criterion may be skipped. |
| POST-V2 | Every fail has remediation and evidence | Every `verify_result` event with `result=fail` must include both a non-empty `evidence` field and a non-empty `remediation_instruction` field. Fail verdicts without actionable remediation are not acceptable. The remediation instruction activates the remediation protocol as defined in the Verifier Rubric. |
| POST-V3 | Every pass has evidence | Every `verify_result` event with `result=pass` must include a non-empty `evidence` field describing what was observed. Pass verdicts without evidence are not acceptable. |
| POST-V4 | All events logged in verify log | All `verify_result` events and the aggregate verdict event must be present in the directive event log. No events may be lost or omitted. |
| POST-V5 | Aggregate result returned | The command must return an aggregate verification result summarizing the overall outcome, including the count of passed and failed criteria and the overall pass/fail determination. |

---

## Failure Modes

| Error Code | Trigger | Behavior |
|---|---|---|
| ERR_NOT_IN_REVIEW | PRE-V2 violated: work item is not in `in_review` status | Command halts before verification. Returns error identifying the work item's current status and the required status (`in_review`). |
| ERR_BINDING_STANDARD_STALE | PRE-V3 violated: Binding Standard is missing or not at current revision | Command halts before verification. Returns error identifying the expected BS revision and the actual state. The Binding Standard must be updated before verification can proceed. |
| ERR_SEPARATION_VIOLATED | PRE-V6 violated: verifier role matches builder role | Command halts before verification. Returns error identifying the role conflict. A different agent or role must perform the verification. This is a non-negotiable governance control. |
| ERR_ALIGNMENT_FAILED | PRE-V5 violated: Outer Loop pre-verify checkpoint fails | Command halts before verification. Returns error with details from the alignment check. The run's governance context must be corrected before verification can proceed. |

**Note on individual criterion failures:** A `fail` result on an individual acceptance criterion does **not** halt verification. The command evaluates all criteria and produces a complete verification record. Individual failures activate the remediation protocol (per the Verifier Rubric): each failed criterion receives a `remediation_instruction` that the builder must address before re-verification.

---

## Stop Conditions

- **Work item not in review halts immediately.** If PRE-V2 fails, no verification events are generated. The work item must be transitioned to `in_review` before verification can proceed.
- **Separation of duties violation halts immediately.** If PRE-V6 fails, no verification events are generated. This is a hard governance gate that cannot be overridden.
- **Individual criterion failures do NOT stop verification.** The command evaluates all acceptance criteria regardless of individual pass/fail outcomes. This is by design: a complete verification record is required for the remediation protocol and for governance traceability. Verification only stops early on precondition or system-level failures.
- **Outer Loop alignment failure halts before verification begins.** If PRE-V5 fails, no verification events are generated. The alignment issue must be resolved first.

---

## Idempotency

**Safe to re-run.** Re-invoking `edikt:verify` on the same work item appends additional verification events to the directive event log. Previous verification events are preserved and not overwritten. This supports the remediation workflow: after a builder addresses failed criteria, the verifier re-invokes with `is_remediation=true` to produce a new set of verification events that can be compared against the originals. The complete history of verification attempts is retained for audit and traceability.
