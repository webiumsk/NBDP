# R04 — Document identity and commitments: provisional candidate

**Status: PROVISIONAL DRAFT — NOT ADOPTED.** Prepared 2026-10-15. Canonical scope: Q09/Q12, with Q05/Q08/Q15/Q27 and R03/R05/R06/R07 boundaries. Uppercase MUST/MUST NOT expresses proposed NBDP-aware behavior for review, not current adapter behavior, approved wire rules or implementation permission. Independent QA/security review of these stopped files is required.

This document and [R04-cases.json](R04-cases.json) authorize no cryptographic run, experiment, implementation, storage engine, SDK, browser lab, deployment, new NIP/kind or portable-proof extension. [PO decisions](../decisions/PRODUCT_OWNER_DECISIONS_2026-10-11.md), [ADR0001](../../adr/0001-transport-selection.md), [state](../PROJECT_STATE.md), [roadmap](../ROADMAP.md) and the [risk register](../research/architecture-risk-register.md) remain authoritative. NBDP stays vendor-independent, with no Satflux/Evolu/central-coordinator requirement. Parallel authorized-device decisions remain required.

## Evidence boundary

Labels are **OBSERVED** for existing recorded runtime outcomes, **SOURCE** for inspected implementation/specification facts, **PROPOSED** for new clauses/case expectations, and **OPEN** for unresolved G1/G2 decisions. No experiment, content-digest/KAT generation or protocol-vector execution was performed; source/artifact checksums are provenance checks only. Abstract cases are NOT_EXECUTED descriptions, not signed-wire fixtures, hashes/KATs or replay evidence.

Canonical status remains **E01 PASS140, E02 PARTIAL22, E03 PASS19, E05 PASS25; E04/E06 NOT_EXECUTED**. E02 lacks ordinary-client evidence. E04 still requires E01+E02 PASS; E06 requires E01+E02+E05 PASS and a reviewed file profile. Q01/Q08/Q13/Q15/Q27 remain BLOCKER. Qualified drafting can proceed without converting PARTIAL to PASS or waiving dependencies. An ordinary chat client need not understand NBDP business JSON to behave safely.

[R03](R03-encrypted-envelope.md) and its [review](R03-review.md) remain intact: full validation precedes interpretation; sender/archive roles and supplied pins are local inputs; named-`p` validation is a proposed bilateral subset; known kind14 archive attribution requires **both expected remote recipient AND expected context**. Kind15 URL metadata alone supplies no authenticated envelope context, fetch permission or operation. R04 does not weaken those conditions or implement their outstanding source fixes.

## D01 — Separate byte, identifier and locator domains

**PROPOSED:** keep these domains distinct; equality in one does not establish equality or authority in another.

| Domain | Meaning and comparison boundary |
| --- | --- |
| Original document octets | Exact producer-supplied bytes before the selected transport encryption; format-neutral binary data, not parsed invoice semantics. |
| Original commitment | Existing lab SHA-256 assertion over those exact octets plus a separate asserted original byte count; not a document ID or signature. |
| Encrypted blob octets | Exact final stored/fetched encrypted representation under a separately reviewed profile, including its profile-defined authentication material. |
| Ciphertext commitment | Existing lab `x` assertion over that complete blob, with separate encrypted byte count; it identifies one representation, not every representation of the document. |
| Outer event ID | NIP-01 identity of a particular signed wrapping event; fresh wraps may differ without changing the operation. |
| Rumor ID | Existing NIP-01 hash of `[0,pubkey,created_at,kind,tags,content]`; commits to ordered tags and exact content string. |
| Application operation ID | Lab envelope `id`, interpreted only in its authenticated namespace; not interchangeable with either event ID or document digest. |
| Document ID/revision | Lab `document.id`/`revision`, scoped declarations about a document series; neither establishes global uniqueness or supersession authority. |
| Locator | URL or mirror announcement identifying a possible location; neither proof of bytes nor automatic network permission. |

The [frozen lab profile](../../experiments/shared/candidate-profile.md) uses lowercase SHA-256 strings, `document.sha256`/`bytes` and file `{x,ox,size}` assertions. Lab AES-GCM blob layout is ciphertext plus tag, but R05 must settle approved profiles/parameters. R04 chooses no nonce length, algorithm extension, new digest framing, concatenated-tuple hash or production schema. The identifiers `NBDP/experiment`, `synthetic` and all lab limits remain experimental.

## D02 — Scoped logical identity; copy role is separate

