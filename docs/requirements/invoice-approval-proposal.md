# Invoice review: separate manual approval/rejection proposal

Date: 2026-10-17. **DESIGN PROPOSAL ONLY — NO WIRE, AUTHORITY OR SDK ADOPTION.**
This proposes the requested business review after delivery. It does not change [delivery encoding/technical receipts](invoice-delivery-wire-proposal.md) or the [durability contract](invoice-delivery-contract.md). Existing delivery v1 remains closed: `decision` is not added to its discriminator or schema.
Basis: [R06](../rfcs/R06-receipts-and-delivery-state.md), [R07](../rfcs/R07-keys-and-authority-lifecycle.md) and their [receipt](../rfcs/R06-review.md)/[authority](../rfcs/R07-review.md) reviews. This file authors no implementation, grant, signature, fixture, test or experiment; independent review of these bytes is pending.

## Orthogonal local views and manual prerequisites

Technical delivery and business review are independent: durable receive can coexist with pending review. Approval/rejection never repairs delivery evidence or proves present availability.
Local views are pending, approved, rejected or conflict with provenance/uncertainty, not transport codes. Default pending changes only through an explicit applicable manual decision.
No signature, download, integrity/format check, receipt, label, copied key or missing response causes approval. Rejection is no cancellation, payment/refund, posting, debt/tax determination or legal notice.
Local B reviews only verified, durably admitted exact originals; receipt publication to A need not have succeeded. No invoice-field calculation or economic credit graph is required.
Propose a LOCAL policy adapter returning authenticated reviewer principal, subject/action scope, policy/evidence revision and qualified review/resolution permissions separately. These are not wire grants; role labels, cached sessions or key possession supply no authority.
Bind the UI to the exact retained original, D/F identities and revision shown to that reviewer. Freeze their explicit approve/reject choice, optional reason and causal-input snapshot; recheck selected subject, authority and heads at commit. A changed version/head set invalidates confirmation rather than silently transferring the click to new content.

## Separate exact draft decision message

Recommend locally configured `NBDP/invoice-review-draft`, version1, type `decision`. Unknown protocols trigger no probing; unsupported versions/types/features refuse without fallback/replies. Neither delivery v1 nor `NBDP/experiment` is extended.
Use the delivery proposal's existing NIP44 v2/kind13/kind1059 transport and canonical unsigned kind14 rumor, exact single inner p, strict UTF8/scalar/duplicate-key/integer-token rules, H64,8KiB content,32-container depth and other event/input bounds. Actual from/to binds authenticated author/inner p; local role/pin/context checks precede downstream processing. No new kind, primitive, canonicalizer or composite hash.
The root has the eight common keys below plus mandatory `subject,action,outcome,parents`; `reason` is the ONLY optional root key. All other unknown/missing/null/type-substituted fields refuse. The nested delivery subject retains its unchanged exact schema.

| Field | Exact proposed type/value/binding |
| --- | --- |
| `protocol`, `version`, `type` | Strings `NBDP/invoice-review-draft`, `decision`, with integer1 version. |
| `id` | H64 stable logical decision identity, allocated once; immutable within authenticated issuer/recipient/context/subject/action namespace. Not the original delivery operation or a wrap ID. |
| `from`, `to`, `context` | H64 actual issuer, actual inner recipient and original delivery context. In the bounded direct illustration original A→B has review B→A. |
| `required` | Exactly empty array; any element is unsupported. |
| `subject` | Exact object `delivery_rumor,file_rumor,delivery`, identical to delivery receipt subject: both canonical original NIP01 rumor IDs and COMPLETE original delivery object. No truncated comparison. |
| `action` | Exactly string `invoice-review`; approve and reject belong to this SAME action/subject scope. |
| `outcome` | Exactly string `approve` or `reject`; no aliases, numeric substitution or implied business effect. |
| `parents` | Array of0..16 distinct H64 canonical REVIEW DECISION RUMOR IDs, in ascending ASCII order; no logical decision IDs or outer IDs. Input is not silently sorted/repaired. Semantics below. |
| `reason` | If present, string1..512 Unicode scalars AND<=2048 UTF8 bytes; no U+0000..U+001F/U+007F, trimming or normalization. Absence allowed for either outcome; empty/null is invalid. Private explanation, never executable instructions or an authority assertion. |

Compare the full subject against retained delivery evidence. Changed operation/revision, D/F identity, bytes/count/commitment or representation inherits no approval, regardless of matching filename, amount or other digest.
The delivery subject can describe either already selected original class; reviewing a credit note is independent of reviewing an invoice and supplies no economic linkage/correction. Both remain opaque originals to transport.
Existing NIP01 hashes the canonical review rumor. Its six fields stay immutable across retries/archive copies. Same `id` with changed claim/rumor is conflict; fresh wraps never create another decision.
Reasons stay encrypted; no reviewer/reason/IBAN/contact data in public tags, URLs or telemetry, or automatic invoice-field copying into reasons. Render text safely without executing markup, URLs or instructions.

