# EDIKT Directive Phase Model

**Document:** 6 of 11 â€” Directive Phase Model  
**Purpose:** Define the phase-gated execution model that governs work from intake to certification, including phase definitions, entry/exit criteria, artifact flows, transition rules, and dual-loop interaction.  
**Depends On:** Document 3 (Governance Standards), Document 5 (Artifact Schema Catalog)  
**Status:** Draft

---

## 1. Overview

The Directive is EDIKT's governance engine â€” a phase-gated execution model that ensures work progresses through a disciplined sequence from intent to certified completion. It operates as a **dual-loop** system:

- **Outer Loop:** Strategic alignment â€” ensures the work remains connected to stakeholder intent, constraints, and domain requirements throughout execution.
- **Inner Loop:** Tactical execution â€” the operational cycle that transforms intent into verified artifacts: **Observe â†’ Think â†’ Plan â†’ Build â†’ Execute â†’ Verify â†’ Learn.**

The Directive enforces **deterministic certainty**: define "done" before building, express it as binary-testable criteria, and do not declare completion until all criteria pass independent verification.

### 1.1 Relationship to Governance Modes

The Directive adapts to the active governance mode. Not all phases are mandatory in all modes â€” the mode determines the minimum phase set and artifact requirements. The phase definitions and contracts remain identical across modes; only the enforcement level changes.

| Mode | Phases Required | Key Behavior |
|---|---|---|
| **Ungoverned** | Build, Verify (advisory) | No phase gates enforced. Build and self-test are sufficient. No formal artifacts required. |
| **Light Governance** | Plan, Build, Verify | Phase gates enforced for Plan â†’ Build â†’ Verify. Reduced artifact set (TSC + Binding Standard minimum). |
| **Full Governance** | All seven phases | Complete phase gate enforcement. Full artifact set. Certification required at run close. |

### 1.2 Who Operates the Directive

The **Orchestrator** owns the Directive. It determines the current phase, evaluates entry/exit criteria, enforces phase gates, and manages transitions. No other role may advance, skip, or reorder phases.

---

## 2. Dual-Loop Architecture

### 2.1 Outer Loop â€” Strategic Alignment

The Outer Loop is not a phase sequence but a set of **checkpoints** that the Orchestrator evaluates at defined moments during inner-loop execution. The Outer Loop ensures that tactical work remains aligned with strategic intent.

**Outer Loop concerns:**

- Is the Target State still valid given what we've learned?
- Have stakeholder priorities or constraints changed?
- Are the TSC still the right measure of success?
- Does the scope need to expand, contract, or pivot?
- Are risks materializing that require governance escalation?

**Outer Loop is evaluated:**