**PROPOSED comparison model, not wire framing:** compare an operation using authenticated profile/version, sender key, intended peer, application context and operation ID. These are conceptual components; this draft defines no serialized composite key, canonicalizer, new signed object or hash domain. Validation/enrollment and the final production context/device-organization namespace require R02/R03/R07 review.

Within that namespace, document ID and revision identify a candidate document declaration. Sender key is the authenticated key, not a display name or inferred company. Different authenticated authors or intended peers do not automatically share an operation merely because IDs, filenames or digests match. A context mismatch against local expectations remains separate/unmatched scope; it is not automatically a same-namespace ID collision. Do not merge contexts by normalization or by a caller's unsupported assertion.

Incoming versus archive is a local **copy role**, not a new document/operation namespace. In a sender archive, preserve remote inner `p`, envelope `to`, original author and context, despite local outer routing. Do not replace the intended peer with the receiving device or outer `p`. An archive can add transport/evidence observations but never a new incoming effect. R03's matched tuple is local attribution only, not proof of enrollment, business authority or global conversation identity.

Different operation IDs can intentionally reference identical original bytes or the same document revision. Do not deduplicate their business meaning solely by document digest. Conversely, a fresh wrap/relay copy of the same immutable operation is not a new business operation. Per-device raw keys cannot be silently collapsed into one organization identity; authorization/delegation and action scopes remain R07/Q15.

## D03 — Immutable declarations and conservative conflicts

**PROPOSED:** preserve each validated declaration's authenticated bindings, original commitment/length, document ID/revision, media metadata, ordered manifest, canonical rumor identity and exact content. Keep outer-copy/locator observations separate from this declaration. Evidence preservation is subject to explicit bounded retention; this is not an archive-duration guarantee or a prescribed database schema.

Within the **same authenticated operation namespace and operation ID**, different original commitment, asserted length, document ID/revision, media, note, ordered manifest or authoritative envelope rumor/content is a **conflicting declaration**. Preserve both and quarantine disputed attribution/effect eligibility. Do not overwrite an earlier record, choose a higher timestamp/revision, or select a value according to arrival order. Invalid/unauthenticated data must not poison an established validated record; preserve rejection provenance separately.

Even when original commitments match, differing authenticated metadata is conservatively conflicting. A digest proves no semantic equivalence for metadata. Two JSON encodings with equivalent parsed fields may produce distinct rumor content/IDs; no approved envelope canonicalization or semantic-deduplication rule permits silently merging them. **OPEN:** which future narrowly defined metadata differences can be treated as equivalent. Until reviewed, retain the difference rather than invent equality.

Changed **outer wrapping** alone is not this conflict. A separately authenticated mirror URL announcement can describe another candidate location for unchanged blob bytes; the URL is not document identity. However, changing an immutable operation's authenticated envelope/manifest is not excused by calling it a mirror. Different key/nonce/profile metadata under an allegedly unchanged `x` is unresolved/conflicting representation information, not proof that it decrypts to the same original. R05 must bind and validate representation metadata; no fallback key trial is authorized.

Where independently issued operations claim the same scoped document ID/revision with incompatible original digest, original length or document-level metadata such as media, retain a document-version conflict across those operation records. Distinct encrypted representations with unchanged original commitment/length/document metadata are not automatically a document-version conflict; they still require reviewed representation/correlation rules. Do not collapse operation IDs or silently make one authoritative. Same IDs in different authenticated namespaces are separate candidates, not a global collision. Variant/retention limits remain R06/Q12/Q13 decisions; lost comparison history must be explicit, not a pristine first receipt.

For that cross-operation **document-version** comparison, different operation IDs, notes, rumor IDs, ciphertext `x`, key/nonce descriptors or URLs **by themselves** do not establish different original document bytes. This narrower comparison does not weaken full envelope/manifest immutability for a reused **same-operation** ID. Document-media differences remain conservative version conflicts pending reviewed equivalence rules.

## D04 — Preserve exact original and blob bytes

**PROPOSED:** commit to exact original octets, with independent byte length. Do not parse/re-serialize JSON/XML, normalize Unicode, change line endings, transcode, compress, remove a BOM or trim whitespace before verification unless a separately named future document profile explicitly defines a different domain. That profile cannot be inferred from media type or content. Different bytes may represent similar business information; transport does not declare them identical.

Likewise, compare/hash the complete encrypted blob in its selected representation. Original and encrypted lengths/digests are separate assertions. Do not hash a hex/base64 spelling, URL text, wrapper, rumor or a concatenation of metadata as a substitute. A file `ox` names its own pre-encryption bytes under the file profile; it equals `document.sha256` only where a reviewed mapping says that file is the complete original document. Auxiliary files do not automatically share the document's original digest, length or media type.

