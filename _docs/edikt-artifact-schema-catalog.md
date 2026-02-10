# EDIKT Artifact Schema Catalog

**Document:** 5 of 11 â€” Artifact Schema Catalog  
**Purpose:** Define the YAML schemas for all governance artifacts produced during a governed run, including field definitions, validation rules, versioning strategy, and realistic examples.  
**Depends On:** Document 1 (Repo Scaffold Spec)  
**Status:** Draft

---

## 1. Overview

Governance artifacts are the YAML files that capture the state of a governed run â€” what the target is, how success is measured, what the verifier checks against, what changed, and whether the run was certified. They are the **source of truth** for all governance decisions within a run.

**Design principles:**

- **YAML format.** Human-readable and machine-parseable. Agents read and write these without ambiguity.
- **Self-describing.** Each artifact includes metadata (schema version, run ID, timestamps) sufficient to identify it without external context.
- **Versioned in-place.** Artifacts evolve within a run via an internal `revision` counter. Git history provides the full change trail.
- **Template-driven.** Agents create artifacts by copying a template from `edikt/directive/templates/` and populating it. Templates contain the complete field structure with placeholder values.
- **Validation-ready.** Each artifact has a corresponding schema in `edikt/directive/schemas/` that defines required fields, types, and constraints. Automated validation can be added later without changing the artifact format.

### 1.1 Artifact Inventory

| Artifact | Template Path | Schema Path | Runtime Path |
|---|---|---|---|
| Target State | `edikt/directive/templates/target-state.yml` | `edikt/directive/schemas/target-state.schema.yml` | `runs/<run-id>/target-state.yml` |
| TSC | `edikt/directive/templates/tsc.yml` | `edikt/directive/schemas/tsc.schema.yml` | `runs/<run-id>/tsc.yml` |
| Binding Standard | `edikt/directive/templates/binding-standard.yml` | `edikt/directive/schemas/binding-standard.schema.yml` | `runs/<run-id>/binding-standard.yml` |
| Scope Changes | `edikt/directive/templates/scope-changes.yml` | `edikt/directive/schemas/scope-changes.schema.yml` | `runs/<run-id>/scope-changes.yml` |
| Certification | `edikt/directive/templates/certification.yml` | `edikt/directive/schemas/certification.schema.yml` | `governance/certifications/<run-id>/certification.yml` |

### 1.2 Artifact Lifecycle Within a Run

```
edikt:start     â†’ target-state.yml (draft)
edikt:tsc       â†’ tsc.yml (derived from target state)
edikt:bind      â†’ binding-standard.yml (derived from TSC)
                   scope-changes.yml (initialized, empty changes list)
[execution]     â†’ scope-changes.yml (updated if scope evolves)
                   tsc.yml, binding-standard.yml (revised per scope changes)
edikt:certify   â†’ certification.yml (produced on successful run completion)
```

---

## 2. Common Fields

All governance artifacts share these metadata fields at the top level. They appear in every artifact schema.

| Field | Type | Required | Description |
|---|---|---|---|
| `schema_version` | string | Yes | Version of this artifact's schema (semver, e.g., `"1.0.0"`). |
| `artifact_type` | enum | Yes | One of: `target_state`, `tsc`, `binding_standard`, `scope_changes`, `certification`. |
| `run_id` | string | Yes | The governed run this artifact belongs to (e.g., `"2025-06-15-api-redesign"`). |
| `revision` | integer | Yes | Monotonically increasing revision number within the run. Starts at `1`. Incremented on every material update. |
| `created_at` | string (ISO-8601) | Yes | Timestamp of initial creation. |
| `updated_at` | string (ISO-8601) | Yes | Timestamp of most recent revision. |
| `created_by` | string | Yes | Role that created the artifact (e.g., `"orchestrator"`). |
| `updated_by` | string | Yes | Role that made the most recent revision. |

**Validation rules for common fields:**

- `schema_version` must match the pattern `^\d+\.\d+\.\d+$`.
- `artifact_type` must exactly match the expected type for the file's schema.
- `run_id` must match the parent directory name in `runs/<run-id>/`.
- `revision` must be â‰¥ 1 and must increment by exactly 1 on each update.
- `created_at` and `updated_at` must be valid ISO-8601 timestamps.
- `created_by` and `updated_by` must be one of: `orchestrator`, `builder`, `verifier`, `council_member`, `human_stakeholder`.

---

## 3. Target State (`target-state.yml`)

### 3.1 Purpose

Captures the desired end state of the governed run â€” what "done" looks like at a strategic level. The Target State is the Orchestrator's translation of the Human Stakeholder's intent into a structured, referenceable artifact. It is the source from which TSC are derived.

### 3.2 Schema

