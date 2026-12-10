# R08 candidate review and handoff

Status: ACCEPTED_FOR_PROVISIONAL_DRAFT_ONLY after independent QA/security review,
2026-10-15. Provisional text/data descriptions and a joint gap recommendation only.
No capability message or extension grammar is adopted.

## Scope and acceptance

The Product Owner authorized continuing after R07. The coordinator owns
[R08](R08-private-capabilities-and-extensions.md), [20 abstract cases](R08-cases.json),
the [joint gap review](draft-gap-review.md), this record, index/state/roadmap. QA and
security perform independent read-only final reviews; no additional research stream.

Acceptance requires known authenticated bootstrap, immutable scoped offer/response
binding, policy-preserving complete selection, strict required/optional handling,
cache/replay/freshness and privacy/no-side-effect boundaries. R03's closed lab schema
must remain intact. Claims are not compatibility evidence, authority or key enrollment.
R01/R02 absence and current source/implementation gaps must remain visible.

Inputs are existing ADR/risk Q07/Q21–Q26, R03–R07 and canonical E02/E04/E14/E15 plans.
The gap recommendation additionally inspects the historical JS/Rust recipient extraction
already recorded by R03. No new experiment, code edit/import, protocol negotiation,
crypto, key generation, download, commit or PR occurs. Static file hashes are provenance.

## Independent final review

The coordinator stopped writes to the RFC, corpus and gap review before requesting
these genuine reports from separate read-only subagent sessions:

| Role / actual session | Report ID | Decision |
| --- | --- | --- |
| QA `/root/e02_control_qa` | `QA-R08-REPOSITORY-AND-JOINT-GAPS-20261015` | ACCEPTED_FOR_PROVISIONAL_DRAFT_ONLY |
| Security `/root/e02_ingress_security` | `SECURITY-R08-DURABLE-PROVISIONAL-DRAFT-20261015` | ACCEPTED_FOR_PROVISIONAL_DRAFT_ONLY |

| Exact reviewed artifact | Bytes | SHA256 |
| --- | --- | --- |
| [R08 RFC](R08-private-capabilities-and-extensions.md) | 9963 | `8a494372f171e68663214109795a33970f0cc717e09fab88d44511aa6bd6fc23` |
| [20 descriptions](R08-cases.json) | 14625 | `eb2443e95f8cbfe0c627d274545d98f39d46770cbd90f3dde5bb76c400e8114a` |
| [Joint gap review](draft-gap-review.md) | 5568 | `1d52e8a596c81da6027cf75cde0aa33629d859833b367c607fdd2e53929e3320` |

Both independently matched hashes and read all three files, the full corpus/base and
current review/state/roadmap context against existing project inputs. No material issue
or required correction was identified. Both accepted the known-bootstrap/closed-R03
boundary, original offer versus response roles, immutable complete comparands, local
policy and full tuple selection, optional/mandatory semantics, cache/freshness and
privacy/no-side-effect constraints. No actual negotiated profile or interoperability
was inferred from hypothetical claims.

Both explicitly treated cases as clause-focused descriptions, not executed first-error
taxonomies or proof that a changed offer passed all preceding wire checks. QA verified
all 16 prior R03–R07 artifacts and the canonical 85 evidence hashes/five prefixes.
Both verified the historical JS/Rust source pins and the narrowly qualified missing-value
recipient extraction discrepancy. Non-string and empty-string cases are not mislabeled
as the same divergence. The R01/R02 absence and incomplete series remain visible.

Both recommend the gap review's new experimental recipient-count variant as an eligible
next bounded scope, preserving historical sources/results and independent delta review.
Neither regards the recommendation as executed remediation, permission for a full crypto/
signed-wire experiment or proof of transport conformance. Exact bootstrap/authority/
schema/extension/cache/budgets and independent runtime evidence remain OPEN.

Reviewers performed no edits, imports, crypto/network/model/outcome evaluation, experiment
or Git actions. Acceptance is provisional text/recommendation only, with no G1/G2/G3,
Q/E or SDK promotion. The author did not approve their own independent review.

## Static validation

- `python3 scripts/validate-workflow.py`: PASS; five roles/five skills, all 85 protected
  evidence hashes and five original prefixes match the unchanged baseline.
- Strict JSON/data inspection: PASS; 20 unique NOT_EXECUTED cases, valid X-clause
  references and 26 pointer changes with existing parents. All actual-work counters
  are zero and outcome evaluation is false. No proposed outcome was evaluated.
- Markdown links/anchors/fences: PASS across 16 current RFC/index/state/roadmap files;
  new documentation has no trailing whitespace or nonportable workspace links.
- All 16 prior R03–R07 artifacts remain byte-identical to pre-task inputs. The three
  stopped artifacts retain their recorded hashes; Git diff whitespace checks pass.
- Final artifacts still match both reviewed stopped pins. The coordinator subsequently
  recorded actual reports and updated recent state/roadmap only; Git HEAD is unchanged.

These checks inspect literal description data, links and file provenance. They do not
run an NBDP classifier, recipient extractor, negotiation, crypto or regression suite.
The gap review's implementation steps and runtime observations remain future work.

## Handoff

E01 PASS140, E02 PARTIAL22, E03 PASS19, E05 PASS25; E04/E06 NOT EXECUTED. Q01/Q08/
Q13/Q15/Q27 remain BLOCKER. Q07/Q21/Q26 remain RFC_REQUIRED, Q24 EXPERIMENT_REQUIRED
and Q22/Q23/Q25 DECIDED. E04 needs E01+E02 PASS; E06 needs E01+E02+E05 PASS and
reviewed attachment assumptions. E14 needs E02/E03/E08 and provisional R07/R08,
plus E13 for signer-supported transfer. Every other canonical dependency remains.

R08 exact bootstrap/offer/response/extension/cache grammar and independent evidence
remain open, along with R01/R02, authority, attachment and durable-effect gaps. The
recommended next bounded task is the experimental R03 recipient-count remediation
specified in the joint review; it has not begun. No new architecture decision, blocker
reclassification, production SDK, FS/PCS, portable-proof, legal-delivery or global
once-only claim is introduced. Parallel authorized decisions remain required.

Branch `feature/persistent-multi-agent-workflow`, HEAD
`0967910262855d404d7078472b810305a5970075`; uncommitted prior work is preserved.
Historical PR #1/#2 remote status is not refreshed. No publication or automatic merge.
