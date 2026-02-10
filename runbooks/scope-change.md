# Runbook 4: Scope Change with Explicit TSC Evolution

**Reference:** Operational Runbooks (Doc 10) Section 6
**Location:** `runbooks/scope-change.md`

This runbook covers the complete scope change lifecycle: from a Builder discovering an unplanned requirement during the Build phase, through the Orchestrator recording the change, updating the TSC and Binding Standard, extending the plan, and resuming the Build-Verify-Learn cycle through to certification. It demonstrates cross-artifact revision tracking where each scope change is traceable through TSC revisions, Binding Standard revisions, and new backlog items.

---

## Prerequisites

Before starting this runbook, ensure:

- A full governance run is active and in the Build phase [Doc 6 SS3.5].
- TSC, Binding Standard, and backlog exist from the initial Plan phase [Doc 5 SS4, SS5; Doc 4].
- At least one task is `in_progress` [Doc 4 SS6].
- `scope-changes.yml` exists (required in full governance, currently with an empty `changes` array) [Doc 3 SS6.2, Doc 5 SS6].
- The Orchestrator role is active [Doc 2 SS3].

---

## Illustrative Values

| Value | Example |
|---|---|
| `run_id` | `2025-07-20-payment-gateway` |
| Governance mode | `full` |
| Scope change | PCI DSS compliance requirement discovered mid-build |
| `scope_change_ref` | `SC001` |
| Original TSC revision | 1 (criteria TSC001-TSC005) |
| Updated TSC revision | 2 (adds TSC006, TSC007) |
| Original Binding Standard revision | 1 |
| Updated Binding Standard revision | 2 |
| New tasks | T009, T010 |
| Updated task | T003 (acceptance criteria expanded) |

---

## Step 1: Builder Identifies Scope Change

**Actor:** Builder [Doc 2 SS4]
**Phase:** Build [Doc 6 SS3.5]

While implementing payment processing (task T003 -- "Integrate payment gateway API"), the Builder discovers that the payment gateway vendor requires PCI DSS Level 1 compliance for card tokenization. This requirement was not captured in the original Target State or TSC.

The Builder recognizes this is outside the declared scope of T003 and escalates to the Orchestrator rather than making scope decisions unilaterally [Doc 2 SS4, Builder constraints; Doc 2 SS7, escalation rules]:

> "PCI DSS compliance for card tokenization is required by the payment gateway. The gateway documentation states that all merchants handling card data must be PCI DSS Level 1 compliant or use a certified tokenization provider. This is not covered by existing TSC criteria (TSC001-TSC005)."

The escalation includes:

| Field | Value |
|---|---|
| Source | Builder escalation during T003 |
| Observed evidence | Gateway API documentation, section 4.2 |
| Impact assessment | Cannot proceed with T003 as currently scoped without addressing PCI compliance |
| Suggested action | Add PCI compliance criteria to TSC |

**Checkpoint** The Builder has escalated rather than attempting to address the compliance requirement within T003's existing scope. The escalation is specific, evidence-based, and includes impact assessment [Doc 2 SS7]. No artifacts have been modified -- the Builder has only communicated.

---

## Step 2: Orchestrator Records Scope Change

**Actor:** Orchestrator [Doc 2 SS3]
**Phase:** Build -> Think (re-entry) [Doc 6 SS3.2, re-entry for scope changes; Doc 3 SS8]

The Orchestrator evaluates the Builder's escalation against the escalation triggers [Doc 3 SS6.3]:

- New requirement not in original TSC -- **escalation trigger confirmed**.
- Affects `must_have` functionality (payment processing cannot work without PCI compliance) -- **material scope change**.
- Cannot be deferred without blocking T003 -- **immediate action required**.

The Orchestrator approves the scope change and records it in `scope-changes.yml` [Doc 5 SS6]:

```yaml
changes:
  - id: "SC001"
    timestamp: "2025-07-22T10:30:00Z"
    source: "builder_escalation"
    source_work_item: "T003"
    summary: >
      Payment gateway requires PCI DSS compliance for card tokenization.
      Not captured in original TSC. Discovered during T003 implementation
      when reviewing gateway API documentation section 4.2.
    action: "approved"
    affected_tsc_ids: []
    new_tsc_ids_planned: ["TSC006", "TSC007"]
    affected_work_item_ids: ["T003"]
    resolution_notes: >
      Approved. New TSC criteria to be added for PCI compliance.
      T003 scope to be expanded and new tasks created for
      tokenization provider integration and codebase audit.
```

**Artifact -> `runs/2025-07-20-payment-gateway/scope-changes.yml`** -- Updated with SC001 entry [Doc 5 SS6].
**Event -> `events/directive-2025-07-20-payment-gateway.jsonl`** -- `scope_change` event appended [Doc 9 SS5.4]:

```jsonl
{
  "event_type": "scope_change",
  "event_id": "evt-2025-07-20-payment-gateway-014",
  "timestamp": "2025-07-22T10:30:00Z",
  "run_id": "2025-07-20-payment-gateway",
  "mode": "full",
  "phase": "build",
  "command": null,
  "work_item_id": null,
  "severity": "warn",
  "emitted_by": "orchestrator",
  "payload": {
    "scope_change_id": "SC001",
    "action": "approved",
    "source": "builder_escalation",
    "source_work_item": "T003",
    "summary": "PCI DSS compliance requirement discovered during payment gateway integration.",
    "affected_tsc_ids": [],
    "new_tsc_ids_planned": ["TSC006", "TSC007"]
  }
}
```

**Checkpoint** Scope change SC001 is recorded with all required fields [Doc 5 SS6]. The `scope_change` event is logged with severity `warn` (scope changes are always at least `warn` severity) [Doc 9 SS5.4]. The Orchestrator has not yet modified TSC or Binding Standard -- only the scope change record exists at this point.

---

## Step 3: Update TSC

**Actor:** Orchestrator
**Phase:** Think (re-entry) [Doc 6 SS3.2]
**Command:** `edikt:tsc` [Doc 8 SS2.2]

Following the scope change sequence [Doc 8 SS3.4], the Orchestrator updates the TSC:

```
edikt:tsc
  run_id: "2025-07-20-payment-gateway"
  mode: update
  scope_change_ref: "SC001"
```

**Precondition checks** [Doc 8 SS2.2, PRE-T1 through PRE-T4]:

| # | Check | Result |
|---|---|---|
| PRE-T1 | Run exists and is active | Pass |
| PRE-T2 | Target State is complete | Pass |
| PRE-T3 | Current TSC exists with revision >= 1 | Pass (revision 1) |
| PRE-T4 | Scope change SC001 exists in `scope-changes.yml` | Pass |

The Orchestrator adds new criteria while preserving all existing ones:

```yaml
revision: 2
source_target_state_revision: 1
scope_change_ref: "SC001"
criteria:
  # --- Existing criteria (unchanged) ---
  - id: "TSC001"
    statement: "Payment gateway processes test transactions successfully with all supported card types."
    outcome_ref: "OC1"
    category: "functionality"
    priority: must_have
    status: pending

  - id: "TSC002"
    statement: "Payment gateway handles declined transactions and returns appropriate error codes."
    outcome_ref: "OC1"
    category: "error-handling"
    priority: must_have
    status: pending

  - id: "TSC003"
    statement: "Payment webhook receiver processes asynchronous payment status updates within 30 seconds."
    outcome_ref: "OC1"
    category: "integration"
    priority: must_have
    status: pending

  - id: "TSC004"
    statement: "Payment reconciliation report matches gateway settlement reports with zero discrepancies."
    outcome_ref: "OC2"
    category: "financial-accuracy"
    priority: must_have
    status: pending

  - id: "TSC005"
    statement: "Payment API response times are under 2 seconds at p99 for transaction submission."
    outcome_ref: "OC2"
    category: "performance"
    priority: should_have
    status: pending

  # --- New criteria from scope change SC001 ---
  - id: "TSC006"
    statement: "Card tokenization uses a PCI DSS Level 1 certified tokenization provider."
    outcome_ref: "OC1"
    category: "compliance"
    priority: must_have
    status: pending
    added_by_scope_change: "SC001"

  - id: "TSC007"
    statement: "No raw card numbers (PAN) are stored, logged, or transmitted by application code."
    outcome_ref: "OC1"
    category: "compliance"
    priority: must_have
    status: pending
    added_by_scope_change: "SC001"
```

