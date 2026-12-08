# Delivery of an issued invoice or credit note: minimal contract

Date: 2026-10-17. **DESIGN PROPOSAL — NOT AN ADOPTED WIRE PROFILE OR IMPLEMENTATION.**
Scope follows [invoice delivery MVP](invoice-delivery-mvp.md): deliver an already issued original to its intended counterparty, preserving exact bytes. Credit notes use the same opaque delivery path.
IBAN, payment instructions and contacts remain opaque original content. No field questionnaire, economic credit graph, invoice creation, payment, refund, accounting posting or tax interpretation is a prerequisite.
The core remains format-neutral, vendor-independent and independent of Satflux. This document allocates no serialized fields, status/error codes, hash algorithm, new profile/kind/NIP, signature grammar or SDK permission.
All “proposed” obligations below are candidate implementation requirements requiring exact encoding/mapping and independent review. No storage, delivery, receipt or crash-recovery behavior is claimed as already implemented.

## Source boundaries and terminology

Use [R02](../rfcs/R02-identity-and-discovery.md), the current [R03 limited lab revision](../rfcs/R03-encrypted-envelope-tag-minimum.md), [R04](../rfcs/R04-document-commitments.md), [R05](../rfcs/R05-attachment-profiles.md), [R06](../rfcs/R06-receipts-and-delivery-state.md) and [R07](../rfcs/R07-keys-and-authority-lifecycle.md).
Their [identity](../rfcs/R02-review.md), [lab integration](../rfcs/R03-tag-minimum-review.md), [document](../rfcs/R04-review.md), [attachment](../rfcs/R05-review.md), [receipt](../rfcs/R06-review.md) and [authority](../rfcs/R07-review.md) review notes preserve provisional/open gates; this proposal does not adopt them wholesale.
“Durable receive” means a named recipient implementation has committed the verified original and comparison records within its declared local persistence/recovery domain. It is not business acceptance or a retention SLA.
“Technical receipt” means an authenticated issuer assertion about that original subject, verified stage and named local domain. Authenticity does not prove the issuer is honest or that another device stored anything.
“Attempt” means one route/publication/retrieval/transmission observation. Attempts, document identity and logical delivery operation remain separate.

## Immutable delivery subject and comparison

Before sending, propose freezing a complete delivery declaration under the reviewed application profile. Its conceptual comparison components are:

| Component | Binding requirement |
| --- | --- |
| Profile/version and context | Exact recognized interpretation and authenticated scope; no caller/URL-inferred context, normalization or guessed fallback. |
| Sender, intended recipient and enrollment | Actual authenticated author/intended peer plus separately qualified R02/R07 contact/delivery mapping. A company label, alias, signer session or decryption ability is insufficient. |
| Logical operation | Stable identity in that authenticated namespace, identifying one immutable delivery declaration. Retrying does not allocate another operation or renew authority. |
| Document subject | Scoped document identity/revision, exact original-byte commitment and byte count, with the selected commitment domain/profile. Printed numbers are not global identities; a higher revision is not a winner. |
| Exact declaration | Retain authoritative rumor identity/content, ordered manifest and all immutable metadata needed by R04 comparison. Same original digest alone does not make changed metadata equivalent. |
| Representations | Bind each encrypted representation's commitment/count, complete selected R05 tuple and explicit mapping to the whole original. A locator or matching file hash alone is not that mapping. |

This list specifies comparisons, not tuple serialization or a new signed object. Scope/revision/commitment encoding and algorithm/profile selection remain OPEN.
Recommend one complete opaque original artifact per initial delivery. No document-content parser is required for transport completion. Supporting files or multi-part originals need a complete reviewed R04 mapping; never discard required manifest members and still claim completion.
Preserve originals without trimming, BOM removal, normalization or re-serialization. A fresh wrap or sender archive preserves the same declaration and intended peer; it is not another incoming operation.
Different operations may reference the same bytes. Do not deduplicate business identity by digest alone. Same authenticated namespace/operation with changed immutable content is a retained conflict, not an overwrite or a convenient second delivery.
Authenticate and validate namespace before admitting comparisons: invalid, foreign or unrelated same-ID input cannot reserve a deduplication key, poison a valid record or fail a whole unrelated batch.

## Sender: durable intent, routes and retry

