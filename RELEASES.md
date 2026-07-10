# Releases — serving-contracts

Release notes live here, newest first. Each entry follows the release process in
`compatibility/compatibility-policy.md` §5: version + class, per-contract change list,
migration note (when applicable), deprecations, and — while in v0.x — the pre-1.0 rule
statement. Consumers pin releases by annotated git tag (`vMAJOR.MINOR.PATCH`, ADR-0001).

---

## v0.1.0 — initial contract bundle

- **Status:** released 2026-07-10 — user review passed (Wave-1 exit review), annotated tag
  `v0.1.0` cut. Consumers pin this tag.
- **Class:** initial release (no prior tag; SemVer classification of changes starts with the
  next release). All contract surface below is new.

### Contents of the bundle

| Contract | Files | State in v0.1.0 |
|---|---|---|
| 1 — Inference API (OpenAI-compatible subset) | `openapi/inference-api.yaml`, `examples/api/**` | Complete: endpoints + supported request-field subset with the rejection-not-ignore rule, SSE streaming semantics (framing, monotonic `id:`, `[DONE]`, usage-in-stream via `stream_options.include_usage`, mid-stream error event), error envelope + full 10-class taxonomy with retryability, request-ID and cancellation contracts. Fixtures: positive (requests, response, model list, 3 SSE transcripts, all 10 error envelopes) + 14 negatives (one per rejection case). |
| 2 — Metrics + trace vocabulary | `metrics/metrics.md`, `metrics/cardinality-policy.md` | Complete: canonical 11-metric table (types, labels, units-in-name, declared histogram bucket boundaries), normative TTFT/ITL/queue-wait measurement points with gateway-side vs client-side (`client_*`) series separated, gateway span sequence, OTel GenAI semconv pin (v1.34.0, status "Development" as of 2026-07 — re-verify at use time), allowed-label table + forbidden-label list + 10k active-series budget. |
| 3 — Benchmark data | `schemas/{workload,benchmark-run,raw-event,benchmark-result}.schema.json`, `examples/workloads/**`, `examples/benchmark/**` | Complete: all four schemas with the pooled-percentile, shed-adjacent-goodput and validity-block rules encoded structurally; the 8 named workloads as **non-normative** example fixtures (canonical suite is inferbench's); run-manifest / raw-events / result fixtures + negatives (incl. the deliberately-incomplete manifest). |
| 4 — Backend capability | `schemas/backend-capability.schema.json`, `examples/capabilities/**` | Complete: capability descriptor with dated engine metric-name **mapping** (never hardcoded; "as of 2026-07 — re-verify at use time"), cancellation-release observability; mock / llama.cpp / vLLM example descriptors + negative. |
| Compatibility policy | `compatibility/compatibility-policy.md` | Normative: SemVer rules for the bundle, breaking-change definition (shape **and** measurement-meaning), deprecation rules, release process, consumer-test (I1) mechanism, pinning + benchmark comparability rule, pre-1.0 rule. |
| Consumer compatibility kit | `kit/` (`contracts-validate.py`, `validation-map.json`, `requirements.txt`, `README.md`) | Validation-only CLI shipping inside the bundle; `selftest` / `validate` / `check` commands; per-consumer wiring docs for infergate, inferbench, fleetlab, inferops. Kit-carried contract surface: exit codes (0/1/2), artifact naming convention, `--json` `summary_format: 1`, `validation-map.json` rule set. |

Also in the bundle: `docs/` (program documentation, ADRs — explanatory, not contract surface
except where the policy says otherwise) and this file.

### Known-open items (deliberately not in v0.1.0)

- **Contracts 5 and 6 (deployment descriptor, fault scenarios) and the fleet schemas
  (hardware/model/SLO/cost/capacity-recommendation)** — SC-T006/SC-T007 — are **not** in this
  release. They arrive in a later **MINOR** (additive: new schemas + fixtures). The kit already
  auto-discovers new `schemas/*.schema.json` and has inert fixture rules pre-seeded for
  `deployment/`, `faults/`, `capacity/`, `fleet/`, so their arrival requires no kit change.
- **Schema `$id` namespace** — RESOLVED at the Wave-1 exit review (2026-07-10): user selected
  `https://github.com/duy-tung/serving-contracts/schemas/…` (stable identifier tied to the
  repo's home; not required to be resolvable). Applied to all five schemas before tagging.
- **License** — RESOLVED at the Wave-1 exit review (2026-07-10): user selected **Apache-2.0**
  for all six portfolio repositories. `LICENSE` added and `info.license` set in the OpenAPI
  document before tagging; the Redocly `info-license` warning is cleared.
- **Volatile pins carried, not re-verified online:** the OTel GenAI semconv pin (v1.34.0,
  "Development") and the llama.cpp/vLLM engine metric names in the capability examples were
  authored offline from training-time knowledge and are flagged "as of 2026-07 — re-verify at
  use time" in the files themselves. First re-verification happens at first emit/probe wiring
  (IG-T005/T006); descriptor updates are data changes, not schema changes, by design.

### Pre-1.0 rule (normative while in v0.x)

Per `compatibility/compatibility-policy.md` §8: during `v0.x`, a **MINOR release MAY contain
breaking changes only with an explicit migration note** — documented honestly, never disguised
as additive. **PATCH must never break, at any version.** Ceiling: no more than one breaking
change per program wave after v0.2 (risk R8 trigger). `v1.0.0` freezes the shapes of
Contracts 1–3 and requires a breaking-change audit (SC-T010).

### Migration policy

- There is nothing to migrate **to** v0.1.0 (first release). Consumers adopt it by pinning the
  tag in CI config and in the inference-lab pins file, then wiring the kit per `kit/README.md`.
- **From v0.1.0 onward**, migrations follow the compatibility policy: every MAJOR release —
  and every pre-1.0 breaking MINOR — ships a **mandatory migration note** in these release
  notes (what changed, why, per-consumer impact, mechanical upgrade steps). Deprecations carry
  `deprecated: true` + a removal version; at least one MINOR separates deprecation from
  removal, and fixtures exercising deprecated fields stay in `examples/` until the removal
  release. Milestone I1 re-runs on **every** release; a MAJOR is not "done" until every
  consumer has bumped its pin and I1 is green.

### Deprecations introduced

None.

### Release-checklist results (policy §5, run 2026-07-10, steps 1–4; tag blocked on step 5)

1. **Classify** — initial release; per-change classification log in
   `docs/implementation-notes.md` is complete (all entries "pre-release contract authoring;
   ships in v0.1.0").
2. **Re-verify volatile pins** — attempted; this session is offline, so the semconv pin and
   engine metric names remain dated 2026-07 with re-verify-at-use-time flags (see known-open
   items). Recorded, not silently skipped.
3. **Validate** — all green:
   - `python3 kit/contracts-validate.py selftest` → 5 schemas meta-validated (2020-12),
     positives 32/32 passed, negatives 20/20 failed-as-required, **GREEN**, exit 0.
   - `python3 -m openapi_spec_validator openapi/inference-api.yaml` → `OK`, exit 0.
   - `npx -y @redocly/cli@latest lint openapi/inference-api.yaml` → valid, **0 errors**,
     4 accepted warnings (1× `info-license` — license pending; 3× `operation-4xx-response` on
     the probe/scrape endpoints, deliberate), exit 0.
   - Fixture completeness sweep: 10/10 error-class envelopes, 8/8 named workloads, 3/3
     capability descriptors, 3 SSE transcripts (success, with-usage, mid-stream error),
     benchmark manifest + raw events + result present; every `invalid/` fixture has its
     `.reason.txt` (ADR-0004).
4. **Release notes** — this entry.
5. **User review** — passed 2026-07-10 (Wave-1 exit review): release approved; license
   Apache-2.0; `$id` namespace `github.com/duy-tung` path. Post-review re-validation run
   green (lint 0 errors 0 warnings-accepted-remaining except probe-4xx; selftest 32/32 + 20/20).
6. **Tag** — `v0.1.0` created 2026-07-10. 7. I1 re-run: tracked per consumer as each wires
   the kit (infergate green at IG-T002 pin re-check). 8. Recorded in inference-lab pins.
