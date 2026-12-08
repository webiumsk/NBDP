# R04 candidate review and handoff

Status: ACCEPTED_FOR_PROVISIONAL_DRAFT_ONLY after independent QA/security review,
2026-10-15. Actual stopped bytes and decisions are recorded below. This grants no
normative adoption, implementation permission or execution.

## Scope and acceptance

The Product Owner authorized continuation with R04 after the provisional R03 deliverable.
The deliverables are a repository-resident [R04 candidate](R04-document-commitments.md)
and [abstract case descriptions](R04-cases.json). Acceptance requires concrete exact-byte
domains, identifier/conflict/revision rules and file-correlation boundaries; actual
independent QA/security review; static documentation/data checks; and preservation of
existing uncommitted R03 work and original experiment evidence. No browser preparation,
experiment, cryptographic vector run, validator repair, SDK, commit or PR is in this task.

The coordinator owns this review, the RFC index, state and roadmap. Architect
`/root/e02_browser_probe_architect` owns only the new R04 candidate and corpus.
Researchers/reviewers own no files and cannot approve their own authored implementation.

## Source findings to preserve

- JS and Rust correlators select the first envelope and `files[0]`; one matching file
  can yield synthetic `READY`. They do not implement general multi-file completion,
  operation/document revision namespaces, expected conversation context or archive roles.
- Their `ox` comparison uses `document.sha256`, not a general per-member document mapping.
  A whole-document single-blob relation cannot silently generalize to auxiliary files or
  concatenation of multiple blobs. Empty original bytes and an absent attachment differ.
- Different envelope rumor IDs in one batch yield a stub conflict without general
  operation namespace comparison. Unrelated file author/recipient/suite checks precede
  the parent-reference check and can poison a mixed batch. These are SOURCE limitations,
  not newly executed failures or proof that a real receiver accepted unsafe bytes.
- Correlation validates key/nonce syntax and metadata. It does not fetch/decrypt bytes
  or establish ciphertext/original commitments. Existing crypto consumers check blob
  range/hash and authenticated original bytes/hash/length; they do not receive a separate
  authenticated manifest ciphertext-size parameter. New end-to-end size binding remains
  a proposed integration requirement.
- E02 recorded five metadata-only stub schedules. E05 recorded 25 scoped independent
  browser/OpenSSL crypto checks. E06 recorded zero assertions and dependency refusal.
  None demonstrates the new R04 revision/conflict/multi-file policy or completed file
  client/host interoperability.

These findings distinguish authenticated assertions, metadata association, ciphertext
verification, authenticated decryption, original-byte verification and business acceptance.
The R04 proposals must preserve those distinctions without claiming current implementation.

Researcher `/root/e02_chrome_sandbox_research` returned the actual read-only report
`RESEARCH-R04-BYTE-CORRELATION-20261015`. Preliminary independent QA/security reads
agreed on the source/evidence boundaries. No researcher or reviewer executed a correlator,
crypto consumer, file download or experiment for this task.

