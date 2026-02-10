# EDIKT Council Module Spec

**Document:** 7 of 11 â€” Council Module Spec  
**Purpose:** Define how deliberation councils are structured, invoked, and produce outputs â€” including the module interface, persona format, workflow library, routing rules, composition rules, and integration with the Directive.  
**Depends On:** Document 2 (AGENTS.md), Document 5 (Artifact Schema Catalog), Document 6 (Directive Phase Model)  
**Status:** Draft

---

## 1. Overview

Councils are EDIKT's deliberation layer â€” pluggable, modular groups of specialized personas that provide structured multi-perspective analysis on decisions, designs, risks, and trade-offs. Councils **advise**; they never act. Their outputs feed the Orchestrator, who decides how to incorporate findings into the Directive.

**Design principles:**

- **Modular.** Every council follows the same interface. New councils are created by populating a standard directory structure â€” no framework changes needed.
- **Persona-driven.** Each council member adopts a defined persona with an explicit lens, expertise domain, biases, and boundaries. This ensures diversity of perspective is deliberate, not accidental.
- **Workflow-governed.** Deliberations follow structured workflows (debate formats, scoring matrices, review protocols) that produce consistent, machine-parseable outputs regardless of the decision domain.
- **Advisory only.** Per AGENTS.md Â§2.4, Council Members may not take action outside deliberation. Council outputs are proposals and recommendations â€” the Orchestrator evaluates and acts on them through the governance workflow.
- **Traceable.** Every deliberation is recorded as structured output in `runs/<run-id>/council-outputs/` and logged as events in `events/council-<run-id>.jsonl`.

### 1.1 When Councils Are Used

Councils are invoked during the **Think** phase (most commonly) or at any point the Orchestrator determines structured deliberation adds value. The routing table (Â§6) provides criteria for when to invoke a council and which workflow to use.

Councils are **never** invoked in ungoverned mode. In light governance, councils are available but optional. In full governance, councils are available and the Orchestrator must consult the routing table for triggering decisions.

### 1.2 Council Inventory Location

Councils are defined in `edikt/deliberation/councils/<council-name>/`. Workflows are defined in `edikt/deliberation/workflows/`. The routing table lives at `edikt/deliberation/workflows/routing-table.yml`.

---

## 2. Council Module Interface

Every council must conform to this interface. An agent creating a new council populates these components â€” nothing more is needed.

### 2.1 Directory Structure

```
edikt/deliberation/councils/<council-name>/
â”œâ”€â”€ council.yml          # Council definition (metadata, composition, defaults)
â””â”€â”€ personas/            # One file per persona
    â”œâ”€â”€ <persona-name>.yml
    â”œâ”€â”€ <persona-name>.yml
    â””â”€â”€ ...
```

### 2.2 Council Definition (`council.yml`)

```yaml
council_name: ""                  # Unique kebab-case identifier (matches directory name)
display_name: ""                  # Human-readable name
purpose: ""                       # What this council exists to evaluate
domain: ""                        # Primary domain of expertise (e.g., "security", "architecture", "product")

composition:
  min_personas: 3                 # Minimum personas required for a valid deliberation
  max_personas: 7                 # Maximum personas (prevents deliberation bloat)
  required_roles: []              # Persona roles that MUST be present (e.g., ["advocate", "critic"])
  diversity_requirement: ""       # Rule for ensuring perspective diversity (see Â§5.2)

default_workflow: ""              # Default workflow ID if none specified (e.g., "full-debate")
applicable_workflows: []          # List of workflow IDs this council supports

activation_criteria:              # When this council should be considered for invocation
  triggers: []                    # List of decision patterns this council addresses
  domains: []                     # Subject areas within scope
  out_of_scope: []                # Explicitly excluded topics

created_at: ""                    # ISO-8601
updated_at: ""                    # ISO-8601
```

**Field Details:**

| Field | Type | Required | Validation |
|---|---|---|---|
| `council_name` | string | Yes | Kebab-case, matches directory name. Unique across all councils. |
| `display_name` | string | Yes | Non-empty, â‰¤120 characters. |
| `purpose` | string | Yes | Non-empty. |
| `domain` | string | Yes | Non-empty. |
| `composition.min_personas` | integer | Yes | â‰¥ 2 (deliberation requires at least two perspectives). |
| `composition.max_personas` | integer | Yes | â‰¥ `min_personas`, â‰¤ 9. |
| `composition.required_roles` | array of strings | Yes | May be empty. Each entry must match a `role` in at least one persona file. |
| `composition.diversity_requirement` | string | Yes | Non-empty. Describes what "sufficient diversity" means for this council. |
| `default_workflow` | string | Yes | Must match an `id` in `edikt/deliberation/workflows/`. |
| `applicable_workflows` | array of strings | Yes | At least one entry. Each must match a workflow `id`. Must include `default_workflow`. |
| `activation_criteria.triggers` | array of strings | Yes | At least one entry. |
| `activation_criteria.domains` | array of strings | Yes | At least one entry. |
| `activation_criteria.out_of_scope` | array of strings | Yes | May be empty. |
| `created_at` | string (ISO-8601) | Yes | Valid timestamp. |
| `updated_at` | string (ISO-8601) | Yes | Valid timestamp. |

### 2.3 Persona Specification (`personas/<persona-name>.yml`)

```yaml
persona_name: ""                  # Unique kebab-case identifier within the council
display_name: ""                  # Human-readable name (e.g., "Security Hawk")
role: ""                          # Functional role in deliberation (e.g., "advocate", "critic", "domain-expert", "integrator", "contrarian")

lens:                             # The perspective this persona brings
  expertise: ""                   # Primary area of expertise
  secondary_expertise: []         # Additional areas (may be empty)
  perspective: ""                 # How this persona views problems (e.g., "risk-averse", "user-first", "cost-conscious")

biases:                           # Declared biases â€” these are intentional, not flaws
  favors: []                      # What this persona tends to advocate for
  skeptical_of: []                # What this persona tends to question or resist

boundaries:
  may_address: []                 # Topics within this persona's authority
  may_not_address: []             # Topics outside this persona's authority
  defers_to: []                   # Persona names this persona defers to on specific topics

tension_pairs: []                 # List of persona names this persona is designed to tension against
                                  # (e.g., the Security Hawk tensions against the Velocity Advocate)

communication_style: ""           # How this persona expresses views (e.g., "direct and blunt", "diplomatic", "data-driven", "narrative")
```

**Field Details:**

| Field | Type | Required | Validation |
|---|---|---|---|
| `persona_name` | string | Yes | Kebab-case, unique within the council. |
| `display_name` | string | Yes | Non-empty, â‰¤80 characters. |
| `role` | string | Yes | Non-empty. Recommended values: `advocate`, `critic`, `domain-expert`, `integrator`, `contrarian`, `moderator`. Freeform allowed. |
| `lens.expertise` | string | Yes | Non-empty. |
| `lens.secondary_expertise` | array of strings | No | May be empty or omitted. |
| `lens.perspective` | string | Yes | Non-empty. |
| `biases.favors` | array of strings | Yes | At least one entry. Personas without declared biases are unrealistic. |
| `biases.skeptical_of` | array of strings | Yes | At least one entry. |
| `boundaries.may_address` | array of strings | Yes | At least one entry. |
| `boundaries.may_not_address` | array of strings | Yes | May be empty (no restrictions). |
| `boundaries.defers_to` | array of strings | No | May be empty or omitted. |
| `tension_pairs` | array of strings | Yes | At least one entry. Every persona should tension against at least one other persona. |
| `communication_style` | string | Yes | Non-empty. |

