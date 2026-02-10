# ADR-001: Explicit Field Enumeration in Acceptance Criteria for Schema/Workflow Artifacts

**Status:** Accepted
**Date:** 2026-02-09
**Run:** 2025-06-15-edikt-bootstrap
**Context Source:** Wave 3 remediation cycle (T016, T017, T019, T020, T021)

---

## Context

During the bootstrap run, 5 of 10 Wave 3 tasks failed initial verification. All 5 failures shared a common root cause: the Builder produced YAML workflow and schema artifacts where required domain concepts were embedded in prose instructions rather than surfaced as discrete, parseable top-level YAML fields.

**Affected tasks:**
- T016 (Routing Table): `recommended_council` used generic placeholders instead of concrete council references.
- T017 (Quick Check Workflow): Missing `participant_roles` field and round `duration` values.
- T019 (Option Evaluation Workflow): `criteria_definition`, `weight_assignment`, `aggregation_rules` embedded in prose, not as YAML fields.
- T020 (Design Review Workflow): `presentation_phase`, `critique_rounds`, `concern_prioritization`, `verdict_format` embedded in prose.
- T021 (Risk Assessment Workflow): `risk_identification`, `impact_likelihood_scoring`, `mitigation_strategies` embedded in prose.

All 5 were remediated in a single cycle and passed re-verification on attempt 2. No loop-breaking escalation was required.

## Decision

Task acceptance criteria for artifacts that define structured schemas, workflows, or configuration **must enumerate the required top-level fields by name** in the acceptance criterion text. The pattern is:

> "File X exists and defines: `field_a`, `field_b`, `field_c` as structured YAML sections."

This makes the presence of discrete fields a binary-testable verification target, eliminating ambiguity about whether prose descriptions satisfy the criterion.

## Consequences

**Positive:**
- Reduces remediation cycles by making field expectations explicit before build begins.
- Aligns Builder and Verifier expectations — both parties reference the same field names.
- Verification becomes mechanical: check for field presence and structure.

**Negative:**
- Acceptance criteria become longer and more prescriptive for schema-heavy tasks.
- May constrain Builder creativity in field naming (acceptable trade-off for governed runs).

**Mitigated by:**
- The existing Verifier Rubric (T006) already catches structural omissions, so the cost of a single remediation cycle is bounded.
- This ADR does not mandate field naming — only that expected fields are enumerated. The Builder may propose alternatives if justified.

## Evidence

- Verification events: `events/verify-2025-06-15-edikt-bootstrap.jsonl` lines 52-63 (initial failures) and lines 70-74 (remediation passes).
- Directive events: `events/directive-2025-06-15-edikt-bootstrap.jsonl` lines 89-107 (remediation cycle).
- Council deliberation: `events/directive-2025-06-15-edikt-bootstrap.jsonl` line 159.