Literal public examples such as octets `00 ff 80 01`, or `61 0a` versus `61 0d 0a`, illustrate distinct byte sequences only. This document supplies no computed digest, encryption output or new KAT for them. The case corpus uses opaque commitment labels for equality hypotheses; those labels are not valid wire hash strings or cryptographic answers.

Multiple encrypted representations of the same original document/revision can exist: new reviewed encryption can change `x` while preserving original digest/length. Ciphertext identity is not universal document identity. But a fixed operation's manifest cannot be replaced in place with the new representation. A revised declaration/representation needs separately reviewed identity/correlation rules; it is not a silent retry or an automatic document supersession.

## D05 — Assertions, metadata matching and byte verification

**PROPOSED:** report what was established, for which bytes and which profile. Do not promote one of these distinct facts into another:

1. **Authenticated assertion:** R03 established the key/content binding and schema. No document/blob bytes need have been available.
2. **Metadata correlation:** separately validated candidates match the required namespace, parent/manifest/revision/representation descriptors. This establishes no download, AEAD authentication or digest equality.
3. **Encrypted-byte verification:** complete bounded blob bytes are available and their count/digest match the authenticated representation assertions. Original plaintext may still be unavailable or unauthenticated.
4. **Original-byte verification:** the selected reviewed decryption/authentication profile succeeds, and complete original bytes match the original digest **and** count; representation/context mapping is also established where document-level attribution is claimed.

These labels describe evidence, not an implemented state machine or receipts. Directly supplied originals and encrypted attachments have different applicable checks; neither path is implemented here. A ciphertext digest match does not demonstrate successful decryption. AEAD success alone does not compare the result to a particular document commitment. A digest match alone does not justify ignoring a length mismatch. Do not expose unauthenticated partial plaintext to effects. R05 must define bounded acquisition, received metadata, authentication and safe release; no URL fetch is authorized by this sequence.

Bind a verification claim to the exact byte snapshot that was checked. Substitution, truncation/appending or change between verification and use invalidates that claim for the changed bytes; reusing a previous PASS or locator is insufficient. Streaming snapshots, storage immutability, file handles, concurrency and cumulative resource budgets remain implementation/security gates. Failed verification retains asserted versus observed facts and prevents the corresponding acceptance/effect claim; it is not evidence of legal rejection or the sender's intent.

**OBSERVED:** E05's25 checks exercised the declared candidate through browser Web Crypto and Node OpenSSL, including commitment/length negatives and stored-ciphertext retry/mirror planning. This supports those scoped consumer conditions, not independent existing-client/file-host interoperability. Its parameters and planner do not close Q08/Q27 or prove persistent nonce/replay state.

**SOURCE:** the current `consumeAttachment`/browser consumer accepts `key,nonce,blob,x,ox,bytes`, where `bytes` is the original length. It checks a blob range/hash and the decrypted original length/hash; it has no encrypted-manifest-size parameter. Equality between actual blob length and authenticated `files.size` is a **proposed integration requirement**, not an already demonstrated E05 per-manifest-length check. E06 retrieval code prepares that comparison but was not executed.

## D06 — Revisions, replay and parallel decisions

**PROPOSED:** a revision integer is an asserted version label, not a timestamp, permission or winner. A new revision declaration needs its own unambiguous operation identity and reviewed relationship to prior declarations; no predecessor field or signed framing is allocated here. Reusing an immutable operation ID while changing revision is a D03 conflict, even when the number increases. The same scoped document revision with incompatible commitments remains a visible conflict even if operation IDs differ.

A higher revision, later timestamp, earlier arrival or fresh outer event cannot silently supersede a previous accepted business decision. Different revisions can coexist as declarations pending R06/R07 authorization/causal conflict rules; the receiver must not infer a linear global history. No single-active-device rule or mandatory coordinator is selected. Signed grants/revocations, authority freshness, causal references and recoverable contradictions remain Q15 and E08/E09/E12–E14 work.

Exact duplicate evidence may be recorded without a new operation candidate; absence of a second effect in a volatile correlator proves no durable idempotency. Crash/restore, old backups, expired or missing comparison records, retention horizons and consumer-domain effect delivery need R06/E09 and Q12/Q13. If local comparison history is uncertain, report that uncertainty and hold effects pending reconciliation. This draft promises no global exactly-once action across disconnected devices, sinks or organizations.

## D07 — Correlate validated scope before matching a manifest

