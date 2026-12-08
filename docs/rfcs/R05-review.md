# R05 candidate review and handoff

Status: ACCEPTED_FOR_PROVISIONAL_DRAFT_ONLY after independent QA/security review,
2026-10-15. This record concerns provisional documentation and abstract case
descriptions. It grants no normative profile adoption, implementation permission or
experiment execution. Actual independent decisions and exact stopped hashes follow.

## Scope and acceptance

The Product Owner authorized continuing qualified RFC drafting after R03/R04. The
deliverables are a repository-resident [R05 candidate](R05-attachment-profiles.md) and
[abstract case descriptions](R05-cases.json), followed by independent QA/security
review and static documentation/data checks. This task executes no experiment, crypto
vector, download, browser probe or implementation. No commit or PR is created.

The coordinator owns this review, index, state and roadmap. Architect
`/root/e02_browser_probe_architect` owns only the R05 candidate and case corpus.
Researcher `/root/e02_chrome_sandbox_research` supplies read-only primary-source
analysis. Independent reviewers `/root/e02_control_qa` and
`/root/e02_ingress_security` author neither candidate nor implementation.

Acceptance requires complete profile alternatives without adopting a production wire
profile; explicit fresh-encryption versus stored-ciphertext retry semantics; separate
assertion, actual encrypted-byte count/hash, AEAD and original-byte count/hash stages;
locally authorized and bounded retrieval; storage-auth/privacy boundaries; and explicit
open integration, durability and multi-file decisions. Every proposed case must remain
NOT_EXECUTED. Existing architectural decisions, classifications and evidence must remain.

## Source findings to preserve

- The experimental crypto profile is AES-256-GCM with a 32-byte key, 12-byte nonce,
  16-byte tag, empty AAD and ciphertext followed by tag; key/nonce strings are strict
  lowercase hex. E05 PASS25 covers scoped independent browser/OpenSSL crypto checks.
  It is not whole-client, storage, safe-download or durable-allocation evidence.
- The pinned Amethyst default producer has a 32-byte key and 16-byte nonce. JVM source
  uses a 128-bit tag and the inspected ordinary encryption path does not add AAD.
  This is SOURCE evidence, not executed client/native-provider interoperability.
  A 16-byte nonce is not intrinsically unsafe; it differs from the closed lab profile.
  The shared batch-cipher reuse concern remains conditional SOURCE analysis.
- The current consumer receives `key, nonce, blob, x, ox, bytes`; `bytes` means original
  length. It checks blob bounds/hash, authenticated decryption and original length/hash,
  but has no expected encrypted manifest-size argument. It supplies no general
  document-member mapping, network policy or complete-profile negotiation.
- The nonce planner stores pair-to-plaintext-digest claims in a volatile Map. It rejects
  different-plaintext reuse but permits repeated identical-plaintext claims. It proves
  neither fresh-pair allocation across crashes/devices nor that a retry copied stored
  ciphertext. New encryption must not be confused with immutable-byte retransmission.
- Prepared E06 retrieval reads a complete response buffer before checking its size.
  Historical local browser routes and loopback mirrors do not prove production SSRF,
  DNS-rebinding, credential, redirect, streaming-limit or sandbox safety. E06 is still
  NOT EXECUTED and did not perform a new transfer in this task.
- R03 authentication/local roles and R04 correlation/byte domains remain preconditions.
  A valid assertion or matching locator never grants automatic download permission.
  Current general multi-file assembly and durable replay/effects remain unresolved.

## Preserved source/evidence pins

| Artifact | SHA256 |
| --- | --- |
| [Crypto consumer](../../experiments/shared/attachment-crypto.mjs) | `e52aaa588b4ff6315bbc7ebc08b2d8786965687e18c6c9f56a75d4b08cc05f16` |
| [Lab profile](../../experiments/shared/candidate-profile.md) | `d0c49184fc3c11e3f37c914dba222216222335f7ea799efe38a03f768aaa0772` |
| [Producer source inspection](../../experiments/results/producer-profile-evidence.md) | `72f61c570854611e29f75e4bbdf20a09092507dcb1c333f19d2270c967253fa3` |
| [E05 result](../../experiments/results/E05.json) | `a82dc68bf538cbb026d99b78374b8349dc06fa1547d8b3b44e8591262ae872a3` |
| [E06 result](../../experiments/results/E06.json) | `348c3eb912768a7593129a8236efcbaab95d291c9e3cd2eaf812f9a1628cc258` |

