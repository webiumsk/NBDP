# NBDP project state

Updated 2026-12-10. Coordinator handoff: the previous coordinator session (Codex) ended on
2026-12-06; this state was rebuilt on 2026-12-08 from the working tree, the local copy of
GitHub `main` and the canonical experiment records. The previous state text is preserved
byte-for-byte as local history file `docs/PROJECT_STATE.history-20261208-r7.md` (SHA-256
`c9cfd618aa38d87da578f95bb3f464830f6bcaed71a1c6da297c1510b3415d4c`), which continues the
older chain (`r6` back to `r1`). The history chain is kept in the coordinator workspace and
is not published. Detailed per-run evidence is cited there; this document states only what
is needed to select the next task.

## Objective and authority

The objective is unchanged: complete the isolated E01–E06 transport evidence gate and
specify invoice and credit-note delivery over the conditionally approved Option B.

- **Product Owner decisions.** [PO-001–PO-006](decisions/PRODUCT_OWNER_DECISIONS_2026-10-11.md)
  approve direction and authorize isolated synthetic E01–E06 experiments and reviewable
  pull requests. The Product Owner also selected G0 assessment target B and clarified the
  invoice delivery objective (records linked below).
- **Previous coordinator decisions.** The R03 laboratory clause parts and the
  `transport-sub-evidence-v1` policy were adopted by the previous coordinator under a broad
  delegation recorded on 2026-10-17 in those documents. They are not PO-series decisions.
  The requirements documents were accepted by independent QA/security review as design
  input; the Product Owner has not approved them.
- **This handoff.** On 2026-12-08 the Product Owner instructed the new coordinator to take
  over the work and bring something to completion. Under that instruction the coordinator
  restored Git metadata and paused the E02 ordinary-client loop. Both are coordinator
  actions, disclosed below for Product Owner confirmation; neither is a Product Owner
  decision. The new coordinator does not rely on the October delegation for new approvals:
  decision gates go to the Product Owner.
