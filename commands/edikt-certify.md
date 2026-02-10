# edikt:certify Command Spec

**Command:** `edikt:certify`
**Primary Phase:** Learn
**Source:** Doc 8 Section 2.7

---

## Intent

Evaluate TSC (Technical Success Criteria) satisfaction, compile a formal certification record, and close the run. This command is the terminal governance gate: it examines the aggregate verification outcomes against the TSC, determines whether the run meets the certification threshold, produces a certification artifact that serves as the authoritative record of run completion, and issues a `certification_issued` directive event. Certification may be unconditional (all criteria passed) or conditional (certified with documented exceptions for deferred criteria). The command enforces that all work is complete, all must-have criteria are satisfied, and all backlog items have reached terminal states before certification can proceed.

---

## Parameters

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `run_id` | string | Yes | -- | Unique identifier for the run to certify. Must reference an existing run with completed verification. |
| `allow_exceptions` | boolean | No | `false` | When `true`, permits certification even if some criteria are deferred (not failed), provided each deferred criterion has a documented rationale. When `false` (default), all criteria must have passed -- any non-passing criterion halts certification. |

---

## Preconditions

| ID | Condition | Description |
|---|---|---|
| PRE-CE1 | Run exists | The run identified by `run_id` must exist and its run directory and artifacts must be intact. The run need not be in an active execution state, but its governance artifacts (TSC, backlog, verification results) must be present and readable. |
| PRE-CE2 | All must-have criteria passed | Every TSC criterion tagged as `must_have` must have a verification result of `pass`. Must-have criteria represent non-negotiable requirements -- no exceptions are permitted for must-have failures. Violation produces ERR_MUST_HAVE_FAILED. |
| PRE-CE3 | Zero failed criteria | No TSC criterion may have a verification result of `fail`. A failed criterion indicates unresolved deficiencies that must be remediated before certification. Note: `deferred` is distinct from `fail` -- deferred criteria are handled by the `allow_exceptions` parameter. Violation produces ERR_CRITERIA_FAILED. |
| PRE-CE4 | If `allow_exceptions=false`: all criteria passed | When exceptions are not allowed, every TSC criterion must have a verification result of `pass`. No deferred, skipped, or incomplete criteria are permitted. This is the strict certification path. |
| PRE-CE5 | If `allow_exceptions=true`: deferred criteria have rationale | When exceptions are allowed, every deferred criterion must have a documented rationale explaining why it was deferred and what conditions would resolve it. Deferred criteria without rationale are treated as failures. |
| PRE-CE6 | All backlog items in terminal state | Every item in the run's backlog must be in a terminal state: `done`, `verified`, `cancelled`, or `deferred`. No items may be `in_progress`, `in_review`, `blocked`, or `pending`. Violation produces ERR_WORK_INCOMPLETE. |
| PRE-CE7 | Learn phase criteria met | The Learn phase must have been executed (lessons captured, compaction completed as applicable). Certification without learning violates the phase model -- the Learn phase is a prerequisite to certification, not a post-certification activity. |

All preconditions are evaluated before any certification artifacts are created. Failure at any precondition halts execution immediately.

---

## Produced Artifacts

| Artifact | Path | Description |
|---|---|---|
| Certification record | `governance/certifications/<run-id>/certification.yml` | The authoritative certification artifact. Contains: run metadata, TSC criteria results (pass/deferred with rationale for each), certification status, timestamp, certifying agent identity, and references to verification evidence. This file is the single source of truth for the run's certification status. |
| Certification README | `governance/certifications/<run-id>/README.md` | A human-readable summary of the certification. Contains: run identifier, certification status, summary of criteria outcomes, list of any exceptions with rationale, and links to supporting artifacts (verification logs, TSC, backlog). Intended for stakeholder review without requiring YAML parsing. |
| Directive event | Event log | A `certification_issued` event logged to the directive event log. Contains: `run_id`, certification status, timestamp, criteria summary (counts of passed, deferred, total), and a reference to the `certification.yml` path. |

### Certification Record Schema

The `certification.yml` file conforms to the following structure:

| Field | Type | Description |
|---|---|---|
| `schema_version` | string | Schema version for the certification format. |
| `run_id` | string | The certified run identifier. |
| `certification_status` | enum: `certified` \| `certified_with_exceptions` | Final certification disposition. `certified` when all criteria passed. `certified_with_exceptions` when deferred criteria exist with rationale. |
| `timestamp` | ISO 8601 | Time the certification was issued. |
| `certifying_agent` | string | Role identifier of the agent that executed the certification command. |
| `criteria_results` | array | Per-criterion results. Each entry contains `criterion_id`, `criterion_text`, `result` (pass/deferred), `evidence_ref`, and optionally `deferral_rationale`. |
| `exceptions` | array \| null | List of deferred criteria with rationale. Null when `certification_status=certified`. |
| `orchestrator_sign_off` | boolean | Whether the orchestrator has acknowledged and approved the certification. |