1. Freeze the intended recipient/contact evidence and immutable original snapshot. Verify that the retained snapshot matches the declared original count/commitment under the selected profile; no claim is made about the truth of invoice contents.
2. Before any publication, commit the original/safe immutable reference and full delivery intent to a durable outbox. Include stable operation/declaration identity and recoverable attempt/representation provenance. Failure to commit means not accepted for sending and no network release.
3. Qualify recipient and sender-archive inbox readiness separately under R02. For the current both-inboxes preflight candidate, a missing required sender route prevents release; no silent peer-only downgrade. Never guess device keys/routes or follow discovery into unauthorized egress.
4. Release an attempt only under bounded route, AUTH, network and retry policy. Record relay responses separately for peer and archive. Discovery success or relay OK proves neither retention nor recipient receipt; peer publication plus archive refusal is partial publication evidence.
5. Retry/reconcile the same durable intent after temporary failure or uncertain publication. Blob retries and mirrors must reuse the exact immutable saved ciphertext and its bound descriptor, without invoking encryption or generating replacement metadata; fresh wraps retain the canonical rumor/declaration. If saved bytes, descriptor binding or nonce history are missing or uncertain, hold the affected operation pending reconciliation. A new encrypted representation requires separately reviewed identity/manifest rules and fresh material; it is not a retry. Do not mutate a manifest under one operation ID.
6. A crash after publication but before recording its response leaves that attempt uncertain. Resume the same operation under the finite policy, not a new logical document. Budget exhaustion/missing receipts is unavailable or unknown evidence, never inferred recipient rejection.

Exact retry counts/deadlines/backoff, route freshness, outbox storage guarantees, reconciliation and comparison-retention bounds are OPEN technical contracts. PO-003 H=7/R=10 is the existing experimental objective, not a retry duration or public delivery guarantee.
Network publication cannot be atomic with a local database transaction. The proposed local guarantee is durable intent before release, plus recoverable uncertain attempts; no exactly-once network delivery is promised.

## Receiver: staged verification and local durable receive

1. Complete R03 local-role/selectors, resource/byte/JSON, outer/seal authentication, rumor hash/author, recipient/pin and classification/schema checks in their reviewed order. Qualify actual peer/context and receipt-related delivery authority; no early document acquisition from untrusted or unmatched metadata.
2. Persist bounded validated declaration/provenance as pending if useful. This is not complete-document receipt. A kind15 URL or parent string alone provides neither authenticated context, correlation nor fetch permission.
3. Acquire only an explicitly authorized, bounded representation under R05 network policy. Stage bytes privately without active rendering, parsing invoice fields or releasing partial/unauthenticated bytes as a received original.
4. Verify the same complete snapshot: actual encrypted commitment/count, selected AEAD/profile authentication, original commitment/count and whole-original mapping. Directly supplied originals need their applicable exact-byte checks; no inline/source-byte transport is assumed implemented. Missing members, mismatch or unavailable blobs cannot produce a positive complete receipt.
5. Within the declared local persistence domain, serialize concurrent admissions for the full scoped operation comparison. Exact duplicates refer to the existing record; changed authenticated declarations retain both comparands and hold disputed completion/effect attribution. A known valid historical receipt remains evidence for its exact old subject, not the conflicting new claim.
6. Establish the proposed local commit boundary below. Only after it succeeds may the receiver expose the original as verified durable receive and release its positive technical receipt intent. Failure leaves pending/unavailable evidence and no completed receipt.

The same-snapshot requirement covers verification through durable commit/use: an immutable handle/reference or equivalently reviewed mechanism must prevent substitution after checking. A stored PASS flag or old URL cannot certify changed bytes.

## Proposed local atomicity and crash-recovery contract

The receive commit relates four things: the verified immutable original; full subject/provenance; unique local deduplication/conflict records; and one recoverable positive-receipt intent with a stable assertion identity.
These belong to one declared local transaction/recovery domain. An ordinary receipt-outbox row alone is not evidence that document bytes are durable.
For separate file/object storage, recommend durable immutable blob creation first, then a transaction committing its exact verified reference and the other records. The storage adapter must specify persistence barriers and recovery checks; no distributed storage transaction is presumed.
Crash before that transaction may leave orphan staged bytes, removable under bounded recovery policy, but no admitted durable-receive record or positive receipt. A crash after commit preserves the same deduplication/receipt identity; recovery validates the committed bytes/reference and resumes the saved receipt intent.
If recovery cannot establish the bytes/metadata/commit relationship, retain uncertainty and hold a new completed assertion. Do not treat absence in an old backup or pruned comparison store as proof of a new operation.
Receipt signing/publication occurs after the durable commit, from the exact frozen claim and under current issuer policy. A signing failure does not undo stored bytes or allocate a new assertion identity; retain bounded pending receipt work.
This is a proposed adapter/storage conformance obligation extending R06's open recovery contract, not an implemented database design or claim that existing helpers provide atomicity. Concrete transaction primitives, file durability and restore/prune policy require review and crash evidence.

