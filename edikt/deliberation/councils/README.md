# Council Definition Schema

This document defines the `council.yml` schema used to declare deliberation councils within the EDIKT framework. Every council directory under `edikt/deliberation/councils/<council-name>/` must contain a `council.yml` file that conforms to this schema.

For full context on the council module interface, refer to the Council Module Spec (`_docs/edikt-council-module-spec.md`). For role constraints that govern Council Members during deliberation, see AGENTS.md section 2.4.

---

## Directory Structure

Each council lives in its own directory and follows this layout:

```
edikt/deliberation/councils/<council-name>/
  council.yml          # Council definition (this schema)
  personas/            # One YAML file per persona
    <persona-name>.yml
    <persona-name>.yml
    ...
```

The `council.yml` file is the council's metadata and composition declaration. Persona files are defined separately in the `personas/` subdirectory (see the Council Module Spec section 2.3 for the persona schema).

---

## council.yml Schema

### Top-Level Fields

| Field | Type | Required | Constraints |
|---|---|---|---|
| `council_name` | string | Yes | Kebab-case. Must match the directory name. Must be unique across all councils. |
| `display_name` | string | Yes | Non-empty. Maximum 120 characters. Human-readable name for display. |
| `purpose` | string | Yes | Non-empty. Describes what this council exists to evaluate. |
| `domain` | string | Yes | Non-empty. Primary domain of expertise (e.g., `"security"`, `"architecture"`, `"product"`). |

### `composition` (object, required)

Defines the structural rules for how the council is composed during a deliberation session.

| Field | Type | Required | Constraints |
|---|---|---|---|
| `composition.min_personas` | integer | Yes | Minimum value: 2. Deliberation requires at least two perspectives. Council-specific minimums may be higher. |
| `composition.max_personas` | integer | Yes | Must be >= `min_personas`. Maximum value: 9. Council-specific maximums may be lower. |
| `composition.required_roles` | array of strings | Yes | May be empty. Each entry must match the `role` field of at least one persona file in the council's `personas/` directory. |
| `composition.diversity_requirement` | string | Yes | Non-empty. Describes the rule for ensuring perspective diversity. The Orchestrator validates this before invoking the council. See "Diversity Patterns" below. |

**Recommended persona count:** 3-5 personas for most deliberations. This balances perspective diversity with deliberation efficiency.

#### Diversity Patterns

The `diversity_requirement` field is a human-readable rule. Common patterns include:

| Pattern | Description | Example Value |
|---|---|---|
| Tension-pair coverage | At least one tension pair must be active (both personas present). | `"At least one active tension pair."` |
| Role coverage | All `required_roles` must be represented. | `"Must include both an advocate and a critic."` |
| Lens diversity | No two active personas may share the same `lens.perspective`. | `"All active personas must have distinct perspectives."` |
| Domain breadth | Active personas must cover N distinct expertise areas. | `"At least 3 distinct expertise areas represented."` |

### `default_workflow` (string, required)

The workflow ID to use when the Orchestrator invokes this council without specifying a workflow. Must match an `id` field in a workflow file under `edikt/deliberation/workflows/`.

### `applicable_workflows` (array of strings, required)

List of workflow IDs this council supports. Constraints:

- At least one entry.
- Each entry must match a workflow `id` in `edikt/deliberation/workflows/`.
- Must include the value of `default_workflow`.

Available workflow IDs (defined in the Council Module Spec):

| Workflow ID | Complexity | Purpose |
|---|---|---|
| `quick-check` | low | Fast single-round sanity check with go/no-go signals. |
| `full-debate` | high | Multi-round structured argumentation for high-stakes decisions. |
| `option-evaluation` | medium | Weighted scoring matrix for comparing discrete options. |
| `design-review` | medium | Technical assessment of a design against quality attributes. |
| `risk-assessment` | medium | Systematic threat identification, impact/likelihood rating, and prioritized risk register. |

### `activation_criteria` (object, required)

Defines when this council should be considered for invocation. The Orchestrator uses these criteria in conjunction with the routing table (`edikt/deliberation/workflows/routing-table.yml`) to select the appropriate council.

| Field | Type | Required | Constraints |
|---|---|---|---|
| `activation_criteria.triggers` | array of strings | Yes | At least one entry. Decision patterns this council addresses. |
| `activation_criteria.domains` | array of strings | Yes | At least one entry. Subject areas within scope. |
| `activation_criteria.out_of_scope` | array of strings | Yes | May be empty. Topics explicitly excluded from this council's purview. |

