# Invoice and credit-note business-profile options

Date: 2026-10-17. **CONCEPTUAL OPTIONS — NONE ADOPTED OR IMPLEMENTED BY THIS DOCUMENT.**
Basis: updated [assessment requirements](invoices-credit-notes-scope.md), SHA256 `81585f52bd40a87a46f39f8eb328cebe5f195acb9f145783033ff3a94df4f731`, and provisional [R04](../rfcs/R04-document-commitments.md), [R06](../rfcs/R06-receipts-and-delivery-state.md), [R07](../rfcs/R07-keys-and-authority-lifecycle.md).
Owner-selected classes are invoices and credit notes only; [IBAN and ordinary contact details are included content](../decisions/G0-bank-contact-data-clarification.md). The core stays format-neutral and vendor-independent.

## Three conceptual alternatives

| Alternative | Candidate interpretation model | Missing contract / cost |
| --- | --- | --- |
| A: opaque originals plus explicit interpretation | Preserve original bytes and commitment/count. A future profile supplies authenticated, scoped class/reference interpretation bound to those bytes. | Opaque bytes expose no machine-readable credit graph. Declaration origin, encoding, authentication and authority remain OPEN; filenames, media types and caller assertions cannot substitute. |
| B: linked original, structured and rendered representations | Preserve separate commitments/counts and roles for original, machine and display material; bind each to the intended document/revision. | Needs member roles/order, authority and disagreement rules. Visual similarity is not byte equality; rendering is not automatically authoritative. R04 mapping/R05 verification remain open. |
| C: optional structured-syntax-specific profile | A selected syntax/profile and validator interpret class, references and arithmetic; retain original bytes and validation provenance. Never mandatory core syntax. | Needs exact syntax/version, validator options, extraction bounds and supported semantics. None is selected; no external standard conformance or business authority follows. |

**Recommendation: A for the first paper assessment only.** It minimizes mapping assumptions and exposes missing declarations; it selects no wire profile or implemented machine processing.
B/C remain alternatives, with no automatic migration/equivalence. Never modify/re-serialize originals while claiming their original commitment.

## Minimum complete candidate contract for any later profile

These proposed obligations add no envelope fields. Every applicable item needs exact reviewed semantics before an alternative is complete.

| Contract subject | Required future specification |
| --- | --- |
| Class and declaration provenance | Identify invoice/credit note unambiguously; specify declaration origin, exact-byte binding and authenticated issuer. Define missing/unsupported/contradictory interpretation; hints alone cannot identify class. |
| Authenticated scope and business parties | Bind profile/version, actual author, intended recipient and context; distinguish business parties from keys. Specify R02/R07 enrollment/delegation/action prerequisites; no organization inference or context borrowed from URLs/caller. |
| Operation, document and revision | Separate immutable operation, scoped document/revision, exact original commitment/count and copies. Define comparison qualifiers; no digest-only business deduplication or revision/time winner. |
| Credit targets and cardinality | Specify cardinalities and exact target identity/revision/commitment qualifiers. Preserve the complete set. Multiple references need a complete reviewed mapping, not a universal ban; missing/ambiguous/conflicting targets remain unresolved. |
| Per-target allocation | Specify affected components, allocation identity and consistency checks per target. Distinguish partial/multiple credits and document revision; never pick the first invoice, drop references or merge distinct credits. |
| Values and arithmetic | Specify amount encoding, currency comparison, sign, precision/scale, rounding, line allocation and total checks before arithmetic. These are profile choices, not tax rules; no silent conversion/sign repair, approximate matching or assumed residual. |
| Representation roles and equality | Specify authoritative original and structured/rendered/auxiliary roles with commitments/counts. Define checked mappings and preserve mismatches; no fuzzy matching, normalization, visual equality or unreviewed canonicalization. |
| State, authority and effects | Specify bounded missing/out-of-order handling, duplicate/conflict/replay provenance and R06/R07 prerequisites. Reference matches cause no automatic posting, cancellation, netting, payment/refund or beneficiary change, and prove no truth, consent or tax/legal outcome. |

Declaration location/encoding remains OPEN in all options. The closed lab envelope has no invoice/credit-reference extension; no field, opcode, grammar, kind, NIP, signature scheme or digest framing is added.
Unknown required semantics cannot become business success. URL access, execution/rendering, signer calls and effects need separate reviewed authorization/safety.

## Minimum viable assessment and evidence limits

Use paper/synthetic descriptions and existing source-bound R03 evidence only. No new parser, validator, fixture, crypto operation, test or runtime is authorized now.
Map A on paper to the12 NOT_EXECUTED requirements cases; record needed and undefined declarations. Missing targets, wrong scope/issuer, replay/copy, revision/conflict and partial/multiple allocation remain unresolved without all required qualifiers.
Pinned transport evidence covers its authentication/byte subset, not invoice semantics, document acquisition, durability, issuer authority or business-profile conformance. Preserve exact lineage; no pooled/wider-source claim follows.
Any later implementation/runtime needs separately scoped exact bytes/profile, independent review and evidence. R04 identity/multi-file mapping, R05 attachment/byte/retrieval, R06 replay/assertion/effect and R07 enrollment/authority gates remain.
Canonical E02 remains PARTIAL22; E04 requires E01+E02 PASS and E06 also E05 PASS plus a reviewed attachment profile. No prerequisite is bypassed or canonical result promoted by choosing a paper path.

## Technical recommendations versus owner requirements

Technical editors can recommend A and draft provenance, scoped identity/reference, mapping and arithmetic alternatives. Reviewable design choices need no new routine owner approval; they grant no implementation permission.
Owner-specific permitted/excluded fields and attachments, concrete unacceptable disclosure/misuse consequences, actual endpoint/signer/recipient trust and intended business uses remain necessary before a corresponding G0 suitability claim. The already selected classes, no-FS/history risk, H7/R10 objective and parallel-device requirement are not being reasked.
No option is adopted here. G0/G1/SDK/production remain ungranted; Q01/Q08/Q13/Q15/Q27 remain BLOCKER. No new Q/E identifier, error/state code, architecture decision, experiment or publication is allocated.