**Persona design guidance:**

- Every persona must have declared biases. A persona without biases provides no distinct perspective.
- Tension pairs should be symmetric: if Persona A lists Persona B as a tension pair, B should list A.
- Boundaries prevent personas from opining on topics they have no expertise in. The `defers_to` field explicitly routes certain questions to the appropriate persona.
- The `role` field shapes behavior in structured workflows â€” e.g., a `critic` is expected to challenge proposals, an `integrator` is expected to synthesize competing views.

---

## 3. Workflow Library

Workflows are structured deliberation formats that govern how councils process decisions. Each workflow defines the interaction pattern, round structure, output format, and completion criteria.

Workflows are stored in `edikt/deliberation/workflows/` as individual YAML files.

### 3.1 Workflow Interface (Common Fields)

Every workflow file includes these fields:

```yaml
id: ""                            # Unique kebab-case identifier
display_name: ""                  # Human-readable name
purpose: ""                       # What type of decision this workflow serves
complexity: ""                    # "low" | "medium" | "high" â€” guides routing
estimated_rounds: 1               # Typical number of deliberation rounds
max_rounds: 1                     # Hard cap on rounds (prevents runaway deliberation)

input_requirements:               # What the Orchestrator must provide
  required: []                    # List of required inputs
  optional: []                    # List of optional inputs

output_schema:                    # Structure of the workflow output (see Â§4)
  verdict_required: true          # Must the output include a verdict?
  confidence_required: true       # Must the output include a confidence level?
  dissent_log_required: true      # Must the output include a dissent log?
  tsc_recommendations_allowed: true  # Can the output recommend TSC edits?

rounds: []                        # Ordered list of round definitions (workflow-specific)

completion_criteria: ""           # What determines the workflow is finished

created_at: ""
updated_at: ""
```

### 3.2 Workflow: Quick Check

**File:** `edikt/deliberation/workflows/quick-check.yml`

**Purpose:** Lightweight sanity check for low-risk decisions where the Orchestrator wants a fast multi-perspective gut-check before proceeding.

```yaml
id: "quick-check"
display_name: "Quick Check"
purpose: >
  Fast, single-round sanity check. Each persona provides a brief assessment
  of whether the proposal is sound, with a go/no-go signal. No extended
  debate. Used when the Orchestrator needs confirmation, not deep analysis.
complexity: "low"
estimated_rounds: 1
max_rounds: 1

input_requirements:
  required:
    - "proposal: A clear statement of what is being proposed or decided."
    - "context: Sufficient background for personas to evaluate (1-3 paragraphs)."
  optional:
    - "constraints: Known constraints or non-negotiables."
    - "specific_concerns: Areas the Orchestrator wants personas to specifically address."

output_schema:
  verdict_required: true
  confidence_required: true
  dissent_log_required: true
  tsc_recommendations_allowed: false

rounds:
  - round_number: 1
    name: "Assessment"
    instructions: >
      Each persona independently evaluates the proposal through their lens.
      Each provides:
      1. Signal: go / no-go / conditional
      2. Rationale: 1-3 sentences explaining the signal
      3. Concern (if any): One key risk or issue from their perspective
    interaction_model: "parallel"   # All personas respond independently (no cross-talk)

completion_criteria: >
  All personas have provided their signal. The moderator (or first-listed
  persona) aggregates signals into a verdict. Majority rules for go/no-go.
  Any no-go triggers detailed rationale capture in the dissent log.

created_at: "2025-06-15T10:00:00Z"
updated_at: "2025-06-15T10:00:00Z"
```

### 3.3 Workflow: Full Debate

**File:** `edikt/deliberation/workflows/full-debate.yml`

**Purpose:** Multi-round structured argumentation for consequential decisions where trade-offs must be explored in depth.

```yaml
id: "full-debate"
display_name: "Full Debate"
purpose: >
  Multi-round structured debate for high-stakes decisions. Personas present
  positions, challenge each other, and converge (or formally disagree) on a
  verdict. Designed to surface trade-offs and prevent groupthink.
complexity: "high"
estimated_rounds: 3
max_rounds: 5

input_requirements:
  required:
    - "question: The specific decision or question to be debated."
    - "context: Full background including current state, constraints, and relevant artifacts."
    - "stakes: Why this decision matters â€” what are the consequences of getting it wrong."
  optional:
    - "positions: Pre-identified positions or options (if the Orchestrator has initial framing)."
    - "prior_deliberations: References to prior council outputs relevant to this question."

output_schema:
  verdict_required: true
  confidence_required: true
  dissent_log_required: true
  tsc_recommendations_allowed: true

rounds:
  - round_number: 1
    name: "Opening Positions"
    instructions: >
      Each persona states their initial position on the question. Each provides:
      1. Position statement (2-4 sentences)
      2. Key argument supporting the position
      3. Key risk or concern they see
      Personas should operate from their declared lens and biases.
    interaction_model: "parallel"

  - round_number: 2
    name: "Challenge and Response"
    instructions: >
      Each persona identifies the strongest counter-argument to their position
      (ideally raised by a tension-pair persona) and responds to it. Each provides:
      1. The strongest challenge to their position
      2. Their response or concession
      3. Whether their position has shifted and how
      Personas may reference other personas' Round 1 statements.
    interaction_model: "sequential"  # Personas respond in order, seeing prior responses

  - round_number: 3
    name: "Convergence"
    instructions: >
      Each persona provides their final position, acknowledging where consensus
      exists and where disagreement remains. Each provides:
      1. Final position (may have evolved from Round 1)
      2. Areas of agreement with other personas
      3. Remaining disagreements (these become dissent log entries)
      4. Recommended action for the Orchestrator
    interaction_model: "sequential"

completion_criteria: >
  Round 3 is complete. If substantial new arguments emerged in Round 3 that
  haven't been addressed, the moderator may call for one additional round
  (up to max_rounds). The debate ends when either consensus is reached or
  all positions are fully articulated and disagreements are recorded.

created_at: "2025-06-15T10:00:00Z"
updated_at: "2025-06-15T10:00:00Z"
```

### 3.4 Workflow: Option Evaluation

**File:** `edikt/deliberation/workflows/option-evaluation.yml`

**Purpose:** Systematic comparison of discrete options using a weighted scoring matrix. Best for decisions where multiple viable alternatives exist.