```yaml
# Common metadata (Â§2)
schema_version: "1.0.0"
artifact_type: target_state
run_id: ""
revision: 1
created_at: ""
updated_at: ""
created_by: orchestrator
updated_by: orchestrator

# Target State fields
title: ""                        # Short title for the target state (â‰¤120 chars)
description: ""                  # Narrative description of the desired end state
context:                         # Background and constraints
  current_state: ""              # What exists now â€” the starting point
  motivation: ""                 # Why this change is needed
  constraints: []                # List of strings: non-negotiable boundaries
  assumptions: []                # List of strings: assumptions the plan rests on
  stakeholders: []               # List of strings: who cares about this outcome

outcomes:                        # Desired outcomes â€” what success looks like
  - id: ""                       # Outcome ID (e.g., "OC1", "OC2")
    description: ""              # What this outcome achieves
    measurable: true             # Can this outcome be objectively measured?
    priority: ""                 # "must_have" | "should_have" | "nice_to_have"

risks:                           # Known risks to achieving the target state
  - id: ""                       # Risk ID (e.g., "RK1")
    description: ""              # What could go wrong
    impact: ""                   # "high" | "medium" | "low"
    likelihood: ""               # "high" | "medium" | "low"
    mitigation: ""               # Planned mitigation (or "accepted" if no mitigation)

governance_mode: ""              # "light" | "full" â€” the mode for this run
```

### 3.3 Field Details

| Field | Type | Required | Validation |
|---|---|---|---|
| `title` | string | Yes | Non-empty, â‰¤120 characters. |
| `description` | string | Yes | Non-empty. |
| `context.current_state` | string | Yes | Non-empty. |
| `context.motivation` | string | Yes | Non-empty. |
| `context.constraints` | array of strings | Yes | May be empty `[]`. |
| `context.assumptions` | array of strings | Yes | May be empty `[]`. |
| `context.stakeholders` | array of strings | Yes | At least one entry. |
| `outcomes` | array of objects | Yes | At least one entry. |
| `outcomes[].id` | string | Yes | Unique within the artifact. Pattern: `^OC\d+$`. |
| `outcomes[].description` | string | Yes | Non-empty. |
| `outcomes[].measurable` | boolean | Yes | â€” |
| `outcomes[].priority` | enum | Yes | One of: `must_have`, `should_have`, `nice_to_have`. |
| `risks` | array of objects | No | May be omitted or empty. |
| `risks[].id` | string | Yes | Unique within the artifact. Pattern: `^RK\d+$`. |
| `risks[].description` | string | Yes | Non-empty. |
| `risks[].impact` | enum | Yes | One of: `high`, `medium`, `low`. |
| `risks[].likelihood` | enum | Yes | One of: `high`, `medium`, `low`. |
| `risks[].mitigation` | string | Yes | Non-empty. Use `"accepted"` for unmitigated risks. |
| `governance_mode` | enum | Yes | One of: `light`, `full`. |

### 3.4 Example

```yaml
schema_version: "1.0.0"
artifact_type: target_state
run_id: "2025-06-15-edikt-bootstrap"
revision: 1
created_at: "2025-06-15T10:00:00Z"
updated_at: "2025-06-15T10:00:00Z"
created_by: orchestrator
updated_by: orchestrator

title: "EDIKT Operational Substrate"
description: >
  Make EDIKT runnable in Claude Code via runbooks and templates. All governance
  standards, agent definitions, and artifact schemas are in place so that a
  governed run can be executed manually without inventing structure.

context:
  current_state: >
    EDIKT exists as a work plan and documentation requirements spec. No
    executable governance artifacts, templates, or standards exist yet.
  motivation: >
    Claude Code agents need concrete, unambiguous standards and templates to
    execute governed work. Without these, every run reinvents its own structure,
    leading to inconsistency and rework.
  constraints:
    - "All artifacts must be file-based â€” no external databases or services."
    - "Must work in single-session Claude Code before multi-agent orchestration."
    - "YAML for governance artifacts, JSONL for event logs and Beads entities."
  assumptions:
    - "A single Claude Code session can reliably enact role transitions."
    - "Git is available for persistence and versioning."
  stakeholders:
    - "Human Stakeholder (project owner)"
    - "Claude Code agents (Orchestrator, Builder, Verifier)"

outcomes:
  - id: "OC1"
    description: "All 11 documentation deliverables are complete and pass verification."
    measurable: true
    priority: must_have
  - id: "OC2"
    description: "A governed run can be executed manually using only the authored standards, templates, and runbooks."
    measurable: true
    priority: must_have
  - id: "OC3"
    description: "Artifact schemas are validated with realistic example instances."
    measurable: true
    priority: should_have

risks:
  - id: "RK1"
    description: "Over-specification makes the governance overhead too heavy for simple tasks."
    impact: medium
    likelihood: medium
    mitigation: "Light governance mode provides a reduced artifact set. Ungoverned mode remains the default."
  - id: "RK2"
    description: "Single-session role transitions are not reliably enforced."
    impact: high
    likelihood: low
    mitigation: "AGENTS.md provides explicit behavioral discipline rules. Multi-agent operation will eliminate this risk."

governance_mode: "full"
```

---

## 4. Target State Criteria (`tsc.yml`)

### 4.1 Purpose

Distills the Target State into **discrete, granular, binary-testable criteria**. Each criterion is a single statement that can be evaluated to `pass` or `fail`. TSC is the bridge between strategic intent (Target State) and operational verification (Binding Standard).

### 4.2 Schema

