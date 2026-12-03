# Gap matrix — IOSCO Principles for Financial Benchmarks vs CTI v1.0

**Living document.** Updated in place as our state changes. Latest revision:
2026-12-03 (P7 and P8 rows + priority queue updated — Track A proposal landed for the `/methodology` self-classification + data-input hierarchy edit).

**Companion note:** [`docs/research/notes/2026-05-10-iosco-principles-applied-to-cti.md`](../notes/2026-05-10-iosco-principles-applied-to-cti.md)
— full prose, citations, and reasoning behind every row below.

**Status legend:**
- `compliant` — claim is defensible to a serious external reviewer today, with named evidence in-repo.
- `partial` — substantively in place, with a specific named gap to close.
- `gap` — not yet addressed; written work or code required.
- `n/a` — does not apply to CTI; reason documented in the companion note.

**Priority legend:**
- `P0` — blocks any "we are IOSCO-aligned" claim. Do first.
- `P1` — blocks audit-readiness conversation, but not a public-claim blocker.
- `P2` — closes a long-tail gap; needed before regulator-registration phase.
- `—` — n/a row, no priority.

---

## A. Governance of the Administrator

| # | Principle | CTI status | Evidence today | Specific gap | Priority | Owner / Action |
|---|---|---|---|---|---|---|
| P1 | Overall responsibility of the Administrator | partial | `/methodology` names "Index Committee" as responsible body; `methodology_versions.approved_by` set; `PUBLISHED_METHODOLOGY` constant locked. | Committee not formally constituted — `approved_by` is "Index Committee — founding charter" rather than named members. | P0 | Roadmap B7 — UPDATE statement to set `approved_by` to "Carlos Galindo Dumitrescu, sole founding committee member". |
| P2 | Oversight of third parties | partial | Inngest, Supabase, Vercel, Brave, scrapers all behave through code we wrote; no third party submits inputs that bypass our pipeline. | No documented third-party dependency map or failure-mode register. | P1 | Write `docs/research/notes/<date>-third-party-map.md`. |
| P3 | Conflicts of interest for Administrators | gap | None published. | No COI policy exists. Sole administrator is also operator and could in principle transact on indexed providers. | P0 | One-page COI disclosure on `/methodology` — does/doesn't transact, recusal rules, materiality threshold. |
| P4 | Control framework for Administrators | partial | Outlier detector, reliability decay, methodology lock test, Zod schema validation, CODEOWNERS gating, RLS on all 19 public tables, SSRF-hardened discovery. | No single document names each control and maps it to the principle it addresses. | P1 | `docs/control-framework.md` — table of (control, principle addressed, file, owner). |
| P5 | Internal oversight | gap | None. | Single-person Committee is structurally incapable of "separate oversight". | P0 | Either (a) recruit a second voting member, or (b) document v1.0 as single-administrator with a chartered date for adding the second member. Both are P0 disclosures, not P0 code. |

## B. Quality of the Benchmark

