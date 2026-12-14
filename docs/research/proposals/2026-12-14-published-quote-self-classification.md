# Proposal: Self-classify `/methodology` as a published-quote benchmark and publish the data-input hierarchy

| | |
|---|---|
| **Date** | 2026-12-14 |
| **Author** | index-architect |
| **Risk class** | **docs** (adds disclosure text to `/methodology`; changes no constant, no formula, no published number) |
| **Target file(s)** | `apps/web/app/methodology/page.tsx` (hard-limit surface — requires this proposal first per charter) |
| **Required reviewer(s)** | @CarlosGalindo2807 (sole founding Index Committee member) |
| **Effective date if approved** | Date of merge. See "Migration / rollout plan" — no 30-day public notice period is required because the proposal changes nothing in the published-number path; the merge itself is the public notice of the self-classification. |
| **References** | IOSCO Principle 7 (Data Sufficiency), IOSCO Principle 8 (Hierarchy of Data Inputs), FR07/13 (IOSCOPD415), IOSCOPD549 2018 Guidance; EU BMR Regulation (EU) 2016/1011 Articles 11(1)(a), 11(1)(c), 11(3)(d), 27 (Benchmark Statement); companion research note [`docs/research/notes/2026-05-12-listings-vs-transactions-iosco-p7.md`](../notes/2026-05-12-listings-vs-transactions-iosco-p7.md); gap-matrix rows P7 and P8 in [`docs/research/gaps/iosco-principles.md`](../gaps/iosco-principles.md). |

---

## Problem

Two of the highest-leverage IOSCO quality-pillar gaps against CTI v1.0 both
resolve to the same two paragraphs of text on the `/methodology` page.

**P7 — Data Sufficiency.** CTI v1.0's inputs are scraped *listings* (firm,
executable on-demand `$/GPU-hour` asks captured from provider endpoints), not
observed trades. A strict reading of IOSCO Principle 7 ("anchored by
observable Arm's-length Transactions … not affected by the concept of
proportionality", FR07/13) is the single structural pressure point a serious
external reviewer will press on. The companion note establishes that the
position is defensible — on-demand compute is a real arms-length cash market
with no public consolidated trade tape, exactly the shape that regulators
already accept for Baltic Exchange freight indices and oil PRA assessments —
but only if CTI *states the classification*. Today it does not.

**P8 — Hierarchy of Data Inputs.** The ingestion hierarchy exists in code
(rule → alias → fuzzy → Claude ≥ 0.95 auto → Claude 0.70–0.95 admin queue →
outlier check → eligibility check → VWAP) with zero expert judgment on the
published-number path. EU BMR Article 11(3)(d) requires administrators to
"draw up and publish clear guidelines regarding the types of input data, the
priority of use of the different types of input data and the exercise of
expert judgement." Today the hierarchy is implicit in the code and absent
from the published page.

Both gaps are flagged as **P0** in the rolling priority queue of
`docs/research/gaps/iosco-principles.md`. Both close with the same edit to
the same hard-limit page. This proposal is that edit.

## Proposed change

Insert two new subsections into `apps/web/app/methodology/page.tsx`. No
existing text is removed. No constant in `packages/shared/src/methodology.ts`
changes. No value written to `index_values_daily` changes. The methodology
lock test (`apps/workers/src/functions/methodology.test.ts`) continues to
pass unchanged.

### New subsection A — "Data inputs and hierarchy"

Inserted immediately after the current "Quorum" heading, before the "Index
Committee" section. Proposed verbatim content (JSX wrapping omitted for
clarity; the actual PR renders it with the same `display` / `mono` /
`ink-secondary` classes used by the surrounding sections):