```yaml
# Common metadata (Â§2)
schema_version: "1.0.0"
artifact_type: tsc
run_id: ""
revision: 1
created_at: ""
updated_at: ""
created_by: orchestrator
updated_by: orchestrator

# TSC fields
source_target_state_revision: 1  # Revision of target-state.yml this TSC derives from

criteria:
  - id: ""                       # Criterion ID (e.g., "TSC001")
    statement: ""                # Binary-testable criterion statement
    outcome_ref: ""              # References an outcome ID in target-state.yml (e.g., "OC1")
    category: ""                 # Grouping label (freeform, e.g., "governance", "scaffolding")
    measurability:               # How the criterion is measured
      method: ""                 # "file_exists" | "content_check" | "automated_test" | "manual_review"
      details: ""                # Specifics of how to evaluate
    priority: ""                 # "must_have" | "should_have" | "nice_to_have" â€” inherited or refined from outcome
    status: ""                   # "pending" | "passed" | "failed" | "deferred"
```

### 4.3 Field Details

| Field | Type | Required | Validation |
|---|---|---|---|
| `source_target_state_revision` | integer | Yes | Must reference an existing revision of `target-state.yml`. â‰¥ 1. |
| `criteria` | array of objects | Yes | At least one entry. |
| `criteria[].id` | string | Yes | Unique within the artifact. Pattern: `^TSC\d{3,}$`. |
| `criteria[].statement` | string | Yes | Non-empty. Must be evaluable to pass/fail. No subjective language (avoid "appropriate", "reasonable", "good"). |
| `criteria[].outcome_ref` | string | Yes | Must match an `outcomes[].id` in `target-state.yml`. Pattern: `^OC\d+$`. |
| `criteria[].category` | string | Yes | Non-empty. Freeform grouping label. |
| `criteria[].measurability.method` | enum | Yes | One of: `file_exists`, `content_check`, `automated_test`, `manual_review`. |
| `criteria[].measurability.details` | string | Yes | Non-empty. Describes the specific evaluation procedure. |
| `criteria[].priority` | enum | Yes | One of: `must_have`, `should_have`, `nice_to_have`. |
| `criteria[].status` | enum | Yes | One of: `pending`, `passed`, `failed`, `deferred`. Initial value is `pending`. |

**Measurability method guidance:**

| Method | Use When |
|---|---|
| `file_exists` | The criterion is satisfied by the existence of a file at a specific path. |
| `content_check` | The criterion requires inspection of file contents for specific structures, fields, or sections. |
| `automated_test` | The criterion can be verified by running a command or script that produces a pass/fail exit code. |
| `manual_review` | The criterion requires human or agent judgment (should be minimized â€” prefer the other methods). |

### 4.4 Example

```yaml
schema_version: "1.0.0"
artifact_type: tsc
run_id: "2025-06-15-edikt-bootstrap"
revision: 1
created_at: "2025-06-15T10:30:00Z"
updated_at: "2025-06-15T10:30:00Z"
created_by: orchestrator
updated_by: orchestrator

source_target_state_revision: 1

criteria:
  - id: "TSC001"
    statement: "governance/standards/dor.md exists and contains conditions R1â€“R6 as individually numbered, binary-testable conditions."
    outcome_ref: "OC1"
    category: "governance"
    measurability:
      method: content_check
      details: "Open the file. Verify R1â€“R6 are present, numbered, and each is phrased as a binary-testable condition."
    priority: must_have
    status: pending

  - id: "TSC002"
    statement: "governance/standards/dod.md exists and contains conditions D1â€“D5 as individually numbered, binary-testable conditions."
    outcome_ref: "OC1"
    category: "governance"
    measurability:
      method: content_check
      details: "Open the file. Verify D1â€“D5 are present, numbered, and each is phrased as a binary-testable condition."
    priority: must_have
    status: pending

  - id: "TSC003"
    statement: "governance/standards/verifier-rubric.md exists and defines a verification procedure with steps for intake, precondition check, per-criterion evaluation, aggregate verdict, and result recording."
    outcome_ref: "OC1"
    category: "governance"
    measurability:
      method: content_check
      details: "Open the file. Confirm sections exist for each of the five verification steps."
    priority: must_have
    status: pending

  - id: "TSC004"
    statement: "AGENTS.md exists at repo root and defines at minimum Orchestrator, Builder, Verifier, and Council Member roles with responsibilities, permissions, and constraints."
    outcome_ref: "OC1"
    category: "agents"
    measurability:
      method: content_check
      details: "Open AGENTS.md. Verify four role definitions are present, each with responsibilities, permissions, and constraints sections."
    priority: must_have
    status: pending

  - id: "TSC005"
    statement: "A governed run can be executed manually using only the authored runbooks and templates â€” no structure must be invented ad hoc."
    outcome_ref: "OC2"
    category: "validation"
    measurability:
      method: manual_review
      details: "Follow a Golden Path runbook end-to-end. At no point should the agent need to invent directory structure, artifact format, or process steps."
    priority: must_have
    status: pending

  - id: "TSC006"
    statement: "Each governance artifact schema (target-state, tsc, binding-standard, scope-changes, certification) has a populated example instance that validates against its schema."
    outcome_ref: "OC3"
    category: "artifacts"
    measurability:
      method: content_check
      details: "For each schema, verify a realistic example exists and that every required field is populated with appropriate values."
    priority: should_have
    status: pending
```

---

## 5. Binding Standard (`binding-standard.yml`)

