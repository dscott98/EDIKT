# EDIKT Full Beads Backlog

**Document:** 11 of 11 â€” Full Beads Backlog  
**Purpose:** Decompose the entire EDIKT implementation into a machine-readable backlog using the Beads v0 schema. Every item is executable by an Orchestrator agent without additional planning.  
**Depends On:** Documents 1â€“10  
**Status:** Draft

---

## 1. Overview

This document contains the complete initial backlog for building the EDIKT system. All items follow the Beads v0 schema (Document 4), meet Definition of Ready (Document 3), and include binary acceptance criteria with verifier recipes.

The backlog is organized into 7 Epics, 14 Stories, and 44 Tasks. Subtasks are used where a task benefits from explicit decomposition. The run ID for this bootstrap phase is `2025-06-15-edikt-bootstrap`.

### 1.1 Bootstrap Strategy

Per the work plan Â§13: **stabilize governance contracts and artifact schemas before building automation.** The sequencing follows this principle:

1. **Foundation first** (E001): Scaffold, governance standards, and agent definitions â€” everything else depends on these.
2. **Schemas and models** (E002, E003, E004, E005): Directive artifacts, councils, Beads definitions, and observability â€” in parallel where dependencies allow.
3. **Commands** (E006): Command specs depend on all preceding definitions.
4. **Validation** (E007): Golden Path runbooks prove end-to-end correctness.

---

## 2. Backlog Summary Index

### 2.1 Epics

| ID | Title | Stories | Dependencies | Priority |
|---|---|---|---|---|
| E001 | Operational Substrate | S001, S002, S003 | â€” | 1 (first) |
| E002 | Directive v1 â€” Governance Artifacts & Phase Gates | S004, S005 | E001 | 2 |
| E003 | Councils v1 â€” In-Repo Modular Deliberation | S006, S007 | E001, partial E002 | 3 |
| E004 | Beads v0 â€” File Backlog System | S008 | E001 | 2 (parallel with E002) |
| E005 | Observability v1 â€” Schema & Policy | S009 | E001, E002, E004 | 4 |
| E006 | Command Specifications | S010 | E001â€“E005 | 5 |
| E007 | Golden Path Validations | S011, S012 | E001â€“E006 | 6 (last) |

### 2.2 Stories

| ID | Title | Parent | Tasks | Dependencies |
|---|---|---|---|---|
| S001 | Repo Scaffold Setup | E001 | T001, T002, T003 | â€” |
| S002 | Governance Standards Authoring | E001 | T004, T005, T006 | â€” |
| S003 | Agent Definitions | E001 | T007 | â€” |
| S004 | Artifact Template & Schema Creation | E002 | T008, T009, T010, T011, T012 | S001 |
| S005 | Phase Model Definition | E002 | T013 | S002, S004 |
| S006 | Council Module Definition | E003 | T014, T015, T016 | S003, S004 |
| S007 | Workflow Library v1 | E003 | T017, T018, T019, T020, T021 | S006 |
| S008 | Beads System Definitions | E004 | T022, T023, T024 | S001 |
| S009 | Observability Definitions | E005 | T025, T026, T027 | S001, S004, S005 |
| S010 | Command Spec Authoring | E006 | T028, T029, T030, T031, T032, T033, T034, T035 | S002â€“S009 |
| S011 | Runbook Authoring | E007 | T036, T037, T038, T039, T040 | S010 |
| S012 | End-to-End Validation Run | E007 | T041, T042, T043, T044 | S011 |

### 2.3 Task Quick Reference

| ID | Title | Parent | Dependencies |
|---|---|---|---|
| T001 | Create Canonical Directory Tree | S001 | â€” |
| T002 | Create .gitignore | S001 | T001 |
| T003 | Create README.md | S001 | T001 |
| T004 | Author Definition of Ready | S002 | â€” |
| T005 | Author Definition of Done | S002 | â€” |
| T006 | Author Verifier Rubric | S002 | T004, T005 |
| T007 | Author AGENTS.md | S003 | â€” |
| T008 | Create Target State Template & Schema | S004 | T001 |
| T009 | Create TSC Template & Schema | S004 | T001 |
| T010 | Create Binding Standard Template & Schema | S004 | T001 |
| T011 | Create Scope Changes Template & Schema | S004 | T001 |
| T012 | Create Certification Template & Schema | S004 | T001 |
| T013 | Author Directive Phase Model | S005 | T004, T005, T008â€“T012 |
| T014 | Create Council Definition Schema | S006 | T007, T001 |
| T015 | Create Persona Definition Schema | S006 | T014 |
| T016 | Author Routing Table | S006 | T014 |
| T017 | Create Quick Check Workflow | S007 | T014 |
| T018 | Create Full Debate Workflow | S007 | T014 |
| T019 | Create Option Evaluation Workflow | S007 | T014 |
| T020 | Create Design Review Workflow | S007 | T014 |
| T021 | Create Risk Assessment Workflow | S007 | T014 |
| T022 | Author Beads Schema Definition | S008 | T001 |
| T023 | Author Compaction Protocol | S008 | T022 |
| T024 | Create Beads Entity Templates | S008 | T022 |
| T025 | Author Trace Taxonomy | S009 | T001, T013 |
| T026 | Create Event Schemas | S009 | T025, T008â€“T012 |
| T027 | Author Redaction Policy | S009 | T025 |
| T028 | Author edikt:start Command Spec | S010 | T001, T013 |
| T029 | Author edikt:tsc Command Spec | S010 | T009, T013 |
| T030 | Author edikt:bind Command Spec | S010 | T010, T013 |
| T031 | Author edikt:plan Command Spec | S010 | T022, T013 |
| T032 | Author edikt:council Command Spec | S010 | T014â€“T016, T013 |
| T033 | Author edikt:verify Command Spec | S010 | T006, T010, T013 |
| T034 | Author edikt:certify Command Spec | S010 | T012, T013, T033 |
| T035 | Author edikt:learn Command Spec | S010 | T023, T013 |
| T036 | Author Ungoverned-to-Light Escalation Runbook | S011 | T028â€“T035 |
| T037 | Author Full Governance + Council Runbook | S011 | T028â€“T035 |
| T038 | Author Verification â†’ Certification Runbook | S011 | T033, T034 |
| T039 | Author Scope Change Runbook | S011 | T028â€“T035 |
| T040 | Author Post-Mortem â†’ Compaction Runbook | S011 | T035 |
| T041 | Validate Ungoverned-to-Light Runbook | S012 | T036 |
| T042 | Validate Full Governance Runbook | S012 | T037 |
| T043 | Validate Scope Change Runbook | S012 | T039 |
| T044 | Validate Post-Mortem Runbook | S012 | T040 |

---

## 3. Dependency Graph

```
T001 â”€â”€â”¬â”€â”€â–º T002
       â”œâ”€â”€â–º T003
       â”œâ”€â”€â–º T008 â”€â”€â”
       â”œâ”€â”€â–º T009 â”€â”€â”¤
       â”œâ”€â”€â–º T010 â”€â”€â”¼â”€â”€â–º T013 â”€â”€â”¬â”€â”€â–º T025 â”€â”€â”¬â”€â”€â–º T026
       â”œâ”€â”€â–º T011 â”€â”€â”¤          â”‚           â””â”€â”€â–º T027
       â”œâ”€â”€â–º T012 â”€â”€â”˜          â”œâ”€â”€â–º T028
       â”œâ”€â”€â–º T014 â”€â”€â”¬â”€â”€â–º T015  â”œâ”€â”€â–º T029
       â”‚           â”œâ”€â”€â–º T016  â”œâ”€â”€â–º T030
       â”‚           â”œâ”€â”€â–º T017  â”œâ”€â”€â–º T031
       â”‚           â”œâ”€â”€â–º T018  â”œâ”€â”€â–º T032
       â”‚           â”œâ”€â”€â–º T019  â”œâ”€â”€â–º T033 â”€â”€â–º T034
       â”‚           â”œâ”€â”€â–º T020  â”œâ”€â”€â–º T035
       â”‚           â””â”€â”€â–º T021  â”‚
       â”œâ”€â”€â–º T022 â”€â”€â”¬â”€â”€â–º T023  â”‚
       â”‚           â””â”€â”€â–º T024  â”‚
       â”‚                      â”‚
T004 â”€â”€â”¬â”€â”€â–º T006              â”‚
T005 â”€â”€â”˜    â”‚                 â”‚
            â–¼                 â”‚
        T013 â—„â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
T007 â”€â”€â–º T014

T028â€“T035 â”€â”€â–º T036 â”€â”€â–º T041
              T037 â”€â”€â–º T042
              T038
              T039 â”€â”€â–º T043
              T040 â”€â”€â–º T044
```

### 3.1 Critical Path

The longest dependency chain determines minimum sequential execution:

```
T001 â†’ T008 â†’ T013 â†’ T028 â†’ T036 â†’ T041
```

This path runs through: scaffold â†’ artifact schemas â†’ phase model â†’ command specs â†’ runbooks â†’ validation.

### 3.2 Parallelization Opportunities

These task groups can execute concurrently once their shared dependency is met:

After T001 completes: T002, T003, T008â€“T012, T014, T022 (all depend only on scaffold)
After T013 completes: T025, T028â€“T035 (all depend on phase model)
After T014 completes: T015â€“T021 (all council workflows depend on council schema)
T004 and T005 have no dependencies and can run in parallel with T001.

---

## 4. Sequencing Recommendations

Based on the bootstrap strategy and dependency graph, the recommended execution waves are:

**Wave 1 â€” Foundation (no dependencies, execute in parallel):**
T001 (directory tree), T004 (DoR), T005 (DoD), T007 (AGENTS.md)

**Wave 2 â€” Scaffold completion + Schemas (depends on Wave 1):**
T002, T003, T006, T008â€“T012, T014, T022

**Wave 3 â€” Models & Definitions (depends on Wave 2):**
T013, T015â€“T021, T023, T024

**Wave 4 â€” Observability & Commands (depends on Wave 3):**
T025â€“T027, T028â€“T035

**Wave 5 â€” Runbooks (depends on Wave 4):**
T036â€“T040

**Wave 6 â€” Validation (depends on Wave 5):**
T041â€“T044

---

## 5. JSONL Entity Records

All records below are initial `version: 1` snapshots. Timestamps use the bootstrap run start. Each record is the first line that would appear in its `.jsonl` file.

### 5.1 Epics

#### E001 â€” Operational Substrate

**File:** `.beads/backlog/epics/E001.jsonl`

```jsonl
{"id":"E001","type":"epic","version":1,"status":"ready","title":"Operational Substrate","purpose":"Make EDIKT runnable in Claude Code via runbooks and templates â€” the foundation everything else builds on.","created_at":"2025-06-15T10:00:00Z","updated_at":"2025-06-15T10:00:00Z","parent_id":null,"children":["S001","S002","S003"],"dependencies":[],"run_id":"2025-06-15-edikt-bootstrap","tags":["epic-0","foundation"],"notes":null,"scope":"All scaffolding, governance standards, and agent definitions needed for manual governed execution.","target_outcomes":["A governed run can be executed manually without inventing structure.","All artifact templates and governance standards are in place.","AGENTS.md defines all roles with unambiguous boundaries and handoffs."],"decomposition_notes":"Three parallel stories: repo scaffold, governance standards, agent definitions. No cross-dependencies within this epic."}
```

#### E002 â€” Directive v1

**File:** `.beads/backlog/epics/E002.jsonl`

```jsonl
{"id":"E002","type":"epic","version":1,"status":"draft","title":"Directive v1 â€” Governance Artifacts & Phase Gates","purpose":"Make governed mode real as a file-backed state machine with validated artifact schemas and explicit phase transitions.","created_at":"2025-06-15T10:00:00Z","updated_at":"2025-06-15T10:00:00Z","parent_id":null,"children":["S004","S005"],"dependencies":["E001"],"run_id":"2025-06-15-edikt-bootstrap","tags":["epic-1","directive","governance"],"notes":null,"scope":"Directive phase definitions with entry/exit criteria, all five governance artifact templates and validation schemas, TSC standard and measurability rules, Binding Standard derivation rules.","target_outcomes":["A complete certification packet can be produced and independently audited.","All governance artifacts have templates, schemas, and populated examples.","Phase transitions are defined with unambiguous entry/exit criteria."],"decomposition_notes":"Two stories: artifact template/schema creation (5 templates + 5 schemas), then phase model definition which consumes them."}
```

#### E003 â€” Councils v1

**File:** `.beads/backlog/epics/E003.jsonl`

```jsonl
{"id":"E003","type":"epic","version":1,"status":"draft","title":"Councils v1 â€” In-Repo Modular Deliberation","purpose":"Make councils pluggable via a consistent module interface with structured workflow library.","created_at":"2025-06-15T10:00:00Z","updated_at":"2025-06-15T10:00:00Z","parent_id":null,"children":["S006","S007"],"dependencies":["E001"],"run_id":"2025-06-15-edikt-bootstrap","tags":["epic-2","deliberation","councils"],"notes":null,"scope":"Council module spec (persona format, tensions, boundaries), five workflow definitions (Quick Check, Full Debate, Option Evaluation, Design Review, Risk Assessment), routing rules for council/workflow selection.","target_outcomes":["A sample decision can run through at least two workflows and produce structured outputs plus verdict.","Council definitions are machine-parseable and composable."],"decomposition_notes":"Two stories: council module definition (schemas + routing), then workflow library (5 workflows)."}
```

#### E004 â€” Beads v0

**File:** `.beads/backlog/epics/E004.jsonl`

```jsonl
{"id":"E004","type":"epic","version":1,"status":"draft","title":"Beads v0 â€” File Backlog System","purpose":"Establish the file-backed work tracking system so task graphs exist before any tooling.","created_at":"2025-06-15T10:00:00Z","updated_at":"2025-06-15T10:00:00Z","parent_id":null,"children":["S008"],"dependencies":["E001"],"run_id":"2025-06-15-edikt-bootstrap","tags":["epic-3","memory","beads"],"notes":null,"scope":"File schemas for epic/story/task/subtask, lifecycle rules and Ready/Review gates, compaction protocol for project memory snapshots, entity templates.","target_outcomes":["Backlog can be created, executed, verified, and resumed after time away with minimal context loss.","All entity schemas are machine-parseable with example records."],"decomposition_notes":"Single story with three tasks: schema definition, compaction protocol, entity templates."}
```

