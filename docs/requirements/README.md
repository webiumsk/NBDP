# Current product requirements

The active product priority is delivery of an already issued invoice to its counterparty, as recorded in the [project state](../PROJECT_STATE.md#where-the-project-stands) and specified by the [minimal delivery contract](invoice-delivery-contract.md), following the latest explicit owner clarification. Credit notes use the same delivery path. IBAN and ordinary contact data are document contents.

Earlier [scope inventory](invoices-credit-notes-scope.md), [profile alternatives](invoices-credit-notes-profile-options.md) and [paper mapping](invoices-credit-notes-paper-mapping.md) remain background design inputs. Their economic interpretation work and [owner worksheet](invoices-credit-notes-owner-input.md) are not the immediate delivery work queue or prerequisites for useful delivery design. The earlier payment discussion is superseded; no payment subsystem is requested.

Original reviewed artifacts and historical review pins remain intact. Canonical experiment, architecture, security and SDK gates remain as recorded in PROJECT_STATE/ROADMAP and the active delivery document.

The [minimal delivery contract](invoice-delivery-contract.md) now specifies proposed sender/receiver durability, duplicate handling and technical receipts. Independent QA/security accepted its corrected design text; all 14 future acceptance descriptions remain NOT_EXECUTED. Exact encoding and mapping remain the next technical task.

The [exact draft delivery/receipt encoding and whole-original mapping](invoice-delivery-wire-proposal.md) now has independent QA/security proposal-only acceptance. It includes closed message tables, hypothetical JSON illustrations and twelve NOT_EXECUTED acceptance descriptions. Existing lab schemas and canonical gates remain unchanged.

The [manual invoice/credit-note approval proposal](invoice-approval-proposal.md) adds a separate proposed business review layer: pending, approved, rejected and conflict. It leaves technical delivery/receipt v1 unchanged. Independent QA/security accepted the corrected design only; twelve scenarios remain NOT_EXECUTED and exact operational authority remains open. On 2026-12-10 the proposal was corrected to define the interim projection while a decision node is withheld; see the review status below.

The [combined conformance plan](invoice-conformance-plan.md), [20 symbolic descriptions](invoice-conformance-descriptions.json) and [local adapter contracts](invoice-local-adapters.md) received independent QA/security design-input acceptance on 2026-10-17 and were changed on 2026-12-10 together with the approval proposal (review status below). They specify proposed permissions, durability, release/recovery and fault observations for future independent implementations. All cases remain NOT_EXECUTED; no prototype/runtime release follows.

**Publication scope (2026-12-08).** By Product Owner decision `invoice-delivery-mvp.md` and
the evidence under `docs/decisions/evidence/g0-*` are retained in the coordinator workspace
and not published; links to them do not resolve in this repository. The delivery objective
is restated in the [project state](../PROJECT_STATE.md) and specified by the
[minimal delivery contract](invoice-delivery-contract.md).

**Review status (reconciled 2026-12-09).** The acceptance statements in this index come
from coordinator records dated 2026-10-17, held back with the evidence under
`docs/decisions/evidence/` (`invoice-delivery-contract/`, `invoice-delivery-wire/`,
`invoice-approval/`, `invoice-conformance-adapters/`, `g0-invoices-credit-notes/`,
`g0-bank-contact-clarification/`, and for the 2026-12-10 correction
`invoice-approval-pending-rule/`). According to those records, separate QA and security
sessions accepted the delivery contract, the wire proposal and the approval proposal as
proposal text only, each after one correction round, and accepted the conformance plan,
its 20 descriptions and the adapter contracts as design input only. The scope and the
owner worksheet were first accepted as drafts; their versions changed by the IBAN/contact
clarification were covered by a later delta review of that clarification. Each record pins
the reviewed file by SHA-256. The current files match those pins except the four changed on
2026-12-10, which match the pins of that correction's review record.

**Interim projection correction (2026-12-10).** A review comment on PR #5 found that the
approval proposal did not say what the subject/action view shows while a decision node
cannot yet be used. The Product Owner asked for the correction. An architect session
authored it in the [approval proposal](invoice-approval-proposal.md) (section "Bounded
causal heads and conflict handling"), scenarios IC-11, IC-16 and IC-18 of the
[descriptions](invoice-conformance-descriptions.json), the
[adapter contracts](invoice-local-adapters.md) and the pins in the
[plan](invoice-conformance-plan.md). Separate QA and security sessions reviewed three
rounds: round 1 QA accept-with-corrections and security HOLD; round 2 both
accept-with-corrections; round 3 both ACCEPT, proposal text only, for approval proposal
SHA-256 `58d9a70b76efafb0ac2f1625cc9362f030e3ae96512fc49d81f0377beaea14f7`. All three
rounds, including the initial negative verdicts and each round's patch, are kept in the
held-back record.

The accepted rule is fail-closed and is not implementable as it stands. A withheld node is
never a head or superseder. A node that is ancestry-pending or of indeterminate
qualification, including every node of an issuer with a known revocation or hard grant
expiry, holds an otherwise approved or rejected view at pending with uncertainty when it
declares the opposite outcome. Such a hold can last indefinitely and peers cannot lift it.
The proposal's "Remaining gates and next action" lists what must be decided before any
implementation gate, chiefly by the R07 authority policy under Q15: historical validity of
decisions after revocation or expiry, an authorized release mechanism, and ancestor
re-delivery.

The final reviews recorded these further points as open, to be folded into the proposal at
its next edit (which needs new pins and a delta review):

- the evidence form and authority for an outright removal of qualification, which an
  ordinary revocation, a single device or an unauthenticated local policy edit must not
  reach;
- whether a renewed grant re-establishes qualification for a key with a known expiry or
  revocation, and that hard grant expiry, like revocation, leaves an issuer's past nodes
  able to hold a view;
- a decision arriving before its issuer's pin or mapping is configured is refused rather
  than retained, and re-classification after a local pin or context change is unstated;
- an issuer of indeterminate qualification can delay release of an already committed
  decision as well as its confirmation;
- no scenario covers hard grant expiry, the fall-back to pending when the only issuer is
  revoked or expires, two opposing hold-capable nodes, restart persistence of a hold or the
  node-bound counting rule;
- wording: APP08 should read "every such node"; one sentence on agreeing heads and one on
  confirmation invalidation are narrower than the rule; several terms carry more than one
  sense; the four files still carry their 2026-10-17 date.

The documents themselves still say that independent review "is pending", "is next" or
"remains required". Their authors wrote those sentences before review, and reviewed bytes
are not edited afterwards because the review records pin them; the sentences describe the
state at authoring. Acceptance here
means reviewers found the corrected text consistent. It is not adoption, and no acceptance
description (14 contract, 12 wire, 12 approval, 20 combined) has been executed: all remain
NOT_EXECUTED. The review records are not published, so these statements cannot be checked
from this repository.
