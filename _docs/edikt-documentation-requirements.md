# EDIKT Documentation Requirements

**Purpose:** Define the scope, content requirements, dependencies, and acceptance criteria for each of the 11 documentation deliverables needed before implementation begins.

**Guiding Principle:** Each document must be complete enough that Claude Code agents can execute against it without clarifying questions â€” the same standard EDIKT applies to its own backlog items.

---

## Document Inventory

| # | Document | Format | Depends On |
|---|----------|--------|------------|
| 1 | Repo Scaffold Spec | Markdown | â€” |
| 2 | AGENTS.md | Markdown | â€” |
| 3 | Governance Standards | Markdown | â€” |
| 4 | Beads v0 Schema | Markdown + JSONL examples | 1 |
| 5 | Artifact Schema Catalog | Markdown + YAML examples | 1 |
| 6 | Directive Phase Model | Markdown | 3, 5 |
| 7 | Council Module Spec | Markdown | 2, 5, 6 |
| 8 | Command Catalog | Markdown | 1â€“7 |
| 9 | Observability Spec | Markdown + JSONL examples | 5, 6, 8 |
| 10 | Golden Path Runbooks | Markdown | 1â€“9 |
| 11 | Full Beads Backlog | JSONL | 1â€“10 |

---

## Document Requirements

### 1. Repo Scaffold Spec

**Purpose:** Define the canonical directory structure and file conventions for any EDIKT-governed repository.

**Must Include:**
- Complete directory tree with descriptions of each directory's purpose
- File naming conventions (e.g., casing, separators, extensions)
- Which directories are created at init vs. created on demand
- Gitignore guidance (what gets committed vs. excluded)
- Relationship between scaffold directories and EDIKT system layers (Directive, Deliberation, Memory, Observability)

**Acceptance Criteria:**
- A developer can run `edikt:start` and produce the exact directory structure described
- No ambiguity about where any EDIKT artifact belongs

---

### 2. AGENTS.md

**Purpose:** Define all agent roles, their boundaries, capabilities, and handoff protocols.

**Must Include:**
- Agent role definitions (at minimum: Orchestrator, Builder, Verifier, Council Member)
- Per-role: responsibilities, permissions, constraints, what they may NOT do
- Handoff protocol: how work transfers between roles (inputs, outputs, signals)
- Escalation rules: when and how agents escalate to humans or other agents
- Conflict resolution: what happens when agents disagree (especially Builder vs. Verifier)
- How roles map to Claude Code sessions/instances

**Acceptance Criteria:**
- Any agent can determine from this document alone what it should and should not do
- Handoff sequences are unambiguous â€” no gaps where work could stall without a clear owner

---

### 3. Governance Standards

**Purpose:** Define the quality gates and rules that govern all EDIKT work.

**Must Include:**
- Definition of Ready (DoR) â€” conditions a backlog item must meet before work begins
- Definition of Done (DoD) â€” conditions that must be met to close a backlog item
- Verifier rubric â€” how verification is performed, what constitutes pass/fail
- Separation of duties rules â€” who can do what, prohibited combinations
- Governance escalation â€” criteria for ungoverned â†’ light â†’ full governance
- Remediation protocol â€” what happens when verification fails

**Acceptance Criteria:**
- Given any backlog item, an agent can unambiguously determine if it is Ready, and later if it is Done
- A Verifier agent can execute verification using only this document and the Binding Standard

---

### 4. Beads v0 Schema

**Purpose:** Define the flat-file work item format that tracks all EDIKT work.

**Must Include:**
- JSONL record schema for each entity type (Epic, Story, Task, Subtask)
- Required fields per entity (as listed in the work plan: Purpose, Inputs/Dependencies, Output Artifacts, Acceptance Criteria, Verifier Recipe, Links)
- Lifecycle states and valid transitions (Draft â†’ Ready â†’ In Progress â†’ In Review â†’ Done / Failed / Blocked)
- Parent-child relationship model (how entities reference each other)
- File organization (one file per entity? one file per type? naming conventions?)
- Example records for each entity type
- Compaction protocol â€” how to summarize/archive completed work to prevent context bloat

**Acceptance Criteria:**
- A backlog can be created, queried, updated, and resumed after time away using only flat files
- Schema is machine-parseable (agents can read/write without ambiguity)

---

### 5. Artifact Schema Catalog

**Purpose:** Define the YAML schemas for all governance artifacts produced during a governed run.

**Must Include:**
- Schema definition for each artifact:
  - `TARGET_STATE.yml`
  - `TSC.yml` (Target State Criteria)
  - `BINDING_STANDARD.yml`
  - `SCOPE_CHANGES.yml`
  - `CERTIFICATION.yml`
- Required vs. optional fields for each
- Field types, enumerations, and validation rules
- Example instances (populated with realistic sample data)
- Versioning strategy (how artifacts evolve within a run)

**Acceptance Criteria:**
- An agent can produce a valid artifact of each type using only the schema and examples
- A Verifier can validate artifact completeness by checking against the schema

---

### 6. Directive Phase Model

**Purpose:** Define the phase-gated execution model that governs work from intake to certification.

**Must Include:**
- Phase definitions for the inner loop: Observe â†’ Think â†’ Plan â†’ Build â†’ Execute â†’ Verify â†’ Learn
- Outer loop definition: strategic alignment checkpoints
- Entry criteria for each phase (what must be true to enter)
- Exit criteria for each phase (what must be true to proceed)
- Artifacts produced/consumed at each phase
- Phase transition rules (can phases be skipped? under what conditions?)
- Relationship between governance mode (ungoverned/light/full) and which phases are mandatory
- Dual-loop interaction model (when does the outer loop interrupt the inner loop?)