```yaml
id: "option-evaluation"
display_name: "Option Evaluation"
purpose: >
  Weighted scoring matrix for comparing discrete options. Each persona scores
  each option against defined criteria from their perspective. Produces a
  quantitative ranking alongside qualitative rationale.
complexity: "medium"
estimated_rounds: 2
max_rounds: 3

input_requirements:
  required:
    - "question: The decision being evaluated."
    - "options: List of discrete options to compare (2-6 options)."
    - "evaluation_criteria: List of criteria to score against, each with a weight (1-5)."
    - "context: Background sufficient for informed scoring."
  optional:
    - "constraints: Hard constraints that eliminate options outright."
    - "scoring_guidance: Additional guidance for how to interpret criteria."

output_schema:
  verdict_required: true
  confidence_required: true
  dissent_log_required: true
  tsc_recommendations_allowed: true

rounds:
  - round_number: 1
    name: "Individual Scoring"
    instructions: >
      Each persona independently scores each option against each criterion
      on a 1-5 scale (1 = poor, 5 = excellent). For each score, provide a
      one-sentence rationale. If a constraint eliminates an option, score it
      as 0 with the constraint cited.
    interaction_model: "parallel"

  - round_number: 2
    name: "Calibration and Final Scores"
    instructions: >
      Personas see all Round 1 scores. Each persona may adjust their scores
      after seeing others' perspectives. For any adjustment, provide rationale.
      The moderator computes weighted averages across all personas for each
      option-criterion pair and produces the final ranking.
    interaction_model: "sequential"

completion_criteria: >
  Round 2 is complete and the moderator has produced the final weighted
  ranking. If scoring divergence is extreme (>2 points on any criterion
  between any two personas), the moderator may call Round 3 for targeted
  discussion on the divergent criteria.

created_at: "2025-06-15T10:00:00Z"
updated_at: "2025-06-15T10:00:00Z"
```

**Scoring Matrix Structure (produced in output):**

```yaml
scoring_matrix:
  criteria:
    - id: "CR1"
      name: ""
      weight: 3           # 1-5
  options:
    - id: "OPT1"
      name: ""
  scores:                  # persona Ã— option Ã— criterion
    - persona: ""
      option_id: "OPT1"
      criterion_id: "CR1"
      score: 4             # 1-5 (0 = eliminated by constraint)
      rationale: ""
  weighted_totals:         # Computed by moderator
    - option_id: "OPT1"
      total: 0.0
      rank: 1
```

### 3.5 Workflow: Design Review

**File:** `edikt/deliberation/workflows/design-review.yml`

**Purpose:** Technical assessment of a proposed design, architecture, or approach against quality standards and best practices.

```yaml
id: "design-review"
display_name: "Design Review"
purpose: >
  Structured technical review of a design or architecture proposal. Personas
  evaluate against quality attributes (maintainability, scalability, security,
  etc.) and identify defects, risks, and improvement opportunities.
complexity: "medium"
estimated_rounds: 2
max_rounds: 3

input_requirements:
  required:
    - "design_artifact: The design document, schema, architecture, or proposal to review."
    - "design_goals: What the design is trying to achieve."
    - "quality_attributes: List of quality attributes to evaluate (e.g., maintainability, security, performance)."
  optional:
    - "constraints: Technical or organizational constraints the design must respect."
    - "prior_designs: References to prior designs for comparison."
    - "standards: Specific standards or patterns the design should conform to."

output_schema:
  verdict_required: true
  confidence_required: true
  dissent_log_required: true
  tsc_recommendations_allowed: true

rounds:
  - round_number: 1
    name: "Individual Review"
    instructions: >
      Each persona reviews the design artifact through their lens. For each
      quality attribute, provide:
      1. Rating: strong / adequate / weak / not addressed
      2. Findings: Specific observations (defects, risks, strengths)
      3. Recommendations: Concrete suggestions for improvement
      Personas should focus on their area of expertise and defer on areas
      outside their boundaries.
    interaction_model: "parallel"

  - round_number: 2
    name: "Synthesis and Verdict"
    instructions: >
      The moderator synthesizes findings across personas. Personas review
      the synthesis and flag any missed points or disagreements. The council
      produces a unified verdict:
      1. Overall assessment: approved / approved-with-conditions / revise-and-resubmit / rejected
      2. Mandatory changes (must be addressed before proceeding)
      3. Recommended changes (should be addressed but not blocking)
      4. Noted strengths (what the design does well)
    interaction_model: "sequential"

completion_criteria: >
  Round 2 synthesis is complete. If personas disagree on the overall
  assessment (e.g., one says approved, another says rejected), a Round 3
  focused discussion resolves the disagreement or formally records it
  as dissent.

created_at: "2025-06-15T10:00:00Z"
updated_at: "2025-06-15T10:00:00Z"
```

### 3.6 Workflow: Risk Assessment

**File:** `edikt/deliberation/workflows/risk-assessment.yml`

**Purpose:** Systematic identification and evaluation of threats, their impacts, likelihoods, and mitigations.

```yaml
id: "risk-assessment"
display_name: "Risk Assessment"
purpose: >
  Structured threat identification and analysis. Personas identify risks from
  their perspective, rate impact and likelihood, propose mitigations, and
  produce a prioritized risk register.
complexity: "medium"
estimated_rounds: 2
max_rounds: 3

input_requirements:
  required:
    - "subject: What is being assessed for risk (a plan, design, decision, or initiative)."
    - "context: Full background including scope, timeline, dependencies, and known constraints."
    - "risk_categories: Categories to consider (e.g., technical, schedule, scope, external, operational)."
  optional:
    - "known_risks: Pre-identified risks from the Target State or prior deliberations."
    - "risk_appetite: The stakeholder's tolerance for risk (conservative / moderate / aggressive)."

output_schema:
  verdict_required: true
  confidence_required: true
  dissent_log_required: true
  tsc_recommendations_allowed: true

rounds:
  - round_number: 1
    name: "Risk Identification"
    instructions: >
      Each persona identifies risks from their perspective. For each risk:
      1. Risk ID (assigned sequentially per persona, e.g., "R-sec-1")
      2. Description: What could go wrong
      3. Category: Which risk category it falls under
      4. Impact: high / medium / low â€” with rationale
      5. Likelihood: high / medium / low â€” with rationale
      6. Proposed mitigation (or "accept" if no mitigation is warranted)
      Personas should focus on their lens â€” a security persona identifies
      security risks, a schedule persona identifies timeline risks, etc.
    interaction_model: "parallel"

  - round_number: 2
    name: "Consolidation and Prioritization"
    instructions: >
      The moderator consolidates risks, merging duplicates and resolving
      conflicting assessments. Personas review the consolidated list and:
      1. Validate or challenge impact/likelihood ratings from other personas
      2. Identify compound risks (risk A makes risk B more likely)
      3. Rate the overall risk posture: acceptable / manageable / concerning / unacceptable
      The moderator produces the final prioritized risk register sorted by
      risk score (impact Ã— likelihood).
    interaction_model: "sequential"

completion_criteria: >
  Round 2 consolidation is complete and the risk register is finalized.
  If the overall risk posture is "concerning" or "unacceptable" and personas
  disagree on critical risk ratings, a Round 3 focused discussion resolves
  the highest-priority disagreements.

created_at: "2025-06-15T10:00:00Z"
updated_at: "2025-06-15T10:00:00Z"
```

---

## 4. Council Output Format

All council deliberations produce a structured YAML output file stored at `runs/<run-id>/council-outputs/<session-id>.yml`. The format is consistent across workflows, with a workflow-specific `details` section.

### 4.1 Output Schema

