# Local delivery/review adapters: transaction and failure contract

Date: 2026-10-17. **CONCRETE LOCAL DESIGN PROPOSAL — NO IMPLEMENTATION OR WIRE ADOPTION.**
Inputs: reviewed [delivery wire proposal](invoice-delivery-wire-proposal.md) SHA256 `6280d27c3def7c06994d9591aaacb6777300041c79ed262264bec3e93980dfd2`, [approval proposal](invoice-approval-proposal.md) SHA256 `64c78f8bc1bca3c478b0ec3685140178da625104fd3c0085efe77fadc5df158d`, [delivery contract](invoice-delivery-contract.md), [R06](../rfcs/R06-receipts-and-delivery-state.md) and [R07](../rfcs/R07-keys-and-authority-lifecycle.md).
Conceptual APIs/data and pre/postconditions for independent JS/Rust designs. Names/results are LOCAL labels, not wire fields/grants/codes or an SDK. Existing documents stay unchanged; no implementation or execution is authorized.

## Reference domain and durable records

Recommend one LOCAL database/domain with serializable transactions or proven CAS isolation. Human session evidence, permissions, policy/authority frontier and subject/head versions participate in that SAME transaction.
Human authentication differs from Nostr keys/signers. Check actual principal/evidence and per-subject `invoice-review` versus review-resolution permission, not role names or caller booleans.
External IAM/session, signer and blob store are NOT atomic with this database. External authority needs reviewed freshness/fencing/revalidation or UNSUPPORTED/HELD with no sign/release. Cached roles prove no current global authority.

| Local record/handle | Required durable data and comparison |
| --- | --- |
| Subject record | Whole delivery, canonical D/F rumors/IDs, authenticated author/peer/context, original/representation commitments/counts and immutable declaration. No bare-ID/digest substitute. |
| Immutable snapshot | Reviewed handle, exact bytes/count/commitment/provenance, generation and completed durability barrier. No pathname/cache PASS/untrusted durability flag; prevent substitution through commit/use. |
| Authorization/read set | Principal/session versions; scoped role/policy; authority frontier/version with forks/revocation/freshness; subject/conflict and qualified-graph versions; store generation. Local comparisons, no wire capability/hash. |
| Intent/audit | Stable identity, full subject/action, actor/displayed version, explicit choice/reason, authority/read-set evidence, parents and exact six-field canonical unsigned rumor. Private provenance. |
| Outbox/attempt ledger | Frozen message/representations, type/commit anchor, rumor/outer recipient/origin stream, slots/cumulative origins, signer/attempt IDs and outcomes. No changed-content ID reuse. |
| Comparison/nonce history | Dedup/conflict/receipt/decision/graph records and immutable ciphertext/descriptor/reservation lineage. No erased counters or inferred unused pair after crash/restore/quota pressure. |

Relevant policy/session/authority/subject/qualified-graph changes increment scoped versions in the same database. Harmless duplicate provenance need not do so. Versions establish local knowledge, not absence of hidden heads/revocations.

## APIs and pre/postconditions

APIs compare whole values and return bounded redacted evidence references. `tx` is this database transaction; returned objects alone grant no network/signing permission.

