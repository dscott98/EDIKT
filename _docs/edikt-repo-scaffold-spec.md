# EDIKT Repo Scaffold Spec

**Document:** 1 of 11 â€” Repo Scaffold Spec  
**Purpose:** Define the canonical directory structure and file conventions for any EDIKT-governed repository.  
**Status:** Draft

---

## 1. Design Principles

- **Portable:** The scaffold lives inside any Git repository â€” no external dependencies required.
- **Layer-aligned:** Every directory maps to exactly one EDIKT system layer (Directive, Deliberation, Memory, Observability) or to a cross-cutting concern (Governance, Operations).
- **Convention over configuration:** Agents determine where to read/write artifacts based on path alone â€” no registry or config file needed.
- **Automation-ready:** The structure supports manual execution now and CLI/orchestration later without reorganization.

---

## 2. Canonical Directory Tree

```
<repo-root>/
â”‚
â”œâ”€â”€ edikt/                          # EDIKT system definitions (read-mostly at runtime)
â”‚   â”œâ”€â”€ directive/                  # Layer 1: Governance engine
â”‚   â”‚   â”œâ”€â”€ phase-model.md          # Phase definitions, entry/exit criteria
â”‚   â”‚   â”œâ”€â”€ templates/              # YAML templates for governance artifacts
â”‚   â”‚   â”‚   â”œâ”€â”€ target-state.yml
â”‚   â”‚   â”‚   â”œâ”€â”€ tsc.yml
â”‚   â”‚   â”‚   â”œâ”€â”€ binding-standard.yml
â”‚   â”‚   â”‚   â”œâ”€â”€ scope-changes.yml
â”‚   â”‚   â”‚   â””â”€â”€ certification.yml
â”‚   â”‚   â””â”€â”€ schemas/                # Validation schemas for governance artifacts
â”‚   â”‚       â”œâ”€â”€ target-state.schema.yml
â”‚   â”‚       â”œâ”€â”€ tsc.schema.yml
â”‚   â”‚       â”œâ”€â”€ binding-standard.schema.yml
â”‚   â”‚       â”œâ”€â”€ scope-changes.schema.yml
â”‚   â”‚       â””â”€â”€ certification.schema.yml
â”‚   â”‚
â”‚   â”œâ”€â”€ deliberation/               # Layer 2: Council system
â”‚   â”‚   â”œâ”€â”€ councils/               # One subdirectory per council
â”‚   â”‚   â”‚   â””â”€â”€ <council-name>/
â”‚   â”‚   â”‚       â”œâ”€â”€ council.yml     # Council definition (personas, composition rules)
â”‚   â”‚   â”‚       â””â”€â”€ personas/       # Individual persona definitions
â”‚   â”‚   â”‚           â””â”€â”€ <persona-name>.yml
â”‚   â”‚   â””â”€â”€ workflows/              # Workflow definitions (debate formats, scoring)
â”‚   â”‚       â”œâ”€â”€ quick-check.yml
â”‚   â”‚       â”œâ”€â”€ full-debate.yml
â”‚   â”‚       â”œâ”€â”€ option-evaluation.yml
â”‚   â”‚       â”œâ”€â”€ design-review.yml
â”‚   â”‚       â”œâ”€â”€ risk-assessment.yml
â”‚   â”‚       â””â”€â”€ routing-table.yml
â”‚   â”‚
â”‚   â”œâ”€â”€ memory/                     # Layer 3: Beads system definitions
â”‚   â”‚   â”œâ”€â”€ beads-schema.md         # Entity schemas (Epic, Story, Task, Subtask)
â”‚   â”‚   â””â”€â”€ compaction-protocol.md  # Rules for summarizing/archiving completed work
â”‚   â”‚
â”‚   â”œâ”€â”€ observability/              # Layer 4: Telemetry definitions
â”‚   â”‚   â”œâ”€â”€ trace-taxonomy.yml      # Tag set and allowed values
â”‚   â”‚   â”œâ”€â”€ event-schemas/          # JSONL schema per event type
â”‚   â”‚   â”‚   â”œâ”€â”€ phase-transition.schema.yml
â”‚   â”‚   â”‚   â”œâ”€â”€ tsc-change.schema.yml
â”‚   â”‚   â”‚   â”œâ”€â”€ scope-change.schema.yml
â”‚   â”‚   â”‚   â”œâ”€â”€ council-round.schema.yml
â”‚   â”‚   â”‚   â”œâ”€â”€ council-verdict.schema.yml
â”‚   â”‚   â”‚   â”œâ”€â”€ verify-result.schema.yml
â”‚   â”‚   â”‚   â””â”€â”€ certification-issued.schema.yml
â”‚   â”‚   â””â”€â”€ redaction-policy.md     # Never-log rules
â”‚   â”‚
â”‚   â””â”€â”€ skills/                     # Domain modules with governance hooks
â”‚       â””â”€â”€ <skill-name>/
â”‚           â”œâ”€â”€ skill.yml           # Skill definition (capabilities, governance hooks)
â”‚           â””â”€â”€ ...                 # Skill-specific files
â”‚
â”œâ”€â”€ .beads/                         # Layer 3: Active work tracking (working state)
â”‚   â”œâ”€â”€ backlog/                    # Work items as individual files
â”‚   â”‚   â”œâ”€â”€ epics/
â”‚   â”‚   â”‚   â””â”€â”€ <epic-id>.jsonl
â”‚   â”‚   â”œâ”€â”€ stories/
â”‚   â”‚   â”‚   â””â”€â”€ <story-id>.jsonl
â”‚   â”‚   â”œâ”€â”€ tasks/
â”‚   â”‚   â”‚   â””â”€â”€ <task-id>.jsonl
â”‚   â”‚   â””â”€â”€ subtasks/
â”‚   â”‚       â””â”€â”€ <subtask-id>.jsonl
â”‚   â”œâ”€â”€ templates/                  # Blank templates for each entity type
â”‚   â”‚   â”œâ”€â”€ epic.jsonl
â”‚   â”‚   â”œâ”€â”€ story.jsonl
â”‚   â”‚   â”œâ”€â”€ task.jsonl
â”‚   â”‚   â””â”€â”€ subtask.jsonl
â”‚   â””â”€â”€ compaction/                 # Archived/compacted snapshots
â”‚       â””â”€â”€ <snapshot-id>.jsonl
â”‚
â”œâ”€â”€ governance/                     # Cross-cutting: quality gates and records
â”‚   â”œâ”€â”€ standards/
â”‚   â”‚   â”œâ”€â”€ dor.md                  # Definition of Ready
â”‚   â”‚   â”œâ”€â”€ dod.md                  # Definition of Done
â”‚   â”‚   â””â”€â”€ verifier-rubric.md      # How verification is performed
â”‚   â”œâ”€â”€ decisions/                  # Architecture Decision Records
â”‚   â”‚   â””â”€â”€ <adr-number>-<slug>.md
â”‚   â””â”€â”€ certifications/             # Certified run packets
â”‚       â””â”€â”€ <run-id>/
â”‚           â”œâ”€â”€ certification.yml
â”‚           â””â”€â”€ README.md           # Human-readable certification summary
â”‚
â”œâ”€â”€ runs/                           # Per-run working state for governed executions
â”‚   â””â”€â”€ <run-id>/
â”‚       â”œâ”€â”€ target-state.yml
â”‚       â”œâ”€â”€ tsc.yml
â”‚       â”œâ”€â”€ binding-standard.yml
â”‚       â”œâ”€â”€ scope-changes.yml
â”‚       â””â”€â”€ council-outputs/        # Council deliberation results for this run
â”‚           â””â”€â”€ <council-session-id>.yml
â”‚
â”œâ”€â”€ events/                         # Append-only audit logs (JSONL)
â”‚   â”œâ”€â”€ directive-<run-id>.jsonl
â”‚   â”œâ”€â”€ council-<run-id>.jsonl
â”‚   â””â”€â”€ verify-<run-id>.jsonl
â”‚
â”œâ”€â”€ runbooks/                       # Human-readable operational procedures
â”‚   â””â”€â”€ <runbook-name>.md
â”‚
â”œâ”€â”€ commands/                       # Claude Code command specs (definitions only)
â”‚   â””â”€â”€ <command-name>.md
â”‚
â”œâ”€â”€ AGENTS.md                       # Agent roles, boundaries, handoff protocols
â”œâ”€â”€ .gitignore
â””â”€â”€ README.md                       # Repo overview and quickstart
```