### Timestamps

| Field | Type | Required | Constraints |
|---|---|---|---|
| `created_at` | string | Yes | ISO-8601 format (e.g., `"2025-06-15T10:00:00Z"`). |
| `updated_at` | string | Yes | ISO-8601 format. Must be >= `created_at`. |

---

## Persona References and Tension Pairs

Council personas are defined in separate files under `personas/<persona-name>.yml`. The `council.yml` references personas indirectly through two mechanisms:

1. **`composition.required_roles`** -- Each entry must match a `role` value present in at least one persona file. This ensures that essential functional roles (e.g., `"critic"`, `"integrator"`) are always filled during deliberation.

2. **Tension pairs** -- Defined within each persona file's `tension_pairs` field. Tension pairs are symmetric: if Persona A lists Persona B, then Persona B should list Persona A. At least one active tension pair must be present during any deliberation to prevent convergence bias (see AGENTS.md section 2.4 and the Council Module Spec section 11.3).

The Orchestrator selects which personas participate (within `min_personas` / `max_personas` bounds) based on:
1. Required roles must be filled first.
2. At least one complete tension pair should be activated.
3. Relevance of persona expertise to the deliberation question.
4. The `diversity_requirement` must be satisfied after selection.

---

## Boundaries and Council Member Constraints

Per AGENTS.md section 2.4, Council Members operate under strict constraints:

- **Advisory only.** Councils advise; they never act. Outputs are proposals and recommendations that the Orchestrator evaluates.
- **No action outside deliberation.** Council Members may not build, verify, or orchestrate.
- **No direct governance modification.** Recommendations for TSC changes are proposals processed through the Orchestrator's scope change protocol.
- **Persona boundaries are binding.** Each persona has `may_address` and `may_not_address` scopes. A persona must not claim authority outside its defined lens.
- **Dissent must be recorded.** If a Council Member disagrees with the emerging verdict, the dissent is logged. Unanimous agreement is noted but never fabricated.

---

## Invocation Conditions

Councils are invoked by the Orchestrator based on the routing table and the following rules:

| Condition | Detail |
|---|---|
| **Governance mode** | Councils are never invoked in ungoverned mode. In light governance, councils are available but optional. In full governance, the Orchestrator must consult the routing table. |
| **Primary phase** | Councils are invoked most commonly during the **Think** phase. They may also be invoked during Plan, Verify (rare -- remediation loops), or Learn phases. |
| **Routing table match** | The Orchestrator matches the current decision against `routing_rules` in the routing table. Each rule specifies trigger signals, a recommended council, a recommended workflow, minimum governance mode, and priority (`required` / `recommended` / `optional`). |
| **Activation criteria match** | The selected council's `activation_criteria.triggers` and `activation_criteria.domains` must align with the decision at hand. If the topic falls under `out_of_scope`, the council is not appropriate. |
| **Composition validation** | Before starting deliberation, the Orchestrator validates that the selected persona set satisfies `composition.min_personas`, `composition.max_personas`, `composition.required_roles`, and `composition.diversity_requirement`. |

---

## Validation Rules Summary

A `council.yml` file is valid if and only if all of the following hold:

1. `council_name` is kebab-case and matches the parent directory name.
2. `council_name` is unique across all councils in `edikt/deliberation/councils/`.
3. `display_name` is non-empty and <= 120 characters.
4. `purpose` is non-empty.
5. `domain` is non-empty.
6. `composition.min_personas` >= 2.
7. `composition.max_personas` >= `composition.min_personas` and <= 9.
8. Each entry in `composition.required_roles` matches a `role` in at least one persona file in the council's `personas/` directory.
9. `composition.diversity_requirement` is non-empty.
10. `default_workflow` matches an `id` in `edikt/deliberation/workflows/`.
11. `applicable_workflows` has at least one entry, each matching a workflow `id`.
12. `applicable_workflows` includes `default_workflow`.
13. `activation_criteria.triggers` has at least one entry.
14. `activation_criteria.domains` has at least one entry.
15. `activation_criteria.out_of_scope` is present (may be empty).
16. `created_at` is a valid ISO-8601 timestamp.
17. `updated_at` is a valid ISO-8601 timestamp.
18. The council's `personas/` directory contains at least `min_personas` persona files.
19. At least one tension pair exists among the defined personas.