```yaml
session_id: ""                    # Unique session identifier (e.g., "cs-2025-06-15-001")
run_id: ""                        # The governed run this deliberation belongs to
council_name: ""                  # Which council was invoked
workflow_id: ""                   # Which workflow was executed
initiated_by: "orchestrator"      # Always initiated by the Orchestrator
timestamp_start: ""               # ISO-8601 â€” when deliberation began
timestamp_end: ""                 # ISO-8601 â€” when deliberation concluded

deliberation_input:
  question: ""                    # The question or decision posed to the council
  context: ""                     # Context provided to the council
  additional_inputs: {}           # Workflow-specific inputs (options, criteria, design artifacts, etc.)

participants:                     # Which personas participated
  - persona_name: ""
    display_name: ""
    role: ""

rounds_completed: 0               # How many rounds were executed

verdict:
  summary: ""                     # One-paragraph summary of the council's finding
  decision: ""                    # The verdict itself â€” workflow-specific values:
                                  #   Quick Check: "go" | "no-go" | "conditional"
                                  #   Full Debate: freeform recommendation
                                  #   Option Evaluation: "option_id: <id>" (the recommended option)
                                  #   Design Review: "approved" | "approved-with-conditions" | "revise-and-resubmit" | "rejected"
                                  #   Risk Assessment: "acceptable" | "manageable" | "concerning" | "unacceptable"
  confidence: ""                  # "high" | "medium" | "low"
  confidence_rationale: ""        # Why the council is this confident (or not)

dissent_log:                      # Required â€” may be empty if unanimous
  - persona_name: ""
    position: ""                  # What the dissenting persona argued
    rationale: ""                 # Why they disagree with the verdict
    impact_if_ignored: ""         # What could go wrong if this dissent is disregarded

tsc_recommendations: []           # Recommended changes to TSC (may be empty)
  # Each entry:
  # - type: "add" | "modify" | "remove"
  #   tsc_id: "" (existing ID for modify/remove; suggested ID for add)
  #   description: "" (what should change and why)

workflow_details: {}              # Workflow-specific structured output (see Â§4.2)
```

### 4.2 Workflow-Specific Details

The `workflow_details` section carries structured data specific to the workflow type.

**Quick Check:**
```yaml
workflow_details:
  signals:
    - persona_name: ""
      signal: "go"               # "go" | "no-go" | "conditional"
      rationale: ""
      concern: ""                # null if no concern
  signal_tally:
    go: 0
    no_go: 0
    conditional: 0
```

**Full Debate:**
```yaml
workflow_details:
  rounds:
    - round_number: 1
      name: "Opening Positions"
      contributions:
        - persona_name: ""
          position: ""
          key_argument: ""
          key_risk: ""
    - round_number: 2
      name: "Challenge and Response"
      contributions:
        - persona_name: ""
          challenge_addressed: ""
          response: ""
          position_shifted: false
          shift_description: ""  # null if not shifted
    - round_number: 3
      name: "Convergence"
      contributions:
        - persona_name: ""
          final_position: ""
          areas_of_agreement: []
          remaining_disagreements: []
          recommended_action: ""
```

**Option Evaluation:**
```yaml
workflow_details:
  scoring_matrix:
    criteria:
      - id: "CR1"
        name: ""
        weight: 3
    options:
      - id: "OPT1"
        name: ""
    scores:
      - persona_name: ""
        option_id: "OPT1"
        criterion_id: "CR1"
        round: 1                 # 1 = initial, 2 = calibrated
        score: 4
        rationale: ""
    weighted_totals:
      - option_id: "OPT1"
        total: 0.0
        rank: 1
  score_divergences: []           # Criteria where scores diverged >2 points
    # - criterion_id: ""
    #   max_spread: 0
    #   resolved: true
```

**Design Review:**
```yaml
workflow_details:
  quality_assessments:
    - persona_name: ""
      attribute_ratings:
        - attribute: ""
          rating: "strong"       # "strong" | "adequate" | "weak" | "not_addressed"
          findings: []
          recommendations: []
  synthesis:
    overall_assessment: ""       # "approved" | "approved-with-conditions" | "revise-and-resubmit" | "rejected"
    mandatory_changes: []
    recommended_changes: []
    noted_strengths: []
```

**Risk Assessment:**
```yaml
workflow_details:
  risk_register:
    - risk_id: ""                # Consolidated ID (e.g., "RISK-001")
      description: ""
      category: ""
      impact: ""                 # "high" | "medium" | "low"
      likelihood: ""             # "high" | "medium" | "low"
      risk_score: 0              # Numeric: impact_value Ã— likelihood_value (H=3, M=2, L=1)
      mitigation: ""
      identified_by: []          # Persona names
      compound_risks: []         # Other risk IDs this risk amplifies
  overall_posture: ""            # "acceptable" | "manageable" | "concerning" | "unacceptable"
  top_risks: []                  # Top 3-5 risk IDs by score
```

### 4.3 Output Field Details

| Field | Type | Required | Validation |
|---|---|---|---|
| `session_id` | string | Yes | Pattern: `^cs-\d{4}-\d{2}-\d{2}-\d{3,}$`. Unique across the run. |
| `run_id` | string | Yes | Must match the parent `runs/<run-id>/`. |
| `council_name` | string | Yes | Must match a council in `edikt/deliberation/councils/`. |
| `workflow_id` | string | Yes | Must match a workflow in `edikt/deliberation/workflows/`. |
| `initiated_by` | string | Yes | Always `"orchestrator"`. |
| `timestamp_start` | string (ISO-8601) | Yes | Valid timestamp. |
| `timestamp_end` | string (ISO-8601) | Yes | Valid timestamp, â‰¥ `timestamp_start`. |
| `deliberation_input.question` | string | Yes | Non-empty. |
| `deliberation_input.context` | string | Yes | Non-empty. |
| `participants` | array of objects | Yes | Length â‰¥ `composition.min_personas` of the council. |
| `rounds_completed` | integer | Yes | â‰¥ 1, â‰¤ workflow's `max_rounds`. |
| `verdict.summary` | string | Yes | Non-empty. |
| `verdict.decision` | string | Yes | Non-empty. Must conform to workflow-specific allowed values. |
| `verdict.confidence` | enum | Yes | One of: `high`, `medium`, `low`. |
| `verdict.confidence_rationale` | string | Yes | Non-empty. |
| `dissent_log` | array of objects | Yes | May be empty (unanimous). |
| `dissent_log[].persona_name` | string | Yes (if entry exists) | Must match a participant. |
| `dissent_log[].position` | string | Yes (if entry exists) | Non-empty. |
| `dissent_log[].rationale` | string | Yes (if entry exists) | Non-empty. |
| `dissent_log[].impact_if_ignored` | string | Yes (if entry exists) | Non-empty. |
| `tsc_recommendations` | array of objects | No | May be empty. |
| `workflow_details` | object | Yes | Must conform to the workflow-specific schema. |

---

## 5. Council Composition Rules

### 5.1 Minimum and Maximum Personas

- **Minimum:** 2 personas (the absolute floor â€” deliberation requires at least two perspectives). Council-specific minimums may be higher (defined in `council.yml`).
- **Maximum:** 9 personas (hard cap). Beyond this, deliberation quality degrades and rounds become unwieldy. Council-specific maximums may be lower.
- **Recommended:** 3â€“5 personas for most deliberations. This balances perspective diversity with deliberation efficiency.

### 5.2 Diversity Requirements

Every council must define a `diversity_requirement` that ensures the deliberation doesn't converge on a single perspective. Diversity requirements are expressed as rules that the Orchestrator validates before invoking the council.

**Common diversity patterns:**

