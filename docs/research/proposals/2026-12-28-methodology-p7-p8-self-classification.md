# Proposal: self-classify CTI as a published-quote benchmark and publish the data-input hierarchy on `/methodology`

| | |
|---|---|
| **Date** | 2026-12-28 |
| **Author** | index-architect (fourth run) |
| **Risk class** | docs (hard-limit page, no methodology number change) |
| **Target file(s)** | `apps/web/app/methodology/page.tsx` (rendered at `/methodology`); new companion doc `docs/methodology-input-data.md` |
| **Required reviewer(s)** | @CarlosGalindo2807 (hard-limit file; sole founding Index Committee member) |
| **Effective date if approved** | Date of merge (no methodology constant changes, so the 30-day public-notice window for numerical changes does not apply). The classification + hierarchy appear on `/methodology` on the merge date and are *descriptive* of inputs the index has consumed since v1.0 took effect on 2026-04-29. |
| **References** | IOSCO Principles for Financial Benchmarks (FR07/13) — Principle 7 (Data Sufficiency), Principle 8 (Hierarchy of Data Inputs). Regulation (EU) 2016/1011 (Benchmarks Regulation) — Article 3(1)(14) (definition of input data), Article 11 (Input data), Article 11(3)(d) (obligation to publish clear guidelines on types and priority of input data). Companion research: [`docs/research/notes/2026-05-12-listings-vs-transactions-iosco-p7.md`](../notes/2026-05-12-listings-vs-transactions-iosco-p7.md); gap matrix [`docs/research/gaps/iosco-principles.md`](../gaps/iosco-principles.md) rows P7 and P8. |

---

## Problem

Two of the four IOSCO-pillar P0 gaps on the live matrix — **P7 (Data Sufficiency)** and **P8 (Hierarchy of Data Inputs)** — are open on the same surface (the `/methodology` page) and are efficiently closed by the same edit. The 2026-05-12 research note did the heavy lifting; the next step is the proposal, i.e. this file.

Concretely:

1. **P7 (partial / structurally weak):** CTI v1.0's inputs are scraped firm executable list prices, not observed trades. On-demand GPU compute has no public consolidated transaction tape. A strict IOSCO P7 reviewer can press on this — *provided* we claim unqualified P7 compliance without disclosure. The companion note establishes that the regulated-benchmark floor under IOSCO FR07/13 and EU BMR Article 11 is not "you must have trades" but rather: (a) a genuine arms-length transactional market exists underneath, (b) transaction data is used where available and appropriate, (c) committed quotes are an acceptable fallback class under BMR Art 11(1)(c), (d) the hierarchy and the reasons for the fallback must be *published* under BMR Art 11(3)(d) and IOSCO P8. CTI meets (a), (c) and could meet (b) once `invoice_observations` ingest ships, but **does not today publish the hierarchy or the classification**. That's the hidden weakness.

2. **P8 (partial):** The ingestion hierarchy exists deterministically in code — scraped offer → Zod-validated → normalized (rule → alias → fuzzy → Claude ≥ 0.95 auto → Claude 0.70–0.95 admin queue) → outlier-flagged → eligibility- and quorum-gated → fed to filtered VWAP. Zero expert judgment on the published-number path. That is a *strong* P8 posture — stronger than most oil PRAs, which admit judgment at the assessment step — but it is **not stated anywhere a reviewer can cite**.

The gap-matrix revision log (2026-05-12) assigned both rows to this proposal: "P7 + P8 — Proposal for the `/methodology` 'published-quote benchmark' self-classification + data-input hierarchy subsection. Closes two quality-pillar gaps in one edit." This document is that proposal.

## Proposed change

Two file-level changes. Neither alters any methodology constant, number, outlier rule, quorum, or eligibility threshold. Both are descriptive overlays on inputs the index has consumed since v1.0.

### 1. `apps/web/app/methodology/page.tsx` — add two new sections between the existing "Quorum" subsection and the "Index Committee" section

**New section A: "Input data — classification and hierarchy"**, with the following structure. Exact draft copy below; the final wording can be tightened at review but the technical content is load-bearing.