#### E005 â€” Observability v1

**File:** `.beads/backlog/epics/E005.jsonl`

```jsonl
{"id":"E005","type":"epic","version":1,"status":"draft","title":"Observability v1 â€” Schema & Policy","purpose":"Define telemetry schemas and policies to guide future instrumentation and enable post-hoc reconstruction of governed runs.","created_at":"2025-06-15T10:00:00Z","updated_at":"2025-06-15T10:00:00Z","parent_id":null,"children":["S009"],"dependencies":["E001","E002","E004"],"run_id":"2025-06-15-edikt-bootstrap","tags":["epic-4","observability"],"notes":null,"scope":"Trace taxonomy and tag set, event model with JSONL schemas for all event types, redaction/never-log policy.","target_outcomes":["A governed run can be reconstructed from event logs and artifacts even before automation.","Redaction policy prevents sensitive data from entering logs."],"decomposition_notes":"Single story with three tasks: taxonomy, event schemas (7 types), redaction policy."}
```

#### E006 â€” Command Specifications

**File:** `.beads/backlog/epics/E006.jsonl`

```jsonl
{"id":"E006","type":"epic","version":1,"status":"draft","title":"Command Specifications","purpose":"Define the complete operational interface for all EDIKT commands as executable specs that drive governed runs.","created_at":"2025-06-15T10:00:00Z","updated_at":"2025-06-15T10:00:00Z","parent_id":null,"children":["S010"],"dependencies":["E001","E002","E003","E004","E005"],"run_id":"2025-06-15-edikt-bootstrap","tags":["epic-5","commands"],"notes":null,"scope":"All 8 edikt:* command specs with intent, parameters, preconditions, postconditions, produced artifacts, failure modes, stop conditions, and idempotency notes.","target_outcomes":["An agent can execute any command by reading only the command spec and referenced documents.","Command specs are consistent with the Directive Phase Model phase gates."],"decomposition_notes":"Single story with 8 tasks â€” one per command."}
```

#### E007 â€” Golden Path Validations

**File:** `.beads/backlog/epics/E007.jsonl`

```jsonl
{"id":"E007","type":"epic","version":1,"status":"draft","title":"Golden Path Validations","purpose":"Prove the system end-to-end before automating by executing step-by-step runbooks that exercise all specifications.","created_at":"2025-06-15T10:00:00Z","updated_at":"2025-06-15T10:00:00Z","parent_id":null,"children":["S011","S012"],"dependencies":["E001","E002","E003","E004","E005","E006"],"run_id":"2025-06-15-edikt-bootstrap","tags":["epic-6","validation","runbooks"],"notes":null,"scope":"5 runbooks covering all golden path scenarios plus end-to-end validation runs that execute each runbook.","target_outcomes":["A third party can follow runbooks and reproduce a certified outcome with consistent artifacts.","All specifications in Documents 1â€“9 are proven complete, consistent, and executable."],"decomposition_notes":"Two stories: runbook authoring (5 runbooks), then validation execution (4 validation tasks)."}
```

---

### 5.2 Stories

#### S001 â€” Repo Scaffold Setup

**File:** `.beads/backlog/stories/S001.jsonl`

```jsonl
{"id":"S001","type":"story","version":1,"status":"ready","title":"Repo Scaffold Setup","purpose":"Create the canonical directory structure so all subsequent work has defined file locations.","created_at":"2025-06-15T10:05:00Z","updated_at":"2025-06-15T10:05:00Z","parent_id":"E001","children":["T001","T002","T003"],"dependencies":[],"run_id":"2025-06-15-edikt-bootstrap","tags":["foundation","scaffold"],"notes":null,"scope":"Create all directories and initial files per Repo Scaffold Spec (Doc 1) Â§2 and Â§6.1.","target_outcomes":["The full directory tree from Doc 1 Â§2 exists.","An agent can determine where any EDIKT artifact belongs by path alone."],"decomposition_notes":"Three tasks: directory tree, .gitignore, README.md."}
```

#### S002 â€” Governance Standards Authoring

**File:** `.beads/backlog/stories/S002.jsonl`

```jsonl
{"id":"S002","type":"story","version":1,"status":"ready","title":"Governance Standards Authoring","purpose":"Define DoR, DoD, and Verifier Rubric so all subsequent work has explicit quality gates.","created_at":"2025-06-15T10:05:00Z","updated_at":"2025-06-15T10:05:00Z","parent_id":"E001","children":["T004","T005","T006"],"dependencies":[],"run_id":"2025-06-15-edikt-bootstrap","tags":["governance","standards"],"notes":null,"scope":"Author governance/standards/dor.md, dod.md, and verifier-rubric.md with full content per Documentation Requirements Â§3.","target_outcomes":["An agent can determine if any backlog item is Ready or Done using the authored standards alone.","A Verifier can execute verification using only the standards and the Binding Standard."],"decomposition_notes":"DoR and DoD can be authored in parallel; Verifier Rubric depends on both."}
```

#### S003 â€” Agent Definitions

**File:** `.beads/backlog/stories/S003.jsonl`

```jsonl
{"id":"S003","type":"story","version":1,"status":"ready","title":"Agent Definitions","purpose":"Define all agent roles so every subsequent task can reference role boundaries and handoff protocols.","created_at":"2025-06-15T10:05:00Z","updated_at":"2025-06-15T10:05:00Z","parent_id":"E001","children":["T007"],"dependencies":[],"run_id":"2025-06-15-edikt-bootstrap","tags":["agents","roles"],"notes":null,"scope":"Author AGENTS.md per Documentation Requirements Â§2.","target_outcomes":["Any agent can determine from AGENTS.md alone what it should and should not do.","Handoff sequences are unambiguous â€” no gaps where work could stall."],"decomposition_notes":"Single task â€” AGENTS.md is one document."}
```

#### S004 â€” Artifact Template & Schema Creation

**File:** `.beads/backlog/stories/S004.jsonl`

```jsonl
{"id":"S004","type":"story","version":1,"status":"draft","title":"Artifact Template & Schema Creation","purpose":"Create all five governance artifact templates and their validation schemas so governed runs have standardized starting points.","created_at":"2025-06-15T10:05:00Z","updated_at":"2025-06-15T10:05:00Z","parent_id":"E002","children":["T008","T009","T010","T011","T012"],"dependencies":["S001"],"run_id":"2025-06-15-edikt-bootstrap","tags":["directive","artifacts","schemas"],"notes":null,"scope":"Create 5 YAML templates in edikt/directive/templates/ and 5 validation schemas in edikt/directive/schemas/ per Artifact Schema Catalog (Doc 5).","target_outcomes":["Agents create governance artifacts by copying templates and populating fields.","Schema validation can be applied to catch malformed artifacts."],"decomposition_notes":"One task per artifact type: target-state, tsc, binding-standard, scope-changes, certification. All can run in parallel once scaffold exists."}
```

#### S005 â€” Phase Model Definition

**File:** `.beads/backlog/stories/S005.jsonl`

```jsonl
{"id":"S005","type":"story","version":1,"status":"draft","title":"Phase Model Definition","purpose":"Define the directive phase model with entry/exit criteria so governed runs follow a deterministic state machine.","created_at":"2025-06-15T10:05:00Z","updated_at":"2025-06-15T10:05:00Z","parent_id":"E002","children":["T013"],"dependencies":["S002","S004"],"run_id":"2025-06-15-edikt-bootstrap","tags":["directive","phases"],"notes":null,"scope":"Author edikt/directive/phase-model.md per Directive Phase Model (Doc 6).","target_outcomes":["Every phase has unambiguous entry criteria, exit criteria, responsible role, activities, and produced/consumed artifacts.","Phase transitions are enforceable by an Orchestrator agent."],"decomposition_notes":"Single task â€” phase model is one document that references governance standards and artifact schemas."}
```

#### S006 â€” Council Module Definition

**File:** `.beads/backlog/stories/S006.jsonl`

```jsonl
{"id":"S006","type":"story","version":1,"status":"draft","title":"Council Module Definition","purpose":"Define the council module interface so councils are pluggable and machine-parseable.","created_at":"2025-06-15T10:05:00Z","updated_at":"2025-06-15T10:05:00Z","parent_id":"E003","children":["T014","T015","T016"],"dependencies":["S003","S004"],"run_id":"2025-06-15-edikt-bootstrap","tags":["deliberation","councils"],"notes":null,"scope":"Create council.yml schema, persona schema, and routing-table.yml per Council Module Spec (Doc 7).","target_outcomes":["A new council can be defined by creating a council.yml and persona files conforming to the schemas.","The routing table can select the correct council and workflow for a given decision type."],"decomposition_notes":"Three tasks: council schema, persona schema, routing table. Persona schema depends on council schema."}
```

#### S007 â€” Workflow Library v1

**File:** `.beads/backlog/stories/S007.jsonl`

```jsonl
{"id":"S007","type":"story","version":1,"status":"draft","title":"Workflow Library v1","purpose":"Create the five standard deliberation workflow definitions that councils use to structure decision-making.","created_at":"2025-06-15T10:05:00Z","updated_at":"2025-06-15T10:05:00Z","parent_id":"E003","children":["T017","T018","T019","T020","T021"],"dependencies":["S006"],"run_id":"2025-06-15-edikt-bootstrap","tags":["deliberation","workflows"],"notes":null,"scope":"Create 5 workflow YAML files in edikt/deliberation/workflows/ per Council Module Spec (Doc 7).","target_outcomes":["Each workflow defines phases, participant roles, scoring mechanics (where applicable), and output format.","A sample decision can run through at least two workflows producing structured outputs."],"decomposition_notes":"Five parallel tasks â€” one per workflow. All depend on council schema being defined."}
```

#### S008 â€” Beads System Definitions

**File:** `.beads/backlog/stories/S008.jsonl`

```jsonl
{"id":"S008","type":"story","version":1,"status":"draft","title":"Beads System Definitions","purpose":"Define the Beads file-backed work tracking system so task graphs can be created and managed.","created_at":"2025-06-15T10:05:00Z","updated_at":"2025-06-15T10:05:00Z","parent_id":"E004","children":["T022","T023","T024"],"dependencies":["S001"],"run_id":"2025-06-15-edikt-bootstrap","tags":["memory","beads"],"notes":null,"scope":"Author beads-schema.md, compaction-protocol.md, and create 4 entity templates per Beads v0 Schema (Doc 4).","target_outcomes":["Entity schemas are fully defined with field types, validation rules, and lifecycle states.","Compaction protocol defines when, how, and what to compact with reconstruction paths.","Entity templates in .beads/templates/ are usable as starting points."],"decomposition_notes":"Three sequential tasks: schema first (defines fields), then compaction protocol and templates (both depend on schema)."}
```

#### S009 â€” Observability Definitions

**File:** `.beads/backlog/stories/S009.jsonl`

```jsonl
{"id":"S009","type":"story","version":1,"status":"draft","title":"Observability Definitions","purpose":"Define telemetry schemas and policies so governed runs produce structured, auditable event streams.","created_at":"2025-06-15T10:05:00Z","updated_at":"2025-06-15T10:05:00Z","parent_id":"E005","children":["T025","T026","T027"],"dependencies":["S001","S004","S005"],"run_id":"2025-06-15-edikt-bootstrap","tags":["observability","events"],"notes":null,"scope":"Author trace-taxonomy.yml, all 7 event type schemas, and redaction-policy.md per Observability Spec (Doc 9).","target_outcomes":["Event schemas are machine-parseable and cover all event types in the system.","Redaction policy prevents sensitive data from entering logs.","A governed run can be reconstructed from event logs."],"decomposition_notes":"Three tasks: taxonomy first, then event schemas (reference taxonomy and artifact schemas), then redaction policy (references taxonomy)."}
```

#### S010 â€” Command Spec Authoring

**File:** `.beads/backlog/stories/S010.jsonl`

```jsonl
{"id":"S010","type":"story","version":1,"status":"draft","title":"Command Spec Authoring","purpose":"Define all 8 edikt:* command specifications so governed runs have a complete operational interface.","created_at":"2025-06-15T10:05:00Z","updated_at":"2025-06-15T10:05:00Z","parent_id":"E006","children":["T028","T029","T030","T031","T032","T033","T034","T035"],"dependencies":["S002","S003","S004","S005","S006","S007","S008","S009"],"run_id":"2025-06-15-edikt-bootstrap","tags":["commands"],"notes":null,"scope":"Author 8 command spec Markdown files in commands/ per Command Catalog (Doc 8).","target_outcomes":["Each command spec defines intent, parameters, preconditions, postconditions, produced artifacts, failure modes, stop conditions, and idempotency.","An agent can execute any command by reading only its spec and referenced documents."],"decomposition_notes":"Eight tasks â€” one per command. Some have inter-dependencies (edikt:certify depends on edikt:verify spec)."}
```

#### S011 â€” Runbook Authoring

**File:** `.beads/backlog/stories/S011.jsonl`

```jsonl
{"id":"S011","type":"story","version":1,"status":"draft","title":"Runbook Authoring","purpose":"Create step-by-step validation runbooks that prove the EDIKT system works end-to-end.","created_at":"2025-06-15T10:05:00Z","updated_at":"2025-06-15T10:05:00Z","parent_id":"E007","children":["T036","T037","T038","T039","T040"],"dependencies":["S010"],"run_id":"2025-06-15-edikt-bootstrap","tags":["validation","runbooks"],"notes":null,"scope":"Author 5 runbook Markdown files in runbooks/ per Golden Path Runbooks (Doc 10).","target_outcomes":["Each runbook is self-contained and followable by an agent unfamiliar with EDIKT.","Runbooks collectively exercise all document sections per the traceability matrix."],"decomposition_notes":"Five tasks â€” one per runbook scenario. All depend on command specs being complete."}
```

#### S012 â€” End-to-End Validation Run

**File:** `.beads/backlog/stories/S012.jsonl`