---

## 3. Directory Descriptions

### 3.1 `edikt/` â€” System Definitions

The core EDIKT framework. Contains **definitions, schemas, and templates** that are read at runtime but rarely modified during execution. Maps to all four system layers.

| Subdirectory | Layer | Purpose |
|---|---|---|
| `edikt/directive/` | Layer 1: Directive | Phase model, artifact templates, validation schemas |
| `edikt/deliberation/` | Layer 2: Deliberation | Council definitions, persona specs, workflow definitions |
| `edikt/memory/` | Layer 3: Memory | Beads schema definition and compaction protocol |
| `edikt/observability/` | Layer 4: Observability | Trace taxonomy, event schemas, redaction policy |
| `edikt/skills/` | Cross-cutting | Domain-specific modules with governance integration points |

### 3.2 `.beads/` â€” Active Work Tracking

Working state for the Beads backlog system. Contains individual work items as JSONL files, organized by entity type. The dot-prefix signals "operational metadata" (similar to `.git/`).

- **`backlog/`** â€” Active work items, one file per entity, organized into `epics/`, `stories/`, `tasks/`, `subtasks/`.
- **`templates/`** â€” Blank JSONL templates for each entity type.
- **`compaction/`** â€” Archived snapshots of completed work to prevent context bloat.

