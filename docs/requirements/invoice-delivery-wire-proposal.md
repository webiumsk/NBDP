# Invoice delivery: exact draft application encoding and whole-original mapping

Date: 2026-10-17. **DESIGN PROPOSAL ONLY — NOT ADOPTED OR IMPLEMENTED.** This makes concrete candidate choices for the reviewed [delivery contract](invoice-delivery-contract.md), not a production/SDK/architecture approval or execution authorization.
Scope: deliver one already-issued original invoice or credit note as opaque bytes; IBAN/contacts remain intact. No payment, accounting, economic credit graph, document-syntax validator or new owner questionnaire is involved.
Traceability: [R02](../rfcs/R02-identity-and-discovery.md), [current limited R03 lab revision](../rfcs/R03-encrypted-envelope-tag-minimum.md), [R04](../rfcs/R04-document-commitments.md), [R05](../rfcs/R05-attachment-profiles.md), [R06](../rfcs/R06-receipts-and-delivery-state.md), [R07](../rfcs/R07-keys-and-authority-lifecycle.md), [R08](../rfcs/R08-private-capabilities-and-extensions.md) and [historical lab tuple](../../experiments/shared/candidate-profile.md). All remain at their recorded approval/evidence scopes.

## 1. Explicit bootstrap, strict encoding and local identity

Recommend draft discriminator `NBDP/invoice-delivery-draft`, integer version1, and types `delivery`/`receipt`. This is a review label, not a registered production namespace. `NBDP/experiment` and its closed schema remain unchanged; current adapters do not thereby support this proposal.
An endpoint enables this exact draft by explicit local configuration with its pinned peer and context before processing; no automatic negotiation, trial schema, external schema fetch, unknown-version parsing to learn its own format, or crypto/plaintext fallback.
For kind14, candidate recognition requires literal first content character `{`; parsed foreign discriminators remain non-dispatching. Recognized draft protocol with unsupported version/type/required features refuses. Leading whitespace/BOM is non-candidate; malformed leading-object content refuses. No receipt or probing response follows unknown content.
Every JSON decode boundary uses strict UTF8 without replacement and Unicode-scalar-valid strings/keys; preserve a decoded BOM and let the existing JSON parser refuse layer-leading BOM. Application content starts `{` and ends `}`, without outside whitespace. Inside, only JSON's four whitespace characters are permitted. Original document bytes are arbitrary octets, never subjected to these text rules.
All object keys listed below are mandatory and exact; reject unknown keys, missing keys, null and type substitution. Reject duplicate keys after escape decoding at every nesting level. Arrays have exactly the stated elements. No extension point or optional field exists in version1.
All JSON numeric tokens use grammar `0|[1-9][0-9]*`, with the field's range below; reject negative signs, fractions, exponents, negative zero, overflow and nonnumbers. Decode without rounding. Object key order/internal whitespace need not be canonical: freeze the actual original content string and hash the rumor through existing NIP01 serialization. No custom JSON canonicalizer or composite hash is introduced.

| Shorthand / limit | Exact proposed rule |
| --- | --- |
| H64 / H24 | String of exactly64 /24 lowercase ASCII hex characters; no trim/coercion. Keys additionally need the existing library's applicable validity/authentication checks. |
| IDs and context | Operation/document/receipt/domain IDs are opaque H64, not invoice numbers or implicit hashes. Allocate once using existing library randomness in a future implementation; generate nothing in this task. Context is H64 agreed locally, not organization authority. |
| JSON/input limits | Container depth<=32; kind14 content<=8192 UTF8 bytes. Outer-event UTF8 byte length+10<=16384 as the historical lab EVENT allowance, not complete subscription/HTTP framing. Seal/rumor plaintext JSON<=32768 bytes. Refuse before downstream work where each bound becomes available; no CPU/memory certification follows. |
| Events/tags | Exact R03 signed/unsigned fields and safe integer ranges; <=64 tags, each1..8 string cells. Kind13 tags are the separate empty collection. Outer routing is exactly `[["p",localKey]]`. Kind14 tags exactly `[["p",to]]`; kind15 uses section3. |
| Direct endpoint mode | Locally pinned actual sender/recipient keys and exact expected context are required; locally malformed inputs refuse before protocol parsing/decryption. Preserve R03 role→pin→remote→context validation precedence. Incoming binds local key=inner p=message to; archive binds local key=authenticated author and preserves remote p/to. |

