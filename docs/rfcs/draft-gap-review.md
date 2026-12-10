# Joint provisional-draft gap review

2026-10-15. Read-only synthesis of project evidence and R03–R08 candidates, with one
recommended next scope. This is not an architecture decision, implementation completion,
experiment result or G1/G2/G3 approval. R08's actual review is recorded in
[R08 review](R08-review.md); its status must not be inferred from this inventory.

## What is present and what remains

| Area | Repository evidence | Material gap |
| --- | --- | --- |
| R01 principles | ADR/threat/risk material; no dedicated RFC candidate | Consolidated terminology, sensitivity/guarantees, core/adapter contract; Q01/Q13/Q15 remain |
| R02 identity/discovery | E03 PASS19 and research; no dedicated RFC candidate | Enrollment/pins/TOFU, exact device/delivery mapping and continuity; E03 alone does not supply this contract |
| [R03 envelope](R03-encrypted-envelope.md) | Provisional review, 45 abstract cases | Source recipient/pin/role/context gaps; final carrier/schema/limits and E02/E04 evidence |
| [R04 commitments](R04-document-commitments.md) | Provisional review, 36 abstract cases | Original/blob mapping, immutable snapshots and multi-file assembly; no general received-byte implementation |
| [R05 attachments](R05-attachment-profiles.md) | Provisional review, 40 abstract cases; scoped E05 PASS25 | Normative full tuple/producer compatibility, encrypted-size binding, durable nonce and qualified retrieval/auth/privacy |
| [R06 receipts](R06-receipts-and-delivery-state.md) | Provisional review, 29 abstract cases | Exact schema/authority/action/causal contracts and durable sink/restore evidence; E08/E09/E12 |
| [R07 lifecycle](R07-keys-and-authority-lifecycle.md) | Provisional review, 24 abstract cases | Exact authority/delivery/freshness/recovery grammar and selected signer qualification; E13/E14 |
| [R08 extensions](R08-private-capabilities-and-extensions.md) | Candidate and 20 abstract cases | Exact bootstrap/offer/response/extension/cache grammar, independent negotiation and privacy evidence |

R03–R08 give six qualified candidates, not a complete or adopted R01–R08 series.
Case counts are descriptions, not passing tests. E01 PASS140/E02 PARTIAL22/E03 PASS19/
E05 PASS25 remain historical scoped evidence; E04/E06 remain NOT EXECUTED. Five blockers
Q01/Q08/Q13/Q15/Q27 and all other canonical Q classifications remain unchanged.

## Recommended next task — R03 recipient-count discrepancy

Choose one small source gap before expanding documents or browser infrastructure:
prepare a separately scoped **experimental recipient-validation remediation**, beginning
with the missing-value `p` extraction discrepancy preserved in [R03 review](R03-review.md).
This task is proposed here; no implementation or check of its expected behavior ran.

SOURCE: [JS adapter](../../experiments/shared/transport.mjs) counts all tags whose first
cell is `p`. [Rust adapter](../../experiments/shared/rust/src/main.rs) `peers()` filters
those tags then `filter_map`s the second cell as a string, dropping a missing value.
The string-tag-shaped input `[["p", B], ["p"]]` can therefore produce different extracted
recipient counts. This is a source finding, not a new signed-wire acceptance failure.
Both earlier review and this inspection distinguish non-string cells (earlier shape
failure) and empty-string cells (counted by both). Do not invent broader divergence.

| Input pin | SHA256 |
| --- | --- |
| Historical JS adapter | `0c6f43c1f17b6b898b05cebb72f43dfacf19cfbb2203bbd2d4c7676abf39fb18` |
| Historical Rust adapter | `95e05dde513e57d5e32830e8639632f34627bb34239c7e5916096fd3686edcba` |

Bounded plan for the next task:

1. Keep original experiment sources/results and their workflow-baseline hashes intact.
   Place the clearly labeled remediation variant and focused regression artifacts in a
   new experimental location; do not relabel or overwrite historical PASS records.
2. Have an implementer correct counting of every named `p` before value extraction in
   the experimental variant, preserving earlier shape checks. Scope only this discrepancy;
   extra-cell policy, local role/pin/context API changes and the rest of R03 remain open.
3. Independently check a valid single peer, valid peer plus missing-value `p`, bare `p`,
   empty-string second cell and earlier non-string rejection. Retain baseline/remediation
   inputs and results. A pure extraction check proves only extraction behavior; it must
   not be described as a signed/full-transport acceptance counterexample or conformance.
4. QA and security inspect the actual delta and test scope. If full transport behavior
   needs new crypto/wire fixtures, separate that experiment scope before executing it.
   Do not resume E02 browser work or run E04/E06 through an incomplete prerequisite.

Acceptance: same named-tag count and intended scoped rejection for the missing-value
duplicate, retained valid single-peer behavior, exact artifact provenance, preserved
negative evidence and independent review. No production SDK, authority implementation,
new kind/NIP, external service, real key/data or PR/publication is part of this proposal.
Runtime checks are future work, not authorized by this document itself. The Product
Owner's delegated coordination authority remains; required technical gates still apply.

R01/R02 and the larger schema/authority/profile/mapping gaps remain in the backlog.
This small remediation cannot close any architecture blocker or promote E02/E04/E06.
Ordinary clients need not implement NBDP semantics; preserve E02 PARTIAL honestly.