### 5.1 Purpose

The Binding Standard is the **verifier's checklist** â€” a structured derivation of the TSC that the Verifier uses to evaluate work. It groups criteria by the work items they apply to and specifies exactly how each criterion will be verified. While TSC captures *what* must be true, the Binding Standard captures *how verification will be performed* at the run level.

### 5.2 Schema

```yaml
# Common metadata (Â§2)
schema_version: "1.0.0"
artifact_type: binding_standard
run_id: ""
revision: 1
created_at: ""
updated_at: ""
created_by: orchestrator
updated_by: orchestrator

# Binding Standard fields
source_tsc_revision: 1          # Revision of tsc.yml this Binding Standard derives from

verification_groups:
  - id: ""                       # Group ID (e.g., "VG001")
    title: ""                    # Descriptive title for the verification group
    description: ""              # What this group covers
    applicable_work_items: []    # Beads entity IDs this group applies to (e.g., ["T001", "T002"])
    criteria:
      - tsc_ref: ""              # References a TSC criterion ID (e.g., "TSC001")
        verification_method: ""  # "file_exists" | "content_check" | "automated_test" | "manual_review"
        verification_steps: []   # Ordered list of strings: exact steps the Verifier executes
        pass_condition: ""       # What constitutes a pass â€” the observable outcome
        fail_condition: ""       # What constitutes a fail â€” the observable outcome
        evidence_required: ""    # What the Verifier must record as evidence (e.g., "file path", "command output")

summary:
  total_criteria: 0              # Count of all criteria across all groups
  must_have_count: 0             # Count of criteria with must_have priority (from TSC)
  should_have_count: 0           # Count of criteria with should_have priority
  nice_to_have_count: 0          # Count of criteria with nice_to_have priority
```

### 5.3 Field Details

| Field | Type | Required | Validation |
|---|---|---|---|
| `source_tsc_revision` | integer | Yes | Must reference an existing revision of `tsc.yml`. â‰¥ 1. |
| `verification_groups` | array of objects | Yes | At least one entry. |
| `verification_groups[].id` | string | Yes | Unique within the artifact. Pattern: `^VG\d{3,}$`. |
| `verification_groups[].title` | string | Yes | Non-empty. |
| `verification_groups[].description` | string | Yes | Non-empty. |
| `verification_groups[].applicable_work_items` | array of strings | Yes | Each must be a valid Beads entity ID. May be empty `[]` if the group applies at the run level rather than specific work items. |
| `verification_groups[].criteria` | array of objects | Yes | At least one entry per group. |
| `verification_groups[].criteria[].tsc_ref` | string | Yes | Must match a `criteria[].id` in `tsc.yml`. Pattern: `^TSC\d{3,}$`. |
| `verification_groups[].criteria[].verification_method` | enum | Yes | One of: `file_exists`, `content_check`, `automated_test`, `manual_review`. |
| `verification_groups[].criteria[].verification_steps` | array of strings | Yes | At least one step. Each step is a concrete, executable instruction. |
| `verification_groups[].criteria[].pass_condition` | string | Yes | Non-empty. Describes the objectively observable state that constitutes a pass. |
| `verification_groups[].criteria[].fail_condition` | string | Yes | Non-empty. Describes the objectively observable state that constitutes a fail. |
| `verification_groups[].criteria[].evidence_required` | string | Yes | Non-empty. What the Verifier must capture and log. |
| `summary.total_criteria` | integer | Yes | Must equal the count of all criteria entries across all groups. |
| `summary.must_have_count` | integer | Yes | Must equal the count of criteria whose TSC source has priority `must_have`. |
| `summary.should_have_count` | integer | Yes | Must equal the count of criteria whose TSC source has priority `should_have`. |
| `summary.nice_to_have_count` | integer | Yes | Must equal the count of criteria whose TSC source has priority `nice_to_have`. |

**Consistency constraint:** Every criterion in `tsc.yml` with status `pending` or `failed` must appear in at least one verification group. No TSC criterion may be unrepresented in the Binding Standard (unless its status is `deferred`).

### 5.4 Example

