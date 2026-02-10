# EDIKT Governance Standards

**Document:** 3 of 11 â€” Governance Standards  
**Purpose:** Define the quality gates, verification rules, separation of duties, escalation criteria, and remediation protocols that govern all EDIKT work.  
**Status:** Draft

---

## 1. Overview

Governance Standards are the binding rules that all agents must follow in governed mode. They answer three questions for any unit of work:

1. **Is it ready to start?** (Definition of Ready)
2. **Is it done?** (Definition of Done)
3. **How do we prove it?** (Verifier Rubric)

These standards are complemented by rules governing who may do what (Separation of Duties), when to escalate governance rigor (Governance Escalation), and what happens when work fails verification (Remediation Protocol).

No agent may waive these standards. If the standards themselves are wrong, revision requires Human Stakeholder approval recorded as an ADR in `governance/decisions/`.

---

## 2. Definition of Ready (DoR)

A backlog item is **Ready** if and only if all of the following conditions are met. An item that fails any condition MUST NOT be started â€” the Builder must raise a readiness objection to the Orchestrator.

### 2.1 Required Conditions

| # | Condition | Test |
|---|-----------|------|
| R1 | **Scope is bounded.** The item describes exactly what is in scope and, where ambiguity is likely, what is explicitly out of scope. | A Builder reading only this item can determine whether a given piece of work falls inside or outside its boundary â€” no clarifying questions needed. |
| R2 | **Acceptance criteria are binary-testable.** Each criterion is a statement that can be evaluated to exactly one of `pass` or `fail`. No subjective judgment, partial credit, or "good enough" thresholds. | Every criterion can be rewritten as: "Given [precondition], when [action], then [expected result]" â€” and the expected result is objectively observable. |
| R3 | **Verifier recipe is explicit.** The item specifies *how* each acceptance criterion will be tested â€” the steps a Verifier must follow to produce a pass/fail determination. | A Verifier unfamiliar with the work can execute the recipe mechanically and arrive at a definitive result. |
| R4 | **Dependencies are declared.** All inputs, prerequisites, and upstream items that must be complete or available before work begins are listed. | Each dependency either (a) already exists and is accessible, or (b) is tracked as a separate backlog item with a clear completion path. |
| R5 | **Output artifacts are specified.** The item lists every file or artifact that must be produced, including the exact file path where each artifact will be placed. | The Builder knows before starting exactly which files to create and where to put them. The Verifier knows exactly where to look. |
| R6 | **Purpose is stated.** The item explains *why* this work matters â€” what it contributes to the parent story/epic/run. | A Builder can make reasonable micro-decisions during execution by reference to the stated purpose, without needing to escalate. |

### 2.2 Conditional Conditions (Governed Mode)

These apply in light and full governance modes only:

| # | Condition | Applies In | Test |
|---|-----------|------------|------|
| R7 | **Linked to an active run.** The item is associated with a run ID and the run's governance artifacts are accessible. | Light, Full | `runs/<run-id>/` exists and contains at minimum `tsc.yml`. |
| R8 | **Acceptance criteria trace to TSC.** Each criterion maps to one or more Target State Criteria in the active run's `tsc.yml`. | Full | Every criterion has an explicit TSC reference. No orphan criteria exist. |
| R9 | **Binding Standard reference is current.** The item references the version of the Binding Standard it will be verified against. | Full | The referenced Binding Standard exists and has not been superseded by a scope change. |

### 2.3 Readiness Objection Protocol

When a Builder determines that a work item fails any DoR condition:

1. The Builder identifies the specific failing condition(s) by number (R1â€“R9).
2. The Builder signals the Orchestrator with the failing conditions and what is missing or ambiguous.
3. The Orchestrator resolves the gap â€” by refining the item, adding missing information, or escalating to the Human Stakeholder if needed.
4. The item remains in `Draft` status until all applicable DoR conditions are satisfied, at which point the Orchestrator transitions it to `Ready`.

---

## 3. Definition of Done (DoD)

A backlog item is **Done** if and only if all of the following conditions are met. No item may be marked `Done` unless every condition holds.

