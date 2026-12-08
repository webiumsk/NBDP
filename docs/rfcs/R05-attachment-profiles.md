# R05 — Attachment-profile alternatives and retrieval boundaries

**Status: PROVISIONAL DRAFT — NOT ADOPTED.** Prepared 2026-10-15; Q08/Q19/Q20/Q21/Q27. Uppercase requirements are **proposals**, not approved production profiles, implemented download behavior or universal NIP rules. Independent QA/security review is required. This text authorizes no crypto/network execution, new keys, SDK, storage adapter, browser lab, deployment, new kind/NIP or portable-proof mechanism.

[PO decisions](../decisions/PRODUCT_OWNER_DECISIONS_2026-10-11.md), [ADR0001](../../adr/0001-transport-selection.md), [state](../PROJECT_STATE.md), [roadmap](../ROADMAP.md) and [risk register](../research/architecture-risk-register.md) control scope. Option B remains conditional and vendor-independent; no Satflux, mandatory host or central coordinator is introduced. Parallel-device authority remains required. **E01 PASS140, E02 PARTIAL22, E03 PASS19, E05 PASS25; E04/E06 NOT_EXECUTED.** E04/E06 prerequisites and Q01/Q08/Q13/Q15/Q27 blockers are unchanged. Qualified drafting is not permission to resume the browser lab.

Evidence labels: **OBSERVED** means recorded historical runtime, **SOURCE** means inspection only, **PROPOSED** means candidate clauses/cases, **OPEN** means unresolved review/evidence. No experiment, content-digest/KAT generation, protocol import or attachment request occurred for this draft; primary-specification retrieval is research only and file checksums are provenance only. [R05-cases.json](R05-cases.json) contains abstract NOT_EXECUTED descriptions and hypothetical facts, not ciphertext, signed tokens, runnable vectors or measured results.

## P01 — Alternatives; select a complete tuple before cryptography

| Property | Existing E05 laboratory candidate | Pinned Amethyst alternative |
| --- | --- | --- |
| Primitive | AES-256-GCM through standard libraries | AES-GCM common/JVM producer path |
| Key / nonce / tag | Exactly32 /12 /16 bytes | Default32 /16 /16 bytes, SOURCE only |
| AAD | Empty octets | Inspected ordinary JVM/Android path supplies no AAD; other overloads exist |
| Blob layout | Ciphertext followed by16-byte authentication tag, no nonce prefix | JVM JCE result written directly; source/API-supported appended tag, no actual producer bytes observed |
| Key/nonce encoding | Exact lowercase hex | Source tag builders emit lowercase hex; parser does not itself enforce all lab lengths |
| Evidence | E05 browser Web Crypto/OpenSSL candidate byte agreement and negatives | Source revision `e6f464a1179def75274512b3c5bab921de3bf3d8`; no existing-client file exchange/runtime compatibility |

**OBSERVED:** E05's25 checks support its declared lab construction, including empty/binary/Unicode/large originals, tamper/key/nonce/AAD/commitment negatives and stored-byte planning. They are not Amethyst or Blossom interoperability. **SOURCE:** the [producer inspection](../../experiments/results/producer-profile-evidence.md) distinguishes JVM findings from an uninspected native crypto provider. A16-byte GCM nonce is not inherently a vulnerability; it disagrees with the selected12-byte lab profile. Neither alternative is an adopted production NBDP profile. E06 did not run.

**PROPOSED:** before any encryption/decryption, a reviewed authenticated/local-context selection MUST determine the complete tuple: algorithm/library interface, key/nonce/tag lengths, exact AAD octets or rule, blob layout, key/nonce encodings and commitment/count domains. This list is a conceptual contract, not a new wire profile ID or registry. The generic `aes-gcm` label alone does not identify every parameter. A caller's untrusted hint or nonce length cannot choose the profile.

Require every received field to agree with that selected tuple. Reject unsupported/missing/ambiguous selections and wrong lengths/encodings; do not truncate, pad, normalize, guess by length, trial-decrypt alternatives, change AAD or downgrade after failure. Preserve unsupported-profile evidence without claiming cryptographic corruption. Empty AAD authenticates no extra operation/context metadata by itself; R03 transport authentication and R04 correlation must supply those bindings. A future different AAD rule needs explicit profile review, not a fallback.

