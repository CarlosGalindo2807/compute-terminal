# Proposal: Self-classify CTI as a "published-quote benchmark" and publish the data-input hierarchy on /methodology

| | |
|---|---|
| **Date** | 2026-12-17 |
| **Author** | index-architect (fifth run — scheduled routine `index-architect-mon-thu`) |
| **Risk class** | docs (touches a hard-limit *surface*; **does not change any published number, constant, formula, parameter, or data path**) |
| **Target file(s)** | `apps/web/app/methodology/page.tsx` (hard-limit per CODEOWNERS) |
| **Required reviewer(s)** | @CarlosGalindo2807 (sole Index Committee member, charter v1.0) |
| **Effective date if approved** | 2027-01-17 (30 days after merge — aligned with the Committee's standing public-notice cadence, even though no number changes; see §6) |
| **References** | IOSCO FR07/13 Principle 7 (Data Sufficiency), Principle 8 (Hierarchy of Data Inputs), Principle 12 (Changes to the methodology); Regulation (EU) 2016/1011 ("BMR") Article 11(1)(a), 11(1)(c), 11(3)(d), and Annex I; comparable administrator practice — Baltic Exchange panellist-assessment model, oil PRA Market-on-Close, LBMA/IBA Gold Price auction fix |

---

## Problem

Gap-matrix rows **P7** and **P8** (see [`docs/research/gaps/iosco-principles.md`](../gaps/iosco-principles.md))
are the two highest-leverage quality-pillar gaps against the IOSCO Principles. Both
are addressable in a single edit to the same page, and the underlying research
already exists:

- **P7 (Data sufficiency) — status: `partial / structurally weak`.** CTI's inputs
  are scraped *listings* (firm, executable list prices published by providers),
  not observed trades. A strict reading of IOSCO P7 and BMR Article 11(1)(c)
  requires a benchmark to be "anchored by observable transactions entered into
  at arm's length." The 2026-05-12 research note
  ([`notes/2026-05-12-listings-vs-transactions-iosco-p7.md`](../notes/2026-05-12-listings-vs-transactions-iosco-p7.md))
  concluded the position is *defensible and improvable*, not fatal — but only if
  we self-classify precisely rather than overclaim. Today the page says neither.

- **P8 (Hierarchy of data inputs) — status: `partial`.** BMR Article 11(3)(d)
  requires the administrator to "draw up and publish clear guidelines regarding
  the types of input data, the priority of use of the different types of input
  data and the exercise of expert judgement." CTI *has* such a hierarchy in code
  (rule → alias → fuzzy → Claude ≥ 0.95 auto → Claude 0.70–0.95 admin queue →
  outlier check → eligibility check → VWAP), but it is nowhere published, so a
  serious reviewer cannot audit compliance with 11(3)(d) from the public page.

The gap matrix's rolling P0 queue explicitly groups these as **one page edit, one
proposal** (queue item 4; both action rows bundled into this proposal per the
2026-05-12 revision log).

A secondary benefit: this proposal usefully serves as the **dry-run of the P12
change-control procedure** (gap-matrix P1 queue item 10). The 30-day public-notice
procedure in `/methodology` Steps 1–4 has never been run end-to-end. Running it
first on a *non-material* page clarification — where the published number does
not move by a single basis point — de-risks the first real methodology change the
Committee ever has to process. This is the same pattern MSCI uses: non-material
clarifications ship through the same consultation+notice machinery as material
changes, but at the discretion of the Equity Index Committee as to notice length
(see [MSCI Index Policies, Feb 2019](https://www.msci.com/eqb/methodology/meth_docs/MSCI_Index_Policies_Feb_2019.pdf)
— materiality triggers the formal consultation route).

## Proposed change

Exactly two new sections are inserted into `apps/web/app/methodology/page.tsx`, immediately **after** the existing "Quorum" subsection (line 134 in the current file) and **before** the existing "Index Committee" section (line 137). **No existing text is modified or removed.** No constant in `packages/shared/src/methodology.ts` is touched, no formula changes, no DB migration is introduced, and the `methodology.test.ts` lock test continues to pass unchanged (the test asserts `PUBLISHED_METHODOLOGY` field equality — the fields are untouched).

### Proposed insertion 1 — "Benchmark classification"

Rendered on `/methodology` as a `<section>` of the same visual weight as the other subsections under "Formula". Proposed body text (paraphrased for prose; final React tsx structure follows the existing `AgentCard`/`<section>` patterns on the page):

> **Benchmark classification — published-quote benchmark.**
>
> CTI is a **published-quote benchmark**. Its inputs are firm, executable
> on-demand list prices captured mechanically from provider pricing endpoints;
> they are *not* observed transactions. On-demand cloud compute has no public
> consolidated trade tape, so no such transactions are publicly available for
> ingestion today.
>
> This places CTI's input class in the terms of Regulation (EU) 2016/1011
> ("BMR") Article 11 and its Annex I. The inputs are closer in substance to
> BMR "committed quotes" than to indicative quotes or expert-judgement
> submissions: a provider's published price is executable on click at the
> quoted price, by any customer, for the quoted configuration. This is the
> same input class used by several IOSCO-compliant benchmarks whose
> underlying markets lack a public tape — most notably the Baltic Exchange
> freight indices (panellist assessments underpinning cleared Forward
> Freight Agreements) and the Market-on-Close window used by oil Price
> Reporting Agencies for Dated Brent and WTI differentials.
>
> The benchmark is **anchored in a genuine arms-length cash market**: on-demand
> GPU rental is a large, continuously-traded, competitive market, and the
> interest CTI measures — the prevailing on-demand $/GPU-hour for a given
> GPU model — is unambiguously real. The published number is computed with
> **no expert judgement** on the ingestion, outlier, eligibility, or
> aggregation paths.
>
> This classification is a deliberate design position. A listed-price
> classification published alongside the formula is the shape IOSCO P7 and
> BMR Article 11 contemplate for markets where the administrator cannot yet
> ingest transaction data; the alternative of a silent omission would be
> weaker, not stronger, for a serious reviewer.

### Proposed insertion 2 — "Hierarchy of data inputs"

Rendered as a second new `<section>` immediately below "Benchmark classification". Lists each ingestion stage the published number flows through, naming the deterministic rule or test applied at each stage. Proposed body text:

> **Hierarchy of data inputs.**
>
> Following BMR Article 11(3)(d), the administrator publishes the types of
> input data, their priority of use, and the (currently nil) use of expert
> judgement. The hierarchy below is both the current operating state and the
> order of precedence to apply if a higher-tier source becomes available.
>
> 1. **Transaction data (preferred; not currently ingested).** Observed
>    arms-length paid prices for GPU-hour rentals. A dedicated table
>    (`invoice_observations`, migration 011) exists for anonymised invoice
>    ingestion; the ingest pipeline is not yet built, so no CTI determination
>    uses transaction data today. When this path is live, transaction data
>    will take precedence over the quote inputs described below, consistent
>    with BMR Article 11(1)(c) and Annex I. Any such precedence change will
>    itself be a methodology change processed under the Index Committee's
>    30-day public-notice procedure.
> 2. **Firm executable list prices (current primary input).** For each
>    provider in the universe, a scraper captures the provider's published
>    price for each (`gpu_model`, configuration) pair, together with the
>    offered `num_gpus`. Capture is fully mechanical; providers do not
>    "submit" to CTI.
> 3. **Schema validation.** Every scraped row is validated against a Zod
>    schema that enforces types, bounds, and required fields. Non-conforming
>    rows are dropped and emit a `scraper_parse_failed` event — they are
>    never silently coerced.
> 4. **Normalisation.** Free-form provider strings are resolved to the
>    canonical catalog in the order (a) exact rule match, (b) alias match,
>    (c) fuzzy match with confidence ≥ 0.95, (d) model-assisted match with
>    confidence ≥ 0.95 (auto-applied) or 0.70–0.95 (queued for human
>    approval before any use). Confidence < 0.70 rows remain unmatched and
>    do not contribute to the published number.
> 5. **Outlier filter.** Per `gpu_model` and per 1-hour window, prices
>    farther than 3 × MAD from the local median are flagged
>    (`price_snapshots.is_outlier = true`) and excluded from the published
>    VWAP. Flags are stored per snapshot and are auditable.
> 6. **Provider eligibility.** A provider must have
>    `reliability_score ≥ 0.5`. Reliability is computed mechanically from
>    observed scrape success rate and outlier ratio; there is no manual
>    override.
> 7. **Quorum.** For a given index and date, the published value is only
>    computed if at least `minObservations = 5` eligible snapshots remain
>    after steps 3–6. Below quorum, no value is published for that
>    determination — CTI never extrapolates, never carries forward, never
>    falls back to an alternative formula.
> 8. **Aggregation.** Volume-weighted mean on `num_gpus` across the eligible
>    set over the 24-hour window ending at the determination time. Deterministic;
>    identical inputs produce identical outputs.
>
> **Expert judgement — none applied.** No stage above admits human discretion
> into the published-number path. All human intervention sits on
> *out-of-band* supply paths (approving a new provider for the universe,
> approving a 0.70–0.95 normalisation match) which are themselves
> deterministic once approved. Any future admission of expert judgement into
> the published-number path would be a material methodology change requiring
> Committee approval under the 30-day public-notice procedure.

### Supporting supplementary edit (no hard-limit file)

Append to the existing CTI-side documentation set:

- Update `docs/research/gaps/iosco-principles.md`: on merge, mark rows **P7**
  and **P8** as `compliant (self-classified)` with a pointer to the merged
  PR and the effective date of the clarified page.
- Update `docs/decisions.md`: add a new entry
  "Self-classification of CTI as a published-quote benchmark (added
  2026-12-17 — effective 2027-01-17)" describing the resolution and
  pointing at this proposal.

Both of these are *follow-up edits made after merge*, not part of this proposal's PR.

## Why this is the right shape (vs. alternatives)

Four alternatives were weighed before landing on the above:

1. **Silence (status quo).** Leave `/methodology` unchanged; continue to not
   claim P7 or P8 compliance. Cost: the two highest-leverage quality-pillar
   gaps persist. The first external reviewer (auditor, licensee, exchange)
   who reads the page will surface this exposure for us, on their timeline,
   not ours. **Rejected** — hiding a known weakness is weaker than owning it.

2. **Claim unqualified P7 compliance.** Add a one-line "CTI complies with
   IOSCO P7" assertion. Cost: factually wrong under the strict reading
   (inputs are listings, not transactions) and discredits every other
   compliance claim on the page. **Rejected** — overclaiming is the one
   failure mode the index-licensability thesis cannot survive.

3. **Reclassify by ingesting proxy-transactions now (e.g. Vast.ai
   `time_remaining` as a volume signal).** Cost: couples the fix to new
   data-pipeline work of uncertain complexity; the proxy signal is weak
   evidence of a transaction; the published formula would still need a
   Committee-reviewed change to admit the new input class. **Deferred to
   Track B of the research note** — this is a research + infra workstream,
   not blocked on this proposal.

4. **This proposal — self-classify precisely + publish the hierarchy.**
   Benefits: (a) closes P7 and P8 in one page edit, (b) states the design
   position before anyone presses on it, (c) satisfies BMR Article 11(3)(d)
   verbatim, (d) uses the *existing* 30-day change-control procedure as its
   own first-run test, (e) touches zero numeric constants and leaves the
   lock test untouched, (f) matches the pattern used by Baltic Exchange,
   LBMA, and MSCI/IPD for markets without a public tape. **Chosen.**

## Empirical impact

This is a docs change to a hard-limit surface. The **published numeric value
for every determination is unchanged by this proposal**, by construction:

- `PUBLISHED_METHODOLOGY` in `packages/shared/src/methodology.ts` is not
  modified. All fields (`formulaId: 'filtered_vwap'`, `windowHours: 24`,
  `minObservations: 5`, `outlierFilter: 'mad_3_sigma'`, `weight: 'num_gpus'`,
  `reliabilityFloor: 0.5`, `version: 'v1.0'`) are untouched.
- `apps/workers/src/functions/index-calculator.ts` is not modified.
- `apps/workers/src/functions/outlier-detector.ts` is not modified.
- `apps/workers/src/functions/methodology.test.ts` (the lock test) is not
  modified and continues to pass.
- No new migration is introduced; no DB schema changes; no change to
  `index_values_daily`, `methodology_versions`, or `methodology_changes`.

The empirical signal "this works" for a docs change is therefore: **(i) lock
test green, (ii) typecheck green across all workspaces, (iii) `/methodology`
renders with the two new sections and all pre-existing content unchanged,
(iv) the day-of-merge row in `index_values_daily` has the same `vwap`,
`methodology_used = 'filtered_vwap'`, and `methodology_version = 'v1.0'`
as it would have had with no PR.**

The empirical signal "this doesn't change anything that shouldn't change" is
**the lock test itself**, which is why disabling or modifying it is
explicitly forbidden by the charter — it exists to catch exactly this class
of drift.

A one-time pre-merge diff of the HTML rendered by `/methodology` against the
last-shipped version, saved into `docs/research/notes/2026-12-17-methodology-page-diff.html`
or similar, is proposed as a CI artifact for this and all future
`/methodology`-editing PRs. **Out of scope for this proposal** (separate
infra PR) but called out so it does not get lost.

## Risks

**Immediate risks.**

- *Lock test regression.* Mitigated by not touching `methodology.ts` or the
  test file. The CODEOWNERS gate on both files is a secondary belt.
- *TSX syntax error on `page.tsx`.* Pre-merge `pnpm -r typecheck` + CI
  catches this. The edit is pure JSX string-literal additions; no new
  imports, no new data loads, no new React hooks.
- *Visual regression on `/methodology`.* The new sections use existing
  class patterns already on the page (`display`, `mono`, `border`,
  `rounded`, `bg-bg-surface`, `text-ink-secondary`); no new design tokens
  are introduced.

**Second-order risks.**

- *The self-classification could be read as weakening the benchmark's
  position.* The research note anticipated this and concluded the opposite:
  owning the limitation (Baltic/LBMA pattern) strengthens defensibility
  with serious external reviewers because the alternative — silence — is
  read as not having considered the question.
- *A future transaction-data ingest changes the hierarchy.* The proposed
  text explicitly says this will itself be a methodology change processed
  under the 30-day procedure, which both preserves the lock-in property and
  pre-sells the change to readers today.
- *A licensee may ask "under which BMR Annex I rank is CTI's primary
  input?".* The proposed text gives them the answer: committed quotes,
  ranked above indicative quotes and expert judgement, below transaction
  data — consistent with Annex I as summarised in ESMA's Interactive Single
  Rulebook.
- *Setting a 30-day notice precedent for docs-only changes could ossify
  future minor edits.* Mitigated by §6 below, which positions this run as
  the dry-run that *defines* materiality for subsequent changes.

## Migration / rollout plan

This is treated as a **non-material clarification** of the published
methodology (no change to any numeric constant or formula), processed
through the Committee's standing 30-day public-notice procedure as a
dry-run of that procedure. Concretely:

1. **PR open — 2026-12-17.** This proposal PR is opened against `main`.
   `@CarlosGalindo2807` is tagged as reviewer (sole Committee member,
   charter v1.0; CODEOWNERS enforces this).
2. **Pre-merge checks.** `pnpm -r typecheck` and `pnpm test` must both
   pass (CI gate). The methodology lock test's green status is the load-bearing
   signal that no hard-limit file moved.
3. **Merge — on Committee approval.** On merge, the PR URL is recorded in
   two places: as the `document_url` on a new row inserted into
   `methodology_changes` (status `pending`, `effective_from` = merge date + 30
   days), and as the final-footer link in this proposal file.
4. **Public notice — merge date.** The merge triggers the existing B8
   (notice surface) work — but since B8 is not yet shipped, the notice for
   this specific proposal is served by the PR itself + this file in
   `docs/research/proposals/` being part of the public repo. A one-line
   notice banner on `/methodology` ("Clarification effective YYYY-MM-DD —
   see PR #…") is proposed as a 30-minute follow-up PR immediately after
   merge, so the dry-run also exercises the notice-surface pattern.
5. **Effective — 2027-01-17 (or merge date + 30 days, whichever is later).**
   The `methodology_changes` row flips `status` → `effective`. The
   `/methodology` page is unchanged at this point because the text has
   been in place since merge; the status-flip is purely audit-trail.
6. **Post-effective housekeeping.** Follow-up commits: mark gap-matrix rows
   P7 and P8 as `compliant (self-classified)`; add a new
   `docs/decisions.md` entry; update the gap-matrix revision log.
7. **Rollback.** If any step fails, revert the PR. No data path changes, so
   there is no state to unwind.
8. **What to monitor.** `methodology_changed` events in `system_events`
   (one row expected on effective date); zero drift in
   `index_values_daily.methodology_version` (should remain `v1.0`); lock
   test continues green.

## Committee deliberation prompt

A short paragraph the Committee can paste into its decision record:

> "On 2026-12-17 the Index Architect recommended publishing on
> `/methodology` (a) a self-classification of CTI as a *published-quote
> benchmark* under BMR Article 11 and (b) the full data-input hierarchy
> required by BMR Article 11(3)(d). The published value for every
> determination is unchanged by this clarification; `PUBLISHED_METHODOLOGY`,
> the index calculator, the outlier detector, the lock test, and all
> `index_values_daily` rows are untouched. The clarification converts two
> previously-unstated design positions into public, auditable text,
> consistent with the Baltic Exchange and LBMA treatment of markets without
> a public transaction tape. It is processed through the 30-day
> public-notice procedure both because `/methodology` is a hard-limit
> surface and to serve as the first end-to-end dry-run of that procedure.
> Voted: <yes/no>, Carlos Galindo Dumitrescu, on YYYY-MM-DD."

## Closing

On merge: mark gap-matrix rows **P7** and **P8** as `compliant
(self-classified)` with a pointer to the merged PR; add a
`docs/decisions.md` entry for the clarification; append to the gap-matrix
revision log; and link the merged PR URL in the footer of this file.

**Follow-ups unblocked by this proposal (do not do here):**

- Roadmap **B8** — notice surface listing `methodology_changes` rows with
  future `effective_from`. The one-line banner proposed in §6 step 4 is
  the minimum-viable version; the full B8 is a separate PR.
- Gap-matrix P1 queue item 10 — the P12 dry-run is *this* proposal; the
  queue row can be retired on effective date.
- Research note on `invoice_observations` ingest + redaction pipeline
  (Track B of the companion note) — unblocked for the next session.

---

## Sources

*Source-fetch note: direct WebFetch of primary IOSCO and EUR-Lex PDFs is
blocked from this session's network policy (HTTP 403 / `ENOTFOUND` on
`www.iosco.org`, `eur-lex.europa.eu`, `www.esma.europa.eu`). The Annex I
input-priority ranking and Article 11(3)(d) wording cited above were
confirmed against ESMA- and legislation.gov.uk-indexed search excerpts
during this session and reconciled against the prior-session research
note. Future sessions with egress to these hosts should download the
canonical PDFs into `docs/research/artifacts/` and reconcile any wording
differences against this proposal before the effective date.*

Regulatory texts:

- IOSCO, *Principles for Financial Benchmarks — Final Report*, FR07/13
  (IOSCOPD415), July 2013 — Principles 7, 8, 12.
  <https://www.iosco.org/library/pubdocs/pdf/ioscopd415.pdf>
- IOSCO, *Guidance on the IOSCO Principles for Financial Benchmarks*,
  IOSCOPD549, January 2018. <https://www.iosco.org/library/pubdocs/pdf/IOSCOPD549.pdf>
- Regulation (EU) 2016/1011 ("BMR"), Article 11 (Input data) and Annex I
  (priority of use of input data). EUR-Lex CELEX 32016R1011.
  <https://eur-lex.europa.eu/eli/reg/2016/1011/oj/eng> ; ESMA Interactive
  Single Rulebook, Art. 11. <https://www.esma.europa.eu/publications-and-data/interactive-single-rulebook/benchmarks-regulation/article-11-input-data> ;
  Annex I. <https://www.esma.europa.eu/publications-and-data/interactive-single-rulebook/benchmarks-regulation/annex-i>
- UK-hosted BMR Article 11. <https://www.legislation.gov.uk/eur/2016/1011/article/11/data.html>

Comparable administrator practice:

- MSCI, *Index Policies*, February 2019 — materiality threshold and
  Equity Index Committee discretion over consultation routing for
  non-material changes.
  <https://www.msci.com/eqb/methodology/meth_docs/MSCI_Index_Policies_Feb_2019.pdf>
- MSCI, *IOSCO Principles for Financial Benchmarks* (statement-of-compliance hub).
  <https://www.msci.com/our-solutions/indexes/index-resources/index-regulation/iosco>
- Baltic Exchange, *Guide to Market Benchmarks*, v8.3, April 2026.
  <https://www.balticexchange.com/content/dam/balticexchange/consumer/documents/data-services/documentation/ocean-bulk-guides-policies/GMB.pdf>
- IOSCO/IEA/IEF/OPEC, *Oil Price Reporting Agencies*, IOSCOPD364,
  October 2012. <https://www.iosco.org/library/pubdocs/pdf/ioscopd364.pdf>
- LBMA / ICE Benchmark Administration, *LBMA Gold Price FAQs*.
  <https://www.lbma.org.uk/prices-and-data/lbma-gold-price/lbma-gold-price>

Internal references:

- `apps/web/app/methodology/page.tsx` — target file (hard-limit, CODEOWNERS @CarlosGalindo2807).
- `packages/shared/src/methodology.ts` — `PUBLISHED_METHODOLOGY` (untouched by this proposal).
- `apps/workers/src/functions/methodology.test.ts` — lock test (untouched; continues to pass).
- `docs/research/notes/2026-05-10-iosco-principles-applied-to-cti.md` — initial IOSCO map, flagged P7+P8 as top P0 gaps.
- `docs/research/notes/2026-05-12-listings-vs-transactions-iosco-p7.md` — companion research note; Track A (this proposal), Track B (invoice anchor, deferred), Track C (scaled quorum, deferred).
- `docs/research/gaps/iosco-principles.md` — rows P7, P8 (owners of the gaps this proposal closes); rolling priority queue item 4 (P0).
- `docs/decisions.md` — "Five-methodology A/B → Locked methodology v1.0" entry (2026-05-09).
- `docs/roadmap.md` — B7 (Index Committee naming), B8 (notice surface).
- `.github/CODEOWNERS` — enforces `@CarlosGalindo2807` review on `/apps/web/app/methodology/`.

---

*Footer (to be filled on merge):*

- *Merged PR: `<url>`*
- *Effective date: `<YYYY-MM-DD>`*
- *`methodology_changes` row id: `<uuid>`*