## Local permission versus remote assertion

At B, ordinary `parents:[]` requires explicit per-subject `invoice-review` permission and manual confirmation. Nonempty parents mean explicit resolution/supersession and additionally require separately qualified review-resolution permission; ordinary review permission cannot silently obtain it.
Pinned B illustrates an endpoint, not employee/organization authority. A can display “B reports approved/rejected” for the exact subject, with no employee identity or organization-wide authority proof.
Promotion to an independently action-qualified business view requires an explicit reviewed local/R07 authority policy; its exact independent-device grant grammar, signing domain, administration, revocation and freshness are OPEN here. No authority is inferred from a grant name, signer session, copied secret or successful delivery.
Original sender A cannot self-approve B's review. A third device key cannot assert B's authority through this direct illustration; independent-device mapping requires the exact R07 extension before admission. Parallel authorized writers remain required; this is no single-active-device fallback or completed Q15 design.
Known revocation, forks, uncertain required freshness or incomplete authority history hold affected new decision/resolution admission and release. Backdated timestamps or cached grants cannot bypass known evidence. Preserve historical assertions without treating them as current permission; choose no fresh-authority duration here.

## Bounded causal heads and conflict handling

Use only authenticated, exactly subject/action-matched, action-qualified nodes with fully available qualified ancestry for the business projection. Remote unqualified endpoint assertions may be retained as such, never silently upgraded. Invalid/foreign same-ID input cannot reserve a business identity or poison an unrelated scope.
Propose <=64 nodes per subject/action and longest parent chain8 edges. Parents identify same-subject/action decisions. Missing parents/authority, self-reference, cycles, duplicates or overflow hold interpretation; never truncate heads/ancestry or evict history to manufacture approval.
Heads are eligible nodes not referenced by a later eligible decision. `parents:[]` adds an independent review head; it supersedes nothing. Compatible all-approve heads yield approved and all-reject heads rejected while retaining every issuer/decision identity. Opposing approve/reject heads yield conflict, not a timestamp/arrival/lexical-ID/revision winner or a count of business effects.
Emitter obligation: at manual confirmation/commit, a resolution's parents must equal ALL then-locally-known relevant heads, fit the16-parent bound, and satisfy separate resolver permission. A changed local snapshot invalidates that confirmation; an omitted known head prevents local release. This is an emitter/UI precondition, not an observer's proof of the emitter's knowledge.
Observer eligibility: evaluate saved/local and remote nodes by authenticated subject/action, complete qualified parent ancestry, resolver permission and graph bounds under the same explicit authority/history evidence and policy. Never admit/exclude a resolution by equality with the observer's arrival-time/current head set. Missing parents remain pending and are re-evaluated when available. An eligible resolution supersedes only its referenced ancestry; unreferenced independent heads remain in the graph.
A late incompatible head/resolution can reopen conflict without invalidating an earlier node merely because it arrived first. Derive causal maximal heads from the same eligible graph independently of arrival order. Recompute eligibility and projection consistently when authority/history evidence or policy changes; retain audit provenance rather than freezing revoked permissions or automatically undoing earlier effects. Hidden heads/revocations and the emitter's complete knowledge remain unprovable.
Bounds/restore/pruning uncertainty holds new positive business admission; absence is not a new decision. Compaction, wider cardinality and independent-device conflict authority need a reviewed extension.

## Durable manual intent, signing and recovery

Before signing/publishing, commit one immutable decision/audit intent containing exact displayed-original reference, full subject, reviewer identity, explicit choice/reason, local permission/policy evidence and selected heads/parents. Keep human identity/private audit separate from the public transport; it is not a new wire field or remote authority proof.
The commit must atomically serialize against the local subject/head/permission snapshot or provide equivalent reviewed recovery. If they changed during confirmation, require a new explicit review. No network/signer release precedes the commit; a click or volatile role check is not durable intent.
Use the selected existing signer only for the frozen intent. Verify returned author, IDs/signatures and embedded rumor fields exactly against it under R07, not a cached verification flag or broad signer-session permission. Substitution holds publication. Revalidate current release permission after signing where required.
Crash before commit creates no decision. After commit, recover the SAME ID/rumor/claim and audit, then retry only under the delivery proposal's finite durable attempt accounting; never reinterpret retry as another human decision. Missing/uncertain audit/history/signing result holds reconciliation, not blind regeneration or rewritten parents.
No decisions or reviews are generated automatically from duplicates, technical receipts, received decisions or errors. No receipt-for-receipt/review-notification loop, arbitrary reply, fetch, payment or posting follows. Multiple disconnected databases are not one atomicity/idempotency domain.