```yaml
schema_version: "1.0.0"
artifact_type: binding_standard
run_id: "2025-06-15-edikt-bootstrap"
revision: 1
created_at: "2025-06-15T11:00:00Z"
updated_at: "2025-06-15T11:00:00Z"
created_by: orchestrator
updated_by: orchestrator

source_tsc_revision: 1

verification_groups:
  - id: "VG001"
    title: "Governance Standards Documents"
    description: "Verification of DoR, DoD, and Verifier Rubric documents."
    applicable_work_items: ["T001", "T002", "T003"]
    criteria:
      - tsc_ref: "TSC001"
        verification_method: content_check
        verification_steps:
          - "Confirm governance/standards/dor.md exists."
          - "Open the file and locate conditions labeled R1 through R6."
          - "For each condition (R1â€“R6), verify it is phrased as a binary-testable statement â€” it can be evaluated to exactly pass or fail with no subjective judgment."
        pass_condition: "All six conditions R1â€“R6 are present, individually numbered, and each is binary-testable."
        fail_condition: "Any condition R1â€“R6 is missing, unnumbered, or requires subjective judgment to evaluate."
        evidence_required: "List of conditions found with their binary-testability assessment."

      - tsc_ref: "TSC002"
        verification_method: content_check
        verification_steps:
          - "Confirm governance/standards/dod.md exists."
          - "Open the file and locate conditions labeled D1 through D5."
          - "For each condition (D1â€“D5), verify it is phrased as a binary-testable statement."
        pass_condition: "All five conditions D1â€“D5 are present, individually numbered, and each is binary-testable."
        fail_condition: "Any condition D1â€“D5 is missing, unnumbered, or requires subjective judgment to evaluate."
        evidence_required: "List of conditions found with their binary-testability assessment."

      - tsc_ref: "TSC003"
        verification_method: content_check
        verification_steps:
          - "Confirm governance/standards/verifier-rubric.md exists."
          - "Verify sections exist for: Intake, Precondition check, Per-criterion evaluation, Aggregate verdict, Result recording."
          - "Confirm each section describes a concrete procedure, not just a heading."
        pass_condition: "All five verification procedure steps are defined with procedural detail."
        fail_condition: "Any step is missing or is a heading-only placeholder without procedural content."
        evidence_required: "Section titles and summary of procedural content for each step."

  - id: "VG002"
    title: "Agent Definitions"
    description: "Verification of AGENTS.md role definitions."
    applicable_work_items: ["T004"]
    criteria:
      - tsc_ref: "TSC004"
        verification_method: content_check
        verification_steps:
          - "Confirm AGENTS.md exists at the repo root."
          - "Locate role definitions for: Orchestrator, Builder, Verifier, Council Member."
          - "For each role, confirm the presence of: responsibilities section, permissions section, constraints section."
        pass_condition: "All four roles are defined with all three required sections per role."
        fail_condition: "Any role is missing, or any role lacks one or more of the three required sections."
        evidence_required: "Role names found and presence/absence of each section."

summary:
  total_criteria: 4
  must_have_count: 4
  should_have_count: 0
  nice_to_have_count: 0
```

---

## 6. Scope Changes (`scope-changes.yml`)

### 6.1 Purpose

Records all modifications to the Target State, TSC, or Binding Standard after their initial creation. Scope changes maintain the audit trail â€” ensuring that no governance artifact is silently modified. Every change has a rationale, an approver, and explicit before/after traceability.

### 6.2 Schema

```yaml
# Common metadata (Â§2)
schema_version: "1.0.0"
artifact_type: scope_changes
run_id: ""
revision: 1
created_at: ""
updated_at: ""
created_by: orchestrator
updated_by: orchestrator

# Scope Changes fields
changes: []                       # List of scope change records (may be empty)
```

Each entry in `changes`:

```yaml
  - id: ""                        # Change ID (e.g., "SC001")
    timestamp: ""                 # ISO-8601 timestamp of when the change was approved
    requested_by: ""              # Role or identifier of who requested the change
    approved_by: ""               # Role or identifier of who approved (typically "human_stakeholder")
    change_type: ""               # "add_criterion" | "modify_criterion" | "remove_criterion" | "modify_target_state" | "modify_binding_standard"
    rationale: ""                 # Why this change is needed
    affected_artifacts: []        # List of artifact types affected (e.g., ["tsc", "binding_standard"])
    before: ""                    # Description or snapshot of the state before the change
    after: ""                     # Description or snapshot of the state after the change
    affected_tsc_ids: []          # List of TSC criterion IDs affected (e.g., ["TSC001", "TSC007"])
    affected_work_items: []       # List of Beads entity IDs whose criteria or scope are impacted
    resulting_artifact_revisions: # Revision numbers of artifacts after this change is applied
      target_state: null          # New revision of target-state.yml, or null if unchanged
      tsc: null                   # New revision of tsc.yml, or null if unchanged
      binding_standard: null      # New revision of binding-standard.yml, or null if unchanged
```

### 6.3 Field Details

| Field | Type | Required | Validation |
|---|---|---|---|
| `changes` | array of objects | Yes | May be empty `[]` (no changes have occurred). |
| `changes[].id` | string | Yes | Unique within the artifact. Pattern: `^SC\d{3,}$`. |
| `changes[].timestamp` | string (ISO-8601) | Yes | Valid ISO-8601 timestamp. |
| `changes[].requested_by` | string | Yes | Non-empty. A role name or stakeholder identifier. |
| `changes[].approved_by` | string | Yes | Non-empty. Typically `"human_stakeholder"` for material changes. |
| `changes[].change_type` | enum | Yes | One of: `add_criterion`, `modify_criterion`, `remove_criterion`, `modify_target_state`, `modify_binding_standard`. |
| `changes[].rationale` | string | Yes | Non-empty. Explains why the change is needed. |
| `changes[].affected_artifacts` | array of strings | Yes | Each must be one of: `target_state`, `tsc`, `binding_standard`. At least one entry. |
| `changes[].before` | string | Yes | Non-empty. Description of the prior state. |
| `changes[].after` | string | Yes | Non-empty. Description of the new state. |
| `changes[].affected_tsc_ids` | array of strings | Yes | Each must match `^TSC\d{3,}$` or be empty `[]` if only `target_state` is affected. |
| `changes[].affected_work_items` | array of strings | No | Beads entity IDs. May be empty or omitted. |
| `changes[].resulting_artifact_revisions.target_state` | integer \| null | Yes | New revision number or `null` if unchanged. |
| `changes[].resulting_artifact_revisions.tsc` | integer \| null | Yes | New revision number or `null` if unchanged. |
| `changes[].resulting_artifact_revisions.binding_standard` | integer \| null | Yes | New revision number or `null` if unchanged. |