**Acceptance Criteria:**
- An Orchestrator agent can determine the current phase and what is required to advance
- Phase gates are binary â€” no judgment calls about whether criteria are met

---

### 7. Council Module Spec

**Purpose:** Define how deliberation councils are structured, invoked, and produce outputs.

**Must Include:**
- Council module interface (what every council must provide)
- Persona specification format (role, lens, expertise, biases, boundaries, tension pairs)
- Workflow library with full definitions:
  - Quick Check â€” lightweight sanity check
  - Full Debate â€” multi-round structured argumentation
  - Option Evaluation â€” weighted scoring matrix
  - Design Review â€” technical assessment against standards
  - Risk Assessment â€” threat/impact/mitigation analysis
- Workflow selection rules (routing table: when to use which workflow)
- Output format for each workflow (verdict, confidence, dissent log, recommended TSC edits)
- Council composition rules (minimum/maximum personas, required diversity)
- Integration with Directive (how council outputs feed back into TSC/Binding Standard)

**Acceptance Criteria:**
- A new council can be created by following the module spec alone
- Council outputs are structured and machine-parseable
- A sample decision can run through at least two workflows and produce consistent output formats

---

### 8. Command Catalog

**Purpose:** Define the complete interface for all EDIKT operations as command specs.

**Must Include:**
- Spec for each command:
  - `edikt:start` â€” initialize governed run
  - `edikt:tsc` â€” extract/refine Target State Criteria
  - `edikt:bind` â€” derive Binding Standard from TSC
  - `edikt:plan` â€” produce plan and populate Beads backlog
  - `edikt:council` â€” invoke council workflow
  - `edikt:verify` â€” execute verification against Binding Standard
  - `edikt:certify` â€” generate certification packet
  - `edikt:learn` â€” lessons learned and compaction
- Per command: intent, required inputs, produced artifacts, preconditions, postconditions, failure modes, stop conditions
- Command sequencing rules (which commands can follow which)
- Parameter specifications (what options each command accepts)
- Idempotency expectations (what happens if a command is run twice?)

**Acceptance Criteria:**
- An agent can execute any command given only this spec and the referenced schemas
- Command specs are sufficient to implement as Claude Code commands without design decisions

---

### 9. Observability Spec

**Purpose:** Define the telemetry model, event schemas, and data handling policies for EDIKT operations.

**Must Include:**
- Langfuse integration model (how traces, spans, and events map to EDIKT operations)
- Trace taxonomy (tags: mode, phase, council, workflow, run_id â€” with allowed values)
- Event JSONL schema for each event type:
  - phase_transition
  - tsc_created / tsc_changed
  - scope_change
  - council_round / council_verdict
  - verify_result
  - certification_issued
- Correlation model (how events link to runs, phases, and artifacts)
- Redaction/never-log policy (tokens, credentials, secrets, Cloudflare Access headers)
- Retention and archival guidance
- Example event records

**Acceptance Criteria:**
- A governed run can be fully reconstructed from event logs and artifacts
- No sensitive data appears in any log or trace

---

### 10. Golden Path Runbooks

**Purpose:** Provide step-by-step validation scenarios that prove the system works end-to-end.

**Must Include:**
- Runbook for each scenario:
  1. Ungoverned â†’ Light governance escalation
  2. Full governance + council option evaluation
  3. Verification â†’ certification packet issuance
  4. Scope change with explicit TSC evolution
  5. Post-mortem â†’ lessons â†’ compaction
- Per runbook: preconditions, step-by-step instructions, expected artifacts at each step, verification checkpoints, expected final state
- Traceability to all prior documents (each step should reference the spec it exercises)

**Acceptance Criteria:**
- An agent unfamiliar with EDIKT can follow a runbook and produce the correct artifacts
- All specs from documents 1â€“9 are exercised across the runbook set

**Note:** These runbooks serve as validation during documentation, but will be superseded by autonomous orchestration. They are NOT the end-state interface.

---

### 11. Full Beads Backlog

**Purpose:** Decompose the entire EDIKT implementation into a machine-readable backlog using the Beads v0 schema.

**Must Include:**
- All implementation work decomposed into Epics â†’ Stories â†’ Tasks â†’ Subtasks
- Every item follows the Beads v0 schema (Document 4)
- Every item meets Definition of Ready (Document 3)
- Binary acceptance criteria on every item
- Verifier recipe on every item
- Dependency graph across items
- Priority/sequencing recommendations (informed by bootstrap strategy)

**Acceptance Criteria:**
- Backlog is valid against the Beads v0 schema
- An Orchestrator agent can pick up the backlog and begin executing without additional planning
- Coverage is complete â€” no implementation work is missing

---

## Working Process

For each document:
1. Draft collaboratively (human + Claude)
2. Review against acceptance criteria
3. Finalize and save to project
4. Update this requirements doc with completion status

## Status Tracker

| # | Document | Status |
|---|----------|--------|
| 1 | Repo Scaffold Spec | Not Started |
| 2 | AGENTS.md | Not Started |
| 3 | Governance Standards | Not Started |
| 4 | Beads v0 Schema | Not Started |
| 5 | Artifact Schema Catalog | Not Started |
| 6 | Directive Phase Model | Not Started |
| 7 | Council Module Spec | Not Started |
| 8 | Command Catalog | Not Started |
| 9 | Observability Spec | Not Started |
| 10 | Golden Path Runbooks | Not Started |
| 11 | Full Beads Backlog | Not Started |
