# Releases — serving-contracts

Release notes live here, newest first. Each entry follows the release process in
`compatibility/compatibility-policy.md` §5: version + class, per-contract change list,
migration note (when applicable), deprecations, and — while in v0.x — the pre-1.0 rule
statement. Consumers pin releases by annotated git tag (`vMAJOR.MINOR.PATCH`, ADR-0001).

---

## v1.0.0 — the freeze (SC-T010): Contracts 1–3 shapes locked; consolidated v0.1.0→v1.0.0 migration

- **Status:** released 2026-07-12. Class **MAJOR** — the pre-1.0→1.0 freeze crossing defined by
  `compatibility/compatibility-policy.md` §8, prerequisite for milestone I6. Annotated tag
  `v1.0.0` cut on `main`. (KI-1, restated from v0.1.0/v0.2.0: the session git proxy drops tag
  pushes — `release/v1.0.0` branch pushed to `origin` as the pinnable remote ref; the annotated
  tag is authoritative in local history.)
- **Human-in-the-loop note:** a contract MAJOR release ordinarily requires user approval before
  tagging (policy §5 step 5). The user pre-authorized this specific freeze as an I6 prerequisite
  in the program plan (`00-serving-contracts-plan.md` §SC-T010, §12 DoD). This release is
  **recorded as review-queued-retroactively**: tagged now under that standing authorization, with
  the breaking-change audit and all decisions below laid out for the user to object to at the
  next review. Nothing here is hidden from that review.
- **Freeze statement (policy §8):** as of this tag, **the shapes of Contract 1 (API), Contract 2
  (metrics vocabulary, verified via I1 fixtures), and Contract 3 (benchmark data schemas) are
  frozen.** The pre-1.0 exception (a MINOR release may break with a migration note) **ends here**.
  From v1.0.0 onward, any break to Contracts 1–3 is a MAJOR release with a migration note,
  consumer pin bumps, and a green I1 re-run before any cross-repo scenario is re-claimed — no
  exceptions. Contracts 4–7 and the fleet schemas are **not** frozen by this release (see
  "Contracts 4–7 evolution policy" below).
- **What actually changed in this release (honesty check):** the diff from v0.2.0 is **two
  description-only clarifications** (below) — zero field additions/removals, zero `required`/
  `type`/`enum` changes, zero validation-outcome changes. In isolation each would be PATCH-class
  under policy §2. **v1.0.0 is classified MAJOR not because of new breaking content, but because
  crossing to 1.0.0 is itself the contractual event policy §8 defines** (the freeze + the end of
  the pre-1.0 exception). This is stated plainly so the classification isn't mistaken for a
  disguised breaking change in either direction.

### Breaking-change audit (SC-T010; mandatory user review)

Audited against everything accumulated through v0.2.0 and the consumer feedback logged during
I2/I3 and the pre-I5 program experience (inferbench's "Contracts observations" entries in its own
`docs/implementation-notes.md`, IB-T004/T005 2026-07-10/11). Five items were on the table; two
were folded into this freeze as zero-risk clarifications, three were deliberately deferred.

**Folded into v1.0.0 (both PATCH-class description edits; no shape or validation-outcome change):**

1. **`metrics/metrics.md` §4 "Client-side TTFT" wording was stale.** It still read "client
   completes writing the request body" (the pre-v0.2.0 `send_ts` basis), while
   `raw-event.schema.json` has normatively measured client-side TTFT and e2e latency from
   `scheduled_send_ts` since the v0.2.0 coordinated-omission fix. This is not a new rule — the
   measurement meaning already changed in v0.2.0 and was already migration-noted there; the prose
   simply hadn't caught up. Freezing Contract 2 with self-contradictory normative text would be
   worse than fixing the drift, so it is fixed now. **Fold-in rationale:** zero validation
   surface (metrics.md is prose, not a schema); synchronizes documentation with an
   already-shipped, already-migration-noted change; leaving it stale would freeze a known
   defect into the 1.0 baseline.
