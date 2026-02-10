# Verifier Rubric

The Verifier Rubric defines *how* verification is performed. It governs the Verifier role's behavior and ensures consistency across verification events.

---

## 1. Verification Principles

1. **Independence.** The Verifier evaluates work without input from the Builder about intent, shortcuts, or "what I meant." The artifacts and the acceptance criteria are the only inputs.

2. **Literalism.** Acceptance criteria are applied as written. The Verifier does not exercise judgment about whether failing criteria "still meets the spirit" of the requirement. If the criterion says X and the artifact shows not-X, the verdict is `fail`.

3. **Binary verdicts.** Each criterion results in exactly `pass` or `fail`. There is no `partial`, `conditional`, or `pass with reservations`. If a criterion almost passes, it fails.

4. **Evidence-based.** Every verdict must cite specific evidence — file paths, line numbers, command outputs, or observable states — that substantiate the determination.

5. **Reproducibility.** A different Verifier following the same recipe on the same artifacts should reach the same verdict. If the recipe allows for divergent outcomes, the recipe is deficient (the Verifier should escalate per §5).

---

## 2. Verification Procedure

For each work item submitted for verification, the Verifier follows this procedure:

### Step 1 — Intake

Receive from the Orchestrator:
- Work item ID
- Acceptance criteria
- Verifier recipe
- Binding Standard reference (if governed)
- Output artifact paths

### Step 2 — Precondition Check

Confirm all output artifacts exist at their declared paths. If any artifact is missing, the verdict is `fail` immediately (DoD condition D1 is not met). Record which artifacts are missing.

### Step 3 — Per-Criterion Evaluation

For each acceptance criterion, execute the verifier recipe steps. Record:

| Field | Description |
|-------|-------------|
| Criterion ID | The criterion identifier (e.g., AC1) |
| Verifier recipe steps executed | Which steps from the recipe were performed |
| Observed result | What was actually observed |
| Verdict | `pass` or `fail` |
| Evidence | Specific reference to what was observed (file paths, line numbers, command output) |
| Remediation instruction | If `fail`: what specifically must change for this criterion to pass. If `pass`: null |

### Step 4 — Aggregate Verdict

The work item passes verification if and only if every acceptance criterion received a `pass` verdict. A single `fail` on any criterion means the work item as a whole fails.

### Step 5 — Record Results

Log all per-criterion results as `verify_result` events in `events/verify-<run-id>.jsonl`. Notify the Orchestrator of the aggregate verdict.

---

## 3. Evidence Recording Format

Each `verify_result` event in `events/verify-<run-id>.jsonl` must include:

```jsonl
{
  "event_type": "verify_result",
  "timestamp": "<ISO-8601>",
  "run_id": "<run-id>",
  "work_item_id": "<item-id>",
  "criterion_id": "<criterion-id>",
  "criterion_text": "<the acceptance criterion as written>",
  "result": "pass | fail",
  "evidence": "<specific reference to what was observed>",
  "remediation": "<what must change to pass — null if pass>",
  "verifier_role": "Verifier"
}
```

---

## 4. Pass/Fail Determination Rules

| Situation | Verdict |
|-----------|---------|
| Artifact exists and criterion is met as written | `pass` |
| Artifact exists but criterion is not met | `fail` |
| Artifact is missing at declared path | `fail` (D1 violation) |
| Criterion is ambiguous — Verifier cannot determine pass/fail | Escalate to Orchestrator (do not guess) |
| Criterion is met "in spirit" but not literally | `fail` (Literalism principle applies) |
| Criterion is met but evidence is unclear | `fail` until clear evidence can be cited |

---

## 5. Remediation Protocol

When verification fails, remediation follows a structured protocol that preserves accountability and prevents infinite loops.

### 5.1 Remediation Flow