---

## Postconditions

| ID | Condition | Description |
|---|---|---|
| POST-CE1 | Certification valid per governance standards | The `certification.yml` artifact must be structurally valid and contain all required fields as defined in Doc 7 Section 7.3. Validators must be able to parse and verify the certification without external context. |
| POST-CE2 | Status is `certified` or `certified_with_exceptions` | The `certification_status` field must be one of the two valid terminal statuses. `certified` indicates unconditional success. `certified_with_exceptions` indicates success with documented deferrals. No other status values are permitted. |
| POST-CE3 | All criteria present in `criteria_results` | Every TSC criterion must have a corresponding entry in the `criteria_results` array. No criterion may be omitted. The results must match the verification record -- no criterion may have a certification result that contradicts its verification outcome. |
| POST-CE4 | Orchestrator sign-off recorded | The `orchestrator_sign_off` field must be set to `true`, indicating the orchestrator has reviewed and approved the certification. Certification without orchestrator acknowledgment is incomplete. |
| POST-CE5 | Certification event logged | The `certification_issued` event must be present in the directive event log with all required metadata (run_id, status, timestamp, criteria summary). |
| POST-CE6 | Certification directory exists | The directory `governance/certifications/<run-id>/` must exist and contain both `certification.yml` and `README.md`. |

---

## Failure Modes

| Error Code | Trigger | Behavior |
|---|---|---|
| ERR_MUST_HAVE_FAILED | PRE-CE2 violated: one or more `must_have` criteria did not pass | Command halts before creating any certification artifacts. Returns error identifying the failed must-have criteria by ID and their verification results. Must-have failures are absolute -- no override is possible. The failed criteria must be remediated and re-verified before certification can be attempted again. |
| ERR_CRITERIA_FAILED | PRE-CE3 violated: one or more criteria have a `fail` verification result | Command halts before creating any certification artifacts. Returns error identifying the failed criteria by ID. Failed criteria must be remediated, re-verified, and confirmed passing before certification. Note: this is distinct from deferred criteria, which are handled by `allow_exceptions`. |
| ERR_WORK_INCOMPLETE | PRE-CE6 violated: backlog items are not all in terminal states | Command halts before creating any certification artifacts. Returns error identifying the non-terminal backlog items and their current states. All work must reach a terminal state (done, verified, cancelled, deferred) before the run can be certified. |
| ERR_EXCEPTIONS_NOT_ALLOWED | PRE-CE4 violated: `allow_exceptions=false` but deferred criteria exist | Command halts before creating any certification artifacts. Returns error identifying the deferred criteria. The caller must either resolve the deferred criteria or re-invoke with `allow_exceptions=true` (provided each deferral has a rationale per PRE-CE5). |

---

## Stop Conditions

- **Must-have failure halts immediately.** If any `must_have` criterion has not passed verification, certification cannot proceed under any circumstances. Must-have criteria represent non-negotiable requirements that define minimum viability. No `allow_exceptions` flag can override a must-have failure.
- **Exceptions disallowed halts on deferred criteria.** When `allow_exceptions=false` (the default), any deferred criterion causes an immediate halt. This enforces the strict certification path where every criterion must be resolved.
- **Failed criteria halt regardless of exception policy.** Criteria with a `fail` verification result always halt certification. The `allow_exceptions` parameter only governs `deferred` criteria, not `failed` criteria. A failed criterion must be remediated and re-verified -- it cannot be deferred at the certification stage.
- **Incomplete backlog halts before artifact creation.** Non-terminal backlog items indicate unfinished work. Certification is a terminal governance gate and cannot be applied to a run with in-flight or unresolved work items.

---

## Idempotency

**Idempotent.** Re-invoking `edikt:certify` on a run that has already been certified produces the same certification artifact if the underlying state has not changed. If the run's state has changed between invocations (e.g., additional verification, remediation, or deferral rationale updates), re-certification produces an updated `certification.yml` reflecting the current state. The previous certification artifact is replaced -- certification is a point-in-time snapshot of the run's final status, and only the most recent certification is authoritative. The `certification_issued` event is appended (not deduplicated) to maintain a complete audit trail of certification attempts.