### 3.1 Required Conditions

| # | Condition | Test |
|---|-----------|------|
| D1 | **All output artifacts exist.** Every artifact listed in the work item exists at the specified file path. | File-existence check on every declared output path. |
| D2 | **All acceptance criteria pass verification.** The Verifier has independently executed the verifier recipe for every acceptance criterion and recorded a `pass` verdict. | Every criterion has a corresponding `verify_result` event with `result: pass`. Zero criteria have `result: fail` without subsequent remediation and re-verification to `pass`. |
| D3 | **Verification is recorded.** All verification results are logged in `events/verify-<run-id>.jsonl` (governed mode) or noted in the work item (ungoverned mode). | Event log entries exist and are complete. |
| D4 | **No unresolved remediation.** If verification previously failed and remediation was performed, the remediated work has been re-verified and now passes. | No open remediation tasks linked to this work item. |
| D5 | **Builder and Verifier are distinct.** The pass verdict was issued by an agent operating in the Verifier role, not by the Builder who produced the work. | Verification events identify the Verifier role. In single-session operation, an explicit role switch is logged before verification. |

### 3.2 Conditional Conditions (Governed Mode)

| # | Condition | Applies In | Test |
|---|-----------|------------|------|
| D6 | **Binding Standard criteria satisfied.** All applicable criteria from the Binding Standard for this work item's scope are verified as passing. | Full | Cross-reference between Binding Standard criteria and verification results shows full coverage. |
| D7 | **Scope changes recorded.** If the work item's scope, acceptance criteria, or verifier recipe were modified after the item became `Ready`, those changes are recorded in `runs/<run-id>/scope-changes.yml`. | Light, Full | No undocumented divergence between the original item spec and the final verified state. |

### 3.3 Done vs. Certified

`Done` applies to individual backlog items. **Certification** applies to a governed run as a whole and has additional requirements (all items Done, all TSC verified, certification packet complete). A `Done` item contributes to run certification but does not trigger it.

---

## 4. Verifier Rubric

The Verifier Rubric defines *how* verification is performed. It governs the Verifier role's behavior and ensures consistency across verification events.

### 4.1 Verification Principles

1. **Independence.** The Verifier evaluates work without input from the Builder about intent, shortcuts, or "what I meant." The artifacts and the acceptance criteria are the only inputs.

2. **Literalism.** Acceptance criteria are applied as written. The Verifier does not exercise judgment about whether failing criteria "still meets the spirit" of the requirement. If the criterion says X and the artifact shows not-X, the verdict is `fail`.

3. **Binary verdicts.** Each criterion results in exactly `pass` or `fail`. There is no `partial`, `conditional`, or `pass with reservations`. If a criterion almost passes, it fails.

4. **Evidence-based.** Every verdict must cite specific evidence â€” file paths, line numbers, command outputs, or observable states â€” that substantiate the determination.

5. **Reproducibility.** A different Verifier following the same recipe on the same artifacts should reach the same verdict. If the recipe allows for divergent outcomes, the recipe is deficient (the Verifier should escalate this per Â§4.4).

### 4.2 Verification Procedure

For each work item submitted for verification, the Verifier follows this procedure:

**Step 1 â€” Intake.**  
Receive from the Orchestrator: work item ID, acceptance criteria, verifier recipe, Binding Standard reference (if governed), and output artifact paths.

**Step 2 â€” Precondition check.**  
Confirm all output artifacts exist at their declared paths. If any artifact is missing, the verdict is `fail` immediately (criterion D1 is not met). Record which artifacts are missing.

**Step 3 â€” Per-criterion evaluation.**  
For each acceptance criterion, execute the verifier recipe steps. Record:

- Criterion ID or text
- Verifier recipe step(s) executed
- Observed result
- Verdict: `pass` or `fail`
- Evidence: specific reference to what was observed
- Remediation instruction (if `fail`): what specifically must change for this criterion to pass

**Step 4 â€” Aggregate verdict.**  
The work item passes verification if and only if every acceptance criterion received a `pass` verdict. A single `fail` on any criterion means the work item as a whole fails.

