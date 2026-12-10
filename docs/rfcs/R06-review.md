# R06 candidate review and handoff

Status: ACCEPTED_FOR_PROVISIONAL_DRAFT_ONLY after independent QA/security review,
2026-10-15. Provisional text and abstract descriptions only; no normative adoption or
implementation permission.

## Scope and evidence

The Product Owner authorized continuing after R05, with attention to resource use.
The coordinator authored [R06](R06-receipts-and-delivery-state.md) and
[29 abstract cases](R06-cases.json). Only independent QA and security final reviews
are delegated; no additional research/preparation workstream is opened. The coordinator
owns this record, index, state and roadmap. Reviewers own no files and may not approve
their own authored implementation.

Acceptance requires issuer/subject attribution, local observation versus remote claim,
stage prerequisites, no receipt loops, scoped duplicates/conflicts, unknown outcomes,
parallel decision/authority limits and durable effect/restore boundaries. Comparands
must remain inspectable; hypothetical predicates and proposed outcomes must never be
reported as executed results. Changes must preserve earlier drafts and all protected
evidence/architectural gates.

Inputs are existing reviewed project material: ADR 0001, Q11/Q12/Q15, delivery-state
boundaries, the design-only parallel-authority analysis, R03/R04/R05 and canonical
E08/E09/E12 plans. No new external standards assertion, wire mechanism, signing object
or authority design is adopted. Independent text review is not implementation evidence.
The current lab evidence does not validate receipt/replay/effect behavior. In particular,
E05's nonce planner and E02's metadata correlator provide no durable effect assurance.

Important limits:

- A remote self-consistent authenticated claim can be dishonest. Its emitter's required
  checks differ from an observer's ability to prove those checks. Missing observer bytes
  alone do not refute a qualified remote claim.
- Receipt routing B→A must preserve original subject A→B. Device/organization mapping
  and action grants remain R07 dependencies; no key name or copied grant creates them.
- Compatible technical facts are not a scalar business state. Concurrent accept/reject
  are opposing outcomes for one action; conflict resolution remains causal/authorized,
  with no timestamp winner or required single active device.
- Missing ACK, uncertain external effect, pruned history and stale restore preserve
  uncertainty. A replicated intent is not an atomic external effect; disconnected sinks
  are not one idempotency domain. No global once-only guarantee follows.

## Independent final reviews

The coordinator stopped RFC/corpus writes before requesting both reviews. These are
actual reports from distinct read-only subagent sessions, not coordinator personas:

| Role / actual session | Report ID | Decision |
| --- | --- | --- |
| QA `/root/e02_control_qa` | `QA-R06-REPOSITORY-RFC-AND-CASES-20261015` | ACCEPTED_FOR_PROVISIONAL_DRAFT_ONLY |
| Security `/root/e02_ingress_security` | `SECURITY-R06-DURABLE-PROVISIONAL-DRAFT-20261015` | ACCEPTED_FOR_PROVISIONAL_DRAFT_ONLY |

| Exact reviewed artifact | Bytes | SHA256 |
| --- | --- | --- |
| [R06 RFC](R06-receipts-and-delivery-state.md) | 15599 | `7bde153347e925bc21410c754faf773b502b393e1fb4cf31eafa1d97aeefb7f8` |
| [29 abstract descriptions](R06-cases.json) | 21132 | `4dbbeac3d665b82d86cdaa31bb14a62ea37b333230a044c2d09e5d6cab81eeac` |

Both independently confirmed hashes and read the full RFC/base/corpus against existing
Q11/Q12/Q15, delivery boundaries and parallel-authority design. Neither found a material
issue or required remediation. Both explicitly checked routing versus original subject,
issuer versus action authority, emitter obligations versus observer proof, no ACK loops,
retained identity comparands, same-action parallel conflicts, missing/late causal heads,
freshness/revocation and external sink/restore/expiry uncertainty.

Both confirmed that descriptions are scoped to their stated viewpoint and relevant
records, with no hidden temporal schedule imposed by unrelated base records. Positive
hypotheses are not measured facts; combined conceptual records do not establish a
cryptographic fixture, effect execution or complete conformance coverage. QA independently
verified all 85 protected artifacts/five original prefixes and all ten earlier R03/R04/
R05 artifacts. Security independently verified the six earlier RFC/corpus artifacts.

Residual gates remain exact schema/encoding/identity/authority/causal grammar, R07
freshness/action/resolver policy, bounded durable records/outbox/horizons, crash/sink
recovery and independent E08/E09/E12 evidence with attachment prerequisites. Reviews
authorize provisional text only; they promote no G1/G2/G3, Q/E or SDK status. Reviewers
performed no edits, protocol imports, crypto/network/model/outcome runs or Git actions.

## Static validation

- `python3 scripts/validate-workflow.py`: PASS; five roles/five skills, all 85 protected
  evidence hashes and five original prefixes match the unchanged workflow baseline.
- Strict JSON/data inspection: PASS; 29 unique NOT_EXECUTED descriptions, valid T-clause
  references and 30 JSON-pointer changes with existing parent objects. Actual-work
  counters are zero and outcome evaluation is false. No expected outcome was evaluated.
- Markdown links/anchors/fences: PASS across 11 current RFC/index/state/roadmap files;
  new R06 files have no trailing whitespace or nonportable workspace links.
- All ten earlier R03/R04/R05 artifacts remain byte-identical to pre-task inputs.
  Git diff whitespace checks pass. Source code, experiments and protected evidence
  were not modified; only new R06 documentation and coordinator index/state changed.
- Final RFC/corpus bytes remain identical to both stopped review pins. The coordinator
  subsequently transcribed actual reports and updated the recent state/roadmap sections;
  protected historical prefixes and original Git HEAD are retained.

Structural inspection copies literal conceptual records and checks paths only. It does
not run a protocol classifier, outcome evaluator, crypto vector, receipt signing,
persistence/crash schedule or experiment. Provenance SHA256 values concern files, not
new document commitments or cryptographic answers.

## Handoff and gates

E01 PASS140, E02 PARTIAL22, E03 PASS19, E05 PASS25 and E04/E06 NOT EXECUTED remain.
Q01/Q08/Q13/Q15/Q27 remain BLOCKER; Q11/Q12 remain RFC_REQUIRED. Option B is
conditionally accepted direction only. E04 needs E01+E02 PASS; E06 needs E01+E02+E05
PASS and reviewed attachment assumptions. E08 needs E01/E02 and a frozen receipt/
authority candidate (E06/E07 for attachment states); E09 depends on E02/E08 and validity/
retention rules; E12 depends on E08/E09 and reviewed parallel R06/R07 authority scope.

R06 is a qualified draft, not a frozen executable candidate. Exact schemas/identifiers,
causal/authority objects, action policy, clocks/record horizons, persistence/sink recovery
and independent runtime evidence remain open. The next drafting task after this review
is qualified R07 key/authority lifecycle work. Parallel authorized decisions remain
required; no mandatory central coordinator, new NIP/kind, portable proof, FS/PCS,
production SDK, deployment or automatic merge is introduced.

Existing uncommitted documentation is preserved on `feature/persistent-multi-agent-workflow`,
HEAD `0967910262855d404d7078472b810305a5970075`. This task creates no commit/PR and
does not refresh historical PR #1/#2 remote status. All substantive deliverables and
final review findings belong in the repository; temporary provenance snapshots are
supporting working material only.