**OPEN:** production selection/authenticated capability mechanism, profile/version identifiers, producer compatibility, native-provider bytes and final encoding/parameter vectors. No new cryptographic primitive, nonce choice or NIP amendment is approved here; Q08/Q27 remain blockers.

## P02 — Fresh encryption versus an exact stored copy

**PROPOSED:** each encryption invocation MUST use a fresh unique key/nonce pair under the reviewed profile, including another encryption of identical plaintext. Use reviewed library randomness/nonce management; this draft allocates no generator or custom cryptography. Distinct files/revisions/thumbnails cannot share a pair. Thumbnails remain omitted; do not copy same-key/nonce thumbnail guidance or the inspected batch-cipher construction.

A retry or mirror MUST reuse the exact immutable saved ciphertext and its bound descriptor, without invoking encryption or generating replacement metadata. Copying ciphertext does not consume a fresh encryption pair. If stored bytes, descriptor binding or nonce history is missing/uncertain after crash, concurrency or restore, stop the affected operation pending reconciliation; do not infer a safe unused pair from volatile memory. Preparing a newly encrypted representation requires separate reviewed identity/manifest rules and fresh material, not replacement of an immutable operation's manifest.

**SOURCE gap R05-G-NONCE:** `NoncePlanner` stores an in-memory key+nonce to plaintext-hash map. It rejects distinct-plaintext reuse but permits another claim for identical plaintext. That proves neither a second encryption was prevented nor that a retry actually copied saved bytes. Persistent/concurrent reservation, crash-after-encrypt-before-record, restore rollback, shared devices and durable ciphertext retention remain unimplemented gates; no global nonce/effect guarantee follows from E05 planning checks.

**SOURCE:** the pinned Amethyst report describes a conditional multi-file shared-cipher path. It warrants investigation but was not reproduced as a runtime exploit or a claim about every release. NBDP must not adopt that pattern. This task performs no unsafe reuse trial or upstream contact.

## P03 — Received descriptor and context must qualify first

**PROPOSED:** start only from received metadata whose complete R03 authentication, strict types/tags, role, supplied valid pin and local identity/context rules have passed, followed by reviewed R04 parent/operation/document/member binding. Kind15 content is a URL; it supplies neither authenticated envelope context nor download permission. A caller's expected context is not evidence that an archive file carries it. R03 remote **AND** context archive constraints remain intact; local pin equality is not business authority.

The descriptor must unambiguously bind selected tuple, intended author/peer/context, parent/member/revision, original `ox` and byte count, complete blob `x` and encrypted byte count, and applicable media semantics. This is a requirement on a future reviewed integration, not new wire fields. Same `x` with conflicting key/nonce/profile descriptors must retain both comparands and remain unresolved; never try keys until one decrypts.

R04's multi-file assembly remains **UNSUPPORTED/PENDING_MAPPING_PROFILE** without per-member roles/length/media/order and aggregate relation. Do not borrow top-level document length/media for arbitrary auxiliary files or accept only `files[0]`. A one-blob whole-document relation is a distinct mapping hypothesis, not approval of all manifests. Missing descriptor/mapping data prevents dependent verification/fetch; it is not silently reconstructed from filenames, a URL or an unauthenticated server descriptor.

## P04 — Verification order and exact snapshots

**PROPOSED:** separate authenticated assertions, metadata correlation, encrypted-byte verification, AEAD authentication and original-byte verification. Under a qualified profile/mapping, the intended sequence is:

1. Validate complete trusted descriptor and finite local budgets before acquisition or cryptography. Descriptor validity alone authorizes no request; P05/P06 must also qualify it.
2. Obtain one bounded exact blob snapshot. Count actual complete encrypted entity bytes and require equality with authenticated encrypted count, plus the selected profile's minimum/maximum. Verify SHA-256 `x` over that exact final blob **before AEAD**. Headers/URLs do not substitute.
3. Authenticate/decrypt using the selected complete tuple and received bound key/nonce. Hold all tentative plaintext until AEAD authentication succeeds. No downgrade, alternate-profile/key trial or early consumer callback.
4. Count complete original bytes and verify their exact `ox` and asserted original count. For whole-document attribution, R04 must also bind that original to document commitment/count; auxiliary `ox` need not equal the whole document digest.
5. Tie any verification claim to the same checked bytes/descriptor snapshot and reviewed mapping used later. No parse/normalize/decompress/media execution or business effect is authorized by a successful attachment integrity check.

