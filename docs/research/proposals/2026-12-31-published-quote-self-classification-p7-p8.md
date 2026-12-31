# Proposal: self-classify CTI as a *published-quote benchmark* on `/methodology` and publish the data-input hierarchy

| | |
|---|---|
| **Date** | 2026-12-31 |
| **Author** | index-architect (fourth run) |
| **Risk class** | docs (edits a hard-limit page; methodology constants and locked formula unchanged) |
| **Target file(s)** | `apps/web/app/methodology/page.tsx` (hard-limit) — add two new subsections to the existing *Formula* section |
| **Required reviewer(s)** | @CarlosGalindo2807 (sole founding Index Committee member) |
| **Effective date if approved** | 30 days after merge — matches the Committee charter's public-notice cadence even though no published value changes, because this materially changes how CTI's inputs are *characterised* externally |
| **References** | IOSCO FR07/13 Principles 7, 8 and 11; EU BMR Regulation (EU) 2016/1011 Article 11(1)(a)–(c) and Article 11(3)(d); comparable benchmark methodologies cited in [`notes/2026-05-12-listings-vs-transactions-iosco-p7.md`](../notes/2026-05-12-listings-vs-transactions-iosco-p7.md) (Baltic Exchange, Platts/Argus, LBMA, NCREIF) |

## Problem

Gap-matrix row **P7** is marked `partial / structurally weak` and gap-matrix row
**P8** is marked `partial` — see [`gaps/iosco-principles.md`](../gaps/iosco-principles.md).
The research note at [`notes/2026-05-12-listings-vs-transactions-iosco-p7.md`](../notes/2026-05-12-listings-vs-transactions-iosco-p7.md)
established three findings that make this the single highest-leverage next edit:

1. CTI inputs are **firm executable list prices**, not observed trades. On-demand
   compute has no public consolidated transaction tape. A strict IOSCO P7
   reviewer can argue that a quote-based benchmark fails "anchored by observable
   transactions" unless the benchmark explicitly owns that classification.
2. EU BMR Article 11(1)(c) permits "committed quotes" as input data **if**
   transaction data is unavailable or inappropriate, **and** the administrator
   publishes clear guidelines on the hierarchy of input types (Art 11(3)(d)).
   Today the hierarchy exists in code (rule → alias → fuzzy → Claude ≥ 0.95 →
   admin queue → outlier check → eligibility check → VWAP) but is not published
   on `/methodology`.
3. Comparable regulated-benchmark precedents — the Baltic Exchange freight
   indices (panel assessments settling FFAs at SGX/EEX/LCH), oil PRA assessments
   (Platts/Argus Market-on-Close, which explicitly blend bids/offers/trades under
   IOSCOPD364), the LBMA Gold/Silver Prices (auction-generated transaction), and
   MSCI/IPD and NCREIF appraisal-based real-estate indices — all demonstrate that
   benchmarks of tape-less markets can be IOSCO-compliant on the strength of
   *stated input classification* + *published hierarchy* + *input-governance
   control*, not transaction purity.

The exposure today is not that CTI's inputs are the wrong kind — firm executable
quotes from a real competitive cash market is a respectable input class. The
exposure is that `/methodology` does not say so. A reader has to infer input
type from the code in `apps/workers/src/functions/scrapers.ts`. An external
reviewer — fund lawyer, auditor, licensee compliance team, future ESMA
registrant pack — reads only `/methodology`.

## Proposed change

Edit `apps/web/app/methodology/page.tsx` to add two new H3 subsections inside
the existing `Formula` section (between the `Quorum` subsection at line ≈126 and
the `Index Committee` section at line ≈137). **No formula constant, no
`PUBLISHED_METHODOLOGY` field, no outlier-filter parameter, and no quorum/
reliability threshold changes.** The change is pure page prose; the locked
methodology lock test (`apps/workers/src/functions/methodology.test.ts`)
continues to pass unchanged.

