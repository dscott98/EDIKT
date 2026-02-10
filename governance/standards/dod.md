# Definition of Done (DoD)

A backlog item is **Done** if and only if all applicable conditions below are met. No item may be marked `done` unless every condition holds.

---

## Required Conditions

These conditions apply in all governance modes (ungoverned, light, full).

| # | Condition | Binary Test | Beads Field / Mechanism |
|---|-----------|-------------|-------------------------|
| D1 | **All output artifacts exist.** Every artifact listed in the work item exists at the specified file path. | File-existence check on every declared `output_artifacts[].path`. | `output_artifacts[].path` — Verifier checks file existence |
| D2 | **All acceptance criteria pass verification.** The Verifier has independently executed the verifier recipe for every acceptance criterion and recorded a `pass` verdict. | Every criterion has a corresponding `verify_result` event with `result: pass`. Zero criteria have `result: fail` without subsequent remediation and re-verification to `pass`. | `acceptance_criteria` evaluated per `verifier_recipe`; results in event logs |
| D3 | **Verification is recorded.** All verification results are logged in `events/verify-<run-id>.jsonl` (governed mode) or noted in the work item (ungoverned mode). | Event log entries exist and are complete. | `verification_event_refs` |
| D4 | **No unresolved remediation.** If verification previously failed and remediation was performed, the remediated work has been re-verified and now passes. | No open remediation tasks linked to this work item. All `remediation_task_ids` items are `done`. `failure_count` is zeroed or absent. | `failure_count`, `remediation_task_ids` |
| D5 | **Builder and Verifier are distinct.** The pass verdict was issued by an agent operating in the Verifier role, not by the Builder who produced the work. In single-session operation, an explicit role switch is logged before verification begins. | Verification events identify the Verifier role. A `role_transition` event in the directive log shows a transition to the Verifier role before verification of this work item. The Verifier is not the same agent instance (or role instance in single-session mode) that produced the artifacts. | Enforced by role protocol (AGENTS.md §5), not a Beads field |

---

## Conditional Conditions (Governed Mode)

These conditions apply only in governed modes, as indicated.

| # | Condition | Applies In | Binary Test | Beads Field / Mechanism |
|---|-----------|------------|-------------|-------------------------|
| D6 | **Binding Standard criteria satisfied.** All applicable criteria from the Binding Standard for this work item's scope are verified as passing. | Full | Cross-reference between Binding Standard criteria and verification results shows full coverage. No applicable Binding Standard criterion is unverified. | `binding_standard_ref` + verification events |
| D7 | **Scope changes recorded.** If the work item's scope, acceptance criteria, or verifier recipe were modified after the item became `ready`, those changes are recorded in `runs/<run-id>/scope-changes.yml`. | Light, Full | No undocumented divergence between the original item spec and the final verified state. | `run_id` links to `runs/<run-id>/scope-changes.yml` |

---

## Relationship to Verification

Done is a **consequence of verification**, not a declaration by the Builder. The workflow is:

1. The **Builder** produces artifacts and signals completion.
2. The **Orchestrator** transitions the work item to `in_review` and invokes the Verifier.
3. The **Verifier** evaluates all acceptance criteria per the verifier recipe.
4. Only when the Verifier returns an all-pass verdict does the **Orchestrator** mark the item `done`.

A Builder may self-test (and is encouraged to), but self-test results are advisory — they do not satisfy D2 or D5.

---

## Done vs. Certified

`Done` applies to **individual backlog items**. **Certification** applies to a **governed run as a whole** and has additional requirements:

- All items within the run are `done`.
- All TSC criteria are verified as passing (or explicitly deferred with documented rationale).
- The certification packet is complete.

A `done` item contributes to run certification but does not trigger it.

---

## Governance Mode Applicability

| Condition | Ungoverned | Light Governance | Full Governance |
|-----------|------------|------------------|-----------------|
| D1–D2 | Recommended | Required | Required |
| D3–D5 | Optional | Required | Required |
| D6 | N/A | Optional | Required |
| D7 | N/A | Required | Required |

---

## Cross-Reference

- **Beads v0 Schema §12.2** — Maps each DoD condition to specific Beads entity fields or mechanisms.
- **Governance Standards (Doc 3) §3** — Authoritative source for DoD condition definitions and tests.
- **Governance Standards (Doc 3) §4** — Verifier Rubric defines how verification is performed (satisfies D2).
- **Governance Standards (Doc 3) §5** — Separation of duties rules enforce D5.
- **Governance Standards (Doc 3) §7** — Remediation protocol governs D4 (unresolved remediation handling).
- **AGENTS.md §2.3** — Verifier role constraints ensure independence from Builder.
- **Directive Phase Model §3.6** — Verify phase exit criteria VE-X1 through VE-X3 align with D2 and D3.