- Before entering the **Plan** phase (strategic alignment before committing to a plan).
- Before entering the **Verify** phase (confirm criteria haven't been invalidated by new information).
- After the **Learn** phase (incorporate lessons into strategic understanding).
- On any **escalation** from Builder or Verifier that questions scope or criteria validity.
- At **Orchestrator discretion** when signals suggest misalignment.

**Outer Loop outputs:**

| Output | Effect on Inner Loop |
|---|---|
| **Aligned â€” proceed** | Inner Loop continues to the next phase. |
| **Scope change required** | Inner Loop pauses. Orchestrator processes a formal scope change (updates TSC, Binding Standard) via `scope-changes.yml`. Inner Loop resumes at the appropriate phase once the change is applied. |
| **Governance escalation** | Governance mode increases (ungoverned â†’ light â†’ full). Additional artifacts and phase gates become mandatory. In-flight work is not discarded â€” it is supplemented. |
| **Abort** | Run is terminated. Certification status is `not_certified`. Requires Human Stakeholder approval. |

### 2.2 Inner Loop â€” Tactical Execution

The Inner Loop is the seven-phase operational cycle. Each phase has defined entry criteria, exit criteria, artifacts consumed and produced, and a responsible role.

```
â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
â”‚                        OUTER LOOP                                   â”‚
â”‚         (Strategic Alignment â€” evaluated at checkpoints)            â”‚
â”‚                                                                     â”‚
â”‚    â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”   â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”   â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”   â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”          â”‚
â”‚    â”‚ Observe â”‚â”€â”€â–¶â”‚  Think  â”‚â”€â”€â–¶â”‚  Plan   â”‚â”€â”€â–¶â”‚  Build  â”‚          â”‚
â”‚    â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜   â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜   â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜   â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜          â”‚
â”‚                                                     â”‚               â”‚
â”‚                                                     â–¼               â”‚
â”‚    â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”   â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”   â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”                        â”‚
â”‚    â”‚  Learn  â”‚â—€â”€â”€â”‚ Verify  â”‚â—€â”€â”€â”‚ Execute â”‚                        â”‚
â”‚    â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜   â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜   â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜                        â”‚
â”‚         â”‚                                                           â”‚
â”‚         â””â”€â”€ (feeds back into Outer Loop and next iteration) â”€â”€â”€â”€â”€â”€â–¶â”‚
â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
```

### 2.3 Iteration

The Inner Loop may iterate within a single run:

- **Verification failure** sends work back to Build (via remediation tasks) without restarting the full loop.
- **Scope changes** may require re-entering Think or Plan to incorporate new criteria.
- **Multiple work items** within a run each traverse Build â†’ Execute â†’ Verify independently, while Observe, Think, Plan, and Learn typically execute once per run (or once per significant scope change).

---

## 3. Phase Definitions

### 3.1 Phase 1: Observe

**Purpose:** Gather and structure the information needed to understand the current state, the desired outcome, and the context surrounding the work. Observation is about *intake*, not analysis.

**Responsible Role:** Orchestrator

**Activities:**

- Receive and record the Human Stakeholder's intent, goals, and constraints.
- Inventory the current state: what exists, what's available, what's missing.
- Identify relevant prior work, decisions (ADRs), and lessons learned from previous runs.
- Collect domain context, technical constraints, and environmental factors.
- Determine the appropriate governance mode based on escalation signals (Governance Standards Â§6.3).

**Entry Criteria:**

| # | Criterion | Test |
|---|---|---|
| OB-E1 | A request or intent has been received from the Human Stakeholder or is derived from a prior run's Learn phase. | An actionable statement of work or goal exists. |
| OB-E2 | The Orchestrator has access to the repository and EDIKT framework definitions. | `edikt/` directory and `governance/standards/` are accessible. |

**Exit Criteria:**

| # | Criterion | Test |
|---|---|---|
| OB-X1 | The governance mode is determined (ungoverned, light, or full). | Mode is explicitly declared. |
| OB-X2 | If governed: the run is initialized with `edikt:start`, creating `runs/<run-id>/`. | Run directory exists with the correct structure. |
| OB-X3 | The current state, intent, and constraints are recorded. | In full governance: `target-state.yml` draft exists with `context` fields populated. In light governance: intent is recorded in the run directory or work items. In ungoverned: intent is understood (no artifact required). |

**Artifacts:**

| Artifact | Consumed/Produced | Governance Modes |
|---|---|---|
| Prior run certifications and lessons | Consumed | Full |
| Prior ADRs (`governance/decisions/`) | Consumed | Light, Full |
| `runs/<run-id>/` directory | Produced | Light, Full |
| `target-state.yml` (draft) | Produced | Full |

---

### 3.2 Phase 2: Think

**Purpose:** Analyze the observed information to define the target state, identify risks, and determine what success looks like. Thinking is about *analysis and definition*, not planning the work.

**Responsible Role:** Orchestrator (may invoke Councils for complex analysis)

**Activities:**

- Refine the Target State from draft to a complete artifact.
- Identify and document risks, constraints, and assumptions.
- Define desired outcomes with priorities (must_have, should_have, nice_to_have).
- Extract Target State Criteria (TSC) â€” the discrete, binary-testable criteria that define success.
- Derive the Binding Standard from TSC â€” the verifier's operational checklist.
- Initialize `scope-changes.yml` (empty changes list).
- If deliberation is warranted: invoke a Council (e.g., Risk Assessment, Design Review) via the Orchestrator.

**Entry Criteria:**

| # | Criterion | Test |
|---|---|---|
| TH-E1 | Observe phase exit criteria are met. | OB-X1 through OB-X3 are satisfied. |
| TH-E2 | Outer Loop checkpoint passes (strategic alignment confirmed before committing to analysis). | Orchestrator confirms intent is current and no pre-existing scope changes invalidate the work. |

**Exit Criteria:**

| # | Criterion | Test |
|---|---|---|
| TH-X1 | Target State is complete: title, description, context (current state, motivation, constraints, assumptions, stakeholders), outcomes, and governance mode are all populated. | All required fields per Artifact Schema Catalog Â§3.3 are non-empty and valid. |
| TH-X2 | TSC are defined: every outcome has at least one binary-testable criterion. No criterion uses subjective language. | `tsc.yml` exists with all required fields per Artifact Schema Catalog Â§4.3. Every `must_have` outcome has at least one TSC. |
| TH-X3 | Binding Standard is derived: every non-deferred TSC criterion appears in at least one verification group with verification steps, pass/fail conditions, and evidence requirements. | `binding-standard.yml` exists and satisfies the consistency constraint (Artifact Schema Catalog Â§5.3). |
| TH-X4 | Scope Changes artifact is initialized. | `scope-changes.yml` exists with an empty `changes` array. |
| TH-X5 | If Councils were invoked: outputs are recorded. | Council output files exist in `runs/<run-id>/council-outputs/`. |

**Artifacts:**

| Artifact | Consumed/Produced | Governance Modes |
|---|---|---|
| `target-state.yml` (draft from Observe) | Consumed | Full |
| `target-state.yml` (complete) | Produced | Full |
| `tsc.yml` | Produced | Light, Full |
| `binding-standard.yml` | Produced | Light, Full |
| `scope-changes.yml` (initialized) | Produced | Full |
| Council outputs | Produced (if invoked) | Full |
| `events/directive-<run-id>.jsonl` | Produced (phase transition event) | Light, Full |

---

### 3.3 Phase 3: Plan

**Purpose:** Decompose the work defined by TSC into an executable backlog â€” a structured set of epics, stories, tasks, and subtasks that, when completed, will satisfy all criteria.

**Responsible Role:** Orchestrator

**Activities:**

- Decompose the target state into Beads backlog items: Epics â†’ Stories â†’ Tasks â†’ Subtasks.
- Ensure every TSC criterion is traceable to at least one task's acceptance criteria.
- Define acceptance criteria, verifier recipes, output artifact paths, and dependencies for every task.
- Validate every task against the Definition of Ready (Governance Standards Â§2).
- Identify the execution sequence based on dependencies.
- Perform an Outer Loop checkpoint: confirm the plan aligns with the target state before committing to execution.

**Entry Criteria:**

| # | Criterion | Test |
|---|---|---|
| PL-E1 | Think phase exit criteria are met. | TH-X1 through TH-X5 are satisfied (as applicable to governance mode). |
| PL-E2 | Outer Loop checkpoint passes. | Orchestrator confirms the target state and TSC are still valid. No pending scope changes. |

**Exit Criteria:**

| # | Criterion | Test |
|---|---|---|
| PL-X1 | Backlog items exist in `.beads/backlog/` covering all TSC criteria. | Every non-deferred TSC criterion is referenced by at least one task's `acceptance_criteria[].tsc_ref`. |
| PL-X2 | Every task meets Definition of Ready (conditions R1â€“R6; R7â€“R9 as applicable). | DoR evaluation passes for all tasks in the backlog. |
| PL-X3 | Dependency graph has no unresolvable cycles. | Tasks can be topologically sorted by dependencies. |
| PL-X4 | At least one task is `ready` and assignable (no unmet dependencies). | At least one task has `status: ready` and all `dependencies` are either `done` or empty. |

**Artifacts:**

| Artifact | Consumed/Produced | Governance Modes |
|---|---|---|
| `tsc.yml` | Consumed | Light, Full |
| `binding-standard.yml` | Consumed | Light, Full |
| Beads backlog items (`.beads/backlog/**`) | Produced | Light, Full |
| `events/directive-<run-id>.jsonl` | Produced (phase transition event) | Light, Full |

---

### 3.4 Phase 4: Build

**Purpose:** Produce the deliverable artifacts specified by assigned tasks. Building is *implementation* â€” creating the outputs that will be verified.

**Responsible Role:** Builder

**Activities:**

- Accept an assigned task from the Orchestrator.
- Confirm the task meets Definition of Ready; raise a readiness objection if not.
- Produce all output artifacts at the paths specified in the task's `output_artifacts`.
- Self-test against acceptance criteria (advisory, not authoritative).
- Signal completion to the Orchestrator.

**Entry Criteria:**

| # | Criterion | Test |
|---|---|---|
| BU-E1 | Plan phase exit criteria are met (initial iteration) or a remediation/new task is assigned (subsequent iterations). | PL-X1 through PL-X4 are satisfied, or a specific task has been assigned by the Orchestrator. |
| BU-E2 | The assigned task meets Definition of Ready. | All applicable DoR conditions (R1â€“R9) pass. |
| BU-E3 | The Builder role is explicitly active. | Role transition to Builder is declared (and logged in governed mode). |

**Exit Criteria:**

| # | Criterion | Test |
|---|---|---|
| BU-X1 | All output artifacts specified in the task exist at their declared paths. | File-existence check on every `output_artifacts[].path`. |
| BU-X2 | The Builder has self-tested against all acceptance criteria and reports results (advisory). | Self-test results are communicated to the Orchestrator. |
| BU-X3 | Completion is signaled to the Orchestrator. | Orchestrator receives the completion signal with artifact paths and self-test results. |

**Artifacts:**

| Artifact | Consumed/Produced | Governance Modes |
|---|---|---|
| Assigned task (Beads work item) | Consumed | All |
| Governance artifacts (TSC, Binding Standard) for context | Consumed | Light, Full |
| Deliverable output artifacts | Produced | All |
| `events/directive-<run-id>.jsonl` | Produced (phase transition event) | Light, Full |

**Build Phase Boundaries:**

- The Builder works only within the scope of the assigned task. Scope expansion requires escalation to the Orchestrator (Governance Standards Â§5, SD3).
- Multiple tasks may be in Build phase simultaneously in multi-agent operation. In single-session operation, tasks are built sequentially.
- The Build phase may iterate for remediation: if verification fails, the Builder re-enters Build on a remediation task.

---

### 3.5 Phase 5: Execute

**Purpose:** Execute or deploy the built artifacts in their target context â€” make the work operational. In many EDIKT workflows (especially documentation and framework-building), Build and Execute merge because the act of creating an artifact *is* the execution. This phase exists as a distinct gate for workflows where build and deployment are separate concerns.

**Responsible Role:** Builder (or a specialized deployment role if defined)

**Activities:**

- Deploy, install, or activate the built artifacts in their intended environment.
- Run any integration or smoke tests that confirm the artifacts are operational (distinct from formal verification).
- Record any execution-specific observations (e.g., runtime behavior, integration issues).

**Entry Criteria:**

| # | Criterion | Test |
|---|---|---|
| EX-E1 | Build phase exit criteria are met. | BU-X1 through BU-X3 are satisfied. |
| EX-E2 | All build artifacts are in their specified locations. | File-existence check passes. |

**Exit Criteria:**

| # | Criterion | Test |
|---|---|---|
| EX-X1 | Artifacts are operational in their target context. | For file artifacts: files are committed and accessible. For deployable artifacts: deployment succeeded and smoke tests pass. |
| EX-X2 | The Orchestrator is notified that execution is complete. | Transition to verification is requested. |

**Artifacts:**

| Artifact | Consumed/Produced | Governance Modes |
|---|---|---|
| Built artifacts | Consumed | All |
| Execution/deployment logs (if applicable) | Produced | Light, Full |
| `events/directive-<run-id>.jsonl` | Produced (phase transition event) | Light, Full |

**Merge Rule:** When Build and Execute are inseparable (the artifact's creation is its deployment â€” e.g., authoring a governance document that is immediately usable), the Orchestrator may declare Build and Execute as a **merged phase**. In this case, Build exit criteria (BU-X1â€“X3) and Execute exit criteria (EX-X1â€“X2) are evaluated together, and only one phase transition event is logged. This is not "skipping" Execute â€” it is acknowledging that the two phases are concurrent for this type of work.

---

### 3.6 Phase 6: Verify

**Purpose:** Independently evaluate the built/executed work against the Binding Standard and the task's acceptance criteria. Verification produces authoritative pass/fail verdicts.

**Responsible Role:** Verifier

**Activities:**

- Receive the verification request from the Orchestrator: work item, acceptance criteria, verifier recipe, Binding Standard reference, artifact paths.
- Execute the Verifier Rubric procedure (Governance Standards Â§4.2): Intake â†’ Precondition check â†’ Per-criterion evaluation â†’ Aggregate verdict â†’ Record results.
- For each criterion: record pass/fail, evidence, and remediation instructions (if fail).
- Log all results as `verify_result` events.
- Notify the Orchestrator of the aggregate verdict.

**Entry Criteria:**

| # | Criterion | Test |
|---|---|---|
| VE-E1 | Execute phase exit criteria are met (or merged Build+Execute criteria are met). | EX-X1 through EX-X2 are satisfied. |
| VE-E2 | Outer Loop checkpoint passes (criteria haven't been invalidated). | Orchestrator confirms TSC and Binding Standard are current â€” no pending scope changes affect the criteria under verification. |
| VE-E3 | The Verifier role is explicitly active and is distinct from the Builder for this work item. | Role transition to Verifier is declared. Separation of duties (SD1) is confirmed. |
| VE-E4 | The Verifier has received all required inputs. | Work item ID, acceptance criteria, verifier recipe, Binding Standard reference, and artifact paths are all provided. |

**Exit Criteria:**

| # | Criterion | Test |
|---|---|---|
| VE-X1 | Every acceptance criterion has a recorded verdict of `pass` or `fail`. | No criterion is unresolved. |
| VE-X2 | All verdicts are logged as `verify_result` events with evidence. | Event log entries exist in `events/verify-<run-id>.jsonl`. |
| VE-X3 | The Orchestrator has been notified of the aggregate verdict (all-pass or fail with specifics). | Orchestrator receives per-criterion results and remediation instructions (if any). |

**Post-Verification Orchestrator Actions:**

| Verdict | Action |
|---|---|
| **All criteria pass** | Work item status â†’ `done`. Proceed to next task or, if all tasks are done, advance to Learn. |
| **Any criterion fails** | Enter Remediation Protocol (Governance Standards Â§7). Create remediation task(s). Builder re-enters Build phase on remediation tasks. After remediation, re-enter Verify for the failed criteria. |
| **Remediation loop (3rd failure on same criterion)** | Mandatory escalation to Human Stakeholder (Governance Standards Â§7.2). |

**Artifacts:**

| Artifact | Consumed/Produced | Governance Modes |
|---|---|---|
| Binding Standard | Consumed | Light, Full |
| Work item (Beads task) | Consumed | All |
| Built/executed artifacts | Consumed (inspected) | All |
| `events/verify-<run-id>.jsonl` | Produced | Light, Full |
| `events/directive-<run-id>.jsonl` | Produced (phase transition event) | Light, Full |

---

### 3.7 Phase 7: Learn

**Purpose:** Capture lessons, update project memory, and prepare for either the next iteration or run closure. Learning is about *reflection and persistence* â€” ensuring that what was learned survives the current session.

**Responsible Role:** Orchestrator

**Activities:**

- Review the run's execution: what worked, what failed, what was unexpected.
- Capture lessons learned and record them in compaction snapshots or ADRs.
- Execute the compaction protocol (Beads v0 Schema Â§11) to archive completed work items.
- Update the Target State and TSC status fields to reflect verified results.
- If all TSC criteria are satisfied (or accepted with exceptions): trigger certification (`edikt:certify`).
- If further work remains: feed findings back into the Outer Loop for the next iteration.
- Perform an Outer Loop checkpoint: incorporate lessons into strategic understanding.

**Entry Criteria:**

| # | Criterion | Test |
|---|---|---|
| LE-E1 | All planned tasks for the current iteration have reached a terminal or stable state (`done`, `failed` with remediation complete, or `blocked` with acknowledged dependency). | No task is in `in_progress` or `in_review` without resolution. |
| LE-E2 | All verification results are recorded. | `events/verify-<run-id>.jsonl` contains results for all verified tasks. |

**Exit Criteria:**

| # | Criterion | Test |
|---|---|---|
| LE-X1 | Lessons learned are recorded. | In full governance: an ADR or lessons section in the certification README exists. In light governance: notes are captured in compaction snapshots or work item notes. |
| LE-X2 | Compaction is executed for eligible completed entities. | Compaction snapshot(s) exist in `.beads/compaction/` (if eligible entities exist). |
| LE-X3 | TSC statuses are updated to reflect verification results. | `tsc.yml` criteria statuses match the verification outcomes. |
| LE-X4 | Run disposition is determined. | One of: (a) certification triggered, (b) next iteration planned, (c) run paused with state preserved. |

**Certification Trigger (Full Governance):**

When all of the following are true, the Orchestrator triggers `edikt:certify`:

- All `must_have` TSC criteria have `status: passed`.
- Zero TSC criteria have `status: failed` (they are either `passed` or `deferred` with documented rationale).
- The Human Stakeholder has been consulted on any exceptions.

**Artifacts:**

| Artifact | Consumed/Produced | Governance Modes |
|---|---|---|
| All verification events | Consumed | Light, Full |
| `tsc.yml` (updated statuses) | Produced | Light, Full |
| Compaction snapshots (`.beads/compaction/`) | Produced | Light, Full |
| `certification.yml` (if certifying) | Produced | Full |
| Certification README | Produced | Full |
| ADRs for significant lessons | Produced (if warranted) | Light, Full |
| `events/directive-<run-id>.jsonl` | Produced (phase transition event) | Light, Full |

---

## 4. Phase Transition Rules

### 4.1 General Rules

1. **Sequential by default.** Phases proceed in order: Observe â†’ Think â†’ Plan â†’ Build â†’ Execute â†’ Verify â†’ Learn. The Orchestrator may not skip phases except as permitted by the governance mode (Â§4.2) or the Build+Execute merge rule (Â§3.5).

2. **Entry criteria are gates.** A phase cannot begin until all its entry criteria are satisfied. The Orchestrator evaluates entry criteria and blocks advancement when they are unmet.

3. **Exit criteria are gates.** A phase cannot be declared complete until all its exit criteria are satisfied. Partial completion is not recognized.

4. **Criteria are binary.** Entry and exit criteria are evaluated as pass or fail. No judgment calls, partial credit, or "close enough."

5. **Transitions are logged.** In governed mode, every phase transition produces a `phase_transition` event in `events/directive-<run-id>.jsonl`:

```jsonl
{
  "event_type": "phase_transition",
  "timestamp": "<ISO-8601>",
  "run_id": "<run-id>",
  "from_phase": "<phase-name or null if initial>",
  "to_phase": "<phase-name>",
  "work_item_id": "<item-id or null if run-level>",
  "entry_criteria_met": true,
  "notes": "<optional context>"
}
```

6. **Backward transitions are constrained.** Only the following backward transitions are permitted:

| From | To | Trigger |
|---|---|---|
| Verify â†’ Build | Verification failure triggers remediation. | Remediation task assigned. |
| Learn â†’ Think | Lessons learned require scope change affecting TSC. | Scope change processed. |
| Learn â†’ Plan | Next iteration requires additional work items. | New tasks identified. |
| Any â†’ Observe | Fundamental re-evaluation needed (rare). | Human Stakeholder directs. |

7. **Role transitions accompany phase transitions.** Phase transitions that change the responsible role (e.g., Plan â†’ Build switches from Orchestrator to Builder) require an explicit role switch per AGENTS.md Â§6.1.

### 4.2 Phase Requirements by Governance Mode

| Phase | Ungoverned | Light Governance | Full Governance |
|---|---|---|---|
| **Observe** | Implicit (no formal phase) | Optional (Orchestrator may skip if intent is clear) | Required |
| **Think** | Implicit | Optional (TSC and Binding Standard may be defined directly in Plan) | Required |
| **Plan** | Optional | Required | Required |
| **Build** | Required | Required | Required |
| **Execute** | Merged with Build | Merged with Build (unless distinct deployment needed) | Required (may merge with Build per Â§3.5) |
| **Verify** | Self-test only (advisory) | Required (formal verification) | Required (formal verification) |
| **Learn** | Optional | Recommended | Required |

**Interpretation:**

- **Ungoverned mode:** The Orchestrator need only ensure that Build and Verify (even if just self-test) occur. Other phases happen implicitly through the natural flow of conversation.
- **Light governance:** Plan, Build, and Verify are mandatory phase gates. Observe and Think may be condensed â€” the Orchestrator goes directly to defining TSC and Binding Standard if the intent is sufficiently clear. Learn is recommended but not gated.
- **Full governance:** All seven phases are mandatory gates. Every entry and exit criterion must be explicitly satisfied. The Outer Loop checkpoints before Plan and Verify are mandatory.

### 4.3 Phase Skipping (Prohibited and Permitted)

**Strictly prohibited (all modes):**

- Skipping Verify in governed mode. Work cannot be marked `done` without formal verification.
- Skipping Build. Artifacts do not produce themselves.
- Advancing past a failed gate. If exit criteria are not met, the phase is not complete.

**Permitted condensations:**

- In light governance: Observe and Think may be condensed into a single "Define" activity that produces TSC and Binding Standard directly.
- In any mode: Build and Execute may merge per the merge rule (Â§3.5).
- In ungoverned mode: all phases except Build are implicit. The Orchestrator uses judgment to determine what formality is needed.

**Important:** Condensation is not the same as skipping. A condensed phase still satisfies the exit criteria of the phases it absorbs. The Orchestrator must be able to demonstrate that the exit criteria are met, even if the phases were not formally separated.

---

## 5. Outer Loop Interaction Model

### 5.1 Checkpoint Triggers

The Outer Loop is evaluated at the following mandatory checkpoints in full governance:

| Checkpoint | When | Purpose |
|---|---|---|
| **Pre-Plan** | After Think, before Plan entry. | Confirm the target state, TSC, and Binding Standard reflect current stakeholder intent before committing to an execution plan. |
| **Pre-Verify** | After Execute, before Verify entry. | Confirm the criteria being verified haven't been invalidated by new information discovered during Build/Execute. |
| **Post-Learn** | After Learn phase completes. | Incorporate lessons into strategic understanding. Determine if another iteration is needed or if the run should close. |

In light governance, only Pre-Plan is mandatory. In ungoverned mode, no formal checkpoints are required.

### 5.2 Ad-Hoc Outer Loop Triggers

Beyond mandatory checkpoints, the Outer Loop is triggered when:

| Trigger | Source | Outer Loop Response |
|---|---|---|
| Builder escalation: scope is insufficient | Builder | Orchestrator evaluates whether a scope change is needed. |
| Verifier escalation: criteria appear flawed | Verifier | Orchestrator evaluates whether TSC/Binding Standard need revision. |
| Human Stakeholder provides new direction | Human Stakeholder | Orchestrator re-evaluates strategic alignment. |
| Council verdict recommends TSC changes | Council | Orchestrator processes as a scope change proposal. |
| Remediation loop hits 3rd failure | Verifier / Orchestrator | Mandatory Human Stakeholder escalation (Governance Standards Â§7.2). |
| External event invalidates assumptions | Any | Orchestrator re-evaluates the Target State's `context.assumptions`. |

### 5.3 Outer Loop Decision Flow

```
Outer Loop Checkpoint Triggered
        â”‚
        â–¼
Orchestrator evaluates:
  - Is the Target State still valid?
  - Are the TSC still correct?
  - Have constraints or priorities changed?
        â”‚
        â”œâ”€â”€ No changes needed
        â”‚       â”‚
        â”‚       â–¼
        â”‚   Inner Loop proceeds to next phase
        â”‚
        â”œâ”€â”€ Scope change needed
        â”‚       â”‚
        â”‚       â–¼
        â”‚   1. Record change in scope-changes.yml
        â”‚   2. Update TSC (new revision)
        â”‚   3. Update Binding Standard (new revision)
        â”‚   4. Update affected work items in .beads/
        â”‚   5. Inner Loop resumes at appropriate phase:
        â”‚      - If TSC changed: re-enter Plan (update backlog)
        â”‚      - If only Binding Standard details changed: resume at current phase
        â”‚
        â”œâ”€â”€ Governance escalation needed
        â”‚       â”‚
        â”‚       â–¼
        â”‚   1. Escalate governance mode (Â§6.3 of Governance Standards)
        â”‚   2. Create any newly required artifacts
        â”‚   3. Inner Loop resumes with additional gates active
        â”‚
        â””â”€â”€ Abort needed
                â”‚
                â–¼
            1. Human Stakeholder approves abort
            2. Record in scope-changes.yml
            3. Certification status = not_certified
            4. Run enters Learn phase for post-mortem
```

### 5.4 Scope Change Impact on Phases

When a scope change occurs mid-run, the impact on the Inner Loop depends on what changed:

| Change | Impact |
|---|---|
| **New TSC criterion added** | Re-enter Plan to create tasks covering the new criterion. Existing completed work is unaffected. |
| **TSC criterion modified** | If the criterion's tasks are not yet started: update tasks in Plan. If tasks are in progress or done: Orchestrator assesses whether re-verification is needed. Record decision. |
| **TSC criterion removed** | Associated tasks may be abandoned (`resolution: abandoned`). No new work needed. |
| **Binding Standard verification steps updated** | If verification hasn't started for the affected criteria: update is seamless. If verification is in progress: complete current verification, then re-verify with updated steps if needed. |
| **Target State fundamentally changed** | Re-enter Think to derive new TSC. This is a major event and likely requires Human Stakeholder involvement. |

---

## 6. Phase-Artifact Matrix

This matrix shows which artifacts are produced (P), consumed (C), or updated (U) in each phase:

| Artifact | Observe | Think | Plan | Build | Execute | Verify | Learn |
|---|---|---|---|---|---|---|---|
| `target-state.yml` | P (draft) | P (complete) | C | C | â€” | â€” | â€” |
| `tsc.yml` | â€” | P | C | C | â€” | C | U (statuses) |
| `binding-standard.yml` | â€” | P | C | C | â€” | C | â€” |
| `scope-changes.yml` | â€” | P (init) | C | â€” | â€” | â€” | C |
| `certification.yml` | â€” | â€” | â€” | â€” | â€” | â€” | P |
| Beads backlog items | â€” | â€” | P | C | C | C | U (compaction) |
| Deliverable artifacts | â€” | â€” | â€” | P | C | C | â€” |
| `events/directive-*.jsonl` | P | P | P | P | P | â€” | P |
| `events/verify-*.jsonl` | â€” | â€” | â€” | â€” | â€” | P | C |
| `events/council-*.jsonl` | â€” | P | â€” | â€” | â€” | â€” | C |
| Council outputs | â€” | P | â€” | â€” | â€” | â€” | C |
| Compaction snapshots | â€” | â€” | â€” | â€” | â€” | â€” | P |
| ADRs | â€” | â€” | â€” | â€” | â€” | â€” | P |

---

## 7. Phase State Tracking

### 7.1 Run-Level Phase

The Orchestrator tracks the overall run phase in the directive event log. The current run phase is determined by the most recent `phase_transition` event where `work_item_id` is `null` (indicating a run-level transition rather than a work-item-level one).

### 7.2 Work-Item-Level Phase

Individual work items traverse Build â†’ Execute â†’ Verify independently. The Orchestrator tracks each item's phase via:

- The Beads entity `status` field (maps to phases: `ready` â†’ pre-Build, `in_progress` â†’ Build/Execute, `in_review` â†’ Verify, `done` â†’ post-Verify).
- Phase transition events with the `work_item_id` populated.

### 7.3 Phase Mapping to Beads Status

| Phase | Beads Status | Notes |
|---|---|---|
| Observe | â€” | Run-level only; no work items yet. |
| Think | â€” | Run-level only; work items being defined. |
| Plan | `draft` â†’ `ready` | Items are created and validated against DoR. |
| Build | `in_progress` | Builder is actively working. |
| Execute | `in_progress` | Same status as Build (merged or sequential). |
| Verify | `in_review` | Verifier is evaluating. |
| Learn | `done` / `failed` | Terminal states recorded after verification. |

---

## 8. Event Taxonomy for Phase Operations

All phase-related events follow this base schema in `events/directive-<run-id>.jsonl`:

### 8.1 `phase_transition`

Logged when the Orchestrator advances a phase gate.

```jsonl
{
  "event_type": "phase_transition",
  "timestamp": "<ISO-8601>",
  "run_id": "<run-id>",
  "from_phase": "think",
  "to_phase": "plan",
  "work_item_id": null,
  "entry_criteria_met": true,
  "governance_mode": "full",
  "notes": "All Think exit criteria satisfied. Outer Loop checkpoint passed."
}
```

### 8.2 `outer_loop_checkpoint`

Logged when the Outer Loop is evaluated.

```jsonl
{
  "event_type": "outer_loop_checkpoint",
  "timestamp": "<ISO-8601>",
  "run_id": "<run-id>",
  "checkpoint_type": "pre_plan",
  "result": "aligned",
  "scope_change_triggered": false,
  "notes": "Target state and TSC confirmed as current."
}
```

### 8.3 `governance_mode_change`

Logged when governance mode escalates.

```jsonl
{
  "event_type": "governance_mode_change",
  "timestamp": "<ISO-8601>",
  "run_id": "<run-id>",
  "from_mode": "light",
  "to_mode": "full",
  "trigger": "Second verification failure on T003 â€” escalating for full governance rigor.",
  "notes": null
}
```

### 8.4 `role_transition`

Logged when the active role changes in single-session operation.

```jsonl
{
  "event_type": "role_transition",
  "timestamp": "<ISO-8601>",
  "run_id": "<run-id>",
  "from_role": "orchestrator",
  "to_role": "builder",
  "work_item_id": "T001",
  "notes": "Assigning T001 and transitioning to Builder role."
}
```

---

## 9. Worked Example: Full Governance Run

This example traces a governed run through all phases to demonstrate the model in practice.

**Scenario:** Bootstrap the EDIKT governance standards (the work described in Epic 0 of the work plan).

### Phase 1: Observe
- Orchestrator receives intent: "Make EDIKT runnable in Claude Code via runbooks and templates."
- Determines governance mode: **full** (foundational framework work with high impact).
- Executes `edikt:start` â†’ creates `runs/2025-06-15-edikt-bootstrap/`.
- Drafts `target-state.yml` with context, motivation, and constraints.
- Logs `phase_transition` event: `null â†’ observe`.

### Phase 2: Think
- Completes `target-state.yml` with outcomes (OC1â€“OC3) and risks (RK1â€“RK2).
- Extracts TSC (TSC001â€“TSC006) into `tsc.yml`.
- Derives Binding Standard with verification groups VG001â€“VG002 into `binding-standard.yml`.
- Initializes `scope-changes.yml` with empty changes list.
- Logs `phase_transition` event: `observe â†’ think`.

### Outer Loop Checkpoint: Pre-Plan
- Confirms target state is current. No scope changes needed. Result: **aligned**.

### Phase 3: Plan
- Decomposes into backlog: E001 â†’ S001â€“S003 â†’ T001â€“T010 â†’ ST001â€“ST005.
- Validates all tasks against DoR. All pass.
- Identifies dependency order. T001â€“T003 have no dependencies (can start immediately).
- Logs `phase_transition` event: `think â†’ plan`.

### Phase 4+5: Build + Execute (per task, iterating)
- Orchestrator assigns T001 to Builder. Role transition logged.
- Builder produces `governance/standards/dor.md`. Self-tests. Signals completion.
- Orchestrator updates T001 status to `in_review`.
- (Repeat for each task in dependency order.)

### Outer Loop Checkpoint: Pre-Verify
- Before verifying T001, confirms TSC001 is still current. Result: **aligned**.

### Phase 6: Verify (per task)
- Verifier receives T001 verification request. Role transition logged.
- Executes verifier recipe for AC1â€“AC4. All pass.
- Logs `verify_result` events. Notifies Orchestrator.
- T001 status â†’ `done`.
- (Repeat for each task.)

### Phase 7: Learn
- All tasks complete. Reviews the run.
- Discovers compaction protocol needs its own TSC (not originally covered).
- Triggers scope change: SC001 adds TSC007. TSC rev 2, Binding Standard rev 2.
- Creates T010 for the new criterion. Re-enters Plan briefly, then Build â†’ Verify.
- After T010 passes, all TSC criteria are satisfied.
- Executes compaction for completed tasks.
- Triggers `edikt:certify`. Certification status: `certified_with_exceptions` (TSC006 deferred).
- Logs final `phase_transition` event: `verify â†’ learn`.

---

## 10. Relationship to Other Documents

| Document | Relationship |
|---|---|
| **Repo Scaffold Spec (Doc 1)** | Defines where phase artifacts are stored (`runs/`, `events/`, `.beads/`). |
| **AGENTS.md (Doc 2)** | Defines which roles operate in each phase. Phase transitions trigger role transitions per the handoff protocol. |
| **Governance Standards (Doc 3)** | DoR gates the Plan â†’ Build transition. DoD gates Build â†’ Verify â†’ Done. Verifier Rubric governs the Verify phase. Remediation Protocol governs Verify â†’ Build loops. Governance escalation criteria inform the Outer Loop. |
| **Beads v0 Schema (Doc 4)** | Work items track phase progress via `status`. Plan phase produces backlog items. Learn phase compacts them. |
| **Artifact Schema Catalog (Doc 5)** | Defines the schemas for all artifacts produced during Think (`target-state.yml`, `tsc.yml`, `binding-standard.yml`, `scope-changes.yml`) and Learn (`certification.yml`). |
| **Council Module Spec (Doc 7)** | Councils are invoked during Think (and potentially other phases). Council outputs feed the Outer Loop. |
| **Command Catalog (Doc 8)** | Commands map to phases: `edikt:start` â†’ Observe, `edikt:tsc` â†’ Think, `edikt:bind` â†’ Think, `edikt:plan` â†’ Plan, `edikt:verify` â†’ Verify, `edikt:certify` â†’ Learn, `edikt:learn` â†’ Learn. |
| **Observability Spec (Doc 9)** | Phase transition events and Outer Loop checkpoint events are part of the observability event model. |

---

## 11. Validation Checklist

This document satisfies its acceptance criteria if:

- [ ] Phase definitions exist for all seven inner-loop phases: Observe, Think, Plan, Build, Execute, Verify, Learn
- [ ] The Outer Loop is defined with explicit checkpoints, triggers, and decision flow
- [ ] Every phase has binary entry criteria (testable as pass/fail, no judgment calls)
- [ ] Every phase has binary exit criteria (testable as pass/fail, no judgment calls)
- [ ] Artifacts produced and consumed at each phase are specified
- [ ] Phase transition rules are defined, including permitted backward transitions and prohibited skips
- [ ] The relationship between governance modes and mandatory phases is explicit (Â§4.2)
- [ ] The dual-loop interaction model defines when and how the Outer Loop interrupts the Inner Loop (Â§5)
- [ ] An Orchestrator agent can determine the current phase and what is required to advance using only this document and the referenced standards