**PROPOSED:** a kind15 rumor alone is bounded pending metadata under R03 C08. It cannot create a document, inherit context from a caller/URL, authorize a network request or satisfy an envelope obligation. Existing NIP-17 permits an `e` reply reference; requiring a unique application parent binding to a canonical envelope rumor is an NBDP candidate rule, not a universal NIP requirement. Marker/relay-cell semantics and complete private correlation framing remain OPEN.

First validate and separate authenticated author/intended-peer/context namespaces and parent candidates; only then compare descriptors within the intended operation. An unrelated file or other operation must not satisfy a current manifest member or globally poison a batch. Keep unrelated/missing-parent records separate and bounded. A wrong parent reference is not repaired by matching hashes or filenames. Duplicate/ambiguous parent references remain pending/refused for correlation; never choose the first convenient one.

For a specific candidate binding, compare exact parent rumor, declared operation/document/revision, all required representation commitments/counts and applicable media/crypto metadata. Preserve original ordered manifest positions; do not silently sort, discard duplicates or remap files by matching only one hash. Correlation establishes metadata only. Repeated/fresh outer wraps of one validated file rumor do not create extra members or effects. A different URL for unchanged blob bytes is a possible separately reviewed mirror, not evidence of new document identity or fetch authorization.

For kind14 archives, R03's expected remote/context checks remain required. For kind15 archives, URL-only content does not supply authenticated envelope context; actual validated envelope correlation and the R04/R05 binding profile are still required. A parent-reference string or matching caller expectation alone is not that proof. No new private context tag or alternative carrier is introduced.

## D08 — Multi-file scope remains incomplete

**PROPOSED conservative boundary:** an operation's ordered manifest is authenticated metadata and can be compared in full for conflict detection. Complete multi-file document assembly is **UNSUPPORTED/PENDING_MAPPING_PROFILE** unless a separately specified reviewed mapping supplies each member's role, original/representation commitments and lengths/media, order and document relationship. This draft does not allocate new per-file wire fields or a container/aggregate digest.

Current lab schema allows up to16 `{x,ox,size}` entries, but has only one top-level `document.bytes`/`media` and no general member-to-document assembly description. A one-blob whole-document hypothesis can be reviewed separately: there `ox` must match the original document digest and that plaintext must match document byte length. It is not a rule for auxiliary files. Per-member equality cannot substitute for a missing declared aggregate/assembly contract.

For more than one file, a first matching member, individually verified blobs, or all current ciphertext hashes still cannot prove complete original document assembly. Missing/duplicate/ambiguous members remain explicit; they must not be silently accepted, reordered or imported twice. An empty/absent `files` list means no blob is declared in the lab schema; it does not make document bytes present or verified. No-file inline/source-byte transport is selected here.

## Source limitations and observed scope

**SOURCE gaps, not newly executed counterexamples:**

- **R04-G-CORRELATOR:** [JS `correlate`](../../experiments/shared/correlation.mjs) and [Rust correlator](../../experiments/shared/rust/src/main.rs) select the first kind14 envelope and its `files[0]`. Any different envelope rumor ID makes their batch `CONFLICT`; they do not implement scoped operation/document identity, revision authority or a durable ledger.
- They compare file `ox` with top-level `document.sha256`, **not** with the first manifest entry's `ox`. They compare file-type with document media and do not generally verify member plaintext counts/media, all entries, completeness/order or assembly. A schema capacity of16 files is not demonstrated16-file support.
- They inspect every file's author/recipient/suite before checking its `e` parent; unrelated data can therefore affect the whole batch. JS compares full `p` arrays; Rust compares extracted peers. Neither helper independently supplies R03 authentication, local role/pin/context validation or retention/replay guarantees.
- The `e` accessor checks a unique second cell, not the `reply` marker/relay-cell form. Duplicate `e` values become missing/nonmatching rather than an explicit complete ambiguity policy. No production correlation contract follows from this helper.

**OBSERVED:** [E02](../../experiments/results/E02.md) passed22 subchecks, including five synthetic stub schedules with metadata markers and zero effects. It is still PARTIAL, with no ordinary-client control or complete file download. **[E06](../../experiments/results/E06.md) is entirely NOT_EXECUTED**; its wrong-revision, fresh-wrap, mirror and received-key/nonce code is preparation only. An `INCOMPLETE` result planned for an old `e` parent is not an independently tested revision policy. E05 crypto PASS is not E06 interoperability.

## D09 — Proposed cases, open gates and security limits