This bounded mode has no organization/device-delegation grammar. A third device key cannot claim another endpoint's identity or receipt permission without a future exact R07 extension. It imposes no global single-active-device rule: directly qualified endpoints can act in parallel, but organization-wide fanout/authority remains unsupported here and Q15 stays open.

## 2. Closed kind14 delivery and receipt schemas

Common root fields (present on both messages):

| Field | Exact type/value/range |
| --- | --- |
| `protocol`, `version`, `type` | String `NBDP/invoice-delivery-draft`; integer1; string `delivery` or `receipt`. |
| `id` | H64 logical operation ID for delivery, stable assertion ID for receipt; immutable within authenticated profile/from/to/context/type namespace. |
| `from`, `to`, `context` | H64 actual authenticated rumor/seal author, exact inner p, and locally expected context. No alias/URL/caller inference. |
| `required` | Exactly empty array. Any element is unsupported; no silently ignored required feature. |

Delivery has exactly the eight common keys plus `document` and `file`:

| Object/field | Exact type/value/range |
| --- | --- |
| `document` | Exact object keys `id,kind,revision,sha256,bytes,media`. |
| `document.id`, `kind` | H64 scoped document identifier; string `invoice` or `credit-note`. Kind is an authenticated declaration, not proof of business validity. |
| `document.revision` | Integer1..9007199254740991; no automatic supersession or economic effect. |
| `document.sha256`, `bytes` | H64 SHA256 over exact original octets; integer0..1048576 original count. Empty bytes are transport-valid, not a valid-invoice finding. |
| `document.media` | Exactly string `application/octet-stream`; no filename, active renderer or invoice syntax is selected. |
| `file` | Exact singleton-manifest object keys `profile,x,ox,bytes,key,nonce`; no array, second file or auxiliary member in this draft. |
| `file.profile` | Exactly string `aes256gcm-12-empty-v1`, a proposed tuple name defined below, not a NIP-wide suite claim. |
| `file.x`, `ox` | H64 SHA256 over final encrypted blob and exact original respectively; `ox` must equal `document.sha256`. |
| `file.bytes` | Integer16..1048592, exactly `document.bytes+16`. |
| `file.key`, `nonce` | H64 (32 bytes) and H24 (12 bytes), decoded as lowercase hex; confidential inside encrypted application/file rumors only. |

Receipt has exactly the eight common keys plus `subject`, `stage` and `persistence`:

| Object/field | Exact type/value/range |
| --- | --- |
| `subject` | Exact object keys `delivery_rumor,file_rumor,delivery`. |
| `subject.delivery_rumor`, `file_rumor` | H64 existing NIP01 IDs of the exact original canonical kind14 delivery rumor and its canonical kind15 file rumor. Never outer wrap IDs. |
| `subject.delivery` | Complete delivery object conforming to the delivery schema, not a receipt or partial field projection. Compare every value with the retained original declaration; original rumor ID additionally binds its exact original content/tags. |
| `stage` | Exactly string `verified-durable`: all complete-original checks and the named local commit succeeded for that subject. No intermediate or business stage is encoded. |
| `persistence` | Exact object with one key `domain`: H64 stable issuer-assigned name for one local persistence/recovery domain. It is not a hardware attestation, organization ID or retention promise. |

For original delivery A→B, receipt `from=B,to=A,context=original.context`; its nested delivery remains A→B. Authenticate actual B, compare both rumor IDs and the full subject against the saved sender outbox, and reject wrong stage/profile/context/issuer/subject for completion admission.
The sender may configure own local `expectedReceiptDomain` as H64; absence differs from null, and malformed supplied values refuse before receipt parsing. If supplied, exact equality is required; mismatch cannot be downgraded to a matching-domain success. If absent, a correctly bound B receipt is admissible only as B's assertion about its declared local domain. It is never proof that the sender independently knew/verified that domain or that all B devices stored anything.
Domain identity is namespaced by actual issuer key. The same domain string under another key is not the same domain; copied keys/stores cannot be distinguished by this field. Current local pin/context permissions, known revocation/forks and required trust revalidation still govern admission; no signer-controlled timestamp proves freshness. No automatic pin replacement or third-key delegation is supported.

## 3. Whole-original bytes, kind15 and exact parent correlation