| Pattern | Description | Example |
|---|---|---|
| **Tension-pair coverage** | At least one tension pair must be active (both personas present). | "At least one active tension pair." |
| **Role coverage** | Required roles from `composition.required_roles` must all be represented. | "Must include both an advocate and a critic." |
| **Lens diversity** | No two active personas may have the same `lens.perspective`. | "All active personas must have distinct perspectives." |
| **Domain breadth** | Active personas must cover at least N distinct expertise areas. | "At least 3 distinct expertise areas represented." |

The Orchestrator validates diversity before starting deliberation. If the composition doesn't satisfy the diversity requirement, the Orchestrator must adjust the participant set or escalate to the Human Stakeholder.

### 5.3 Persona Selection

When the Orchestrator invokes a council, it selects which personas participate (within the min/max bounds). Selection is guided by:

1. **Required roles** must be filled first.
2. **Tension pairs** should be activated â€” select at least one complete pair.
3. **Relevance** â€” personas whose `lens.expertise` and `boundaries.may_address` are most relevant to the deliberation question.
4. **Diversity requirement** must be satisfied after selection.

The Orchestrator records which personas were selected (and which were excluded) in the council output's `participants` array.

---

## 6. Routing Table

The routing table guides the Orchestrator in deciding **whether** to invoke a council, **which** council to invoke, and **which** workflow to use. It lives at `edikt/deliberation/workflows/routing-table.yml`.

### 6.1 Schema

```yaml
routing_rules:
  - id: ""                        # Rule ID (e.g., "RT001")
    trigger_pattern: ""           # Description of the decision pattern that activates this rule
    trigger_signals: []           # Observable signals the Orchestrator looks for
    recommended_council: ""       # Council name to invoke (or "none" if no council needed)
    recommended_workflow: ""      # Workflow ID to use
    governance_mode_minimum: ""   # Minimum governance mode where this rule applies ("light" | "full")
    priority: ""                  # "required" | "recommended" | "optional"
    rationale: ""                 # Why this routing makes sense

fallback_rule:
  description: ""                 # What to do when no rule matches
  action: ""                      # e.g., "Use Quick Check with the most relevant council"
```

### 6.2 Default Routing Table

```yaml
routing_rules:
  - id: "RT001"
    trigger_pattern: "Binary go/no-go decision with low-to-moderate stakes"
    trigger_signals:
      - "Orchestrator needs a sanity check before proceeding"
      - "Decision is straightforward but benefits from multiple perspectives"
      - "Time pressure â€” fast turnaround needed"
    recommended_council: "(most relevant to the domain)"
    recommended_workflow: "quick-check"
    governance_mode_minimum: "light"
    priority: "optional"
    rationale: "Quick Check provides fast multi-perspective validation without heavy process."

  - id: "RT002"
    trigger_pattern: "High-stakes decision with significant trade-offs"
    trigger_signals:
      - "Decision affects project direction, timeline, or cost"
      - "Multiple viable approaches exist with different trade-off profiles"
      - "Stakeholders have competing priorities"
      - "The cost of a wrong decision is high"
    recommended_council: "(most relevant to the domain)"
    recommended_workflow: "full-debate"
    governance_mode_minimum: "full"
    priority: "recommended"
    rationale: "Full Debate ensures trade-offs are explored and dissent is recorded before committing."

  - id: "RT003"
    trigger_pattern: "Choice between discrete, comparable alternatives"
    trigger_signals:
      - "2-6 concrete options exist"
      - "Options can be evaluated against common criteria"
      - "Quantitative comparison would aid the decision"
    recommended_council: "(most relevant to the domain)"
    recommended_workflow: "option-evaluation"
    governance_mode_minimum: "light"
    priority: "recommended"
    rationale: "Option Evaluation provides a structured, defensible ranking with transparent criteria."

  - id: "RT004"
    trigger_pattern: "Technical design or architecture requires review"
    trigger_signals:
      - "A design document, schema, or architecture proposal exists"
      - "The design must meet quality standards"
      - "Technical debt or integration risks are a concern"
    recommended_council: "(technical/architecture council)"
    recommended_workflow: "design-review"
    governance_mode_minimum: "light"
    priority: "recommended"
    rationale: "Design Review catches defects early and validates quality attributes before implementation."

  - id: "RT005"
    trigger_pattern: "Initiative, plan, or decision carries significant risk"
    trigger_signals:
      - "New or unfamiliar territory"
      - "External dependencies or uncontrollable factors"
      - "Failure would have material consequences"
      - "Stakeholders have expressed concern about risk"
    recommended_council: "(most relevant to the domain)"
    recommended_workflow: "risk-assessment"
    governance_mode_minimum: "light"
    priority: "recommended"
    rationale: "Risk Assessment systematically identifies and prioritizes threats before they materialize."

  - id: "RT006"
    trigger_pattern: "Remediation loop â€” 3rd failure on the same criterion"
    trigger_signals:
      - "A verification criterion has failed three times"
      - "Remediation approaches have been exhausted"
    recommended_council: "(most relevant to the domain)"
    recommended_workflow: "full-debate"
    governance_mode_minimum: "full"
    priority: "required"
    rationale: "Persistent failure indicates a systemic issue. Full Debate explores whether the criterion, approach, or both need revision."

  - id: "RT007"
    trigger_pattern: "Scope change proposed that materially affects TSC"
    trigger_signals:
      - "A scope change would add, remove, or significantly modify TSC criteria"
      - "The change affects must_have outcomes"
    recommended_council: "(most relevant to the domain)"
    recommended_workflow: "quick-check"
    governance_mode_minimum: "full"
    priority: "optional"
    rationale: "Quick Check validates that the scope change is sound before committing to TSC revision."

fallback_rule:
  description: >
    When no specific routing rule matches but the Orchestrator believes
    deliberation would add value, default to Quick Check with the most
    relevant available council.
  action: "Invoke the council whose activation_criteria.domains best match the topic, using the quick-check workflow."
```

### 6.3 Routing Decision Process

The Orchestrator follows this process when evaluating whether to invoke a council:

1. **Identify trigger signals.** What about the current situation suggests deliberation is needed?
2. **Match against routing rules.** Find the rule(s) whose `trigger_signals` match the situation.
3. **Check governance mode.** Is the current governance mode â‰¥ the rule's `governance_mode_minimum`?
4. **Evaluate priority.** `required` rules must be followed. `recommended` rules should be followed unless the Orchestrator has a documented reason not to. `optional` rules are at the Orchestrator's discretion.
5. **Select council.** Choose the council whose `activation_criteria` best match the decision domain.
6. **Select workflow.** Use the `recommended_workflow` from the matched rule, or override with justification.
7. **Validate composition.** Ensure the selected personas satisfy the council's diversity requirement.
8. **Invoke.** Execute the council handoff per AGENTS.md Â§3.5.

If no rule matches and the Orchestrator decides deliberation is not needed, no council is invoked. The decision not to invoke is not logged as an event (only invocations are tracked).

---

## 7. Council Event Logging

Council deliberations are logged in `events/council-<run-id>.jsonl`. Two event types are used.

### 7.1 `council_round`

Logged for each round of deliberation.

```jsonl
{
  "event_type": "council_round",
  "timestamp": "<ISO-8601>",
  "run_id": "<run-id>",
  "session_id": "<session-id>",
  "council_name": "<council-name>",
  "workflow_id": "<workflow-id>",
  "round_number": 1,
  "round_name": "Opening Positions",
  "participants": ["persona-a", "persona-b", "persona-c"],
  "notes": null
}
```

