# R02 candidate review and handoff

Status: ACCEPTED_FOR_PROVISIONAL_DRAFT_ONLY after independent QA/security review,
2026-10-15. No normative wire, authority or network profile is adopted.

## Scope and acceptance

The Product Owner accepted the R01 then R02 documentation sequence. After independent
R01 acceptance, architect `/root/e02_browser_probe_architect` owns only new R02 identity/
discovery text and abstract cases. The coordinator owns this review, index/state/roadmap
and Git. QA/security own no repository files and review independently in parallel.

Inputs are the approved PO/ADR scope, risk register Q02/Q03/Q17/Q26, reviewed R01/R07
principles, relevant R03 role/pin/context contract and retained E03 source/results.
No latest-upstream assessment, new standard interpretation or external research is
claimed. Candidate rules must distinguish inherited constraints, proposed contracts,
actual experimental observations and unresolved decisions.

Acceptance requires raw-key enrollment without mandatory identity infrastructure;
clear organization/device/transport/signer/session/delivery distinctions; aliases that
cannot replace pins; expected-key signed inbox qualification without arbitrary fallback;
explicit stale/rollback/tie/empty/unavailable outcomes and global-latestness limits;
separate peer/archive readiness and later publication outcomes; routing versus authority;
cache/restore/continuity and bounded-network/privacy boundaries. Preserve original
author and incoming/archive pin meanings from R03. Local policy need not imply a
mandatory human prompt, registry, cloud coordinator or common storage implementation.

E03's ten-day age, 300-second future allowance, strict lab tag/loopback policy and
synthetic queue/archive-refusal checks are not normative numeric choices, durable
storage, signer support or public-network compatibility. Do not describe proposed
persistent trust/cache safeguards as existing implementation. Exact device/delivery/
authority objects, URL normalization, profile extension policy, limits and freshness/
recovery grammar remain reviewed-profile gates, not invented here.

Case descriptions must retain explicit complete hypothetical premises, viewpoint,
relevant comparands and conceptual expected outcome, with unique IDs and valid clause
references. Every description remains NOT_EXECUTED; no protocol predicate is evaluated.
No network lookup, key/signature/vector generation, experiment, replay/effect simulation,
SDK code, production operation, Git mutation or publication belongs to this task.

## Preservation and gates

The coordinator captured 232 prior RFC/remediation/state paths with SHA256 before R02
drafting in `/tmp/nbdp-r02-draft-20261015/prior-inputs.json`. Except the three shared
index/state/roadmap updates, all 229 prior artifacts, including completed R01, must match.
The 85-file/five-prefix workflow baseline remains unchanged and is never refreshed.

Q01/Q08/Q13/Q15/Q27 remain BLOCKER. Canonical E01 PASS140/E02 PARTIAL22/E03 PASS19/
E05 PASS25 and E04/E06 NOT EXECUTED remain. E04 requires E01+E02 PASS; E06 additionally
requires E05 PASS and a reviewed attachment profile. Historical full-wire FAIL4 and the
reviewed variant's separate reference PASS140 remain distinct. Option B is conditional;
no FS/PCS, global latestness, seven-day SLA, business authority or SDK approval follows.
Portable document proof stays deferred; E16 stays conditional. No new kind/NIP or merge.

## Actual independent review

The architect stopped writes before these actual independent read-only reviews:

| Role / actual session | Report ID | Decision |
| --- | --- | --- |
| QA `/root/e02_control_qa` | `QA-R02-IDENTITY-DISCOVERY-AND-CASES-20261015` | ACCEPTED_FOR_PROVISIONAL_DRAFT_ONLY |
| Security `/root/e02_ingress_security` | `SECURITY-R02-IDENTITY-DISCOVERY-PROVISIONAL-DRAFT-20261015` | ACCEPTED_FOR_PROVISIONAL_DRAFT_ONLY |

| Exact reviewed artifact | Bytes | SHA256 |
| --- | --- | --- |
| [R02 candidate](R02-identity-and-discovery.md) | 18717 | `99aef919d964961659a393f80e065f543ab2bcad698b1dade439e38331ebf0b4` |
| [24 abstract cases](R02-cases.json) | 20814 | `99d230cd3e1553370f23504be96a47d281611f2cc12d573ccfd49988b080ce73` |