**Step 5 â€” Record results.**  
Log all per-criterion results as `verify_result` events. Notify the Orchestrator of the aggregate verdict.

### 4.3 Verification Event Schema

Each `verify_result` event in `events/verify-<run-id>.jsonl` must include:

```jsonl
{
  "event_type": "verify_result",
  "timestamp": "<ISO-8601>",
  "run_id": "<run-id>",
  "work_item_id": "<item-id>",
  "criterion_id": "<criterion-id-or-index>",
  "criterion_text": "<the acceptance criterion as written>",
  "result": "pass | fail",
  "evidence": "<specific reference to what was observed>",
  "remediation": "<what must change to pass â€” null if pass>",
  "verifier_role": "Verifier"
}
```

### 4.4 Verifier Escalation Triggers

The Verifier escalates to the Orchestrator (not the Builder) when:

| Situation | Action |
|---|---|
| Acceptance criteria are ambiguous â€” the Verifier cannot determine what constitutes pass vs. fail. | Escalate with the specific criterion and the ambiguity. The Orchestrator must clarify or revise the criterion before verification can proceed. |
| The verifier recipe is incomplete â€” it does not cover all acceptance criteria, or a recipe step is not executable. | Escalate with the gap identified. The recipe must be fixed before verification proceeds. |
| The verifier recipe requires access or capabilities the Verifier does not have. | Escalate with the specific requirement. The Orchestrator must provide access or revise the recipe. |
| The Verifier believes the criteria are *wrong* â€” they test the wrong thing relative to the stated purpose or TSC. | Escalate with a recommendation. This does not block verification of the criteria as written â€” the Verifier still evaluates them literally â€” but it flags a potential governance issue. |

---

## 5. Separation of Duties

Separation of duties is the foundational governance principle. It ensures accountability by preventing any single agent from both producing and certifying its own work.

### 5.1 Core Rules

| Rule | Description | Rationale |
|---|---|---|
| **SD1: No self-verification.** | The agent that produced an artifact may not issue the formal verification verdict for that artifact. | Eliminates confirmation bias and ensures independent quality assessment. |
| **SD2: No verdict override.** | No agent may reverse a Verifier's `fail` verdict. The only paths forward are remediation (fix the work) or scope change (fix the criteria). | Preserves the authority and independence of the Verifier role. |
| **SD3: No scope expansion without handoff.** | A Builder may not expand the scope of assigned work. Discovered needs must be escalated to the Orchestrator. | Prevents untracked work and scope creep. |
| **SD4: Orchestrator does not build.** | The Orchestrator may not produce deliverable artifacts. It coordinates, decomposes, assigns, and tracks â€” it does not implement. | Keeps coordination and execution concerns separated. |
| **SD5: Verifier does not fix.** | The Verifier may not modify Builder output. It evaluates and provides remediation instructions â€” it does not implement corrections. | Maintains clean separation between evaluation and implementation. |
| **SD6: Council advises, never acts.** | Council Members may not take action outside deliberation. Their output is advisory input to the Orchestrator. | Prevents deliberation from bypassing the governance workflow. |

### 5.2 Single-Session Discipline

When one Claude Code session enacts multiple roles (the procedural-first phase), separation of duties is enforced through behavioral discipline:

1. **Explicit role declaration.** Before performing any role-specific action, the session states which role it is operating as.
2. **No blended operations.** Build and verify must not occur in a continuous flow. After completing Builder work, the session must perform an explicit role transition and approach the work as a Verifier would â€” examining it fresh, not merely confirming what was just produced.
3. **Transition logging.** In governed mode, role transitions are logged as `phase_transition` events. In ungoverned mode, role transitions should be noted conversationally.
4. **Context separation for Councils.** When a session enacts Council Members, it operates from the deliberation inputs only, not from the full session history. The session must not carry forward Builder or Verifier context into a Council deliberation.

### 5.3 Prohibited Combinations

These role combinations within the same unit of work are always prohibited, regardless of session topology:

| Combination | Prohibition |
|---|---|
| Builder + Verifier (same work item) | Cannot build and formally verify the same artifact. |
| Builder + Orchestrator (simultaneously) | Cannot assign work to yourself. The Orchestrator assigns, *then* the session transitions to Builder. |
| Verifier + Council Member (same deliberation) | Cannot deliberate on and then verify the output of that deliberation. |

---

## 6. Governance Escalation

EDIKT operates in three modes with increasing rigor. Escalation is always additive â€” moving to a higher mode means creating additional artifacts in the same structure, never reformatting existing work.

### 6.1 Mode Definitions

| Mode | Description | When to Use |
|---|---|---|
| **Ungoverned** | Normal assistant behavior. Memory-aware, minimal structure. No phase gates, no formal verification required. | Simple tasks, exploration, routine work with low risk and clear paths. |
| **Light Governance** | Formal artifacts for scope and verification, but reduced minimum set. Phase gates apply for build and verify. | Work with moderate complexity, some risk of rework, or where explicit acceptance criteria add value. |
| **Full Governance** | Complete artifact set, council deliberation available, full phase gates, certification required. | High-stakes work, complex decisions, work requiring audit trails, multi-party coordination, or anything where the cost of failure justifies the overhead. |

### 6.2 Minimum Artifact Sets by Mode

| Artifact | Ungoverned | Light | Full |
|---|---|---|---|
| Beads work items (`.beads/backlog/`) | Optional | Required | Required |
| Run directory (`runs/<run-id>/`) | Not created | Created | Created |
| `target-state.yml` | â€” | Optional | Required |
| `tsc.yml` | â€” | Required | Required |
| `binding-standard.yml` | â€” | Required | Required |
| `scope-changes.yml` | â€” | On demand | Required (even if empty) |
| `certification.yml` | â€” | â€” | Required |
| Council outputs | â€” | â€” | On demand |
| Event logs (`events/`) | Optional | Required (verify events) | Required (all event types) |
| Certification packet | â€” | â€” | Required |

### 6.3 Escalation Triggers

The Orchestrator evaluates whether to escalate governance mode based on these signals:

| Signal | Suggested Escalation |
|---|---|
| Task is a simple, well-understood change with negligible risk. | Remain ungoverned. |
| Task has multiple acceptance criteria or non-trivial verification needs. | Escalate to light governance. |
| Work involves irreversible changes, external commitments, or regulatory concerns. | Escalate to full governance. |
| Previous attempt at the same work failed verification. | Escalate by one level (ungoverned â†’ light, light â†’ full). |
| Human Stakeholder requests formal governance. | Comply with the requested level. |
| Multiple agents or sessions are involved. | Minimum light governance (coordination requires shared artifacts). |
| The decision requires trade-off analysis or multi-perspective evaluation. | Full governance with council deliberation. |

### 6.4 De-escalation

Governance mode may be reduced only by the Human Stakeholder, recorded as an ADR. The Orchestrator may not de-escalate unilaterally. The rationale: escalation happens because risk was identified, and accepting that risk is a human judgment.

---

## 7. Remediation Protocol

When verification fails, remediation follows a structured protocol that preserves accountability and prevents infinite loops.

### 7.1 Remediation Flow

```
Verifier issues FAIL verdict
        â”‚
        â–¼
Orchestrator receives verdict + remediation instructions
        â”‚
        â–¼
Orchestrator creates remediation task(s)
  - Linked to original work item
  - Acceptance criteria = the specific failed criteria
  - Remediation instructions from Verifier become task context
  - Assigned to Builder role
        â”‚
        â–¼
Builder executes remediation
  - Fixes only what failed (no scope expansion)
  - Signals completion
        â”‚
        â–¼
Verifier re-verifies
  - Evaluates ONLY the previously-failed criteria
  - Previously-passed criteria are not re-evaluated unless
    the remediation could have affected them
        â”‚
        â”œâ”€â”€ PASS â†’ Original work item transitions to Done
        â”‚
        â””â”€â”€ FAIL â†’ Loop continues (see Â§7.2 for loop-breaking)
```

### 7.2 Remediation Loop Breaker

Infinite remediation loops indicate a systemic problem â€” typically flawed criteria, a misunderstanding of the target state, or a capability gap.