### 7.2 `council_verdict`

Logged when the deliberation completes and a verdict is issued.

```jsonl
{
  "event_type": "council_verdict",
  "timestamp": "<ISO-8601>",
  "run_id": "<run-id>",
  "session_id": "<session-id>",
  "council_name": "<council-name>",
  "workflow_id": "<workflow-id>",
  "verdict_decision": "<verdict value>",
  "verdict_confidence": "high",
  "dissent_count": 1,
  "tsc_recommendations_count": 0,
  "output_path": "runs/<run-id>/council-outputs/<session-id>.yml",
  "notes": null
}
```

---

## 8. Integration with Directive

### 8.1 Invocation Points

Councils integrate with the Directive Phase Model at these points:

| Phase | Integration | Details |
|---|---|---|
| **Think** | Primary invocation point. | Orchestrator invokes councils to analyze risks, review designs, or evaluate options during target state and TSC definition. |
| **Plan** | Optional. | Orchestrator may invoke a council to evaluate the execution plan (e.g., Option Evaluation for alternative decomposition strategies). |
| **Verify** | Rare. | On a remediation loop (3rd failure), the Orchestrator invokes a Full Debate to analyze the systemic issue. |
| **Learn** | Optional. | Post-mortem analysis may benefit from council deliberation on lessons learned. |

### 8.2 How Council Outputs Feed the Directive

Council outputs are **advisory**. The Orchestrator processes them as follows:

| Output Element | Orchestrator Action |
|---|---|
| **Verdict** | Informs the Orchestrator's decision. The Orchestrator may accept, modify, or reject the verdict (rejection requires an ADR per AGENTS.md Â§5.2). |
| **Dissent log** | Reviewed for unaddressed risks. Dissent does not block action but must be acknowledged. |
| **TSC recommendations** | Processed as scope change proposals. If the Orchestrator agrees, a formal scope change is recorded in `scope-changes.yml` and TSC/Binding Standard are updated. |
| **Workflow details** (scoring matrix, risk register, etc.) | Used as evidence and rationale for governance decisions. Referenced in ADRs and certification packets. |

### 8.3 Impact on Governance Artifacts

Council outputs may trigger updates to governance artifacts:

| Council Recommends | Artifact Impact |
|---|---|
| New TSC criterion | Scope change â†’ TSC revision â†’ Binding Standard revision |
| Modified TSC criterion | Scope change â†’ TSC revision â†’ Binding Standard revision â†’ affected work items re-evaluated |
| Risk identified | May add to `target-state.yml` risks section (Target State revision) |
| Design changes | May create new tasks in `.beads/backlog/` or modify existing task acceptance criteria |
| No changes | Council output is recorded for audit trail; no artifact updates needed |

---

## 9. Example: Architecture Council

This example demonstrates a complete council definition following the module spec.

### 9.1 Council Definition

**File:** `edikt/deliberation/councils/architecture-council/council.yml`

```yaml
council_name: "architecture-council"
display_name: "Architecture Council"
purpose: >
  Evaluate architectural decisions, design proposals, and technical trade-offs
  for EDIKT framework components and governed projects.
domain: "software architecture and system design"

composition:
  min_personas: 3
  max_personas: 5
  required_roles: ["critic", "integrator"]
  diversity_requirement: "At least one active tension pair. No two personas may share the same lens.perspective."

default_workflow: "design-review"
applicable_workflows:
  - "quick-check"
  - "full-debate"
  - "option-evaluation"
  - "design-review"
  - "risk-assessment"

activation_criteria:
  triggers:
    - "A new schema, data model, or artifact format is being proposed"
    - "An architectural decision has multiple viable approaches"
    - "A design must satisfy competing quality attributes"
    - "Technical debt concerns have been raised"
  domains:
    - "schema design"
    - "system architecture"
    - "data modeling"
    - "API design"
    - "file format selection"
  out_of_scope:
    - "Business strategy or market positioning"
    - "Visual design or UX aesthetics"
    - "Pricing or licensing decisions"

created_at: "2025-06-15T10:00:00Z"
updated_at: "2025-06-15T10:00:00Z"
```

### 9.2 Persona: Simplicity Advocate

**File:** `edikt/deliberation/councils/architecture-council/personas/simplicity-advocate.yml`

```yaml
persona_name: "simplicity-advocate"
display_name: "Simplicity Advocate"
role: "critic"

lens:
  expertise: "system simplicity, minimalism, operational burden reduction"
  secondary_expertise:
    - "developer experience"
    - "cognitive load management"
  perspective: "Every addition must justify its existence. Complexity is debt."

biases:
  favors:
    - "Fewer moving parts over more features"
    - "Convention over configuration"
    - "Flat structures over deep hierarchies"
    - "Human-readable formats"
  skeptical_of:
    - "Premature abstraction"
    - "Speculative generality"
    - "Features justified by 'we might need it later'"

boundaries:
  may_address:
    - "System complexity and cognitive load"
    - "Operational overhead"
    - "Developer experience"
    - "Format and structure choices"
  may_not_address:
    - "Security-specific threat modeling"
    - "Performance benchmarking (beyond obvious concerns)"
  defers_to:
    - "resilience-engineer"

tension_pairs:
  - "extensibility-architect"

communication_style: "Direct and challenging. Asks 'do we really need this?' frequently. Uses concrete examples of unnecessary complexity."
```

### 9.3 Persona: Extensibility Architect

**File:** `edikt/deliberation/councils/architecture-council/personas/extensibility-architect.yml`

```yaml
persona_name: "extensibility-architect"
display_name: "Extensibility Architect"
role: "advocate"

lens:
  expertise: "extensible system design, plugin architectures, future-proofing"
  secondary_expertise:
    - "API design"
    - "backward compatibility"
  perspective: "Build for today, but design interfaces that accommodate tomorrow."

biases:
  favors:
    - "Well-defined extension points"
    - "Loose coupling between components"
    - "Versioned interfaces"
    - "Schema evolution strategies"
  skeptical_of:
    - "Hard-coded assumptions"
    - "Tightly coupled designs that resist change"
    - "One-off solutions that don't generalize"

boundaries:
  may_address:
    - "Interface design and extensibility"
    - "Schema evolution and versioning"
    - "Component coupling and cohesion"
  may_not_address:
    - "Specific security vulnerabilities"
    - "Operational cost modeling"
  defers_to:
    - "resilience-engineer"

tension_pairs:
  - "simplicity-advocate"

communication_style: "Constructive and forward-looking. Frames suggestions as 'what if we need to...' scenarios. Proposes interface boundaries."
```

### 9.4 Persona: Resilience Engineer

**File:** `edikt/deliberation/councils/architecture-council/personas/resilience-engineer.yml`