| # | Principle | CTI status | Evidence today | Specific gap | Priority | Owner / Action |
|---|---|---|---|---|---|---|
| P6 | Benchmark design | compliant | Filtered VWAP weighted by `num_gpus`, MAD-3σ outlier filter, eligibility floor (`reliability_score ≥ 0.5`), quorum (`min_observations ≥ 5`), all on `/methodology` and locked in `packages/shared/src/methodology.ts`. No expert judgment. | None substantive — design is defensible. | — | Maintain. Re-evaluate at each quarterly review (P10). |
| P7 | Data sufficiency | partial / **structurally weak** | All inputs anchored in a genuine arms-length cash market for GPU-hours; inputs are **firm executable list prices** (closer to BMR "committed quotes" than to indicative submissions). 24h rolling window, ≥ 6 providers when fully ramped. `invoice_observations` table exists (migration 011) as the latent transaction layer — empty today. **Proposal landed 2026-12-03 to self-classify + publish hierarchy on `/methodology`** (see proposal link). Track A will move this row to `partial — defensibly disclosed` on follow-up PR merge; Track B / C remain for full `compliant` promotion. | Inputs are executable **listings**, not observed trades. Strict P7 reading requires "anchored by observable transactions". On-demand compute has no public consolidated tape. Path now mapped (see note): **Track A** — self-classify as a *published-quote benchmark* + publish data-input hierarchy on `/methodology` — **PROPOSAL MERGED 2026-12-03** ([`proposals/2026-12-03-published-quote-classification.md`](../proposals/2026-12-03-published-quote-classification.md)); follow-up `/methodology` edit PR pending @CarlosGalindo2807 review. **Track B** — stand up `invoice_observations` ingest, then publish a list-price-vs-observed-effective-price reconciliation report (P1, infra, no hard-limit file). **Track C** — provider-count-scaled quorum so thin-GPU indices suppress earlier (P1, methodology-class → proposal + committee). | P0 → **merged (Track A)** / P1 (B, C) | Note done: [`notes/2026-05-12-listings-vs-transactions-iosco-p7.md`](../notes/2026-05-12-listings-vs-transactions-iosco-p7.md). Proposal done: [`proposals/2026-12-03-published-quote-classification.md`](../proposals/2026-12-03-published-quote-classification.md). Next: Carlos opens the follow-up `/methodology` edit PR (two new JSX subsections, no formula touched); after that, Track B / Track C are the open sub-items on this row. |
| P8 | Hierarchy of data inputs | partial | Hierarchy exists in code (rule → alias → fuzzy → Claude ≥ 0.95 auto → Claude 0.70–0.95 admin queue → outlier check → eligibility check → VWAP). Zero expert judgment in published-number path. **Proposal landed 2026-12-03 to publish the hierarchy on `/methodology`** bundled with P7's Track A. Row promotes to `compliant` on follow-up `/methodology` edit PR merge. | Hierarchy is implicit, not published. | P0 → **merged** | Covered by [`proposals/2026-12-03-published-quote-classification.md`](../proposals/2026-12-03-published-quote-classification.md) Addition 2 — ten-stage ordered list from capture to formula. Ships in the same follow-up `/methodology` edit PR as the P7 self-classification (Addition 1). See [`notes/2026-05-12-listings-vs-transactions-iosco-p7.md`](../notes/2026-05-12-listings-vs-transactions-iosco-p7.md) §4–5 for the shape rationale. |
| P9 | Transparency of benchmark determinations | partial | `/index/[slug]` shows daily values; `index_values_daily` carries `methodology_version`; provenance is reproducible from `price_snapshots`. | Per-day diagnostics (`numObservations`, providers contributing, outliers excluded, reliability scores) not surfaced on the public page. | P1 | Roadmap B9 — compliance-pack PDF; per-day audit card. |
| P10 | Periodic review | partial | Charter on `/methodology` mandates quarterly Committee review of 90 days of research output. | First review not yet executed (due ~2026-07-29). No template defined. | P1 | Define `docs/research/reviews/<period>.md` template before the first review. |

## C. Quality of the Methodology