2. **`workload.schema.json`'s `cancellation.point.trigger` "elapsed-seconds" wording was
   ambiguous** ("seconds since send" — unclear whether the workload's scheduled send or the
   actual wire-write). Resolved by pointing at the **existing, unchanged** definition in
   `raw-event.schema.json`'s `cancellation_point.elapsed_seconds` ("seconds after `send_ts`"):
   the description now says explicitly that `elapsed-seconds` means since `send_ts`, matching
   raw-event's field as already written. **Fold-in rationale:** resolves a real ambiguity by
   citing the pre-existing, unchanged raw-event definition — introduces no new rule and changes
   no previously-recorded number's meaning.

**Deferred to a post-1.0 MINOR (all touch schema shape or introduce new validation surface, even
though each is additive/non-breaking in isolation — freeze discipline keeps this release to prose
fixes only):**

3. **Nullable `raw-event.send_ts`** (inferbench proposal, IB-T004 note 2026-07-10): today
   `send_ts` is required non-null, so a request whose body write never completes has no honest
   value to record; inferbench emits a documented fallback instead. A nullable `send_ts` (null
   exactly when the write never finished) states the truth directly and would be backward
   compatible (existing non-null values stay valid). **Deferred because:** it is new schema
   surface, not a fix to existing drift; it deserves its own MINOR with a dedicated positive
   fixture (null-send-ts case) and consumer coordination, not a slip-in at freeze time. No
   correctness defect is being frozen in by deferring it — the current fallback is documented,
   not fabricated.
4. **Nullable `benchmark-result.pooled_percentiles.tables`, with a required sibling reason**
   (inferbench proposal, IB-T005 note 2026-07-11): a 100%-shed or all-canceled-pre-first-token run
   is a valid run with no expressible latency table today (`ttft_seconds`/`e2e_duration_seconds`
   are required non-null with n≥1), which forced inferbench into a typed
   `ResultNotExpressibleError` with no result file at all. The proposed pattern mirrors the
   existing `knee_estimate`/`cost` null-with-validity-note convention and would be backward
   compatible. **Deferred because:** it is new conditional structure (not merely a wording fix)
   that needs its own negative fixture (null table without a reason must still fail) and positive
   fixture (a genuine zero-latency-data valid result) — real design work appropriate to a
   dedicated post-1.0 MINOR, not the freeze commit.
5. **Optional bootstrap-CI fields on `percentileTable`** (`p50_ci`/`p90_ci`/`p95_ci`/`p99_ci` +
   `ci_method`) (inferbench proposal, IB-T005 note 2026-07-11): inferbench computes bootstrap
   confidence intervals but has nowhere to put them in the result file today (`additionalProperties:
   false`); they currently live only in reports/logs. **Deferred because:** purely additive new
   capability with no urgency and no existing defect being perpetuated — an ordinary MINOR
   feature addition, exactly the kind of change the freeze is designed to route to routine
   post-1.0 stewardship instead of bundling into a stabilization release.

**Also audited and explicitly NOT changed (no action, not even deferred as a proposal):**

6. **inferbench's actual cancellation-point implementation deviates from the schema text it
   validates against.** IB-T004 recorded implementing `elapsed-seconds` cancellation triggers
   relative to the **scheduled** send time (their own CO-safety instinct), while
   `raw-event.schema.json`'s `cancellation_point.elapsed_seconds` has always read "seconds after
   `send_ts`" (the wire-write time) — item 2 above clarifies the workload wording to match that
   existing raw-event text, i.e. resolves the ambiguity in favor of `send_ts`, not
   `scheduled_send_ts`. This means **inferbench's own generator is not strictly conformant** to
   the clarified text as of this release (their cancellation timing is CO-safe but the
   `elapsed_seconds` field, if they report cancellation-point elapsed time under this
   interpretation, would be measuring from the wrong anchor by a typically-small margin — the
   `send_slip_seconds` observed in shipped fixtures is ≤0.1s). Recorded honestly, not swept under
   the freeze: this is exactly an R1-shaped contract-gap signal (a mismatch discovered at
   integration time), and it cuts the other way from most contract gaps — the consumer's
   behavior is arguably *more* correct than the contract text. **Decision:** leave the schema
   text as `send_ts`-based for v1.0.0 (item 2); do not ask inferbench to change now (freeze
   scope); flag a candidate post-1.0 MINOR to move `cancellation_point.elapsed_seconds` onto the
   `scheduled_send_ts` basis for full CO-safety consistency with TTFT/e2e — that would be a
   genuine clause-2 breaking redefinition requiring its own migration note, and is bundled with
   items 3–5 above as first-MINOR-after-freeze candidates.

