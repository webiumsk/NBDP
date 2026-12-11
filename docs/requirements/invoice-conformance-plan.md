# Combined invoice delivery and manual-review conformance plan

Date: 2026-10-17. **DRAFTING ONLY — NOT_EXECUTED.** No implementation, fixture generation, cryptographic operation, build, validator, storage fault or network request is authorized or executed by this package. These are proposed observations for later independent JS/Rust work, not adopted wire semantics, executable models, test results or production permission.

The [20 local IC descriptions](invoice-conformance-descriptions.json) combine the reviewed [delivery encoding](invoice-delivery-wire-proposal.md) and [durability contract](invoice-delivery-contract.md) with the [manual review proposal](invoice-approval-proposal.md) as corrected for the interim projection rule, independent review of the pinned bytes pending. IC identifiers are local, not canonical E/Q identifiers. Twenty descriptions is a planning count only; all cases and the global status remain NOT_EXECUTED, actual results are null and the executed count is zero. Branches are separate conceptual schedules, not additional claimed runtime checks. No pooled coverage or inherited 67/48/140 counts apply.

## Frozen drafting basis and symbolic material

| Read-only source | Bytes | SHA256 of documentation bytes |
| --- | ---: | --- |
| `docs/requirements/invoice-delivery-wire-proposal.md` | 23819 | `6280d27c3def7c06994d9591aaacb6777300041c79ed262264bec3e93980dfd2` |
| `docs/requirements/invoice-delivery-contract.md` | 21751 | `50e8fb505035bfdfb3c68c62013c066ce785465e643b71d18ae07614ae02485f` |
| `docs/requirements/invoice-approval-proposal.md` | 25250 | `58d9a70b76efafb0ac2f1625cc9362f030e3ae96512fc49d81f0377beaea14f7` |

These hashes bind source documents, not invoice commitments or cryptographic vectors. The corpus contains only hypothetical symbolic originals, identities, graph nodes and fault facts. Tokens such as `<D>`, `<SUBJECT>` and P/R/H are deliberately not valid keys, hashes, signatures or wire inputs. No hash over hypothetical document bytes, encryption, signature, valid fixture, KAT or outcome evaluation has been produced. Real future vectors require a separate source/fixture review and execution release; no unresolved authority hypothesis is to be replaced by a fabricated token.

`sourceClauseReferences` resolves a source name from `sourcePins` plus its section fragment. Each case states its viewpoint, initial retained facts, explicit qualification hypotheses, ordered conceptual steps/fault boundaries, literal proposed observations, forbidden actions and missing prerequisites. Positive shared hypotheses apply only where named; a fault explicitly overrides its affected positive premise. Literal observations are not new wire/status/error enums. A future runner must not treat this prose as an executable classifier or an authority oracle.

## What the descriptions distinguish

IC-01–IC-06 cover opaque invoice/credit-note originals with IBAN/contacts, queued versus relay versus complete-stage evidence, lost responses/offline/duplicates/archive, exact-byte failure, canonical D/F correlation and issuer/full-subject/domain policy. IC-07–IC-09 describe sender and receiver persistence cut points. IC-10–IC-14 combine explicit manual review, confirmation/CAS/signing, a later review outbox and new-subject independence. IC-15–IC-18 describe causal heads, delayed qualifications, concurrent resolutions and revocation/restore. IC-19–IC-20 cover bounded history/capacity, strict refusal, privacy and response amplification. These are scoped descriptions, not complete schema/resource/privacy certification.

Local B may describe its own verified bytes and transaction domain only when its prerequisites hold. Local A observes its own outbox/admission facts; B’s receipt remains an authenticated issuer assertion. A decision can arrive before the technical receipt: A may retain B-reported review while technical receipt remains absent. Neither implies the other. Action-qualified business projection is an explicitly separate hypothetical branch requiring reviewed authority/history/policy evidence; no current employee/company/device authority is inferred from a transport key. All exact originals remain opaque: no payment, posting, refund, cancellation, invoice syntax validation, economic credit graph or legal effect follows.

For P approve, R reject with parents [P], and H independent approve, both P/R/H and P/H/R finish with eligible maximal heads R,H and conflict under identical graph, authority evidence and policy. R’s emitter was assumed to know only P when confirming. Observer qualification checks declared ancestry, permissions, scope and bounds; it never compares parents with arrival-time heads. Saved/local and remote nodes use the same qualification. Late evidence triggers consistent recomputation, not an arrival-time winner. An emitter that actually omitted a known head still fails its own confirmation/release prerequisite; observers do not claim to prove that private snapshot.

## Independent implementation and oracle preparation

The architect’s separate [local adapter proposal](invoice-local-adapters.md) supplies proposed interfaces and records. Referenced names here are conceptual labels only: snapshotOriginal, prepareDelivery, commitReceived, openReview, commitReview, prepareSigning, acceptSignedReturn, releaseAttempt, recordAttempt and recoverLocal; authorizeLocal and projectHeads have separate authority and graph responsibilities. This plan neither invokes them nor depends on an unfinished implementation. In a later gate, reconcile and pin both exact documents before any source work.

Independent JS and Rust authors should derive whole expected observations from the same frozen proposals and descriptions, independently of each other’s returned outputs. Neither implementation’s actual result becomes the other’s expected oracle. Before runtime, reviewers must freeze typed result contracts, exact fixture inputs, boundary-specific expected refusals, complete accepted values, immutable identities and trace/effect evidence. Preserve absent/null/type distinctions and issuer-reported versus independently action-qualified evidence; compare complete values and refusal/effect boundaries without stripping fields, normalizing authority or forcing false diagnostic parity. An unavailable prerequisite is a held/not-executed path, never a guessed PASS. A disagreement must retain raw evidence and be classified before any correction or retry.