```jsonl
{"id":"S012","type":"story","version":1,"status":"draft","title":"End-to-End Validation Run","purpose":"Execute runbooks to prove specifications are complete, consistent, and executable.","created_at":"2025-06-15T10:05:00Z","updated_at":"2025-06-15T10:05:00Z","parent_id":"E007","children":["T041","T042","T043","T044"],"dependencies":["S011"],"run_id":"2025-06-15-edikt-bootstrap","tags":["validation","execution"],"notes":null,"scope":"Execute 4 key runbooks end-to-end and verify all expected artifacts are produced correctly.","target_outcomes":["Each executed runbook produces the correct artifacts in the correct locations.","Any specification gaps discovered during execution are documented and resolved."],"decomposition_notes":"Four validation tasks â€” one per key scenario. The verification-certification scenario is covered within the full governance runbook validation."}
```

---

### 5.3 Tasks

Each task below includes the full Beads v0 schema work fields: scope, inputs, output_artifacts, acceptance_criteria, and verifier_recipe.

---

#### T001 â€” Create Canonical Directory Tree

**File:** `.beads/backlog/tasks/T001.jsonl`

```jsonl
{"id":"T001","type":"task","version":1,"status":"ready","title":"Create Canonical Directory Tree","purpose":"Establish the repo scaffold so all agents know where to read/write artifacts.","created_at":"2025-06-15T10:10:00Z","updated_at":"2025-06-15T10:10:00Z","parent_id":"S001","children":[],"dependencies":[],"run_id":"2025-06-15-edikt-bootstrap","tags":["scaffold","foundation"],"notes":null,"scope":"Create all directories and placeholder files per Repo Scaffold Spec (Doc 1) Â§2 and Â§6.1. In scope: edikt/ tree, .beads/ tree, governance/, runs/ (empty), events/ (empty), runbooks/ (empty), commands/ (empty). Out of scope: file content (handled by subsequent tasks).","inputs":[{"description":"Repo Scaffold Spec Â§2 (Canonical Directory Tree)","path":null,"entity_id":null},{"description":"Repo Scaffold Spec Â§6.1 (Created at Init)","path":null,"entity_id":null}],"output_artifacts":[{"description":"Complete EDIKT directory scaffold","path":"edikt/"},{"description":"Beads backlog directory structure","path":".beads/"},{"description":"Governance directory structure","path":"governance/"},{"description":"Events directory","path":"events/"},{"description":"Runbooks directory","path":"runbooks/"},{"description":"Commands directory","path":"commands/"}],"acceptance_criteria":[{"id":"AC1","criterion":"All directories listed in Doc 1 Â§6.1 'Created at Init' exist.","tsc_ref":null},{"id":"AC2","criterion":"Directory tree matches Doc 1 Â§2 exactly â€” no missing or extra directories.","tsc_ref":null},{"id":"AC3","criterion":"Placeholder .gitkeep files exist in empty directories to ensure Git tracks them.","tsc_ref":null}],"verifier_recipe":[{"criterion_id":"AC1","steps":["Run find command to list all directories under edikt/, .beads/, governance/, events/, runbooks/, commands/.","Compare output against Doc 1 Â§6.1 init list. Every listed directory must exist."]},{"criterion_id":"AC2","steps":["Diff the actual directory tree against the canonical tree in Doc 1 Â§2.","Flag any missing or unexpected directories."]},{"criterion_id":"AC3","steps":["Check that each leaf directory with no other files contains a .gitkeep file.","Verify git status shows the directories as tracked."]}],"binding_standard_ref":null,"assigned_to":null}
```

---

#### T002 â€” Create .gitignore

**File:** `.beads/backlog/tasks/T002.jsonl`

```jsonl
{"id":"T002","type":"task","version":1,"status":"draft","title":"Create .gitignore","purpose":"Ensure secrets and OS artifacts are excluded while all framework files are committed.","created_at":"2025-06-15T10:10:00Z","updated_at":"2025-06-15T10:10:00Z","parent_id":"S001","children":[],"dependencies":["T001"],"run_id":"2025-06-15-edikt-bootstrap","tags":["scaffold"],"notes":null,"scope":"Create .gitignore at repo root per Doc 1 Â§7.2. In scope: all exclusion patterns listed. Out of scope: directory-specific .gitignore files.","inputs":[{"description":"Repo Scaffold Spec Â§7 (Gitignore Guidance)","path":null,"entity_id":null}],"output_artifacts":[{"description":".gitignore file at repo root","path":".gitignore"}],"acceptance_criteria":[{"id":"AC1","criterion":".gitignore exists at repo root and contains all patterns from Doc 1 Â§7.2.","tsc_ref":null},{"id":"AC2","criterion":"No pattern in .gitignore excludes any EDIKT framework directory listed in Doc 1 Â§7.3 as 'Yes' for commit.","tsc_ref":null}],"verifier_recipe":[{"criterion_id":"AC1","steps":["Read .gitignore and confirm each pattern from Doc 1 Â§7.2 is present."]},{"criterion_id":"AC2","steps":["For each directory in Doc 1 Â§7.3 marked 'Yes', verify it is NOT matched by any .gitignore pattern."]}],"binding_standard_ref":null,"assigned_to":null}
```

---

#### T003 â€” Create README.md

**File:** `.beads/backlog/tasks/T003.jsonl`

```jsonl
{"id":"T003","type":"task","version":1,"status":"draft","title":"Create README.md","purpose":"Provide a repo overview and quickstart so new agents or humans can orient immediately.","created_at":"2025-06-15T10:10:00Z","updated_at":"2025-06-15T10:10:00Z","parent_id":"S001","children":[],"dependencies":["T001"],"run_id":"2025-06-15-edikt-bootstrap","tags":["scaffold","documentation"],"notes":null,"scope":"Create README.md at repo root. In scope: project name, purpose, directory structure overview (referencing Doc 1), quickstart for running a governed run, pointer to AGENTS.md and governance/standards/. Out of scope: detailed specifications (those are in their own documents).","inputs":[{"description":"Repo Scaffold Spec Â§2 (directory tree for summary)","path":null,"entity_id":null},{"description":"EDIKT Work Plan Â§1â€“Â§3 (project context)","path":null,"entity_id":null}],"output_artifacts":[{"description":"README.md at repo root","path":"README.md"}],"acceptance_criteria":[{"id":"AC1","criterion":"README.md exists at repo root and contains: project name, one-paragraph purpose, directory structure summary, quickstart section, and links to AGENTS.md and governance/standards/.","tsc_ref":null},{"id":"AC2","criterion":"Quickstart section references edikt:start as the entry point for governed runs.","tsc_ref":null}],"verifier_recipe":[{"criterion_id":"AC1","steps":["Open README.md and confirm all five required sections are present: project name, purpose paragraph, directory summary, quickstart, links."]},{"criterion_id":"AC2","steps":["Verify the quickstart section mentions edikt:start by name."]}],"binding_standard_ref":null,"assigned_to":null}
```

---

#### T004 â€” Author Definition of Ready

**File:** `.beads/backlog/tasks/T004.jsonl`

```jsonl
{"id":"T004","type":"task","version":1,"status":"ready","title":"Author Definition of Ready","purpose":"Define conditions a backlog item must meet before work begins, enabling Builders to raise readiness objections.","created_at":"2025-06-15T10:10:00Z","updated_at":"2025-06-15T10:10:00Z","parent_id":"S002","children":[],"dependencies":[],"run_id":"2025-06-15-edikt-bootstrap","tags":["governance","dor"],"notes":null,"scope":"Author governance/standards/dor.md. In scope: required conditions R1â€“R6, conditional conditions R7â€“R9 for governed mode, readiness objection protocol. Out of scope: DoD, Verifier Rubric.","inputs":[{"description":"EDIKT Work Plan Â§9.1 (DoR requirements)","path":null,"entity_id":null},{"description":"Documentation Requirements Â§3 (Governance Standards acceptance criteria)","path":null,"entity_id":null}],"output_artifacts":[{"description":"Definition of Ready document","path":"governance/standards/dor.md"}],"acceptance_criteria":[{"id":"AC1","criterion":"governance/standards/dor.md exists and contains conditions R1â€“R6 as individually numbered, binary-testable conditions.","tsc_ref":null},{"id":"AC2","criterion":"Conditions R7â€“R9 are present and clearly labeled as applicable only in governed mode.","tsc_ref":null},{"id":"AC3","criterion":"Readiness objection protocol is defined: who can raise, when, how, and how objections are resolved.","tsc_ref":null},{"id":"AC4","criterion":"Each condition maps to a specific Beads v0 field per Doc 4 Â§12.1.","tsc_ref":null}],"verifier_recipe":[{"criterion_id":"AC1","steps":["Open dor.md and verify R1â€“R6 are present, numbered, and each states a binary pass/fail condition."]},{"criterion_id":"AC2","steps":["Verify R7â€“R9 exist and are marked as governed-mode-only with explicit mode labels (light, full, or both)."]},{"criterion_id":"AC3","steps":["Verify the document contains a section on readiness objections covering: who can raise, trigger conditions, resolution process."]},{"criterion_id":"AC4","steps":["For each R1â€“R9 condition, verify the document states which Beads field(s) satisfy it, consistent with Doc 4 Â§12.1."]}],"binding_standard_ref":null,"assigned_to":null}
```

---

#### T005 â€” Author Definition of Done

**File:** `.beads/backlog/tasks/T005.jsonl`

```jsonl
{"id":"T005","type":"task","version":1,"status":"ready","title":"Author Definition of Done","purpose":"Define completion criteria so Verifiers have an authoritative standard for determining when work is finished.","created_at":"2025-06-15T10:10:00Z","updated_at":"2025-06-15T10:10:00Z","parent_id":"S002","children":[],"dependencies":[],"run_id":"2025-06-15-edikt-bootstrap","tags":["governance","dod"],"notes":null,"scope":"Author governance/standards/dod.md. In scope: conditions D1â€“D7, relationship to verification, separation of duties enforcement. Out of scope: DoR, Verifier Rubric.","inputs":[{"description":"EDIKT Work Plan Â§9.2 (DoD requirements)","path":null,"entity_id":null},{"description":"Documentation Requirements Â§3 (Governance Standards acceptance criteria)","path":null,"entity_id":null}],"output_artifacts":[{"description":"Definition of Done document","path":"governance/standards/dod.md"}],"acceptance_criteria":[{"id":"AC1","criterion":"governance/standards/dod.md exists and contains conditions D1â€“D7 as individually numbered, binary-testable conditions.","tsc_ref":null},{"id":"AC2","criterion":"D5 explicitly states that Builder and Verifier must be distinct roles for any verified work item.","tsc_ref":null},{"id":"AC3","criterion":"Each condition maps to a specific Beads v0 field or mechanism per Doc 4 Â§12.2.","tsc_ref":null}],"verifier_recipe":[{"criterion_id":"AC1","steps":["Open dod.md and verify D1â€“D7 are present, numbered, and binary-testable."]},{"criterion_id":"AC2","steps":["Verify D5 contains explicit separation-of-duties language referencing Builder and Verifier roles."]},{"criterion_id":"AC3","steps":["For each D1â€“D7, verify the document states which Beads field(s) or mechanism satisfies it, consistent with Doc 4 Â§12.2."]}],"binding_standard_ref":null,"assigned_to":null}
```

---

#### T006 â€” Author Verifier Rubric

**File:** `.beads/backlog/tasks/T006.jsonl`

```jsonl
{"id":"T006","type":"task","version":1,"status":"draft","title":"Author Verifier Rubric","purpose":"Define how Verifiers execute verification, including the remediation protocol and loop-breaking rules.","created_at":"2025-06-15T10:10:00Z","updated_at":"2025-06-15T10:10:00Z","parent_id":"S002","children":[],"dependencies":["T004","T005"],"run_id":"2025-06-15-edikt-bootstrap","tags":["governance","verification"],"notes":null,"scope":"Author governance/standards/verifier-rubric.md. In scope: verification execution procedure, evidence recording, remediation protocol (fail â†’ remediation task â†’ re-verify), loop-breaking thresholds, escalation to human. Out of scope: DoR, DoD (referenced, not duplicated).","inputs":[{"description":"Definition of Ready (T004 output)","path":"governance/standards/dor.md","entity_id":"T004"},{"description":"Definition of Done (T005 output)","path":"governance/standards/dod.md","entity_id":"T005"},{"description":"EDIKT Work Plan Â§9.3 (Separation of Duties)","path":null,"entity_id":null}],"output_artifacts":[{"description":"Verifier Rubric document","path":"governance/standards/verifier-rubric.md"}],"acceptance_criteria":[{"id":"AC1","criterion":"governance/standards/verifier-rubric.md exists and contains: verification execution steps, evidence recording format, pass/fail determination rules.","tsc_ref":null},{"id":"AC2","criterion":"Remediation protocol is defined: what happens on failure, how remediation tasks are created, how re-verification is triggered.","tsc_ref":null},{"id":"AC3","criterion":"Loop-breaking threshold is defined as a specific number (e.g., max 3 failures per criterion before escalation).","tsc_ref":null},{"id":"AC4","criterion":"Escalation path to Human Stakeholder is defined for when loop-breaking threshold is reached.","tsc_ref":null}],"verifier_recipe":[{"criterion_id":"AC1","steps":["Open verifier-rubric.md and confirm sections exist for: execution steps, evidence format, pass/fail rules."]},{"criterion_id":"AC2","steps":["Verify the remediation protocol section covers: failure response, task creation, re-verification trigger."]},{"criterion_id":"AC3","steps":["Locate the loop-breaking threshold and confirm it is a specific integer value."]},{"criterion_id":"AC4","steps":["Verify an escalation section exists that references the Human Stakeholder role and defines when escalation occurs."]}],"binding_standard_ref":null,"assigned_to":null}
```

---

#### T007 â€” Author AGENTS.md

**File:** `.beads/backlog/tasks/T007.jsonl`

