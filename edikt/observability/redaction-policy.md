# Redaction and Never-Log Policy

**Reference:** Observability Spec (Doc 9) Section 7 -- Redaction and Never-Log Policy
**Location:** `edikt/observability/redaction-policy.md`

This document defines the mandatory redaction rules for all observability events emitted within EDIKT-governed runs. Data in the never-log categories MUST NOT appear in event payloads, log files, trace outputs, or any persisted observability artifact. Violations constitute a governance failure.

---

## 1. Never-Log Categories

The following categories of data MUST NEVER be logged, emitted in events, included in trace outputs, or persisted in any observability artifact. No exceptions.

| Category | Examples | Rationale |
|---|---|---|
| **Authentication tokens** | API keys, JWT tokens, OAuth access/refresh tokens, bearer tokens | Exposure enables unauthorized access to protected services. Tokens are high-value credentials with broad blast radius. |
| **Service account credentials** | Cloudflare Access service tokens (`CF-Access-Client-Id`, `CF-Access-Client-Secret`), Langfuse API keys, third-party service API keys | Service accounts often carry elevated privileges. Leaked credentials compromise infrastructure-level access. |
| **Secrets and passwords** | Database passwords, SSH private keys, encryption keys, `.env` file contents, signing keys | Secrets are the root of trust for system security. Logging any secret material is an irrecoverable exposure. |
| **Cloudflare Access headers** | `CF-Access-Jwt-Assertion`, `CF-Access-Client-Id`, `CF-Access-Client-Secret` | These headers carry authentication material for Cloudflare Access-protected services. They are functionally equivalent to bearer tokens. |
| **Raw sensitive documents** | Full text of confidential documents, complete contract text, proprietary source not intended for logging | Logging full document content bypasses access controls and creates uncontrolled copies of sensitive material. |
| **Personally Identifiable Information (PII)** | Email addresses, phone numbers, physical/mailing addresses, government-issued identifiers | PII logging creates regulatory exposure (GDPR, CCPA) and privacy violations. |

### Enforcement

- Event emitters MUST check payloads against these categories before emission.
- Validators MUST reject events containing never-log data.
- If never-log data is detected in a persisted event, the event MUST be purged and a `redaction_violation` event logged (without reproducing the offending data).

---

## 2. Redaction Rules

**Reference:** Doc 9 Section 7.2

When an event or log entry needs to reference data that falls into or near a never-log category, the following redaction rules apply.

### 2.1 Replacement Format

All redacted values MUST be replaced with a standardized placeholder:

```
[REDACTED:<category>]
```

Where `<category>` is one of the never-log category identifiers:

| Placeholder | Usage |
|---|---|
| `[REDACTED:auth_token]` | Authentication tokens (API keys, JWTs, OAuth tokens, bearer tokens) |
| `[REDACTED:service_credential]` | Service account credentials (CF Access tokens, Langfuse keys) |
| `[REDACTED:secret]` | Secrets, passwords, encryption keys, SSH keys |
| `[REDACTED:cf_access]` | Cloudflare Access headers and their values |
| `[REDACTED:document]` | Raw sensitive document content |
| `[REDACTED:pii]` | Personally identifiable information |

### 2.2 Log References, Not Values

Events MUST log references to sensitive data rather than the data itself:

- **Correct:** `"api_key_ref": "key-****-prod-2025", "key_id": "ak_7f3e"`
- **Incorrect:** `"api_key": "sk-live-abc123...xyz789"`

When a reference to a credential or secret is operationally necessary (e.g., to identify which key was used), log only a non-reversible identifier -- never the credential value.

### 2.3 Hash-Based Correlation

When correlation across events requires identifying the same sensitive value without exposing it, use a one-way hash:

- Compute `SHA-256(value)` and log the first 12 hex characters as a correlation identifier.
- Format: `"token_hash": "a1b2c3d4e5f6"`
- The hash MUST be computed on the raw value, not on a truncated or masked version.
- Hashes enable correlation (e.g., "the same token was used in events X and Y") without exposing the underlying value.

---

## 3. Environment Variable Protection

**Reference:** Doc 9 Section 7.3

Environment variables frequently contain secrets, credentials, and configuration values that fall under never-log categories.

### Rules

