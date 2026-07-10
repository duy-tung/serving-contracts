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

## Deviations
