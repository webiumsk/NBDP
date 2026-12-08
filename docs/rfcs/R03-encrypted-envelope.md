# R03 — Encrypted envelope: provisional candidate

**Status: PROVISIONAL DRAFT — NOT ADOPTED.** Updated 2026-10-15. Scope: R03 and canonical Q04/Q06/Q07/Q10/Q24. Independent review of these repository bytes remains required. Uppercase MUST/MUST NOT below expresses a **proposal for NBDP-aware implementations**, not approved architecture, current adapter behavior or a new requirement on ordinary Nostr clients.

This draft makes no implementation change and authorizes no experiment, browser-lab expansion, SDK, deployment, new NIP or event kind. [PO decisions](../decisions/PRODUCT_OWNER_DECISIONS_2026-10-11.md), [ADR0001](../../adr/0001-transport-selection.md), [state](../PROJECT_STATE.md), [roadmap](../ROADMAP.md) and the [risk register](../research/architecture-risk-register.md) remain authoritative. Option B is conditionally accepted; NBDP stays vendor-independent and separate from Satflux. Parallel authorized-device decisions remain required; no single-writer fallback is selected.

## Evidence and approval boundary

The [validation summary](../research/experimental-validation-summary.md#rfc-readiness) permits qualified R03 drafting. Canonical results remain **E01 PASS140, E02 PARTIAL22, E03 PASS19, E05 PASS25, E04/E06 NOT_EXECUTED**. Ordinary-client rendering/tag-preservation evidence is missing. E04 requires E01+E02 PASS; E06 requires E01+E02+E05 PASS and a reviewed file profile. This draft changes no dependency or Q classification. **Q01/Q08/Q13/Q15/Q27 remain BLOCKER.**

Four labels distinguish evidence:

- **OBSERVED:** outcomes actually recorded in existing experiment reports/machine records; no rerun occurred for this draft.
- **SOURCE:** current implementation/specification inspection, not new runtime evidence.
- **PROPOSED:** candidate clauses and new case expectations requiring review and later authorized implementation/testing.
- **OPEN:** unresolved G1 text/approval or G2 evidence; drafting does not close it.

The [frozen experimental profile](../../experiments/shared/candidate-profile.md) supplies lab-only identifiers `NBDP/experiment`, version1 and context `synthetic`. Its16KiB and other numeric limits are **laboratory candidates**, not adopted production bytes, identifiers or budgets. The abstract [case descriptions](R03-negative-cases.json) are all **NOT_EXECUTED**; they are not signed-wire vectors, ciphertext fixtures or a passing regression suite.

## C01 — Existing transport; narrower application subset

**SOURCE/PROPOSED:** retain existing NIP-44 v2, signed kind13 seals, persistent kind1059 wraps and unsigned kind14 textual rumors as the envelope candidate. No custom cryptography is introduced. Kind15 retains its existing file meaning and supplies no independent business operation.

The reference NIP corpus is pinned to [a79e21d90fce5465b50ef385dd368bba99ec4a0b](https://github.com/nostr-protocol/nips/tree/a79e21d90fce5465b50ef385dd368bba99ec4a0b): [NIP-01](https://github.com/nostr-protocol/nips/blob/a79e21d90fce5465b50ef385dd368bba99ec4a0b/01.md), [NIP-17](https://github.com/nostr-protocol/nips/blob/a79e21d90fce5465b50ef385dd368bba99ec4a0b/17.md), [NIP-44](https://github.com/nostr-protocol/nips/blob/a79e21d90fce5465b50ef385dd368bba99ec4a0b/44.md), [NIP-59](https://github.com/nostr-protocol/nips/blob/a79e21d90fce5465b50ef385dd368bba99ec4a0b/59.md). These are pinned references, not a claim about latest upstream changes.

One recipient and exact two-cell inner `p` tags below are a **proposed bilateral NBDP subset**. Broader Nostr messaging permits multiple recipients/groups and relay hints. Such valid broader traffic can be outside this candidate without being invalid NIP traffic. Do not strip hints, discard malformed tags to recover an apparent recipient, reorder tags or rewrite content to force acceptance: those fields are authenticated/hash-bound. Carrier compatibility remains Q06/Q24 evidence, not a kind allocation decision.

## C02 — Ordered validation and no early handoff

**PROPOSED:** validate an immutable input snapshot in this order. A failure stops downstream processing; it cannot trigger weaker decryption, file fetching or business effects. Stage labels are local draft references, not public wire error codes.

| Stage | Required checks before proceeding |
| --- | --- |
| S0 local inputs | Closed role and supplied local selector formats under C03. Refuse invalid local configuration before parsing/decryption. |
| S1 outer | Apply encoded resource/UTF-8/strict JSON bounds; exact signed-event shape; kind1059; exact outer `[["p", localPubkey]]`; recompute NIP-01 ID and verify signature **before outer decryption**. Never trust a mutable-object cached verification result. |
| S2 seal | NIP-44 v2 outer decryption; strict signed-event shape, kind13, empty tags; recompute/verify seal ID/signature **before inner decryption**. |
| S3 rumor | Strict unsigned shape; permitted kind14/15; recomputed NIP-01 rumor ID; rumor author equals authenticated seal author; general tag types/counts. No handoff yet. |
| S4 routing | Full named-`p` validation under C04; incoming local-recipient or archive own-author checks; exact equality with a supplied valid sender pin. No absent-pin enrollment assertion. |
| S5 classification/schema | Kind14 classification, supported version/required features, schema and `from`/`to` bindings under C06/C07. Kind15 takes C08's metadata-only branch **after all S4 checks**. |
| S6 archive attribution | Kind14 archive conversation matching requires both independently supplied local expectations and authenticated object fields under C05. Never infer a context for kind15 from its URL or caller expectation. |

Signed events contain exactly `id,pubkey,created_at,kind,tags,content,sig`; unsigned rumors exactly those fields without `sig`. IDs/public keys are lowercase64hex; signatures lowercase128hex. Event `kind` is integer0..65535, timestamp integer0..9007199254740991, content a string. These are profile restrictions, not a universal event-extension policy.

**OBSERVED:** E01's invalid outer ID/signature cases reject with decrypt counters `[0,0]`; invalid seal signature rejects with `[1,0]`. These demonstrate invocation order for those cases, not constant-time behavior or complete memory safety. A convenience helper accepted an invalid outer signature in a recorded observation; explicit validators rejected it. Helper decryption success is not full validation.

## C03 — Closed local role and optional valid sender pin

**PROPOSED:** `role` MUST be supplied locally as exactly `incoming` or `archive`. Missing/null/unknown/non-string selectors refuse at S0. The wire and outer recipient cannot select this role. A valid `expectedSender`, when supplied, MUST be a lowercase64hex public-key string and MUST equal the authenticated rumor/seal author at S4. A supplied malformed value, including null/empty string/boolean/object, refuses at S0. Absence means the property was not supplied; it is not equivalent to a supplied null value.

Without `expectedSender`, authenticated inbox/schema acceptance may be possible, but MUST NOT assert an enrolled peer, matched enrolled conversation or business authority. With it, equality establishes that key match only. R02/R07 enrollment, device delegation and business authority are separate unresolved policies. No default role or pin normalization is proposed.

**SOURCE gap G-ROLE-PIN:** JavaScript currently defaults a missing role to `incoming`; both adapters treat non-`archive` values as incoming. JS tests a pin only when truthy; Rust tests it when `as_str()` returns a string. Empty string therefore bypasses JS's pin test but causes Rust's equality rejection; null/false/0 bypass both; some truthy non-strings reject in JS but are ignored in Rust. These are **source-derived predictions, not newly executed outcomes**. Neither adapter implements the proposed common S0 contract. No new approved error code is allocated here.

## C04 — Count every named `p` before extracting its value

**PROPOSED:** general tag shape MUST be checked at S3: array of at most64 tag arrays, at most8 string cells per tag. Non-string cells reject there. At S4, count **every tag whose first cell is exactly `p`**, including malformed tags lacking a second cell. Require exactly one named `p`, with exactly two cells, the second a lowercase64hex key. An empty/no-recipient tag, duplicate named `p`, extra relay-hint cell or invalid key is outside this bilateral candidate. Do not filter invalid `p` entries before counting.

**SOURCE gap G-P-TAGS:** JS `ps()` counts every named `p`; Rust `peers()` uses `filter_map` and drops a missing second cell. Thus signed/hash-valid `[["p", B], ["p"]]` is a reachable potential disagreement: JS counts two and rejects; Rust selects only B. No new regression was executed. By contrast `[["p", B], ["p", ""]]` is counted by both and rejected; `null`/numeric second cells fail both general shape checks before recipient extraction. A single `["p", B, "wss://hint"]` is currently accepted by both and is broader valid Nostr syntax; rejecting it here is a proposed subset change, not a demonstrated repair of NIP conformance.

## C05 — Incoming versus archive; remote recipient AND context

**PROPOSED:** incoming requires inner recipient = local key. Archive requires authenticated seal/rumor author = local key, while preserving the remote inner recipient. In recognized kind14 envelopes, `from` MUST equal authenticated author and `to` MUST equal the unique inner recipient on both paths. An optional archive sender pin compares to the **local author**, not the remote peer.

Positive kind14 archive conversation attribution additionally requires **both** locally supplied `expectedRemoteRecipient` and `expectedContext`. Supplied values must respectively be lowercase64hex and a nonempty valid-Unicode string; malformed supplied values refuse at S0. Missing either is permitted only as unmatched archive handling. Compare the remote expectation to authenticated inner `p`/envelope `to`, and context expectation to authenticated envelope `context`, by exact value, with no trimming or normalization.

If either expectation is missing or either comparison differs, the outcome MUST be **unmatched authenticated archive**: preserve the authenticated bytes/metadata under bounded local retention policy; no assertion that the requested conversation matched, no incoming dispatch, no file handoff/fetch or business effect. A context match cannot compensate for a remote mismatch, or vice versa. Reject an invalid envelope at its earlier stage rather than promote it to unmatched-but-valid archive. A supplied sender-pin mismatch remains an S4 rejection, not an unmatched-archive exception.

**SOURCE gap G-ARCHIVE-CONTEXT:** current APIs have no expected-remote or expected-context parameter. They check local archive author and envelope-to/inner-peer equality, plus only fixed envelope context `synthetic`; they do not bind the caller's requested conversation. Existing archive positives demonstrate that narrower scope. Rust's `conversation` operation derives a cryptographic conversation key; it is not application-context validation.

Even a matching tuple gives local attribution only, not verified enrollment, business authority or a globally unique conversation identifier. The lab context `synthetic` is coarse and does not identify a production workflow, organization or authorization domain. Production context syntax, scope, collision handling and identity binding remain R04/R07 decisions. For archive kind15, C08 applies: caller context is not evidence that the file rumor carries that context.

## C06 — Same rumor; distinct identifiers and no downgrade

**PROPOSED:** construct one canonical rumor and separately seal/wrap that **same rumor** to peer and sender. Preserve all six unsigned fields: ID, author, timestamp, kind, ordered tags and exact content string. A sender self-wrap's outer `p` is local while its inner `p` and envelope `to` remain the remote peer. Do not rewrite the archived rumor to make its inner recipient local.

Outer ID identifies a particular transport wrapper. Rumor ID commits to existing NIP-01 serialization of `[0,pubkey,created_at,kind,tags,content]`. Envelope ID is the lab application identifier. Fresh wrapping keys/ciphertexts/outer IDs do not define a new logical operation. JSON formatting/key order of the enclosing rumor object is not the rumor hash domain, but the exact **content string** and ordered tags are. Durable replay/conflict/effect rules remain R04/R06/E09; archive non-dispatch does not prove global once-only effects.

**SOURCE/PROPOSED lab classification:** only content starting with the literal first character `{` is parsed as candidate JSON. Parsed content without exact `protocol:"NBDP/experiment"` is non-dispatching chat. Leading whitespace/BOM currently is not recognized as an envelope; malformed leading-object text, such as `{"protocol":`, rejects as `json`. Keep this reproducible lab behavior explicit rather than silently salvaging/trimming. Production recognition of object-like ordinary chat, arrays, whitespace/BOM and malformed discriminators remains OPEN with R08.

A recognized lab envelope requires integer version1 and exact empty `required:[]`. Unknown version or required feature fails explicitly, never silently ignored. Unknown top-level fields reject under the lab schema. Crypto/version failures MUST NOT trigger NIP-04/plaintext fallback. Optional extensions/capability negotiation require future reviewed rules; none are allocated here.

## C07 — Bounded lab schema and parsing

**PROPOSED candidate schema:** required fields are `protocol,version,type,id,from,to,context,required,document`; optional `files,note`; no others. Values are `NBDP/experiment`,1,`document`,lowercase64hex ID, authenticated endpoint bindings,`synthetic`,empty array and the document object below. These names are lab-only, not production registration.

| Object/field | Lab constraint |
| --- | --- |
| `document` | Exact fields `id,revision,sha256,bytes,media` |
| Document ID/hash | Lowercase64hex each; assertions, not portable signatures |
| Revision | Integer1..9007199254740991; not timestamp-based supersession authority |
| Original byte count | Integer0..1048576 |
| Media | Nonempty string; no trusted MIME/parser behavior implied |
| `files` | Optional array of at most16 exact `{x,ox,size}` objects; absent/empty means no blob in the lab candidate |
| File commitments | Lowercase64hex `x`/`ox`; exact correlation/commitment domains remain R04/R05 |
| File size | Decimal string, no sign/leading zero, value16..1048592 |
| `note` | String, bounded by enclosing input; no active markup authorization |

JSON keys MUST be unique after escape decoding at every object level (`x` equals `\u0078`). Lab nesting maximum32 counts objects/arrays, not scalar values. Numeric tokens use integer spelling, excluding fractions, exponents and negative zero; typed schema ranges above forbid rounded/unsafe values and boolean/string substitution. **Proposed additional rule:** reject malformed raw UTF-8 and unpaired surrogate values; preserve valid Unicode without normalization. Raw-byte/surrogate coverage still needs independent vectors.

**SOURCE/OPEN limits:** outer adapters check `UTF8(wire).length+10 <= cap`, default16384, modeling a publication EVENT wrapper allowance. It is not complete subscription/HTTP frame accounting or measured E04 performance. The helper JSON ceiling is2,000,000 UTF-8 bytes. JS prescans depth; Rust measures after parsing, so matching tested rejections do not prove equal allocation behavior. Per-field note/media/tag-string caps, cumulative decode budgets and CPU/queue/allocation protections remain OPEN. No final16KiB production cap is adopted.

Hash exact original document bytes without JSON canonicalization, decoding/re-encoding or Unicode normalization. Accepting a commitment field authenticates its assertion; it does not prove unavailable document bytes match it. Existing fixture hashes may be synthetic placeholders. E02 file stubs are metadata only; `READY` there is not download/integrity verification.

## C08 — Kind15 and zero unintended effects

**PROPOSED:** kind15 MUST pass S0–S4 authentication, complete tag validation, role/local-recipient and supplied valid pin checks **before any file-path handoff**. A failure leaves handoff/dispatch/fetch counters zero. A validated file rumor alone cannot create a document operation, receipt, URL fetch or business effect.

**SOURCE gap G-KIND15-CONTEXT:** this draft permits only bounded **pending file metadata classification**, with no file callback or download implementation authorized. Any eventual handoff needs the separately reviewed R04/R05 correlation/security contract. Kind15 content is a URL, not a recognized envelope context. For archive kind15, an `expectedContext` supplied by the caller—even `synthetic`—does not authenticate the object context. Keep it pending/unattributed; do not invent a private context tag, borrow a same-URL envelope or treat caller expectation as proof. R04/R05 must bind validated envelope/author/peer/commitments before context-qualified file handling.

Archive, chat and file-only outcomes MUST NOT become incoming business effects. Even a valid incoming envelope requires independent receiver/business-authority policy before real effects. Unsupported/malformed input cannot automatically invoke a public reply, file fetch or compliance integration. These clauses propose safety boundaries; no business state machine is implemented.

## Review cases, source pins and remaining gates

[R03-negative-cases.json](R03-negative-cases.json) contains proposed negative **and positive control** descriptions for C03–C05/C08. It uses the public A/B/C identities already in existing fixtures, no secret material or new keys. Inputs are abstract stage snapshots with explicit valid-prefix assumptions; mutating them does not produce a valid signed/hash-bound wire. Future end-to-end tests must build actual coherent fixtures and verify stage ordering under separate authorization. Corpus outcome labels are local descriptions, not adopted wire error codes.

**OBSERVED references:** [E01 report](../../experiments/results/E01.md), [E01 machine record](../../experiments/results/E01.json), [retained corpus](../../experiments/fixtures/generated/E01-validation-corpus.json) include `positive-peer`, `positive-archive`, `wrong-role-archive`, outer/seal authentication, duplicate/deep JSON, version/feature, revision-safe-max/unsafe-revision and typed-file cases. [E02](../../experiments/results/E02.md), [machine record](../../experiments/results/E02.json) and [bidirectional wires](../../experiments/fixtures/generated/E02-bidirectional-wires.json) show both directions/roles on two relays, chat/foreign-protocol non-dispatch and metadata-stub reordering. They do not execute this new corpus. [QA](../../experiments/results/qa-review.md) and [security](../../experiments/results/security-review.md) preserve initial failures and scoped remediation.

| Source/evidence | SHA-256 |
| --- | --- |
| [JS adapter](../../experiments/shared/transport.mjs) | `0c6f43c1f17b6b898b05cebb72f43dfacf19cfbb2203bbd2d4c7676abf39fb18` |
| [Rust adapter](../../experiments/shared/rust/src/main.rs) | `95e05dde513e57d5e32830e8639632f34627bb34239c7e5916096fd3686edcba` |
| [Frozen lab profile](../../experiments/shared/candidate-profile.md) | `d0c49184fc3c11e3f37c914dba222216222335f7ea799efe38a03f768aaa0772` |
| Existing E01 corpus | `8b97d11a10727902c2bbdd2beb7bf23dbb3396d8b96e1c1d9a1a14b52645cdd1` |
| [Existing positive rumor](../../experiments/fixtures/generated/E01-positive-rumor.json) | `fcb5bb7138a4dc92c70d058db2ed2a96d822527f4116e2933c4cbb64cf7d767e` |
| Existing E02 bidirectional wires | `1e491482910b5e56438c8d4f273c63f1f7ffd335f25d122fc0a7102ab9ceea8c` |

These pins describe the inspected experiment revision, not implementation of the new clauses. The [environment manifest](../../experiments/results/environment.json) records nostr-tools2.25.2 and Rust Nostr0.45.5/toolchain provenance. Shared fixtures do not make ordinary-client UI evidence or a third independent crypto implementation.

| Open ledger | Required decision/evidence |
| --- | --- |
| G-ROLE-PIN / G-P-TAGS | Review proposed local-input contract/bilateral subset; independently implement and run coherent regressions later. Current adapters remain unchanged. |
| G-ARCHIVE-CONTEXT | Define local expectation API, exact authenticated comparison and unmatched retention; both recipient and context required. No current API repair is claimed. |
| R04/R05 | Exact bytes/revisions/conflicts/file commitments/context correlation; E06/E07/E09 and Q08/Q27. No portable proof or automatic URL trust. |
| R06/R07 | Receipts, durable replay, authorization/revocation/freshness, parallel causal decisions and effect domains; E08/E09/E12–E14 and Q15. |
| R08 / Q07 | Production identifiers/context/version, optional extensions, recognition/downgrade/privacy and capability vectors. |
| Q06/Q10/Q24 / G2 | Complete ordinary-client evidence or retain honest PARTIAL; then respect E04/E06 prerequisites. Final carrier/limits need reviewed evidence. |
| G0/G1/G3 | Independent security/Product review of threat model and exact normative clauses; production SDK authorization absent. |

Safe ordinary-client JSON display without business interpretation is acceptable. Missing capability/evidence can correctly leave E02 PARTIAL while qualified RFC work progresses; no automatic blocker or silent dependency waiver follows. A reproduced destructive renderer, corruption or false archive incoming effect needs scoped triage. Baseline NIP-44 has **no FS/PCS**. A relay or TLS-terminating operator can observe outer recipient/timing/size; a passive TLS observer has a different view, as specified in the [transport threat boundaries](../research/transport-boundaries.md). No guaranteed retention/deletion/delivery, organization/legal authority or portable document signature is asserted. Acceptance of this draft for review is not G1 adoption, G2 conformance or permission to resume the browser lab.