> **Classification.** CTI is a *published-quote benchmark*. Its inputs are firm, executable on-demand list prices captured directly from provider endpoints — the price at which a buyer can rent a GPU-hour on the open on-demand market at the time of capture. These inputs are categorically closer to *committed quotes* under EU BMR Article 11(1)(c) than to indicative submissions in the LIBOR sense: a Vast.ai or RunPod listing is executable on click at the quoted price, at the quoted quantity, until the offer is withdrawn.
>
> **Why not transactions.** On-demand cloud compute has no public consolidated transaction tape. No exchange, no clearing venue, no post-trade reporting regime obliges providers to publish executed prices or quantities. The underlying cash market is genuine, arms-length, and competitive — GPU-hours transact continuously at Vast.ai, RunPod, Lambda and the hyperscalers — but the record of what transacted is bilateral, not public.
>
> **Hierarchy of data inputs.** The published number is derived from a deterministic cascade. Earlier stages are preferred over later ones; expert judgment does not enter the published-number path at any stage.
>
> 1. **Observed transactions (preferred, not yet available).** Anonymised invoice observations ingested per `(provider, gpu_model, customer_spend_band, contract_type)`. Reserved schema: `invoice_observations` (migration 011). **Today: empty.** When populated, these will be the top priority input per BMR Art 11(1)(c).
> 2. **Firm executable list prices (current primary input).** Scraped from provider price endpoints or marketplace APIs. Schema-validated via Zod; malformed offers are dropped, not coerced.
> 3. **Normalisation layer (deterministic, no expert judgment on published numbers).** Unknown model strings are resolved in order: rule → alias → fuzzy → Claude with confidence ≥ 0.95 auto-resolves (becomes a `normalization_rule` and back-fills); Claude with confidence 0.70–0.95 queues at `/admin/unmatched` for one-click human approval **before** entering the published number. Nothing below 0.70 is used.
> 4. **Outlier filter (MAD-3σ).** Offers that deviate from the per-GPU-model median by more than three median absolute deviations are flagged `is_outlier=true` and excluded from the eligible set. See the filter spec above.
> 5. **Eligibility floor.** Offers from providers with `reliability_score < 0.5` are excluded. Reliability has no manual override.
> 6. **Quorum.** If fewer than 5 eligible offers remain for a given index on day *t*, no value is published for that day. We never extrapolate, never carry forward, and never fall back to a different formula. An `index_value_skipped` event is recorded instead.
> 7. **Filtered VWAP.** Among surviving offers, the published value is the `num_gpus`-weighted mean price. This step and this step alone generates the published number.
>
> The full ordered rules live in `packages/shared/src/methodology.ts` and `apps/workers/src/functions/outlier-detector.ts`; they are open-source and the lock test (`methodology.test.ts`) prevents silent drift.

**New section B: "Benchmark classification and limitations"**, immediately after section A.

> *This section exists so that no reader has to infer our position from the data hierarchy above.*
>
> **What CTI is.** A published-quote benchmark of on-demand GPU-hour list prices, derived by a deterministic formula from firm executable offers across a documented universe of marketplace and cloud providers. Anchored in a genuine arms-length cash market for GPU-hours; the published number is computed with no expert judgment.
>
> **What CTI is not, today.** A transaction-anchored benchmark. Until invoice observations are ingested, every published value rests on firm quotes rather than observed trades. This is a known position relative to IOSCO FR07/13 Principle 7's "anchored by observable transactions" language, and is addressed on the following basis:
>
> - *Nature of the input.* Firm executable list prices are categorically distinct from indicative submissions; they are revealed, binding commitments by providers to transact at the quoted terms. Multiple IOSCO-compliant benchmarks are built on inputs of this class — e.g. oil PRA Market-on-Close assessments routinely weight firm bids and offers more heavily than prints on illiquid grades (IOSCO/IEA/IEF/OPEC, *Oil Price Reporting Agencies*, IOSCOPD364).
> - *Hierarchy obligation.* BMR Art 11(3)(d) requires the administrator to "draw up and publish clear guidelines regarding the types of input data, the priority of use of the different types of input data and the exercise of expert judgement." Section A above is that publication.
> - *Transaction anchor roadmap.* Migration 011 defines `invoice_observations` for the future ingestion of anonymised real-paid prices. When that layer is live, CTI will publish a periodic reconciliation of the list-price benchmark against observed effective prices by spend band. That report is governance — it does not change the locked formula.
>
> **Historical analogue.** Appraisal-based private-market indices (MSCI/IPD property, NCREIF Property) are IOSCO-compliant despite having no contemporaneous trade tape, because their estimation process is transparent, consistent, methodology-disciplined and reviewed. The "economic reality" test in BMR Art 11(1)(a) is not synonymous with "last traded price". For the on-demand compute segment, the executable list price a buyer actually faces at time of capture is the economic reality of that segment.
>
> **Exercise of expert judgment: none.** No stage of the published-number path admits expert judgment. Normalisation below confidence 0.95 is queued for human approval *before* the offer enters the published number, not as a judgment call on the number itself. The outlier filter is parameterless beyond the published thresholds. The quorum rule publishes nothing rather than guessing. This is a stricter posture than any PRA benchmark and is deliberate: it is what makes the methodology legally defensible as a settlement reference.