```jsonl
{"id":"T007","type":"task","version":1,"status":"ready","title":"Author AGENTS.md","purpose":"Define all agent roles with boundaries and handoff protocols so the multi-role system operates without ambiguity.","created_at":"2025-06-15T10:10:00Z","updated_at":"2025-06-15T10:10:00Z","parent_id":"S003","children":[],"dependencies":[],"run_id":"2025-06-15-edikt-bootstrap","tags":["agents","roles"],"notes":null,"scope":"Author AGENTS.md at repo root per Documentation Requirements Â§2. In scope: Orchestrator, Builder, Verifier, Council Member, Human Stakeholder â€” each with responsibilities, permissions, constraints, what they may NOT do. Handoff protocol, escalation rules, conflict resolution, role-to-session mapping. Out of scope: command specs (Doc 8).","inputs":[{"description":"Documentation Requirements Â§2 (AGENTS.md requirements)","path":null,"entity_id":null},{"description":"EDIKT Work Plan Â§3 (Execution Posture)","path":null,"entity_id":null}],"output_artifacts":[{"description":"AGENTS.md at repo root","path":"AGENTS.md"}],"acceptance_criteria":[{"id":"AC1","criterion":"AGENTS.md exists and defines at least 5 roles: Orchestrator, Builder, Verifier, Council Member, Human Stakeholder.","tsc_ref":null},{"id":"AC2","criterion":"Each role has sections for: responsibilities, permissions, constraints (what it may NOT do).","tsc_ref":null},{"id":"AC3","criterion":"Handoff protocol is defined with explicit inputs, outputs, and signals for each transition between roles.","tsc_ref":null},{"id":"AC4","criterion":"Escalation rules define when and how agents escalate to humans or other agents.","tsc_ref":null},{"id":"AC5","criterion":"Conflict resolution section addresses Builder vs. Verifier disagreements explicitly.","tsc_ref":null}],"verifier_recipe":[{"criterion_id":"AC1","steps":["Open AGENTS.md and verify all 5 roles are present as named sections."]},{"criterion_id":"AC2","steps":["For each role, verify subsections exist for responsibilities, permissions, and constraints/prohibitions."]},{"criterion_id":"AC3","steps":["Verify a handoff protocol section defines: inputs provided, outputs expected, and signals exchanged for each role transition."]},{"criterion_id":"AC4","steps":["Verify escalation rules exist with specific triggers and escalation targets."]},{"criterion_id":"AC5","steps":["Locate the conflict resolution section and verify it addresses the Builder-Verifier disagreement scenario."]}],"binding_standard_ref":null,"assigned_to":null}
```

---

#### T008 â€” Create Target State Template & Schema

**File:** `.beads/backlog/tasks/T008.jsonl`

```jsonl
{"id":"T008","type":"task","version":1,"status":"draft","title":"Create Target State Template & Schema","purpose":"Provide the standardized template and validation schema for the Target State governance artifact.","created_at":"2025-06-15T10:10:00Z","updated_at":"2025-06-15T10:10:00Z","parent_id":"S004","children":[],"dependencies":["T001"],"run_id":"2025-06-15-edikt-bootstrap","tags":["directive","artifacts","target-state"],"notes":null,"scope":"Create edikt/directive/templates/target-state.yml and edikt/directive/schemas/target-state.schema.yml per Artifact Schema Catalog (Doc 5) Â§3. In scope: all fields from Doc 5 Â§3.3, placeholder values in template, type/required constraints in schema. Out of scope: runtime instances (those go in runs/<run-id>/).","inputs":[{"description":"Artifact Schema Catalog Â§3 (Target State)","path":null,"entity_id":null},{"description":"Artifact Schema Catalog Â§2 (Common Fields)","path":null,"entity_id":null}],"output_artifacts":[{"description":"Target State YAML template","path":"edikt/directive/templates/target-state.yml"},{"description":"Target State validation schema","path":"edikt/directive/schemas/target-state.schema.yml"}],"acceptance_criteria":[{"id":"AC1","criterion":"edikt/directive/templates/target-state.yml exists and contains all fields from Doc 5 Â§3.3 with placeholder values.","tsc_ref":null},{"id":"AC2","criterion":"edikt/directive/schemas/target-state.schema.yml exists and defines type, required/optional, and constraints for every field.","tsc_ref":null},{"id":"AC3","criterion":"Template includes all common metadata fields from Doc 5 Â§2.","tsc_ref":null}],"verifier_recipe":[{"criterion_id":"AC1","steps":["Parse the template YAML. Confirm every field listed in Doc 5 Â§3.3 is present."]},{"criterion_id":"AC2","steps":["Parse the schema YAML. Verify each field has a type definition and required/optional designation."]},{"criterion_id":"AC3","steps":["Verify common fields (schema_version, run_id, governance_mode, created_at, updated_at, revision) are present in the template."]}],"binding_standard_ref":null,"assigned_to":null}
```

---

#### T009â€“T012 â€” Remaining Artifact Templates & Schemas

For brevity, T009â€“T012 follow the identical structure as T008 with substituted artifact names. Each task covers one artifact pair (template + schema):

**T009** â€” TSC Template & Schema (Doc 5 Â§4)
**T010** â€” Binding Standard Template & Schema (Doc 5 Â§5)
**T011** â€” Scope Changes Template & Schema (Doc 5 Â§6)
**T012** â€” Certification Template & Schema (Doc 5 Â§7)

**File:** `.beads/backlog/tasks/T009.jsonl`

```jsonl
{"id":"T009","type":"task","version":1,"status":"draft","title":"Create TSC Template & Schema","purpose":"Provide the standardized template and validation schema for the Target State Criteria artifact.","created_at":"2025-06-15T10:10:00Z","updated_at":"2025-06-15T10:10:00Z","parent_id":"S004","children":[],"dependencies":["T001"],"run_id":"2025-06-15-edikt-bootstrap","tags":["directive","artifacts","tsc"],"notes":null,"scope":"Create edikt/directive/templates/tsc.yml and edikt/directive/schemas/tsc.schema.yml per Doc 5 Â§4. In scope: all fields from Doc 5 Â§4.3, placeholder values in template, type/required constraints in schema.","inputs":[{"description":"Artifact Schema Catalog Â§4 (TSC)","path":null,"entity_id":null},{"description":"Artifact Schema Catalog Â§2 (Common Fields)","path":null,"entity_id":null}],"output_artifacts":[{"description":"TSC YAML template","path":"edikt/directive/templates/tsc.yml"},{"description":"TSC validation schema","path":"edikt/directive/schemas/tsc.schema.yml"}],"acceptance_criteria":[{"id":"AC1","criterion":"edikt/directive/templates/tsc.yml exists with all fields from Doc 5 Â§4.3 and common metadata fields.","tsc_ref":null},{"id":"AC2","criterion":"edikt/directive/schemas/tsc.schema.yml exists with type, required, and constraint definitions for every field.","tsc_ref":null}],"verifier_recipe":[{"criterion_id":"AC1","steps":["Parse template YAML. Confirm all Doc 5 Â§4.3 fields and Â§2 common fields are present."]},{"criterion_id":"AC2","steps":["Parse schema YAML. Verify each field has type and required/optional designation."]}],"binding_standard_ref":null,"assigned_to":null}
```

**File:** `.beads/backlog/tasks/T010.jsonl`

```jsonl
{"id":"T010","type":"task","version":1,"status":"draft","title":"Create Binding Standard Template & Schema","purpose":"Provide the standardized template and validation schema for the Binding Standard artifact.","created_at":"2025-06-15T10:10:00Z","updated_at":"2025-06-15T10:10:00Z","parent_id":"S004","children":[],"dependencies":["T001"],"run_id":"2025-06-15-edikt-bootstrap","tags":["directive","artifacts","binding-standard"],"notes":null,"scope":"Create edikt/directive/templates/binding-standard.yml and edikt/directive/schemas/binding-standard.schema.yml per Doc 5 Â§5.","inputs":[{"description":"Artifact Schema Catalog Â§5 (Binding Standard)","path":null,"entity_id":null},{"description":"Artifact Schema Catalog Â§2 (Common Fields)","path":null,"entity_id":null}],"output_artifacts":[{"description":"Binding Standard YAML template","path":"edikt/directive/templates/binding-standard.yml"},{"description":"Binding Standard validation schema","path":"edikt/directive/schemas/binding-standard.schema.yml"}],"acceptance_criteria":[{"id":"AC1","criterion":"edikt/directive/templates/binding-standard.yml exists with all fields from Doc 5 Â§5.3 and common metadata fields.","tsc_ref":null},{"id":"AC2","criterion":"edikt/directive/schemas/binding-standard.schema.yml exists with type, required, and constraint definitions for every field.","tsc_ref":null},{"id":"AC3","criterion":"Schema enforces the consistency constraint: every non-deferred TSC criterion must appear in at least one verification group (Doc 5 Â§5.3).","tsc_ref":null}],"verifier_recipe":[{"criterion_id":"AC1","steps":["Parse template YAML. Confirm all Doc 5 Â§5.3 fields and Â§2 common fields are present."]},{"criterion_id":"AC2","steps":["Parse schema YAML. Verify type and required/optional for each field."]},{"criterion_id":"AC3","steps":["Verify the schema includes a constraint or validation note requiring TSC coverage."]}],"binding_standard_ref":null,"assigned_to":null}
```

**File:** `.beads/backlog/tasks/T011.jsonl`

```jsonl
{"id":"T011","type":"task","version":1,"status":"draft","title":"Create Scope Changes Template & Schema","purpose":"Provide the standardized template and validation schema for the Scope Changes artifact.","created_at":"2025-06-15T10:10:00Z","updated_at":"2025-06-15T10:10:00Z","parent_id":"S004","children":[],"dependencies":["T001"],"run_id":"2025-06-15-edikt-bootstrap","tags":["directive","artifacts","scope-changes"],"notes":null,"scope":"Create edikt/directive/templates/scope-changes.yml and edikt/directive/schemas/scope-changes.schema.yml per Doc 5 Â§6.","inputs":[{"description":"Artifact Schema Catalog Â§6 (Scope Changes)","path":null,"entity_id":null},{"description":"Artifact Schema Catalog Â§2 (Common Fields)","path":null,"entity_id":null}],"output_artifacts":[{"description":"Scope Changes YAML template","path":"edikt/directive/templates/scope-changes.yml"},{"description":"Scope Changes validation schema","path":"edikt/directive/schemas/scope-changes.schema.yml"}],"acceptance_criteria":[{"id":"AC1","criterion":"edikt/directive/templates/scope-changes.yml exists with all fields from Doc 5 Â§6.3 and common metadata fields.","tsc_ref":null},{"id":"AC2","criterion":"edikt/directive/schemas/scope-changes.schema.yml exists with type, required, and constraint definitions for every field.","tsc_ref":null}],"verifier_recipe":[{"criterion_id":"AC1","steps":["Parse template YAML. Confirm all Doc 5 Â§6.3 fields and Â§2 common fields are present."]},{"criterion_id":"AC2","steps":["Parse schema YAML. Verify type and required/optional for each field."]}],"binding_standard_ref":null,"assigned_to":null}
```

**File:** `.beads/backlog/tasks/T012.jsonl`

```jsonl
{"id":"T012","type":"task","version":1,"status":"draft","title":"Create Certification Template & Schema","purpose":"Provide the standardized template and validation schema for the Certification artifact.","created_at":"2025-06-15T10:10:00Z","updated_at":"2025-06-15T10:10:00Z","parent_id":"S004","children":[],"dependencies":["T001"],"run_id":"2025-06-15-edikt-bootstrap","tags":["directive","artifacts","certification"],"notes":null,"scope":"Create edikt/directive/templates/certification.yml and edikt/directive/schemas/certification.schema.yml per Doc 5 Â§7.","inputs":[{"description":"Artifact Schema Catalog Â§7 (Certification)","path":null,"entity_id":null},{"description":"Artifact Schema Catalog Â§2 (Common Fields)","path":null,"entity_id":null}],"output_artifacts":[{"description":"Certification YAML template","path":"edikt/directive/templates/certification.yml"},{"description":"Certification validation schema","path":"edikt/directive/schemas/certification.schema.yml"}],"acceptance_criteria":[{"id":"AC1","criterion":"edikt/directive/templates/certification.yml exists with all fields from Doc 5 Â§7.3 and common metadata fields.","tsc_ref":null},{"id":"AC2","criterion":"edikt/directive/schemas/certification.schema.yml exists with type, required, and constraint definitions for every field.","tsc_ref":null}],"verifier_recipe":[{"criterion_id":"AC1","steps":["Parse template YAML. Confirm all Doc 5 Â§7.3 fields and Â§2 common fields are present."]},{"criterion_id":"AC2","steps":["Parse schema YAML. Verify type and required/optional for each field."]}],"binding_standard_ref":null,"assigned_to":null}
```

---

#### T013 â€” Author Directive Phase Model

**File:** `.beads/backlog/tasks/T013.jsonl`

```jsonl
{"id":"T013","type":"task","version":1,"status":"draft","title":"Author Directive Phase Model","purpose":"Define the phase-based state machine that governs the lifecycle of every governed run.","created_at":"2025-06-15T10:10:00Z","updated_at":"2025-06-15T10:10:00Z","parent_id":"S005","children":[],"dependencies":["T004","T005","T008","T009","T010","T011","T012"],"run_id":"2025-06-15-edikt-bootstrap","tags":["directive","phases"],"notes":null,"scope":"Author edikt/directive/phase-model.md per Directive Phase Model (Doc 6). In scope: all 7 phases (Observe, Think, Plan, Build, Execute, Verify, Learn), entry/exit criteria for each, responsible roles, produced/consumed artifacts, phase-artifact matrix, Outer Loop and Inner Loop definitions. Out of scope: command specs (Doc 8).","inputs":[{"description":"Directive Phase Model (Doc 6) full spec","path":null,"entity_id":null},{"description":"DoR (T004 output)","path":"governance/standards/dor.md","entity_id":"T004"},{"description":"DoD (T005 output)","path":"governance/standards/dod.md","entity_id":"T005"},{"description":"Artifact templates (T008â€“T012 outputs)","path":"edikt/directive/templates/","entity_id":null}],"output_artifacts":[{"description":"Directive Phase Model document","path":"edikt/directive/phase-model.md"}],"acceptance_criteria":[{"id":"AC1","criterion":"edikt/directive/phase-model.md exists and defines all 7 phases: Observe, Think, Plan, Build, Execute, Verify, Learn.","tsc_ref":null},{"id":"AC2","criterion":"Each phase has: entry criteria (numbered), exit criteria (numbered), responsible role, activities list, and consumed/produced artifacts.","tsc_ref":null},{"id":"AC3","criterion":"Phase-artifact matrix exists showing which phases produce and consume each governance artifact.","tsc_ref":null},{"id":"AC4","criterion":"Outer Loop (strategic alignment) and Inner Loop (execution cycle) are defined with their interaction points.","tsc_ref":null},{"id":"AC5","criterion":"Governance mode applicability (light vs. full) is specified for each phase.","tsc_ref":null}],"verifier_recipe":[{"criterion_id":"AC1","steps":["Open phase-model.md and verify all 7 phases are present as named sections."]},{"criterion_id":"AC2","steps":["For each phase, verify subsections for entry criteria, exit criteria, responsible role, activities, and artifacts."]},{"criterion_id":"AC3","steps":["Locate the phase-artifact matrix and verify it covers all 5 governance artifacts across all 7 phases."]},{"criterion_id":"AC4","steps":["Verify Outer Loop and Inner Loop sections exist with defined interaction points (e.g., Outer Loop checkpoints before Think and Plan)."]},{"criterion_id":"AC5","steps":["Verify each phase indicates which governance modes (light, full, both) it applies to."]}],"binding_standard_ref":null,"assigned_to":null}
```

