# R01 candidate review and handoff

Status: ACCEPTED_FOR_PROVISIONAL_DRAFT_ONLY after independent QA/security review,
2026-10-15. No normative wire or authority contract is adopted.

## Scope and acceptance

The Product Owner accepted the next R01 drafting task after the remaining-work inventory.
Architect `/root/e02_browser_probe_architect` owns only the new principles candidate and
abstract case descriptions. The coordinator owns this record, RFC index, project state
and roadmap. Independent QA/security review the final stopped artifacts in parallel.
No implementation author may approve their own independent security findings.

Consolidate existing principles and terminology from ADR 0001, PO-001–PO-006, the risk
register, transport boundaries, parallel-authority analysis and provisional R03–R08.
No external standards refresh or new upstream compatibility claim is part of this task.
Acceptance requires clear core/adapter and key/organization/device/session boundaries;
exact-byte versus logical-operation/copy terminology; observation versus authenticated
assertion versus verified local effect versus authorized decision; conditional privacy/
availability and parallel-authority guarantees; and honest evidence/conformance scope.
Requirements must remain proposed where not already adopted product constraints.

Do not select wire grammar, cryptographic tuples, numeric limits, authority records or
new state taxonomy. No mandatory vendor/service/registry, single-writer fallback, new
NIP/kind, FS/PCS claim, G1 adoption or SDK permission. The existing selected-profile
acceptance criteria cannot be bypassed by relabeling an adapter optional.

Case descriptions must have unique IDs, valid clause references, explicit hypothetical
inputs/viewpoints and conceptual expected outcomes, with every outcome NOT_EXECUTED.
No key generation, crypto, classifier, network, browser, relay, experiment or simulation
is executed. Static description/provenance validation is distinct from conformance.

## Preservation and open gates

Before new drafting, the coordinator captured 229 prior RFC/remediation/state paths
with SHA256 in `/tmp/nbdp-r01-draft-20261015/prior-inputs.json`. Only the existing RFC
index and recent project state/roadmap are coordinator-owned updates; prior RFC bodies,
case descriptions, reviews and experiment evidence remain unchanged. The original
85-file/five-prefix workflow baseline is checked without replacing its hashes.

Canonical E01 PASS140/E02 PARTIAL22/E03 PASS19/E05 PASS25 and E04/E06 NOT EXECUTED
remain. The reviewed variant's reference PASS140 and separate targeted baseline FAIL4
remain scoped evidence, not universal conformance. Q01/Q08/Q13/Q15/Q27 remain BLOCKER.
E04 requires E01+E02 PASS; E06 additionally requires E05 PASS and a reviewed attachment
profile. E16 remains conditional and portable document proof deferred. R02 remains
absent; R03–R08 remain provisional. No commit, PR, merge or remote-status refresh.

## Actual independent review

The architect stopped writes before these actual independent read-only reviews:

| Role / session | Report ID | Decision |
| --- | --- | --- |
| QA `/root/e02_control_qa` | `QA-R01-PRINCIPLES-AND-CASES-20261015` | ACCEPTED_FOR_PROVISIONAL_DRAFT_ONLY |
| Security `/root/e02_ingress_security` | `SECURITY-R01-PRINCIPLES-PROVISIONAL-DRAFT-20261015` | ACCEPTED_FOR_PROVISIONAL_DRAFT_ONLY |

| Exact reviewed artifact | Bytes | SHA256 |
| --- | --- | --- |
| [R01 candidate](R01-principles-and-terminology.md) | 18290 | `2b0c14dda6a836c40d90ac85321f4a2ed9502a6007615cc38b26eae6c5d48f0d` |
| [24 abstract cases](R01-cases.json) | 18874 | `d3ccd3084288d469f793faca44ba23c51c9e1fc68df598bf3b9b3522d5031ccd` |

Both read the complete RFC and corpus against approved scope and retained dependent
RFC principles, independently matched hashes and identified no material finding or
required correction. P01–P10 retain core independence, mandatory selected-profile gates,
distinct key/organization/device/signer/session authority, scoped byte/operation/copy
terms, assertion versus truth/local verification, uncertain effects, parallel writers,
no timestamp winner/global exactly-once, observer-specific metadata, no FS/PCS and
conditional availability. Ordinary chat noninterpretation is distinct from missing E02
control evidence and NBDP conformance; no downstream prerequisite is waived.

The coordinator read the complete stopped RFC/corpus and statically checked 24 unique
NOT_EXECUTED IDs, all P01–P10 clause references and complete case premises/viewpoints/
expected conceptual outcomes/prohibited inferences. No expected outcome was evaluated.
Both reviewers independently verified all 226 immutable prior paths, excluding only
the three coordinator-owned index/state/roadmap files, plus the 85 baseline files and
five historical prefixes. The coordinator independently matched the 226 prior hashes.
Reviewers performed no edits, protocol runs, crypto, imports, network or Git operations.

The draft remains a principles contract, not an executable wire-conformance specification.
Remaining decisions include sensitivity/threat model, exact validation/resource profile,
enrollment/device/delivery mapping, authority/freshness/recovery, attachment bytes and
producer compatibility, immutable document/multi-file mapping, receipt/effect recovery,
offline evidence and private negotiation. No Q/E/G gate closes through document review.

## Next action and publication

Continue the accepted sequence with R02 identity/discovery drafting, using retained E03
evidence and reviewed R01/R07 boundaries. Preserve the distinction between discovery,
transport authentication and business authority, and lab policy versus normative rules.
R02 needs its own stopped artifacts and independent QA/security reports. It must not
start network discovery, update pins, execute E03 or implement authority objects.

Branch `feature/persistent-multi-agent-workflow`, HEAD
`0967910262855d404d7078472b810305a5970075`; no commit, PR, merge or remote-status refresh.
Static checks and final task preservation are recorded with the coordinator handoff;
creating this candidate is no G1 adoption, SDK permission or production authorization.