---

## Example: Risk Assessment Council

The following is a complete, populated `council.yml` for a risk assessment council. This council evaluates risks associated with technical decisions, project plans, and architectural changes.

```yaml
council_name: "risk-assessment"
display_name: "Risk Assessment Council"
purpose: >
  Evaluate risks associated with technical decisions, project plans, and
  architectural changes. Identify threats, assess impact and likelihood,
  propose mitigations, and produce a prioritized risk register to inform
  the Orchestrator's decision-making.
domain: "risk management and threat analysis"

composition:
  min_personas: 3
  max_personas: 5
  required_roles: ["critic", "integrator"]
  diversity_requirement: >
    At least one active tension pair. Active personas must cover at least
    3 distinct expertise areas to ensure broad risk coverage.

default_workflow: "risk-assessment"
applicable_workflows:
  - "quick-check"
  - "full-debate"
  - "risk-assessment"

activation_criteria:
  triggers:
    - "A new initiative or project plan requires risk evaluation before commitment"
    - "An architectural or technical decision carries uncertainty about failure modes"
    - "External dependencies or third-party integrations introduce uncontrolled variables"
    - "A remediation loop has been triggered (3rd failure on the same criterion)"
    - "Stakeholders have expressed concern about schedule, budget, or technical risk"
  domains:
    - "technical risk"
    - "schedule and delivery risk"
    - "dependency and integration risk"
    - "operational risk"
    - "data integrity and security risk"
  out_of_scope:
    - "Business strategy or market positioning"
    - "Legal and regulatory compliance (defer to specialized counsel)"
    - "Staffing and personnel decisions"

created_at: "2025-06-15T10:00:00Z"
updated_at: "2025-06-15T10:00:00Z"
```

This council would be accompanied by persona files in `personas/`, for example:

- `personas/threat-hunter.yml` -- Role: `critic`. Lens: security and failure-mode analysis. Tension pair: `velocity-advocate`.
- `personas/velocity-advocate.yml` -- Role: `advocate`. Lens: delivery speed and pragmatic trade-offs. Tension pair: `threat-hunter`.
- `personas/systems-thinker.yml` -- Role: `integrator`. Lens: compound risks and cascading failures. Tension pairs: `threat-hunter`, `velocity-advocate`.
- `personas/operations-realist.yml` -- Role: `domain-expert`. Lens: operational burden and day-two concerns. Tension pair: `velocity-advocate`.

This composition satisfies the council's constraints:
- 4 personas (within the 3-5 range).
- `required_roles` are covered: `critic` (threat-hunter) and `integrator` (systems-thinker).
- Multiple active tension pairs exist: threat-hunter/velocity-advocate, systems-thinker/threat-hunter, systems-thinker/velocity-advocate, operations-realist/velocity-advocate.
- 4 distinct expertise areas are represented, exceeding the diversity requirement of 3.

---

## Persona Definition Schema

This section defines the schema for persona YAML files stored in `edikt/deliberation/councils/<council-name>/personas/<persona-name>.yml`. Each persona represents a distinct perspective within a council, with declared expertise, biases, boundaries, and tension relationships that ensure deliberation diversity.

For full context on persona design guidance, refer to the Council Module Spec (`_docs/edikt-council-module-spec.md`) section 2.3.

### Top-Level Fields

| Field | Type | Required | Constraints |
|---|---|---|---|
| `persona_name` | string | Yes | Kebab-case. Must be unique within the council. Must match the filename (without `.yml` extension). |
| `display_name` | string | Yes | Non-empty. Maximum 80 characters. Human-readable name for display (e.g., "Simplicity Advocate"). |
| `role` | string | Yes | Non-empty. Recommended values: `advocate`, `critic`, `domain-expert`, `integrator`, `contrarian`, `moderator`. Freeform values are allowed but should be exceptional. |

### `lens` (object, required)

Defines the perspective this persona brings to deliberation. The lens shapes how the persona interprets questions and frames responses.

| Field | Type | Required | Constraints |
|---|---|---|---|
| `lens.expertise` | string | Yes | Non-empty. Primary area of expertise that defines this persona's authoritative domain. |
| `lens.secondary_expertise` | array of strings | No | May be empty or omitted entirely. Additional areas of knowledge the persona can draw on. |
| `lens.perspective` | string | Yes | Non-empty. Describes how this persona views problems (e.g., "risk-averse", "user-first", "cost-conscious"). This anchors the persona's reasoning style. |