### Contracts 4–7 + fleet schemas: post-1.0 evolution policy

Only Contracts 1–3 are frozen by v1.0.0 (policy §8 names them explicitly). Contracts 4
(backend capability), 5 (deployment), 6 (fault scenarios), 7 (capacity recommendation), and the
fleet schemas (hardware/model/SLO/cost profiles) **continue to evolve under ordinary SemVer** —
MINOR for additive changes, MAJOR (with migration note, full discipline, no pre-1.0 exception
applies to them either after this tag) for breaking ones. There is no freeze-imposed stability
requirement on these four areas beyond normal compatibility-policy discipline; they simply were
never in scope for the SC-T010 freeze (which names Contracts 1–3 only). One concrete open item
for future stewardship, surfaced by fleetlab's integration work and left unresolved by this
release (out of SC-T010 scope; recorded here for visibility, not acted on):

- **`hardware-profile.schema.json` has no path to represent a CPU-only host.** `gpu.model`,
  `gpu.count_per_node >= 1`, and `gpu.vram_gb` are structurally required, so fleetlab's real
  CPU-only measured host (the I3 llama.cpp/Qwen2.5-1.5B environment) cannot get a conformant
  hardware-profile fixture without fabricating a placeholder GPU entry, which fleetlab correctly
  refuses to do (see `fleetlab/docs/implementation-notes.md`, 2026-07-11). This blocks part of
  FL-T004's fitting work. Candidate fix: make the `gpu` block conditionally required (present only
  when `accelerator: gpu`), additive and non-breaking. Not addressed in this release — it is a
  Contract 7-input fleet schema, not one of the three frozen contracts, and deserves its own
  reviewed MINOR.

### Consolidated migration section — v0.1.0 → v1.0.0 (mandatory per policy §4/§8)

Per the compatibility policy, migration notes are mandatory for every MAJOR; this section
consolidates everything that changed shape or meaning across the whole v0.x line into one
migration narrative, carrying forward the v0.2.0 entry below rather than restating it twice.

1. **`raw-event.scheduled_send_ts` (introduced v0.2.0, carried forward — the only shape-breaking
   change in the v0.1.0→v1.0.0 line).** `raw-event` gained a REQUIRED `scheduled_send_ts` field;
   client-side TTFT and end-to-end latency are measured from it, not from `send_ts` (coordinated-
   omission safety). Full migration note: see the "v0.2.0" entry below, section "Migration note —
   raw-event `scheduled_send_ts`" — reproduced here by reference, not restated, per this section's
   consolidation goal. **Status as of v1.0.0:** this is now fully reflected everywhere in the
   bundle, including `metrics/metrics.md` §4 (fixed by item 1 of the audit above — previously
   metrics.md alone had not caught up). Any consumer still emitting or reading raw events under
   the pre-v0.2.0 (`send_ts`-only) shape remains broken against v1.0.0, exactly as it was against
   v0.2.0; there is no additional migration step beyond what v0.2.0 already required.
2. **No other shape or measurement-meaning changes exist between v0.1.0 and v1.0.0.** Contract 1
   (`openapi/inference-api.yaml`, `examples/api/**`) is **byte-identical** since v0.1.0 (verified:
   `git diff 40e2127 <current> -- openapi/ examples/api/` — infergate independently confirmed this
   at IG-T016 for its own re-pin). Contract 2's machine-checkable surface (none — metrics.md is
   prose, not a schema) had zero schema changes; its only edit across the whole line is the
   wording fix in item 1 of the audit above (clarification, not a redefinition). Contract 3's
   other three schemas (`workload`, `benchmark-run`, `benchmark-result`) are unchanged in shape
   since v0.1.0 except the wording clarification in item 2 of the audit above.
