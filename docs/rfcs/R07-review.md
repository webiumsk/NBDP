# R07 candidate review and handoff

Status: ACCEPTED_FOR_PROVISIONAL_DRAFT_ONLY after independent QA/security review,
2026-10-15. No normative authority format, signer support or execution is certified.

## Scope and acceptance

The coordinator authored [R07](R07-keys-and-authority-lifecycle.md) and
[24 abstract descriptions](R07-cases.json), following the Product Owner's continuation
after R06. Independent QA and security review the stopped files in parallel. No new
research/preparation workstream, implementation, key material, experiment, commit or PR
is part of this bounded task. Reviewers own no files; the coordinator owns index/state.

Acceptance requires role/custody separation, signer intent/user/session binding,
revocation limits, device action versus administrative/delivery authority, partition
freshness and rollback, ordinary transition versus compromise recovery, and archive
readability versus current effects. Existing parallel authority/R03–R06 rules and all
canonical blocker/experiment classifications must remain. Abstract predicates are not
measured results or actual grants. Advanced authority/signing grammar remains OPEN.

Inputs are existing ADR/risk register, signer/key landscape, parallel-authority analysis,
R03–R06 and canonical E13/E14 plans. No new latest-upstream compatibility assessment or
external standard extension is asserted. Referenced signer interfaces are alternatives
to qualify, not demonstrated support. Existing E01/E02/E03/E05 evidence supplies no
device-revocation, signer-session or key-recovery runtime result.

## Independent final review

The coordinator stopped RFC/corpus writes before requesting these genuine independent
reports from separate read-only subagent sessions:

| Role / actual session | Report ID | Decision |
| --- | --- | --- |
| QA `/root/e02_control_qa` | `QA-R07-REPOSITORY-RFC-AND-CASES-20261015` | ACCEPTED_FOR_PROVISIONAL_DRAFT_ONLY |
| Security `/root/e02_ingress_security` | `SECURITY-R07-DURABLE-PROVISIONAL-DRAFT-20261015` | ACCEPTED_FOR_PROVISIONAL_DRAFT_ONLY |

| Exact reviewed artifact | Bytes | SHA256 |
| --- | --- | --- |
| [R07 RFC](R07-keys-and-authority-lifecycle.md) | 14180 | `8bead37ad1eb42285410739999fa41a72eabb2f19d31b09ee68aae9dd3d6f960` |
| [24 abstract descriptions](R07-cases.json) | 17058 | `76625647217efdf0ccd8b17b55d738ccfa82805fa1276af036dc8ec1c89130b6` |

Both independently matched hashes and read the complete RFC/base/corpus, pending review
record and recent state/roadmap against existing authority/risk/experiment inputs. Neither
found a material issue or required remediation. They verified identity-role separation,
frozen signer intent and returned-field/key/session binding, explicit failure without
downgrade, plaintext trust, session versus copied-secret/action revocation, bounded
administrative/delivery scopes, freshness/rollback and ordinary transition versus
compromise recovery. Archive readability grants no current authority or FS/PCS.

Both checked retained comparison inputs and the explicitly hypothetical, scoped case
viewpoints. QA independently verified all 13 earlier R03–R06 artifacts and the canonical
85 protected evidence hashes/five prefixes. Security also verified unchanged R06 RFC/
corpus hashes. No implementation author approved their own independent review.

Residual gates remain exact authority/delivery/admin/causal/signing/transition formats,
enrollment/freshness/root-recovery policy, selected signer/API/session qualification,
durable frontier/archive handling and independent E08/E09/E12/E13/E14 evidence. Both
decisions are provisional document acceptance only, without G1/G2/G3 or Q/E promotion.
Reviewers performed no edits, imports, crypto/network/outcome runs, experiments or Git actions.

## Static validation

- `python3 scripts/validate-workflow.py`: PASS; five roles/five skills, 85 protected
  evidence hashes and five historical prefixes match the unchanged baseline.
- Strict JSON/data inspection: PASS; 24 unique NOT_EXECUTED IDs, valid K-clause
  references and 26 pointer changes with existing parents. Actual-work counters remain
  zero and outcome evaluation false. No proposed outcome was evaluated.
- Local Markdown links/anchors/fences: PASS across 13 current RFC/index/state/roadmap
  files. New R07 files have no trailing whitespace or nonportable workspace links.
- All 13 prior R03–R06 artifacts match pre-task bytes/hashes. Git diff whitespace
  checks pass; final RFC/corpus bytes match both independently reviewed stopped pins.

These are static description/provenance checks, not a protocol classifier, generated
key/signature/vector, signer connection, effect simulation or executed conformance suite.
Only coordinator review/index/recent state/roadmap text was extended after review.

## Handoff and open gates

E01 PASS140, E02 PARTIAL22, E03 PASS19, E05 PASS25 and E04/E06 NOT EXECUTED remain.
Q01/Q08/Q13/Q15/Q27 remain BLOCKER. Q16 remains EXPERIMENT_REQUIRED and Q17/Q26
RFC_REQUIRED. E04 needs E01+E02 PASS; E06 needs E01+E02+E05 PASS and a reviewed
attachment profile. E13 needs E01/E02 and reviewed signer consent/session policy;
E14 needs E02/E03/E08 and provisional R07/R08, plus E13 for signer-supported transfer.
E08/E09/E12 retain R06/authority prerequisites. No dependency is waived.

Exact authority/device/delivery mapping, signing bytes, causal bounds, grant/clock/
freshness/resolver policy, root recovery and archive custody remain open. R07 is not
a frozen executable profile or G1/G2/G3 gate. Parallel authorized decision writers
remain required; no mandatory central signer/coordinator or public registry is selected.
NIP-44 baseline still has no FS/PCS; portable document proof remains deferred.

Next drafting task: R08 private capability/extension principles, then a joint gap review
before selecting a bounded implementation/evidence task. That review must include the
still-absent R01/R02 repository drafts; the whole R01–R08 series is not complete. This
work authorizes no automatic key enrollment, new kinds/NIPs, SDK, deployment or merging.

Working-tree documentation remains uncommitted on `feature/persistent-multi-agent-workflow`,
HEAD `0967910262855d404d7078472b810305a5970075`. Earlier drafts/evidence are preserved;
historical PR #1/#2 remote status is not refreshed. Final substantive review evidence
belongs here in the repository, not only temporary session files.