The proposed named tuple repeats the historical lab construction: standard-library AES-256-GCM,32-byte key,12-byte nonce,16-byte authentication tag, empty AAD; stored blob=`ciphertext||tag`, with no nonce prefix, compression, normalization or thumbnail. `x` hashes the complete blob; `ox` hashes the complete original. This is not new crypto and does not resolve Q08/Q27 or compatibility with other NIP17 producers/nonce lengths.
Each new encryption uses fresh library-generated key/nonce material and a durable concurrent/crash/restore-safe reservation record. Save exact ciphertext and descriptor before release. Retries invoke no encryption and replace no key/nonce/manifest metadata; uncertain saved bytes/binding/nonce history holds the operation pending reconciliation.
Construct/freeze the delivery kind14 rumor D first. Its file object binds one representation, not a file-rumor ID, avoiding a circular parent hash. Construct one canonical kind15 rumor F afterward, with the same authenticated author and inner recipient. F's exact ordered tags are:

```json
[["p","<B>"],["e","<D_RUMOR_ID>","","reply"],["file-type","application/octet-stream"],["encryption-algorithm","aes-gcm"],["decryption-key","<FILE_KEY>"],["decryption-nonce","<NONCE>"],["x","<X>"],["ox","<ORIGINAL_HASH>"],["size","<DECIMAL_BLOB_BYTES>"]]
```

These nine tags, in that order and exact arities, are the draft's strict subset. No other/duplicate tags, relay hint or guessed marker semantics. `e` is exactly four cells with empty third cell and literal `reply`; its second cell equals D's recomputed rumor ID. `size` is canonical unsigned decimal ASCII with no leading zero and equals D.file.bytes. Values bind exactly: p=D.to, file-type=D.document.media, decryption-key=D.file.key, decryption-nonce=D.file.nonce, x=D.file.x, ox=D.file.ox; encryption-algorithm is the literal `aes-gcm`. That literal alone never selects the tuple without a qualified D.
F content is one exact URL `O+"/"+file.x`, <=512 ASCII bytes. O is an explicitly locally allowed HTTPS origin, without path/trailing slash, userinfo, query or fragment, using a lowercase DNS hostname and optional decimal port1..65535. No repair, default-port rewriting, IDNA guessing, query, extra path or filename is accepted. The actual parser/origin/DNS/peer/TLS authorization still needs the qualified R05 adapter; a syntactically matching URL grants no fetch permission.
Before ANY publication, sender durable intent freezes D and F complete rumors/IDs, exact original, encrypted bytes/descriptor, original URL, intended recipient/context and attempt provenance. The same D or F can receive fresh outer wraps, but their six unsigned fields remain unchanged. Peer/archive wraps of each rumor use existing NIP44 v2, signed empty-tag kind13 and persistent kind1059; ID/signature/MAC checks precede corresponding plaintext interpretation.
Receiver authenticates D and F independently through S0–S4, then requires exact author/recipient, e-parent, singleton descriptor and all tag-value equality before whole-original attribution. Context is supplied by the already qualified D, never F's URL or caller assertion. An orphan F is bounded pending metadata, with no fetch/receipt/context assertion.
Exactly one qualifying canonical F is admitted for this D among retained evidence. Exact F duplicates/fresh wraps are one member. A distinct qualifying F ID is ambiguous/conflicting, even if descriptor bytes match: do not choose the first, fetch both or call it a harmless mirror. Freeze the accepted F ID in receiver state and receipt; sender admits only its own saved F ID. Unseen future contradictions cannot be ruled out by receipt success.
Original URL changes, alternative FIDs and mirror announcements are outside this minimal version, requiring a separate reviewed proposal; never silently change the stored subject. Unavailable URL produces technical unavailable/pending evidence. No mandatory storage vendor is selected.
For an authorized incoming acquisition, require exact actual encrypted count and SHA256 x before AEAD; authenticate using the fixed tuple; then exact original count and SHA256 ox/document hash on the SAME immutable snapshot. No tentative plaintext release, secondary tuple/key trial, transformed transfer, partial response or complete-receipt claim on failure. Kind15/archive/chat alone never authorizes acquisition or an incoming effect.

## 4. Persistence, immutability and finite local policy

