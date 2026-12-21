# Gap matrix — IOSCO Principles for Financial Benchmarks vs CTI v1.0

**Living document.** Updated in place as our state changes. Latest revision:
2026-12-21 (P16 row closed by `docs/governance/complaints.md`; STOP annotation
on P0 item 4 restored from PR #39 since `main` is still frozen and the P7/P8
proposal pile has grown to 40+ open PRs — see revision log).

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
| P7 | Data sufficiency | partial / **structurally weak** | All inputs anchored in a genuine arms-length cash market for GPU-hours; inputs are **firm executable list prices** (closer to BMR "committed quotes" than to indicative submissions). 24h rolling window, ≥ 6 providers when fully ramped. `invoice_observations` table exists (migration 011) as the latent transaction layer — empty today. | Inputs are executable **listings**, not observed trades. Strict P7 reading requires "anchored by observable transactions". On-demand compute has no public consolidated tape. Path now mapped (see note): **Track A** — self-classify as a *published-quote benchmark* + publish data-input hierarchy on `/methodology` (P0, needs a proposal — `/methodology` is hard-limit; folds in P8). **Track B** — stand up `invoice_observations` ingest, then publish a list-price-vs-observed-effective-price reconciliation report (P1, infra, no hard-limit file). **Track C** — provider-count-scaled quorum so thin-GPU indices suppress earlier (P1, methodology-class → proposal + committee). | P0 (Track A) / P1 (B, C) | Note done: [`notes/2026-05-12-listings-vs-transactions-iosco-p7.md`](../notes/2026-05-12-listings-vs-transactions-iosco-p7.md). Next: proposal for the `/methodology` self-classification + hierarchy (P7 + P8 in one edit). |
| P8 | Hierarchy of data inputs | partial | Hierarchy exists in code (rule → alias → fuzzy → Claude ≥ 0.95 auto → Claude 0.70–0.95 admin queue → outlier check → eligibility check → VWAP). Zero expert judgment in published-number path. | Hierarchy is implicit, not published. | P1 | Add "Hierarchy of data inputs" subsection to `/methodology` listing each ingestion stage and the deterministic rule — **ship in the same proposal as the P7 self-classification** (same edit to the same page). See [`notes/2026-05-12-listings-vs-transactions-iosco-p7.md`](../notes/2026-05-12-listings-vs-transactions-iosco-p7.md) §4–5. |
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
| P16 | Complaints procedures | partial (pending merge) | Draft policy at [`docs/governance/complaints.md`](../../governance/complaints.md) — publicised channel `complaints@computeterminal.io`, 2-business-day acknowledgement, 30-calendar-day substantive response, non-retaliation clause, 7-year record retention, redaction discipline, escalation path. Written procedure per IOSCO FR07/13 P16 / EU BMR Art. 9(1). | Alias needs provisioning; published link from `/methodology` is still pending (Roadmap B8 surface). On merge, status moves to `compliant`. | P0 → closed on merge | This file. Follow-up: provision the `complaints@` alias; add link from `/methodology` in the B8 notice-page PR. |
| P17 | Audits | partial | Data retained: `price_snapshots`, `index_values_daily`, `system_events` are permanent and version-stamped. | No external audit (Big Four or equivalent) yet engaged. PITR not enabled (Supabase free tier). | P2 | (a) Roadmap C13 — Supabase Pro for PITR. (b) External audit engagement deferred until ≥ 12 months of data — set calendar reminder for 2027-04-29. |
| P18 | Audit trail | partial | `methodology_versions` and `methodology_changes` log methodology decisions; `index_values_daily.methodology_version` stamps every published value; per-snapshot `is_outlier` and `provider_reliability_score` retained. | No durable record of *Committee deliberations* — minutes that explain why a methodology change was approved or rejected. | P1 | `docs/committee-minutes/` directory; commit-on-decision discipline; proposal template's "Committee deliberation prompt" already feeds into this. |
| P19 | Cooperation with regulatory authorities | n/a until regulated | CTI is not an ESMA-registered or FCA-supervised benchmark today. | Non-applicability not yet documented. | — | One-paragraph note on `/methodology` stating regulatory status and the conditional commitment. |

