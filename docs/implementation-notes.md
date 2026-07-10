# Implementation notes — serving-contracts

Running log of notable decisions, ambiguities, classifications (MAJOR/MINOR/PATCH), review
outcomes, and recorded assumptions. Deviations from the approved plan go under **Deviations**
per the program deviation policy:

> When repository evidence forces a deviation from the approved plan, choose the conservative
> reversible option, record the evidence, decision, consequences, and follow-up under
> `Deviations`, and continue. Pause only when the deviation changes public contracts, repository
> ownership, security posture, or milestone scope.

Note: in this repo, almost every substantive file IS a public contract — expect the pause
condition to apply more often than elsewhere. Fixture additions, doc clarifications, and
PATCH-level fixes proceed under the policy; field/semantics changes pause for review.

## Running log

### 2026-07-10 — SC-T001 bootstrap

- Created the 15-doc set (`docs/`), the ADR seeds (`docs/adr/`), and
  `compatibility/compatibility-policy.md` on a fresh repo (no prior commits).
- **Recorded assumption (workload-fixture ownership):** the standalone repo prompt says the
  eight named workloads "ship as versioned examples", while the program contract document
  (04-shared-contracts §Contract 3) and the responsibility matrix state they ship here only as
  **non-normative example fixtures**, with the canonical versioned workload suite owned by
  `inferbench` (IB-T003) and consumed by `fleetlab` from inferbench. The docs here follow the
  program documents (non-normative fixtures). The two readings are compatible; no contract
  surface changes — logged as an assumption, not a deviation.
- **Recorded assumption (ADR pre-decisions):** ADR-0002 (JSON Schema draft 2020-12) and
  ADR-0003 (OpenAPI 3.1.x) are recorded now, before any schema exists, because the compatibility
  policy and testing doc need to reference pinned choices. Both are reversible at zero cost
  until the first schema file is authored in SC-T002/T003; they will be re-confirmed then.
- **Review status:** SC-T001 stop condition is "policy reviewed by the user" — user review of
  `compatibility/compatibility-policy.md` is **pending** as of this entry. No schema work
  (SC-T002+) starts before that review.

### 2026-07-10 — SC-T002 Inference API contract (Contract 1)

- Authored `openapi/inference-api.yaml` + golden fixtures `examples/api/**` (layout per
  ADR-0004: negatives in `invalid/` with `.reason.txt` notes).
- **Sequencing note:** the SC-T001 stop condition (user policy review) was still logged as
  pending; SC-T002 proceeded on explicit direction that SC-T001 had landed and SC-T002 should
  execute. If policy review later changes SC-T001 outputs, this contract re-syncs (pre-release,
  no tag yet — free to amend).
- **ADR re-confirmations:** ADR-0003 re-confirmed at authoring — exact patch `openapi: 3.1.0`.
  ADR-0002 re-confirmed — all schema objects are JSON Schema 2020-12 dialect (uses
  `dependentSchemas`, `not`, `const`, type arrays for nullability).
- **Authoring decisions (contract surface; all within the approved Contract 1 semantics):**
  - `error.request_id` is a **required** member of the error envelope — the plan requires the
    request ID in error bodies; this is an additive extension over the plain OpenAI envelope.
  - "Monotonically increasing chunk indices" is encoded checkably as a **required SSE `id:`
    field** per event (zero-based, +1 per event, including the error event and `[DONE]`).
    Standard SSE; OpenAI clients ignore it, so wire compatibility is preserved.
  - `canceled` carries `http_status: 499` in the taxonomy as a logging/metrics convention only —
    no HTTP response is delivered to a disconnected client; it is not an OpenAPI response entry.
  - `max_tokens`/`max_completion_tokens` are mutually exclusive (`conflicting_parameters`);
    `stream_options` requires explicit `stream: true` (encoded via `not` / `dependentSchemas`).
  - Message subset = `role` (`system|user|assistant`) + **string** `content`; the
    rejection-not-ignore rule applies at every nesting level (`additionalProperties: false`
    throughout; array-of-parts content is `unsupported_value`).
  - `n` unsupported ⇒ exactly one choice with `index: 0` (encoded `maxItems: 1`, `const: 0`);
    `finish_reason` ∈ {`stop`, `length`}.
  - Retryability vocabulary in `x-error-taxonomy`: `never` / `after_retry_after` /
    `pre_first_token_only`, plus the global never-retry-after-first-token rule.
  - The `text/event-stream` media-type schema is the **per-event payload** schema
    (`oneOf` chunk|error) — precedent: OpenAI's published spec; also documents the mid-stream
    error event shape machine-readably.
- **Validation evidence (commands run 2026-07-10):**
  - `npx -y @redocly/cli@latest lint openapi/inference-api.yaml` → “Your API description is
    valid.” **0 errors, 4 warnings, exit code 0.** Accepted warnings, each deliberate:
    `info-license` ×1 (repo has no license yet — license choice is a user decision, latest at
    SC-T009 release review); `operation-4xx-response` ×3 (`/healthz`, `/readyz`, `/metrics` are
    unauthenticated, parameterless probe/scrape endpoints with genuinely no 4xx surface —
    fabricating one would distort the contract). Revisit via lint config at SC-T008.
  - `python3 -m openapi_spec_validator openapi/inference-api.yaml` → `OK`, exit code 0.
  - Throwaway fixture-consistency script (scratchpad; permanent kit is SC-T008), Python
    `jsonschema` Draft 2020-12: **81/81 checks PASS** — positives validate (3 requests,
    response, model list, 10 error envelopes = full taxonomy exactly once); all 14 negatives
    fail their schema (spot-checked failure *reasons*: `not`, `dependentSchemas`, nested
    `additionalProperties` each trip on the intended fixture); SSE transcripts checked for
    framing, strictly monotonic `id:` from 0, chunk validity, constant `id`/`created`,
    exactly-one `finish_reason`, usage-only final chunk iff `include_usage`, terminal `[DONE]`
    on success, error-event-then-close (no `[DONE]`, no retry) on the error transcript.
  - Redocly quirk recorded: its example validator applies `dependentSchemas` subschemas in
    isolation with injected strictness, falsely flagging valid inline streaming examples; the
    inline streaming request example was dropped in favor of the golden fixtures (which are
    canonical anyway). Python jsonschema validates the same instances correctly.
- **Classification:** pre-release contract authoring (no tag exists); ships in v0.1.0. No
  SemVer bump applicable yet.

## Deviations