Use the reviewed delivery contract's proposed blob-first durability barrier, then one local transaction/recovery domain committing exact original reference, full subject/D/F identities, dedup/conflict evidence and stable complete-receipt intent. Do not emit `verified-durable` before this succeeds; an outbox row alone is insufficient. Concrete storage barriers remain an implementation-evidence obligation.
Allocate receipt ID/domain/claim once per issuer/subject/stage/domain, persist before signing/publication, then preserve exact receipt rumor/content on retries. A crash after commit resumes the same saved claim; uncertainty after restore/prune holds admission, never resets an operation as new. A changed same-identity declaration/claim is conflict; authenticate/scope before reserving any deduplication key so invalid or unrelated traffic cannot poison a valid subject.
No receipts for receipts, unknown/invalid/unmatched messages, orphan files or sender archives. Only a valid duplicate original can schedule bounded retransmission of its exact saved receipt. Lost receipt remains unknown at the sender; delayed saved claims concern their committed snapshot, not present availability. No automatic business effect follows.
Suggested prototype LOCAL policy, not wire fields or operational guarantees: one publication stream is the exact canonical rumor ID, intended outer-recipient key and approved relay origin. Each stream has at most8 scheduled attempt slots at elapsed0,1min,10min,1h,6h,24h,72h,168h. For D/F the anchor is the original durable sender-intent commit; for a receipt it is the receiver durable-receive transaction that creates its saved receipt intent, even when much later than original publication. Each slot permits at most one connection, one AUTH exchange and one EVENT publication; additional reconnects, AUTH exchanges, retransmissions or fanout consume further scheduled slots, never hidden sub-retry loops. Each local outbox operation admits at most2 distinct approved relay origins per intended outer recipient cumulatively across route changes; D/F share that origin accounting, and receipt outboxes enforce their own local accounting. If required routing cannot fit the cap, hold it as unsupported rather than silently dropping required destinations. Persist anchors, consumed slots and cumulative origins across restart/restore; clock/history uncertainty holds attempts, never resets counters. At exhaustion retain unknown/unavailable evidence and require explicit local reconciliation, not automatic renewal, new IDs or a fresh automatic budget.
Suggested acquisition policy: at most3 GET attempts per operation, delays0/1min/10min, at most2 concurrent bodies, header timeout5s/body deadline30s and actual body cap exactly the authenticated file.bytes. No redirect, range assembly, proxy inheritance, cookies, automatic decompression or unknown-origin fallback. R05 address/TLS/auth controls apply on every attempt; this document authorizes no request.
Suggested capacity policy: at most128 pending operations,1024 committed comparison/receipt records and128MiB original staging/retention; hold new admissions before quota overflow, never evict replay records and reinterpret an old operation as new. No automatic pruning in the bounded prototype; production retention/restore and H7/R10 evidence remain open. These numbers prove no E04 resource safety, seven-day delivery or storage SLA.

## 5. Structural examples — hypothetical NON-VECTORS

All angle-bracket values are explanatory placeholders, not real keys, valid H64/H24 values, computed digests/ciphertext, signed events or executable vectors. Counts are hypothetical declarations. No encryption/signature/hash was generated; the following objects are NOT valid test inputs as written.

```json
{"protocol":"NBDP/invoice-delivery-draft","version":1,"type":"delivery","id":"<DELIVERY_ID>","from":"<A>","to":"<B>","context":"<CTX>","required":[],
 "document":{"id":"<DOCUMENT_ID>","kind":"invoice","revision":1,"sha256":"<ORIGINAL_HASH>","bytes":1200,"media":"application/octet-stream"},
 "file":{"profile":"aes256gcm-12-empty-v1","x":"<X>","ox":"<ORIGINAL_HASH>","bytes":1216,"key":"<FILE_KEY>","nonce":"<NONCE>"}}
```

```json
{"protocol":"NBDP/invoice-delivery-draft","version":1,"type":"receipt","id":"<RECEIPT_ID>","from":"<B>","to":"<A>","context":"<CTX>","required":[],
 "subject":{"delivery_rumor":"<D_RUMOR_ID>","file_rumor":"<F_RUMOR_ID>","delivery":
  {"protocol":"NBDP/invoice-delivery-draft","version":1,"type":"delivery","id":"<DELIVERY_ID>","from":"<A>","to":"<B>","context":"<CTX>","required":[],
   "document":{"id":"<DOCUMENT_ID>","kind":"invoice","revision":1,"sha256":"<ORIGINAL_HASH>","bytes":1200,"media":"application/octet-stream"},
   "file":{"profile":"aes256gcm-12-empty-v1","x":"<X>","ox":"<ORIGINAL_HASH>","bytes":1216,"key":"<FILE_KEY>","nonce":"<NONCE>"}}},
 "stage":"verified-durable","persistence":{"domain":"<ISSUER_LOCAL_DOMAIN>"}}
```

The full delivery object repeats confidential file descriptors only inside the encrypted receipt to original A. Do not log/export keys, plaintext hashes, document fields or receipt subjects through public URLs/telemetry. Keys are implementation material, not a payment capability or permission to disclose content.