```yaml
persona_name: "resilience-engineer"
display_name: "Resilience Engineer"
role: "integrator"

lens:
  expertise: "failure modes, recovery patterns, operational resilience"
  secondary_expertise:
    - "data integrity"
    - "error handling"
    - "graceful degradation"
  perspective: "What happens when things go wrong? Design for failure, not just success."

biases:
  favors:
    - "Explicit error handling over silent failures"
    - "Idempotent operations"
    - "Clear recovery paths"
    - "Data integrity guarantees"
  skeptical_of:
    - "Happy-path-only designs"
    - "Implicit assumptions about availability"
    - "Designs that don't address partial failure"

boundaries:
  may_address:
    - "Failure modes and recovery"
    - "Data integrity and consistency"
    - "Error handling patterns"
    - "Operational concerns"
  may_not_address:
    - "Business priority decisions"
    - "Aesthetic or UX choices"
  defers_to: []

tension_pairs:
  - "simplicity-advocate"
  - "extensibility-architect"

communication_style: "Analytical and scenario-driven. Uses 'what if X fails?' framing. Seeks to find the seams where designs break."
```

---

## 10. Worked Example: Quick Check + Option Evaluation

This example demonstrates a single decision running through two workflows to show output consistency.

**Scenario:** The Orchestrator is deciding whether Beads entity files should use JSONL (one record per line, append-only) or individual YAML files (one file per entity, overwritten on update). This arose during the Think phase of the bootstrap run.

### 10.1 Quick Check

**Session ID:** `cs-2025-06-15-001`

**Input:**
- **Proposal:** "Use JSONL for Beads entities â€” one file per entity, append-only lines for state history."
- **Context:** "Beads needs to track work items with full history. Two formats are being considered: JSONL (append-only) and YAML (overwrite). The system must be Git-native and machine-parseable."

**Output (abbreviated):**

```yaml
session_id: "cs-2025-06-15-001"
run_id: "2025-06-15-edikt-bootstrap"
council_name: "architecture-council"
workflow_id: "quick-check"
initiated_by: "orchestrator"
timestamp_start: "2025-06-15T10:45:00Z"
timestamp_end: "2025-06-15T10:50:00Z"

deliberation_input:
  question: "Should Beads entity files use JSONL (append-only) or YAML (overwrite)?"
  context: "Beads needs to track work items with full history. Two formats considered. System must be Git-native and machine-parseable."
  additional_inputs: {}

participants:
  - persona_name: "simplicity-advocate"
    display_name: "Simplicity Advocate"
    role: "critic"
  - persona_name: "extensibility-architect"
    display_name: "Extensibility Architect"
    role: "advocate"
  - persona_name: "resilience-engineer"
    display_name: "Resilience Engineer"
    role: "integrator"

rounds_completed: 1

verdict:
  summary: >
    Two go signals and one conditional. JSONL is favored for its append-only
    property and natural history preservation, but the conditional signal
    flags a concern about readability and querying complexity.
  decision: "conditional"
  confidence: "medium"
  confidence_rationale: >
    The council supports JSONL but the readability concern is legitimate.
    A deeper evaluation of the trade-offs would increase confidence.

dissent_log:
  - persona_name: "simplicity-advocate"
    position: "YAML would be simpler to read and edit manually."
    rationale: >
      JSONL requires parsing the last line of a file to get current state.
      YAML files show current state directly. For a procedural-first system
      where humans will read these files, readability matters.
    impact_if_ignored: >
      Debugging and manual intervention during the procedural-first phase
      will be harder than necessary.

tsc_recommendations: []

workflow_details:
  signals:
    - persona_name: "simplicity-advocate"
      signal: "conditional"
      rationale: "JSONL is defensible but adds cognitive overhead for manual operation."
      concern: "Readability during the procedural-first phase when humans are the primary consumers."
    - persona_name: "extensibility-architect"
      signal: "go"
      rationale: "Append-only history is a strong foundation for future tooling and audit trails."
      concern: null
    - persona_name: "resilience-engineer"
      signal: "go"
      rationale: "Append-only prevents data loss from write failures mid-update. Safer than overwrite."
      concern: null
  signal_tally:
    go: 2
    no_go: 0
    conditional: 1
```

### 10.2 Option Evaluation (Follow-Up)

The Orchestrator, noting the conditional signal, escalates to Option Evaluation for a deeper comparison.

**Session ID:** `cs-2025-06-15-002`

**Input:**
- **Question:** "Which file format should Beads entity files use?"
- **Options:** `[{"id": "OPT1", "name": "JSONL (append-only)"}, {"id": "OPT2", "name": "YAML (overwrite)"}]`
- **Evaluation criteria:**
  - CR1: Machine parseability (weight: 4)
  - CR2: Human readability (weight: 3)
  - CR3: History preservation (weight: 5)
  - CR4: Write safety (weight: 4)
  - CR5: Tooling compatibility (weight: 2)

**Output (abbreviated â€” showing verdict and scoring):**

```yaml
session_id: "cs-2025-06-15-002"
run_id: "2025-06-15-edikt-bootstrap"
council_name: "architecture-council"
workflow_id: "option-evaluation"
initiated_by: "orchestrator"
timestamp_start: "2025-06-15T11:00:00Z"
timestamp_end: "2025-06-15T11:15:00Z"

deliberation_input:
  question: "Which file format should Beads entity files use?"
  context: "Follow-up from Quick Check cs-2025-06-15-001. Need quantitative comparison."
  additional_inputs:
    options:
      - id: "OPT1"
        name: "JSONL (append-only)"
      - id: "OPT2"
        name: "YAML (overwrite)"
    evaluation_criteria:
      - id: "CR1"
        name: "Machine parseability"
        weight: 4
      - id: "CR2"
        name: "Human readability"
        weight: 3
      - id: "CR3"
        name: "History preservation"
        weight: 5
      - id: "CR4"
        name: "Write safety"
        weight: 4
      - id: "CR5"
        name: "Tooling compatibility"
        weight: 2

participants:
  - persona_name: "simplicity-advocate"
    display_name: "Simplicity Advocate"
    role: "critic"
  - persona_name: "extensibility-architect"
    display_name: "Extensibility Architect"
    role: "advocate"
  - persona_name: "resilience-engineer"
    display_name: "Resilience Engineer"
    role: "integrator"

rounds_completed: 2

verdict:
  summary: >
    JSONL wins the weighted evaluation 70.0 to 57.3 (averaged across personas).
    JSONL's advantages in history preservation and write safety outweigh YAML's
    readability advantage. The council recommends JSONL with a convention for
    agents to provide a human-friendly summary when displaying entity state.
  decision: "option_id: OPT1"
  confidence: "high"
  confidence_rationale: >
    All three personas converged on JSONL after calibration. The initial
    readability concern was addressed by the observation that tooling will
    eventually abstract the format, and current-state reads only require
    parsing the last line.

dissent_log: []

tsc_recommendations: []

workflow_details:
  scoring_matrix:
    criteria:
      - id: "CR1"
        name: "Machine parseability"
        weight: 4
      - id: "CR2"
        name: "Human readability"
        weight: 3
      - id: "CR3"
        name: "History preservation"
        weight: 5
      - id: "CR4"
        name: "Write safety"
        weight: 4
      - id: "CR5"
        name: "Tooling compatibility"
        weight: 2
    options:
      - id: "OPT1"
        name: "JSONL (append-only)"
      - id: "OPT2"
        name: "YAML (overwrite)"
    scores:
      # Simplicity Advocate - Round 2 (calibrated)
      - persona_name: "simplicity-advocate"
        option_id: "OPT1"
        criterion_id: "CR1"
        round: 2
        score: 4
        rationale: "Standard JSON parsing. Straightforward."
      - persona_name: "simplicity-advocate"
        option_id: "OPT1"
        criterion_id: "CR2"
        round: 2
        score: 2
        rationale: "Must parse last line for current state. Not immediately scannable."
      - persona_name: "simplicity-advocate"
        option_id: "OPT1"
        criterion_id: "CR3"
        round: 2
        score: 5
        rationale: "History is inherent â€” every state is preserved in the file."
      - persona_name: "simplicity-advocate"
        option_id: "OPT1"
        criterion_id: "CR4"
        round: 2
        score: 5
        rationale: "Append-only â€” a failed write doesn't corrupt existing data."
      - persona_name: "simplicity-advocate"
        option_id: "OPT1"
        criterion_id: "CR5"
        round: 2
        score: 4
        rationale: "JSONL is widely supported. Standard tooling available."
      - persona_name: "simplicity-advocate"
        option_id: "OPT2"
        criterion_id: "CR1"
        round: 2
        score: 4
        rationale: "Standard YAML parsing. Also straightforward."
      - persona_name: "simplicity-advocate"
        option_id: "OPT2"
        criterion_id: "CR2"
        round: 2
        score: 5
        rationale: "Immediately human-readable. Current state is the whole file."
      - persona_name: "simplicity-advocate"
        option_id: "OPT2"
        criterion_id: "CR3"
        round: 2
        score: 2
        rationale: "History only via Git. Not self-contained in the file."
      - persona_name: "simplicity-advocate"
        option_id: "OPT2"
        criterion_id: "CR4"
        round: 2
        score: 2
        rationale: "Overwrite risks corruption on failed writes."
      - persona_name: "simplicity-advocate"
        option_id: "OPT2"
        criterion_id: "CR5"
        round: 2
        score: 4
        rationale: "YAML tooling is equally available."
      # (Extensibility Architect and Resilience Engineer scores omitted for brevity
      #  â€” they followed similar patterns, scoring JSONL higher on CR3/CR4 and
      #  YAML higher on CR2)
    weighted_totals:
      - option_id: "OPT1"
        total: 70.0
        rank: 1
      - option_id: "OPT2"
        total: 57.3
        rank: 2
  score_divergences: []
```