## Two structural illustrations — hypothetical NON-VECTORS

Member illustrations only, not serialized/schema vectors: S is the full subject; R1/R2 are canonical decision rumor IDs. No cryptographic material is generated.

| Illustration | Hypothetical frozen members | Narrow meaning |
| --- | --- | --- |
| Ordinary review | `subject=S, action="invoice-review", outcome="approve", parents=[]`, reason absent | Explicit manual B review, with local reviewer permission; remote A sees only the qualified scope of B's assertion. |
| Opposing-head resolution | `subject=S, action="invoice-review", outcome="reject", parents=[R1,R2], reason="Incorrect document"` | Requires both complete heads and qualified resolver permission; resolves that observed graph only, with no cancellation/payment or immunity to late heads. |

## Acceptance descriptions — all NOT_EXECUTED

| Case | Future condition | Required observation |
| --- | --- | --- |
| APP01 | Valid signature/download/technical receipt, no explicit reviewer decision | Business remains pending; technical delivery unchanged. No automatic approval. |
| APP02 | Authorized human confirms exact retained version and approve | Durable frozen local intent precedes signing; approved view only at its qualified scope. A records B-reported assertion without invented employee/company proof. |
| APP03 | Explicit reject with absent or bounded private reason | Same action scope yields rejected; no cancellation, refund, posting or public disclosure. |
| APP04 | Decision names another operation/revision/D/F or changed bytes/count/commitment | No approval inheritance or matching-view update for the original; preserve unmatched/conflict evidence. |
| APP05 | Compatible/opposing heads; approval P, resolver-authorized reject R with parents=[P], and independent approval H, in orders P/R/H and P/H/R | Saved/local and remote R have the same eligibility under identical retained evidence/policy; both orders derive maximal heads R,H and conflict. No arrival-time qualification, time/ID winner or duplicate external effect. |
| APP06 | Emitter omits a then-known head; observer lacks a parent/qualified resolver; concurrent resolution/late incompatible head or later authority evidence appears | Emitter confirmation/release fails for its omitted known head. Observer cannot prove that snapshot: qualify declared ancestry/permission, re-evaluate missing dependencies and preserve unreferenced heads. Recompute saved/remote nodes consistently; qualified late heads can reopen conflict. Ordinary reviewer cannot silently resolve. |
| APP07 | Missing/foreign parent, duplicate/cyclic reference or graph beyond16/64/8 bounds | Pending/refusal/uncertainty at the violated boundary; no truncated positive result or poisoned unrelated subject. |
| APP08 | Revoked/forked/freshness-uncertain issuer; signer session/cached role/copied key only | Hold business admission/release without inventing authority or a safe stale window. |
| APP09 | Crash before commit or after commit before send; duplicate/fresh wrap/archive | No precommit decision; postcommit recovery uses same immutable decision/audit without a second manual action or assumed cross-device atomicity. |
| APP10 | Displayed subject/heads change before commit or signer returns substituted fields | Invalidate confirmation/hold release; never attach the click to new content or accept an opaque signer success flag. |
| APP11 | Unknown protocol/version, extra/null field, invalid numeric/Unicode encoding or excessive/private reason | Strict bounded refusal/non-dispatch as applicable; no schema fallback, active interpretation or notification loop. |
| APP12 | A self-approves B's subject or third device asserts employee/org review without exact mapping | No B-qualified business status. Retain endpoint/unmatched evidence only; technical receipt remains orthogonal. |

## Remaining gates and next action

Independent QA/security review is next. Operational authority is not certified: exact R07 adapter/admin/grant/revocation/freshness, independent-device mapping and evidence remain missing. No invented token fills those gaps.
Q11/Q12/Q15 retain their classifications and canonical dependencies: E08 requires E01/E02 and a frozen R06 receipt/authority candidate (E06/E07 for attachment states); E09 requires E02/E08 plus validity/retention/idempotency contract; E12 requires E08/E09 and reviewed parallel authority/consumer scope with R06/R07 rules. No experiment is authorized here.
E02 remains PARTIAL22; E04/E06 NOT_EXECUTED and their PASS prerequisites unchanged. Q01/Q08/Q13/Q15/Q27 remain BLOCKER. Conditional transport Option B, no baseline FS/PCS, parallel devices and vendor independence persist. No whole G0/G1/SDK/production, new NIP/kind, legal guarantee, automatic financial effect, commit or publication follows.
