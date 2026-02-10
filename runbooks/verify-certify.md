# Runbook 3: Verification to Certification Packet Issuance

**Reference:** Operational Runbooks (Doc 10) Section 5
**Location:** `runbooks/verify-certify.md`

This runbook covers the end-to-end process of verifying completed work items against the Binding Standard, handling verification failures through a remediation cycle, and issuing a certification packet once all criteria pass. It demonstrates the five-step verification procedure, binary verdict enforcement, remediation tracking, and separation of duties between Builder and Verifier.

---

## Prerequisites

Before starting this runbook, ensure:

- A governed run exists with a populated Binding Standard (`binding-standard.md`) [Doc 5 Section 5].
- At least three tasks (T001, T002, T003) are in `in_review` status, meaning the Builder considers them complete [Doc 4 Section 6].
- A Verifier agent is available who is NOT the same agent that built any of the tasks [Doc 2 Section 5].
- The event log (`directive-log.jsonl`) is active and writable [Doc 9 Section 4].
- The Builder has produced evidence artifacts for each task per the Binding Standard.

---

## Context: Separation of Duties

Throughout this runbook, separation of duties is strictly maintained [Doc 2 Section 5]:

| Role | Responsibilities | Restrictions |
|---|---|---|
| **Builder** | Implements work items, produces evidence, performs remediation when failures occur. | MUST NOT verify their own work. |
| **Verifier** | Evaluates completed work against the Binding Standard, issues verdicts. | MUST NOT have built the item under review. MUST NOT modify the implementation. |
| **Orchestrator** | Coordinates handoffs, triggers certification, manages the run lifecycle. | MUST NOT override Verifier verdicts. |

---

## Context: The Five-Step Verification Procedure

Every verification in this runbook follows the same five-step procedure [Doc 3 Section 4.2]:

| Step | Action |
|---|---|
| **1. Locate binding** | Find the Binding Standard entry (BS-NNN) that corresponds to the work item's criteria. |
| **2. Examine evidence** | Review all evidence artifacts the Builder produced for this criterion. |
| **3. Apply checks** | Evaluate each verification check in the binding entry against the evidence. |
| **4. Determine verdict** | Issue a binary verdict: `pass` or `fail`. There are no partial passes [Doc 3 Section 4.1]. |
| **5. Record result** | Log the `verify_result` event with verdict, evidence references, and reasoning. |

---

## Step 1: Verify T001 -- Pass Scenario

**Actor:** Verifier
**Purpose:** Demonstrate a straightforward passing verification.

### 1.1 Receive Handoff

The Orchestrator hands T001 to the Verifier for review [Doc 2 Section 7]:

```
Verification handoff:
  run_id: RUN-20260209-001
  entity_id: T001
  binding_id: BS-001
  builder_agent: Builder-A
  verifier_agent: Verifier-B
  status: in_review
```

Checkpoint: Confirm that the Verifier (Verifier-B) is NOT the same agent that built T001 (Builder-A). If they are the same agent, the verification MUST NOT proceed -- reassign to a different Verifier.

### 1.2 Execute the Five-Step Procedure

**Step 1 -- Locate binding:** Open `runs/RUN-20260209-001/binding-standard.md` and find BS-001.

```markdown
## BS-001 (from TSC-001: Config Inheritance)
Verify: A child module configuration file that specifies a subset of
keys inherits all unspecified keys from its parent module. Override
values in the child take precedence.
Evidence: Test output showing parent values inherited and child
overrides applied.
```

**Step 2 -- Examine evidence:** Review the artifacts the Builder produced:

- `src/config/inheritance.py` -- implementation file.
- `tests/test_inheritance.py` -- test file with 6 test cases.
- `tests/output/test_inheritance_results.txt` -- test execution output showing all 6 tests pass.

**Step 3 -- Apply checks:**

| Check | Evidence | Result |
|---|---|---|
| Child inherits unspecified keys from parent | Test `test_child_inherits_parent_defaults` passes with correct inherited values in output. | Pass |
| Override values take precedence | Test `test_child_override_precedence` passes showing child value replaces parent. | Pass |
| Test output provided as evidence | `test_inheritance_results.txt` exists and shows 6/6 passing. | Pass |

**Step 4 -- Determine verdict:** All checks pass. Verdict: **pass**.

**Step 5 -- Record result:**

### 1.3 Invoke `edikt:verify`