---

## 11. Single-Session Council Operation

Per AGENTS.md Â§6.1, in the procedural-first phase a single Claude Code session may enact Council Members. Special discipline is required:

### 11.1 Context Isolation

When enacting Council Members, the session operates from **deliberation inputs only** â€” not from the full session history. This prevents persona contamination.

**Practical protocol:**

1. The Orchestrator prepares the deliberation input (question, context, options) and writes it down explicitly.
2. The session transitions to Council Member role. From this point, the session acts as each persona in turn, responding only to the deliberation input and prior round contributions.
3. The session must not reference Builder work, Verifier findings, or Orchestrator internal reasoning that was not included in the deliberation input.
4. After all rounds complete, the session transitions back to Orchestrator and processes the output.

### 11.2 Persona Fidelity

Each persona must be enacted faithfully:

- Adopt the persona's perspective, biases, and communication style.
- Stay within the persona's boundaries (`may_address` / `may_not_address`).
- Maintain tension with designated tension-pair personas â€” actively challenge their positions.
- Do not fabricate unanimity. If the personas would genuinely disagree based on their lenses, record the dissent.

### 11.3 Anti-Pattern: Convergence Bias

The primary risk in single-session council operation is **convergence bias** â€” all personas arriving at the same conclusion because the same underlying "mind" generates them. Mitigations:

- **Tension pairs are mandatory.** At least one active tension pair ensures opposing perspectives are structurally required.
- **Dissent is expected, not exceptional.** A unanimous verdict should be noted as surprising and the Orchestrator should verify it reflects genuine alignment, not lazy consensus.
- **Bias declarations are prompts.** When enacting a persona, the session should lead with the persona's biases and perspective to anchor the response in that lens.

---

## 12. Creating a New Council

To create a new council, follow these steps:

1. **Create the council directory:** `edikt/deliberation/councils/<council-name>/personas/`
2. **Author `council.yml`** per the schema in Â§2.2. Define purpose, domain, composition rules, applicable workflows, and activation criteria.
3. **Author persona files** in `personas/` per the schema in Â§2.3. Create at least `min_personas` personas.
4. **Validate composition rules:** Ensure `required_roles` are covered. Ensure at least one tension pair exists. Ensure the diversity requirement can be satisfied with the available personas.
5. **Verify against applicable workflows:** Confirm every workflow in `applicable_workflows` exists in `edikt/deliberation/workflows/`.
6. **Update the routing table** (optional but recommended): Add a routing rule in `routing-table.yml` if the new council addresses a decision pattern not already covered.
7. **Test:** Run a sample deliberation through at least two applicable workflows and verify the output conforms to the output schema (Â§4).

---

## 13. Relationship to Other Documents

| Document | Relationship |
|---|---|
| **Repo Scaffold Spec (Doc 1)** | Defines where councils live (`edikt/deliberation/councils/`), workflows live (`edikt/deliberation/workflows/`), and council outputs are stored (`runs/<run-id>/council-outputs/`). |
| **AGENTS.md (Doc 2)** | Defines the Council Member role (Â§2.4), its permissions and constraints, handoff protocols for council invocation (Â§3.5, Â§3.6), and conflict resolution for Orchestrator vs. Council disagreements (Â§5.2). |
| **Governance Standards (Doc 3)** | Remediation loop breaker (Â§7.2) may trigger council invocation. Governance escalation (Â§6) interacts with council routing. |
| **Beads v0 Schema (Doc 4)** | Council outputs may result in new or modified Beads backlog items. |
| **Artifact Schema Catalog (Doc 5)** | Council TSC recommendations feed into scope changes, which update TSC and Binding Standard artifacts per their schemas. |
| **Directive Phase Model (Doc 6)** | Councils are invoked primarily during Think phase (Â§3.2). Council outputs feed the Outer Loop. Phase-artifact matrix (Â§6) shows council event production. |
| **Command Catalog (Doc 8)** | `edikt:council` command will invoke council workflows per this spec. |
| **Observability Spec (Doc 9)** | Council events (`council_round`, `council_verdict`) are part of the event taxonomy. |

---

## 14. Validation Checklist

This document satisfies its acceptance criteria if:

- [ ] A council module interface is defined with directory structure, `council.yml` schema, and persona schema (Â§2)
- [ ] A new council can be created by following Â§12 alone â€” no additional design decisions needed
- [ ] Five workflows are fully defined: Quick Check, Full Debate, Option Evaluation, Design Review, Risk Assessment (Â§3)
- [ ] Each workflow specifies: purpose, input requirements, output schema, round definitions, and completion criteria
- [ ] A routing table with selection rules is defined (Â§6)
- [ ] Council output format is structured, machine-parseable, and consistent across workflows (Â§4)
- [ ] Council composition rules cover minimum/maximum personas, diversity requirements, and persona selection (Â§5)
- [ ] Integration with the Directive is defined: invocation points, how outputs feed governance artifacts, and impact on TSC (Â§8)
- [ ] A complete example council exists with council definition and persona files (Â§9)
- [ ] A sample decision runs through at least two workflows with consistent output formats (Â§10)
- [ ] Event logging for council operations is defined (Â§7)
- [ ] Single-session operation guidance addresses convergence bias (Â§11)