| Stable conceptual API | Inputs/precondition | Required postcondition |
| --- | --- | --- |
| `snapshotOriginal(source,subject,mode,limits)` | Trusted sender-original source, or qualified D/F and locally authorized bounded received-blob mode. | Check sender original hash/count; receiver SAME snapshot encrypted count/hash→AEAD→original count/hash/mapping. Return immutable handle after durability barrier only; no invoice parsing/unchecked plaintext. |
| `prepareDelivery(tx,subject,D,F,handles,readSet)` | Frozen D/F, original/encrypted durable handles, qualified routes/contact/context, stable operation and current read set. | Commit full sender intent, D/F/descriptor/URL, dedup and outbox before release. Changed identity is CONFLICT; exact existing intent returns EXISTING without new ID/budget/encryption. |
| `commitReceived(tx,subject,verifiedHandle,readSet)` | Full R03/peer/context/D/F verified; immutable handle/generation/domain current; no conflict; qualified receipt issuer. | Atomically commit original reference, receive/dedup/provenance and ONE stable technical claim/outbox. No precommit completed receipt; duplicate returns same claim, changed content retains conflict. |
| `openReview(tx,subject,actorEvidence)` | Locally verified/durably admitted exact original and current local reviewer evidence. | Return immutable display handle, full subject, current qualified heads/authority and consistent authorization/read set; pending UI only, not a decision or release. |
| `authorizeLocal(tx,actorEvidence,subject,action)` | Read actual local identity/session, role/policy, authority frontier and requested exact action inside tx. | Qualified local principal/scope/evidence or DENIED/HELD/UNSUPPORTED. Ordinary review and resolution are distinct checks; cached sign-in or a role string is not success. |
| `commitReview(tx,displayReadSet,humanChoice,parents)` | Exact displayed bytes/subject, current principal/session/policy/authority/heads; manual choice and ordinary roots or resolver-qualified ALL then-known heads. | CAS and atomically commit immutable audit/decision, canonical message, qualified local node/outbox. Return stable ID and POSTCOMMIT releaseReadSet accounting for OWN node insertion. Stale confirmation cannot be rebound. |
| `prepareSigning(tx,intentId,releaseReadSet)` | Committed exact intent, current relevant read set and signing/session/action permission; immutable bytes/claim still established. | Persist correlated signer request ID and exact intended user/adapter/method/unsigned fields, with no broader permission. Only then allow the selected signer call. No precommit plaintext/operation disclosure to a signer. |
| `acceptSignedReturn(tx,requestId,returned)` | Outstanding matching request; verify standard IDs/signatures, user/author and EVERY requested field against frozen intent; recheck current local read-set/permission. | Persist exact verified return or hold/refuse substitution, stale/unsolicited response, denial or uncertain result. Signature success alone does not release publication or prove reviewer authority. |
| `releaseAttempt(tx,intentId,stream,releaseReadSet)` | Saved verified message, current action/pin/context/authority/read set, eligible clock/origin/quota and remaining slot. | Commit/consume ONE attempt and exact output before IO; single-use local dispatch reference. Reconnect/AUTH/retransmit/fanout consume slots, never hidden subloops. |
| `recordAttempt(tx,attemptId,observation)` | Exact previously reserved attempt; bounded actual signer/relay/network observation. | Persist result or uncertainty for that attempt only. Relay OK is not receipt/business acceptance; missing result consumes its reserved slot and cannot create a new automatic budget. |
| `projectHeads(validatedGraph,authoritySnapshot)` | Same full subject/action graph, complete qualified ancestry and policy/history. | Deterministic eligible/maximal-head view with pending/conflict/uncertainty. No observer arrival-head equality, clock/ID winner, mutation or effect. |
| `recoverLocal(generation,checkpoint)` | Database/store barriers, committed records, intents, exact message/nonce/attempt ledgers and authority history available for reconciliation. | Recover proven commits with stable identities; otherwise HELD/UNCERTAIN. Never reset counters, publish from an old backup as new or discard conflicts to claim success. |

LOCAL results: COMMITTED/EXISTING reference exact durable records/versions; STALE needs refreshed manual review; DENIED is known permission failure; HELD missing/uncertain prerequisites; UNSUPPORTED unenforceable contract; CONFLICT retained comparands; FAILED known failure; UNCERTAIN incomplete/external outcome. None means remote business rejection.
Caller retries of a committed ID are idempotent only within this named local domain and exact immutable content. They do not repeat human consent, reset transport budgets or imply global once-only behavior. Failed/uncertain partial work has bounded provenance, not a forged success record.

## Manual CAS, postcommit revalidation and publication races

`commitReview` checks principal/session, subject, policy/role, authority and qualified heads in ONE transaction with intent/audit/message/outbox. A separate later role/IAM check is insufficient; unsupported external-session atomicity holds the action.
For a resolution, parent equality is an EMITTER confirmation/commit obligation: all then-locally-known relevant heads and separate qualified resolver permission. Observer `projectHeads` instead qualifies declared ancestry/policy identically for saved/local and remote nodes. A late head can reopen conflict without invalidating a node solely because of arrival order.
Signing/return/publication use POSTCOMMIT releaseReadSet, accounting for own node insertion, not parent equality with the new heads. External subject/head/permission changes invalidate old confirmation and hold release. Preserve intent/audit/parents/outcome/ID; a newly confirmed decision gets a new intent.
Before each signer call/dispatch revalidate local permission, issuer/session, subject/head/policy and authority. Field-check the returned signature and gate again before publication; cached approval cannot override known revocation/forks.
Release reservation/dispatch is a local authorization ordering point, not remote atomicity/global authority. Later changes cannot unsend IO; retain uncertainty and constrain future attempts. Stronger external fencing requires proof or a hold.
At B, local qualified human permission may support its local business view. At A, a pinned issuer's authenticated decision remains issuer-reported unless the exact independently reviewed action-authority mapping is available. Missing R07 device grants cannot become employee/company authority or a qualified business status. Parallel writers remain required; no single active writer is introduced.

## Retry anchors — three different durable intents

