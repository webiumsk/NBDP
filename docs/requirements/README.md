# Current product requirements

The active product priority is [delivery of an already issued invoice to its counterparty](invoice-delivery-mvp.md), following the latest explicit owner clarification. Credit notes use the same delivery path. IBAN and ordinary contact data are document contents.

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