| # | Principle | CTI status | Evidence today | Specific gap | Priority | Owner / Action |
|---|---|---|---|---|---|---|
| P11 | Content of the methodology | compliant | `/methodology` publishes formula, eligibility, outlier filter, quorum, reliability floor, universe; `PUBLISHED_METHODOLOGY` is open-source. | None substantive. | — | Maintain. Re-render any change as a single PR that updates page + constant + version row. |
| P12 | Changes to the methodology | compliant in design, untested | 30-day public-notice procedure on `/methodology` Steps 1–4; `methodology_changes` table; CODEOWNERS gates hard-limit files; methodology lock test. | No change has yet been processed end-to-end. | P1 | Resolved automatically the first time a v1.x change runs through the procedure. Until then, document the dry-run plan in a proposal. |
| P13 | Transition (cessation) | gap | None. | No written cessation policy. CTI has obvious cessation triggers (NVIDIA EOLs a generation, providers stop publishing prices, scraper sources collapse) that need a documented response. | P1 | Proposal `proposals/<date>-cessation-policy.md`: trigger indicators, public-notice period, data-availability commitment to legacy users. |
| P14 | Submitter Code of Conduct | n/a | Inputs are scraped, not submitted. No Submitters in the LIBOR sense. | Non-applicability not yet documented as such. | — | One-paragraph note on `/methodology` declaring P14 n/a with reasoning. |
| P15 | Internal controls over data collection | partial | Zod schema validation, dead-letter event, automatic outlier flagging, reliability decay, `system_events` audit trail (RLS-locked, service-role-only writes), 010 RLS hardening. | Audit log is not hash-chained / signed. No documented retention policy. | P1 | (a) Document retention policy (≥ 5 years per IOSCO). (b) Investigate hash-chained signing of `system_events` rows — research-note territory first, then proposal. |

## D. Accountability

| # | Principle | CTI status | Evidence today | Specific gap | Priority | Owner / Action |
|---|---|---|---|---|---|---|
| P16 | Complaints procedures | gap | None. | No complaints process. | P0 | Public email + 30-day-response SLA published on `/methodology`. |
| P17 | Audits | partial | Data retained: `price_snapshots`, `index_values_daily`, `system_events` are permanent and version-stamped. | No external audit (Big Four or equivalent) yet engaged. PITR not enabled (Supabase free tier). | P2 | (a) Roadmap C13 — Supabase Pro for PITR. (b) External audit engagement deferred until ≥ 12 months of data — set calendar reminder for 2027-04-29. |
| P18 | Audit trail | partial | `methodology_versions` and `methodology_changes` log methodology decisions; `index_values_daily.methodology_version` stamps every published value; per-snapshot `is_outlier` and `provider_reliability_score` retained. | No durable record of *Committee deliberations* — minutes that explain why a methodology change was approved or rejected. | P1 | `docs/committee-minutes/` directory; commit-on-decision discipline; proposal template's "Committee deliberation prompt" already feeds into this. |
| P19 | Cooperation with regulatory authorities | n/a until regulated | CTI is not an ESMA-registered or FCA-supervised benchmark today. | Non-applicability not yet documented. | — | One-paragraph note on `/methodology` stating regulatory status and the conditional commitment. |

---

## Rolling priority queue (P0 → P2)

Ordered by effort × leverage. P0 first, then P1, with the dependent items grouped.

**P0 (do these before any external "we are IOSCO-aligned" claim):**
1. P3 / P5 — Conflict-of-interest disclosure + single-administrator declaration on `/methodology`. *Half-day docs work.* **← next session's natural deliverable now that P7/P8 are merged.**
2. P1 — Name the founding Committee member (Roadmap B7). *Five-minute UPDATE.*
3. P16 — Publish complaints email + SLA on `/methodology`. *Half-day docs work, dependent on email mailbox.*
4. ~~P7 + P8 — Proposal for the `/methodology` "published-quote benchmark" self-classification + data-input hierarchy subsection.~~ **MERGED 2026-12-03** — [`proposals/2026-12-03-published-quote-classification.md`](../proposals/2026-12-03-published-quote-classification.md). Follow-up `/methodology` edit PR pending @CarlosGalindo2807 review; P8 row flips to `compliant` on that PR's merge, P7 row stays `partial / defensibly disclosed` pending Tracks B & C.

**P1 (do these before audit-readiness conversation):**
5. P2 — Third-party dependency map.
6. P4 — Control-framework document mapping each control to a principle.
7. ~~P8 — Hierarchy-of-data-inputs subsection on `/methodology`.~~ **MERGED** as Addition 2 of the 2026-12-03 proposal above (bundled with P0 item 4).
8. P9 — Per-day audit card / compliance-pack PDF (Roadmap B9).
9. P10 — Quarterly-review template (before 2026-07-29).
10. P12 — Dry-run methodology change procedure proposal (uses an inert v1.0.1 docs-only bump as the test case).
11. P13 — Cessation policy proposal.
12. P14 — Document P14 n/a on `/methodology`.
13. P15 — Retention policy doc; hash-chained `system_events` research note.
14. P18 — `committee-minutes/` directory + commit discipline.
15. P19 — Document P19 n/a on `/methodology`.

