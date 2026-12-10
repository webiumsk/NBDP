# NBDP provisional RFC candidates

These documents are proposed contracts for independent review. Uppercase requirements
describe candidate behavior; they do not adopt a wire specification, change a NIP,
authorize an SDK or certify a current implementation. The [ADR](../../adr/0001-transport-selection.md),
[risk register](../research/architecture-risk-register.md), [project state](../PROJECT_STATE.md)
and [roadmap](../ROADMAP.md) retain their gates.

| Candidate | Scope | Case descriptions | Review |
| --- | --- | --- | --- |
| [R01 principles/terminology](R01-principles-and-terminology.md) | Core/adapter independence, identity/byte/operation/evidence terms and conditional guarantees | [Abstract NOT_EXECUTED cases](R01-cases.json) | [Independent review](R01-review.md) |
| [R02 identity/discovery](R02-identity-and-discovery.md) | Raw-key enrollment, pin/alias boundaries, signed inboxes, freshness/conflicts and separate routing/network/authority scope | [Abstract NOT_EXECUTED cases](R02-cases.json) | [Independent review](R02-review.md) |
| [R03 encrypted envelope](R03-encrypted-envelope.md) | Validation, local role/pin inputs, recipient tags and archive attribution | [Abstract NOT_EXECUTED cases](R03-negative-cases.json) | [Independent source/design review](R03-review.md) |
| [R04 document commitments](R04-document-commitments.md) | Exact bytes, scoped identifiers, revisions/conflicts and file-correlation boundaries | [Abstract NOT_EXECUTED cases](R04-cases.json) | [Independent source/design review](R04-review.md) |
| [R05 attachment profiles](R05-attachment-profiles.md) | Complete crypto alternatives, fresh encryption versus stored copies, byte verification and bounded retrieval/auth/privacy | [Abstract NOT_EXECUTED cases](R05-cases.json) | [Independent source/design review](R05-review.md) |
| [R06 receipts and delivery state](R06-receipts-and-delivery-state.md) | Scoped assertions, unknown outcomes, parallel conflicts and durable replay/effect boundaries | [Abstract NOT_EXECUTED cases](R06-cases.json) | [Independent review](R06-review.md) |
| [R07 keys and authority lifecycle](R07-keys-and-authority-lifecycle.md) | Custody, signer intent/sessions, device authority, rotation/recovery and archive boundaries | [Abstract NOT_EXECUTED cases](R07-cases.json) | [Independent review](R07-review.md) |
| [R08 private capabilities/extensions](R08-private-capabilities-and-extensions.md) | Known bootstrap, scoped immutable offers, policy/extension/cache/privacy boundaries | [Abstract NOT_EXECUTED cases](R08-cases.json) | [Independent review](R08-review.md) |

Case descriptions are not signed wire fixtures or executed conformance evidence.
E02 PARTIAL does not prevent qualified drafting; E04/E06 prerequisites remain intact.
The [joint gap review](draft-gap-review.md) is a historical inventory before R01/R02
drafting and recipient remediation. All eight candidates are now present with independent
provisional reviews. Exact normative contracts and implementation/evidence gates remain
open; a complete candidate inventory is not an adopted series. Current next work is
recorded in [project state](../PROJECT_STATE.md) and [roadmap](../ROADMAP.md).

## Publication scope

By Product Owner decision of 2026-12-08 this directory is published without its evidence
and without the R03 adoption decision records. Not published, and retained unchanged in
the coordinator workspace: everything under `docs/rfcs/evidence/`, the linked files under
`experiments/remediations/r03-*/`, and `R03-scoped-adoption-decision.md`,
`R03-scoped-adoption-decision.json` and `R03-tag-minimum-adoption.md`. Relative links to
those paths in the R03 documents therefore do not resolve in this repository. The
published documents are otherwise byte-for-byte as reviewed; recorded hashes of
unpublished files cannot be checked from this repository.