Researcher report `RESEARCH-R05-PROFILES-RETRIEVAL-AUTH-20261015` independently
compared these sources with pinned primary specifications. It performed source
retrieval only, with no client, crypto or network experiment. The report distinguishes:

- [RFC 5116 section 5.2](https://www.rfc-editor.org/rfc/rfc5116.html#section-5.2)
  fixes its AEAD_AES_256_GCM key/nonce/tag lengths; empty application AAD is a lab choice.
  [WebCrypto 2017](https://www.w3.org/TR/2017/REC-WebCryptoAPI-20170126/#aes-gcm-operations)
  supports more choices; flexibility is not profile negotiation.
- [NIP-17](https://github.com/nostr-protocol/nips/blob/a79e21d90fce5465b50ef385dd368bba99ec4a0b/17.md)
  leaves encrypted size optional and does not settle the complete attachment tuple.
  Stronger mandatory NBDP checks here remain proposed application restrictions.
- [BUD-11](https://github.com/hzrd149/blossom/blob/b5bd2801d1763aa635fc8fea7a76597e0eb18990/buds/11.md)
  uses kind 24242 and unpadded base64url; optional server tags are domain names,
  not exact full-URL/scheme/port bindings. A missing server tag permits all servers.
  Blob x binding is optional for GET/HEAD and required for the specified mutating
  actions. Inspected SHA256:
  `d041bd4e1a6706726572079c9ec802c0591ca9a4dca1fc381311824462cd138f`.
- [NIP-98](https://github.com/nostr-protocol/nips/blob/a79e21d90fce5465b50ef385dd368bba99ec4a0b/98.md)
  uses kind 27235 and base64, exact absolute URL including query and HTTP method.
  A 60-second freshness window is suggested; body-hash requirements are client SHOULD
  and server MAY. Inspected SHA256:
  `2ad4e547d7ce8a6e311f05480f1872953da58bac6bae92d31ec4172230b36393`.
- The shared `Nostr` HTTP scheme does not make those token formats interchangeable.
  Narrower locally permitted server/action/hash/time policy is distinct from universal
  standard validity. Expiry is not proof of single use; no new token format is proposed.
  BUD-11's illustrative token is not treated as a verified positive vector.

## Independent final review

The author stopped all writes before both final reviews. The coordinator transcribes
the following genuine reports from separate read-only subagent sessions:

| Role / actual session | Final review ID | Decision |
| --- | --- | --- |
| QA `/root/e02_control_qa` | `QA-R05-REPOSITORY-RFC-AND-CASES-20261015` | ACCEPTED_FOR_PROVISIONAL_DRAFT_ONLY |
| Security `/root/e02_ingress_security` | `SECURITY-R05-DURABLE-PROVISIONAL-DRAFT-20261015` | ACCEPTED_FOR_PROVISIONAL_DRAFT_ONLY |

| Exact reviewed artifact | Bytes | SHA256 |
| --- | --- | --- |
| [R05 RFC](R05-attachment-profiles.md) | 22943 | `2b17edf13ff93b625444554d5ead0efb1613b337bfaa8dfd0160a5369a74a88d` |
| [40 case descriptions](R05-cases.json) | 28365 | `d30ac30b829dca44a1733cbf9d53d81d5415009ebd687440ffec4eb35e251e19` |

Both independently read the complete RFC, base and all 40 cases, current index/state/
roadmap and the honestly pending review record. They verified the exact RFC/corpus
hashes themselves; no material finding or HOLD required remediation. Both checked
the scoped consumer/producer/result pins and unchanged R03/R04 artifacts. QA additionally
verified the 85 protected evidence hashes and five original prefixes.

Both accepted the distinction between complete profile selection and unsupported
source alternatives; strict proposed invocation uniqueness and weaker volatile planner
claims; immutable saved copies; actual encrypted count/hash before AEAD; original
count/hash and same-snapshot continuity; and local network authority independent of
authenticated metadata. Neither inferred existing safe retrieval, multi-file assembly,
production profile negotiation or durable allocation from historical E05 evidence.

Both explicitly checked the retained prior/requested encryption/copy records and the
two descriptors in the same-x/different-key case. Combined DNS/auth negatives are
described as combined cases, not isolated executed coverage of every condition.
Hypothetical downstream success predicates do not authorize processing after an earlier
refusal. No case creates a measured outcome, computed commitment or valid auth token.

For source attribution, QA independently read the retained NIP-98 text. Its local
copy has one extra final LF; removing precisely that LF matches the upstream pin, so
local and upstream raw-byte identity are not conflated. QA's BUD-11 attribution relies
on the actual researcher's pinned primary retrieval, not an absent local BUD-11 copy.
Security independently read the pinned raw BUD-11 primary text and NIP-98 text; its
primary-source reading was research only, not a storage endpoint or network experiment.
The durable URLs and source hashes above do not depend on a temporary local source copy.

Acceptance covers provisional text and abstract descriptions only. Remaining gates
include normative complete-profile selection, real producer/consumer compatibility,
durable crash/concurrency/restore-safe pair/ciphertext management, byte-count/mapping/
snapshot integration, enforceable network and authorization adapters, E07/E15 privacy/
host evidence and R06/R07 durable replay/parallel authority. No G1/G2/G3, Q or E status
is promoted. The author did not approve their own security or QA outcome.

## Actual validation

- `python3 scripts/validate-workflow.py`: PASS; five roles/five skills, all 85 protected
  evidence hashes and five original prefixes match the unchanged baseline.
- Static R05 data/document inspection: PASS; strict JSON (no duplicate keys/non-finite
  numbers), 40 unique NOT_EXECUTED descriptions, valid clause/gap/stage references and
  63 mutation paths with existing parents. Proposed outcomes were not evaluated.
- All actual-work counters remain zero and outcome evaluation remains false. The
  corpus uses opaque comparands and hypothetical predicates, not generated crypto
  material, signed tokens, downloaded bytes or observed validation outcomes.
- Portable Markdown links/anchors and fences resolve across nine current RFC/state/
  roadmap files. The new files have no trailing whitespace. All seven pre-existing
  R03/R04 artifacts remain byte-identical to the captured pre-task inputs.
- Final RFC/corpus bytes match both independently reviewed stopped hashes. Git diff
  whitespace checks pass; the existing branch/HEAD and original experiment evidence
  remain unchanged. Index/state/roadmap were intentionally extended by the coordinator.

Applying mutation paths to an in-memory copy for structural inspection does not run a
protocol classifier or evaluate an expected refusal. File SHA256 values establish
provenance only; no content commitment/KAT was generated and no crypto/network trial,
protocol import, SDK build or browser operation occurred.

## Project boundaries and next work

E01 PASS140, E02 PARTIAL22, E03 PASS19, E05 PASS25 and E04/E06 NOT EXECUTED remain.
Q01/Q08/Q13/Q15/Q27 remain BLOCKER. E04 requires E01+E02 PASS; E06 requires
E01+E02+E05 PASS and a reviewed attachment profile. R05 drafting does not waive those
gates. Ordinary-client business-JSON noninterpretation alone is not NBDP failure.

Option B remains conditionally accepted direction only. No new NIP/kind, production
SDK, deployment, automatic merge, FS/PCS or global once-only guarantee is introduced.
Parallel authorized-device business decisions remain required. The next unblocked
drafting task after R05 review is R06 receipts and delivery-state terminology, preserving
R07 authority/recovery dependencies and later E08/E09/E12 evidence gates.

The deliverable is uncommitted working-tree documentation on
`feature/persistent-multi-agent-workflow`, HEAD
`0967910262855d404d7078472b810305a5970075`. Existing R03/R04 files and experiment
evidence are preserved. Historical PR #1/#2 status is not freshly queried. No Git
publication or merge is performed.