**Artifact -> `runs/2025-07-20-payment-gateway/tsc.yml`** -- Revision incremented from 1 to 2. TSC006 and TSC007 added. Existing TSC001-TSC005 unchanged.
**Event -> `events/directive-2025-07-20-payment-gateway.jsonl`** -- `tsc_changed` event appended [Doc 9 SS5.3]:

```jsonl
{
  "event_type": "tsc_changed",
  "event_id": "evt-2025-07-20-payment-gateway-015",
  "timestamp": "2025-07-22T10:45:00Z",
  "run_id": "2025-07-20-payment-gateway",
  "mode": "full",
  "phase": "think",
  "command": "edikt:tsc",
  "work_item_id": null,
  "severity": "info",
  "emitted_by": "orchestrator",
  "payload": {
    "change_type": "criteria_added",
    "previous_revision": 1,
    "new_revision": 2,
    "scope_change_ref": "SC001",
    "added_criteria_ids": ["TSC006", "TSC007"],
    "modified_criteria_ids": [],
    "removed_criteria_ids": []
  }
}
```

**Checkpoint** Verify:

- TSC revision is now 2.
- Existing criteria (TSC001-TSC005) are unchanged -- no modifications to statements, priorities, or statuses.
- New criteria TSC006 and TSC007 exist with all required fields.
- Both new criteria reference the scope change via `added_by_scope_change: "SC001"`.
- The `tsc_changed` event includes `scope_change_ref: "SC001"` for traceability.

**Cross-artifact revision tracking:** SC001 -> TSC revision 2 (criteria added).

---

## Step 4: Update Binding Standard

**Actor:** Orchestrator
**Phase:** Think (re-entry) [Doc 6 SS3.2]
**Command:** `edikt:bind` [Doc 8 SS2.3]

```
edikt:bind
  run_id: "2025-07-20-payment-gateway"
  mode: update
```

**Precondition checks** [Doc 8 SS2.3, PRE-B1 through PRE-B3]:

| # | Check | Result |
|---|---|---|
| PRE-B1 | Run exists and is active | Pass |
| PRE-B2 | TSC exist and are valid (revision 2) | Pass |
| PRE-B3 | Current Binding Standard exists (revision 1) | Pass |

The Orchestrator adds verification mappings for the new TSC criteria while preserving all existing mappings:

```yaml
revision: 2
source_tsc_revision: 2
criteria_mappings:
  # --- Existing mappings (unchanged) ---
  - tsc_id: "TSC001"
    verification_method: "content_check"
    details: "Execute test transactions with Visa, Mastercard, and Amex test card numbers. Verify success responses."
    applicable_work_items: ["T001", "T003"]

  - tsc_id: "TSC002"
    verification_method: "content_check"
    details: "Submit transactions with expired cards, insufficient funds, and invalid CVV. Verify correct error codes."
    applicable_work_items: ["T003"]

  - tsc_id: "TSC003"
    verification_method: "content_check"
    details: "Trigger test webhooks and verify processing latency. Review webhook handler logs for timing."
    applicable_work_items: ["T004"]

  - tsc_id: "TSC004"
    verification_method: "manual_review"
    details: "Compare reconciliation report output against gateway settlement test data. Verify zero discrepancies."
    applicable_work_items: ["T005"]

  - tsc_id: "TSC005"
    verification_method: "content_check"
    details: "Run load test and verify p99 response times from test report artifact."
    applicable_work_items: ["T003"]

  # --- New mappings from scope change SC001 ---
  - tsc_id: "TSC006"
    verification_method: "content_check"
    details: >
      Verify payment integration configuration references a PCI DSS
      Level 1 certified provider. Cross-reference provider name against
      the PCI Council's list of validated service providers.
    applicable_work_items: ["T003", "T009"]

  - tsc_id: "TSC007"
    verification_method: "content_check"
    details: >
      Search codebase for raw card number patterns (regex for 13-19
      digit sequences). Verify logging configuration excludes payment
      fields. Review data flow diagram for any path where PAN could
      be stored or transmitted.
    applicable_work_items: ["T003", "T010"]
```

**Artifact -> `runs/2025-07-20-payment-gateway/binding-standard.yml`** -- Revision incremented from 1 to 2 [Doc 5 SS5].

**Checkpoint** Verify:

- Binding Standard revision is now 2.
- `source_tsc_revision` is 2 (matches current TSC revision).
- Existing mappings (TSC001-TSC005) are unchanged.
- New mappings for TSC006 and TSC007 exist with specific, actionable verification methods.
- Every TSC criterion has a corresponding mapping.

**Cross-artifact revision tracking:** SC001 -> TSC revision 2 -> Binding Standard revision 2.

---

## Step 5: Extend Plan

**Actor:** Orchestrator
**Phase:** Plan (re-entry for extension) [Doc 6 SS3.3]
**Command:** `edikt:plan` [Doc 8 SS2.4]

```
edikt:plan
  run_id: "2025-07-20-payment-gateway"
  mode: extend
  scope_change_ref: "SC001"
```

The Orchestrator creates new tasks to cover the new TSC criteria, and updates T003's acceptance criteria to incorporate the PCI requirement:

### New Tasks

**T009 -- Integrate PCI-certified tokenization provider:**

```yaml
id: "T009"
status: "ready"
scope_change_ref: "SC001"
acceptance_criteria:
  - id: "AC-T009-1"
    statement: "Application uses a PCI DSS Level 1 certified tokenization provider for all card data handling."
    tsc_ref: "TSC006"
  - id: "AC-T009-2"
    statement: "Tokenization integration passes gateway sandbox test suite."
    tsc_ref: "TSC006"
verifier_recipe: >
  Verify provider certification status. Confirm tokenization configuration
  in payment service. Execute sandbox test suite.
dependencies: ["T003"]
output_artifacts:
  - path: "src/payment/tokenization-config.yml"
  - path: "docs/pci-provider-selection.md"
binding_standard_ref: 2
```

**T010 -- Audit codebase for raw card number exposure:**

```yaml
id: "T010"
status: "ready"
scope_change_ref: "SC001"
acceptance_criteria:
  - id: "AC-T010-1"
    statement: "No raw card numbers (PAN) are found in application code, configuration, or log output."
    tsc_ref: "TSC007"
  - id: "AC-T010-2"
    statement: "Logging configuration explicitly excludes payment-related fields."
    tsc_ref: "TSC007"
  - id: "AC-T010-3"
    statement: "Data flow diagram documents all paths where card data could be handled, confirming none store or transmit raw PAN."
    tsc_ref: "TSC007"
verifier_recipe: >
  Run PAN detection regex across codebase. Review logging configuration.
  Verify data flow diagram covers all payment paths.
dependencies: []
output_artifacts:
  - path: "docs/pci-audit-report.md"
  - path: "docs/payment-data-flow.md"
binding_standard_ref: 2
```

### Updated Task

**T003 (updated):** The existing task T003's acceptance criteria are expanded by appending a new line to `T003.jsonl` with the updated entity state [Doc 4 SS6]:

```yaml
# New line appended to T003.jsonl
id: "T003"
status: "in_progress"
acceptance_criteria:
  # (existing criteria unchanged)
  - id: "AC-T003-1"
    statement: "Payment gateway API integration handles transaction submission."
    tsc_ref: "TSC001"
  - id: "AC-T003-2"
    statement: "Error handling returns appropriate codes for declined transactions."
    tsc_ref: "TSC002"
  # (new criterion added for PCI compliance)
  - id: "AC-T003-3"
    statement: "Payment service delegates all card handling to the certified tokenization provider; no raw card data passes through application code."
    tsc_ref: "TSC006"
    added_by_scope_change: "SC001"
binding_standard_ref: 2
```

**Artifact -> `.beads/backlog/tasks/T009.jsonl`** -- New task [Doc 4 SS4.3].
**Artifact -> `.beads/backlog/tasks/T010.jsonl`** -- New task [Doc 4 SS4.3].
**Artifact -> `.beads/backlog/tasks/T003.jsonl`** -- Updated (new line appended with revised acceptance criteria) [Doc 4 SS6].

**Checkpoint** Verify:

- New tasks T009 and T010 meet Definition of Ready [Doc 3 SS2]: scope is bounded, acceptance criteria are binary-testable, verifier recipe is explicit, dependencies are declared, output artifacts are specified.
- T003's updated acceptance criteria include the PCI compliance criterion (AC-T003-3).
- New tasks reference `scope_change_ref: "SC001"` for traceability.
- Dependencies are declared: T009 depends on T003.
- All new and updated tasks reference `binding_standard_ref: 2`.
- Existing tasks (T001, T002, T004-T008) are not modified.

**Cross-artifact revision tracking:** SC001 -> TSC revision 2 -> Binding Standard revision 2 -> Tasks T009, T010 (new), T003 (updated).

---

## Step 6: Resume Build -> Verify -> Learn

**Actors:** Builder, Verifier, Orchestrator
**Phases:** Build -> Execute -> Verify [Doc 6 SS3.5-SS3.6]

The run resumes the normal flow [Doc 8 SS3.4]:

### 6.1 Complete Modified and New Tasks

| Task | Action | Status Flow |
|---|---|---|
| T003 (updated) | Builder completes remaining work including PCI compliance integration | `in_progress` -> `in_review` |
| T009 | Builder integrates PCI-certified tokenization provider | `ready` -> `in_progress` -> `in_review` |
| T010 | Builder audits codebase and produces data flow diagram | `ready` -> `in_progress` -> `in_review` |

The Builder works within the updated scope. If additional scope issues are discovered, the Builder escalates again -- the escalation protocol is recursive [Doc 2 SS7].

### 6.2 Verify Updated and New Tasks

For each task in `in_review`, the Verifier executes `edikt:verify` [Doc 8 SS2.6]:

```
edikt:verify
  run_id: "2025-07-20-payment-gateway"
  work_item_id: "T003"
  is_remediation: false
```

The Verifier verifies T003 against the **updated** Binding Standard (revision 2), which now includes mappings for TSC006 and TSC007. The Verifier checks:

- AC-T003-1: Transaction submission works -- `pass`.
- AC-T003-2: Error handling returns correct codes -- `pass`.
- AC-T003-3: Payment service delegates card handling to tokenization provider -- `pass`.

Similarly for T009 and T010.

**Event -> `events/verify-2025-07-20-payment-gateway.jsonl`** -- `verify_result` events for all acceptance criteria on T003 (updated), T009, and T010 [Doc 9 SS5.7].

### 6.3 Verify All TSC Criteria

Across the full task set, the new TSC criteria are verified:

| TSC | Verified Through | Result |
|---|---|---|
| TSC006 (PCI-certified provider) | T003 (AC-T003-3), T009 (AC-T009-1, AC-T009-2) | `pass` |
| TSC007 (no raw PAN) | T010 (AC-T010-1, AC-T010-2, AC-T010-3) | `pass` |