On mismatch retain bounded asserted-versus-observed facts, stop affected processing and classify the failing stage. Do not release partial plaintext, issue a success receipt or infer sender intent/legal rejection. Changed bytes/metadata after checking invalidate the old claim; a cached URL/hash result is not proof for a new snapshot. Storage handles, immutable buffering/streaming, concurrent writers and total CPU/memory budgets require implementation/security evidence.

**SOURCE gap R05-G-SIZE:** current `consumeAttachment`/browser consumer accepts `key,nonce,blob,x,ox,bytes`, with `bytes` meaning original length. It checks blob range/hash and original authentication/length/hash but has **no expected encrypted-manifest-size argument**. Step2's equality is proposed integration, not a passed E05 per-manifest-size result. Unexecuted E06 source compares length after `arrayBuffer()` acquisition; that is not bounded streaming ingestion or SSRF-safe retrieval. E05 consumer negatives remain scoped evidence; no current code is repaired here.

## P05 — Local retrieval authorization and network boundary

**PROPOSED baseline, not implemented:** an authenticated URL is still untrusted network input. A separately reviewed local action must authorize fetching the specific bound representation, origin and budget. A received message/relay event, same hash, `HEAD`, server list or mirror advertisement cannot trigger it automatically. No network request is authorized by this RFC or its cases.

Before any hypothetical connection, require an approved parser/policy with explicit HTTPS origins (scheme, host, effective port), valid hostname/TLS policy and no URL userinfo, ambiguous host spelling or automatic URI repair. No credentials, original filename, plaintext hash or private metadata in a public URL/query. HTTP/loopback endpoints in historical isolated experiments are not an exception for this proposed retrieval baseline.

Resolve and classify the intended destination under a reviewed adapter. Deny private, loopback, link-local, unspecified, multicast and reserved/metadata-service destinations; explicitly handle mapped/alternative IPv6 and IPv4 spellings instead of trusting host strings. The conservative candidate refuses IPv4-mapped IPv6 input and mixed public/forbidden answer sets rather than recovering an allowed address silently. Exact address ranges, canonical parsing and multi-answer policy require G1/security review; no generic handwritten resolver/filter is selected.

Bind an approved numeric destination at connection creation so later DNS resolution/pooling cannot replace it. Check actual connected peer and TLS hostname/SNI/certificate identity against the approved origin on **every connection/retry**. A prior DNS check, allowlisted hostname or valid certificate alone is insufficient. Unexpected peer/TLS facts stop further requests/body processing. Such a post-connect check cannot erase an already made connection; no claim of zero connection metadata leakage follows. If the adapter cannot enforce these bindings, hold retrieval as unsupported before initiating it.

No implicit environment proxy, service-worker, platform credential, cookie or automatic redirect route is trusted. Proxy use requires its own reviewed authorization/endpoint-resolution/peer/TLS model; seeing only a proxy's IP does not prove the final target is safe. Exact DNS-rebinding, CNAME/mixed-answer, connection-pool and proxy behavior remains **OPEN** for adapter qualification, not a proven checklist result.

The minimal proposed redirect policy is **refuse redirects**. Any future allowed redirect needs finite hops, explicit local authorization and the full origin/DNS/peer/TLS policy at every hop. Never forward credentials/cookies/auth events across origins by default. A same-host/different-port target is a different local origin. An approved URL does not approve its Location target; automatic cross-origin token reuse/signing is forbidden.

## P06 — Finite acquisition, retries and mirrors

**PROPOSED:** declare request/header/body deadlines, total connection and retry counts, concurrency, actual streamed bytes, temporary-storage/memory and complete-operation budgets before action. No unbounded `arrayBuffer()` or waiting for a size promised by the peer. Count blob entity bytes actually received, independent of HTTP transfer framing; EOF and exact authenticated count must agree. `Content-Length`, `HEAD`, chunk sizes and server descriptors are untrusted assertions. Missing/chunked lengths do not exempt the actual cap; conflicting/malformed lengths and truncated/oversized bodies fail the adapter contract.

