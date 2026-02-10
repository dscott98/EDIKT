# Definition of Ready (DoR)

A backlog item is **Ready** if and only if all applicable conditions below are met. An item that fails any condition MUST NOT be started — the Builder must raise a readiness objection to the Orchestrator.

---

## Required Conditions

These conditions apply in all governance modes (ungoverned, light, full).

| # | Condition | Binary Test | Beads Field |
|---|-----------|-------------|-------------|
| R1 | **Scope is bounded.** The item describes exactly what is in scope and, where ambiguity is likely, what is explicitly out of scope. | A Builder reading only this item can determine whether a given piece of work falls inside or outside its boundary — no clarifying questions needed. | `scope` (§5.2, §5.3) |
| R2 | **Acceptance criteria are binary-testable.** Each criterion is a statement that can be evaluated to exactly one of `pass` or `fail`. No subjective judgment, partial credit, or "good enough" thresholds. | Every criterion can be rewritten as: "Given [precondition], when [action], then [expected result]" — and the expected result is objectively observable. | `acceptance_criteria` (§5.2) |
| R3 | **Verifier recipe is explicit.** The item specifies *how* each acceptance criterion will be tested — the steps a Verifier must follow to produce a pass/fail determination. | A Verifier unfamiliar with the work can execute the recipe mechanically and arrive at a definitive result. | `verifier_recipe` (§5.2) |
| R4 | **Dependencies are declared.** All inputs, prerequisites, and upstream items that must be complete or available before work begins are listed. | Each dependency either (a) already exists and is accessible, or (b) is tracked as a separate backlog item with a clear completion path. | `dependencies` (§5.1), `inputs` (§5.2) |
| R5 | **Output artifacts are specified.** The item lists every file or artifact that must be produced, including the exact file path where each artifact will be placed. | The Builder knows before starting exactly which files to create and where to put them. The Verifier knows exactly where to look. | `output_artifacts` (§5.2) |
| R6 | **Purpose is stated.** The item explains *why* this work matters — what it contributes to the parent story/epic/run. | A Builder can make reasonable micro-decisions during execution by reference to the stated purpose, without needing to escalate. | `purpose` (§5.1) |

---

## Conditional Conditions (Governed Mode)

These conditions apply only in light and/or full governance modes, as indicated.

| # | Condition | Applies In | Binary Test | Beads Field |
|---|-----------|------------|-------------|-------------|
| R7 | **Linked to an active run.** The item is associated with a run ID and the run's governance artifacts are accessible. | Light, Full | `runs/<run-id>/` exists and contains at minimum `tsc.yml`. | `run_id` (§5.1) |
| R8 | **Acceptance criteria trace to TSC.** Each acceptance criterion maps to one or more Target State Criteria in the active run's `tsc.yml`. | Full | Every criterion has an explicit `tsc_ref`. No orphan criteria exist. | `acceptance_criteria[].tsc_ref` (§5.2) |
| R9 | **Binding Standard reference is current.** The item references the version of the Binding Standard it will be verified against. | Full | The referenced Binding Standard exists and has not been superseded by a scope change. | `binding_standard_ref` (§5.2) |

---

## Readiness Objection Protocol

### Who Can Raise

Any agent assigned the **Builder** role for a work item may raise a readiness objection. The Builder is the only role that raises readiness objections — it is the last gate before work begins.

### When to Raise

A readiness objection MUST be raised when the Builder determines that a work item fails any applicable DoR condition (R1–R6 in all modes; R7–R9 in governed modes as applicable). The Builder must not begin work on an item that fails DoR.

### How to Raise

1. The Builder identifies the specific failing condition(s) by number (R1–R9).
2. The Builder signals the Orchestrator with:
   - The work item ID
   - The failing condition number(s)
   - A specific description of what is missing or ambiguous
3. The work item remains in `draft` status.

### How Objections Are Resolved

1. The **Orchestrator** receives the objection and evaluates it.
2. The Orchestrator resolves the gap by one of:
   - Refining the work item (adding missing scope, clarifying criteria, specifying dependencies)
   - Splitting the work item if it is too broad
   - Escalating to the **Human Stakeholder** if the gap requires judgment beyond the Orchestrator's authority
3. Once the gap is resolved, the Orchestrator re-evaluates all DoR conditions.
4. The item transitions from `draft` to `ready` only when all applicable conditions are satisfied.
5. The Orchestrator re-assigns the item to the Builder, who confirms readiness or raises a new objection.

---

## Governance Mode Applicability

| Condition | Ungoverned | Light Governance | Full Governance |
|-----------|------------|------------------|-----------------|
| R1–R6 | Recommended | Required | Required |
| R7 | N/A | Required | Required |
| R8 | N/A | Optional | Required |
| R9 | N/A | Optional | Required |

---

## Cross-Reference

- **Beads v0 Schema §12.1** — Maps each DoR condition to specific Beads entity fields.
- **Governance Standards (Doc 3) §2** — Authoritative source for DoR condition definitions and tests.
- **AGENTS.md §2.2** — Builder role constraints require readiness objection before starting non-Ready work.
- **Directive Phase Model §3.4** — Build phase entry criterion BU-E2 requires DoR satisfaction.