### 2. New file `docs/methodology-input-data.md`

A single-file deep reference that the `/methodology` page can link to in plain text ("The full rules live at …"). Content: the same hierarchy, expanded with per-stage pointers into the codebase (file paths and function names) so a licensee or auditor can walk from "step 3 above" to the exact lines of code that implement it. The companion research note is already the prose; this file is the file-paths-and-line-numbers audit map. Approximate layout:

- Section 1: Input data definition (re-states the classification).
- Section 2: Per-stage hierarchy, each with: name, file, function, schema, where the rule is enforced, where a rejection is logged, retention of the rejection.
- Section 3: Explicit statement of expert-judgment exclusion zones.
- Section 4: Cross-references — IOSCO P7 / P8, BMR Art 11(1)–(5), and the companion research note.
- Section 5: Reconciliation plan — once `invoice_observations` ingest ships, which docs/research/ artifact will publish the list-vs-observed reconciliation.

This file is a pure reference doc. It can be updated out-of-band from the `/methodology` page (file paths can drift; the page text should not).

### What this proposal does **not** change

- No change to `packages/shared/src/methodology.ts` (`PUBLISHED_METHODOLOGY` constant). The formula, outlier filter, quorum, eligibility floor, reliability floor, weight and window are unchanged.
- No change to `apps/workers/src/functions/index-calculator.ts` or `outlier-detector.ts`. The published number for any `index_values_daily` row is unchanged.
- No new row in `methodology_versions`; version stays `v1.0`. This is a *documentation of what v1.0 already does*, not a v1.1 bump.
- No change to `apps/workers/src/functions/methodology.test.ts`. The lock test continues to guard the constant verbatim.
- No change to CODEOWNERS; the hard-limit gate on `/methodology` remains.

## Why this is the right shape (vs. alternatives)

Three alternatives were weighed against the chosen design:

**Alternative A — embed the classification + hierarchy inside `PUBLISHED_METHODOLOGY` as structured fields, bump to v1.1.**

Rejected. The locked constant describes *the formula and its numerical parameters*. Expanding it to describe the input-data taxonomy would (a) expand the lock-test surface beyond the number-generating path, which weakens rather than strengthens the lock, (b) force a semver bump that any licensee contract tied to "v1.0" would have to re-review, (c) trigger the 30-day public-notice procedure for a change that does not alter any published value. BMR Art 11(3)(d) treats the *guidelines publication* obligation as separate from the methodology-change procedure; the proposal honors that separation.

**Alternative B — add the classification only (skip the hierarchy for a later proposal).**

Rejected. P7 and P8 are co-located on the same page and the P7 answer is only credible with the P8 hierarchy next to it. Splitting them doubles the review burden and leaves P8 open for another cycle. The 2026-05-12 research note's "same edit, same page" framing is right.

**Alternative C — publish the hierarchy as a standalone doc only, no `/methodology` edit.**

Rejected. A reviewer looking at `/methodology` must not have to follow a link to find the classification and hierarchy. BMR Art 11(3)(d) requires *publication*; a reference in a sub-doc that users might not find is not publication in the regulatory sense. The page text is load-bearing; the companion doc is supplementary.