[R04-cases.json](R04-cases.json) uses conceptual scopes, opaque ID/commitment labels and optional literal public octets. Its predicates about digest/decryption equality are **hypothetical inputs**, not computed results. Positive controls describe conditions that would need independent evidence; every case remains NOT_EXECUTED with no business effects/fetch authority. They are not serialized envelopes or executable cross-language vectors. Corpus outcome names are descriptive local labels, not adopted state/error codes.

| OPEN item | Required work before normative/implementation claims |
| --- | --- |
| R04-G-SCOPE / identity | Review production context, device/organization namespaces and exact operation/document comparison rules; no new tuple serialization or digest selected. |
| R04-G-CONFLICT / equivalence | Review immutable metadata comparison, duplicate versus conflict, same-version declarations and any allowed equivalence/canonicalization. Preserve conflicts until resolved; no LWW. |
| R04-G-VERIFICATION | R05 byte/authentication/profile/download safety and exact snapshot evidence; E06/E07. No nonce or producer ambiguity waived. |
| R04-G-MAPPING | Define unambiguous single-/multi-file role/count/order/length/media/correlation contract, then independent fixtures; no aggregate digest invented. |
| R04-G-REPLAY / authority | R06/R07 durable evidence/effect boundaries, horizon/crash/restore, parallel grants/revocations/causal conflicts; E08/E09/E12–E14 and Q15. |
| Q06/Q10/Q24 and G2 | Preserve E02 PARTIAL, E04/E06 dependencies, actual carrier/frame/ordinary-client evidence and independently reviewed final limits. |
| G0/G1/G3 | Independent security/Product review and eventual adoption; production SDK authorization is absent. |

No hash, unsigned rumor, comparison tuple or exported record is a portable document signature or proof of organization/legal authority. PO-005 still defers portable proof. NIP-44 baseline has no FS/PCS; deletion/rotation does not retroactively protect captured history. Keep original hashes/filenames/type and other business metadata inside approved encrypted channels; authenticated recipients can disclose them. Storage retention, legal delivery, complete offline recovery and global effects are not guaranteed.

## Evidence inventory

The NIP corpus remains pinned at `a79e21d90fce5465b50ef385dd368bba99ec4a0b`; see [NIP-01](https://github.com/nostr-protocol/nips/blob/a79e21d90fce5465b50ef385dd368bba99ec4a0b/01.md), [NIP-17](https://github.com/nostr-protocol/nips/blob/a79e21d90fce5465b50ef385dd368bba99ec4a0b/17.md) and [NIP-59](https://github.com/nostr-protocol/nips/blob/a79e21d90fce5465b50ef385dd368bba99ec4a0b/59.md). These references do not assert byte identity with locally reformatted copies.

| Inspected artifact | SHA-256 |
| --- | --- |
| [Accepted R03 draft](R03-encrypted-envelope.md) | `c63b72b7fbc596a97aa46c2b134fa83cd2620330ec37e69433a102e8e26542e6` |
| [JS correlator](../../experiments/shared/correlation.mjs) | `47e6b4d203304404e318fda4d84226ed1a1b055abb566a39181090f2673f51e8` |
| [Attachment consumer/planner](../../experiments/shared/attachment-crypto.mjs) | `e52aaa588b4ff6315bbc7ebc08b2d8786965687e18c6c9f56a75d4b08cc05f16` |
| [E05 source](../../experiments/e05-attachment-crypto/test.mjs) | `e5b0e7f728c2a775497f33ab97eb686ffaabc3c54877baec877acf1281536254` |
| [Unexecuted E06 source](../../experiments/e06-kind15/test.mjs) | `de4b27ce69b4651f350ba55322cb6ee2a6fa2f9ab7d4962397b502f1890ba67f` |
| [E02 machine record](../../experiments/results/E02.json) | `aa46222ca2556570a342d8fe3c574bd96b8c630b9ec0b814f9e4bd7525231508` |
| [E05 machine record](../../experiments/results/E05.json) | `a82dc68bf538cbb026d99b78374b8349dc06fa1547d8b3b44e8591262ae872a3` |
| [E06 gate record](../../experiments/results/E06.json) | `348c3eb912768a7593129a8236efcbaab95d291c9e3cd2eaf812f9a1628cc258` |

[E05 report](../../experiments/results/E05.md), [experimental validation summary](../research/experimental-validation-summary.md), [QA review](../../experiments/results/qa-review.md) and [security review](../../experiments/results/security-review.md) preserve evidence qualifications and earlier failures. These source/artifact pins were read, not used to run cryptography. Acceptance of the proposed RFC/cases for review changes no adapter, experiment result, architecture decision or blocker classification.