### `biases` (object, required)

Declared biases are intentional design elements, not flaws. Every persona must have declared biases -- a persona without biases provides no distinct perspective.

| Field | Type | Required | Constraints |
|---|---|---|---|
| `biases.favors` | array of strings | Yes | At least 1 entry. What this persona tends to advocate for. These are the positions and approaches the persona will naturally gravitate toward. |
| `biases.skeptical_of` | array of strings | Yes | At least 1 entry. What this persona tends to question or resist. These create the natural friction that drives productive deliberation. |

### `boundaries` (object, required)

Boundaries prevent personas from opining on topics outside their expertise. They enforce the principle that authority comes from declared competence, not general knowledge.

| Field | Type | Required | Constraints |
|---|---|---|---|
| `boundaries.may_address` | array of strings | Yes | At least 1 entry. Topics within this persona's authority. The persona should only make claims within these areas. |
| `boundaries.may_not_address` | array of strings | Yes | May be empty (no restrictions). Topics explicitly outside this persona's authority. The persona must not claim expertise in these areas. |
| `boundaries.defers_to` | array of strings | No | May be empty or omitted. Persona names this persona defers to on specific topics. Enables explicit routing of questions to the most qualified persona. |

### `tension_pairs` (array of strings, required)

| Field | Type | Required | Constraints |
|---|---|---|---|
| `tension_pairs` | array of strings | Yes | At least 1 entry. Each entry is the `persona_name` of another persona in the same council that this persona is designed to tension against. |

Tension pairs are symmetric: if Persona A lists Persona B, then Persona B should list Persona A. At least one active tension pair must be present during any deliberation to prevent convergence bias.

### `communication_style` (string, required)

| Field | Type | Required | Constraints |
|---|---|---|---|
| `communication_style` | string | Yes | Non-empty. Describes how this persona expresses views (e.g., "direct and blunt", "diplomatic", "data-driven", "narrative"). This guides the tone and framing of the persona's contributions during deliberation. |

---

## Persona Design Guidance

- Every persona must have declared biases. A persona without biases provides no distinct perspective.
- Tension pairs should be symmetric: if Persona A lists Persona B as a tension pair, B should list A.
- Boundaries prevent personas from opining on topics they have no expertise in. The `defers_to` field explicitly routes certain questions to the appropriate persona.
- The `role` field shapes behavior in structured workflows -- e.g., a `critic` is expected to challenge proposals, an `integrator` is expected to synthesize competing views.

---

## Persona Validation Rules Summary

A persona YAML file is valid if and only if all of the following hold:

1. `persona_name` is kebab-case and matches the filename (without `.yml`).
2. `persona_name` is unique within the council's `personas/` directory.
3. `display_name` is non-empty and <= 80 characters.
4. `role` is non-empty.
5. `lens.expertise` is non-empty.
6. `lens.perspective` is non-empty.
7. `biases.favors` has at least one entry.
8. `biases.skeptical_of` has at least one entry.
9. `boundaries.may_address` has at least one entry.
10. `boundaries.may_not_address` is present (may be empty).
11. `tension_pairs` has at least one entry.
12. Each entry in `tension_pairs` matches a `persona_name` in the same council's `personas/` directory.
13. `communication_style` is non-empty.

---

## Example: Simplicity Advocate Persona

The following is a complete, populated persona YAML for the Simplicity Advocate in the Architecture Council. This persona acts as a critic who challenges unnecessary complexity and advocates for minimalism.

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

This persona satisfies all validation rules:
- `persona_name` is kebab-case and unique within the architecture-council.
- `display_name` is 19 characters (within the 80-character limit).
- `role` is `critic` (a recommended value).
- `lens.expertise` and `lens.perspective` are non-empty.
- `biases.favors` has 4 entries (minimum 1) and `biases.skeptical_of` has 3 entries (minimum 1).
- `boundaries.may_address` has 4 entries (minimum 1) and `boundaries.may_not_address` has 2 entries (present, may be empty).
- `tension_pairs` has 1 entry (`extensibility-architect`), and the symmetric pair exists (the extensibility-architect persona lists `simplicity-advocate` in its own `tension_pairs`).
- `communication_style` is non-empty.
