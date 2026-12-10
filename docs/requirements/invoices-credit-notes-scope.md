# Invoices and credit notes: proposed assessment requirements

Date: 2026-10-17. **OWNER-SELECTED ASSESSMENT CLASSES; PROPOSED REQUIREMENTS — NOT A PRODUCTION PROFILE.**
The owner's class-selection instruction was “B. Sústreďme sa na faktúry a dobropisy”: select permitted-use assessment target B, narrowed to invoices and credit notes.
A later [owner clarification](../decisions/G0-bank-contact-data-clarification.md) includes IBAN and ordinary invoice/credit-note contact details in the intended content scope. Support these when present; this does not require every document to contain every field, declare legal obligations or approve production use.
This is not renewed approval of transport Option B, a field-level allowlist, a finding that all invoices are safe, permission for real data, or whole-G0/G1/SDK approval.
The coordinator owns the separate [target record](../decisions/G0-invoices-credit-notes-target.md); this requirements draft allocates no new PO/Q/E/G identifier.
Document author owns this file only. Independent QA/security review is pending; no self-approval, implementation, experiment, business validation or legal/standard-conformance finding is asserted.
The [actual initial scope-security assessment](../decisions/evidence/g0-invoices-credit-notes/initial-scope-security-assessment.json) permits bounded drafting with owner unknowns explicit; it is not acceptance of this subsequently authored file.

## Status and scope boundary

| Subject | Status | Consequence |
| --- | --- | --- |
| Invoices and credit notes | OWNER_SELECTED assessment classes | Focus the next requirements/suitability work on these two classes only. |
| Purchase orders, delivery notes and other document classes | OUTSIDE_FIRST_TARGET | Earlier brief examples do not widen this selection. The generic protocol can remain format-neutral. |
| Document content families | OWNER_SELECTED for IBAN and ordinary contact details; PROPOSED / UNRESOLVED elsewhere | Support the selected content when present; attachment scope, other fields and data-instance suitability remain separate. |
| Unacceptable content/metadata disclosure consequences | OWNER_UNSPECIFIED | Do not infer acceptable harm from the word “business”, parser tests or baseline risk acceptance. |
| Intended endpoint, signer and recipient trust | OWNER_UNSPECIFIED | No particular custody environment, service/operator or onward-disclosure policy is selected. |
| Business profile, representation and interpretation | TECHNICAL_PROPOSAL_REQUIRED | No invoice syntax, canonicalizer, business opcode, wire field or schema is adopted here. |