---

#### T014 â€” Create Council Definition Schema

**File:** `.beads/backlog/tasks/T014.jsonl`

```jsonl
{"id":"T014","type":"task","version":1,"status":"draft","title":"Create Council Definition Schema","purpose":"Define the council.yml schema so councils are pluggable and machine-parseable.","created_at":"2025-06-15T10:10:00Z","updated_at":"2025-06-15T10:10:00Z","parent_id":"S006","children":[],"dependencies":["T007","T001"],"run_id":"2025-06-15-edikt-bootstrap","tags":["deliberation","councils","schema"],"notes":null,"scope":"Create the council.yml schema definition per Council Module Spec (Doc 7). In scope: council name, purpose, composition rules, persona references, constraints, invocation conditions. Out of scope: persona schemas (T015), workflow definitions (S007).","inputs":[{"description":"Council Module Spec (Doc 7) â€” council definition section","path":null,"entity_id":null},{"description":"AGENTS.md (T007 output) â€” Council Member role definition","path":"AGENTS.md","entity_id":"T007"}],"output_artifacts":[{"description":"Council definition schema documentation","path":"edikt/deliberation/councils/README.md"}],"acceptance_criteria":[{"id":"AC1","criterion":"A README.md in edikt/deliberation/councils/ defines the council.yml schema with all required and optional fields, types, and constraints.","tsc_ref":null},{"id":"AC2","criterion":"Schema defines: council name, purpose, persona references, composition rules, tension pairs, boundaries, and invocation conditions.","tsc_ref":null},{"id":"AC3","criterion":"A populated example council.yml is included that validates against the schema.","tsc_ref":null}],"verifier_recipe":[{"criterion_id":"AC1","steps":["Open README.md and confirm all fields have type definitions and required/optional designations."]},{"criterion_id":"AC2","steps":["Verify each of the listed fields (name, purpose, personas, composition rules, tensions, boundaries, invocation conditions) is present in the schema."]},{"criterion_id":"AC3","steps":["Verify the example council.yml parses as valid YAML and contains all required fields."]}],"binding_standard_ref":null,"assigned_to":null}
```

---

#### T015 â€” Create Persona Definition Schema

**File:** `.beads/backlog/tasks/T015.jsonl`

```jsonl
{"id":"T015","type":"task","version":1,"status":"draft","title":"Create Persona Definition Schema","purpose":"Define the persona YAML schema so council personas are standardized and composable.","created_at":"2025-06-15T10:10:00Z","updated_at":"2025-06-15T10:10:00Z","parent_id":"S006","children":[],"dependencies":["T014"],"run_id":"2025-06-15-edikt-bootstrap","tags":["deliberation","personas","schema"],"notes":null,"scope":"Define the persona YAML schema per Doc 7. In scope: persona name, decision lens, expertise areas, biases, tension pairs, boundaries. Out of scope: individual persona content (created when councils are instantiated).","inputs":[{"description":"Council Module Spec (Doc 7) â€” persona definition section","path":null,"entity_id":null},{"description":"Council schema (T014 output)","path":"edikt/deliberation/councils/README.md","entity_id":"T014"}],"output_artifacts":[{"description":"Persona schema documentation appended to councils README or separate file","path":"edikt/deliberation/councils/README.md"}],"acceptance_criteria":[{"id":"AC1","criterion":"Persona schema defines: name, decision_lens, expertise, known_biases, tension_pairs, boundaries â€” all with types and constraints.","tsc_ref":null},{"id":"AC2","criterion":"A populated example persona YAML is included.","tsc_ref":null}],"verifier_recipe":[{"criterion_id":"AC1","steps":["Verify persona schema section lists all required fields with types."]},{"criterion_id":"AC2","steps":["Verify the example persona YAML parses and contains all required fields."]}],"binding_standard_ref":null,"assigned_to":null}
```

---

#### T016 â€” Author Routing Table

**File:** `.beads/backlog/tasks/T016.jsonl`

```jsonl
{"id":"T016","type":"task","version":1,"status":"draft","title":"Author Routing Table","purpose":"Define rules for selecting the correct council and workflow for a given decision type.","created_at":"2025-06-15T10:10:00Z","updated_at":"2025-06-15T10:10:00Z","parent_id":"S006","children":[],"dependencies":["T014"],"run_id":"2025-06-15-edikt-bootstrap","tags":["deliberation","routing"],"notes":null,"scope":"Create edikt/deliberation/workflows/routing-table.yml per Doc 7. In scope: decision type â†’ council + workflow mapping, selection criteria, fallback rules.","inputs":[{"description":"Council Module Spec (Doc 7) â€” routing section","path":null,"entity_id":null}],"output_artifacts":[{"description":"Routing table YAML","path":"edikt/deliberation/workflows/routing-table.yml"}],"acceptance_criteria":[{"id":"AC1","criterion":"routing-table.yml exists and maps at least 5 decision types to council + workflow combinations.","tsc_ref":null},{"id":"AC2","criterion":"Each routing entry specifies: decision_type, council_ref, workflow_ref, and selection_criteria.","tsc_ref":null},{"id":"AC3","criterion":"A fallback/default route is defined for unmatched decision types.","tsc_ref":null}],"verifier_recipe":[{"criterion_id":"AC1","steps":["Parse routing-table.yml and count distinct decision_type entries. Verify â‰¥5."]},{"criterion_id":"AC2","steps":["For each entry, verify fields: decision_type, council_ref, workflow_ref, selection_criteria."]},{"criterion_id":"AC3","steps":["Verify a default/fallback entry exists for unmatched types."]}],"binding_standard_ref":null,"assigned_to":null}
```

---

#### T017â€“T021 â€” Workflow Definitions

All five workflow tasks follow the same pattern. Each creates a single workflow YAML file in `edikt/deliberation/workflows/`.

**File:** `.beads/backlog/tasks/T017.jsonl`

```jsonl
{"id":"T017","type":"task","version":1,"status":"draft","title":"Create Quick Check Workflow","purpose":"Define the lightweight deliberation workflow for low-stakes, fast decisions.","created_at":"2025-06-15T10:10:00Z","updated_at":"2025-06-15T10:10:00Z","parent_id":"S007","children":[],"dependencies":["T014"],"run_id":"2025-06-15-edikt-bootstrap","tags":["deliberation","workflows","quick-check"],"notes":null,"scope":"Create edikt/deliberation/workflows/quick-check.yml per Doc 7. In scope: workflow phases, participant roles, time constraints, output format, verdict criteria.","inputs":[{"description":"Council Module Spec (Doc 7) â€” Quick Check workflow section","path":null,"entity_id":null}],"output_artifacts":[{"description":"Quick Check workflow definition","path":"edikt/deliberation/workflows/quick-check.yml"}],"acceptance_criteria":[{"id":"AC1","criterion":"quick-check.yml exists and defines: phases (with names and durations), participant_roles, output_format, and verdict_criteria.","tsc_ref":null},{"id":"AC2","criterion":"Workflow is machine-parseable as valid YAML with consistent field naming.","tsc_ref":null}],"verifier_recipe":[{"criterion_id":"AC1","steps":["Parse YAML and verify fields: phases, participant_roles, output_format, verdict_criteria all exist."]},{"criterion_id":"AC2","steps":["YAML lint passes with no errors."]}],"binding_standard_ref":null,"assigned_to":null}
```

**File:** `.beads/backlog/tasks/T018.jsonl`

```jsonl
{"id":"T018","type":"task","version":1,"status":"draft","title":"Create Full Debate Workflow","purpose":"Define the comprehensive deliberation workflow for complex, high-stakes decisions.","created_at":"2025-06-15T10:10:00Z","updated_at":"2025-06-15T10:10:00Z","parent_id":"S007","children":[],"dependencies":["T014"],"run_id":"2025-06-15-edikt-bootstrap","tags":["deliberation","workflows","full-debate"],"notes":null,"scope":"Create edikt/deliberation/workflows/full-debate.yml per Doc 7. In scope: multi-round debate phases, dissent recording, scoring/voting mechanics, output format with verdict and dissent log.","inputs":[{"description":"Council Module Spec (Doc 7) â€” Full Debate workflow section","path":null,"entity_id":null}],"output_artifacts":[{"description":"Full Debate workflow definition","path":"edikt/deliberation/workflows/full-debate.yml"}],"acceptance_criteria":[{"id":"AC1","criterion":"full-debate.yml exists and defines: multi-round phases, dissent_recording rules, scoring_mechanics, output_format with verdict and dissent_log.","tsc_ref":null},{"id":"AC2","criterion":"Workflow is machine-parseable as valid YAML.","tsc_ref":null}],"verifier_recipe":[{"criterion_id":"AC1","steps":["Parse YAML. Verify phases include multiple rounds, dissent recording, scoring, and output format fields."]},{"criterion_id":"AC2","steps":["YAML lint passes."]}],"binding_standard_ref":null,"assigned_to":null}
```

**File:** `.beads/backlog/tasks/T019.jsonl`

```jsonl
{"id":"T019","type":"task","version":1,"status":"draft","title":"Create Option Evaluation Workflow","purpose":"Define the weighted matrix scoring workflow for comparing discrete options.","created_at":"2025-06-15T10:10:00Z","updated_at":"2025-06-15T10:10:00Z","parent_id":"S007","children":[],"dependencies":["T014"],"run_id":"2025-06-15-edikt-bootstrap","tags":["deliberation","workflows","option-evaluation"],"notes":null,"scope":"Create edikt/deliberation/workflows/option-evaluation.yml per Doc 7. In scope: criteria definition phase, weight assignment, per-option scoring, aggregation rules, output format.","inputs":[{"description":"Council Module Spec (Doc 7) â€” Option Evaluation workflow section","path":null,"entity_id":null}],"output_artifacts":[{"description":"Option Evaluation workflow definition","path":"edikt/deliberation/workflows/option-evaluation.yml"}],"acceptance_criteria":[{"id":"AC1","criterion":"option-evaluation.yml exists and defines: criteria_definition, weight_assignment, scoring_phases, aggregation_rules, output_format.","tsc_ref":null},{"id":"AC2","criterion":"Workflow is machine-parseable as valid YAML.","tsc_ref":null}],"verifier_recipe":[{"criterion_id":"AC1","steps":["Parse YAML. Verify all five field groups exist."]},{"criterion_id":"AC2","steps":["YAML lint passes."]}],"binding_standard_ref":null,"assigned_to":null}
```

**File:** `.beads/backlog/tasks/T020.jsonl`

```jsonl
{"id":"T020","type":"task","version":1,"status":"draft","title":"Create Design Review Workflow","purpose":"Define the structured review workflow for evaluating technical design decisions.","created_at":"2025-06-15T10:10:00Z","updated_at":"2025-06-15T10:10:00Z","parent_id":"S007","children":[],"dependencies":["T014"],"run_id":"2025-06-15-edikt-bootstrap","tags":["deliberation","workflows","design-review"],"notes":null,"scope":"Create edikt/deliberation/workflows/design-review.yml per Doc 7. In scope: presentation phase, critique rounds, concern prioritization, verdict format.","inputs":[{"description":"Council Module Spec (Doc 7) â€” Design Review workflow section","path":null,"entity_id":null}],"output_artifacts":[{"description":"Design Review workflow definition","path":"edikt/deliberation/workflows/design-review.yml"}],"acceptance_criteria":[{"id":"AC1","criterion":"design-review.yml exists and defines: presentation_phase, critique_rounds, concern_prioritization, verdict_format.","tsc_ref":null},{"id":"AC2","criterion":"Workflow is machine-parseable as valid YAML.","tsc_ref":null}],"verifier_recipe":[{"criterion_id":"AC1","steps":["Parse YAML. Verify all four field groups exist."]},{"criterion_id":"AC2","steps":["YAML lint passes."]}],"binding_standard_ref":null,"assigned_to":null}
```

**File:** `.beads/backlog/tasks/T021.jsonl`

```jsonl
{"id":"T021","type":"task","version":1,"status":"draft","title":"Create Risk Assessment Workflow","purpose":"Define the workflow for structured identification and evaluation of project risks.","created_at":"2025-06-15T10:10:00Z","updated_at":"2025-06-15T10:10:00Z","parent_id":"S007","children":[],"dependencies":["T014"],"run_id":"2025-06-15-edikt-bootstrap","tags":["deliberation","workflows","risk-assessment"],"notes":null,"scope":"Create edikt/deliberation/workflows/risk-assessment.yml per Doc 7. In scope: risk identification phase, impact/likelihood scoring, mitigation strategy generation, risk register output format.","inputs":[{"description":"Council Module Spec (Doc 7) â€” Risk Assessment workflow section","path":null,"entity_id":null}],"output_artifacts":[{"description":"Risk Assessment workflow definition","path":"edikt/deliberation/workflows/risk-assessment.yml"}],"acceptance_criteria":[{"id":"AC1","criterion":"risk-assessment.yml exists and defines: risk_identification, impact_likelihood_scoring, mitigation_strategies, output_format (risk register).","tsc_ref":null},{"id":"AC2","criterion":"Workflow is machine-parseable as valid YAML.","tsc_ref":null}],"verifier_recipe":[{"criterion_id":"AC1","steps":["Parse YAML. Verify all four field groups exist."]},{"criterion_id":"AC2","steps":["YAML lint passes."]}],"binding_standard_ref":null,"assigned_to":null}
```

---

#### T022 â€” Author Beads Schema Definition