Both matched exact pins and read the complete RFC/corpus, pending review, E03 source/
results and dependent R01/R03/R07 boundaries. Neither identified a material finding or
required correction. I01–I09 preserve raw-key participation and TOFU limitations;
alias/pin/expected-key distinctions; qualified kind10050 routing without arbitrary
fallback; conservative local tie/rollback handling without rewriting NIP semantics;
proposed durability/restore safeguards; separate sender/peer readiness versus later
publication facts; archive author-pin/remote/context binding; continuity/compromise
recovery; and separately qualified network/disclosure permissions.

Both independently checked E03's actual 19 passing checks: 13 direct discovery cases,
two signed-list relay queries and four alias/redirect/sender/archive checks. They retained
the local HTTPS and invalid-archive-signature injection qualifications, caller-supplied
`seen`, queued JSON versus durability, absent optional signer evidence and global
latestness limits. Neither attributed proposed cache/recovery/network policy to measured
E03 behavior or promoted lab constants/tag/URL constraints to universal NIP rules.

All 24 descriptions have unique IDs, complete independent hypothetical premises,
viewpoints/comparands and valid I01–I09 references. Every case stays NOT_EXECUTED; no
expected outcome was evaluated. Both reviewers independently verified all 229 immutable
paths from the 232-path snapshot, including the completed R01 artifacts, and the 85-file/
five-prefix baseline. Reviewers performed read/hash/static-data work only, without files,
imports, crypto, network, protocol tests, experiments or Git operations.

## Coordinator validation

The coordinator read both complete stopped RFCs and their complete case descriptions.
Static validation covers strict JSON, unique IDs/NOT_EXECUTED status, required premise/
viewpoint/outcome/inference fields and actual P01–P10/I01–I09 clause references. No
protocol outcome, wire fixture, signature, encryption or simulated effect is evaluated.
Final checks cover exact stopped pins, earlier artifact hashes, local Markdown links/
anchors/fences, whitespace and `python3 scripts/validate-workflow.py` against its
unchanged baseline. Both new 24-case corpora remain descriptions, not 48 passing tests.

All final static checks PASS: strict JSON/data checks for both corpora, four exact
reviewed pins, seven Markdown files and Git/new-file whitespace checks. All 226
pre-R01 immutable paths and all 229 pre-R02 immutable paths match their snapshots.
Workflow validation confirms five roles/five skills, all 85 protected evidence hashes
and five original prefixes. HEAD is unchanged. These are static checks only.

## Handoff and next scope

All eight R01–R08 candidates are now present and have independent provisional reviews;
this is a complete candidate inventory, not a complete adopted or executable protocol.
The historical joint gap review predates R01/R02 and recipient remediation; the current
index/state/roadmap supersede its missing-document and next-task inventory without
altering that earlier evidence.

Remaining decisions include exact enrollment/device/delivery/authority evidence, shared
hostile-input parser/tag/URL and freshness/conflict policy, durable pin/frontier recovery,
network/DNS/TLS/proxy/AUTH rules and budgets, transition/fork/compromise semantics and
independent runtime evidence. Attachment, availability and parallel-authority blockers
remain; no normative or implementation gate is closed by completing the RFC inventory.

Next bounded task: scope an isolated experimental R03 S0 local-input preflight
remediation for the already described closed role and supplied sender-pin format/presence
rules. Preserve original adapters/results and the reviewed recipient-count fix; obtain
independent review of the exact delta/cases. Do not conflate key equality with enrollment
or authority, change archive context/extra-cell policies, or resume browser preparation.
No such remediation or experiment is executed by this documentation task; its execution
scope and evidence gates must be explicit under experiment-gates before a later run.

Branch `feature/persistent-multi-agent-workflow`, HEAD
`0967910262855d404d7078472b810305a5970075`; working-tree documentation is uncommitted.
No commit, PR, remote-status refresh, merge, SDK or production operation occurred.
