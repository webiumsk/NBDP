# R03 candidate review and handoff

Status: ACCEPTED_FOR_PROVISIONAL_DRAFT_ONLY by independent QA and security, 2026-10-15.
The coordinator records actual mailbox decisions below for the stopped author bytes.
Provisional review does not adopt a normative specification or establish executed conformance.

## Assignment and source findings

The Product Owner accepted moving from browser-laboratory preparation to qualified
RFC drafting. This task adds a self-contained repository [R03 candidate](R03-encrypted-envelope.md)
and [abstract case descriptions](R03-negative-cases.json). It executes no experiment,
repairs no adapter and allocates no NIP/kind. The browser lab is outside this task.

The real researcher session `/root/e02_chrome_sandbox_research` returned
`RESEARCH-R03-RECIPIENT-ROLE-CONTEXT-20261015`, READ_ONLY_SOURCE. Independent preliminary
QA and security source reads agreed on these limits:

- JS counts all tags named `p`; Rust extraction drops a missing second cell. The
  valid-prefix case `[["p", B], ["p"]]` is a potential SOURCE divergence. It has not
  been executed as a new signed-wire counterexample. Non-string cells fail both
  earlier shape checks; an empty-string cell is counted by both and is not this gap.
- Both adapters accept extra cells in a valid `p` tag and treat nonarchive roles as
  incoming. Missing roles and malformed pins have no shared closed preflight contract.
- Current archive checks bind local author, inner peer/envelope `to`, and literal lab
  context `synthetic`. They do not compare a locally expected remote/context pair.
  An archive `expectedSender` pin still refers to the local author, not the remote peer.
- G-KIND15-CONTEXT: kind15 handoff currently follows author/recipient/supplied-pin checks. Its URL alone
  supplies no authenticated NBDP envelope context, file integrity or fetch authorization.
  This names an unresolved correlation boundary, not a newly executed implementation failure.

The proposed exact-one/two-cell recipient tag is a bilateral NBDP candidate subset.
Pinned NIP-01 permits relay hints and NIP-17 permits multiple recipients. Broader valid
Nostr traffic can be outside this proposed profile; the profile is not a new NIP rule.

## Provenance

Current source and retained result pins, unchanged by this task:

| Artifact | SHA256 |
| --- | --- |
| [JS adapter](../../experiments/shared/transport.mjs) | `0c6f43c1f17b6b898b05cebb72f43dfacf19cfbb2203bbd2d4c7676abf39fb18` |
| [Rust adapter](../../experiments/shared/rust/src/main.rs) | `95e05dde513e57d5e32830e8639632f34627bb34239c7e5916096fd3686edcba` |
| [E01 result](../../experiments/results/E01.json) | `80a7a999b92e3beb91fd12fe78dd0d39c5e9b2bca3c1ba710545172ff1f83058` |
| [E02 result](../../experiments/results/E02.json) | `aa46222ca2556570a342d8fe3c574bd96b8c630b9ec0b814f9e4bd7525231508` |

The earlier temporary R03 parent draft had SHA256
`e97fb95ac5cba81c64af5a6e38f5498ba6fc12ba074a7e9af1c2dda8eb282828`.
Its prior QA/security acceptance was provisional text only; two LOW wording corrections
closed prose findings, not runtime gaps. The current repository candidate supersedes
that working draft as the task handoff and needs its own independent review. Reading
the current draft does not require recovering the temporary parent file.

Primary NIPs are pinned to `a79e21d90fce5465b50ef385dd368bba99ec4a0b`. Research verified
the following exact upstream hashes; temporary retained copies have one additional final
LF and must not be represented as byte-identical upstream copies:

| Primary source | SHA256 at the pin |
| --- | --- |
| [NIP-01](https://github.com/nostr-protocol/nips/blob/a79e21d90fce5465b50ef385dd368bba99ec4a0b/01.md) | `6cd76682e7ec2d635f1f46b3660f621cdad1193d9174d316674b91f8d683af26` |
| [NIP-17](https://github.com/nostr-protocol/nips/blob/a79e21d90fce5465b50ef385dd368bba99ec4a0b/17.md) | `7aa9c3a9c0458a9552c4be2f3bf17f7ec60a4afe88bce7977f03500a7873a64c` |
| [NIP-59](https://github.com/nostr-protocol/nips/blob/a79e21d90fce5465b50ef385dd368bba99ec4a0b/59.md) | `b46b078ff5b219fd4ab33a53b479b49d4cbd604b88be46d6b978d53d8f8b43a0` |

## Independent final review

Author `/root/e02_browser_probe_architect` stopped writes before review. The two
independent reviewers were read-only, separate from the author and each other:

| Role / actual session | Review ID | Decision |
| --- | --- | --- |
| QA `/root/e02_control_qa` | `QA-R03-REPOSITORY-RFC-AND-CASES-20261015` | ACCEPTED_FOR_PROVISIONAL_DRAFT_ONLY |
| Security `/root/e02_ingress_security` | `SECURITY-R03-DURABLE-PROVISIONAL-DRAFT-20261015` | ACCEPTED_FOR_PROVISIONAL_DRAFT_ONLY |

Both read the complete RFC and all 45 abstract cases, checked the actual source pins,
and found no material remaining text/corpus HOLD. This record is the coordinator's
transcription of their genuine mailbox reports, not an independently executed suite.

| Exact reviewed deliverable | Bytes | SHA256 |
| --- | --- | --- |
| [RFC](R03-encrypted-envelope.md) | 22192 | `c63b72b7fbc596a97aa46c2b134fa83cd2620330ec37e69433a102e8e26542e6` |
| [Case descriptions](R03-negative-cases.json) | 58991 | `9fa325cfeb1808ecdabd7f326ca78eeb0536bb112cae93cdfbaa4e323d451b27` |

QA independently confirmed all 85 protected evidence files and five original byte
prefixes against the unchanged [workflow baseline](../development/workflow-baseline.json).
Security independently checked all six RFC source/evidence pins, the retained E01/E02
results and parent draft. Both reviewed the portable README, source/review context and
current state/roadmap appends. QA could not use ordinary Git discovery in its sandbox;
branch/worktree status below is the coordinator's explicit-metadata check, not an
invented reviewer attestation.

The reviews accept the proposed strict `p` subset and local role/pin input contract
only as text. Missing-slot versus non-string/empty-cell behavior, remote AND context
archive attribution, unmatched handling, and kind15 pending-metadata boundaries agree
with the case descriptions. Source gaps remain OPEN; no implementation repair,
signed-wire regression, G1 adoption, G2 compatibility or SDK permission follows.

## Validation and remaining work

Only documentation/data validation is in scope: portable links, JSON/schema consistency,
case-ID/clause coverage, source/result hash preservation and existing workflow checks.
Abstract cases assume the valid preceding authentication stages; no signed ciphertext,
generated key, encryption/decryption run or adapter conformance result is produced.

Actual coordinator validation completed:

- `python3 scripts/validate-workflow.py`: PASS; 85 evidence hashes, five original
  prefixes, five roles/five skills, workflow links and retained blockers checked.
- Static RFC/corpus checks: PASS; 45 unique case IDs, all NOT_EXECUTED, valid bases,
  clause/stage references, mutation-pointer spelling, zero proposed effect counters,
  no claimed enrollment/business authority or file-handoff permission, public A/B
  identities and portable Markdown targets/anchors. This inspected descriptions and
  assertions; it did not execute their expected validator outcomes.
- QA independently checked mutation-parent paths and case/expected-clause consistency.
  The corpus's omit-then-set rule preserves absence versus literal null/false/empty values.

The first in-progress workflow check reported draft/corpus links before their target
files were authored. The final check above ran after author completion and passed;
no preserved hash, acceptance assertion or proposed outcome was relaxed for that result.

E01 PASS140, E02 PARTIAL22, E03 PASS19 and E05 PASS25 remain recorded. E04/E06 stay
NOT EXECUTED under their original dependencies. Q01/Q08/Q13/Q15/Q27 remain BLOCKER.
Source gaps remain open until separately scoped implementation and actual regression
evidence. G1 adoption, G2 interoperability and G3 SDK authorization remain ungranted.

Next unblocked drafting task is R04 exact-byte commitments, identifier/revision domains
and same-ID conflicts, preserving R03/R05/R06 boundaries. No new commit, PR, merge,
production change or browser preparation is part of this deliverable.

Current deliverable is in the project working tree on
`feature/persistent-multi-agent-workflow`, based on HEAD
`0967910262855d404d7078472b810305a5970075`; it has not been committed or published.
The coordinator owns [state](../PROJECT_STATE.md), [roadmap](../ROADMAP.md) and future
Git publication. Existing PR #1/#2 remain historical dependencies; remote status was
not refreshed. Future publication needs its own correctly scoped branch/review and
must not merge automatically.