**Chosen shape — page edit + companion reference doc.**

The page carries the regulatory publication (the classification, the hierarchy summary, the stated limitation). The companion doc carries the file paths and function names an auditor would need to walk the pipeline. This split keeps the page durable (file paths change; regulatory text does not) and keeps the auditable map complete and co-located in the repo.

## Empirical impact

Docs-class proposal — no numerical impact. The empirical signals that say "this doesn't change anything that shouldn't change" are:

| Check | Expected result | How to verify |
|---|---|---|
| No change to any published value | For every `index_values_daily` row written after merge, `methodology_version='v1.0'` and `vwap` is computed by the same code path as before. | `methodology.test.ts` continues to pass unchanged. No touch to `index-calculator.ts` or `outlier-detector.ts` in the diff. |
| `/methodology` page still renders the formula, outlier filter, quorum and eligibility floor exactly as today | No regression in the sections that already exist. | Visual diff in review; the new sections are inserted between "Quorum" and "Index Committee", not overlaid on existing content. |
| New sections are consistent with the live code | Each hierarchy step in section A can be pointed at a file:line that implements it. | `docs/methodology-input-data.md` section 2 carries those pointers; the PR CI runs `pnpm -r typecheck` so stale imports would fail. |
| Classification does not over-claim | The page states "we are a published-quote benchmark" and explicitly does **not** claim P7 compliance by itself; it claims a defensible position *relative to* P7. | Review reading of the two new sections; the Committee deliberation prompt below is the explicit acknowledgment. |
| Gap matrix is updated in the same PR | `docs/research/gaps/iosco-principles.md` rows P7 and P8 move from `partial` (with the P0 proposal flagged) to `partial — hierarchy published; invoice reconciliation pending` (P7) and `compliant` (P8). | Diff of the gap matrix in the same PR. |

No backtest is required (nothing moves). No sensitivity analysis is required (no parameter changes). The required artifact is the file-path audit map in `docs/methodology-input-data.md` — this *is* the empirical signal.

## Risks

**Immediate risks** (what could go wrong on merge):

- *None to published numbers.* No methodology constant changes; the lock test continues to pass.
- *Prose risk: over-claim or under-claim.* The classification "published-quote benchmark" and the explicit statement "not transaction-anchored today" are both load-bearing. If the review wording drifts toward either "we are IOSCO-compliant on P7" (over-claim) or "we admit no P7 position at all" (under-claim), the proposal defeats its own purpose. **Mitigation:** the draft copy above is explicit; the Committee deliberation prompt forces the reviewer to attest the wording. The gap-matrix revision log in the same PR records the exact status transition.
- *Page length risk.* The current `/methodology` page is tight. Two new sections of ~120–180 lines each will push it to ~600 lines of rendered content. Readable, but worth a second pass on heading hierarchy and section anchors so the TOC stays navigable. **Mitigation:** the two new sections sit as siblings of "Formula" and "Index Committee" in the current H2 hierarchy; no restructuring of existing headings.

**Second-order risks** (what could go wrong downstream):

- *Reduces auditor trust if the classification turns out to be wrong in substance.* If a careful BMR reviewer argues "firm executable listings are not committed quotes under Art 3(1)(14) BMR because the provider can withdraw them before execution," the self-classification is weaker than claimed. **Response:** this is a known tension — see the companion note §2. The classification *states* the position; it does not pretend the question is settled. The appropriate response to a reviewer challenge is to point at the published hierarchy, acknowledge the reviewer's framing, and — if agreed — rename the classification to "firm-listing benchmark" (semantic, not substantive). The locked formula is unaffected.
- *Breaks downstream licensee assumptions.* No existing licensee contracts reference "published-quote benchmark" classification. Adding the term adds a descriptor; it does not remove or redefine anything previously promised. **Mitigation:** none required; no downstream breakage to mitigate.
- *Narrows the legal defensibility of the v1.0 lock.* The opposite — the classification *widens* defensibility because it maps the inputs to a documented BMR input class (committed quotes) rather than leaving the input type implicit. The lock itself is unchanged.
- *Future `invoice_observations` ingest will require a methodology-class proposal to upgrade the hierarchy.* Correct, and explicitly flagged in section B of the page draft and the companion research note §4 Track B. That proposal is out of scope for this one.