3. **Mechanical upgrade steps for any consumer still on v0.1.0 or earlier:** apply the v0.2.0
   raw-event migration (regenerate raw-event artifacts with `scheduled_send_ts`; re-run
   `kit/contracts-validate.py check`), then re-pin to `v1.0.0` — no additional schema-shape work is
   required beyond that. All four consumers in this program were already re-pinned to v0.2.0
   before this release (see the I1 re-run below), so this step is retrospective documentation for
   any future/hypothetical lagging consumer, not a pending task in this program.

### Per-contract change list (this release only, v0.2.0 → v1.0.0)

| Contract | Files changed | Notes |
|---|---|---|
| 1 — Inference API | none | byte-identical since v0.1.0; freeze applies with zero delta |
| 2 — Metrics + trace vocabulary | `metrics/metrics.md` (wording) | client-side TTFT/e2e start-point wording corrected to match the already-normative `scheduled_send_ts` basis (audit item 1); no measurement-meaning change (the meaning changed in v0.2.0, already migration-noted then) |
| 3 — Benchmark data | `schemas/workload.schema.json` (wording) | `cancellation.point.trigger` "elapsed-seconds" description disambiguated to explicitly state the `send_ts` basis, matching raw-event's existing unchanged text (audit item 2); no schema-shape change |
| 4–7 + fleet schemas | none | not in scope for this freeze; see evolution policy above |
| Kit | none | zero code or fixture changes; `selftest` unaffected (52/52 positives, 29/29 negatives, unchanged counts) |

### I1 re-run on the frozen bundle (SC-T010 stop condition; run 2026-07-12)

Re-ran the full consumer compatibility check against this release's bundle (working tree at the
freeze commit) for all four consumers, using real emitted/consumed artifacts wherever available
rather than only the kit's own fixtures:

- **serving-contracts kit selftest:** `python3 kit/contracts-validate.py selftest` →
  **12 schemas meta-validated, positives 52/52 passed, negatives 29/29 failed-as-required,
  GREEN, exit 0** (unchanged from the v0.2.0 baseline — confirms the freeze-time edits are
  validation-neutral).
- **infergate — GREEN.** Currently pinned `serving-contracts@484b449` (tag `v0.2.0`,
  `docs/integration.md`). Re-validated its emitted artifacts against this release's bundle:
  `deploy/infergate.deployment-contract.json` + `deploy/mock-backend.deployment-contract.json`
  → 2/2 PASS against `deployment-contract`; `internal/backend/llamacpp/llamacpp.backend-capability.json`
  + `internal/mockengine/mock.backend-capability.json` → 2/2 PASS against `backend-capability`.
  Its vendored conformance/telemetry fixture copies are untouched by this release (Contract 1 and
  the metrics *schema* surface are unchanged; the metrics.md wording fix has no vendored-fixture
  equivalent since infergate vendors metrics.md as reference text, not a validated schema).
- **inferbench — GREEN.** Currently pinned `serving-contracts@484b449` (tag `v0.2.0`,
  `docs/implementation-notes.md` IB-T010). Re-validated its most recent emitted-artifact set
  (`docs/evidence/ib-t010/`) against this release's bundle: 29/29 `benchmark-run` manifests,
  29/29 `raw-event` JSONL files, 6/6 `workload` files, 3/3 `slo` files, 9/9 `benchmark-result`
  files — all PASS. (inferbench is the consumer whose feedback drove the breaking-change audit;
  none of its emitted artifacts required any change to validate against v1.0.0 — as expected,
  since this release added zero new required fields.)
- **fleetlab — GREEN.** Currently pinned `serving-contracts` tag `v0.2.0` @ `484b449`
  (vendored read-only under `vendor/serving-contracts-v0.2.0/`, `docs/tasks.md` FL-T002).
  Re-validated its emitted recommendation and a consumed SLO fixture against this release's
  bundle: `examples/recommendations/e2-admission-sane-v1-5x-scaleout.capacity-recommendation.json`
  → 1/1 PASS against `capacity-recommendation`; `tests/golden/fixtures/real/slo/
  scenario-b-llamacpp-cpu-shakedown.slo.json` → 1/1 PASS against `slo`.
