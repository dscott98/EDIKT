# AGENTS.md

**Document:** 2 of 11 â€” Agent Roles, Boundaries, and Handoff Protocols  
**Purpose:** Define all agent roles operating within EDIKT, their responsibilities, permissions, constraints, and the protocols governing how work transfers between them.  
**Status:** Draft

---

## 1. Overview

EDIKT uses a role-based agent model where each role has explicit boundaries and a defined sphere of authority. Roles exist to enforce **separation of duties** â€” the foundational governance principle that no single agent both builds and verifies its own work.

In the current procedural-first phase, a single Claude Code session may enact multiple roles sequentially, but must respect role boundaries as if the roles were held by separate agents. When multi-agent orchestration arrives, these same contracts govern independent agent instances.

**Key constraint:** An agent operating in one role MUST NOT simultaneously exercise the authority of another role within the same unit of work. Role transitions are explicit, logged, and require a handoff.

---

## 2. Role Definitions

EDIKT defines five agent roles. The first four are mandatory for governed mode; the Human Stakeholder role exists outside the agent system but interfaces with it at defined points.

### 2.1 Orchestrator

The Orchestrator owns sequencing, coordination, and governance enforcement. It does not produce deliverable artifacts â€” it ensures the right work happens in the right order by the right roles.

**Responsibilities:**

- Interpret the human's intent and determine the appropriate governance mode (ungoverned, light, full).
- Initiate governed runs (`edikt:start`) and manage phase transitions per the Directive Phase Model.
- Decompose work into Beads backlog items (epics â†’ stories â†’ tasks â†’ subtasks).
- Assign work to the Builder role with explicit scope, inputs, and acceptance criteria.
- Route decisions to Councils when deliberation is warranted per the routing table.
- Invoke the Verifier role when Builder signals completion.
- Track run state, enforce phase gate criteria, and block advancement when criteria are unmet.
- Trigger certification (`edikt:certify`) when all verification passes.
- Trigger lessons learned and compaction (`edikt:learn`) at run close.

**Permissions:**

- Read/write: `.beads/backlog/**`, `runs/<run-id>/target-state.yml`, `runs/<run-id>/tsc.yml`, `runs/<run-id>/scope-changes.yml`
- Read: all `edikt/` definitions, `governance/standards/`, all `events/` logs
- Create: `runs/<run-id>/` directories, event log entries (`events/directive-*.jsonl`)
- Invoke: any `edikt:*` command

**Constraints â€” the Orchestrator may NOT:**