- **Product Owner decisions since the handoff.** On 2026-12-08 the Product Owner limited
  publication to the specification core (see below). On 2026-12-10 the Product Owner merged
  the handoff PR [#5](https://github.com/webiumsk/NBDP/pull/5) and selected **option 1** for
  the E02 ordinary-client control: park the control and finish E04 and E06 under the
  existing `transport-sub-evidence-v1` policy. The Product Owner also asked the coordinator
  to start correcting the open finding on the invoice approval proposal.

## Where the project stands

NBDP is at the **research and specification stage**. No SDK or production implementation
exists or is approved.

| Area | Status | Source |
| --- | --- | --- |
| Architecture direction | Option B conditionally accepted, direction only | [ADR 0001](../adr/0001-transport-selection.md) |
| Product target | Deliver an already issued invoice or credit note to its counterparty; no payment subsystem | `docs/requirements/invoice-delivery-mvp.md` (local only), [delivery contract](requirements/invoice-delivery-contract.md) |
| RFC candidates R01–R08 | All eight drafted on 2026-10-15 with provisional independent reviews; none adopted | [RFC index](rfcs/README.md) |
| R03 laboratory clause parts | Five scoped parts recorded by the previous coordinator as local lab contract only (D01/D02/D04/D07 option A, D03-A) | `docs/rfcs/R03-scoped-adoption-decision.md`, `docs/rfcs/R03-tag-minimum-adoption.md` (local only); published reviews: [scoped adoption](rfcs/R03-scoped-adoption-review.md), [tag minimum](rfcs/R03-tag-minimum-review.md) |
| Invoice delivery requirements | Delivery contract, wire proposal, approval proposal, conformance plan and local adapters accepted by independent QA/security as design input; every acceptance case NOT_EXECUTED | [Requirements index](requirements/README.md) |
| G0 permitted use | Assessment target B (invoices and credit notes, including IBAN and ordinary contact data) selected by the Product Owner; threat model, suitability and Q01 remain open | [Target](decisions/G0-invoices-credit-notes-target.md), [content clarification](decisions/G0-bank-contact-data-clarification.md) |
| Transport evidence gate E01–E06 | Incomplete; see below | [Validation summary](research/experimental-validation-summary.md) |
| Blockers | Q01, Q08, Q13, Q15, Q27 remain BLOCKER | [Risk register](research/architecture-risk-register.md) |

### Canonical experiment records

The six canonical records in `experiments/results/` are identical to `main`.

| Experiment | Status | Checks | Canonical dependencies and note |
| --- | --- | --- | --- |
| E01 crypto and full validation | PASS | 140 passed | |
| E02 envelope exchange | **PARTIAL** | 22 passed, 0 failed | Mandatory ordinary-client (Amethyst) control not completed |
| E03 inbox discovery | PASS | 19 passed | |
| E04 frame limits | NOT EXECUTED | 0 | E01, E02; frozen fixture serializer and proposed limits |
| E05 attachment crypto | PASS | 25 passed | |
| E06 kind 15 exchange | NOT EXECUTED | 0 | E01, E02, E05; provisional R04/R05 correlation rules; reviewed attachment profile |

**E04 and E06 are not blocked by E02 alone.** The adopted
[`transport-sub-evidence-v1`](decisions/transport-sub-evidence-prerequisite-v1.md) policy
lets a named isolated E04 or E06 candidate satisfy its E02 edge with separately accepted
current-source transport sub-evidence. Under it, scoped overlays were accepted in late
October: an E04 frozen-consumer PARTIAL (132 JS/Rust processes each for primary and
independent QA, 156 whole matches) and E06 component and positive-path overlays. Their full
mandatory matrices then stalled on their own gaps, as recorded in the
[readiness index](research/transport-gate-readiness-2026-10-23.md): for E04, actual relay
caps, broader fixtures and measured resource ceilings; for E06, received-metadata authority,
the mandatory negative/order/duplicate scope and native qualification, with two real LOCAL
attempts failed. These overlays are not canonical results and promote nothing. A read-only
inventory on 2026-12-10 found that the E04 overlay (accepted 2026-10-18) involved no relay
and that its build and relay prerequisites no longer exist on this machine; the consequences
and the ordered steps are in the [roadmap](ROADMAP.md#e04-under-option-1).

## E02 ordinary-client control: parked by Product Owner decision

Most work from 2026-10-23 to 2026-12-06 went into the one missing E02 item: observing how
the pinned Amethyst client renders and retains NBDP kind 14 fixtures in an isolated Android
emulator. The outcome is negative and is recorded here without softening:

- **Qualified ordinary-client roles: 0 of 2. Accepted client exports: 0 of 5.** E02 is
  still PARTIAL22.
- More than twenty finite emulator attempts ran. The ten most recent real role attempts
  (2026-11-30 to 2026-12-06: run IDs `3317`, `437126`, `ca266`, `040a`, `c337`, `fb50`,
  `3a364`, `d91e`, `38c5`, `72e4`) all ended FAILED_UNQUALIFIED after 83–285 seconds of an
  1800-second allocation. Each consumed tuple is retired and must not be reused.
- By first recorded terminal condition, eight of those ten stopped on a condition raised by
  the laboratory's own relay guard and fixture stack (`QUEUED_CONTEXT_CHANGED`,
  `SERVICE_RECEIPT_CONTEXT_CHANGED` twice, `CURRENT_GUARD_CONTEXT_CHANGED` twice,
  `EOSE_PROVEN_UNRELATED_REQ_RECEIPT` twice, `SERVICE_RECEIPT_INCLUSIVE_DEADLINE`), one of
  them (`040a`) before the UI was reached; two stopped on GUI navigation. These are first
  recorded conditions, not established root causes. **No attempt reached fixture rendering.
  None demonstrated an incompatibility between Amethyst and the NBDP kind 14 carrier, and
  none demonstrated compatibility.**
- Each failure was followed by a new versioned guard, consumer and metadata generation and
  a full re-qualification before the next attempt (history r7 lists them). This loop has not
  converged.

**Product Owner decision, 2026-12-10: option 1.** The control is parked. No further
ordinary-client attempt is started under the previous method, and no simplified control
(option 2) is selected; it remains a possible separate item later. Canonical E02 stays
PARTIAL and the missing observation stays an open, tracked item: this is not a waiver, and
Q06, Q07, Q09 and Q24 stay open on ordinary-client compatibility. Work moves to the E04 and
then E06 full matrices under `transport-sub-evidence-v1` with every condition of that policy
kept. The options as presented and the coordinator's recommendation, which had no recorded
architect or security review, are in the
[roadmap](ROADMAP.md#decision-e02-ordinary-client-control).

## Repository and workspace

- **Git restored on 2026-12-08 (coordinator action).** The working tree's `.git` directory
  was empty. The coordinator replaced it with metadata cloned from `origin/main` at
  `7aa195ac57ba3a28bd5bd2356f11a6e9902e6633` (PR #4 merge). Earlier state texts said a
  clone or reinitialization was not authorized by that state; the restoration is therefore
  disclosed for Product Owner confirmation. It changed no working file (four tracked files
  differed from `main`, none was missing) and is reversible by removing `.git`.
- **Published on `main` by PR #5 (merged 2026-12-10), 64 files:** RFC candidates R01–R08 with cases
  and reviews, the invoice and credit-note requirements set, the G0 decision records, the
  transport sub-evidence policy and proposal, this state, the roadmap and two dated
  reconciliation notes. These existed only in the local working tree since 2026-10-15/18.
- **Publication scope (Product Owner decision, 2026-12-08).** The Product Owner limited the
  PR to the specification core. Held back, unchanged, in the coordinator workspace:
  the 15 state/roadmap history files; 65 evidence files that the published documents
  link to (`docs/rfcs/evidence/`, `docs/decisions/evidence/{g0-bank-contact-clarification,g0-invoices-credit-notes,transport-sub-evidence-policy}/`
  and 27 files under `experiments/remediations/r03-*/`); and four documents that quote
  unpublished Product Owner statements verbatim: `docs/requirements/invoice-delivery-mvp.md`,
  `docs/rfcs/R03-scoped-adoption-decision.md`, `docs/rfcs/R03-scoped-adoption-decision.json`
  and `docs/rfcs/R03-tag-minimum-adoption.md`. The complete 148-file set is retained on the
  unpublished local branch `docs/rfc-candidates-requirements-and-handoff-20261208`.
- **Local only, not published and not reviewed by this handoff:**

  | Path | Untracked files | Size | Content |
  | --- | --- | --- | --- |
  | `docs/decisions/evidence/` | 84,710 | 2.8 GiB | E02/E06 run, review and custody records after PR #4 |
  | `experiments/prototypes/` | 8,425 | 199 MiB | Versioned guard/consumer/producer source generations |
  | `experiments/remediations/` | 3,380 | 119 MiB | Raw R03 remediation runs, including the 27 review and source files the RFC documents link to |
  | `docs/rfcs/evidence/` | 35 | 1.7 MiB | R03 readiness, decision and adoption records and preserved initial versions |
  | `docs/PROJECT_STATE.history-*`, `docs/ROADMAP.history-*` | 15 | 0.8 MiB | Previous coordinator state and roadmap texts, r1–r7 |
  | `experiments/e02-validation/final-integration-r1…r14` | 33 | 0.5 MiB | Unfinished E02 integration binders |
  | `docs/decisions/e02-*-2026110[56]/` | 38 | 0.6 MiB | E02 design records |
  | `.e02-interpreter-env-r1/` | 2 | 32 MiB | Private Python interpreter copy used by the E02 lab |

  They are retained untouched. To keep `git status` readable, their exact current paths are
  listed in the local, unversioned `.git/info/exclude`; new untracked work still shows, and
  `git add -f <path>` publishes one of them. Whether to publish, archive or delete these
  sets is an open housekeeping decision for the Product Owner; nothing is deleted without
  explicit approval.
- **Links that do not resolve on GitHub.** Because of the publication scope, 67 relative
  links in 16 published documents point at held-back files: 57 from nine R03 documents
  under `docs/rfcs/` and 10 from R01, the G0 records, the sub-evidence policy and the
  requirements set. Those documents are published byte-for-byte as written, so the links
  were not rewritten; the [RFC index](rfcs/README.md) and the
  [requirements index](requirements/README.md) carry the same notice. Every other relative
  link in the published documents resolves.
- **Volatile prerequisites.** The Android SDK fixture, the Amethyst benchmark APK and the
  export-helper build inputs live under `/tmp/nbdp-e02-*` (about 5 GiB) and have been lost
  once before. The Rust adapter binary formerly under `/tmp/nbdp-005-rust-target` is gone
  and must be rebuilt before any canonical runner is used. The relay images
  `nbdp-005-strfry:4cd3cf6` and `nbdp-005-rs-relay:b5c1f64` were in the local Docker store
  on 2026-12-08 and are absent on 2026-12-10, as are the Rust toolchain, the Cargo cache and
  the Rust build image; all of them need network access to rebuild.
  The system disk had about 5.2 GiB free on 2026-12-08 and about 38 GiB free (92% used)
  when measured on 2026-12-10.

## Rules that remain in force

NBDP stays independent of Satflux. Option B is conditionally approved. The NIP-44 baseline
provides no forward secrecy or post-compromise security. Parallel multi-device decisions are
required. Q01, Q08, Q13, Q15 and Q27 remain blockers. No production SDK until the required
gates pass; no production deployment; no real user data or production keys; no automatic
merging; no new NIP or event kind without approval. The handoff changes no architecture
decision, no canonical experiment status and no blocker classification.

## Active work

| Work | Owner | Status / next action |
| --- | --- | --- |
| Handoff PR #5 | Product Owner | Merged 2026-12-10 |
| E02 ordinary-client control | Parked | Product Owner selected option 1 on 2026-12-10; canonical E02 stays PARTIAL |
| E04 full matrix | Coordinator, implementer, independent QA | Selected under option 1; see the roadmap for the next bounded steps |
| E06 full matrix | After E04 work is planned | Selected under option 1; not started |
| Invoice approval proposal: interim projection rule | Done as proposal text | Corrected 2026-12-10; independent QA and security ACCEPT after three rounds; open items in the [requirements index](requirements/README.md) |
| Local evidence housekeeping | Product Owner decision | Publish, archive or delete the local-only sets listed above |