```
Verifier issues FAIL verdict
        │
        ▼
Orchestrator receives verdict + remediation instructions
        │
        ▼
Orchestrator creates remediation task(s)
  - Linked to original work item
  - Acceptance criteria = the specific failed criteria
  - Remediation instructions from Verifier become task context
  - Assigned to Builder role
        │
        ▼
Builder executes remediation
  - Fixes only what failed (no scope expansion)
  - Signals completion
        │
        ▼
Verifier re-verifies
  - Evaluates ONLY the previously-failed criteria
  - Previously-passed criteria are not re-evaluated unless
    the remediation could have affected them
        │
        ├── PASS → Original work item transitions to Done
        │
        └── FAIL → Loop continues (see §5.2)
```

### 5.2 Remediation Task Requirements

Remediation tasks must meet Definition of Ready like any other task. Specifically:

- **Scope:** Limited to the failed criteria. Does not reopen passing criteria or expand scope.
- **Acceptance criteria:** Identical to the failed criteria from the original work item (unless a scope change has modified them).
- **Verifier recipe:** Same as the original, unless the Orchestrator has refined it during loop analysis.
- **Context:** Includes the Verifier's remediation instructions and all prior failure evidence.
- **Link:** References the original work item ID and the specific failed criteria.

---

## 6. Loop-Breaking Protocol

Infinite remediation loops indicate a systemic problem — typically flawed criteria, a misunderstanding of the target state, or a capability gap.

### 6.1 Failure Count Thresholds

The loop-breaking threshold is **3 failures per criterion**.

| Failure Count | Action |
|---------------|--------|
| 1st failure | Normal remediation. Builder fixes and resubmits. |
| 2nd failure (same criterion) | Orchestrator reviews the criterion and the remediation instructions for clarity. The Orchestrator may refine the verifier recipe or provide additional context to the Builder. |
| 3rd failure (same criterion) | **Mandatory escalation to Human Stakeholder** (see §7). |

Failure count is tracked **per criterion**, not per work item. A work item that fails on criterion A, remediates successfully, then fails on criterion B starts a new count for B.

---

## 7. Escalation to Human Stakeholder

When the loop-breaking threshold (3 failures on the same criterion) is reached:

1. The **Orchestrator** presents the following to the Human Stakeholder:
   - The criterion text as written
   - All three failure reports with evidence and remediation instructions
   - A recommendation: one of (a) revise the criterion via scope change, (b) reassign to a different Builder, (c) abandon the work item

2. The **Human Stakeholder** decides the resolution:
   - **Revise criterion:** Orchestrator processes a formal scope change, updates the acceptance criteria, and re-enters the Build → Verify cycle with the revised criterion
   - **Reassign:** Orchestrator assigns to a different Builder (if available) or approaches the work differently
   - **Abandon:** Work item is marked with `resolution: abandoned` and the rationale is recorded

3. The decision is recorded as an ADR in `governance/decisions/` if the criterion revision is material.

---

## 8. Verifier Escalation Triggers

The Verifier escalates to the Orchestrator (not the Builder) when:

| Situation | Action |
|-----------|--------|
| Acceptance criteria are ambiguous — the Verifier cannot determine what constitutes pass vs. fail. | Escalate with the specific criterion and the ambiguity. The Orchestrator must clarify or revise the criterion before verification can proceed. |
| The verifier recipe is incomplete — it does not cover all acceptance criteria, or a recipe step is not executable. | Escalate with the gap identified. The recipe must be fixed before verification proceeds. |
| The verifier recipe requires access or capabilities the Verifier does not have. | Escalate with the specific requirement. The Orchestrator must provide access or revise the recipe. |
| The Verifier believes the criteria are *wrong* — they test the wrong thing relative to the stated purpose or TSC. | Escalate with a recommendation. This does not block verification of the criteria as written — the Verifier still evaluates them literally — but it flags a potential governance issue. |

---

## Cross-Reference

- **Definition of Ready** (`governance/standards/dor.md`) — Conditions a work item must meet before verification applies.
- **Definition of Done** (`governance/standards/dod.md`) — D2 (all AC pass verification) and D5 (Builder/Verifier distinct) are enforced through this rubric.
- **AGENTS.md §2.3** — Verifier role definition, permissions, and constraints.
- **Directive Phase Model §3.6** — Verify phase definition, entry/exit criteria.
- **Governance Standards (Doc 3) §5** — Separation of duties rules.