## Technical receipt and sender admission

Recommend one positive MVP receipt stage: the exact complete original was verified and durably retained in the named local recipient domain. Internal transport progress remains separate; do not encode intermediate publication/download observations as that completed claim.
Freeze a stable assertion identity within its reviewed issuer/subject/stage namespace, distinct from receipt wrappers. Bind the entire retained original delivery subject, applicable original/representation snapshot/profile, asserted stage and local persistence domain. Exact claim encoding remains OPEN.
For original A→B, receipt routing may be B→A, but its subject remains original A→B. Do not reverse the original pair, substitute outer routing or match a bare operation ID/digest.
The actual authenticated issuer must be the intended directly qualified recipient or a separately verified device with the necessary R07 delivery-assertion permission for that subject/domain. Signer/session permissions, possession of account secrets or a business grant label do not establish that mapping.
Known revocation, authority forks or required freshness uncertainty constrain receipt emission/admission under the reviewed R07 policy. No stale-authority window, organizational enrollment object or revocation mechanism is invented here.
Sender admission validates the receipt's carrier/authentication/profile, issuer permission and every subject/stage/snapshot/domain binding against the durable outbox declaration. Wrong, unsupported, unrelated or incomplete receipts cannot mark that subject completely received; retain bounded unmatched/conflict evidence without action.
Exact duplicate assertions add provenance, not another result. Same assertion identity with changed claim is conflict. A delayed valid saved assertion remains about its named past snapshot, not proof of present availability; later storage loss does not erase that historical claim.
Resend only the same saved logical assertion under finite policy for an eligible duplicate original; fresh wrappers do not mint new claims. No automatic receipts for receipts, invalid messages, unknown protocols or unrelated metadata; no error/receipt loop or arbitrary network/signer invocation.
Missing receipt/timeout leaves the sender's recipient outcome unknown even if the receiver has committed the original. A receipt is the issuer's authenticated assertion, not sender-local byte verification, recipient honesty, legal delivery or business acceptance.

## Parallel devices and explicit limits

Each qualified receiving device may report its own named persistence domain. Do not require one active decision device, infer all-device durability from one receipt or collapse different raw keys into an organization without R07 mapping.
Two local databases or disconnected devices are not one deduplication/atomicity domain. The same logical operation may have several qualified observations; this contract promises no global once-only external effect or synchronized archive retention.
Replicating intent/records does not create cross-device atomicity. Unknown authority/history, restoration loss or competing claims require reconciliation with provenance; no timestamp, arrival order, highest revision or new wrap silently wins.
Delivery permission is separate from business-action authority. The only proposed local effect here is storing/presenting the received original and its technical evidence; no automatic payment, refund, posting, cancellation or credit computation follows.

## Acceptance descriptions — all NOT_EXECUTED

Local labels below allocate no canonical E/Q IDs or wire codes. These are precise future observations to test after an exact independently reviewed profile/storage implementation exists, not a claim that such code is ready.

