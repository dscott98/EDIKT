# EDIKT Work Plan (Procedural-First, Orchestration-Ready)

**Project:** EDIKT â€” Enforced Deterministic Inspection & Knowledge Tracking  
**Objective:** Build a general-purpose, governed AI framework (Claude Codeâ€“centered) that adds **governance**, **deliberation**, and **memory** to complex workâ€”without forcing heavyweight process on simple tasks.

---

## 1. Core Thesis

The most critical activity in execution is the systematic transition from **Current State** to **Target State**.

**Deterministic Certainty** is the standard in governed mode: define â€œdoneâ€ *before* building, express it as **binary-testable Target State Criteria (TSC)**, and do not declare completion until all criteria pass verification.

---

## 2. Modes and Escalation

EDIKT operates in two primary modes:

### 2.1 Ungoverned Mode (Default)
- Normal assistant behavior, memory-aware
- No councils invoked by default
- Minimal structure; low friction

### 2.2 Governed Mode (Directive Active)
- Formal phase gates and artifacts
- TSC becomes the **Binding Standard** for verification
- Councils may be invoked for structured deliberation
- Audit trail required

### 2.3 Light Governance (Subset of Full Governance)
Light governance is a **strict subset** of full governance:
- Uses the **same artifact formats and structures**
- Requires fewer artifacts (reduced minimum set)
- Escalation is additive: you **only add missing artifacts**, never translate or reformat

---

## 3. Execution Posture (Claude Code)

### 3.1 Procedural-First (Manual)
Early execution is intentionally manual:
- Runbooks + templates + checklists are the primary â€œinterfaceâ€
- Operational slowdowns are acceptable to reduce rework and stabilize the model

### 3.2 Orchestration-Ready (Future)
Even while manual, we define:
- **Commands/skills/agents** as standardized specs now
- So later orchestration (CLI/TUI/automation) can execute the same contracts without redesign

---

## 4. System Layers (Architecture)

### Layer 1: Directive (Governance Engine)
Domain-agnostic governance:
- Extract/define Target State
- Distill to **TSC** (discrete, granular, binary-testable)
- Produce **Binding Standard**
- Verify outputs against Binding Standard
- Iterate only via explicit scope change

Execution model: **Dual Loop**
- Outer Loop: strategic alignment (stakeholders, constraints, domain requirements)
- Inner Loop: Observe â†’ Think â†’ Plan â†’ Build â†’ Execute â†’ Verify â†’ Learn

### Layer 2: Deliberation Councils
Pluggable, modular multi-perspective analysis:
- Personas with decision lenses, boundaries, tension pairs
- Structured workflows (debate formats, option scoring matrices)
- Output includes verdict, dissent log, and recommended TSC edits (if needed)

### Layer 3: Memory (Beads)
Git-backed persistent state:
- Cross-session continuity
- Cross-agent coordination (once multi-agent is introduced)
- Compaction to prevent context bloat

**Note:** Beads is not implemented yet. We begin with a **Beads v0 file contract** so the system is usable immediately and tooling can arrive later.

### Layer 4: Observability (Langfuse)
Tracing and analytics for refinement:
- Cost and tool-call patterns
- Quality trends (rework/fail rates)
- Governance and deliberation efficiency

**Current constraint:** Langfuse is self-hosted behind Cloudflare Access with service-token auth.

---

## 5. Canonical Repository Structure (Scaffold)

Recommended (portable, repo-native) layout:

- `edikt/`
  - `directive/` (phase model, templates, schemas)
  - `deliberation/`
    - `councils/<council_name>/` (personas + rules)
    - `workflows/` (debate formats, scoring matrices, routing tables)
  - `skills/` (domain modules + governance hooks)
  - `memory/` (Beads contract, compaction protocol)
  - `observability/` (Langfuse tagging + event taxonomy)
- `.beads/`
  - `backlog/` (epics/stories/tasks/subtasks as files)
  - `templates/`
- `governance/`
  - `standards/` (DoR/DoD, verifier rubric)
  - `decisions/` (ADR records)
  - `certifications/` (certified run packets)
- `runbooks/`
- `commands/` (Claude Code command specs; no codeâ€”definitions only)
- `events/` (JSONL audit logs by run)

---

## 6. Artifact Standards (Formats and Purpose)

### 6.1 Canonical â€œStateâ€ Artifacts (Editable)
**Format:** YAML  
**Why:** human-friendly + automation-friendly later

Directive artifacts (minimum set):
- `TARGET_STATE.yml`
- `TSC.yml` (Target State Criteria list)
- `BINDING_STANDARD.yml` (verifier checklist derived from TSC)
- `SCOPE_CHANGES.yml` (explicit changes to TSC/target state)
- `CERTIFICATION.yml` (final status + evidence pointers)

### 6.2 Append-Only Audit Logs
**Format:** JSONL  
**Why:** append-only, ingestable, analytic-friendly

Examples:
- `events/directive_<run_id>.jsonl`
- `events/council_<run_id>.jsonl`
- `events/verify_<run_id>.jsonl`

### 6.3 Human Narrative / Operating Docs
**Format:** Markdown  
Examples:
- Runbooks
- Council summaries
- ADRs
- Certification packet README

---

## 7. Beads v0 File Contract (Pre-Implementation)

### 7.1 Entities
- Epic
- Story
- Task
- Subtask

### 7.2 Lifecycle (Required)
Draft â†’ Ready â†’ In Progress â†’ In Review â†’ Done / Failed / Blocked

