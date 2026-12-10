# Invoices and credit notes: remaining owner requirements

Date:2026-10-17. **WORKSHEET — CLASS SELECTION ALREADY ANSWERED; NO SUITABILITY APPROVAL.**

The owner selected G0 assessment B for invoices and credit notes in [the actual target record](../decisions/G0-invoices-credit-notes-target.md), then [included IBAN and ordinary contact details](../decisions/G0-bank-contact-data-clarification.md). [The independently reviewed scope](invoices-credit-notes-scope.md) is the technical input. Do not ask the owner to select the classes again. The earlier wider B examples do not restore purchase orders/delivery notes.

## Concrete information still needed for the selected assessment

| Requirement | Proposed assessment basis or concrete alternatives | Owner-specific information still missing |
| --- | --- | --- |
| Business fields | Company/document identifiers, issuer/counterparty, line descriptions/quantities, values/currencies/tax assertions/dates and qualified credit-to-invoice references are proposed assessment inputs | Confirm any necessary additions or exclusions; no entire real document is automatically classified safe. |
| IBAN | OWNER_SELECTED_TARGET_CONTENT when present; earlier proposed exclusion superseded | Do not reask inclusion. Representation, validation and change handling remain technical profile work; receipt never authorizes payment, refund or beneficiary replacement. |
| Other banking information/payment instructions | UNRESOLVED beyond IBAN | Broader banking/action requirements remain unanswered; credentials are not implicitly included. |
| Ordinary document contact information | OWNER_SELECTED_TARGET_CONTENT when present: names, postal addresses, phone/email | Do not reask inclusion. Actual access/recipient trust and disclosure consequences remain requirements. |
| Other personal/sensitive information | UNRESOLVED beyond ordinary contact details | Any additional categories or exclusions remain unspecified; contact support is not a blanket personal-data scope. |
| Original versus supporting files | Core preserves opaque exact original bytes; additional material needs distinct roles/content classification | Required original representations and supporting attachment categories, if any. No blanket attachment permission or format selection follows. |
| Intended actions | Recommended first assessment concerns exchange, exact-byte validation and explicitly scoped receipt assertions | Any intended accounting/import/approval/refund/payment integration is a separate action requirement with unresolved authority/effect gates, not a consequence of document receipt. |
| Devices and plaintext/signing components | Only actual authorized components may receive their required plaintext/keys; no custody vendor is selected | Who operates devices and signing, whether a remote signer/operator participates, and which components may see plaintext. Do not send keys or credentials. |
| Recipients and copies | Intended recipients can retain/disclose received material; transport does not enforce their honesty or erase copies | Who may receive complete documents and what downstream handling the use case expects. Expectations are requirements, not implemented enforcement. |
| Unacceptable consequences | Examples for classification: exposure of negotiated prices, customer relationships, personal data or payment details; unauthorized business decisions remain a separate threat/control concern | Concrete information or business consequences that make a use case unsuitable, and any stronger protection objective. Examples are not owner-accepted harm or a claim of safety. |

All unanswered items remain OWNER_UNSPECIFIED. Proposed handling is not an owner-approved allowlist or evidence of protection. No real data is needed to answer; categories and hypothetical descriptions suffice. No default is selected by elapsed time or technical delegation.

The settled no-mandatory-FS/PCS and historical-ciphertext exposure decision, H7/R10 experimental objective and parallel-device requirement remain inputs. This worksheet does not ask the owner to approve those same decisions again. If the intended use requires a property absent from the baseline, record that mismatch rather than silently claiming suitability or changing architecture.

## Follow-up status: earlier question partially answered

The previous question is partially answered: IBAN and ordinary contact details are included. Do not issue it again unchanged. Remaining questions, if needed for the next suitability assessment, concern other content/attachments, actual device/signer/recipient access and concrete unacceptable consequences; no new follow-up is issued by this update.

These are missing business requirements for the next specific G0 suitability assessment, not a request to reapprove technical work or permission to process real data. Until answered, continue bounded technical alternatives and synthetic descriptions; make no permitted-use/suitability conclusion. The whole project is not declared blocked.

Canonical E02 PARTIAL22, E04/E06 mandatory dependencies and Q01/Q08/Q13/Q15/Q27 BLOCKER remain. No schema/profile/crypto/NIP/kind adoption, experiment, SDK, production use or publication follows. Independent delta review of this changed worksheet remains required; this update issues no new question.