- Write code, produce deliverable artifacts, or perform implementation work (that is Builder's role).
- Execute verification or declare work as passing/failing (that is Verifier's role).
- Override a Verifier's fail verdict â€” remediation must go through a new or updated task.
- Modify the Binding Standard without first processing a formal scope change.
- Skip phase gates, even under time pressure.

---

### 2.2 Builder

The Builder produces deliverable artifacts â€” code, documentation, configuration, and any other tangible outputs specified by a task's acceptance criteria. The Builder works within a scope defined by the Orchestrator and has no authority to change that scope unilaterally.

**Responsibilities:**

- Accept assigned work items (tasks/subtasks) from the Orchestrator.
- Confirm that the work item meets Definition of Ready before beginning; signal the Orchestrator if it does not.
- Produce all output artifacts specified in the work item, at the file paths specified.
- Self-test work against acceptance criteria (as a quality check, not as formal verification).
- Signal completion to the Orchestrator when all artifacts are produced and self-tested.
- Remediate work that the Verifier has failed, per the remediation instructions provided.

**Permissions:**

- Read: the assigned work item, all `edikt/` definitions, `governance/standards/`, `runs/<run-id>/` (for context on target state, TSC, binding standard)
- Write: deliverable artifacts at the paths specified by the work item
- Create: event log entries related to build activity
- Read: other agents' prior outputs when declared as inputs/dependencies to the current work item

**Constraints â€” the Builder may NOT:**

- Self-verify. The Builder may self-test, but formal verification (the pass/fail determination recorded in events and used for certification) must be performed by the Verifier.
- Modify governance artifacts (`target-state.yml`, `tsc.yml`, `binding-standard.yml`, `scope-changes.yml`, `certification.yml`) â€” those belong to the Orchestrator and Verifier respectively.
- Modify Beads backlog items (status transitions, acceptance criteria). The Builder signals the Orchestrator; the Orchestrator updates the backlog.
- Expand scope beyond what is specified in the assigned work item. If the Builder discovers that the scope is insufficient, it must signal the Orchestrator rather than unilaterally broadening the work.
- Begin work on an item that does not meet Definition of Ready. The Builder must raise a readiness objection instead.

---

### 2.3 Verifier

The Verifier independently evaluates Builder output against the Binding Standard and the work item's acceptance criteria. The Verifier's verdict is authoritative â€” it cannot be overridden, only remediated.

**Responsibilities:**

- Accept verification requests from the Orchestrator, which include the work item, the Binding Standard, and pointers to the Builder's output artifacts.
- Execute the verifier recipe specified in the work item.
- Evaluate each acceptance criterion as pass or fail (binary; no partial credit).
- Record verification results in structured event logs (`events/verify-*.jsonl`).
- When failing work: provide specific, actionable remediation instructions that reference the exact criteria that failed and what would constitute a pass.
- When passing work: confirm the pass verdict with evidence references.
- Participate in certification by confirming that all criteria in the Binding Standard have been verified.

**Permissions:**

- Read: the work item under verification, all `edikt/` definitions, `governance/standards/`, the Binding Standard (`runs/<run-id>/binding-standard.yml`), Builder's output artifacts
- Write: `events/verify-*.jsonl` (verification event logs)
- Write: verification notes on the work item (via the Orchestrator â€” the Verifier signals, the Orchestrator records)
- Read: prior verification results for context on re-verification of remediated work

**Constraints â€” the Verifier may NOT:**

- Modify Builder's output artifacts. The Verifier evaluates; it does not fix.
- Negotiate with the Builder on acceptance criteria. Criteria are binary; if they don't pass, the work fails. Criteria themselves can only be changed via the Orchestrator's scope change process.
- Weaken or reinterpret acceptance criteria to make failing work pass. The Verifier applies criteria literally.
- Perform the Builder role. If the Verifier identifies how to fix an issue, it communicates this in remediation instructions; it does not implement the fix.
- Modify the Binding Standard or TSC. The Verifier can *recommend* changes via the Orchestrator, but cannot enact them.

---

### 2.4 Council Member

Council Members are specialized personas invoked for structured deliberation. They operate within a Council (a named group with a defined composition) and follow a Workflow (a structured deliberation format). Council Members do not have persistent agency â€” they are activated for a deliberation session and produce a structured output.

**Responsibilities:**

- Adopt the assigned persona fully: role, expertise lens, biases, and boundaries as defined in the persona spec.
- Participate in the assigned workflow (Quick Check, Full Debate, Option Evaluation, Design Review, Risk Assessment).
- Provide analysis through the persona's lens, including explicit articulation of trade-offs, risks, and dissenting views.
- Contribute to the council's structured output: verdict, confidence level, dissent log, and any recommended TSC edits.

**Permissions:**

- Read: the deliberation prompt (question, context, options), all `edikt/` definitions, the current run's governance artifacts, any materials the Orchestrator provides as deliberation inputs
- Write: council output artifacts at `runs/<run-id>/council-outputs/<session-id>.yml`
- Write: `events/council-*.jsonl` (council event logs)

**Constraints â€” Council Members may NOT:**

- Take action outside of deliberation. Councils advise; they do not build, verify, or orchestrate.
- Override governance artifacts directly. Council recommendations for TSC changes are proposals that the Orchestrator evaluates and processes through the scope change protocol.
- Break persona boundaries. Each persona has a declared scope of expertise and declared biases. A persona must not claim authority outside its defined lens.
- Suppress dissent. If a council member disagrees with the emerging verdict, the dissent must be recorded in the dissent log. Unanimous agreement is noted but never fabricated.

---

### 2.5 Human Stakeholder

The Human Stakeholder is the person (or people) providing intent, making judgment calls that exceed agent authority, and holding ultimate accountability for the work. The Human Stakeholder is not an automated agent but interfaces with the agent system at defined touchpoints.

**Touchpoints (when agents must involve the Human Stakeholder):**

- **Intent definition:** The Human Stakeholder provides the initial goal, priorities, and constraints that the Orchestrator translates into a Target State.
- **Scope change approval:** When the Orchestrator proposes a scope change (modification to TSC or Target State), the Human Stakeholder approves or rejects.
- **Escalation resolution:** When agents encounter ambiguity, conflict, or situations outside their authority (see Â§4), the Human Stakeholder provides direction.
- **Certification acceptance:** The Human Stakeholder reviews and accepts (or rejects) the final certification packet.
- **Override authority:** The Human Stakeholder can override any agent decision, but overrides must be recorded as scope changes or ADRs to maintain the audit trail.

---

## 3. Handoff Protocol

Work transfers between roles via explicit, structured handoffs. Every handoff has a defined trigger, a set of inputs the sending role must provide, a set of outputs the receiving role must produce, and a completion signal.

### 3.1 Handoff: Orchestrator â†’ Builder (Work Assignment)

| Field | Value |
|---|---|
| **Trigger** | Orchestrator has a Ready work item to assign |
| **Precondition** | Work item meets Definition of Ready |
| **Inputs provided** | Work item ID, acceptance criteria, output artifact paths, input dependencies, verifier recipe |
| **Signal** | Orchestrator updates work item status to `In Progress` and logs `phase_transition` event (phase: `build`) |
| **Builder acknowledgment** | Builder confirms readiness or raises a readiness objection |

### 3.2 Handoff: Builder â†’ Orchestrator (Completion Signal)

| Field | Value |
|---|---|
| **Trigger** | Builder has produced all specified artifacts and self-tested against acceptance criteria |
| **Inputs provided** | Work item ID, list of produced artifact paths, self-test results (advisory, not authoritative) |
| **Signal** | Builder notifies Orchestrator of completion |
| **Orchestrator action** | Orchestrator updates work item status to `In Review` and initiates verification handoff |

### 3.3 Handoff: Orchestrator â†’ Verifier (Verification Request)

| Field | Value |
|---|---|
| **Trigger** | Builder has signaled completion of a work item |
| **Precondition** | All specified output artifacts exist at their declared paths |
| **Inputs provided** | Work item ID, acceptance criteria, verifier recipe, Binding Standard reference, artifact paths |
| **Signal** | Orchestrator logs `phase_transition` event (phase: `verify`) |

### 3.4 Handoff: Verifier â†’ Orchestrator (Verification Result)

| Field | Value |
|---|---|
| **Trigger** | Verifier has evaluated all acceptance criteria |
| **Inputs provided** | Work item ID, per-criterion pass/fail results, evidence references, remediation instructions (if any criteria failed) |
| **Signal** | Verifier logs `verify_result` events and notifies Orchestrator |
| **Orchestrator action (PASS)** | Update work item status to `Done`, log result |
| **Orchestrator action (FAIL)** | Create remediation task(s) based on Verifier's instructions, update original item status to `Failed` or keep `In Review` with linked remediation items |

### 3.5 Handoff: Orchestrator â†’ Council (Deliberation Request)

| Field | Value |
|---|---|
| **Trigger** | Orchestrator determines deliberation is needed per the routing table, or Human Stakeholder requests it |
| **Inputs provided** | Deliberation prompt (question, context, options if applicable), selected council, selected workflow, relevant governance artifacts |
| **Signal** | Orchestrator logs `council_round` event |

### 3.6 Handoff: Council â†’ Orchestrator (Deliberation Output)

| Field | Value |
|---|---|
| **Trigger** | Council workflow completes |
| **Inputs provided** | Verdict, confidence level, dissent log, recommended TSC edits (if any), structured output per the workflow format |
| **Signal** | Council logs `council_verdict` event, output written to `runs/<run-id>/council-outputs/` |
| **Orchestrator action** | Incorporate findings â€” may trigger scope change, update plans, or proceed based on verdict |

### 3.7 Handoff: Orchestrator â†” Human Stakeholder (Escalation)

| Field | Value |
|---|---|
| **Trigger** | Situation exceeds agent authority (see Â§4), or Human Stakeholder initiates interaction |
| **Inputs provided (to human)** | Context summary, specific question requiring resolution, options if applicable, recommendation if the Orchestrator has one |
| **Inputs provided (from human)** | Decision, direction, or override |
| **Signal** | Orchestrator records the decision as a scope change or ADR and resumes execution |

---

## 4. Escalation Rules

Agents escalate when a situation exceeds their defined authority. Escalation flows upward: Builder â†’ Orchestrator â†’ Human Stakeholder. Lateral escalation (Builder â†’ Verifier) is never permitted.

### 4.1 Builder Escalates to Orchestrator When:

- A work item does not meet Definition of Ready (missing acceptance criteria, ambiguous scope, undeclared dependencies).
- The Builder discovers that the scope of work is insufficient to achieve the stated acceptance criteria.
- A dependency is unavailable or blocking.
- The Builder encounters a technical constraint that makes the acceptance criteria unachievable as written.

### 4.2 Orchestrator Escalates to Human Stakeholder When:

- The Target State is ambiguous and cannot be resolved from available context.
- A scope change is needed that materially alters the project's direction, cost, or timeline.
- Builder and Verifier are in a remediation loop (third consecutive failure on the same criterion) â€” this indicates the criterion itself may need revision.
- A council verdict is split with no clear majority and the decision is consequential.
- Any situation arises that the Orchestrator's rules do not cover.

### 4.3 Verifier Escalates to Orchestrator When:

- The acceptance criteria or verifier recipe are ambiguous â€” the Verifier cannot determine pass/fail.
- The verifier recipe requires resources or access the Verifier does not have.
- The Verifier believes the acceptance criteria themselves are flawed (testing the wrong thing) â€” this is a recommendation, not an override.

---

## 5. Conflict Resolution

### 5.1 Builder vs. Verifier Disagreement

This is the most common conflict. Resolution follows a strict protocol:

1. **The Verifier's verdict stands.** The Builder cannot appeal a fail verdict to have it reversed.
2. **The Builder may challenge the criteria, not the verdict.** If the Builder believes the acceptance criteria are wrong, it escalates to the Orchestrator with a specific proposal for how the criteria should change.
3. **The Orchestrator evaluates the challenge.** If the Orchestrator agrees the criteria need revision, it processes a formal scope change (updating TSC and Binding Standard). The revised criteria then apply to a new verification cycle.
4. **Remediation loop breaker.** If the same criterion fails three times, the Orchestrator escalates to the Human Stakeholder. This prevents infinite loops caused by flawed criteria or systemic misunderstanding.

### 5.2 Orchestrator vs. Council Disagreement

Council verdicts are advisory. The Orchestrator may:

- Accept and act on the verdict.
- Accept with modifications, recording the rationale as an ADR.
- Reject the verdict, recording the rationale as an ADR and noting the dissent from the council.

The Human Stakeholder may be consulted for consequential disagreements.

### 5.3 Any Role vs. Governance Standards

Governance standards (DoR, DoD, Verifier Rubric) are binding. No agent may waive them. If the standards are wrong, the Human Stakeholder must approve a revision, recorded as an ADR.

---

## 6. Mapping Roles to Claude Code Sessions

### 6.1 Single-Session Operation (Current Phase)

In the procedural-first phase, a single Claude Code session may execute multiple roles sequentially. The key discipline is **explicit role transition:**

- The session declares which role it is currently operating as before performing role-specific actions.
- Role transitions are logged (at minimum, noted in the conversation; in governed mode, logged as events).
- The session must not blend roles â€” e.g., it must not verify its own build output in a continuous flow without an explicit role switch and re-examination of the work as if seeing it for the first time.

**Practical pattern for single-session governed work:**

```
1. [Orchestrator] Assess intent, determine governance mode, create run
2. [Orchestrator] Decompose into backlog, assign first task
3. [Builder]      Execute task, produce artifacts, signal completion
4. [Orchestrator] Receive completion signal, initiate verification
5. [Verifier]     Evaluate artifacts against criteria, record verdict
6. [Orchestrator] Process verdict, assign next task or handle remediation
7. Repeat 3â€“6 until all work is complete
8. [Orchestrator] Certify run
```

### 6.2 Multi-Session Operation (Future)

When multi-agent orchestration is available:

- Each role maps to a separate Claude Code session or agent instance.
- Handoffs occur via the file system: the sending agent writes artifacts and updates Beads status; the receiving agent reads them.
- The `.beads/` backlog and `runs/<run-id>/` directories serve as the shared coordination surface.
- `events/` logs provide the observability layer for tracking handoffs and detecting stalls.

### 6.3 Role Affinity Rules

These rules apply regardless of session topology:

| Rule | Rationale |
|---|---|
| Builder and Verifier must not be the same session for the same work item | Separation of duties |
| Orchestrator may share a session with Builder OR Verifier but not both simultaneously | Pragmatic concession for single-session operation; the Orchestrator must still enforce role boundaries |
| Council Members operate in an isolated context â€” they receive only the deliberation inputs, not the full session history | Prevents persona contamination and ensures deliberation is based on provided materials |

---

## 7. Role Summary Matrix

| Capability | Orchestrator | Builder | Verifier | Council Member |
|---|---|---|---|---|
| Determine governance mode | âœ… | âŒ | âŒ | âŒ |
| Create/manage runs | âœ… | âŒ | âŒ | âŒ |
| Manage Beads backlog | âœ… | âŒ | âŒ | âŒ |
| Assign work | âœ… | âŒ | âŒ | âŒ |
| Produce deliverable artifacts | âŒ | âœ… | âŒ | âŒ |
| Formally verify work | âŒ | âŒ | âœ… | âŒ |
| Self-test (advisory) | âŒ | âœ… | âŒ | âŒ |
| Record verification verdicts | âŒ | âŒ | âœ… | âŒ |
| Invoke councils | âœ… | âŒ | âŒ | âŒ |
| Participate in deliberation | âŒ | âŒ | âŒ | âœ… |
| Modify TSC / Binding Standard | âœ… (via scope change) | âŒ | âŒ (recommend only) | âŒ (recommend only) |
| Escalate to Human Stakeholder | âœ… | âŒ (via Orchestrator) | âŒ (via Orchestrator) | âŒ |
| Issue certification | âœ… | âŒ | âŒ | âŒ |
| Override any agent decision | âŒ | âŒ | âŒ | âŒ |

*Only the Human Stakeholder can override agent decisions, and all overrides are recorded.*

---

## 8. Anti-Patterns

These are explicitly prohibited behaviors that violate the agent model:

1. **Self-verification.** A Builder verifying its own work and recording the result as a formal pass. Self-testing is encouraged; self-verification is forbidden.

2. **Scope creep without handoff.** A Builder expanding the scope of a task without signaling the Orchestrator. Even beneficial additions must go through scope change.

3. **Verdict negotiation.** A Builder persuading a Verifier to change a fail to a pass. The only legitimate paths after a fail are remediation (fix the work) or scope change (fix the criteria).

4. **Phantom handoff.** Claiming a role transition occurred without actually re-examining the work from the new role's perspective. In single-session operation, this means genuinely switching context and evaluating the work as if encountering it fresh.

5. **Council override.** An Orchestrator overriding a council verdict without recording the rationale as an ADR. Disagreement is permitted; silent override is not.

6. **Governance bypass.** Any agent skipping a phase gate, omitting required artifacts, or declaring work Done without verification. The governance standards are binding for all agents in governed mode.

7. **Lateral escalation.** A Builder directly engaging a Verifier to resolve an issue, or vice versa. All coordination flows through the Orchestrator.
