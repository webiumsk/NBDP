# Invoice/credit-note paper mapping: opaque originals

Date:2026-10-17. **PAPER GAP ASSESSMENT ONLY — ALL IC CASES NOT_EXECUTED.**
The coordinator follows the minimal opaque-original recommendation in [the reviewed technical options](invoices-credit-notes-profile-options.md) for this paper mapping only. Its local technical alternatives do not change the already selected G0 assessment target B or conditional transport Option B. No wire/business profile is adopted.

## Mapping to the twelve requirements descriptions

The source descriptions remain exactly [IC01–IC12](invoices-credit-notes-scope.md). Each row below names needed information and an unresolved design condition, not a serialized field, computed outcome, new state/error code or runtime result. All processing effects remain outside this assessment.

| Case | Information the future business profile must supply | Current paper finding / prerequisite |
| --- | --- | --- |
| IC01 class scope | Authenticated class declaration, provenance and binding to exact original bytes | Owner selected invoices/credit notes; core opaque bytes do not establish machine-readable class. Declaration origin/encoding/location OPEN. |
| IC02 original differences | Exact original octets, commitment/count and authoritative representation role | R04 preservation requirement exists; no invoice-original byte vector/acquisition check executed here. Parsed/visual equality cannot replace exact-byte comparison. |
| IC03 candidate credit relationship | Authenticated context/author/recipient, business issuer/delegation and qualified original identity/revision/commitment | Original bytes alone expose no graph. Target/declaration/profile/authority qualifiers OPEN; a match is a candidate relationship, not an authorized economic action. |
| IC04 partial credit | Exact target components, allocation assertions, value/currency/sign/precision rules | Missing allocation/arithmetic rules prevent a completeness judgment. No cancellation or residual is inferred. |
| IC05 multiple/concurrent credits | Distinct document/operation identities, complete assertions, causal/authority and consistency requirements | Preserve all candidates; duplicate-by-amount, timestamp winners or blind summation have no reviewed basis. R06/R07 parallel authority remains open. |
| IC06 credit before original | Required target qualifiers and bounded retained reference provenance | No guessed original or automatic retrieval. Late evidence may support re-evaluation only under exact future mapping/retention rules. |
| IC07 copies/replay | Immutable operation identity, incoming/archive roles and durable consumer comparison history | Core copy distinctions do not prove durable idempotency. Crash/restore or missing history must remain uncertain before effects; E09/R06 dependencies open. |
| IC08 changed same-ID content | Operation/document/revision scope, exact authenticated declarations and reference relationship | R04 conflict requirements apply; no overwrite/revision winner or inference that a credit is merely an invoice revision. Exact profile conflict comparison OPEN. |
| IC09 wrong scope/authority | Qualified business issuer/peer/context, device grants/revocation/freshness and target provenance | Printed IDs, matching bytes and valid signatures cannot establish organizational/action authority. Revoked or uncertain authorization cannot become an authorized effect. R07 contract/evidence open. |
| IC10 financial ambiguity | Exact value encoding, currency comparison, sign convention, scale/rounding and total/allocation semantics | No numeric transformation or validation outcome computed. Business-profile rules OPEN; no universal currency precision or fiscal/legal rule inferred. |
| IC11 required multiple references | Complete target set, exact per-target qualifiers and allocations under the chosen profile | Cardinality/support not selected; no first-target shortcut, silent omission, universal multiple-reference ban or current-envelope extension. |
| IC12 selected and unclassified content | Selected IBAN/contact content plus remaining field/attachment scope, plaintext access, recipient trust and action boundaries | IBAN and ordinary contact details are included by [owner clarification](../decisions/G0-bank-contact-data-clarification.md). Other banking/personal content, free text and attachments remain separate questions. Opaque transport grants no payment, beneficiary-change, render or fetch authority. |

## Result of this paper assessment

The minimal path preserves format-neutral original documents while exposing a necessary next contract: trustworthy machine-readable class/reference interpretation bound to exact bytes. The existing closed lab envelope supplies no adopted invoice/credit-reference extension; opaque bytes and transport authentication alone cannot satisfy that contract. No interpretation syntax/location, extraction library, format validator or new envelope key is selected.

This is a documented design gap, not a failed or passed experiment. R03 parser/crypto evidence remains its own source-bound laboratory evidence; it proves none of these twelve business scenarios. Actual invoice acquisition/interpretation, original-file verification, durable replay, issuer/action authority and economic effects remain unexecuted dependencies.

The concrete [owner worksheet](invoices-credit-notes-owner-input.md) requests remaining document content, intended uses/trust and unacceptable disclosure consequences for the next specific G0 suitability assessment. Technical syntax/reference alternatives can be developed independently, but no intended-use suitability claim follows while those requirements are unknown. Classes/no-FS-history/H7R10/parallel choices are already settled and are not reasked.

E02 stays PARTIAL22; E04/E06 mandatory prerequisites and Q01/Q08/Q13/Q15/Q27 BLOCKER remain. No G0/G1, business/real-data/SDK/production approval, experiment, new NIP/kind, commit or publication is implied.