> ### Data inputs and hierarchy
>
> CTI is a **published-quote benchmark**. Every input to the formula above
> is a firm, executable on-demand list price, captured directly from a
> provider's public price endpoint or rendered pricing page by a scraper we
> operate. We do not accept submissions from panel participants. We do not
> apply expert judgement to the published-number path.
>
> On-demand GPU compute has no public consolidated transaction tape. The
> cash market is real, large, and arms-length — Vast.ai, RunPod, Lambda and
> the hyperscalers transact GPU-hours continuously at the quoted prices —
> but the trades themselves are bilateral and not reported to a central
> venue. Consistent with EU Benchmarks Regulation Article 11(1)(c)'s
> treatment of **committed quotes** as an acceptable fallback class where
> transaction data is not available or appropriate, CTI uses executable
> quotes as its primary input.
>
> The hierarchy of input data on the published-number path, in priority
> order, is:
>
> 1. **Observed trade data** — anonymised real-paid prices via the
>    `invoice_observations` channel. *Not yet used; schema in migration
>    011; redaction and ingest pipeline under development. When available,
>    these will dominate the input mix at any priority level above
>    listings.*
> 2. **Firm executable listings** — the price a buyer would pay on click,
>    captured from the provider's own endpoint. *This is every input used
>    to compute the currently-published value.*
> 3. **Indicative quotes, estimated prices, expert judgement.** *Not
>    permitted on the published-number path. Any future use requires a
>    methodology version bump with 30-day public notice.*
>
> Each stage of the mechanical ingestion pipeline — rule-based catalog
> match, alias match, fuzzy match, Claude-assisted normalisation at
> confidence ≥ 0.95 (auto-applied) or 0.70–0.95 (human-reviewed), outlier
> classification, reliability-floor check, quorum check — is deterministic
> and is defined in open source. The code of record is
> [`apps/workers/src/functions/index-calculator.ts`](https://github.com/CarlosGalindo2807/compute-terminal/blob/main/apps/workers/src/functions/index-calculator.ts)
> and
> [`apps/workers/src/functions/outlier-detector.ts`](https://github.com/CarlosGalindo2807/compute-terminal/blob/main/apps/workers/src/functions/outlier-detector.ts).

### New subsection B — "Regulatory classification"

Inserted immediately after subsection A, before "Index Committee". Proposed
verbatim content:

> ### Regulatory classification
>
> CTI is **not** a benchmark registered under the EU Benchmarks Regulation
> (Regulation (EU) 2016/1011) or authorised under the UK Benchmarks
> Regulation. It is published as a reference index. Where CTI is used in a
> contract, the user is responsible for satisfying themselves that the
> use is permitted under their applicable regulatory regime.
>
> The methodology is designed to be consistent with the IOSCO *Principles
> for Financial Benchmarks* (FR07/13) as a foundation for a future
> IOSCO-aligned Statement of Compliance. The public positions on each
> Principle, and the remaining gaps, are tracked in
> [`docs/research/gaps/iosco-principles.md`](https://github.com/CarlosGalindo2807/compute-terminal/blob/main/docs/research/gaps/iosco-principles.md).
> When a formal Statement of Compliance is issued, it will be linked here
> and dated.
>
> Complaints about the benchmark determination, methodology, or governance
> can be sent to **methodology@computeterminal.io**. The Index Committee
> responds to substantive complaints within 30 days, consistent with
> IOSCO Principle 16.

The complaints-and-SLA sentence doubles as the P16 disclosure flagged as a
separate P0 item on the gap matrix. It is included here because the right
surface is the same page, and splitting it off would need a second proposal
edit against the same hard-limit file within weeks.

### What does not change

- `PUBLISHED_METHODOLOGY` constant in `packages/shared/src/methodology.ts`.
- The lock test at `apps/workers/src/functions/methodology.test.ts`.
- `index-calculator.ts` write path or any value in `index_values_daily`.
- `outlier-detector.ts`.
- Any migration under `packages/db/migrations/`.
- The version banner ("Currently in force: Methodology v1.0") — the version
  does not increment, because the published number is unchanged.
- The `methodology_versions` row for v1.0.

## Why this is the right shape (vs. alternatives)

Three shapes considered.

**Shape 1 — Do nothing until the invoice-observation pipeline is live.**
Rejected. The companion note's audit of comparable benchmarks (Baltic
Exchange freight indices, oil PRAs, LBMA auction fixes, MSCI/IPD/NCREIF
property indices) establishes that "we have no transactions yet" is a
recoverable position *only if the benchmark publishes the classification*.
Silence on the input type is the position least defensible to a serious
reviewer; it reads as either an oversight or a deliberate elision. The
asymmetric cost is small (a few hundred words of page text) against a
meaningful upside (removes the single most-pressed-on exposure against a
Principle 7 reading).

**Shape 2 — Bump to v1.0.1 as a methodology version with 30-day public
notice, and re-declare the inputs in `PUBLISHED_METHODOLOGY`.** Rejected as
over-scoped. Nothing about the published number is changing. A version bump
would (a) force a second row into `methodology_versions`, (b) force a
`methodology_changes` entry with an effective date 30+ days in the future,
(c) require the methodology lock test to be edited to accept a new version
string — which is the single acknowledgement step the lock test exists to
force. None of this serves the reader. A version bump should fire the first
time an *input* materially changes (e.g. when `invoice_observations` enters
the hierarchy as an active class), not when the page adds a disclosure of
inputs that have been in force since v1.0.

**Shape 3 — Add the subsections but defer the regulatory classification
until the first Statement of Compliance exists.** Rejected as
under-committing. The *absence* of a stated regulatory position is itself a
signal to a reviewer that the operator has not thought about it. The
cleaner move is to state plainly what CTI is not (registered under EU BMR
or UK BMR), state the standard it is built against (IOSCO FR07/13), and
link to the live gap matrix. This is what MSCI, Morningstar, Morgan Stanley
and other IOSCO-aligned-but-not-regulated index providers do; the
exemplars cited below use the same construction.

**Chosen shape:** Both subsections, both on the page, no version bump,
merge-day effective. It is the smallest change that closes both P7 and P8,
plus the P16 complaints-SLA sentence that cost nothing to fold in.

## Empirical impact

Docs change — the methodology-change empirical impact template (backtest,
sensitivity, coverage) does not apply because the published number does
not change. The relevant empirical signals are:

- **Published-number parity.** After this merge, the next overnight run of
  `index-calculator` writes the same row to `index_values_daily` that it
  would have written without this merge. This is guaranteed by construction
  — the proposal touches no code on the write path — and is verifiable the
  morning after merge by diffing the new row's `vwap` against the forecast
  from the previous day's rolling mean.
- **Methodology lock test.** `pnpm --filter workers test methodology` must
  pass unchanged. This proposal must not land until that is green locally.
- **Build parity.** `pnpm -r typecheck` must pass. The proposal edits only
  JSX that already exists in the same file; no new imports, no new props,
  no new runtime dependencies.
- **Search-reading improvement (soft signal).** After merge, a crawler
  summarising `/methodology` picks up the words "committed quotes",
  "published-quote benchmark", "IOSCO FR07/13", "EU BMR Article 11",
  "complaints@…" — all of which were absent before. The companion note
  predicts this specifically lowers the cost of the first institutional
  licensee conversation, by closing the two questions that conversation
  would otherwise open with.

## Risks

**Immediate — low.**

- **Risk R1: Incorrect regulatory classification.** Stating "CTI is not a
  benchmark registered under the EU BMR" is a legal claim. *Mitigation:* It
  is a negative claim and is trivially verifiable (we have not registered).
  The proposal explicitly commits only to "designed to be consistent with
  IOSCO FR07/13", which is a design-intent claim, not an assertion of
  compliance. The gap matrix is linked so a reader can see exactly which
  Principles are `compliant`, `partial`, or `gap`.
- **Risk R2: Complaints email backlog.** Publishing a mailbox creates a
  response obligation. *Mitigation:* The address resolves to Carlos's
  existing mailbox. A 30-day SLA with a founder-only responder is credible
  at v1.0 scale. Revisit once CTI has three or more licensees.

**Second-order.**

- **Risk R3: An external regulator reads "designed to be consistent with
  IOSCO" as an implicit IOSCO-Statement-of-Compliance claim.** *Mitigation:*
  The adjacent paragraph explicitly states "When a formal Statement of
  Compliance is issued, it will be linked here and dated." Current-state
  language is strictly aspirational; no undated or unlinked claim of
  compliance is made.
- **Risk R4: Licensee reads "published-quote benchmark" as "the published
  number may be stale vs. real traded prices" and discounts the index.**
  *Mitigation:* The companion note already addresses this — firm executable
  listings on a 24h window are closer to real prints than the panel
  assessments underpinning EU-BMR-compliant freight indices. The subsection
  explicitly flags the reconciliation report (Track B in the note) as the
  next infra deliverable that makes this quantitative. A licensee who
  presses on this gets the answer: here is the planned reconciliation and
  the roadmap item that produces it.
- **Risk R5: Future committee decides to narrow or retract the "published-
  quote benchmark" classification.** *Mitigation:* The claim is page text,
  not a constant, and is covered by the same CODEOWNERS gate as the rest of
  the page. Narrowing or retracting goes through the same proposal process
  as this one.

**No risk of silent methodology drift.** The lock test fires on any change
to `PUBLISHED_METHODOLOGY`, which this proposal does not touch.

## Migration / rollout plan

Docs change — the methodology-change migration template (`methodology_versions`
row, 30-day public notice, immutable historical values) does not apply.

1. **PR title:** `index-architect: self-classify /methodology as published-quote benchmark + input hierarchy (P7, P8, P16)`.
2. **Branch:** `index-architect/2026-12-14-published-quote-self-classification`.
3. **Pre-merge checks:** `pnpm -r typecheck` green; `pnpm --filter workers test` green (the lock test in particular); manual render check of `/methodology` in local dev confirms the two new subsections sit between Quorum and Index Committee without breaking the existing layout.
4. **Reviewer:** @CarlosGalindo2807 (CODEOWNERS enforces this on the hard-limit file).
5. **Merge:** standard squash to `main`. The deploy at `computeterminal.io/methodology` is the public notice. The merge commit SHA is the citable timestamp.
6. **Post-merge monitoring:**
   - (a) Confirm `index_values_daily` row for the next calendar day has the expected `methodology_version = 'v1.0'`.
   - (b) Confirm no new `methodology_changed` event in `system_events` (because no methodology changed). If one appears, revert — something is writing on a code path it should not.
7. **Rollback:** `git revert <merge SHA>` and redeploy. There is no database state to roll back.
8. **Follow-ups queued (not in this PR):**
   - Update `docs/research/gaps/iosco-principles.md` rows P7, P8, P16 to status `partial` with evidence link to the new subsection anchors. (This happens *in the same PR* — the proposal PR carries both the proposal file and the gap-matrix row-status update. See [`gaps/iosco-principles.md`](../gaps/iosco-principles.md) revision log.)
   - Separate PR, next session: draft the Track B reconciliation-report skeleton that reads `invoice_observations` once data exists.

## Committee deliberation prompt (methodology only)

Not applicable — this is a docs change, no methodology constant moves.
Included anyway because the charter asks for it on any `/methodology` edit,
and so the first committee decision on record has the shape a future
methodology-class proposal will reuse:

> "We are formally classifying CTI v1.0 as a published-quote benchmark whose
> inputs are firm executable listings, consistent with EU BMR Art 11(1)(c)
> treatment of committed quotes and with the IOSCO FR07/13 requirement that
> a benchmark be anchored in a real transactional market even where that
> market has no public consolidated trade tape. The published number is
> unchanged. The input hierarchy stated in the subsection is the hierarchy
> that has been in force since v1.0 was published. The complaints mailbox
> is published with a 30-day response SLA. No methodology version bump.
> Voted: <yes/no>, Carlos Galindo Dumitrescu, on YYYY-MM-DD."

## Closing

After this proposal is approved (PR merged):
- Mark `docs/research/gaps/iosco-principles.md` row P7 status partial → *partial with path mapped and classification published*, row P8 status partial → compliant (contingent on the subsection text landing verbatim), row P16 status gap → partial (contingent on the complaints-SLA sentence landing and the mailbox resolving to Carlos). Update the matrix "Latest revision" date and append a revision-log entry.
- Add an entry to `docs/decisions.md` under a new heading "Self-classification as a published-quote benchmark (v1.0)" linking back to this proposal and the merged PR.
- Link the merged PR in this proposal's footer.

---

### External source review

Primary-source WebFetch of IOSCO FR07/13 (ioscopd415.pdf), the EUR-Lex BMR
consolidated text, the Baltic Exchange Benchmark Statement PDFs, the Morgan
Stanley IOSCO Statement of Compliance PDF, and the MSCI IOSCO page was
blocked in this session at the network layer — the hosts
`www.iosco.org`, `eur-lex.europa.eu`, `www.balticexchange.com`,
`www.morganstanley.com` and `www.msci.com` are not on this session's
allowed domains. The verbatim regulatory language quoted throughout this
proposal is reproduced from the companion research note of 2026-05-12,
which was authored under the same constraint and cites the same primary
sources; a future session running from an environment with egress to those
hosts should diff the reconstructed quotations against the originals and
file a correction if any differ materially.

Externally verifiable facts confirmed in-session via search this run:
- Baltic Exchange publishes per-family Benchmark Statements under Article 27 of the EU BMR / UK BMR Title III; the Headline Indices statement is dated 11 July 2025; PwC completed an independent assurance engagement on BEISL's OceanBulk and Container indices (press releases dated 2026-05).
- MSCI publishes an IOSCO Principles for Financial Benchmarks page and explicitly excludes its Private Capital indexes from IOSCO-compliance scope.
- Morningstar and Morgan Stanley each publish standalone IOSCO Statements of Compliance; Morningstar's is dated February 2026.

These sources corroborate the core claim of this proposal: an index
provider that is not itself a registered BMR benchmark administrator still
publicly classifies its inputs, cites the IOSCO Principles it is built
against, and publishes a benchmark-statement-shaped document. The
subsections proposed above are the minimum version of that artifact for CTI
v1.0.

### Internal references

- `apps/web/app/methodology/page.tsx` — target of the edit; hard-limit per charter.
- `packages/shared/src/methodology.ts` — `PUBLISHED_METHODOLOGY`; unchanged by this proposal.
- `apps/workers/src/functions/methodology.test.ts` — lock test; unchanged by this proposal.
- `docs/research/notes/2026-05-12-listings-vs-transactions-iosco-p7.md` — companion research note; the regulatory-text reconstruction, the comparable-benchmark survey (Baltic / oil PRAs / LBMA / NCREIF), and the three-track response (A / B / C) are all defined there.
- `docs/research/notes/2026-05-10-iosco-principles-applied-to-cti.md` — original 19-row IOSCO application; §B P7 flagged this analysis as needed; §D P16 flagged the complaints-SLA sentence.
- `docs/research/gaps/iosco-principles.md` — rows P7, P8, P16; priority queue P0 item 4 is this proposal.
- `docs/decisions.md` — "Five-methodology A/B → Locked methodology v1.0" decision establishes the v1.0 contract this proposal sits inside.
- `docs/roadmap.md` — B9 (compliance pack PDF, P9 evidence) is the next deliverable in the same P-pillar after this merges.

### Footer

Merged in: *(to be filled on merge)*
Gap-matrix delta applied: *(to be filled on merge; see `gaps/iosco-principles.md` revision log entry 2026-12-14)*
Supersedes / superseded by: — / —