| Failure Count | Action |
|---|---|
| 1st failure | Normal remediation. Builder fixes and resubmits. |
| 2nd failure (same criterion) | Orchestrator reviews the criterion and the remediation instructions for clarity. The Orchestrator may refine the verifier recipe or provide additional context to the Builder. |
| 3rd failure (same criterion) | **Mandatory escalation to Human Stakeholder.** The criterion itself may need revision via scope change. The Orchestrator presents: the criterion, all three failure reports, and a recommendation (revise criterion, reassign to a different Builder, or abandon the work item). |

Failure count is tracked per criterion, not per work item. A work item that fails on criterion A, remediates successfully, then fails on criterion B starts a new count for B.

### 7.3 Remediation Task Requirements

Remediation tasks must meet DoR like any other task. Specifically:

- **Scope:** Limited to the failed criteria. The remediation task does not reopen passing criteria or expand scope.
- **Acceptance criteria:** Identical to the failed criteria from the original work item (unless a scope change has modified them).
- **Verifier recipe:** Same as the original, unless the Orchestrator has refined it during loop analysis.
- **Context:** Includes the Verifier's remediation instructions and all prior failure evidence.
- **Link:** References the original work item ID and the specific failed criteria.

### 7.4 Cascading Failure

If a work item's failure affects downstream items (items that depend on it):

1. The Orchestrator identifies all downstream items in the dependency graph.
2. Downstream items that are `In Progress` are paused and their status set to `Blocked`.
3. Downstream items that are `Ready` but not yet started remain `Ready` but the Orchestrator does not assign them until the upstream failure is resolved.
4. When the upstream item passes remediation and is marked `Done`, blocked items are unblocked and may proceed.

---

## 8. Governance Mode Interaction Summary

This matrix summarizes how each standard applies across governance modes:

| Standard | Ungoverned | Light Governance | Full Governance |
|---|---|---|---|
| DoR (Â§2.1: R1â€“R6) | Recommended | Required | Required |
| DoR (Â§2.2: R7â€“R9) | N/A | R7 required; R8â€“R9 optional | R7â€“R9 all required |
| DoD (Â§3.1: D1â€“D5) | D1â€“D2 recommended; D3â€“D5 optional | Required | Required |
| DoD (Â§3.2: D6â€“D7) | N/A | D7 required; D6 optional | Required |
| Verifier Rubric | Not required (self-test acceptable) | Required for formal verification | Required |
| Separation of Duties | Recommended | SD1â€“SD3 required | All rules required |
| Remediation Protocol | Informal | Required | Required |
| Loop Breaker escalation | N/A | Required at 3rd failure | Required at 3rd failure |

---

## 9. Standards Revision Process

Governance standards are living documents, but revisions are controlled:

1. **Any agent** may propose a revision by escalating to the Orchestrator with a specific change proposal and rationale.
2. **The Orchestrator** evaluates the proposal. If the change is material (alters what constitutes Ready, Done, or a valid verification), it must be escalated to the Human Stakeholder.
3. **The Human Stakeholder** approves or rejects the revision.
4. **Approved revisions** are recorded as ADRs in `governance/decisions/` and the standards document is updated.
5. **In-flight work** is evaluated under the standards that were active when the work item became `Ready`, unless the revision is explicitly declared retroactive in the ADR.

---

## 10. Validation Checklist

This document satisfies its acceptance criteria if:

- [ ] Given any backlog item, an agent can unambiguously determine if it is Ready (by evaluating Â§2 conditions)
- [ ] Given any backlog item, an agent can unambiguously determine if it is Done (by evaluating Â§3 conditions)
- [ ] A Verifier agent can execute verification using only this document and the Binding Standard (Â§4 provides the complete procedure)
- [ ] Separation of duties rules are explicit and testable (Â§5)
- [ ] Governance escalation criteria are actionable â€” the Orchestrator can determine the appropriate mode (Â§6)
- [ ] Remediation protocol covers failure, re-verification, loop-breaking, and cascading impact (Â§7)
- [ ] All standards are cross-referenced to governance modes showing which apply when (Â§8)