```
edikt:verify
  run_id: RUN-20260209-001
  entity_id: T001
  binding_id: BS-001
  verdict: pass
  evidence:
    - path: tests/output/test_inheritance_results.txt
      description: "6/6 tests pass covering inheritance and override behavior"
    - path: tests/test_inheritance.py
      description: "Test source with named cases for each check"
  reasoning: "All binding checks satisfied. Inheritance works correctly,
              overrides take precedence, and evidence is complete."
```

Event: A `verify_result` event is appended to the directive log [Doc 9 Section 5.7]:

```jsonl
{"event_type":"verify_result","run_id":"RUN-20260209-001","entity_id":"T001","binding_id":"BS-001","verdict":"pass","is_remediation_reverify":false,"previous_failure_count":0,"evidence":["tests/output/test_inheritance_results.txt","tests/test_inheritance.py"],"reasoning":"All binding checks satisfied. Inheritance works correctly, overrides take precedence, and evidence is complete.","verifier":"Verifier-B","timestamp":"2026-02-09T11:00:00Z"}
```

Status transition [Doc 4 Section 6]:

```jsonl
{"event_type":"status_changed","run_id":"RUN-20260209-001","entity_id":"T001","from_status":"in_review","to_status":"done","timestamp":"2026-02-09T11:00:00Z"}
```

Checkpoint: T001 is `done`. The verification event exists in the log with verdict `pass`, `is_remediation_reverify: false`, and `previous_failure_count: 0`.

---

## Step 2: Verify T002 -- Fail Scenario

**Actor:** Verifier
**Purpose:** Demonstrate a failing verification with specific evidence of what failed and remediation instructions.

### 2.1 Receive Handoff

```
Verification handoff:
  run_id: RUN-20260209-001
  entity_id: T002
  binding_id: BS-002
  builder_agent: Builder-A
  verifier_agent: Verifier-B
  status: in_review
```

### 2.2 Execute the Five-Step Procedure

**Step 1 -- Locate binding:** Open `runs/RUN-20260209-001/binding-standard.md` and find BS-002.

```markdown
## BS-002 (from TSC-002: API Contract Update)
Verify: The updated API endpoint returns inheritance metadata in its
response schema. All existing consumer test suites pass without
modification (backward compatibility).
Evidence: API response sample showing inheritance fields. CI test
results for all consumers.
```

**Step 2 -- Examine evidence:** Review the artifacts the Builder produced:

- `src/api/config_endpoint.py` -- updated endpoint implementation.
- `docs/api/response_sample.json` -- sample API response.
- `ci/consumer_test_results.txt` -- CI output for consumer test suites.

**Step 3 -- Apply checks:**

| Check | Evidence | Result |
|---|---|---|
| API returns inheritance metadata | `response_sample.json` includes `inheritance` field with parent reference and override indicators. | Pass |
| Existing consumer tests pass (backward compatibility) | `consumer_test_results.txt` shows 47/52 tests pass. 5 tests in `billing-service` fail with `KeyError: 'config_version'`. | **Fail** |
| CI test results provided | `consumer_test_results.txt` exists. | Pass |

**Step 4 -- Determine verdict:** One check failed. Verdict: **fail**. There are no partial passes -- a single failed check means the entire verification fails [Doc 3 Section 4.1].

**Step 5 -- Record result:**

### 2.3 Invoke `edikt:verify` with Failure

```
edikt:verify
  run_id: RUN-20260209-001
  entity_id: T002
  binding_id: BS-002
  verdict: fail
  evidence:
    - path: ci/consumer_test_results.txt
      description: "47/52 pass, 5 fail in billing-service"
    - path: docs/api/response_sample.json
      description: "Inheritance metadata present in response"
  reasoning: "API response schema is correct, but backward compatibility
              is broken. The billing-service consumer fails 5 tests due
              to a missing 'config_version' field in the new response
              format. The field was present in the old format but was
              dropped during the API update."
  failure_details:
    failed_check: "All existing consumer test suites pass without modification"
    specific_failure: "billing-service: 5 tests fail with KeyError on 'config_version'"
    remediation_guidance: "Restore the 'config_version' field in the API response.
                          It was present in the previous schema and consumers
                          depend on it. Add it alongside the new inheritance fields."
```

Event: A `verify_result` event with verdict `fail` [Doc 9 Section 5.7]:

```jsonl
{"event_type":"verify_result","run_id":"RUN-20260209-001","entity_id":"T002","binding_id":"BS-002","verdict":"fail","is_remediation_reverify":false,"previous_failure_count":0,"evidence":["ci/consumer_test_results.txt","docs/api/response_sample.json"],"reasoning":"API response schema is correct, but backward compatibility is broken. billing-service fails 5 tests due to missing config_version field.","failure_details":{"failed_check":"All existing consumer test suites pass without modification","specific_failure":"billing-service: 5 tests fail with KeyError on config_version","remediation_guidance":"Restore the config_version field in the API response alongside new inheritance fields."},"verifier":"Verifier-B","timestamp":"2026-02-09T11:30:00Z"}
```

Status transition -- the task returns to `in_progress` for remediation [Doc 4 Section 6]:

```jsonl
{"event_type":"status_changed","run_id":"RUN-20260209-001","entity_id":"T002","from_status":"in_review","to_status":"in_progress","timestamp":"2026-02-09T11:30:00Z","reason":"verification_failed"}
```

Checkpoint: T002 has failed verification. The `verify_result` event contains specific failure details and remediation guidance. The task has been returned to `in_progress` status.

**Key principle:** Failed criteria produce specific evidence of what failed and actionable remediation instructions [Doc 3 Section 7]. Vague feedback like "needs improvement" is not acceptable. The Verifier must identify the exact check that failed, the specific evidence of failure, and concrete steps to fix it.

---

## Step 3: Remediate T002

**Actor:** Builder (remediation), then Orchestrator (handoff)
**Purpose:** Fix the issue identified in verification and prepare for re-verification.

### 3.1 Builder Receives Remediation Instructions

The Orchestrator hands the failed task back to the Builder with the Verifier's remediation guidance [Doc 2 Section 7], [Doc 6 Section 3.5]:

```
Remediation handoff:
  run_id: RUN-20260209-001
  entity_id: T002
  failure_count: 1
  remediation_guidance: "Restore the 'config_version' field in the API
                         response. It was present in the previous schema
                         and consumers depend on it. Add it alongside
                         the new inheritance fields."
```

### 3.2 Builder Performs Remediation

The Builder addresses the specific failure [Doc 3 Section 7]:

1. Opens `src/api/config_endpoint.py`.
2. Identifies that the `config_version` field was removed when the response schema was restructured.
3. Adds `config_version` back to the response, alongside the new `inheritance` fields.
4. Reruns the billing-service consumer tests locally to confirm the fix.
5. Updates `ci/consumer_test_results.txt` with new results showing 52/52 pass.
6. Updates `docs/api/response_sample.json` to include both `config_version` and `inheritance` fields.

### 3.3 Builder Marks Task Ready for Re-Review

```
# Status transition: in_progress -> in_review (again)
```

Event:

```jsonl
{"event_type":"status_changed","run_id":"RUN-20260209-001","entity_id":"T002","from_status":"in_progress","to_status":"in_review","timestamp":"2026-02-09T12:15:00Z","note":"remediation_complete"}
```

Checkpoint: The Builder has performed a targeted fix addressing the specific failure. The task is back in `in_review` status, ready for re-verification.

---

## Step 4: Re-Verify T002 -- Pass After Remediation

**Actor:** Verifier
**Purpose:** Re-verify T002 after the Builder's remediation, demonstrating the fail-fix-reverify-pass cycle.

### 4.1 Receive Re-Verification Handoff

```
Re-verification handoff:
  run_id: RUN-20260209-001
  entity_id: T002
  binding_id: BS-002
  is_remediation_reverify: true
  previous_failure_count: 1
  builder_agent: Builder-A
  verifier_agent: Verifier-B
```

### 4.2 Execute the Five-Step Procedure (Re-Verification)

**Step 1 -- Locate binding:** Same BS-002 as before.

**Step 2 -- Examine evidence:** Review the UPDATED artifacts:

- `src/api/config_endpoint.py` -- now includes `config_version` field.
- `docs/api/response_sample.json` -- now includes both `config_version` and `inheritance`.
- `ci/consumer_test_results.txt` -- now shows 52/52 pass.

**Step 3 -- Apply checks:**

| Check | Evidence | Result |
|---|---|---|
| API returns inheritance metadata | `response_sample.json` includes `inheritance` field. | Pass |
| Existing consumer tests pass (backward compatibility) | `consumer_test_results.txt` shows 52/52 tests pass. `config_version` is present. | **Pass** |
| CI test results provided | `consumer_test_results.txt` exists and is updated. | Pass |