**Checkpoint** All tasks including T003 (updated), T009, and T010 are in `done` status. All TSC criteria including TSC006 and TSC007 have `pass` verdicts. Verification events reference the correct Binding Standard revision (2).

---

## Step 7: Certify with Scope Change Audit

**Actor:** Orchestrator
**Phase:** Learn [Doc 6 SS3.7]
**Command:** `edikt:certify` [Doc 8 SS2.7]

```
edikt:certify
  run_id: "2025-07-20-payment-gateway"
  allow_exceptions: false
```

The certification artifact [Doc 5 SS7] records the complete scope change audit trail:

```yaml
run_id: "2025-07-20-payment-gateway"
certification_status: "certified"
timestamp: "2025-07-30T14:00:00Z"
tsc_revision: 2
binding_standard_revision: 2
criteria_results:
  - tsc_id: "TSC001"
    final_status: passed
    evidence_ref: "events/verify-2025-07-20-payment-gateway.jsonl#evt-...-008"
  - tsc_id: "TSC002"
    final_status: passed
    evidence_ref: "events/verify-2025-07-20-payment-gateway.jsonl#evt-...-009"
  - tsc_id: "TSC003"
    final_status: passed
    evidence_ref: "events/verify-2025-07-20-payment-gateway.jsonl#evt-...-012"
  - tsc_id: "TSC004"
    final_status: passed
    evidence_ref: "events/verify-2025-07-20-payment-gateway.jsonl#evt-...-015"
  - tsc_id: "TSC005"
    final_status: passed
    evidence_ref: "events/verify-2025-07-20-payment-gateway.jsonl#evt-...-018"
  - tsc_id: "TSC006"
    final_status: passed
    evidence_ref: "events/verify-2025-07-20-payment-gateway.jsonl#evt-...-022"
    added_by_scope_change: "SC001"
  - tsc_id: "TSC007"
    final_status: passed
    evidence_ref: "events/verify-2025-07-20-payment-gateway.jsonl#evt-...-025"
    added_by_scope_change: "SC001"
scope_changes:
  - id: "SC001"
    summary: "PCI DSS compliance requirement for card tokenization"
    action: "approved"
    tsc_revision_before: 1
    tsc_revision_after: 2
    binding_standard_revision_before: 1
    binding_standard_revision_after: 2
    new_criteria: ["TSC006", "TSC007"]
    new_tasks: ["T009", "T010"]
    updated_tasks: ["T003"]
sign_off:
  - role: orchestrator
    timestamp: "2025-07-30T14:00:00Z"
    approval: true
```

**Artifact -> `governance/certifications/2025-07-20-payment-gateway/certification.yml`** -- Certification packet with scope change audit trail [Doc 5 SS7].
**Artifact -> `governance/certifications/2025-07-20-payment-gateway/README.md`** -- Human-readable summary.
**Event -> `events/directive-2025-07-20-payment-gateway.jsonl`** -- `certification_issued` event [Doc 9 SS5.8].

**Checkpoint** (Final):

- Certification references SC001 in the `scope_changes` section.
- All criteria (original TSC001-TSC005 and added TSC006-TSC007) show `passed`.
- The scope change audit trail documents the full revision chain: SC001 -> TSC rev 1->2 -> BS rev 1->2 -> new tasks T009, T010 -> updated task T003.
- `certification_issued` event is logged with `certification_status: certified`.

---

## Expected Final State