[PO-002](../decisions/PRODUCT_OWNER_DECISIONS_2026-10-11.md#po-002) already accepts no mandatory baseline FS/PCS and relevant historical-ciphertext exposure; do not ask that same choice again. PO-003 H=7/R=10 remains an experimental objective; PO-004 parallel authorized devices remains required.
Use the [reviewed G0 brief](../decisions/G0-permitted-use-execution-brief.md) with its [final evidence addendum](../decisions/G0-permitted-use-final-evidence.md) as historical context. This later class selection supersedes its wider class examples, not its threat/evidence limits.
Operator-visible routing/activity, accessible endpoint/signer plaintext and recipient onward disclosure remain separate concerns. A passive observer of uncompromised authenticated TLS does not automatically see application JSON, p-tags or AUTH keys.

## Field classification matrix — proposed, not an approved allowlist

All rows require a later explicit business profile and suitability review. “Private” below is a proposed handling requirement, not evidence of implemented protection or an assertion of low sensitivity.
Preserve original document bytes even when an adapter extracts proposed fields; never rewrite the source to remove unclassified content and keep claiming the original commitment.

| Field/data family | Proposed treatment for this target | Unresolved classification/consequences |
| --- | --- | --- |
| Company names and company identifiers | PROPOSED private participant declarations | Which identifier forms/classes are needed; identifiers do not bind a transport key to an organization or establish authority. |
| Invoice/credit-note identifiers and type | PROPOSED private scoped document declarations | Exact issuer/namespace/uniqueness rules; a printed number or bare string is not a globally unique operation/document ID. |
| Issuer and counterparty declarations | PROPOSED private business parties, separate from actual authenticated author/intended peer | Required fields and R02/R07 mapping/delegation; consequences of relationship disclosure remain OWNER_UNSPECIFIED. |
| Product/service descriptions, line IDs, quantities and units | PROPOSED private business content | Permitted detail, proprietary/personal content and extraction bounds; no implicit permission for embedded executable or arbitrary free text. |
| Amounts and currencies | PROPOSED private exact values under a named future profile | Decimal representation, scale, sign, rounding, totals and currency comparison are UNRESOLVED; no approximate arithmetic, conversion or inferred economic meaning. |
| Tax-related labels, rates and amounts | PROPOSED private asserted document fields | Required representation and consistency checks are UNRESOLVED; authentication/extraction establishes no tax, jurisdiction or statutory correctness. |
| Issue, supply, due and reference dates | PROPOSED private assertions | Exact representation, meaning and ordering are UNRESOLVED; document dates and signer-controlled timestamps grant no authority or supersession. |
| IBAN in the document | OWNER_SELECTED_TARGET_CONTENT; proposed private handling within the authenticated document | Preserve/support IBAN when present. Exact representation/validation and change controls remain profile work; receipt confers no payment, refund or beneficiary-change authority. |
| Other bank details or payment instructions | UNRESOLVED beyond the selected IBAN content | Do not infer approval of all banking data, payment-initiation instructions or credentials from IBAN inclusion. |
| Ordinary contact names, postal addresses, phone numbers and email addresses in the document | OWNER_SELECTED_TARGET_CONTENT; proposed private handling | Preserve/support contact details when present, including personal contact details needed by the document. This selects content support, not every field's mandatory presence, authority or permission to disclose it to infrastructure operators. |
| Other personal or sensitive information unrelated to ordinary document contact details | UNRESOLVED | Contact inclusion is not a blanket selection of arbitrary personal/consumer records or other sensitive categories. |
| Free-text notes and references | UNRESOLVED; proposed bounded, non-executable treatment only | Can contain unclassified confidential/personal data or instructions; no hidden profile extension, URL fetch, signer action or authority from text. |
| Attachments and embedded media | UNRESOLVED per attachment role/type/content | Separate supporting material versus complete original document; R04/R05 mapping/bytes/retrieval and content classification remain required. No blanket attachment allowlist. |
| Credentials, passwords, private signing/encryption keys and recovery seeds as document content | PROPOSED_EXCLUDED_CONTENT | Do not silently accept these because carried in an invoice/note/attachment. Protocol/file keys remain protected implementation assets, not business-content permission. |
| Other sensitive or unclassified material | UNRESOLVED; outside proposed initial allowlist | Owner exclusions may be broader. Do not declare a whole document safe from its title, MIME type or the presence of some proposed fields. |

The owner selected two classes and explicitly included IBAN and ordinary contact details. Their earlier proposed exclusion is superseded. Other field policies, attachments, actual trust and unacceptable harms remain unresolved where not answered. Preserve complete original bytes: do not strip selected content to fit the older proposal. Content selection is not a suitability conclusion or permission for real-data processing.

## Proposed identity and reference graph — conceptual, no wire allocation

The [R01 identity separation](../rfcs/R01-principles-and-terminology.md#p03--separate-bytes-identities-revisions-and-copies), [R04](../rfcs/R04-document-commitments.md), [R06](../rfcs/R06-receipts-and-delivery-state.md) and [R07](../rfcs/R07-keys-and-authority-lifecycle.md) remain the cross-RFC constraints. Their provisional contracts are not silently adopted by this requirements file.
The format-neutral core preserves opaque original bytes, authenticated declarations and exact commitment/count domains. A separately reviewed business-profile adapter interprets invoice/credit-note content; no particular document format, accounting service, vendor or central registry is mandatory.
Conceptually retain separate immutable declarations for an invoice and each credit note, with each declaration's authenticated profile/context/author/intended peer, operation identity, document identity/revision and exact original commitment/count.
A proposed credit relationship refers to unambiguous invoice declaration(s) within the applicable authenticated namespace, including the exact target revision/commitment qualifiers required by the eventual profile. These are comparison requirements, not a new serialized tuple, signed object, digest framing or wire reference field.
Keep claimed business issuer/counterparty, actual transport author, intended recipient and qualified device authority distinct. Same company text, document number, digest, URL or possession of bytes alone cannot resolve the relationship or grant correction authority.

| Distinction/scenario | Proposed assessment behavior; exact business profile still open |
| --- | --- |
| Economic correction versus document revision | A credit note is its own declaration and proposed economic relationship, not an in-place rewrite, higher revision, cancellation or replacement of the invoice. Revision of a credit-note document is another distinct relationship requiring reviewed rules. |
| Operation versus copy | Incoming delivery, sender archive and fresh outer wrapping of the same immutable operation are observations/copies; do not create another credit or incoming effect. A new operation referencing the same document bytes is not automatically the same business event. |
| Partial credit | Preserve the asserted target and affected components/amounts without assuming full cancellation. Exact allocation, permitted quantities and residual computation are profile decisions; no balance is computed by core transport. |
| Several credits for one invoice | Preserve all distinct declarations and their references. Do not collapse them by invoice number, sum them blindly, choose a timestamp winner or infer that repeated amounts are duplicates. Concurrent inconsistent claims remain unresolved. |
| Missing original or out-of-order arrival | Retain bounded pending/unmatched reference evidence; a later exact target may permit re-evaluation. No automatic fetch, context inference, posting or fabricated original is allowed. |
| Duplicate, replay or fresh wrap | Exact duplicate evidence can add provenance without a second effect. Durable idempotency and crash/restore comparison history remain R06/Q12/Q13 work, not proven by local matching. |
| Conflicting references or same-identity changed content | Preserve competing declarations. Same scoped operation ID with changed authenticated content is an R04 conflict; incompatible claims to one document revision are not repaired by overwriting either. |
| Wrong issuer/peer/context | Do not bind a matching printed identifier across authenticated namespaces. Required issuer/delegation/counterparty authority depends on the reviewed R07/business profile; no automatic assumption that equal company labels or signer keys supply it. |
| Currency, sign or precision ambiguity | Preserve exact asserted values/bytes; keep interpretation unresolved until the selected profile specifies comparison/allocation/rounding. No silent sign inversion, floating-point rounding, currency conversion or netting. |
| Profile-required multiple references | Require the complete unambiguous reference set and per-target allocation/qualifiers specified by that profile; missing/duplicate/conflicting targets remain pending/refused for interpretation. Do not choose the first target, invent a single-reference restriction or add fields to the current closed lab envelope. |

A credit-note relationship does not automatically cancel an invoice, discharge an obligation, post an accounting entry, net balances, pay/refund funds or establish any tax/legal outcome. These would require separately specified authorized business actions and consumer-domain policies.
R06 technical receive/download/integrity/format assertions remain distinct from business decisions and real effects. Successful transport, a matched archive, a receipt or a document-type label is insufficient for any of those actions.
The existing lab schema has no adopted invoice-credit reference extension. Relationship evidence might eventually reside in a selected opaque document/profile or another reviewed application representation; that choice remains OPEN. No new field, opcode, event kind, NIP or adopted schema is created here.

## Bounded acceptance descriptions — all NOT_EXECUTED

These12 local labels are documentation cases, not canonical E/Q IDs, signed vectors, computed hashes, implemented states or runtime results. Opaque commitment labels denote hypothetical equality only.

| ID | Proposed input condition | Required assessment description |
| --- | --- | --- |
| IC01 | Invoice, credit note, purchase order and delivery note supplied as class examples | Only the first two are OWNER_SELECTED assessment targets; format-neutral core is not redefined to reject all other classes. Field approval remains separate. |
| IC02 | Parsed-equivalent originals differ in whitespace, Unicode spelling or byte encoding | Preserve both exact byte/length/commitment declarations; no normalization/re-serialization-based equality or changed-source verification claim. |
| IC03 | Credit note names an exact retained invoice declaration with matching authenticated scope and qualified issuer mapping | Describe a candidate relationship only, contingent on reviewed profile/authority checks; no automatic economic or external effect. |
| IC04 | Credit note asserts a partial correction against an invoice with several line items | Retain the affected-target/allocation assertions; full cancellation and computed remainder are not inferred. Missing allocation rules remain explicit. |
| IC05 | Several distinct credits, including conflicting concurrent corrections, refer to one invoice | Preserve each declaration; do not merge duplicates by amount or resolve contradictions by arrival/time/revision. Required business consistency policy remains open. |
| IC06 | Credit arrives before its original; later a matching or unrelated original arrives | Retain bounded pending evidence; only exact qualified target evidence may resolve attribution. No guessed match, automatic retrieval or fabricated original. |
| IC07 | Exact credit operation repeats through another wrap and a sender archive | Preserve copy/role provenance; no second logical credit or incoming effect. No durable/global exactly-once claim follows. |
| IC08 | Same scoped operation ID has changed credit content; another credit claims a changed document revision | Preserve R04 same-operation conflict separately from document revision and economic-correction relationships; higher revision does not win automatically. |
| IC09 | Matching invoice number but wrong authenticated issuer/peer/context, or missing required delegation | Keep relationship unmatched/pending/refused as the eventual profile specifies; names/keys/byte equality alone grant no business authority. |
| IC10 | Credit/invoice differ in currency, sign convention or decimal precision | Preserve assertions without silent conversion/sign repair/rounding; interpretation cannot pass without the exact selected profile rules. |
| IC11 | A selected future profile requires several invoice references; one is missing, duplicated or conflicting | Do not select the first convenient original or drop references. Record unresolved complete-set/allocation semantics without inventing a wire extension. |
| IC12 | Invoice or credit note includes IBAN/contact data alongside arbitrary notes or an unclassified attachment | IBAN and ordinary contact details are selected target content when present. Other banking/personal content, notes and attachments require their own classification. No content grants payment, beneficiary-change, URL access or executable rendering authority. |

## Next technical steps and genuine remaining owner inputs

1. Independently review this scope against R01/R04/R06/R07 and the selected G0 target; coordinator records actual findings and target provenance. No outcome is assumed here.
2. Technical editors draft exact business-profile alternatives for issuer/document/reference namespace, revisions versus corrections, reference cardinality/allocation and amount/currency/sign/precision rules; compare them against the unchanged generic core and authority boundaries. Profile choice needs explicit review, not an invented parser or schema.
3. Develop the R04/R07 conceptual identity/authority and R06 assertion/action prerequisites using synthetic descriptions; isolate any later implementation/experiment scope and its required evidence. No automatic test or build follows from these steps.
4. Prepare a concrete field/exclusion and trust/harm worksheet for the owner using this narrowed target. The remaining OWNER_UNSPECIFIED inputs are exact permitted/excluded fields and attachment classes, unacceptable disclosure/relationship harms, trusted endpoint/signer/recipient roles and intended business uses/actions. Do not infer these from the short class-selection answer.

The class choice and inclusion of IBAN/ordinary contact details are now answered and should not be reasked. The accepted no-FS/history risk, H7/R10 and parallel-device choices are also not reopened. Owner input about intended consequences is needed before a specific suitability claim, not before all disjoint synthetic technical drafting.
No security suitability, G0 closure, invoice business validity, tax/legal/standard compliance, operational availability or production readiness is established by this file or prior parser evidence.
Canonical E01 PASS140, E02 PARTIAL22, E03 PASS19, E05 PASS25; E04/E06 NOT_EXECUTED. E04 requires E01+E02 PASS; E06 additionally E05 PASS and a reviewed attachment profile. Ordinary chat noninterpretation is not a new failure; no dependency is waived.
Q01/Q08/Q13/Q15/Q27 remain BLOCKER; conditional transport Option B, vendor/Satflux independence, no baseline FS/PCS and parallel authorized devices remain. No SDK, production/real-data use, new cryptography/NIP/kind, experiment, commit or publication is authorized.