**Step 4 -- Determine verdict:** All checks now pass. Verdict: **pass**.

**Step 5 -- Record result:**

### 4.3 Invoke `edikt:verify` for Re-Verification

```
edikt:verify
  run_id: RUN-20260209-001
  entity_id: T002
  binding_id: BS-002
  verdict: pass
  is_remediation_reverify: true
  previous_failure_count: 1
  evidence:
    - path: ci/consumer_test_results.txt
      description: "52/52 tests pass after remediation"
    - path: docs/api/response_sample.json
      description: "Response includes both config_version and inheritance fields"
  reasoning: "Remediation successful. The config_version field has been
              restored in the API response. All 52 consumer tests now pass,
              confirming backward compatibility. The new inheritance fields
              are also present."
```

Event: A `verify_result` event with remediation tracking [Doc 9 Section 5.7]:

```jsonl
{"event_type":"verify_result","run_id":"RUN-20260209-001","entity_id":"T002","binding_id":"BS-002","verdict":"pass","is_remediation_reverify":true,"previous_failure_count":1,"evidence":["ci/consumer_test_results.txt","docs/api/response_sample.json"],"reasoning":"Remediation successful. config_version restored, all 52 consumer tests pass.","verifier":"Verifier-B","timestamp":"2026-02-09T12:30:00Z"}
```

Status transition:

```jsonl
{"event_type":"status_changed","run_id":"RUN-20260209-001","entity_id":"T002","from_status":"in_review","to_status":"done","timestamp":"2026-02-09T12:30:00Z"}
```

Checkpoint: T002 is now `done`. The verification event records `is_remediation_reverify: true` and `previous_failure_count: 1`, maintaining a complete audit trail of the fail-fix-reverify-pass cycle.

---

## Step 5: Verify T003 -- Pass Scenario

**Actor:** Verifier
**Purpose:** Complete verification of the final task.

### 5.1 Receive Handoff

```
Verification handoff:
  run_id: RUN-20260209-001
  entity_id: T003
  binding_id: BS-003
  builder_agent: Builder-A
  verifier_agent: Verifier-B
  status: in_review
```

### 5.2 Execute the Five-Step Procedure

**Step 1 -- Locate binding:** Open BS-003.

```markdown
## BS-003 (from TSC-003: Test Coverage)
Verify: Test suite includes at least: (a) basic inheritance,
(b) override precedence, (c) missing parent fallback, (d) circular
inheritance detection.
Evidence: Test file listing with named test cases covering each
scenario. All tests pass.
```

**Step 2 -- Examine evidence:**

- `tests/test_inheritance.py` -- test file.
- `tests/test_edge_cases.py` -- additional edge case tests.
- `tests/output/full_test_results.txt` -- combined test output.

**Step 3 -- Apply checks:**

| Check | Evidence | Result |
|---|---|---|
| (a) Basic inheritance test | `test_child_inherits_parent_defaults` in `test_inheritance.py` | Pass |
| (b) Override precedence test | `test_child_override_precedence` in `test_inheritance.py` | Pass |
| (c) Missing parent fallback test | `test_missing_parent_uses_defaults` in `test_edge_cases.py` | Pass |
| (d) Circular inheritance detection test | `test_circular_inheritance_raises_error` in `test_edge_cases.py` | Pass |
| All tests pass | `full_test_results.txt` shows 12/12 pass | Pass |

**Step 4 -- Determine verdict:** All checks pass. Verdict: **pass**.

**Step 5 -- Record result:**

### 5.3 Invoke `edikt:verify`

```
edikt:verify
  run_id: RUN-20260209-001
  entity_id: T003
  binding_id: BS-003
  verdict: pass
  evidence:
    - path: tests/output/full_test_results.txt
      description: "12/12 tests pass covering all 4 required scenarios"
    - path: tests/test_inheritance.py
      description: "Basic inheritance and override tests"
    - path: tests/test_edge_cases.py
      description: "Missing parent fallback and circular detection tests"
  reasoning: "All four required test scenarios are covered by named test
              cases. All 12 tests pass. Coverage is comprehensive."
```

Event:

```jsonl
{"event_type":"verify_result","run_id":"RUN-20260209-001","entity_id":"T003","binding_id":"BS-003","verdict":"pass","is_remediation_reverify":false,"previous_failure_count":0,"evidence":["tests/output/full_test_results.txt","tests/test_inheritance.py","tests/test_edge_cases.py"],"reasoning":"All four required test scenarios covered. 12/12 tests pass.","verifier":"Verifier-B","timestamp":"2026-02-09T13:00:00Z"}
```