Accept identity content encoding for the committed blob; refuse automatic compression/decompression or other representation transformations. Hash the complete encrypted object, not HTTP chunk framing or a transformed response. Unexpected compression, partial/range assembly or content transformations require rejection or a separately reviewed exact-byte adapter contract. A media type cannot authorize a parser, preview, external process or script.

Mirror choice is a finite local action among separately qualified candidates. Reapply P05/P07 independently per target and retain immutable blob/descriptor comparison facts; no new encryption on copy. Same cipher bytes can have distinct locator announcements without changing original document identity. A bad/unavailable mirror never permits unchecked content or broader egress. Stop when budget or policy is exhausted and report unavailable/incomplete technical evidence; no guaranteed retention, surviving replica or delivery is inferred. E07 must test independent hosts; two same-code local mirrors and E05 copy planning do not establish that result.

## P07 — Storage authorization domains are adapter-specific

**SOURCE:** pinned Blossom BUD-11 uses kind24242 blob authorization, mandatory verb/action and expiration, past created-at, relevant hash and optional server-domain constraints, encoded as **unpadded base64url**. Its `x` is optional for GET/HEAD but required for applicable modifying actions such as upload/delete/mirror. NIP-98 uses kind27235 with exact absolute request URL and method binding, a reasonable created-at window and **base64** header encoding, not BUD-11's unpadded-base64url rule. A shared `Nostr` header name does not make event kinds, encodings, domains or replay semantics interchangeable. Use the selected standard library/protocol; no novel token or mandatory host is designed here.

BUD-11's `server` is a lowercase **domain**, not an HTTPS URL/full origin/port; absence is standard-valid for all servers. Requiring a server restriction for NBDP client use is a proposed stricter local policy, not a correction to BUD-11. Even a domain-bound token does not by itself cryptographically bind different ports or prove the approved TLS origin. Local exact-origin credential handling remains necessary, while leaked-token replay at other accepting endpoints remains an adapter/security risk.

**PROPOSED:** before signing/sending an auth event, require explicit local scope for selected adapter, intended server/origin, action, target ciphertext commitment, request/body interpretation and freshness. Validate standard-required fields/signature/encoding; refuse mismatches rather than translate a BUD token into NIP-98 or vice versa. Apply applicable hash requirements even when a standard makes some read claims optional only under a separately reviewed local policy. Do not claim every optional hash/payload is universally mandatory by NIP/BUD itself.

For NIP-98, exact `u` includes the request's query and `method` is bound. Its body-payload commitment is client-SHOULD/server-MAY at the pin, not universal mandatory server verification. A stricter local body-binding policy needs explicit review. Body/URL normalization, redirect requests and auth encoding must follow the selected adapter's reviewed interpretation; never sort/repair a signed URL implicitly.

Expiration/freshness does not prove one use or harmless replay. Upload, delete, mirror, read and management permissions are distinct; an arbitrary challenge cannot authorize destructive operations. Cross-origin migration needs new local authorization and appropriately scoped credentials, not token forwarding. Token consumption/replay, body hashing, audience/domain ambiguity, retries, clock window and storage-host conformance require E07/R06/R07 review. No storage/experiment endpoint was contacted, no event was signed and no production credential is introduced.

## P08 — Privacy, evidence and open gates

| Boundary | Expected information and limitation |
| --- | --- |
| Blob operator / TLS terminator | Ciphertext `x`, encrypted size, locator/path, IP/timing and possibly AUTH principal/actions; these can correlate copies/access. Encryption does not hide them. |
| Relay operator | Outer recipient/timing/size and applicable relay AUTH; not blanket endpoint anonymity. |
| Passive TLS observer | Endpoint/traffic metadata differs from application-layer operator visibility; do not claim it sees decrypted tags/tokens simply because an operator can. |
| Encrypted application metadata | Key/nonce, original `ox`, original filename/media/type, private context/manifest/commitments; keep out of public paths, logging, analytics and referrers. |
| Authorized endpoints | Can read/disclose plaintext and secrets; transport cannot prevent authorized disclosure or fix a compromised device. |

Use opaque public object/MIME naming and minimize disclosures; a download challenge must not cause original document metadata or keys to be sent to a host. No new public invoice index, metadata event or third-party compliance disclosure is introduced. Telemetry/cache/exception redaction, CORS/credential behavior, upload-principal separation and privacy-preserving proxies need explicit review/evidence, not assumed anonymity.