**File:** `.beads/backlog/tasks/T022.jsonl`

```jsonl
{"id":"T022","type":"task","version":1,"status":"draft","title":"Author Beads Schema Definition","purpose":"Define entity schemas, lifecycle rules, and relationship model for the Beads file-backed work tracking system.","created_at":"2025-06-15T10:10:00Z","updated_at":"2025-06-15T10:10:00Z","parent_id":"S008","children":[],"dependencies":["T001"],"run_id":"2025-06-15-edikt-bootstrap","tags":["memory","beads","schema"],"notes":null,"scope":"Author edikt/memory/beads-schema.md per Beads v0 Schema (Doc 4). In scope: entity types (Epic, Story, Task, Subtask), ID scheme, lifecycle states and transitions, field schemas, record format (JSONL), file organization, parent-child relationship model, example records. Out of scope: compaction protocol (T023), templates (T024).","inputs":[{"description":"Beads v0 Schema (Doc 4) full spec","path":null,"entity_id":null},{"description":"Repo Scaffold Spec Â§3.2 (.beads/ directory)","path":null,"entity_id":null}],"output_artifacts":[{"description":"Beads schema definition document","path":"edikt/memory/beads-schema.md"}],"acceptance_criteria":[{"id":"AC1","criterion":"edikt/memory/beads-schema.md exists and defines all 4 entity types with their field schemas (common, work, scope, resolution, failure fields).","tsc_ref":null},{"id":"AC2","criterion":"Lifecycle states (draft, ready, in_progress, in_review, done, failed, blocked) are defined with valid transition rules.","tsc_ref":null},{"id":"AC3","criterion":"Parent-child invariants (PC1â€“PC5) are defined and enforceable.","tsc_ref":null},{"id":"AC4","criterion":"Example JSONL records are provided for all 4 entity types.","tsc_ref":null},{"id":"AC5","criterion":"DoR and DoD cross-reference table maps Beads fields to governance conditions.","tsc_ref":null}],"verifier_recipe":[{"criterion_id":"AC1","steps":["Verify all 4 entity types are present with field tables covering all schema sections from Doc 4 Â§5."]},{"criterion_id":"AC2","steps":["Verify lifecycle state definitions and transition diagram/table match Doc 4 Â§4."]},{"criterion_id":"AC3","steps":["Verify invariants PC1â€“PC5 are listed with descriptions."]},{"criterion_id":"AC4","steps":["Verify example JSONL records exist for epic, story, task, and subtask."]},{"criterion_id":"AC5","steps":["Verify cross-reference tables for DoR (R1â€“R9) and DoD (D1â€“D7) exist per Doc 4 Â§12."]}],"binding_standard_ref":null,"assigned_to":null}
```

---

#### T023 â€” Author Compaction Protocol

**File:** `.beads/backlog/tasks/T023.jsonl`

```jsonl
{"id":"T023","type":"task","version":1,"status":"draft","title":"Author Compaction Protocol","purpose":"Define when and how completed work items are summarized to prevent context bloat while preserving audit trails.","created_at":"2025-06-15T10:10:00Z","updated_at":"2025-06-15T10:10:00Z","parent_id":"S008","children":[],"dependencies":["T022"],"run_id":"2025-06-15-edikt-bootstrap","tags":["memory","beads","compaction"],"notes":null,"scope":"Author edikt/memory/compaction-protocol.md per Doc 4 Â§11. In scope: compaction triggers, candidacy criteria, snapshot output format, post-compaction cleanup, history reconstruction path.","inputs":[{"description":"Beads v0 Schema (Doc 4) Â§11 (Compaction Protocol)","path":null,"entity_id":null},{"description":"Beads schema definition (T022 output)","path":"edikt/memory/beads-schema.md","entity_id":"T022"}],"output_artifacts":[{"description":"Compaction protocol document","path":"edikt/memory/compaction-protocol.md"}],"acceptance_criteria":[{"id":"AC1","criterion":"edikt/memory/compaction-protocol.md exists and defines: compaction triggers, candidacy criteria, snapshot format, cleanup rules, reconstruction path.","tsc_ref":null},{"id":"AC2","criterion":"Snapshot record fields are defined with types and descriptions matching Doc 4 Â§11.2.","tsc_ref":null},{"id":"AC3","criterion":"Reconstruction path describes how to recover full history from: compaction summary, verification event refs, and Git history.","tsc_ref":null}],"verifier_recipe":[{"criterion_id":"AC1","steps":["Open compaction-protocol.md and verify all 5 required sections are present."]},{"criterion_id":"AC2","steps":["Verify snapshot fields match Doc 4 Â§11.2 table."]},{"criterion_id":"AC3","steps":["Verify reconstruction section describes 3 recovery methods: summary read, event ref follow, git history."]}],"binding_standard_ref":null,"assigned_to":null}
```

---

#### T024 â€” Create Beads Entity Templates

**File:** `.beads/backlog/tasks/T024.jsonl`

```jsonl
{"id":"T024","type":"task","version":1,"status":"draft","title":"Create Beads Entity Templates","purpose":"Provide blank JSONL templates so agents can create new work items by copying and populating a template.","created_at":"2025-06-15T10:10:00Z","updated_at":"2025-06-15T10:10:00Z","parent_id":"S008","children":[],"dependencies":["T022"],"run_id":"2025-06-15-edikt-bootstrap","tags":["memory","beads","templates"],"notes":null,"scope":"Create 4 template files in .beads/templates/ per Doc 4 Â§7.1. Each template contains a single JSONL line with all fields for its entity type set to placeholder values.","inputs":[{"description":"Beads schema definition (T022 output)","path":"edikt/memory/beads-schema.md","entity_id":"T022"}],"output_artifacts":[{"description":"Epic entity template","path":".beads/templates/epic.jsonl"},{"description":"Story entity template","path":".beads/templates/story.jsonl"},{"description":"Task entity template","path":".beads/templates/task.jsonl"},{"description":"Subtask entity template","path":".beads/templates/subtask.jsonl"}],"acceptance_criteria":[{"id":"AC1","criterion":"All 4 template files exist in .beads/templates/ with names: epic.jsonl, story.jsonl, task.jsonl, subtask.jsonl.","tsc_ref":null},{"id":"AC2","criterion":"Each template contains exactly one JSONL line with all required fields for its entity type populated with placeholder values.","tsc_ref":null},{"id":"AC3","criterion":"Templates parse as valid JSON.","tsc_ref":null}],"verifier_recipe":[{"criterion_id":"AC1","steps":["List files in .beads/templates/ and verify all 4 are present."]},{"criterion_id":"AC2","steps":["For each template, parse the JSONL line and verify all required fields from the corresponding schema section are present."]},{"criterion_id":"AC3","steps":["Run JSON parse on each template line and confirm no parse errors."]}],"binding_standard_ref":null,"assigned_to":null}
```

---

#### T025 â€” Author Trace Taxonomy

**File:** `.beads/backlog/tasks/T025.jsonl`

```jsonl
{"id":"T025","type":"task","version":1,"status":"draft","title":"Author Trace Taxonomy","purpose":"Define the tag set and allowed values for all observability traces so events are consistently categorized.","created_at":"2025-06-15T10:10:00Z","updated_at":"2025-06-15T10:10:00Z","parent_id":"S009","children":[],"dependencies":["T001","T013"],"run_id":"2025-06-15-edikt-bootstrap","tags":["observability","taxonomy"],"notes":null,"scope":"Author edikt/observability/trace-taxonomy.yml per Observability Spec (Doc 9). In scope: tag definitions (mode, phase, council, workflow, run_id), allowed values per tag, tag combination rules.","inputs":[{"description":"Observability Spec (Doc 9) â€” trace taxonomy section","path":null,"entity_id":null},{"description":"Phase Model (T013 output) â€” phase names for tag values","path":"edikt/directive/phase-model.md","entity_id":"T013"}],"output_artifacts":[{"description":"Trace taxonomy YAML","path":"edikt/observability/trace-taxonomy.yml"}],"acceptance_criteria":[{"id":"AC1","criterion":"edikt/observability/trace-taxonomy.yml exists and defines at least 5 trace tags: mode, phase, council, workflow, run_id.","tsc_ref":null},{"id":"AC2","criterion":"Each tag has: name, description, type, and enumerated allowed_values (where applicable).","tsc_ref":null},{"id":"AC3","criterion":"Phase tag allowed values match the phase names defined in the Directive Phase Model.","tsc_ref":null}],"verifier_recipe":[{"criterion_id":"AC1","steps":["Parse YAML and count distinct tag definitions. Verify â‰¥5."]},{"criterion_id":"AC2","steps":["For each tag, verify fields: name, description, type, allowed_values."]},{"criterion_id":"AC3","steps":["Cross-reference phase tag values against T013 output phase names."]}],"binding_standard_ref":null,"assigned_to":null}
```

---

#### T026 â€” Create Event Schemas

**File:** `.beads/backlog/tasks/T026.jsonl`

```jsonl
{"id":"T026","type":"task","version":1,"status":"draft","title":"Create Event Schemas","purpose":"Define JSONL schemas for all 7 event types so event logs are structured and machine-parseable.","created_at":"2025-06-15T10:10:00Z","updated_at":"2025-06-15T10:10:00Z","parent_id":"S009","children":[],"dependencies":["T025","T008","T009","T010","T011","T012"],"run_id":"2025-06-15-edikt-bootstrap","tags":["observability","events","schemas"],"notes":null,"scope":"Create 7 event schema files in edikt/observability/event-schemas/ per Doc 9. Event types: phase-transition, tsc-change, scope-change, council-round, council-verdict, verify-result, certification-issued.","inputs":[{"description":"Observability Spec (Doc 9) â€” event schema sections","path":null,"entity_id":null},{"description":"Trace taxonomy (T025 output)","path":"edikt/observability/trace-taxonomy.yml","entity_id":"T025"},{"description":"Artifact schemas (T008â€“T012 outputs) â€” for field references","path":"edikt/directive/schemas/","entity_id":null}],"output_artifacts":[{"description":"Phase transition event schema","path":"edikt/observability/event-schemas/phase-transition.schema.yml"},{"description":"TSC change event schema","path":"edikt/observability/event-schemas/tsc-change.schema.yml"},{"description":"Scope change event schema","path":"edikt/observability/event-schemas/scope-change.schema.yml"},{"description":"Council round event schema","path":"edikt/observability/event-schemas/council-round.schema.yml"},{"description":"Council verdict event schema","path":"edikt/observability/event-schemas/council-verdict.schema.yml"},{"description":"Verify result event schema","path":"edikt/observability/event-schemas/verify-result.schema.yml"},{"description":"Certification issued event schema","path":"edikt/observability/event-schemas/certification-issued.schema.yml"}],"acceptance_criteria":[{"id":"AC1","criterion":"All 7 schema files exist in edikt/observability/event-schemas/.","tsc_ref":null},{"id":"AC2","criterion":"Each schema defines: event_type, timestamp, run_id, and event-specific required fields with types.","tsc_ref":null},{"id":"AC3","criterion":"Each schema includes a populated JSONL example record.","tsc_ref":null}],"verifier_recipe":[{"criterion_id":"AC1","steps":["List files in event-schemas/ and verify all 7 are present."]},{"criterion_id":"AC2","steps":["For each schema, verify the required common fields (event_type, timestamp, run_id) plus event-specific fields are defined."]},{"criterion_id":"AC3","steps":["For each schema, verify an example JSONL record is included and parses as valid JSON."]}],"binding_standard_ref":null,"assigned_to":null}
```

---

#### T027 â€” Author Redaction Policy

**File:** `.beads/backlog/tasks/T027.jsonl`

```jsonl
{"id":"T027","type":"task","version":1,"status":"draft","title":"Author Redaction Policy","purpose":"Define what must never be logged to prevent sensitive data from entering audit trails.","created_at":"2025-06-15T10:10:00Z","updated_at":"2025-06-15T10:10:00Z","parent_id":"S009","children":[],"dependencies":["T025"],"run_id":"2025-06-15-edikt-bootstrap","tags":["observability","security","redaction"],"notes":null,"scope":"Author edikt/observability/redaction-policy.md per Doc 9. In scope: never-log rules (tokens, credentials, secrets, service-token headers), sensitive document handling (references + hashes), Cloudflare Access token exclusion.","inputs":[{"description":"Observability Spec (Doc 9) â€” redaction policy section","path":null,"entity_id":null},{"description":"EDIKT Work Plan Â§10.3 (Redaction / Never-Log Policy)","path":null,"entity_id":null}],"output_artifacts":[{"description":"Redaction policy document","path":"edikt/observability/redaction-policy.md"}],"acceptance_criteria":[{"id":"AC1","criterion":"edikt/observability/redaction-policy.md exists and lists specific categories of data that must never be logged.","tsc_ref":null},{"id":"AC2","criterion":"Policy explicitly addresses: API tokens, credentials, secrets, service-token headers, Cloudflare Access tokens.","tsc_ref":null},{"id":"AC3","criterion":"Policy defines the alternative handling for sensitive references: store hashes or path references instead of raw content.","tsc_ref":null}],"verifier_recipe":[{"criterion_id":"AC1","steps":["Open redaction-policy.md and verify a never-log list exists with specific data categories."]},{"criterion_id":"AC2","steps":["Verify each of the 5 sensitive data types is explicitly named."]},{"criterion_id":"AC3","steps":["Verify alternative handling guidance is provided (hashes, references)."]}],"binding_standard_ref":null,"assigned_to":null}
```

---

#### T028â€“T035 â€” Command Spec Authoring

Each command spec task follows the same structure. All produce Markdown files in `commands/`.

**File:** `.beads/backlog/tasks/T028.jsonl`