### 6.4 Example

```yaml
schema_version: "1.0.0"
artifact_type: scope_changes
run_id: "2025-06-15-edikt-bootstrap"
revision: 2
created_at: "2025-06-15T11:30:00Z"
updated_at: "2025-06-17T09:00:00Z"
created_by: orchestrator
updated_by: orchestrator

changes:
  - id: "SC001"
    timestamp: "2025-06-17T09:00:00Z"
    requested_by: "orchestrator"
    approved_by: "human_stakeholder"
    change_type: add_criterion
    rationale: >
      During implementation, it became clear that the Beads compaction protocol
      needs explicit verification â€” it was not covered by the original TSC.
    affected_artifacts:
      - tsc
      - binding_standard
    before: "TSC had 6 criteria (TSC001â€“TSC006). No criterion covered compaction."
    after: "TSC now has 7 criteria. TSC007 added: 'Compaction protocol is defined in edikt/memory/compaction-protocol.md and includes triggers, output format, cleanup rules, and reconstruction path.'"
    affected_tsc_ids:
      - "TSC007"
    affected_work_items:
      - "T010"
    resulting_artifact_revisions:
      target_state: null
      tsc: 2
      binding_standard: 2
```

---

## 7. Certification (`certification.yml`)

### 7.1 Purpose

The certification artifact is the formal record that a governed run has been completed and verified. It aggregates the final state of all TSC, links to verification evidence, and records the Orchestrator's and Human Stakeholder's sign-off. The certification packet is stored in `governance/certifications/<run-id>/` alongside a human-readable `README.md` summary.

### 7.2 Schema

```yaml
# Common metadata (Â§2)
schema_version: "1.0.0"
artifact_type: certification
run_id: ""
revision: 1
created_at: ""
updated_at: ""
created_by: orchestrator
updated_by: orchestrator

# Certification fields
title: ""                        # Short title matching the run (â‰¤120 chars)
status: ""                       # "certified" | "certified_with_exceptions" | "not_certified"
certified_at: ""                 # ISO-8601 timestamp of certification (null if not_certified)
certified_by: ""                 # Role or identifier â€” typically "orchestrator" confirmed by "human_stakeholder"

source_artifacts:                # References to the final revisions of all governance artifacts
  target_state:
    path: ""                     # e.g., "runs/2025-06-15-edikt-bootstrap/target-state.yml"
    final_revision: 1
  tsc:
    path: ""
    final_revision: 1
  binding_standard:
    path: ""
    final_revision: 1
  scope_changes:
    path: ""
    final_revision: 1

criteria_results:                # Final status of every TSC criterion
  - tsc_id: ""                   # References a TSC criterion ID
    statement: ""                # The criterion statement (copied for self-contained readability)
    priority: ""                 # "must_have" | "should_have" | "nice_to_have"
    final_status: ""             # "passed" | "failed" | "deferred"
    verification_event_refs: []  # Pointers to verify_result events in events/ logs
    notes: ""                    # Any relevant notes (e.g., reason for deferral)

summary:
  total_criteria: 0
  passed: 0
  failed: 0
  deferred: 0
  must_have_passed: 0            # Count of must_have criteria that passed
  must_have_total: 0             # Total must_have criteria

exceptions: []                   # List of exceptions accepted for certified_with_exceptions status

sign_off:
  - role: ""                     # e.g., "orchestrator", "human_stakeholder"
    timestamp: ""                # ISO-8601
    verdict: ""                  # "approved" | "rejected"
    notes: ""                    # Optional notes
```

### 7.3 Field Details

| Field | Type | Required | Validation |
|---|---|---|---|
| `title` | string | Yes | Non-empty, â‰¤120 characters. |
| `status` | enum | Yes | One of: `certified`, `certified_with_exceptions`, `not_certified`. |
| `certified_at` | string (ISO-8601) \| null | Yes | Must be non-null if status is `certified` or `certified_with_exceptions`. Must be null if `not_certified`. |
| `certified_by` | string | Yes | Non-empty. |
| `source_artifacts.*.path` | string | Yes | Must be a valid file path within the repo. |
| `source_artifacts.*.final_revision` | integer | Yes | Must match the `revision` field in the referenced artifact. â‰¥ 1. |
| `criteria_results` | array of objects | Yes | Must have one entry per TSC criterion. Count must equal TSC `criteria` array length. |
| `criteria_results[].tsc_id` | string | Yes | Must match a `criteria[].id` in `tsc.yml`. |
| `criteria_results[].statement` | string | Yes | Non-empty. Should match the criterion's statement in TSC. |
| `criteria_results[].priority` | enum | Yes | One of: `must_have`, `should_have`, `nice_to_have`. |
| `criteria_results[].final_status` | enum | Yes | One of: `passed`, `failed`, `deferred`. |
| `criteria_results[].verification_event_refs` | array of strings | Yes | At least one entry for `passed` or `failed`. May be empty for `deferred`. |
| `criteria_results[].notes` | string \| null | No | Required if `final_status` is `deferred` (must explain why). |
| `summary.total_criteria` | integer | Yes | Must equal `criteria_results` array length. |
| `summary.passed` | integer | Yes | Must equal count of criteria with `final_status: passed`. |
| `summary.failed` | integer | Yes | Must equal count of criteria with `final_status: failed`. |
| `summary.deferred` | integer | Yes | Must equal count of criteria with `final_status: deferred`. |
| `summary.must_have_passed` | integer | Yes | Must equal count of criteria with priority `must_have` and status `passed`. |
| `summary.must_have_total` | integer | Yes | Must equal count of criteria with priority `must_have`. |
| `exceptions` | array of strings | No | Required and non-empty if status is `certified_with_exceptions`. Each entry describes an accepted exception. |
| `sign_off` | array of objects | Yes | At least one entry. |
| `sign_off[].role` | string | Yes | Non-empty. |
| `sign_off[].timestamp` | string (ISO-8601) | Yes | Valid timestamp. |
| `sign_off[].verdict` | enum | Yes | One of: `approved`, `rejected`. |
| `sign_off[].notes` | string \| null | No | â€” |

