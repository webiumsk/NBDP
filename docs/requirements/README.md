# Current product requirements

The active product priority is delivery of an already issued invoice to its counterparty, as recorded in the [project state](../PROJECT_STATE.md#where-the-project-stands) and specified by the [minimal delivery contract](invoice-delivery-contract.md), following the latest explicit owner clarification. Credit notes use the same delivery path. IBAN and ordinary contact data are document contents.

Earlier [scope inventory](invoices-credit-notes-scope.md), [profile alternatives](invoices-credit-notes-profile-options.md) and [paper mapping](invoices-credit-notes-paper-mapping.md) remain background design inputs. Their economic interpretation work and [owner worksheet](invoices-credit-notes-owner-input.md) are not the immediate delivery work queue or prerequisites for useful delivery design. The earlier payment discussion is superseded; no payment subsystem is requested.

Original reviewed artifacts and historical review pins remain intact. Canonical experiment, architecture, security and SDK gates remain as recorded in PROJECT_STATE/ROADMAP and the active delivery document.

The [minimal delivery contract](invoice-delivery-contract.md) now specifies proposed sender/receiver durability, duplicate handling and technical receipts. Independent QA/security accepted its corrected design text; all 14 future acceptance descriptions remain NOT_EXECUTED. Exact encoding and mapping remain the next technical task.

The [exact draft delivery/receipt encoding and whole-original mapping](invoice-delivery-wire-proposal.md) now has independent QA/security proposal-only acceptance. It includes closed message tables, hypothetical JSON illustrations and twelve NOT_EXECUTED acceptance descriptions. Existing lab schemas and canonical gates remain unchanged.

The [manual invoice/credit-note approval proposal](invoice-approval-proposal.md) adds a separate proposed business review layer: pending, approved, rejected and conflict. It leaves technical delivery/receipt v1 unchanged. Independent QA/security accepted the corrected design only; twelve scenarios remain NOT_EXECUTED and exact operational authority remains open.

The [combined conformance plan](invoice-conformance-plan.md), [20 symbolic descriptions](invoice-conformance-descriptions.json) and [local adapter contracts](invoice-local-adapters.md) now have independent QA/security design-input acceptance. They specify proposed permissions, durability, release/recovery and fault observations for future independent implementations. All cases remain NOT_EXECUTED; no prototype/runtime release follows.

**Publication scope (2026-12-08).** By Product Owner decision `invoice-delivery-mvp.md` and
the evidence under `docs/decisions/evidence/g0-*` are retained in the coordinator workspace
and not published; links to them do not resolve in this repository. The delivery objective
is restated in the [project state](../PROJECT_STATE.md) and specified by the
[minimal delivery contract](invoice-delivery-contract.md).

**Review status (reconciled 2026-12-09).** The acceptance statements in this index come
from coordinator records dated 2026-10-17, held back with the evidence under
`docs/decisions/evidence/` (`invoice-delivery-contract/`, `invoice-delivery-wire/`,
`invoice-approval/`, `invoice-conformance-adapters/`, `g0-invoices-credit-notes/`,
`g0-bank-contact-clarification/`). According to those records, separate QA and security
sessions accepted the delivery contract, the wire proposal and the approval proposal as
proposal text only, each after one correction round, and accepted the conformance plan,
its 20 descriptions and the adapter contracts as design input only. The scope and the
owner worksheet were first accepted as drafts; their versions changed by the IBAN/contact
clarification were covered by a later delta review of that clarification. Each record pins
the reviewed file by SHA-256, and the current files match those pins.

The documents themselves still say that independent review "is pending", "is next" or
"remains required". Their authors wrote those sentences before the review, and the pinned
bytes were not edited afterwards; they describe the state at authoring. Acceptance here
means reviewers found the corrected text consistent. It is not adoption, and no acceptance
description (14 contract, 12 wire, 12 approval, 20 combined) has been executed: all remain
NOT_EXECUTED. The review records are not published, so these statements cannot be checked
from this repository.