```jsonl
{"id":"T028","type":"task","version":1,"status":"draft","title":"Author edikt:start Command Spec","purpose":"Define the command that initializes governed runs so agents have a standardized entry point.","created_at":"2025-06-15T10:10:00Z","updated_at":"2025-06-15T10:10:00Z","parent_id":"S010","children":[],"dependencies":["T001","T013"],"run_id":"2025-06-15-edikt-bootstrap","tags":["commands","edikt-start"],"notes":null,"scope":"Author commands/edikt-start.md per Command Catalog (Doc 8) Â§2.1. In scope: intent, parameters, preconditions, produced artifacts, postconditions, failure modes, stop conditions, idempotency.","inputs":[{"description":"Command Catalog (Doc 8) Â§2.1","path":null,"entity_id":null},{"description":"Phase Model (T013 output)","path":"edikt/directive/phase-model.md","entity_id":"T013"},{"description":"Repo Scaffold Spec (Doc 1) Â§6","path":null,"entity_id":null}],"output_artifacts":[{"description":"edikt:start command specification","path":"commands/edikt-start.md"}],"acceptance_criteria":[{"id":"AC1","criterion":"commands/edikt-start.md exists and contains all sections: intent, parameters, preconditions, produced artifacts, postconditions, failure modes, stop conditions, idempotency.","tsc_ref":null},{"id":"AC2","criterion":"Parameters table defines run_id, governance_mode, intent, and scaffold_repo with types and defaults.","tsc_ref":null},{"id":"AC3","criterion":"Postconditions are consistent with Directive Phase Model entry criteria for the Observe phase.","tsc_ref":null}],"verifier_recipe":[{"criterion_id":"AC1","steps":["Open edikt-start.md and verify all 8 required sections are present."]},{"criterion_id":"AC2","steps":["Verify parameters table lists all 4 parameters with type, required, and default columns."]},{"criterion_id":"AC3","steps":["Cross-reference postconditions with T013 Observe phase entry criteria."]}],"binding_standard_ref":null,"assigned_to":null}
```

**Files:** `.beads/backlog/tasks/T029.jsonl` through `.beads/backlog/tasks/T035.jsonl`

```jsonl
{"id":"T029","type":"task","version":1,"status":"draft","title":"Author edikt:tsc Command Spec","purpose":"Define the command that extracts Target State Criteria from the Target State artifact.","created_at":"2025-06-15T10:10:00Z","updated_at":"2025-06-15T10:10:00Z","parent_id":"S010","children":[],"dependencies":["T009","T013"],"run_id":"2025-06-15-edikt-bootstrap","tags":["commands","edikt-tsc"],"notes":null,"scope":"Author commands/edikt-tsc.md per Doc 8 Â§2.2.","inputs":[{"description":"Command Catalog (Doc 8) Â§2.2","path":null,"entity_id":null}],"output_artifacts":[{"description":"edikt:tsc command specification","path":"commands/edikt-tsc.md"}],"acceptance_criteria":[{"id":"AC1","criterion":"commands/edikt-tsc.md exists with all 8 required command spec sections.","tsc_ref":null},{"id":"AC2","criterion":"Preconditions reference the Target State completeness check per Doc 5 Â§3.3.","tsc_ref":null}],"verifier_recipe":[{"criterion_id":"AC1","steps":["Verify all 8 sections present."]},{"criterion_id":"AC2","steps":["Verify preconditions reference Target State schema validation."]}],"binding_standard_ref":null,"assigned_to":null}
```

```jsonl
{"id":"T030","type":"task","version":1,"status":"draft","title":"Author edikt:bind Command Spec","purpose":"Define the command that derives the Binding Standard from TSC.","created_at":"2025-06-15T10:10:00Z","updated_at":"2025-06-15T10:10:00Z","parent_id":"S010","children":[],"dependencies":["T010","T013"],"run_id":"2025-06-15-edikt-bootstrap","tags":["commands","edikt-bind"],"notes":null,"scope":"Author commands/edikt-bind.md per Doc 8 Â§2.3.","inputs":[{"description":"Command Catalog (Doc 8) Â§2.3","path":null,"entity_id":null}],"output_artifacts":[{"description":"edikt:bind command specification","path":"commands/edikt-bind.md"}],"acceptance_criteria":[{"id":"AC1","criterion":"commands/edikt-bind.md exists with all 8 required command spec sections.","tsc_ref":null},{"id":"AC2","criterion":"Postconditions enforce the consistency constraint: every non-deferred TSC criterion covered by a verification group.","tsc_ref":null}],"verifier_recipe":[{"criterion_id":"AC1","steps":["Verify all 8 sections present."]},{"criterion_id":"AC2","steps":["Verify postconditions include the TSC coverage constraint."]}],"binding_standard_ref":null,"assigned_to":null}
```

```jsonl
{"id":"T031","type":"task","version":1,"status":"draft","title":"Author edikt:plan Command Spec","purpose":"Define the command that decomposes TSC into an executable Beads backlog.","created_at":"2025-06-15T10:10:00Z","updated_at":"2025-06-15T10:10:00Z","parent_id":"S010","children":[],"dependencies":["T022","T013"],"run_id":"2025-06-15-edikt-bootstrap","tags":["commands","edikt-plan"],"notes":null,"scope":"Author commands/edikt-plan.md per Doc 8 Â§2.4.","inputs":[{"description":"Command Catalog (Doc 8) Â§2.4","path":null,"entity_id":null}],"output_artifacts":[{"description":"edikt:plan command specification","path":"commands/edikt-plan.md"}],"acceptance_criteria":[{"id":"AC1","criterion":"commands/edikt-plan.md exists with all 8 required command spec sections.","tsc_ref":null},{"id":"AC2","criterion":"Postconditions require all tasks to meet DoR and the dependency graph to be acyclic.","tsc_ref":null}],"verifier_recipe":[{"criterion_id":"AC1","steps":["Verify all 8 sections present."]},{"criterion_id":"AC2","steps":["Verify postconditions reference DoR validation and acyclic dependency check."]}],"binding_standard_ref":null,"assigned_to":null}
```

```jsonl
{"id":"T032","type":"task","version":1,"status":"draft","title":"Author edikt:council Command Spec","purpose":"Define the command that invokes a council workflow for structured deliberation.","created_at":"2025-06-15T10:10:00Z","updated_at":"2025-06-15T10:10:00Z","parent_id":"S010","children":[],"dependencies":["T014","T015","T016","T013"],"run_id":"2025-06-15-edikt-bootstrap","tags":["commands","edikt-council"],"notes":null,"scope":"Author commands/edikt-council.md per Doc 8 Â§2.5.","inputs":[{"description":"Command Catalog (Doc 8) Â§2.5","path":null,"entity_id":null}],"output_artifacts":[{"description":"edikt:council command specification","path":"commands/edikt-council.md"}],"acceptance_criteria":[{"id":"AC1","criterion":"commands/edikt-council.md exists with all 8 required command spec sections.","tsc_ref":null},{"id":"AC2","criterion":"Parameters include council_name, workflow_ref, and decision_context.","tsc_ref":null}],"verifier_recipe":[{"criterion_id":"AC1","steps":["Verify all 8 sections present."]},{"criterion_id":"AC2","steps":["Verify parameters table includes council_name, workflow_ref, decision_context."]}],"binding_standard_ref":null,"assigned_to":null}
```

```jsonl
{"id":"T033","type":"task","version":1,"status":"draft","title":"Author edikt:verify Command Spec","purpose":"Define the command that executes verification against the Binding Standard.","created_at":"2025-06-15T10:10:00Z","updated_at":"2025-06-15T10:10:00Z","parent_id":"S010","children":[],"dependencies":["T006","T010","T013"],"run_id":"2025-06-15-edikt-bootstrap","tags":["commands","edikt-verify"],"notes":null,"scope":"Author commands/edikt-verify.md per Doc 8 Â§2.6.","inputs":[{"description":"Command Catalog (Doc 8) Â§2.6","path":null,"entity_id":null}],"output_artifacts":[{"description":"edikt:verify command specification","path":"commands/edikt-verify.md"}],"acceptance_criteria":[{"id":"AC1","criterion":"commands/edikt-verify.md exists with all 8 required command spec sections.","tsc_ref":null},{"id":"AC2","criterion":"Spec enforces separation of duties: Verifier role must be distinct from the Builder who produced the artifacts.","tsc_ref":null},{"id":"AC3","criterion":"Failure modes include remediation protocol activation per Verifier Rubric.","tsc_ref":null}],"verifier_recipe":[{"criterion_id":"AC1","steps":["Verify all 8 sections present."]},{"criterion_id":"AC2","steps":["Verify the spec explicitly states the Verifier must not be the same role instance as the Builder."]},{"criterion_id":"AC3","steps":["Verify failure modes reference the remediation protocol."]}],"binding_standard_ref":null,"assigned_to":null}
```

```jsonl
{"id":"T034","type":"task","version":1,"status":"draft","title":"Author edikt:certify Command Spec","purpose":"Define the command that generates the certification packet for a completed governed run.","created_at":"2025-06-15T10:10:00Z","updated_at":"2025-06-15T10:10:00Z","parent_id":"S010","children":[],"dependencies":["T012","T013","T033"],"run_id":"2025-06-15-edikt-bootstrap","tags":["commands","edikt-certify"],"notes":null,"scope":"Author commands/edikt-certify.md per Doc 8 Â§2.7.","inputs":[{"description":"Command Catalog (Doc 8) Â§2.7","path":null,"entity_id":null}],"output_artifacts":[{"description":"edikt:certify command specification","path":"commands/edikt-certify.md"}],"acceptance_criteria":[{"id":"AC1","criterion":"commands/edikt-certify.md exists with all 8 required command spec sections.","tsc_ref":null},{"id":"AC2","criterion":"Preconditions require all verification to be complete and passing.","tsc_ref":null},{"id":"AC3","criterion":"Produced artifacts include certification.yml and README.md in governance/certifications/<run-id>/.","tsc_ref":null}],"verifier_recipe":[{"criterion_id":"AC1","steps":["Verify all 8 sections present."]},{"criterion_id":"AC2","steps":["Verify preconditions reference verification completion."]},{"criterion_id":"AC3","steps":["Verify produced artifacts list includes both certification.yml and README.md at the correct paths."]}],"binding_standard_ref":null,"assigned_to":null}
```

```jsonl
{"id":"T035","type":"task","version":1,"status":"draft","title":"Author edikt:learn Command Spec","purpose":"Define the command that captures lessons learned and triggers compaction at run close.","created_at":"2025-06-15T10:10:00Z","updated_at":"2025-06-15T10:10:00Z","parent_id":"S010","children":[],"dependencies":["T023","T013"],"run_id":"2025-06-15-edikt-bootstrap","tags":["commands","edikt-learn"],"notes":null,"scope":"Author commands/edikt-learn.md per Doc 8 Â§2.8.","inputs":[{"description":"Command Catalog (Doc 8) Â§2.8","path":null,"entity_id":null}],"output_artifacts":[{"description":"edikt:learn command specification","path":"commands/edikt-learn.md"}],"acceptance_criteria":[{"id":"AC1","criterion":"commands/edikt-learn.md exists with all 8 required command spec sections.","tsc_ref":null},{"id":"AC2","criterion":"Spec defines compaction triggering per Doc 4 Â§11 and lessons learned capture.","tsc_ref":null}],"verifier_recipe":[{"criterion_id":"AC1","steps":["Verify all 8 sections present."]},{"criterion_id":"AC2","steps":["Verify compaction triggering is referenced and lessons learned output is defined."]}],"binding_standard_ref":null,"assigned_to":null}
```

---

#### T036â€“T040 â€” Runbook Authoring

**File:** `.beads/backlog/tasks/T036.jsonl`

```jsonl
{"id":"T036","type":"task","version":1,"status":"draft","title":"Author Ungoverned-to-Light Escalation Runbook","purpose":"Prove that governance can be added incrementally to an ungoverned run.","created_at":"2025-06-15T10:10:00Z","updated_at":"2025-06-15T10:10:00Z","parent_id":"S011","children":[],"dependencies":["T028","T029","T030","T031","T032","T033","T034","T035"],"run_id":"2025-06-15-edikt-bootstrap","tags":["validation","runbooks"],"notes":null,"scope":"Author runbooks/ungoverned-to-light.md per Golden Path Runbooks (Doc 10) Runbook 1. In scope: step-by-step instructions, checkpoint verifications, artifact references, expected outcomes.","inputs":[{"description":"Golden Path Runbooks (Doc 10) â€” Runbook 1","path":null,"entity_id":null},{"description":"All command specs (T028â€“T035 outputs)","path":"commands/","entity_id":null}],"output_artifacts":[{"description":"Ungoverned-to-Light escalation runbook","path":"runbooks/ungoverned-to-light.md"}],"acceptance_criteria":[{"id":"AC1","criterion":"runbooks/ungoverned-to-light.md exists with numbered steps, checkpoint markers, and artifact references per Doc 10 conventions.","tsc_ref":null},{"id":"AC2","criterion":"Every step references the specific command spec or document section being exercised.","tsc_ref":null},{"id":"AC3","criterion":"An agent unfamiliar with EDIKT can follow the runbook without external guidance.","tsc_ref":null}],"verifier_recipe":[{"criterion_id":"AC1","steps":["Open the runbook and verify numbered steps, checkpoints (âœ”), and artifact references (â†’) are present."]},{"criterion_id":"AC2","steps":["For each step, verify it contains a [Doc N Â§M] or command reference."]},{"criterion_id":"AC3","steps":["Read the runbook as a naive agent and flag any step where the next action is ambiguous."]}],"binding_standard_ref":null,"assigned_to":null}
```

**Files:** `.beads/backlog/tasks/T037.jsonl` through `.beads/backlog/tasks/T040.jsonl`

```jsonl
{"id":"T037","type":"task","version":1,"status":"draft","title":"Author Full Governance + Council Runbook","purpose":"Prove that full governance with council deliberation works end-to-end.","created_at":"2025-06-15T10:10:00Z","updated_at":"2025-06-15T10:10:00Z","parent_id":"S011","children":[],"dependencies":["T028","T029","T030","T031","T032","T033","T034","T035"],"run_id":"2025-06-15-edikt-bootstrap","tags":["validation","runbooks"],"notes":null,"scope":"Author runbooks/full-governance-council.md per Doc 10 Runbook 2.","inputs":[{"description":"Golden Path Runbooks (Doc 10) â€” Runbook 2","path":null,"entity_id":null}],"output_artifacts":[{"description":"Full governance + council runbook","path":"runbooks/full-governance-council.md"}],"acceptance_criteria":[{"id":"AC1","criterion":"Runbook exists with numbered steps covering the full Observeâ†’Thinkâ†’Planâ†’Buildâ†’Executeâ†’Verifyâ†’Learn cycle.","tsc_ref":null},{"id":"AC2","criterion":"At least one step invokes edikt:council with a specific workflow.","tsc_ref":null},{"id":"AC3","criterion":"Runbook concludes with edikt:certify and verifies a certification packet is produced.","tsc_ref":null}],"verifier_recipe":[{"criterion_id":"AC1","steps":["Verify steps cover all 7 phases."]},{"criterion_id":"AC2","steps":["Locate the edikt:council invocation step and verify it specifies a workflow."]},{"criterion_id":"AC3","steps":["Verify final steps include edikt:certify and a certification packet existence check."]}],"binding_standard_ref":null,"assigned_to":null}
```