**Certification status rules:**

| Status | Conditions |
|---|---|
| `certified` | All `must_have` criteria passed. Zero `failed` criteria of any priority. |
| `certified_with_exceptions` | All `must_have` criteria passed. Some `should_have` or `nice_to_have` criteria are `failed` or `deferred`, and each exception is documented. |
| `not_certified` | One or more `must_have` criteria are `failed` or `deferred`. The run did not meet its binding requirements. |

### 7.4 Example

```yaml
schema_version: "1.0.0"
artifact_type: certification
run_id: "2025-06-15-edikt-bootstrap"
revision: 1
created_at: "2025-06-20T16:00:00Z"
updated_at: "2025-06-20T16:00:00Z"
created_by: orchestrator
updated_by: orchestrator

title: "EDIKT Operational Substrate"
status: certified_with_exceptions
certified_at: "2025-06-20T16:00:00Z"
certified_by: "orchestrator"

source_artifacts:
  target_state:
    path: "runs/2025-06-15-edikt-bootstrap/target-state.yml"
    final_revision: 1
  tsc:
    path: "runs/2025-06-15-edikt-bootstrap/tsc.yml"
    final_revision: 2
  binding_standard:
    path: "runs/2025-06-15-edikt-bootstrap/binding-standard.yml"
    final_revision: 2
  scope_changes:
    path: "runs/2025-06-15-edikt-bootstrap/scope-changes.yml"
    final_revision: 2

criteria_results:
  - tsc_id: "TSC001"
    statement: "governance/standards/dor.md exists and contains conditions R1â€“R6 as individually numbered, binary-testable conditions."
    priority: must_have
    final_status: passed
    verification_event_refs:
      - "events/verify-2025-06-15-edikt-bootstrap.jsonl#TSC001"
    notes: null

  - tsc_id: "TSC002"
    statement: "governance/standards/dod.md exists and contains conditions D1â€“D5 as individually numbered, binary-testable conditions."
    priority: must_have
    final_status: passed
    verification_event_refs:
      - "events/verify-2025-06-15-edikt-bootstrap.jsonl#TSC002"
    notes: null

  - tsc_id: "TSC003"
    statement: "governance/standards/verifier-rubric.md exists and defines a verification procedure."
    priority: must_have
    final_status: passed
    verification_event_refs:
      - "events/verify-2025-06-15-edikt-bootstrap.jsonl#TSC003"
    notes: null

  - tsc_id: "TSC004"
    statement: "AGENTS.md exists and defines Orchestrator, Builder, Verifier, and Council Member roles."
    priority: must_have
    final_status: passed
    verification_event_refs:
      - "events/verify-2025-06-15-edikt-bootstrap.jsonl#TSC004"
    notes: null

  - tsc_id: "TSC005"
    statement: "A governed run can be executed manually using only authored runbooks and templates."
    priority: must_have
    final_status: passed
    verification_event_refs:
      - "events/verify-2025-06-15-edikt-bootstrap.jsonl#TSC005"
    notes: null

  - tsc_id: "TSC006"
    statement: "Each governance artifact schema has a populated example instance."
    priority: should_have
    final_status: deferred
    verification_event_refs: []
    notes: "Deferred to next run. Examples exist in the Artifact Schema Catalog document but have not been validated as standalone YAML files."

  - tsc_id: "TSC007"
    statement: "Compaction protocol is defined with triggers, output format, cleanup rules, and reconstruction path."
    priority: must_have
    final_status: passed
    verification_event_refs:
      - "events/verify-2025-06-15-edikt-bootstrap.jsonl#TSC007"
    notes: null

summary:
  total_criteria: 7
  passed: 6
  failed: 0
  deferred: 1
  must_have_passed: 6
  must_have_total: 6

exceptions:
  - "TSC006 (should_have) deferred: example instances exist in documentation but were not extracted and validated as standalone YAML files. Accepted because the examples are functional within the catalog document."

sign_off:
  - role: "orchestrator"
    timestamp: "2025-06-20T16:00:00Z"
    verdict: approved
    notes: "All must-have criteria met. One should-have deferred with documented rationale."
  - role: "human_stakeholder"
    timestamp: "2025-06-20T16:30:00Z"
    verdict: approved
    notes: "Accepted. TSC006 deferral is reasonable for bootstrap phase."
```