| Rule | Description |
|---|---|
| **Log variable names, not values** | Events MAY reference environment variable names (e.g., `"env_var": "DATABASE_URL"`) but MUST NOT log their values. The name identifies which configuration was in play; the value is the secret. |
| **No `.env` file contents** | The contents of `.env`, `.env.local`, `.env.production`, or any dotenv-format file MUST NOT appear in events or logs. These files are aggregations of secrets. |
| **Redaction on detection** | If an event emitter detects that a payload field contains a value matching a known environment variable pattern (e.g., `DATABASE_URL=postgres://...`), the value portion MUST be replaced with `[REDACTED:secret]`. |
| **Process environment snapshots prohibited** | Logging the full process environment (e.g., `process.env` dump, `env` command output) is unconditionally prohibited. |

### Example

```yaml
# Correct -- name only
event_type: config_loaded
env_vars_referenced:
  - DATABASE_URL
  - LANGFUSE_SECRET_KEY
  - CF_ACCESS_CLIENT_SECRET

# Incorrect -- values exposed (NEVER DO THIS)
event_type: config_loaded
env_vars:
  DATABASE_URL: "postgres://user:password@host:5432/db"
  LANGFUSE_SECRET_KEY: "sk-lf-abc123..."
```

---

## 4. Artifact Content in Events

**Reference:** Doc 9 Section 7.4

Observability events frequently reference artifacts (source files, configuration files, governance documents). Events MUST reference artifacts by path and revision rather than embedding their content.

### Rules

| Rule | Description |
|---|---|
| **Reference by path + revision** | Events MUST identify artifacts using their filesystem path and, where applicable, their Git revision (commit SHA or tag). This enables reconstruction without embedding. |
| **No content embedding** | Event payloads MUST NOT contain the full text of referenced artifacts. Embedding creates uncontrolled copies, inflates event size, and risks including sensitive content. |
| **Structured reference format** | Use the following structure for artifact references in event payloads: `{"path": "<relative-path>", "revision": "<git-sha-or-tag>"}` |
| **Excerpt exception** | Short excerpts (under 200 characters) are permitted when operationally necessary for the event to be self-contained (see Section 5 below for details). |

### Example

```yaml
# Correct -- reference by path and revision
event_type: verify_result
artifact_ref:
  path: "edikt/observability/trace-taxonomy.yml"
  revision: "a1b2c3d"

# Incorrect -- embedded content (NEVER DO THIS)
event_type: verify_result
artifact_content: |
  schema_version: "1.0.0"
  artifact_type: trace_taxonomy
  tags:
    - name: mode
      description: ...
      (full file content)
```

---

## 5. Verification Evidence Handling

**Reference:** Doc 9 Section 7.5

Verification events (`verify_result`) require evidence fields that describe what was observed. Evidence must be informative without violating redaction rules.

### Rules

| Rule | Description |
|---|---|
| **Path + line references** | Evidence SHOULD reference specific file paths and line numbers (e.g., `"evidence": "trace-taxonomy.yml L42-48 defines the mode tag with required=yes"`). This enables independent verification without embedding. |
| **Short excerpts permitted** | Direct text excerpts under 200 characters are acceptable in evidence fields when they make the evidence self-contained and do not contain never-log data. |
| **Excerpt length enforcement** | Excerpts exceeding 200 characters MUST be truncated with `[...]` and accompanied by a path + line reference for the full content. |
| **Never-log data in evidence** | If the artifact being verified contains never-log data (e.g., a configuration file with credentials), the evidence MUST use path + line references exclusively. No excerpts of never-log material, regardless of length. |

### Example

```yaml
# Good -- path + line reference with short excerpt
evidence: >
  redaction-policy.md L15-22 defines never-log categories table
  with 6 categories including "Authentication tokens" and "PII".

# Good -- path + line reference only (when content is sensitive)
evidence: >
  .env.production L3 contains DATABASE_URL assignment.
  Value verified as present; content not excerpted per redaction policy.

# Bad -- long excerpt exceeding 200 chars without reference
evidence: >
  The file contains a full table with columns for Category, Examples,
  and Rationale. The first row is Authentication tokens which includes
  API keys, JWT tokens, OAuth access/refresh tokens, bearer tokens with
  the rationale that exposure enables unauthorized access to protected
  services and tokens are high-value credentials with broad blast radius...
```

---

## Summary of Alternative Handling Mechanisms

When direct logging is prohibited, use these alternatives:

| Prohibited Action | Alternative |
|---|---|
| Log a credential value | Log `[REDACTED:<category>]` placeholder |
| Correlate events by a secret value | Log `SHA-256` hash prefix (12 hex chars) |
| Include environment variable values | Log environment variable names only |
| Embed artifact content in events | Reference by `path + revision` |
| Include long verification excerpts | Use `path + line` reference; excerpt < 200 chars |
| Log raw sensitive document text | Reference by `path + revision`; never embed |