Future source manifests must pin exact candidate/control code, full copied source RPC, libraries/provider licenses, toolchain/compilation command, descriptor/oracle sources, authority/policy snapshots, storage/network adapters, fixture/proof inputs and preservation baseline. Expected-result files and source pins are separate from observed results. Runtime counts must distinguish descriptions, branches, candidate checks, raw baseline observations and oracle assertions; source inspection, compilation and a local simulation are not independent-client interoperability or real-duration delivery evidence.

## Proposed storage and release fault schedules

A later implementation gate must identify actual storage barriers/transactions before assigning fault hooks. Proposed hooks are descriptive cut points; scheduling them here is not running a crash test.

| Boundary | Later evidence required |
| --- | --- |
| Sender before durable intent, then after release before response recording (IC-07) | Recoverable original/D/F/ciphertext/descriptor binding, transaction outcome and finite attempt provenance. Precommit gives no queued/send release; post-release ambiguity stays the same operation. |
| Blob write before durability, blob-first durability before metadata, and immediately before receive commit (IC-08) | Immutable blob handle and actual durability barrier; complete transaction journal for subject/comparison/receipt intent. Orphan bytes do not prove receive. |
| Receive commit before signing/publication (IC-09) | Proven same-snapshot reference and full receive transaction, stable receipt claim/ID/domain, current release permission and saved receive-commit retry anchor. |
| Review confirmation through commit (IC-11) | Frozen PRECLICK subject, policy, authority, session and qualified-head versions, including hold-capable withheld nodes, checked in one transaction or independently reviewed equivalent. Commit intent/private audit/canonical message/outbox together. |
| Review commit through signing/release (IC-11–IC-12) | POSTCOMMIT release read-set accounts for the decision’s own node insertion. Subsequent signing/return/release checks use it; external changes hold/reconfirm without rewriting the claim. Do not reapply parents=current-heads after inserting the new node. |
| Later manual decision, restart and restore (IC-12/IC-18/IC-19) | Same decision identity/claim/audit and durable consumed slots. Technical receipt anchor is receive commit; later review notification anchor is its own manual-intent commit. Neither reuses the original delivery clock nor renews an exhausted stream automatically. |

Two databases/disconnected devices remain separate atomicity domains. No network send can be made atomic with a local database. Restore, pruned comparison history, missing bytes, uncertain clock/nonce/attempt history or authority completeness must preserve uncertainty and hold affected positive admission/release. Suggested prototype quotas are explicit selected local policy, not resource or retention guarantees; no history eviction may turn replay into a new operation.

## Later evidence collection and acceptance gates

Only after separate authorization, independent readiness review and satisfied mandatory dependencies should an execution plan name actual commands. It must capture raw requests/whole outputs, source/fixture/tool pins, exact original and immutable ciphertext snapshots, D/F identities and complete subjects, current local policy/authority provenance, blob/transaction/recovery records, frozen UI confirmation and postcommit read-sets, saved signing intents/returned-event equality, attempt anchors/slots/origins and explicit forbidden-effect observations. Private content, reasons, reviewer audit and file keys must remain in access-controlled evidence, never public URLs/tags/telemetry. Synthetic disposable material only unless separately authorized.

Both independent implementations must exercise the same frozen subjects/wires and comparable schedules, with exact ordered observations retained separately. Actual natural exits, timeout/incomplete capture, environment, source/copy/dependency integrity and failure evidence must survive all paths. No aggregate PASS on skipped mandatory work, missing evidence, nonzero exit, assertion or integrity failure. Independent QA repeats the agreed scope; independent security reviews authority, storage/recovery and response/effect boundaries. Authors do not approve their own findings. No execution command is proposed as a release in this document.

Canonical [experiment dependencies](../research/required-experiments.md) remain:

- E02 remains PARTIAL22; local thin adapters or these descriptions do not supply its missing ordinary-client control or promote it to PASS.
- E04 requires E01 and E02 PASS plus frozen serializer/limits. E06 requires E01/E02/E05 PASS and the reviewed attachment profile/correlation rules. E04/E06 remain NOT_EXECUTED.
- E08 requires E01/E02 and frozen R06 receipt/authority candidate; attachment states also require E06/E07. This package does not satisfy them.
- E09 requires E02/E08 and reviewed validity, retention and instrumented idempotency rules. E12 requires E08/E09 and reviewed R06/R07 authority/consumer scope.
- PO-004 and current project guidance supersede E12’s historical single-active baseline: parallel authorized writers and explicit conflict/revocation/effect behavior are required. No single-active fallback is introduced.

Q01/Q08/Q13/Q15/Q27 remain BLOCKER. Conditional Option B, no baseline FS/PCS, vendor/Satflux independence, no production/SDK, no new kind/NIP, no automatic financial effect and no publication/merge permission remain unchanged. Current scope ends at frozen drafting plus actual independent QA/security review. Exact authority/admin/grant/revocation/freshness, independent-device mapping, qualified acquisition, storage durability, UI/signer integration and valid source-bound fixtures remain prerequisites to later bounded implementation and runtime. No new payment/field questionnaire is required by this plan.