---

## 8. Versioning Strategy

### 8.1 Revision Numbering

Each artifact carries an internal `revision` field that tracks changes within a run:

- **Revision 1** is the initial creation.
- **Each material update** increments the revision by 1.
- Material updates include: adding, modifying, or removing content fields. Updating only `updated_at` without changing content fields does not warrant a revision increment.
- The `scope-changes.yml` artifact's revision increments each time a new change record is appended to the `changes` array.

### 8.2 Schema Versioning

The `schema_version` field uses semantic versioning (semver):

| Change Type | Version Bump | Example |
|---|---|---|
| Adding an optional field | Minor (`x.Y.z`) | `1.0.0` â†’ `1.1.0` |
| Adding a required field | Major (`X.y.z`) | `1.0.0` â†’ `2.0.0` |
| Removing or renaming a field | Major (`X.y.z`) | `1.0.0` â†’ `2.0.0` |
| Fixing a typo in field descriptions | Patch (`x.y.Z`) | `1.0.0` â†’ `1.0.1` |
| Changing a field's type | Major (`X.y.z`) | `1.0.0` â†’ `2.0.0` |
| Adding a new enum value | Minor (`x.Y.z`) | `1.0.0` â†’ `1.1.0` |

All artifacts in this catalog begin at `schema_version: "1.0.0"`.

### 8.3 Cross-Artifact Revision Tracking

Artifacts reference each other's revisions to maintain consistency:

| Artifact | References |
|---|---|
| TSC | `source_target_state_revision` â†’ Target State revision |
| Binding Standard | `source_tsc_revision` â†’ TSC revision |
| Scope Changes | `resulting_artifact_revisions` â†’ new revisions of affected artifacts |
| Certification | `source_artifacts.*.final_revision` â†’ final revisions of all artifacts |

**Consistency rule:** When a scope change modifies TSC, the Binding Standard must be re-derived from the new TSC revision. The new Binding Standard's `source_tsc_revision` must match the updated TSC's `revision`. The scope change record must reflect the resulting revision numbers.

### 8.4 Git Integration

- Every artifact revision is committed to Git.
- Commit messages reference the artifact type, run ID, and revision number (e.g., `"tsc rev 2 for run 2025-06-15-edikt-bootstrap: added TSC007 per SC001"`).
- Git history provides the full timeline of changes. The `revision` field provides a faster, in-artifact reference without needing `git log`.

---

## 9. Artifact Permissions by Role

Per AGENTS.md, artifact access is controlled by role:

| Artifact | Orchestrator | Builder | Verifier | Council Member |
|---|---|---|---|---|
| `target-state.yml` | Read/Write | Read | Read | Read |
| `tsc.yml` | Read/Write | Read | Read | Read |
| `binding-standard.yml` | Read/Write | Read | Read | Read |
| `scope-changes.yml` | Read/Write | â€” | â€” | â€” |
| `certification.yml` | Read/Write | â€” | Read | â€” |

- **Builder** reads governance artifacts for context but never modifies them.
- **Verifier** reads the Binding Standard to execute verification. Reads Certification to confirm sign-off.
- **Council Members** read governance artifacts as deliberation inputs.
- **Human Stakeholder** has implicit read/approve authority on all artifacts.

---

## 10. Relationship to Other Documents

| Document | Relationship |
|---|---|
| **Repo Scaffold Spec (Doc 1)** | Defines where templates, schemas, and runtime artifacts live in the directory structure. |
| **AGENTS.md (Doc 2)** | Defines which roles can read/write each artifact (Â§9 above). |
| **Governance Standards (Doc 3)** | DoR conditions R7â€“R9 reference `run_id`, `tsc_ref`, and `binding_standard_ref`. DoD conditions D6â€“D7 reference Binding Standard and scope changes. |
| **Beads v0 Schema (Doc 4)** | Beads work items reference TSC via `acceptance_criteria[].tsc_ref` and the Binding Standard via `binding_standard_ref`. |
| **Directive Phase Model (Doc 6)** | Will define which phases produce/consume each artifact. |
| **Command Catalog (Doc 8)** | Will define `edikt:tsc`, `edikt:bind`, `edikt:certify` commands that create/update these artifacts. |

---

## 11. Validation Checklist

This document satisfies its acceptance criteria if:

- [ ] Schema definitions exist for all five artifacts: target-state, tsc, binding-standard, scope-changes, certification
- [ ] Each schema defines required vs. optional fields with types and validation rules
- [ ] Each schema includes field-level enumerations where applicable
- [ ] Realistic, populated example instances exist for all five artifacts
- [ ] An agent can produce a valid artifact of each type using only the schema and examples in this document
- [ ] A Verifier can validate artifact completeness by checking fields against the schema
- [ ] The versioning strategy (Â§8) covers revision numbering, schema versioning, and cross-artifact consistency
- [ ] All examples use consistent run ID and cross-reference each other coherently