### 7.3 Required Fields (Each Item Must Include)
- Purpose
- Inputs / dependencies
- Output artifacts (explicit file paths)
- Acceptance Criteria (binary statements)
- Verifier recipe (how to test pass/fail)
- Links to decisions/certifications/events (where applicable)

**Principle:** A â€œReadyâ€ item must be executable without clarifying questions.

---

## 8. Command Catalog (Claude Code â€œFuture Hooksâ€)

These are standardized command definitions (not code). They can be executed manually now and orchestrated later.

Minimum v0 commands to define:
- `edikt:start` â€” initialize a governed run (folders + Target State draft)
- `edikt:tsc` â€” extract/refine TSC into binary criteria
- `edikt:bind` â€” derive Binding Standard from TSC
- `edikt:plan` â€” produce plan + populate `.beads/` backlog items
- `edikt:council` â€” run a council workflow, record outputs and dissent
- `edikt:verify` â€” execute verification against Binding Standard
- `edikt:certify` â€” generate certification packet
- `edikt:learn` â€” lessons learned + compaction updates

Each command spec must define:
- intent
- required inputs
- produced artifacts
- failure modes / stop conditions

---

## 9. Governance Standards

### 9.1 Definition of Ready (DoR)
A backlog item is **Ready** iff:
- scope is bounded
- AC are binary-testable
- verifier recipe is explicit
- dependencies are declared
- output artifacts are specified

### 9.2 Definition of Done (DoD)
A backlog item is **Done** iff:
- artifacts exist at the specified paths
- verifier has independently executed the verifier recipe
- result is recorded (pass/fail) in verification events and/or review notes

### 9.3 Separation of Duties
- Builder cannot self-verify.
- Verifier can fail work without negotiation; remediation creates new/updated tasks.

---

## 10. Observability v1 (Langfuse-Ready Taxonomy)

### 10.1 Trace Tags (Conceptual)
- `mode`: ungoverned | light | full
- `phase`: observe | think | plan | build | execute | verify | learn
- `council`: <name> (if applicable)
- `workflow`: quick_check | full_debate | option_eval | design_review | risk_assessment | post_incident
- `run_id`: unique identifier per governed run

### 10.2 Event Types (Maps to JSONL Logs)
- phase_transition
- tsc_created / tsc_changed
- scope_change
- council_round / council_verdict
- verify_result (criterion-level pass/fail)
- certification_issued

### 10.3 Redaction / Never-Log Policy (Required)
- Never store tokens, credentials, secrets, service-token headers
- Avoid raw sensitive documents in traces; store references + hashes where needed
- Ensure Cloudflare Access tokens remain outside artifacts and logs

---

## 11. Delivery Plan (Epics and Acceptance)

### Epic 0 â€” Operational Substrate
**Goal:** Make EDIKT runnable in Claude Code via runbooks/templates.

Deliverables:
- `AGENTS.md` (roles + boundaries + handoffs)
- `governance/standards/` (DoR/DoD + verifier rubric)
- Repo scaffolding + artifact templates

DoD:
- A governed run can be executed manually without inventing structure.

---

### Epic 1 â€” Directive v1 (Governance Artifacts + Phase Gates)
**Goal:** Make governed mode real as a file-backed state machine.

Deliverables:
- Directive phase definitions with entry/exit criteria
- TSC standard and measurability rules
- Binding Standard derivation rules
- Certification packet spec and completeness checklist

DoD:
- A complete certification packet can be produced and independently audited.

---

### Epic 2 â€” Councils v1 (In-Repo Modular Deliberation)
**Goal:** Councils are pluggable via consistent module interface.

Deliverables:
- Council module spec (persona format, tensions, boundaries)
- Workflow library v1:
  - Quick Check
  - Full Debate
  - Option Evaluation (weighted matrix)
  - Design Review
  - Risk Assessment
- Routing rules (council/workflow selection)

DoD:
- A sample decision can run through at least two workflows and produce structured outputs + verdict.

---

### Epic 3 â€” Beads v0 (File Backlog System)
**Goal:** Task graph exists before any tooling.

Deliverables:
- File schemas for epic/story/task/subtask
- Lifecycle rules and Ready/Review gates
- Compaction protocol for project memory snapshot

DoD:
- Backlog can be created, executed, verified, and resumed after time away with minimal context loss.

---

### Epic 4 â€” Observability v1 (Schema + Policy)
**Goal:** Define telemetry and policies to guide future instrumentation.

Deliverables:
- Trace taxonomy and tag set
- Event model (JSONL schema guidance)
- Redaction/never-log policy aligned with Cloudflare Access usage

DoD:
- A governed run can be reconstructed from event logs + artifacts (even before automation).

---

### Epic 5 â€” Golden Path Validations
**Goal:** Prove the system end-to-end before automating.

Runbooks to produce:
1. Ungoverned â†’ Light governance escalation
2. Full governance + council option evaluation
3. Verification â†’ certification packet issuance
4. Scope change with explicit TSC evolution
5. Post-mortem â†’ lessons â†’ compaction

DoD:
- A third party can follow runbooks and reproduce a certified outcome with consistent artifacts.

---

## 12. Out of Scope (For This Phase)
- Fully automated orchestration (CLI/TUI) beyond command specs
- Multi-agent parallel execution automation (can be added once Beads tooling exists)
- External council â€œregistryâ€/packaging (in-repo councils only for now)

---

## 13. Immediate Next Work Product
Convert this plan into a `.beads/backlog/` starter backlog:
- epics â†’ stories â†’ tasks â†’ subtasks
- each with binary acceptance criteria + verifier recipes
- using the artifact standards above

**Guiding rule:** stabilize governance contracts and artifact schemas before building automation.