### 3.3 `governance/` â€” Quality Gates and Records

Cross-cutting governance artifacts that persist across runs.

- **`standards/`** â€” DoR, DoD, and verifier rubric. The rules all work is measured against.
- **`decisions/`** â€” Architecture Decision Records (ADRs). Numbered sequentially.
- **`certifications/`** â€” Completed certification packets, one subdirectory per certified run.

### 3.4 `runs/` â€” Per-Run Working State

Each governed run gets its own subdirectory containing the **live governance artifacts** for that execution. This separates in-flight work from certified outputs.

- Artifacts here are mutable during the run.
- On certification, the final state is copied to `governance/certifications/<run-id>/`.
- Ungoverned mode does not create run directories.

### 3.5 `events/` â€” Audit Logs

Append-only JSONL files, one per event stream per run. These are the raw telemetry used for observability, reconstruction, and post-mortems.

### 3.6 `runbooks/` â€” Operational Procedures

Markdown runbooks for manual execution of EDIKT processes. These are the primary interface in the procedural-first phase.

### 3.7 `commands/` â€” Command Specifications

Markdown specs for each `edikt:*` command. These are **definitions only** (not executable code). They specify intent, inputs, outputs, preconditions, postconditions, and failure modes.

---

## 4. Layer-to-Directory Mapping

| System Layer | Definition Home | Runtime State |
|---|---|---|
| Layer 1: Directive | `edikt/directive/` | `runs/<run-id>/` |
| Layer 2: Deliberation | `edikt/deliberation/` | `runs/<run-id>/council-outputs/` |
| Layer 3: Memory (Beads) | `edikt/memory/` | `.beads/` |
| Layer 4: Observability | `edikt/observability/` | `events/` |
| Governance (cross-cutting) | `governance/standards/` | `governance/certifications/`, `governance/decisions/` |

---

## 5. File Naming Conventions

### 5.1 General Rules

- **Casing:** All lowercase, kebab-case for multi-word names (e.g., `binding-standard.yml`, `quick-check.yml`).
- **Extensions:** Use the canonical extension for the format: `.md` for Markdown, `.yml` for YAML, `.jsonl` for JSONL.
- **No spaces or special characters** other than hyphens and dots.

### 5.2 Entity IDs

Beads entities use a type-prefixed ID scheme:

| Entity | Prefix | Example |
|---|---|---|
| Epic | `E` | `E001` |
| Story | `S` | `S001` |
| Task | `T` | `T001` |
| Subtask | `ST` | `ST001` |

File name matches the ID: `.beads/backlog/tasks/T001.jsonl`

### 5.3 Run IDs

Run IDs use ISO-8601 date prefix plus a short descriptor:

```
<YYYY-MM-DD>-<short-slug>
```

Example: `2025-06-15-api-redesign`

This makes runs sortable by date and identifiable by purpose.

### 5.4 ADR Numbering

ADRs use zero-padded sequential numbers plus a kebab-case slug:

```
<NNN>-<slug>.md
```

Example: `001-use-yaml-for-governance-artifacts.md`

### 5.5 Event Log Files

Event logs are prefixed by stream type and suffixed by run ID:

```
<stream>-<run-id>.jsonl
```

Example: `directive-2025-06-15-api-redesign.jsonl`

---

## 6. Init vs. On-Demand Creation

### 6.1 Created at Init (`edikt:start` without a governed run)

These directories and files are created when a repository is first scaffolded for EDIKT use:

```
edikt/
  directive/
    templates/           (with all 5 artifact templates)
    schemas/             (with all 5 validation schemas)
  deliberation/
    councils/            (empty)
    workflows/           (with routing-table.yml)
  memory/
  observability/
  skills/                (empty)
.beads/
  backlog/
    epics/
    stories/
    tasks/
    subtasks/
  templates/             (with all 4 entity templates)
  compaction/
governance/
  standards/             (with dor.md, dod.md, verifier-rubric.md)
  decisions/
  certifications/
events/
runbooks/
commands/
AGENTS.md
.gitignore
README.md
```

### 6.2 Created On Demand

These are created only when the corresponding operation occurs:

| Directory/File | Created When |
|---|---|
| `runs/<run-id>/` | `edikt:start` initiates a governed run |
| `runs/<run-id>/council-outputs/` | `edikt:council` is invoked during a run |
| `edikt/deliberation/councils/<name>/` | A new council is defined |
| `edikt/skills/<name>/` | A new skill module is added |
| `governance/certifications/<run-id>/` | `edikt:certify` completes successfully |
| `governance/decisions/<NNN>-<slug>.md` | An architecture decision is recorded |
| `events/<stream>-<run-id>.jsonl` | First event is emitted for a run |
| `.beads/compaction/<snapshot-id>.jsonl` | `edikt:learn` runs compaction |
| Individual `.beads/backlog/**/<id>.jsonl` | A new work item is created |

---

## 7. Gitignore Guidance

### 7.1 Always Committed

Everything in the scaffold is committed by default. The framework is fully repo-native.

### 7.2 Excluded via `.gitignore`

```gitignore
# Secrets and credentials â€” NEVER commit
.env
.env.*
*.key
*.pem

# Langfuse / observability service tokens
.langfuse-config.local

# OS and editor artifacts
.DS_Store
Thumbs.db
*.swp
*.swo
*~

# Temporary working files
tmp/
*.tmp

# IDE directories
.vscode/
.idea/
```

### 7.3 Commit Guidance by Directory

| Directory | Commit? | Notes |
|---|---|---|
| `edikt/` | Yes | Framework definitions are part of the repo |
| `.beads/` | Yes | Work state must persist across sessions |
| `governance/` | Yes | Standards, decisions, and certifications are permanent records |
| `runs/` | Yes | In-flight governance state must survive session boundaries |
| `events/` | Yes | Audit logs are the primary accountability record |
| `runbooks/` | Yes | Operational procedures are shared artifacts |
| `commands/` | Yes | Command specs are shared definitions |

---

## 8. Artifact Placement Rules

When an agent needs to create or find a file, these rules resolve the location unambiguously:

| Artifact Type | Location | Example |
|---|---|---|
| Governance artifact template | `edikt/directive/templates/` | `edikt/directive/templates/tsc.yml` |
| Governance artifact schema | `edikt/directive/schemas/` | `edikt/directive/schemas/tsc.schema.yml` |
| Live governance artifact (in a run) | `runs/<run-id>/` | `runs/2025-06-15-api-redesign/tsc.yml` |
| Certified governance artifact | `governance/certifications/<run-id>/` | `governance/certifications/2025-06-15-api-redesign/certification.yml` |
| Council definition | `edikt/deliberation/councils/<name>/` | `edikt/deliberation/councils/security-review/council.yml` |
| Workflow definition | `edikt/deliberation/workflows/` | `edikt/deliberation/workflows/full-debate.yml` |
| Council output (from a run) | `runs/<run-id>/council-outputs/` | `runs/2025-06-15-api-redesign/council-outputs/sec-review-01.yml` |
| Work item | `.beads/backlog/<type>/` | `.beads/backlog/tasks/T042.jsonl` |
| Event log | `events/` | `events/verify-2025-06-15-api-redesign.jsonl` |
| ADR | `governance/decisions/` | `governance/decisions/003-use-jsonl-for-events.md` |
| Runbook | `runbooks/` | `runbooks/full-governance-run.md` |
| Command spec | `commands/` | `commands/edikt-verify.md` |

---

## 9. Relationship to Governance Modes

| Mode | Directories Used | Notes |
|---|---|---|
| **Ungoverned** | `.beads/`, `events/` (optional) | No `runs/` directory. Minimal tracking. |
| **Light Governance** | `.beads/`, `runs/<run-id>/` (subset of artifacts), `events/` | Run directory created, but only required artifacts (e.g., `tsc.yml`, `binding-standard.yml`) are mandatory. |
| **Full Governance** | All directories | Complete artifact set, council outputs, full event logging, certification packet on completion. |

Light governance is strictly additive from ungoverned. Full governance is strictly additive from light. Escalation never requires reformatting â€” only creating additional artifacts in the same structure.

---

## 10. Validation Checklist

An `edikt:start` scaffold is correct if and only if:

- [ ] All directories listed in Â§6.1 exist
- [ ] All template files exist in `edikt/directive/templates/`
- [ ] All entity templates exist in `.beads/templates/`
- [ ] `governance/standards/` contains `dor.md`, `dod.md`, and `verifier-rubric.md`
- [ ] `AGENTS.md` exists at repo root
- [ ] `.gitignore` exists and contains the rules from Â§7.2
- [ ] `README.md` exists at repo root
- [ ] No files exist in on-demand directories (`runs/`, `governance/certifications/`, `governance/decisions/`, `events/`)
- [ ] All file names conform to the naming conventions in Â§5