## 6. Concrete acceptance matrix — NOT_EXECUTED

| Case | Proposed future input | Required observation |
| --- | --- | --- |
| W01 | Valid direct pinned invoice or credit-note D/F and authorized storage | Exact original retained; only its full-subject/FID-bound complete-stage receipt admitted. Content fields remain opaque. |
| W02 | Missing/extra/null field, decoded duplicate key, fraction/exponent/-0, invalid UTF8/lone surrogate, excess bytes/depth | Refuse at the appropriate local/parse/schema bound; no fetch, receipt or field repair. Preserve valid scalar/exact original-byte distinctions. |
| W03 | Old NBDP/experiment, foreign protocol, unknown version/type/required feature, leading BOM/whitespace | Preserve separate bootstrap behavior; never reinterpret as this draft, negotiate from unknown content or downgrade. No response loop. |
| W04 | Wrong actual author/p/to/context; foreign same ID; unsupported third-key receipt | No matching delivery/receipt update, network action or poisoned namespace; no invented organization/delegation mapping. |
| W05 | F arrives before D; wrong e parent/marker/arity; extra/duplicate tag; descriptor/count/key/nonce mismatch | Pending orphan or correlation refusal; no caller-inferred context, first-file shortcut or fetch. |
| W06 | Second F ID, changed URL or changed immutable D/F under same operation | Preserve ambiguity/conflict; no mirror interpretation, overwrite, fresh operation or prior-receipt application to changed subject. |
| W07 | Ciphertext count/hash, AEAD, original count/hash or snapshot consistency fails | No complete original release/receipt. Verify ordered SAME-snapshot predicates, not metadata-only readiness. |
| W08 | Fresh wraps/archive copies, lost response, stored-ciphertext retry or restored uncertain nonce record | No second local logical admission; exact D/F/ciphertext reused without encryption. Uncertain records hold, not mint replacement metadata. |
| W09 | Crash before local commit; crash after commit before receipt publication; stale restore/pruned history | No premature completed receipt; recover same stable claim after proven commit, otherwise retain uncertainty. No cross-store/device atomicity claim. |
| W10 | Receipt reverses original subject, changes any D field/DID/FID/stage/issuer or assertion content | Reject completion admission for that subject; retain bounded unmatched/conflict evidence and old provenance. |
| W11 | Valid issuer-declared domain with local expected domain absent/equal/mismatched | Absent: narrow issuer-reported evidence only; equal: qualify the requested domain; mismatch: no matching-domain success. None proves physical/all-device storage. |
| W12 | Receipt replay, receipt-for-receipt, quota/exhausted budget, clock/authority uncertainty | Exact saved assertion only under finite policy; restart/route churn retains slot and cumulative-origin accounting, extra reconnect/AUTH consumes slots, and receipt timing starts at its later durable receive commit. Clock/history uncertainty holds attempts; exhausted budgets do not renew. No loop, global exactly-once or false rejection/legal-delivery claim. |

## 7. First two-implementation validation handoff — no execution release

Recommend independent JS and Rust designs implementing the SAME draft tables without reusing one another's expected outputs. First prepare shared positive/negative whole-message/correlation descriptions and storage fault schedules; freeze exact sources, literals, local policies, schema decisions and independent QA/security acceptance before any separately authorized build/test/crypto.
Later scoped evidence would compare complete parse/authentication/correlation/receipt decisions, exact D/F and original bytes, counterpart roles, crash-before/after-commit recovery and unsupported-domain/device cases. Standard libraries alone perform existing NIP01/NIP44/NIP59/AESGCM/SHA256 operations; no custom primitive, new canonicalizer or fabricated signed fixture. The placeholder examples above are not that corpus.
Complete HTTP acquisition, authenticated byte integration, resource and independent-client claims remain gated: canonical E02 PARTIAL22; E04/E06 NOT_EXECUTED, E04 requires E01+E02 PASS, E06 additionally E05 PASS and reviewed attachment profile. This brief authorizes no run, bypass or thin-adapter promotion to E02 PASS.
Independent exact-schema/parent/receipt review is the next action; exact storage transaction and qualified network adapter need implementation design/evidence, not another owner payment questionnaire. Q01/Q08/Q13/Q15/Q27 stay BLOCKER; whole R03/G0/G1/SDK/production, stronger crypto and new NIP/kind remain unapproved. Parallel-device requirements, vendor independence and no baseline FS/PCS remain unchanged.