| Case | Input/failure boundary | Required future observation; traceability |
| --- | --- | --- |
| DEL01 | Issued invoice and opaque credit note, each containing IBAN/contacts | Intended receiver retains exact originals, including those fields; only the correctly bound complete-stage receipt qualifies. No economic graph, content redaction or payment action. R04/R05/R06; Q04/Q11/Q27. |
| DEL02 | Wrong sender/recipient/context, invalid authentication, or unrelated same ID | R03/peer/scope failure occurs before acquisition or validated-record admission; no original receipt, poisoned dedup key or unrelated batch failure. R02/R03/R04; Q04/Q07. |
| DEL03 | Sender persistence fails; crash before durable intent commit | No publication; retained orphan bytes do not imply a queued/accepted send. Recovery cannot invent an intent. R06; Q13. |
| DEL04 | Required sender route absent, or peer publication succeeds while archive later fails | Enforce selected readiness policy; retain distinct partial attempt evidence after release, never complete archive/recipient success. R02 I06; Q13. |
| DEL05 | Relay OK, offline receiver or lost publication/receipt response | Persist and retry the same declaration within bounds; blob retry/mirror preserves exact saved ciphertext and bound descriptor with no encryption invocation or replacement metadata. Missing/uncertain saved bytes, binding or nonce history holds the affected operation pending reconciliation. No new operation/changed manifest or inferred recipient rejection; outcome remains unknown without admitted receipt. R05/R06; Q11/Q13. |
| DEL06 | Exact duplicate, fresh wrap and sender archive arrive concurrently | One local deduplication-domain admission for the same operation, preserved role/provenance and same saved receipt identity; no second incoming document there or global once-only claim. R03/R04/R06; Q15. |
| DEL07 | Truncated/substituted blob, wrong encrypted/original count/hash, AEAD failure, missing mapped member or post-check substitution | No complete verified/durable receipt. Preserve staged failure and asserted/observed facts; verify exact same snapshot without releasing unchecked bytes. R04/R05; Q04/Q27. |
| DEL08 | Crash after blob staging but before receiver transaction commit | No completed receipt; orphan cleanup/recovery cannot manufacture committed metadata/deduplication. R06 local atomicity proposal; Q13. |
| DEL09 | Crash after receiver commit but before signing/sending, then duplicate original | Recover exact durable original/claim and resume the same receipt identity; no second local original. Ambiguous send remains an attempt uncertainty, not a rollback/new claim. R06; Q11/Q13. |
| DEL10 | Same validated scoped operation reuses ID with changed authenticated declaration | Preserve conflict comparands and old evidence; do not overwrite, choose a winner or apply an old receipt to the new claim. R04/R06; Q07/Q15. |
| DEL11 | Receipt has wrong issuer, subject pair, stage, commitment/count, representation or persistence domain; same assertion ID changes claim | No complete-receive update for the intended subject; retain unmatched/conflict evidence. A reverse-routed reply still binds original A→B. R06/R07; Q11/Q15. |
| DEL12 | Parallel device receipts; copied secret, revoked/forked or freshness-uncertain issuer | Admit only explicitly qualified issuer/domain assertions; no inferred organization/all-device durability, authority or timestamp winner. R07; Q15. |
| DEL13 | Stale restore, pruned comparison history, missing committed bytes or later storage loss | Preserve past observations and current uncertainty; no new-operation inference, false present-availability claim or blind fresh completed receipt. R04/R06/R07; Q13/Q15. |
| DEL14 | Receipt, invalid duplicate or unknown content attempts to trigger another receipt/action | No receipt-for-receipt, invalid-trigger fetch/signing/effect or unbounded response loop; eligible original duplicates use finite saved-assertion retry only. R03/R05/R06; Q07/Q11. |

## Independent-implementation handoff blockers and next recommendation

| OPEN technical item | Required before an interoperable implementation claim |
| --- | --- |
| Exact delivery/receipt encoding and authentication | Select known carrier/bootstrap, version/discriminator, serialization, identity/claim comparison and authentication constructions. Current closed R03 lab document schema allocates no technical receipt object. No implicit extension, kind or signing domain is authorized. |
| Original/representation byte profile | Specify commitment algorithm/encodings/counts and complete R05 crypto/AAD/layout/key/nonce/selection/whole-original mapping; preserve received-size and exact snapshot checks. No inline or complete attachment workflow is already proven. |
| Identity and qualified issuer | Exact R02/R07 peer/device/context/delivery-authority mapping, revocation/freshness and receipt-domain interpretation. Direct pinned-key synthetic examples cannot certify organizational authority. |
| Persistence and bounds | Concrete sender/receiver storage barriers/transactions/recovery, uniqueness/conflicts, retention/prune/restore, network/stream/resource limits and finite retry/receipt policy, with later independent crash/partition evidence. No fixed new durations are selected. |
| Independent evidence and gated runtime | Source-bound positive/negative vectors and independent clients, safe acquisition and failure observations. Existing E02 thin-adapter evidence and R03 tests do not prove this full workflow. Preserve all canonical prerequisites and later applicable E08/E09/E12 evidence. |

Next recommend one exact delivery-subject/technical-receipt encoding-and-mapping proposal against these comparisons, using paper/synthetic descriptions only until separately authorized. These are delegable technical choices; no new payment or field-classification questionnaire is needed to draft them.
Canonical E01 PASS140, E02 PARTIAL22, E03 PASS19, E05 PASS25; E04/E06 NOT_EXECUTED. E04 requires E01+E02 PASS; E06 additionally E05 PASS and a reviewed attachment profile. Ordinary chat noninterpretation is not a new failure or a waiver.
Q01/Q08/Q13/Q15/Q27 remain BLOCKER; conditional Option B, no baseline FS/PCS, parallel devices and vendor independence remain. No complete R03/G0/G1/SDK/production or legal/standard-conformance approval follows.
No experiment, code/source change, actual document/receipt, real-data processing, commit, PR or publication is authorized or performed by this documentation task. Independent review acceptance of these exact bytes remains pending.