The [case corpus](R05-cases.json) retains prior/new descriptor comparands where conflicts/reuse are discussed. All labels/predicates are conceptual; successful-looking checks are hypotheses, not actual crypto/network outcomes. No case authorizes fetch, encryption or effect. Existing lab statuses, R03/R04 proposals and their source gaps remain unchanged.

| OPEN gate | Required decision/evidence |
| --- | --- |
| R05-G-PROFILE / Q08/Q27 | Complete approved tuple/selection/encoding/AAD/layout and independent real producer/consumer evidence; no length-guess compatibility claim. |
| R05-G-NONCE | Durable concurrent/crash/restore-safe pair management and exact saved-copy behavior, including multi-device limits; no volatile planner guarantee. |
| R05-G-SIZE / R04 mapping | Received encrypted/plain count/commitment binding, immutable snapshot and multi-file contract; E06 remains gated and unexecuted. |
| R05-G-FETCH / Q19 | Exact parser/origin/address/DNS/peer/TLS/proxy/redirect/streaming budgets and independent E07 tests; no current safe-download implementation. |
| R05-G-AUTH / Q20 | Selected BUD/NIP encoding/audience/action/hash/body/freshness/replay policy and host conformity; no new token format. |
| R05-G-PRIVACY / Q01/Q21 | Boundary-specific metadata/logging/credential/CORS/egress evidence and sensitivity review; E15. |
| G1/G2/G3 | Independent review/adoption and required experiments before any SDK authorization; baseline has no FS/PCS, portable proof, legal delivery or global exactly-once claim. |

## Pinned evidence

| Artifact/reference | Evidence scope |
| --- | --- |
| [E05 report](../../experiments/results/E05.md) / [record](../../experiments/results/E05.json) | OBSERVED25 historical candidate checks; no existing-client/storage-host runtime compatibility. |
| [E06 report](../../experiments/results/E06.md) / [gate](../../experiments/results/E06.json) | NOT_EXECUTED, zero assertions; prepared received-metadata/download code is SOURCE only. |
| [Producer inspection](../../experiments/results/producer-profile-evidence.md) | Amethyst pin `e6f464a1179def75274512b3c5bab921de3bf3d8`, static JVM/Android parameters and conditional batch concern. |
| [Consumer/planner](../../experiments/shared/attachment-crypto.mjs) | SHA256 `e52aaa588b4ff6315bbc7ebc08b2d8786965687e18c6c9f56a75d4b08cc05f16`; encrypted-size and volatile-planner gaps remain. |
| Producer report / E05 record / E06 record SHA256 | `72f61c570854611e29f75e4bbdf20a09092507dcb1c333f19d2270c967253fa3` / `a82dc68bf538cbb026d99b78374b8349dc06fa1547d8b3b44e8591262ae872a3` / `348c3eb912768a7593129a8236efcbaab95d291c9e3cd2eaf812f9a1628cc258`. |

Primary pinned references: [NIP-17](https://github.com/nostr-protocol/nips/blob/a79e21d90fce5465b50ef385dd368bba99ec4a0b/17.md), [NIP-98](https://github.com/nostr-protocol/nips/blob/a79e21d90fce5465b50ef385dd368bba99ec4a0b/98.md), [BUD-01](https://github.com/hzrd149/blossom/blob/b5bd2801d1763aa635fc8fea7a76597e0eb18990/buds/01.md), [BUD-02](https://github.com/hzrd149/blossom/blob/b5bd2801d1763aa635fc8fea7a76597e0eb18990/buds/02.md), [BUD-11](https://github.com/hzrd149/blossom/blob/b5bd2801d1763aa635fc8fea7a76597e0eb18990/buds/11.md), [BUD-12](https://github.com/hzrd149/blossom/blob/b5bd2801d1763aa635fc8fea7a76597e0eb18990/buds/12.md) and [RFC5116](https://www.rfc-editor.org/rfc/rfc5116.html). Follow [R03 review](R03-review.md) and [R04 review](R04-review.md) for prior accepted provisional text and retained source findings. This draft's acceptance would remain provisional; it closes no architectural blocker and repairs no adapter.