Status transition:

```jsonl
{"event_type":"status_changed","run_id":"RUN-20260209-001","entity_id":"T003","from_status":"in_review","to_status":"done","timestamp":"2026-02-09T13:00:00Z"}
```

Checkpoint: T003 is `done`. All three tasks (T001, T002, T003) have now passed verification. The run is ready for pre-certification review.

---

## Step 6: Pre-Certification Review with `edikt:learn`

**Actor:** Orchestrator
**Purpose:** Capture run-level lessons and confirm readiness for certification.

### 6.1 Invoke `edikt:learn`

Before issuing certification, the Orchestrator invokes `edikt:learn` to capture lessons and review the run's state [Doc 8 Section 2.8], [Doc 6 Section 3.7]:

```
edikt:learn
  run_id: RUN-20260209-001
  action: full
```

### 6.2 Review Run State

The learn phase produces a run summary and lessons:

| Item | Status | Verification | Remediation |
|---|---|---|---|
| T001 | done | Pass (first attempt) | None |
| T002 | done | Pass (second attempt) | 1 remediation cycle: missing `config_version` field |
| T003 | done | Pass (first attempt) | None |

Lessons captured:

```markdown
## Lessons Learned -- RUN-20260209-001

### L001: API Schema Migration Checklist
When restructuring API response schemas, explicitly enumerate all
fields in the existing schema and verify each is either preserved,
intentionally removed (with consumer notification), or replaced.
The T002 failure was caused by an unintentional field omission
during restructuring.

### L002: Consumer Test Suite as Regression Gate
The billing-service consumer test suite caught the backward
compatibility break. All API changes should include a consumer
test run as a mandatory verification step, not just an evidence
artifact.
```

Event:

```jsonl
{"event_type":"learn_completed","run_id":"RUN-20260209-001","lessons_count":2,"timestamp":"2026-02-09T13:30:00Z"}
```

### 6.3 Pre-Certification Checklist

Before invoking `edikt:certify`, the Orchestrator confirms:

| Check | Status |
|---|---|
| All tasks in `done` status | T001: done, T002: done, T003: done |
| All binding standard entries have a passing `verify_result` | BS-001: pass, BS-002: pass, BS-003: pass |
| No tasks in `in_progress`, `in_review`, or `blocked` | None |
| Lessons have been captured | `learn_completed` event exists |
| Separation of duties maintained throughout | Builder-A built, Verifier-B verified -- confirmed |

Checkpoint: All pre-certification checks pass. The run is ready for certification.

---

## Step 7: Issue Certification with `edikt:certify`

**Actor:** Orchestrator
**Purpose:** Issue the formal certification packet confirming all Target State Criteria have been met.

### 7.1 Invoke `edikt:certify`

The Orchestrator invokes certification [Doc 8 Section 2.7], [Doc 5 Section 7]:

```
edikt:certify
  run_id: RUN-20260209-001
```

### 7.2 Certification Precondition Validation

The `edikt:certify` command performs its own precondition checks before issuing certification:

| Precondition | Validation |
|---|---|
| All TSC criteria have corresponding binding entries | TSC-001 -> BS-001, TSC-002 -> BS-002, TSC-003 -> BS-003. Complete. |
| All binding entries have a passing `verify_result` event | BS-001: pass, BS-002: pass, BS-003: pass. Complete. |
| No tasks remain in non-terminal states | All tasks are `done`. |
| Learn phase has been executed | `learn_completed` event exists. |

If ANY precondition fails, certification is REFUSED. The Orchestrator must resolve the issue and re-invoke.

### 7.3 Certification Packet Generation

On successful precondition validation, `edikt:certify` produces the certification packet:

Artifact: `runs/RUN-20260209-001/certification.md`