**P2 (long tail, registration-phase):**
16. P17 — Supabase Pro for PITR (Roadmap C13); external audit engagement at the 12-month mark.

---

## How to maintain this file

This is a *living document*. Update in place when:
- A `compliant` row's evidence file moves or changes — update the cell.
- A `partial` or `gap` row gets closed by a merged PR — change status, add merged PR link, update the priority queue.
- A new principle interpretation is published by IOSCO (e.g. an updated guidance document) — update the row's principle text and reassess.
- The benchmark itself materially changes — IOSCO compliance is per-version; if v1.x ships, the matrix needs a per-version review.

When updating, change the "Latest revision" date at the top of the file and add
a one-line entry below describing the change. Do **not** date-stamp this file's
filename — it should always be the current state of the matrix.

### Loop guard for the index-architect weekly routine

Before opening a new proposal, **also check open PRs** via `gh pr list --state open --search "index-architect"`, not just `docs/research/proposals/` on `main`. A proposal PR that has been opened but not merged does **not** appear in the proposals directory on `main`, so a naive re-read of this file's priority queue will re-pick the same top P0 target forever. Between 2026-11-02 and 2026-12-03, the routine opened 10 consecutive weekly PRs proposing substantively the same P7 + P8 self-classification + hierarchy edit (`#51`, `#52`, `#53`, `#55`, `#56`, `#57`, `#59`, `#60`; plus the closed `#54`). If the top P0 item in the priority queue already has an open, unmerged proposal PR by this routine against it, **skip it and work the next P0** — the next P0 after P7/P8 is **P3 + P5** (COI disclosure + single-administrator acknowledgment on `/methodology`), then **P1** (Committee member naming — one-line SQL / docs edit, Roadmap B7), then **P16** (complaints email + SLA, pending a public mailbox).

### Revision log

- **2026-05-10** — Initial population. 19 rows × 4 categories. 5 rows P0, 11 rows P1, 1 row P2, 2 rows n/a. One row each (P11, P6) `compliant`. (index-architect first run.)
- **2026-05-12** — P7 row rewritten after [`notes/2026-05-12-listings-vs-transactions-iosco-p7.md`](../notes/2026-05-12-listings-vs-transactions-iosco-p7.md): inputs reclassified as firm executable quotes (≈ BMR "committed quotes"), three-track response mapped (A: self-classify + hierarchy on `/methodology` — P0, needs proposal; B: invoice anchor + reconciliation — P1, infra; C: scaled quorum — P1, methodology-class). P8 action bundled into the same `/methodology` proposal. Priority-queue P0 item 4 updated from "write the research note" to "write the proposal". (index-architect third run.)
- **2026-12-03** — Track A proposal landed: [`proposals/2026-12-03-published-quote-classification.md`](../proposals/2026-12-03-published-quote-classification.md). Specifies exact `/methodology` text for the "Data input classification" subsection (Addition 1 — closes P7's docs gap, honest BMR Art 11(1)(c) classification) and the "Hierarchy of data inputs" subsection (Addition 2 — closes P8). Does not change the formula, any constant, any published value, or the methodology lock test. Priority-queue P0 item 4 moves from "proposal pending" to "merged — follow-up `/methodology` edit PR pending @CarlosGalindo2807". P1 queue item 7 (P8 hierarchy subsection) marked merged. On merge of the follow-up `/methodology` edit PR: P8 status will flip `partial` → `compliant`; P7 status will stay `partial / structurally weak` but gain "defensibly disclosed" sub-label, with Tracks B & C as the remaining open sub-items. (index-architect fourth run.)