The two new subsections in literal content (headings and prose, to be rendered
with the page's existing typography classes):

### New subsection 1 — "Input classification"

> **Input classification — a published-quote benchmark.**
>
> CTI is a **published-quote benchmark**. Every input row in
> `price_snapshots` is a firm, executable on-demand list price captured
> directly from a provider's own pricing endpoint — not a reported trade,
> not an indicative submission, and not a modelled estimate. The quotes
> are "committed" in the sense of EU Benchmarks Regulation Article
> 11(1)(c): a buyer can click at the quoted price and have a machine
> provisioned.
>
> On-demand GPU compute is a large, real, competitive arm's-length cash
> market — Vast.ai, RunPod, Lambda, CoreWeave and the hyperscalers
> transact GPU-hours continuously at arm's length — but it has no public
> consolidated transaction tape. In the IOSCO FR07/13 Principle 7
> ("Data Sufficiency") data hierarchy, CTI therefore sits on **executable
> quotes** as the primary input class. Where transactional data becomes
> available in future (see below), it will be preferred over quotes in
> accordance with EU BMR Article 11(1)(c).
>
> This classification is a deliberate design position, not a workaround.
> Precedents in regulated-benchmark practice — the Baltic Exchange
> freight indices (panel assessments settling cleared FFAs), the oil
> price reporting agency methodologies under IOSCOPD364, and
> appraisal-based real-estate indices (MSCI/IPD, NCREIF) — all operate
> IOSCO-compliant benchmarks of markets without consolidated trade tapes.
> CTI's input class is structurally stronger than panel assessments: the
> "submitters" are the providers' own published price endpoints,
> captured mechanically with no human submission step, schema-validated,
> and outlier-filtered before entering `E_t`.

### New subsection 2 — "Hierarchy of data inputs"

> **Hierarchy of data inputs.**
>
> Per EU BMR Article 11(3)(d), the administrator publishes the types of
> input data, their order of preference, and the deterministic rules
> applied at each stage. The published-number path contains **zero
> expert judgment**.
>
> 1. **Observed transactions** (preferred when available, not used
>    today). Anonymised real-paid prices from licensee invoices feeding
>    the `invoice_observations` table (schema defined in migration
>    `011_pivot_v2_schema.sql`; ingest pipeline not yet live). When
>    populated, a future methodology version may admit these under the
>    30-day-notice committee procedure; the v1.0 locked formula does
>    not use them.
> 2. **Firm executable quotes — CTI v1.0 input class.** Rows written to
>    `price_snapshots` by the per-marketplace scrapers. Each row is a
>    provider-side quote for a specific GPU configuration, captured at
>    `captured_at`, with a `num_gpus` weight. All rows pass:
>    - *Schema validation* (Zod) — malformed rows are dropped, not
>      coerced.
>    - *Normalization* — rule (exact catalog match) → alias → fuzzy
>      → Claude at confidence ≥ 0.95 auto-resolves → 0.70–0.95 queued
>      for admin review at `/admin/unmatched` → below 0.70 discarded.
>    - *Outlier screen* — MAD-3σ per GPU model per rolling hour. Rows
>      with `is_outlier = true` are excluded from `E_t`.
>    - *Provider reliability floor* — `reliability_score ≥ 0.5`,
>      scored deterministically from scrape success rate and outlier
>      ratio with no manual override.
>    - *Universe membership* — `gpu_model` must be in the index's
>      declared universe.
>    - *Data-sufficiency quorum* — `|E_t| ≥ 5` per index per day. Below
>      quorum, no value is published for that day and an
>      `index_value_skipped` event is recorded.
> 3. **Indicative quotes, dealer submissions, modelled prices** — **not
>    used**. CTI never admits non-executable prices.
> 4. **Expert judgment** — **not used in the published-number path.** No
>    human can edit a `price_snapshots` row, change a methodology
>    parameter, override an outlier flag, or adjust a reliability score
>    in a way that reaches `index_values_daily.vwap`. The Index
>    Committee's only input to the published number is which locked
>    methodology version applies on a given date — a discrete choice
>    with a 30-day public-notice window, not a continuous adjustment.

The code diff is purely additive: two new `<h3>` + prose blocks within the
existing `<section>` and no edits to the formula box, the outlier-filter box,
the eligibility paragraph, or the quorum paragraph. The exact JSX shape mirrors
the existing `h3.display + mt-10 + text-xl` pattern on lines 97, 117, 126.

## Why this is the right shape (vs. alternatives)

Four alternatives considered; each rejected with reasoning.

**Alt 1: Change the methodology constant to admit `invoice_observations`
immediately.** Rejected. (a) The ingest pipeline is not built; there are zero
invoice rows. (b) Changing the formula without data is a backtest with n=0 —
the Committee's charter explicitly forbids a v1.x bump without a 90-day backtest
against real data. (c) This proposal is about *classifying* inputs, not
*changing* them — scope discipline matters. This is tracked separately as
Track B in `notes/2026-05-12-listings-vs-transactions-iosco-p7.md`.

**Alt 2: Publish the hierarchy only, skip the "published-quote benchmark"
self-classification.** Rejected. The hierarchy alone is useful but does not
pre-empt the P7 pushback: an external reader will still ask "but are these
transactions?" The self-classification sentence is cheap, specific, and makes
the compliance posture legible without the reader needing to read the
hierarchy and infer.

**Alt 3: Self-classify *as* a transaction benchmark on the grounds that
executable quotes are "near-transactions."** Rejected as overclaiming.
BMR Art 11(1)(c) is unambiguous that transaction data and committed-quote data
are distinct input classes. Calling our input "transactions" would invite a
reviewer to look for the trade identifiers that do not exist. The honest
classification is cheaper and more defensible.

**Alt 4: Add this as a separate `/compliance` page, keeping `/methodology`
untouched.** Rejected. The IOSCO/BMR disclosure obligations are specifically
about the methodology, not a separate compliance surface. Splitting them
across two pages makes the methodology page incomplete on its own terms and
forces every reader to find the second page to understand what they are
looking at. The methodology page is the contract; the classification belongs
in the contract.

The chosen shape (Alt 0 above) — two H3 subsections inside the existing
`Formula` section of `/methodology` — is the smallest reversible edit that
closes both P7 and P8 at once on the right surface.

## Empirical impact

This is a **docs** change to a hard-limit page; no methodology constant, no
calculation, no published value changes. The empirical signals that the
change works as intended:

1. **Methodology lock test is unaffected.** The test at
   `apps/workers/src/functions/methodology.test.ts` asserts the frozen
   contents of `PUBLISHED_METHODOLOGY`. The proposal touches only
   `apps/web/app/methodology/page.tsx`; the lock test must continue to pass
   without any modification. Rejection condition: any change to
   `packages/shared/src/methodology.ts` is grounds to halt the proposal.
2. **Daily index values are bit-identical.** For 30 consecutive days post-
   merge, `index_values_daily.vwap` rows for every index must be identical
   to what the same inputs would have produced pre-merge. Verifiable by
   re-running the calculator against the same `price_snapshots` window in a
   dry-run harness — no live-data divergence is possible because none of the
   calculator's inputs change.
3. **`methodology_version` on new rows remains `v1.0`.** The constant does
   not bump. This is a documentation change to the characterisation of v1.0,
   not a new version. The version-history table on `/methodology` is
   unchanged.
4. **External review checklist** (soft signal, to confirm the change lands):
   an external reader of `/methodology` after the edit can answer, in
   writing and without opening the code, (a) what class of input CTI uses,
   (b) in what order preference other input classes would be considered,
   and (c) where expert judgment does and does not appear. If a reviewer
   cannot answer those three questions from the page alone, the edit has
   failed and should be revised before the 30-day notice ends.

## Risks

**Immediate.**

- *Risk: proposal inadvertently drifts methodology.* Mitigation: CODEOWNERS
  on `packages/shared/src/methodology.ts`, the methodology lock test, and
  the PR's diff being 100% within `apps/web/app/methodology/page.tsx` and
  `docs/`. A reviewer who sees any change outside those paths should reject.
- *Risk: the new prose contradicts the actual code path.* Mitigation: the
  hierarchy subsection was drafted by reading the scrapers, normalizer,
  outlier detector, reliability scorer, and `index-calculator.ts` in order.
  Each numbered rule in the hierarchy maps to a named control in the
  codebase; the reviewer should cross-check each.
- *Risk: typography / Next.js build regression.* Mitigation: no new
  components, no new props, no new data loads — only additional JSX blocks
  matching the file's existing pattern. `pnpm --filter @compute-terminal/web
  typecheck` must pass pre-push.

**Second-order.**

- *Risk: having stated "a future methodology version may admit transaction
  data," we create an expectation we cannot meet if the invoice pipeline
  stalls.* Mitigation: the language says *may*, not *will*. The forward-
  looking statement is a hierarchy declaration (required by BMR 11(3)(d)),
  not a commitment to a specific future version.
- *Risk: a licensee or counterparty reads "published-quote benchmark" and
  concludes CTI is less suitable than they thought.* Mitigation: this is
  the correct reading if the prior assumption was that CTI is a transaction
  benchmark. Correcting that assumption *before* any licensing conversation
  is cheaper than correcting it after. The precedent benchmarks cited
  (Baltic FFA-settling indices, oil PRA assessments) demonstrate that
  quote-based benchmarks are routinely licensed for cleared derivatives
  settlement.
- *Risk: narrows legal defensibility of the v1.0 lock by making the
  classification explicit.* Mitigation: the opposite is true — the lock's
  legal value comes from the Committee being able to show it has *stated*
  what CTI is, not from ambiguity about it. An explicit classification is
  what makes the contract licensable; an implicit one is not a contract.

## Migration / rollout plan

This is a docs change to a hard-limit page. The rollout follows the
Committee charter's 30-day public-notice cadence by convention, even though
no published value changes, because the characterisation of the benchmark is
itself a disclosure obligation to licensees.

- **Day 0 (merge).** PR merges after @CarlosGalindo2807 review. The
  `methodology_changes` table gets one new row with:
  - `change_type = 'disclosure_update'` (new row type; or re-use the
    existing `clarification` type if it exists — verify in migration 009)
  - `effective_from = merge_date + 30 days`
  - `description = 'Published-quote benchmark classification and data-input hierarchy added to /methodology under IOSCO P7/P8 and BMR Art 11(3)(d). No change to formula, constants, or published values.'`
  - `methodology_version = 'v1.0'` (unchanged; the row records the
    disclosure event, not a version bump)
- **Day 0–30 (notice period).** The two new subsections render on
  `/methodology` immediately on merge (SSR, revalidate 300). A notice banner
  at the top of the Formula section (optional, Committee discretion) can
  state that the classification takes formal effect on Day 30 for licensee
  purposes — the page copy itself is live from Day 0 for transparency.
  Roadmap item B8 (notice page for proposed changes) covers surfacing
  future-dated `methodology_changes` rows automatically; this proposal
  benefits from B8 landing first but does not block on it.
- **Day 30 (effective date).** No code or data change on Day 30 — the date
  matters only for the Committee's audit trail that the 30-day window was
  respected. The gap-matrix rows P7 and P8 are updated to `compliant` on
  this date with a dated note citing this proposal's merged PR.
- **Rollback steps.** Revert the PR. No data recomputation needed. The
  `methodology_changes` row is left in place with a follow-up row recording
  the reversal (audit principle: the record of decisions is append-only).
- **Monitor after merge.** `/methodology` page load error rate on
  Sentry/Axiom (once wired per C14); zero expected. No worker code paths
  are touched; `system_events` should see no new event types.

## Committee deliberation prompt (methodology-adjacent)

Although no formula or constant changes, this edit materially changes how
CTI represents itself to external reviewers, licensees, auditors and
regulators. The Committee is asked to deliberate the following and to
record the decision verbatim in `committee-minutes/` (roadmap item P18)
once that directory exists:

> *"CTI v1.0 inputs are firm executable list prices from provider pricing
> endpoints. We considered (a) overclaiming these as transaction data,
> (b) remaining silent on input class, and (c) self-classifying as a
> published-quote benchmark and publishing the data-input hierarchy per
> IOSCO FR07/13 Principle 8 and EU BMR Article 11(3)(d). We choose (c).
> The reasoning is that regulated-benchmark precedent (Baltic Exchange,
> oil PRAs, LBMA, MSCI/IPD, NCREIF) establishes quote-based and
> assessment-based benchmarks as routinely IOSCO-compliant on the
> strength of stated input classification, published hierarchy, and
> input-governance control — not transaction purity. Self-classification
> is the honest and defensible position and converts our single largest
> methodological exposure into a stated design choice before any external
> licensee or regulator conversation surfaces it. No formula, constant,
> parameter, published value, or version number changes; `v1.0` remains
> the published methodology and `filtered_vwap` with the existing
> parameters remains the formula. The 30-day public-notice window is
> observed by convention to match the Committee charter's disclosure
> cadence. Voted: <yes/no>, Carlos Galindo Dumitrescu, on 2026-12-31."*

## Closing

After this proposal is approved (PR merged):

1. Update `docs/research/gaps/iosco-principles.md`:
   - Row **P7** → `partial → compliant (on effective date)`; evidence pointer
     updated to the merged `/methodology` version; Priority column → `—`.
   - Row **P8** → `partial → compliant (on effective date)`; evidence pointer
     updated to the merged `/methodology` version; Priority column → `—`.
   - Revision-log entry dated the merge date, cross-referencing the merged
     PR URL and this proposal file.
   - Priority queue: strike item P0#4; renumber if needed.
2. Update `docs/decisions.md` with a new entry:
   - *"CTI self-classifies as a published-quote benchmark (2026-12-31)"* —
     what (the `/methodology` page edit), why (P7/P8 compliance,
     BMR 11(3)(d)), what we considered and rejected (the four alternatives
     above), reconsider-if (if `invoice_observations` reaches production
     volume, trigger a Committee review on whether to propose a v1.x that
     re-orders the hierarchy).
3. Link the merged PR in the footer of this proposal.
4. On Day 30 (effective date), file a one-line `committee-minutes/`
   entry recording the vote (requires item P18 — `committee-minutes/`
   directory — to be created first, which is a separate P1 action).

Parallel work not blocked by this proposal and worth queuing for the next
index-architect session (in order):

- **Backtest for Track C** (scaled-quorum research note): read-only pass
  over `index_values_daily` and `price_snapshots`, counting for each
  candidate quorum rule `min_observations = f(provider_count)` how many
  index-days would have been suppressed over the live history. Pure
  research — informs a future proposal, touches no hard-limit file.
- **P3 / P5 disclosure proposal**: conflict-of-interest disclosure +
  single-administrator declaration. Also docs, also `/methodology`, also
  hard-limit, so needs the proposal format. Shorter than this one. Next
  most leveraged P0.
- **P1 UPDATE statement**: set `methodology_versions.approved_by` to a
  named-person string rather than "Index Committee — founding charter"
  (Roadmap B7). Five-minute SQL migration + proposal (the string lives on
  the hard-limit page's version-history table via `loadVersionHistory`;
  changing the value seen on the page merits a proposal but is trivial to
  write).

---

*Merged PR (filled in on merge): <link TBD>*