Pinned NIP-17 makes its file reply reference and encrypted size optional; requiring a
parent NBDP envelope, scoped revision/manifest binding and size is proposed application
policy. It is not a newly discovered universal NIP requirement. The reference corpus is
[a79e21d90fce5465b50ef385dd368bba99ec4a0b](https://github.com/nostr-protocol/nips/tree/a79e21d90fce5465b50ef385dd368bba99ec4a0b).
Pinned [BUD-02](https://github.com/hzrd149/blossom/blob/b5bd2801d1763aa635fc8fea7a76597e0eb18990/buds/02.md)
describes descriptor hash/length and unchanged stored bytes; descriptor/URL assertions
still cannot substitute for independent client verification. Its inspected source SHA256
is `9366497b5f3d44cda9bab8a0fdf80b45c73ba1edec0d3ddfc0ab89b652fcdbfd`.
No Blossom runtime/host compatibility or R05 fetch policy is inferred here.

## Preserved source/evidence pins

| Artifact | SHA256 |
| --- | --- |
| [JS correlator](../../experiments/shared/correlation.mjs) | `47e6b4d203304404e318fda4d84226ed1a1b055abb566a39181090f2673f51e8` |
| [Rust adapter](../../experiments/shared/rust/src/main.rs) | `95e05dde513e57d5e32830e8639632f34627bb34239c7e5916096fd3686edcba` |
| [Crypto consumer](../../experiments/shared/attachment-crypto.mjs) | `e52aaa588b4ff6315bbc7ebc08b2d8786965687e18c6c9f56a75d4b08cc05f16` |
| [Lab profile](../../experiments/shared/candidate-profile.md) | `d0c49184fc3c11e3f37c914dba222216222335f7ea799efe38a03f768aaa0772` |
| [E02 result](../../experiments/results/E02.json) | `aa46222ca2556570a342d8fe3c574bd96b8c630b9ec0b814f9e4bd7525231508` |
| [E05 result](../../experiments/results/E05.json) | `a82dc68bf538cbb026d99b78374b8349dc06fa1547d8b3b44e8591262ae872a3` |
| [E06 result](../../experiments/results/E06.json) | `348c3eb912768a7593129a8236efcbaab95d291c9e3cd2eaf812f9a1628cc258` |

Existing [R03](R03-encrypted-envelope.md) remains unchanged at
`c63b72b7fbc596a97aa46c2b134fa83cd2620330ec37e69433a102e8e26542e6`;
its [45 abstract cases](R03-negative-cases.json) remain unchanged at
`9fa325cfeb1808ecdabd7f326ca78eeb0536bb112cae93cdfbaa4e323d451b27`.
Its actual review is preserved in [R03-review.md](R03-review.md).

## Independent final review

The author stopped writes before both reviews. The following are genuine reports from
separate read-only subagent sessions, transcribed by the coordinator:

| Role / actual session | Final review ID | Decision |
| --- | --- | --- |
| QA `/root/e02_control_qa` | `QA-R04-REPOSITORY-FINAL-DELTA-20261015` | ACCEPTED_FOR_PROVISIONAL_DRAFT_ONLY |
| Security `/root/e02_ingress_security` | `SECURITY-R04-DESCRIPTOR-COMPARAND-DELTA-20261015` | ACCEPTED_FOR_PROVISIONAL_DRAFT_ONLY |

| Exact final reviewed artifact | Bytes | SHA256 |
| --- | --- | --- |
| [R04 RFC](R04-document-commitments.md) | 26160 | `a2aac307200c62c73b43f27c24daf1d5b8e7a2123c4671db14068fffa34da36e` |
| [36 case descriptions](R04-cases.json) | 42408 | `b239a40d028cec8cab2fd0aa0eb19c1646b919e4cd4af7a0c8caa46e1b28a2b3` |

Both reviewed the complete initial RFC/corpus and current index/state/roadmap context.
QA independently checked all eight RFC source/evidence pins, 85 protected artifacts and
five original byte prefixes. Security independently checked all eight RFC pins and R03
text/cases. The three pre-existing R03 files, including review SHA256
`fca6b4782dc5171ef6852069577354d71b7d2258e65b88c9a0a7caaaabbc497d`, remain unchanged.
State/roadmap and index were intentionally extended for this task; their protected
historical prefixes and all existing experiment evidence were preserved.

### Initial finding and independently reviewed correction

QA raised `QA-R04-CASE-COMPARAND-01`, MEDIUM, against the initial corpus SHA256
`6ac5fbab5e6823e9fe30da07d52821d648932d338d1ac44f84cd9f2d76a278e8` (41116 bytes).
The case `same-x-different-key-descriptor` replaced its sole descriptor with KEY-2
without retaining KEY-1, so its expected conflict lacked a comparison input. This was
a description-data finding, not an executed protocol failure. Initial security review
`SECURITY-R04-DURABLE-PROVISIONAL-DRAFT-20261015` accepted that older hash and missed
the comparand gap; that historical verdict does not replace QA's initial HOLD.

The author changed only this case: it now retains two distinct assumed-authenticated
file-rumor observations, with identical sender/peer/parent/ciphertext commitment and
different key descriptors. Neither is asserted correct; no key trial or fetch follows.
All other 35 cases, bases/metadata and the RFC are unchanged. Both final reviewers
independently verified the exact delta and closed the finding **AS CASE_DESCRIPTION_ONLY**.
The [preserved initial case/base and review evidence](R04-review-evidence.json) makes
the issue inspectable without depending on temporary files.

No material text/corpus HOLD remains for provisional drafting. The reviews retain open
production identity/equivalence/revision/context decisions, byte/profile/mapping evidence,
durable replay and parallel authority. Acceptance is not G1 adoption, G2 conformance,
source repair, executed vectors, a completed E02/E06 result or G3 SDK authorization.

## Actual validation

- `python3 scripts/validate-workflow.py`: PASS; all 85 protected evidence hashes and
  five original prefixes match the unchanged baseline; five roles/five skills and
  existing blocker/link checks pass.
- Static R04 JSON/document checks: PASS; 36 unique IDs, all NOT_EXECUTED, valid base,
  clause/stage references and mutation-pointer parent paths, zero proposed effect
  counters and no actual verification/business-authority assertions. Portable links
  and anchors resolve across seven current Markdown files.
- Exact-case delta inspection: only the descriptor-comparand case changed; final RFC
  and corpus hashes match the stopped reviewer pins. Existing R03 text/cases/review
  remain byte-identical to the pre-task inputs.

These checks inspect data descriptions, syntax, paths and provenance. Applying abstract
mutation paths for structural inspection does not run an NBDP classifier, compute content
digests, decrypt a blob or observe the cases' proposed outcomes. No experiment, new
cryptographic vector, client download or browser operation occurred.

## Project boundaries and next work

E01 PASS140, E02 PARTIAL22, E03 PASS19, E05 PASS25 and E04/E06 NOT EXECUTED remain.
Q01/Q08/Q13/Q15/Q27 remain BLOCKER. E04 needs E01+E02 PASS; E06 needs E01+E02+E05
PASS and a reviewed file profile. Existing evidence hashes and original state/roadmap
prefixes remain protected by the unchanged [workflow baseline](../development/workflow-baseline.json).

R04 drafting does not decide an approved encryption/nonce/layout/download profile,
choose a production operation serialization/hash, authorize file fetching or implement
durable replay/effects. Parallel authorized-device decisions remain required. No
timestamp/higher revision is automatic authority; no global once-only, portable-proof,
legal-delivery, FS/PCS or retention guarantee follows. R05 owns attachment safety and
retrieval; R06/R07 own durable effects, grants/revocations and concurrent authority.
The next unblocked drafting task after R04 review is the qualified R05 attachment
profile alternatives, preserving Q08/Q27 and the E06 dependency gate.

The current deliverable is uncommitted project working-tree documentation on
`feature/persistent-multi-agent-workflow`, HEAD
`0967910262855d404d7078472b810305a5970075`. No Git publication, new PR or merge occurred;
historical PR #1/#2 remote status was not refreshed. The coordinator owns project state,
roadmap and future correctly scoped publication; source authors/reviewers did not alter
shared state or Git. All current handoff content is in repository files, not only temporary
session artifacts.