- **inferops — GREEN.** Pinned `serving-contracts@v0.2.0` (bootstrap note,
  `docs/implementation-notes.md`). Re-validated real smoke-test artifacts captured from a **live
  running gateway** (`scripts/evidence/smoke-20260711T232118Z/`, IO-T00x smoke script) against
  this release's bundle: `chat-completion-response.json` → 1/1 PASS against
  `api.chat-completion-response`; `models-response.json` → 1/1 PASS against `api.models-response`;
  `error-bad-auth.json`/`error-missing-auth.json`/`error-invalid-request.json` → 3/3 PASS against
  `api.error-response`; `chat-completion-stream.sse` → 1/1 PASS against `api.stream-event`.
- **Overall: I1 GREEN across all four consumers on the frozen v1.0.0 bundle.** No consumer
  needed any change to stay green — expected, since this release's only content changes are two
  description-only clarifications. All four consumers' pins currently point at `v0.2.0`
  (`484b449`); their own CI/pin-bump work to move the recorded pin string to `v1.0.0` is each
  repo's own follow-up (this session made no edits outside `serving-contracts`, per program rule
  "never push to any other repository").

### Deprecations introduced

None.

### Pre-1.0 rule — retired as of this release

The pre-1.0 rule (policy §8: "during v0.x, MINOR may break with a migration note") **no longer
applies** as of `v1.0.0`. From this tag forward, full SemVer discipline governs Contracts 1–3:
any breaking change is MAJOR, with a mandatory migration note, consumer pin bumps in every
consumer, and a green I1 re-run before any cross-repo scenario is re-claimed — the same
discipline the policy already required for MAJOR releases, now with no exception carved out.

### Release-checklist results (policy §5, run 2026-07-12)

1. **Classify** — MAJOR (the v1.0.0 freeze crossing per policy §8; see the honesty note above —
   zero new breaking content, classification is the crossing itself). Logged in
   `docs/implementation-notes.md`.
2. **Re-verify volatile pins** — no volatile fact touched by this release (metrics.md's OTel
   semconv pin and engine metric-name mappings are untouched; the two edits are cancellation/TTFT
   wording only). Nothing to re-date.
3. **Validate** — `python3 kit/contracts-validate.py selftest` → 12 schemas meta-validated,
   positives 52/52, negatives 29/29 failed-as-required, GREEN, exit 0;
   `python3 -m openapi_spec_validator openapi/inference-api.yaml` → OK, exit 0;
   `npx -y @redocly/cli@latest lint openapi/inference-api.yaml` → valid, 0 errors, 3 accepted
   warnings (`operation-4xx-response` ×3 on `/healthz`/`/readyz`/`/metrics`, same deliberate
   exceptions recorded since SC-T002), exit 0.
4. **Release notes** — this entry.
5. **User review** — **review-queued-retroactively** under the program's standing
   pre-authorization for this specific freeze (see the human-in-the-loop note above); not
   blocking the tag per that authorization, but recorded explicitly so the user can object at the
   next review.
6. **Tag + artifact** — annotated tag `v1.0.0` created on `main` at the freeze commit;
   `release/v1.0.0` branch pushed as the pinnable remote ref (KI-1).
7. **Re-run I1** — see "I1 re-run on the frozen bundle" above: GREEN across all four consumers.
8. **Record** — this entry + `docs/implementation-notes.md`; the inference-lab pins-file update
   (recording the `v1.0.0` tag) is inference-lab's own follow-up, not made in this session (never
   edit another repo from here).

---

## v0.2.0 — deployment, fault-scenario, and fleet contracts (SC-T006/SC-T007) + raw-event coordinated-omission fix

- **Status:** released 2026-07-11 — user review passed (I2/Wave-2 review batch), annotated
  tag `v0.2.0` cut. Consumers pin this tag. (Remote note: the session git proxy drops tag
  pushes — `release/v0.2.0` branch is the pinnable remote ref until direct hosting; the
  annotated tag is authoritative in history.)
- **Class: MINOR — additive + ONE breaking change to `raw-event`, with explicit migration
  note (pre-1.0 rule, policy §8).** Seven new schemas and four new fixture areas are strictly
  additive. One pre-existing schema changed breakingly: `schemas/raw-event.schema.json` gains
  the REQUIRED field `scheduled_send_ts` (coordinated-omission fix from the program's
  CO-safety review of the inferbench generator — see migration note below). Everything else
  valid against v0.1.0 remains valid against v0.2.0. The pre-1.0 rule is exercised honestly:
  this is documented as breaking, never disguised as additive.