**Prompt-injection risk.** The page is server-rendered Next.js pulling from `methodology_versions` (RLS-locked, service-role only write). The static text in the page component is authored directly by the Index Committee reviewer in the PR. No user-supplied content enters this surface.

## Migration / rollout plan

This is a docs/governance edit to a hard-limit file; the methodology-change migration steps (new `methodology_versions` row, 30-day public notice for numerical change, `index_values_daily.methodology_version` effect date) **do not apply** because no number changes. The rollout is:

1. **Review.** @CarlosGalindo2807 reviews this proposal file, the page diff, and the companion doc in the same PR.
2. **Merge.** On approval, the PR merges to `main`. Vercel's ISR refreshes `/methodology` within the next 300-second revalidate window.
3. **Gap matrix update.** Same PR: P7 row → status `partial — hierarchy published; invoice reconciliation pending`, priority stays P1 until Track B lands. P8 row → `compliant`, priority `—`.
4. **Decisions log update.** Same PR: add a `docs/decisions.md` entry under "Methodology-page classification + hierarchy (added 2026-12-28)" summarising what was published and why it did **not** require a v1.1 bump.
5. **Monitor.** `system_events` monitoring is unaffected; no new event types. Visual check of `/methodology` renders in the deployed site immediately after revalidate. No external alerting needed.

**Rollback.** If a reviewer finds the published wording defective within hours of merge, the rollback is a one-commit revert of the page change (no DB migrations to reverse, no cached `methodology_versions` rows). The companion doc can be left in place or reverted at reviewer discretion; it doesn't contradict anything if the page edit is reverted.

**What to monitor in `system_events` after merge.** Nothing specific to this change; the index calculator continues to write v1.0 rows as before. A regression would surface as a page-render error, not a data event.

## Committee deliberation prompt

A short paragraph the Index Committee (today: Carlos Galindo Dumitrescu, sole founding member) can paste into the decision record.

> "The Committee has reviewed the proposal to self-classify CTI as a published-quote benchmark on `/methodology` and to publish the data-input hierarchy that has been implicit in code since v1.0 took effect on 2026-04-29. We confirm: (a) no methodology constant changes under this proposal; the formula, outlier filter, quorum, eligibility floor, reliability floor, weight and window remain locked at v1.0; (b) the classification 'published-quote benchmark' is a documented descriptor of inputs the index has consumed since v1.0 and does not create any new numerical obligation; (c) the hierarchy as published reflects the actual ingestion cascade in `packages/shared/src/methodology.ts`, `apps/workers/src/functions/outlier-detector.ts`, and the normalization code path; (d) CTI does *not* claim unqualified IOSCO FR07/13 Principle 7 compliance today; it claims a defensible position relative to P7 with the invoice-observation reconciliation pending as Track B of the companion research note. The Committee further acknowledges that a future upgrade of the input hierarchy to admit transaction data as a weighted class above listings is a methodology-class change requiring its own proposal, 30-day public notice, and version bump — out of scope for this proposal. Voted: <yes/no>, Carlos Galindo Dumitrescu, on YYYY-MM-DD."

## Closing

After this proposal is approved (PR merged):

1. Update `docs/research/gaps/iosco-principles.md` rows P7 (→ `partial — hierarchy published; invoice reconciliation pending`) and P8 (→ `compliant`), in the same PR.
2. Update `docs/decisions.md` with a new "Methodology-page classification + hierarchy (added 2026-12-28)" entry recording the final published wording and the explicit "no v1.1 bump" rationale.
3. Link the merged PR in a one-line footer here.
4. Queue the follow-on work: Track B (invoice-observation ingest + reconciliation report) and Track C (provider-count-scaled quorum backtest) remain on the rolling priority queue, both at P1. Track B is now unblocked by this proposal — the reconciliation report has a stated home in the published hierarchy to point at.

**Merged PR:** _(filled in after merge)_