```jsonl
{"id":"T038","type":"task","version":1,"status":"draft","title":"Author Verification â†’ Certification Runbook","purpose":"Prove the verification and certification flow produces a valid certification packet.","created_at":"2025-06-15T10:10:00Z","updated_at":"2025-06-15T10:10:00Z","parent_id":"S011","children":[],"dependencies":["T033","T034"],"run_id":"2025-06-15-edikt-bootstrap","tags":["validation","runbooks"],"notes":null,"scope":"Author runbooks/verify-certify.md per Doc 10 Runbook 3.","inputs":[{"description":"Golden Path Runbooks (Doc 10) â€” Runbook 3","path":null,"entity_id":null}],"output_artifacts":[{"description":"Verification-certification runbook","path":"runbooks/verify-certify.md"}],"acceptance_criteria":[{"id":"AC1","criterion":"Runbook exists and covers: verification execution, pass/fail recording, remediation cycle (at least one failure scenario), and certification issuance.","tsc_ref":null},{"id":"AC2","criterion":"Remediation scenario includes at least one fail â†’ remediation task â†’ re-verify â†’ pass cycle.","tsc_ref":null}],"verifier_recipe":[{"criterion_id":"AC1","steps":["Verify all four stages are covered in the runbook."]},{"criterion_id":"AC2","steps":["Locate the remediation scenario and verify it includes failure, task creation, re-verification, and final pass."]}],"binding_standard_ref":null,"assigned_to":null}
```

```jsonl
{"id":"T039","type":"task","version":1,"status":"draft","title":"Author Scope Change Runbook","purpose":"Prove that scope changes propagate correctly through TSC, Binding Standard, and backlog.","created_at":"2025-06-15T10:10:00Z","updated_at":"2025-06-15T10:10:00Z","parent_id":"S011","children":[],"dependencies":["T028","T029","T030","T031","T032","T033","T034","T035"],"run_id":"2025-06-15-edikt-bootstrap","tags":["validation","runbooks"],"notes":null,"scope":"Author runbooks/scope-change.md per Doc 10 Runbook 4.","inputs":[{"description":"Golden Path Runbooks (Doc 10) â€” Runbook 4","path":null,"entity_id":null}],"output_artifacts":[{"description":"Scope change runbook","path":"runbooks/scope-change.md"}],"acceptance_criteria":[{"id":"AC1","criterion":"Runbook exists and covers: scope change initiation, TSC update, Binding Standard re-derivation, backlog extension.","tsc_ref":null},{"id":"AC2","criterion":"Cross-artifact revision tracking is demonstrated: scope change references resulting TSC and Binding Standard revisions.","tsc_ref":null}],"verifier_recipe":[{"criterion_id":"AC1","steps":["Verify all four stages are present."]},{"criterion_id":"AC2","steps":["Verify the runbook explicitly shows revision numbers being updated across artifacts."]}],"binding_standard_ref":null,"assigned_to":null}
```

```jsonl
{"id":"T040","type":"task","version":1,"status":"draft","title":"Author Post-Mortem â†’ Compaction Runbook","purpose":"Prove that lessons learned and compaction preserve knowledge while reducing active context.","created_at":"2025-06-15T10:10:00Z","updated_at":"2025-06-15T10:10:00Z","parent_id":"S011","children":[],"dependencies":["T035"],"run_id":"2025-06-15-edikt-bootstrap","tags":["validation","runbooks"],"notes":null,"scope":"Author runbooks/post-mortem-compaction.md per Doc 10 Runbook 5.","inputs":[{"description":"Golden Path Runbooks (Doc 10) â€” Runbook 5","path":null,"entity_id":null}],"output_artifacts":[{"description":"Post-mortem and compaction runbook","path":"runbooks/post-mortem-compaction.md"}],"acceptance_criteria":[{"id":"AC1","criterion":"Runbook exists and covers: lessons learned capture, compaction candidacy check, snapshot creation, cleanup, reconstruction verification.","tsc_ref":null},{"id":"AC2","criterion":"Reconstruction verification step demonstrates recovering compacted entity history from Git.","tsc_ref":null}],"verifier_recipe":[{"criterion_id":"AC1","steps":["Verify all five stages are present."]},{"criterion_id":"AC2","steps":["Verify a reconstruction step uses git log/git show to recover a compacted entity."]}],"binding_standard_ref":null,"assigned_to":null}
```

---

#### T041â€“T044 â€” End-to-End Validation Tasks

**File:** `.beads/backlog/tasks/T041.jsonl`

```jsonl
{"id":"T041","type":"task","version":1,"status":"draft","title":"Validate Ungoverned-to-Light Runbook","purpose":"Execute the escalation runbook end-to-end and verify all expected artifacts are produced.","created_at":"2025-06-15T10:10:00Z","updated_at":"2025-06-15T10:10:00Z","parent_id":"S012","children":[],"dependencies":["T036"],"run_id":"2025-06-15-edikt-bootstrap","tags":["validation","execution"],"notes":null,"scope":"Execute runbooks/ungoverned-to-light.md from start to finish in a test run. Verify all checkpoint conditions pass and all artifact outputs exist at expected paths.","inputs":[{"description":"Ungoverned-to-Light runbook (T036 output)","path":"runbooks/ungoverned-to-light.md","entity_id":"T036"}],"output_artifacts":[{"description":"Validation run artifacts (in a test runs/ directory)","path":"runs/"},{"description":"Validation report documenting pass/fail per checkpoint","path":"events/"}],"acceptance_criteria":[{"id":"AC1","criterion":"All checkpoint conditions in the runbook pass without modification to the runbook.","tsc_ref":null},{"id":"AC2","criterion":"All expected artifact files exist at the paths specified by the runbook.","tsc_ref":null},{"id":"AC3","criterion":"Any specification gaps discovered are documented as issues.","tsc_ref":null}],"verifier_recipe":[{"criterion_id":"AC1","steps":["Execute each runbook step. At each checkpoint, verify the stated condition holds. Record pass/fail."]},{"criterion_id":"AC2","steps":["After execution, list all files that the runbook says should exist and confirm each is present."]},{"criterion_id":"AC3","steps":["Review execution notes for any steps that required improvisation or clarification. Document these as spec gaps."]}],"binding_standard_ref":null,"assigned_to":null}
```

```jsonl
{"id":"T042","type":"task","version":1,"status":"draft","title":"Validate Full Governance Runbook","purpose":"Execute the full governance runbook end-to-end including council deliberation.","created_at":"2025-06-15T10:10:00Z","updated_at":"2025-06-15T10:10:00Z","parent_id":"S012","children":[],"dependencies":["T037"],"run_id":"2025-06-15-edikt-bootstrap","tags":["validation","execution"],"notes":null,"scope":"Execute runbooks/full-governance-council.md end-to-end. This also covers Runbook 3 (verify-certify) as the full governance runbook includes verification and certification.","inputs":[{"description":"Full governance runbook (T037 output)","path":"runbooks/full-governance-council.md","entity_id":"T037"}],"output_artifacts":[{"description":"Validation run artifacts including certification packet","path":"runs/"},{"description":"Validation events","path":"events/"}],"acceptance_criteria":[{"id":"AC1","criterion":"All runbook checkpoints pass.","tsc_ref":null},{"id":"AC2","criterion":"A certification packet exists in governance/certifications/<run-id>/ with both certification.yml and README.md.","tsc_ref":null},{"id":"AC3","criterion":"Council output file exists in runs/<run-id>/council-outputs/.","tsc_ref":null}],"verifier_recipe":[{"criterion_id":"AC1","steps":["Execute each step. Verify all checkpoints."]},{"criterion_id":"AC2","steps":["Confirm certification.yml and README.md exist at the expected path."]},{"criterion_id":"AC3","steps":["Confirm at least one council output file exists."]}],"binding_standard_ref":null,"assigned_to":null}
```

```jsonl
{"id":"T043","type":"task","version":1,"status":"draft","title":"Validate Scope Change Runbook","purpose":"Execute the scope change runbook and verify cross-artifact propagation.","created_at":"2025-06-15T10:10:00Z","updated_at":"2025-06-15T10:10:00Z","parent_id":"S012","children":[],"dependencies":["T039"],"run_id":"2025-06-15-edikt-bootstrap","tags":["validation","execution"],"notes":null,"scope":"Execute runbooks/scope-change.md end-to-end. Verify TSC, Binding Standard, and backlog are updated consistently.","inputs":[{"description":"Scope change runbook (T039 output)","path":"runbooks/scope-change.md","entity_id":"T039"}],"output_artifacts":[{"description":"Updated governance artifacts in the test run","path":"runs/"}],"acceptance_criteria":[{"id":"AC1","criterion":"All runbook checkpoints pass.","tsc_ref":null},{"id":"AC2","criterion":"scope-changes.yml contains the scope change record with correct resulting_artifact_revisions.","tsc_ref":null},{"id":"AC3","criterion":"Updated Binding Standard's source_tsc_revision matches the updated TSC's revision.","tsc_ref":null}],"verifier_recipe":[{"criterion_id":"AC1","steps":["Execute each step. Verify all checkpoints."]},{"criterion_id":"AC2","steps":["Open scope-changes.yml and verify the change record exists with revision references."]},{"criterion_id":"AC3","steps":["Compare binding-standard.yml source_tsc_revision against tsc.yml revision. Must match."]}],"binding_standard_ref":null,"assigned_to":null}
```

```jsonl
{"id":"T044","type":"task","version":1,"status":"draft","title":"Validate Post-Mortem Runbook","purpose":"Execute the post-mortem and compaction runbook and verify reconstruction works.","created_at":"2025-06-15T10:10:00Z","updated_at":"2025-06-15T10:10:00Z","parent_id":"S012","children":[],"dependencies":["T040"],"run_id":"2025-06-15-edikt-bootstrap","tags":["validation","execution"],"notes":null,"scope":"Execute runbooks/post-mortem-compaction.md end-to-end. Verify compaction snapshot is created and compacted entity history is recoverable.","inputs":[{"description":"Post-mortem runbook (T040 output)","path":"runbooks/post-mortem-compaction.md","entity_id":"T040"}],"output_artifacts":[{"description":"Compaction snapshot","path":".beads/compaction/"}],"acceptance_criteria":[{"id":"AC1","criterion":"All runbook checkpoints pass.","tsc_ref":null},{"id":"AC2","criterion":"A compaction snapshot file exists in .beads/compaction/ with summary records for compacted entities.","tsc_ref":null},{"id":"AC3","criterion":"The compacted entity's full history is recoverable via git show on the original file path.","tsc_ref":null}],"verifier_recipe":[{"criterion_id":"AC1","steps":["Execute each step. Verify all checkpoints."]},{"criterion_id":"AC2","steps":["List .beads/compaction/ and verify at least one snapshot file exists with valid JSONL content."]},{"criterion_id":"AC3","steps":["Use git log and git show to retrieve the original .jsonl file for a compacted entity. Verify full history is recoverable."]}],"binding_standard_ref":null,"assigned_to":null}
```

---

## 6. Coverage Verification

### 6.1 Document-to-Task Traceability

Every specification document (1â€“10) is covered by at least one task:

| Document | Primary Tasks | Coverage |
|---|---|---|
| Doc 1: Repo Scaffold Spec | T001, T002, T003 | Directory tree, gitignore, README |
| Doc 2: AGENTS.md | T007 | Full agent definitions |
| Doc 3: Governance Standards | T004, T005, T006 | DoR, DoD, Verifier Rubric |
| Doc 4: Beads v0 Schema | T022, T023, T024 | Schema, compaction, templates |
| Doc 5: Artifact Schema Catalog | T008â€“T012 | All 5 artifact types |
| Doc 6: Directive Phase Model | T013 | Full phase model |
| Doc 7: Council Module Spec | T014â€“T021 | Schemas, routing, 5 workflows |
| Doc 8: Command Catalog | T028â€“T035 | All 8 commands |
| Doc 9: Observability Spec | T025â€“T027 | Taxonomy, event schemas, redaction |
| Doc 10: Golden Path Runbooks | T036â€“T040 | All 5 runbooks |

### 6.2 Work Plan Epic Traceability

| Work Plan Epic | Backlog Epic | Stories |
|---|---|---|
| Epic 0 â€” Operational Substrate | E001 | S001, S002, S003 |
| Epic 1 â€” Directive v1 | E002 | S004, S005 |
| Epic 2 â€” Councils v1 | E003 | S006, S007 |
| Epic 3 â€” Beads v0 | E004 | S008 |
| Epic 4 â€” Observability v1 | E005 | S009 |
| Epic 5 â€” Golden Path Validations | E007 | S011, S012 |
| (Commands â€” implied) | E006 | S010 |

### 6.3 Entity Counts

| Entity Type | Count |
|---|---|
| Epics | 7 |
| Stories | 12 |
| Tasks | 44 |
| Subtasks | 0 (tasks are sufficiently granular) |
| **Total** | **63** |

---

## 7. Validation Checklist

This document satisfies its acceptance criteria if:

- [ ] All implementation work is decomposed into Epics â†’ Stories â†’ Tasks (Â§5)
- [ ] Every item follows the Beads v0 schema field definitions (Doc 4 Â§5)
- [ ] Every task has binary acceptance criteria with `id` and `criterion` fields (Â§5.3)
- [ ] Every task has a verifier recipe with `criterion_id` and `steps` (Â§5.3)
- [ ] Dependency graph is defined and acyclic (Â§3)
- [ ] Priority/sequencing recommendations are provided (Â§4)
- [ ] Coverage is complete â€” every document (1â€“10) and every work plan epic has corresponding backlog items (Â§6)
- [ ] An Orchestrator agent can pick up this backlog and begin executing without additional planning