```markdown
# Certification Packet -- RUN-20260209-001

**Issued:** 2026-02-09T14:00:00Z
**Governance Mode:** light
**Certifying Agent:** Orchestrator

## Criteria Summary

| Criterion | Binding | Verdict | Attempts | Verifier |
|---|---|---|---|---|
| TSC-001: Config Inheritance | BS-001 | Pass | 1 | Verifier-B |
| TSC-002: API Contract Update | BS-002 | Pass | 2 | Verifier-B |
| TSC-003: Test Coverage | BS-003 | Pass | 1 | Verifier-B |

## Remediation History

| Task | Failure Count | Summary |
|---|---|---|
| T001 | 0 | Passed on first attempt. |
| T002 | 1 | Failed initial verification due to missing config_version field in API response. Remediated by restoring the field. Passed on re-verification. |
| T003 | 0 | Passed on first attempt. |

## Verification Evidence Index

| Binding | Evidence Artifacts |
|---|---|
| BS-001 | tests/output/test_inheritance_results.txt, tests/test_inheritance.py |
| BS-002 | ci/consumer_test_results.txt, docs/api/response_sample.json |
| BS-003 | tests/output/full_test_results.txt, tests/test_inheritance.py, tests/test_edge_cases.py |

## Separation of Duties Attestation

All work items were built by Builder-A and verified by Verifier-B.
No agent verified their own work. Separation of duties was maintained
throughout the run.

## Lessons Learned Reference

2 lessons captured in learn phase. See learn_completed event at
2026-02-09T13:30:00Z.
```

Artifact: `runs/RUN-20260209-001/certification.md` exists with all sections populated.

### 7.4 Log Certification Event

Event: A `certification_issued` event is appended [Doc 9 Section 5.8]:

```jsonl
{"event_type":"certification_issued","run_id":"RUN-20260209-001","criteria_count":3,"all_pass":true,"total_verification_attempts":4,"remediation_cycles":1,"certification_path":"runs/RUN-20260209-001/certification.md","timestamp":"2026-02-09T14:00:00Z"}
```

Checkpoint: The certification packet exists. The `certification_issued` event confirms `all_pass: true`. The run is officially certified.

---

## Post-Certification Verification

After certification, confirm the following:

### Final Event Log Contents

The directive log should contain this sequence of events (chronological):

| # | Event Type | Entity | Key Detail |
|---|---|---|---|
| 1 | `verify_result` | T001 | verdict: pass, attempt 1 |
| 2 | `status_changed` | T001 | in_review -> done |
| 3 | `verify_result` | T002 | verdict: fail, attempt 1 |
| 4 | `status_changed` | T002 | in_review -> in_progress (remediation) |
| 5 | `status_changed` | T002 | in_progress -> in_review (remediation complete) |
| 6 | `verify_result` | T002 | verdict: pass, attempt 2, is_remediation_reverify: true |
| 7 | `status_changed` | T002 | in_review -> done |
| 8 | `verify_result` | T003 | verdict: pass, attempt 1 |
| 9 | `status_changed` | T003 | in_review -> done |
| 10 | `learn_completed` | (run) | 2 lessons captured |
| 11 | `certification_issued` | (run) | all_pass: true |

### Final Task Statuses

| Task | Status |
|---|---|
| T001 | done |
| T002 | done |
| T003 | done |

### Key Invariants Maintained

| Invariant | Evidence |
|---|---|
| Binary verdicts enforced | T002 failed entirely on one check failure, no partial pass issued [Doc 3 Section 4.1]. |
| Specific failure evidence provided | T002 failure event includes exact check, exact error, and remediation guidance [Doc 3 Section 7]. |
| Remediation cycle tracked | T002 re-verification records `is_remediation_reverify: true` and `previous_failure_count: 1` [Doc 9 Section 5.7]. |
| Certification requires all pass | `edikt:certify` validated all bindings have passing verdicts before issuing [Doc 5 Section 7]. |
| Separation of duties maintained | Builder-A never verified; Verifier-B never built [Doc 2 Section 5]. |

---

## Summary Checklist

| Step | Key Output | Validation |
|---|---|---|
| 1. Verify T001 (pass) | `verify_result` with verdict: pass | T001 transitions to `done`, event logged |
| 2. Verify T002 (fail) | `verify_result` with verdict: fail, failure details, remediation guidance | T002 returns to `in_progress`, specific failure documented |
| 3. Remediate T002 | Builder fixes the specific issue | Fix addresses exact failure, evidence updated |
| 4. Re-verify T002 (pass) | `verify_result` with verdict: pass, is_remediation_reverify: true | T002 transitions to `done`, remediation tracking recorded |
| 5. Verify T003 (pass) | `verify_result` with verdict: pass | T003 transitions to `done`, all tasks now done |
| 6. Pre-certification review | `learn_completed` event, run state confirmed | Lessons captured, all preconditions for certification met |
| 7. Certify | `certification.md` packet, `certification_issued` event | All criteria pass, separation of duties attested, remediation history documented |