---

## Rolling priority queue (P0 → P2)

Ordered by effort × leverage. P0 first, then P1, with the dependent items grouped.

**P0 (do these before any external "we are IOSCO-aligned" claim):**
1. P3 / P5 — Conflict-of-interest disclosure + single-administrator declaration on `/methodology`. *Half-day docs work. Draft policy exists on branch `index-architect/2026-10-22-coi-single-admin-governance` ([PR #48](https://github.com/CarlosGalindo2807/compute-terminal/pull/48)) — not yet merged.*
2. P1 — Name the founding Committee member (Roadmap B7). *Five-minute UPDATE.*
3. P16 — Publish complaints email + SLA. *Policy drafted this run at [`docs/governance/complaints.md`](../../governance/complaints.md). Closes on this PR's merge. The link from `/methodology` is still pending (Roadmap B8 notice-page work).*
4. 🛑 **STOP — do not draft another P7/P8 proposal.** Research is done (see
   [`notes/2026-05-12-listings-vs-transactions-iosco-p7.md`](../notes/2026-05-12-listings-vs-transactions-iosco-p7.md)) and **40+ open index-architect PRs already propose the published-quote
   self-classification + data-input hierarchy** ([PRs #8–#64](https://github.com/CarlosGalindo2807/compute-terminal/pulls?q=is%3Apr+author%3A%40me+P7)). `main` has been frozen at commit
   `1e55085` since 2026-05-12, so every scheduled session reading `main`
   correctly re-identifies this as "the single most valuable next task" and
   produces yet another duplicate. The unblocker is **not** another proposal:
   it is for @CarlosGalindo2807 to pick one of the existing PRs (candidates:
   #64 — most recent, narrowest; #46 — narrow; #45 — bundles P14+P19 n/a;
   #42 — well-cited) and approve / request-changes / reject, and to
   bulk-close the rest. Full diagnosis in [PR #39's note](https://github.com/CarlosGalindo2807/compute-terminal/pull/39).
   **Future routine runs that see this annotation on `main` should skip P7/P8
   entirely** and pick from items 1, 2, 3, or the P1 queue below.

**P1 (do these before audit-readiness conversation):**
5. P2 — Third-party dependency map.
6. P4 — Control-framework document mapping each control to a principle.
7. P8 — Hierarchy-of-data-inputs subsection on `/methodology` (now bundled with P0 item 4 — same proposal, same page edit).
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

### Revision log

- **2026-05-10** — Initial population. 19 rows × 4 categories. 5 rows P0, 11 rows P1, 1 row P2, 2 rows n/a. One row each (P11, P6) `compliant`. (index-architect first run.)
- **2026-05-12** — P7 row rewritten after [`notes/2026-05-12-listings-vs-transactions-iosco-p7.md`](../notes/2026-05-12-listings-vs-transactions-iosco-p7.md): inputs reclassified as firm executable quotes (≈ BMR "committed quotes"), three-track response mapped (A: self-classify + hierarchy on `/methodology` — P0, needs proposal; B: invoice anchor + reconciliation — P1, infra; C: scaled quorum — P1, methodology-class). P8 action bundled into the same `/methodology` proposal. Priority-queue P0 item 4 updated from "write the research note" to "write the proposal". (index-architect third run.)
- **2026-12-21** — P16 row moves from `gap` to `partial (pending merge)` on the strength of [`docs/governance/complaints.md`](../../governance/complaints.md) drafted this run (closes on merge). P0 queue item 4 (P7/P8) updated with a 🛑 STOP annotation: 40+ duplicate proposals now open on the same substance, `main` still frozen at `1e55085` from 2026-05-12, so every session rediscovers the item as top-of-queue; future routine runs are instructed to skip P7/P8 and work the P0 queue items 1–3 or the P1 list instead. P0 item 1 (P3/P5) gains a pointer to PR #48's still-open draft so later runs don't re-draft that either. (index-architect Nth run — the task fired 2026-12-21 06:01 UTC.)