### Per-contract change list (all new surface)

| Contract | Files added | Notes |
|---|---|---|
| 3 — Benchmark data (**breaking**) | `schemas/raw-event.schema.json` (amended), `examples/benchmark/raw-events.jsonl` (updated), `examples/benchmark/invalid/raw-event-missing-scheduled-send.jsonl` (new negative) | **Breaking:** new REQUIRED field `scheduled_send_ts` (schedule-plan send time) + normative measurement rule: client-side TTFT and end-to-end latency are measured from `scheduled_send_ts`, not `send_ts`, so dispatch/connect/write queueing under saturation is never excluded (coordinated-omission safety); `send_ts` stays as the actual wire-write time for diagnostics. Additive alongside it: OPTIONAL `send_slip_seconds` (>= 0) = `send_ts` − `scheduled_send_ts`, recorded for observability. |
| 5 — Deployment | `schemas/deployment-contract.schema.json`, `examples/deployment/**` (infergate + vllm-backend descriptors; 2 negatives) | image pinned by digest; API+metrics ports; env/config mounts; startup/readiness/liveness with **warm-up-aware readiness** (required `warm_up` gate: readiness false during model load/warm-up); model mount (null only for model-less components); resources incl. GPU count (0 for the GPU-free gateway); graceful termination with required preStop drain hook and the **termination-grace > max-stream-duration rule** encoded as a required const-true attestation (JSON Schema cannot compare sibling numerics; numeric comparison is a documented SHOULD for richer validators); secret expectations (names/purposes only — values not expressible). |
| 6 — Fault scenarios | `schemas/fault-scenario.schema.json`, `examples/faults/**` (12 scenarios fs-01…fs-12; 2 negatives) | each scenario: ID, injection, expected gateway semantics, expected client-visible behavior, **metrics that must move** (source-qualified: gateway/client = Contract 2 vocabulary, engine = capability name-mapping canonical keys, platform), optional must-NOT-move list, abort condition. All 12 catalog items encoded exactly once (`contract_item` 1–12). |
| 7 — Capacity recommendation | `schemas/capacity-recommendation.schema.json`, `examples/capacity/**` (Scenario E fixture; 1 negative) | required input references (benchmark-result IDs, workload version, SLO, cost profile, hardware profiles); recommended topology (replica counts per hardware type + engine config in benchmark-run flag vocabulary); predicted goodput/latency/cost with **structurally required uncertainty** (interval + method); autoscaling signal + thresholds; required assumptions + sensitivity notes; optional `re_measurement` block closing the I6 loop. |
| Fleet schemas | `schemas/{hardware-profile,model-profile,slo,cost-profile}.schema.json`, `examples/fleet/**` (5 profiles; 3 negatives incl. the provenance-missing one) | **provenance mandatory and structural**: every quantitative value is a `{value, provenance}` object (basis measured/source-reported/assumed + date; source required unless assumed) — bare numbers and fabricated defaults are not schema-valid. SLO schema expresses the program's source-verified gateway targets and enforces that **model-serving SLOs are measurement-derived only** (scope conditional). |
| Kit | `kit/validation-map.json` (comment + one fixture rule) | the fixture rules pre-seeded at SC-T008 activated **unchanged** for the new areas; comment updated (rules no longer described as inert; fleet filename-ordering note added); one rule added for the new `benchmark/invalid/raw-event-*.jsonl` negative. No kit code change — schema auto-discovery worked as designed. |

### Scenario E (benchmark → recommendation → topology change → re-measurement)

Expressible end-to-end in shipped fixtures: `examples/benchmark/result.json`
(`res-2026-07-10-chatshort-vllm-a10g-001`, referencing `slo-chat-interactive@0.1.0` and
`cost-g5-xlarge-ondemand@0.1.0`) → `examples/capacity/recommendation-chat-short-scaleout.json`
(references that result ID, workload `chat-short@0.1.0`, those SLO/cost profiles, and
`hardware-a10g-g5-xlarge@0.1.0`; recommends 1→3 replicas with the measured engine config) →
deployment shape per `examples/deployment/vllm-backend.json` → `re_measurement` plan with the
replica count as the single declared comparability variable and goodput/TTFT/shed-rate success
criteria.