Delivery D/F streams anchor at the original durable SENDER intent commit. Technical-receipt streams anchor at the receiver durable-RECEIVE commit creating that receipt intent. Review-decision streams anchor at their OWN durable MANUAL DECISION commit, possibly days after receive; they do not inherit the technical-receipt anchor.
Reuse the current delivery proposal's finite stream accounting: canonical rumor/intended outer recipient/approved origin, at most8 scheduled slots at0,1min,10min,1h,6h,24h,72h,168h, cumulative origins bound and persisted slot consumption. Only the intent-appropriate anchor differs; this is a local adapter detail, no schema edit.
Wraps, duplicates, delayed action, restart, route change, unclear relay OK or restore never reset an intent's anchor/counter/origin/nonce ledger. Unknown clock/history or exhaustion holds reconciliation, not automatic IDs/budgets. New manual decisions require distinct committed consent/audit, never retry-generated clicks.
Blob retry/mirror reuses exact immutable saved ciphertext/descriptor without encryption; the current minimal wire proposal additionally forbids identity-changing mirror URL/FID semantics. Uncertain saved bytes/bindings/reservations hold. Signing/wrapping must retain canonical application rumor fields and exact request correlation under the existing transport profile.

## Failure and recovery checkpoints

| Checkpoint | Required failure/recovery behavior |
| --- | --- |
| D/F and original before publication | Missing durable original/blob, D/F identity, route/policy or sender transaction: no release. Crash leaves at most bounded orphan staging; never a fabricated accepted send. |
| Verified blob before receive commit | Storage barrier/reference failure or substituted snapshot: no complete receipt. Authenticated metadata alone supplies no byte/durability success. |
| Receive commit before acknowledgement | Before commit: pending only. After proven commit with receipt lost: same original/dedup/technical claim recovered; retry saved receipt, not another receive. Unknown bytes/metadata relationship holds rather than losing accepted bytes silently. |
| Displayed review before CAS | Changed actual reviewer/session/role/policy/authority/subject/heads: STALE/DENIED/HELD, no signing; refresh and require explicit new confirmation. |
| Decision commit before signing | Before commit: no decision. After commit: recover SAME canonical decision/audit/outbox; recheck current releaseReadSet. Never replace selected version or mutate a committed claim. |
| Signed return before publication | Wrong author/method/fields/session/request or newly stale authority/heads: no release; retain exact rejection/uncertainty and audit. A valid signature cannot repair substituted intent. |
| Relay OK before local result record | Publication may have occurred; reserved slot remains consumed. Recover uncertain attempt and exact message; no inference of remote receive/approval or automatic counter reset. |
| Restore, permission/frontier update | Reconcile generation, immutable handles, replay/nonce/attempt ledgers and current policy. Missing/pruned history holds affected new admissions/releases; preserve historical assertions without granting present permission. |
| New remote head or authority evidence | Recompute eligible graph/projection consistently from retained evidence; preserve unreferenced heads and prior audit. No observer arrival-time gate, timestamp winner or automatic rollback of an earlier external effect. |

## Bounds, provenance and required evidence

Enforce existing profile content/graph/stream/store quotas before admission or external work, including pending/conflict/audit accounting. At capacity hold new work; never silently evict replay/frontier/nonce records. No complete resource or retention guarantee follows. Immutable source bytes/handles remain protected from substitution and unauthorized access; staging leftovers need a bounded reviewed cleanup policy.
Logs/results use redacted references, not keys, reasons, human identifiers, IBAN/contacts or subject secrets. Required private audit stays in its authorized store. Attempted/committed/released/issuer-reported evidence never becomes remote truth.
Before implementation/runtime claims require exact DB CAS/version/isolation; blob barrier/restore generation; human session/permission policy and any external IAM fencing; signer correlation; release accounting; deterministic ancestry/authority projection; quotas/redaction; independent failure schedules and source-bound evidence. Boolean mocks cannot prove real atomicity/durability/authority.
Future JS/Rust descriptions use these APIs, whole outcomes/provenance and concurrent permission/head/subject/crash schedules. No implementation/run or experiment release follows here.
Q11/Q12/Q15 and exact R07 admin/grant/signing/revocation/freshness/independent-device evidence remain open. Apply PO-004/AGENTS/R06–R07 PARALLEL requirements over E12's preserved historical single-active wording; do not edit canonical IDs/dependencies or reinstate that obsolete assumption.
E08 requires E01/E02 and frozen R06 authority/receipt candidate (E06/E07 for attachment states); E09 requires E02/E08 plus validity/retention/idempotency contract; E12 requires E08/E09 and reviewed parallel consumer/authority rules. E02 PARTIAL22 and E04/E06 NOT_EXECUTED/prerequisites remain unchanged.
Q01/Q08/Q13/Q15/Q27 stay BLOCKER; conditional Option B, no FS/PCS, vendor independence and parallel devices persist. No complete R07/Q15/G0/G1, SDK/production, new NIP/kind/crypto, real data, code/run or publication is authorized. Independent QA/security review is pending.