| Artifact | Path | Status |
|---|---|---|
| Scope changes | `runs/2025-07-20-payment-gateway/scope-changes.yml` | SC001 recorded with `approved` action |
| TSC | `runs/2025-07-20-payment-gateway/tsc.yml` | Revision 2; TSC006 + TSC007 added; all `passed` |
| Binding Standard | `runs/2025-07-20-payment-gateway/binding-standard.yml` | Revision 2; mappings for TSC006 + TSC007 added |
| New tasks | `.beads/backlog/tasks/T009.jsonl`, `T010.jsonl` | `done` |
| Updated task | `.beads/backlog/tasks/T003.jsonl` | `done` (revised scope) |
| Directive events | `events/directive-2025-07-20-payment-gateway.jsonl` | `scope_change` + `tsc_changed` + `phase_transition` events + `certification_issued` |
| Verify events | `events/verify-2025-07-20-payment-gateway.jsonl` | All criteria `pass` including TSC006, TSC007 |
| Certification | `governance/certifications/2025-07-20-payment-gateway/certification.yml` | `certified` with scope change audit trail |

---

## Cross-Artifact Revision Tracking Summary

The following table demonstrates end-to-end traceability from the scope change through all affected artifacts:

| Chain Link | From | To | Reference |
|---|---|---|---|
| 1. Scope change recorded | Builder escalation | SC001 in `scope-changes.yml` | `source: builder_escalation`, `source_work_item: T003` |
| 2. TSC updated | SC001 | TSC revision 1 -> 2 | `tsc_changed` event with `scope_change_ref: SC001` |
| 3. Binding Standard updated | TSC revision 2 | BS revision 1 -> 2 | `source_tsc_revision: 2` in `binding-standard.yml` |
| 4. Plan extended | SC001 | T009, T010 (new); T003 (updated) | `scope_change_ref: SC001` in new task entities |
| 5. Verification | T003, T009, T010 | TSC006, TSC007 verified | `verify_result` events reference `binding_standard_ref: 2` |
| 6. Certification | SC001 audit trail | Certification packet | `scope_changes[0].id: SC001` with full revision history |

This chain ensures that any auditor can trace from the certification packet back through the scope change to the original Builder escalation, and forward from the scope change through every artifact that was modified as a result.

---

## Event Type Coverage

This runbook exercises the following event types:

| Event Type | Step | Log File | Severity |
|---|---|---|---|
| `scope_change` | Step 2 | `events/directive-*.jsonl` | `warn` |
| `tsc_changed` | Step 3 | `events/directive-*.jsonl` | `info` |
| `phase_transition` | Steps 2, 5, 6, 7 | `events/directive-*.jsonl` | `info` |
| `verify_result` | Step 6 | `events/verify-*.jsonl` | `info` |
| `certification_issued` | Step 7 | `events/directive-*.jsonl` | `info` |

---

## What This Runbook Validates

- The scope change sequence [Doc 8 SS3.4] executes correctly: record -> TSC update -> Binding Standard update -> plan extend -> resume build [Doc 8 SS3.4].
- TSC evolution preserves existing criteria while adding new ones [Doc 5 SS4]. Criteria TSC001-TSC005 are unchanged after the scope change.
- Binding Standard update is additive [Doc 5 SS5]. Existing verification mappings are not modified when new mappings are added.
- Plan extension creates new tasks (T009, T010) without disturbing existing tasks (T001, T002, T004-T008) [Doc 8 SS2.4].
- `scope_change` events are emitted with correct payloads including `scope_change_id`, `action`, `source`, and `severity: warn` [Doc 9 SS5.4].
- Cross-artifact revision tracking enables full traceability: scope change -> TSC revision -> Binding Standard revision -> new/updated tasks -> verification -> certification [Doc 5 SS4, SS5, SS6].
- Builder escalation protocol works correctly: Builder identifies out-of-scope requirement, escalates with evidence, and does not make scope decisions unilaterally [Doc 2 SS4, SS7].
- `edikt:tsc` update mode correctly increments revision and references `scope_change_ref` [Doc 8 SS2.2].
- `edikt:plan` extend mode creates new entities without modifying existing ones [Doc 8 SS2.4].
- Certification with scope change audit trail provides a complete record of all scope evolution [Doc 5 SS7, Doc 8 SS2.7].