### Migration note — raw-event `scheduled_send_ts` (mandatory; pre-1.0 breaking MINOR)

- **What changed and why.** `raw-event` gains a REQUIRED `scheduled_send_ts` (same timestamp
  format as `send_ts`): the schedule-plan send time from the workload's arrival process. The
  program's CO-safety review of the inferbench generator found that latency was measured from
  the actual wire-write (`send_ts`) instead of the scheduled send, which hides connect/dispatch
  queueing under saturation (classic coordinated omission — exactly when latency matters most,
  the delayed sends made results look better). The normative rule now in the schema: client-side
  TTFT and end-to-end latency are measured from `scheduled_send_ts`; `send_ts` remains recorded
  for diagnostic comparison, and optional `send_slip_seconds` (= `send_ts` − `scheduled_send_ts`)
  captures the slip for observability.
- **Who is affected.** Only inferbench and its emitted artifacts. The sole existing raw-event
  corpus is IB-T002's evidence artifacts, which will be regenerated; no published benchmark
  results are invalidated (none exist outside fixtures). fleetlab consumes results, not raw
  events, and is untouched; infergate/inferops do not touch this schema.
- **What to do (mechanical).** In the generator: (1) record the schedule-plan send time per
  request and emit it as `scheduled_send_ts`; (2) re-base client-side TTFT and end-to-end
  measurements on it (`send_ts` stays as the wire-write timestamp); (3) optionally emit
  `send_slip_seconds`; (4) regenerate any raw-event artifacts kept as evidence and re-run
  `kit/contracts-validate.py check` — v0.1.0-shaped events now fail validation (by design;
  see the new negative fixture).
- **Measurement-meaning consequence (stated per policy §3).** TTFT/e2e values recorded under
  v0.1.0 semantics are NOT comparable to values recorded under v0.2.0 semantics; any
  cross-version comparison must re-measure, not re-label.

### Release-checklist results (policy §5, run 2026-07-10, steps 1–4; tag blocked on step 5)

1. **Classify** — MINOR under the pre-1.0 rule: additive (new schemas + fixtures) plus one
   breaking change to `raw-event` carried with the mandatory migration note above (policy §8:
   v0.x MINOR may break WITH an explicit migration note; this is the first exercised breaking
   change, within the ≤1-per-wave ceiling). Classification logged in
   `docs/implementation-notes.md`.
2. **Re-verify volatile pins** — session offline; new volatile facts (A10G/g5.xlarge specs,
   g5.xlarge on-demand price, Llama-3.1-8B sizes, vLLM image/version in examples) are dated
   2026-07-10 with "as of 2026-07 — re-verify at use time" flags in the fixtures themselves;
   the spot rate is explicitly `basis: assumed`. No v0.1.0 pin touched.
3. **Validate** — `python3 kit/contracts-validate.py selftest` → **12 schemas meta-validated
   (2020-12), positives 52/52 passed, negatives 29/29 failed-as-required, GREEN, exit 0**
   (v0.1.0 baseline re-confirmed this session: 5 schemas, 32/32, 20/20). Coverage sweep:
   12/12 fault scenarios (`contract_item` 1–12 each exactly once), 2 deployment descriptors,
   5 fleet profiles, 1 capacity recommendation; every new `invalid/` fixture fails on its
   intended rule and carries its `.reason.txt` (ADR-0004). OpenAPI untouched (no re-lint
   needed; spec byte-identical to v0.1.0).
4. **Release notes** — this entry.
5. **User review** — **pending**; steps 6–8 (tag + artifact, I1 re-run, recording) deferred
   until after it.

### Deprecations introduced

None.

### Pre-1.0 rule (normative while in v0.x)

Restated per policy §5: during `v0.x`, a MINOR release MAY contain breaking changes only with
an explicit migration note. **This release contains exactly one** (raw-event
`scheduled_send_ts`, migration note above) — documented honestly, not disguised as additive.
Ceiling check: first breaking change of the wave (limit: no more than one per program wave
after v0.2 — risk R8 trigger). PATCH must never break, at any version.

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
