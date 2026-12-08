# R03 evidence and normative-review readiness overlay

Date: 2026-10-17. **G1 review input — not normative adoption or full R03 conformance.** This new overlay reconciles the frozen [R03 candidate](R03-encrypted-envelope.md), [original review](R03-review.md) and subsequent experiments. It changes no original RFC, source, case description, result, architecture decision or blocker. No experiment is executed for this task.

[Structured map](R03-evidence-readiness.json) contains exact source hashes, local evidence index IDs, C01–C08 coverage, named G gaps, owners and dependencies. Evidence IDs in this overlay are local references, not additional canonical E/Q/G identifiers. [Review-input manifest](evidence/r03-readiness/input-manifest.json) pins its inputs and these two deliverables. [Review handoff](R03-evidence-readiness-review.md) records actual independent decisions when available.

## Decision boundary

The package makes selected experimental behaviors assessable for clause-level normative review. It does not adopt them. C02 ordered-validation parts, C03 local role/pin, C04 recipient counting/proposed arity, C05 local archive attribution and C07 decoded-scalar parts have scoped runtime support. Whole-clause approval still requires the open boundaries below. C01 final carrier selection, C06 production recognition/context/extension policy, C07 raw-byte/resource rules and C08 context-qualified file/effect handling need further decisions or evidence.

Canonical records remain **E01 PASS140, E02 PARTIAL22, E03 PASS19, E05 PASS25, E04/E06 NOT EXECUTED**. E04 requires E01+E02 PASS; E06 additionally E05 PASS and a reviewed attachment profile. Q01/Q08/Q13/Q15/Q27 remain BLOCKER. Option B is conditionally accepted for architecture direction only. Baseline NIP44 has no FS/PCS; parallel authorized-device decisions are required. No SDK, production deployment, new NIP/kind, Git publication or merge follows.

Ordinary Nostr chat clients need not understand NBDP business envelopes. Missing ordinary-client evidence may honestly leave E02 PARTIAL while qualified RFC review progresses. This does not waive E04/E06's mandatory prerequisites or prove unsafe transport. Independent NBDP interoperability and safe transport behavior remain the relevant application objectives.

## Source lineage and scope of test inheritance

The original RFC's SOURCE statements describe the pinned historical adapters, not the latest experimental copies. Those original bytes remain unchanged. The following lineage reconciles that historical text without rewriting it:

| Revision in structured map | Change / exact source selection | Direct evidence on that revision |
| --- | --- | --- |
| historical | Original shared JS/Rust; [R03 source pins](R03-encrypted-envelope.md#review-cases-source-pins-and-remaining-gates) | Canonical E01/E02; retained failures |
| recipient-count | Historical JS plus [new Rust count guard](../../experiments/remediations/r03-recipient-count/variant/main.rs) | Stage10, full signed9, unchanged reference140 |
| local-preflight | [S0 JS/Rust copies](../../experiments/remediations/r03-local-preflight/IMPLEMENTATION_REVIEW.md) | Target48/94, caller-adapted reference140 |
| archive-context | [Archive expectation copies](../../experiments/remediations/r03-archive-context/IMPLEMENTATION_REVIEW.md) | Target67/130, copied S0reg48, reference140 |
| recipient-arity | [Exact two-cell copies](../../experiments/remediations/r03-recipient-arity/IMPLEMENTATION_REVIEW.md) | Target44/88 and unchanged67/48/140 regressions |
| decoded-scalars | [Latest JS scalar check; unchanged Rust](../../experiments/remediations/r03-unicode-scalars/REVIEW.md) | Target32/64 and unchanged C04reg44/88 only |

Latest JS is8102 bytes, SHA256 `fc5ab2174e5870c26f8c8dc122886308f213d8f69f8ae53f57e8c069f48b7ce2`; latest Rust is13971 bytes, SHA256 `94aa139b3c0acd8b8d3237ea638452e9d766f19047af76af88c5489671db7333`, byte-identical to recipient-arity Rust. Full hashes and paths for all six selections are in the structured map.

**The latest JS has not run the full67,48 or140 suites.** Their recorded passes belong to predecessor selections. Source inheritance and unchanged C04 outcomes support narrow continuity, not an unexecuted broader PASS. No broader rerun is required merely to write this overlay; any later request must identify a material change or uncovered acceptance criterion.

## Executed evidence index

Counts are per actual primary/independent-QA run, overlap and cannot be summed into unique coverage. A slash denotes descriptions / candidate path checks where applicable. Stage probes, source inspections, mock bookkeeping tests and abstract descriptions are distinct evidence types.

| Local evidence | Recorded scope / result | Actual report and limits |
| --- | --- | --- |
| canonical-E01 | PASS140 original checks | [E01](../../experiments/results/E01.md); helper success is not complete validation |
| canonical-E02 | PARTIAL22 original checks | [E02](../../experiments/results/E02.md); ordinary-client control missing, file stubs only |
| recipient-stage | Corrected stage10; two original stage disagreements retained | [Stage review](../../experiments/remediations/r03-recipient-count/REVIEW.md); no full wire proof at this stage alone |
| recipient-wire | Corrected9; actual historical Rust FAIL4 | [Signed-wire review](../../experiments/remediations/r03-recipient-wire/REVIEW.md); both missing-tag orders/roles after valid authenticated prefixes |
| recipient-reference | PASS140 | [Unchanged reference](../../experiments/remediations/r03-e01-reference/REVIEW.md); selected recipient-count source |
| S0-target | PASS48/94,46 common + two JS-native | [S0 runtime](../../experiments/remediations/r03-local-preflight/RUNTIME_REVIEW.md); presence/types/local precedence, baseline70 deviations/parity12 |
| S0-reference | PASS140 | [Caller-adapted reference](../../experiments/remediations/r03-s0-e01-reference/RUNTIME_REVIEW.md); two explicit incoming-role calls, assertions/order retained |
| archive-target | PASS67/130,63 common + four JS-native | [Archive runtime](../../experiments/remediations/r03-archive-context/RUNTIME_REVIEW.md); matched/unmatched tuple and output absence; baseline90/parity0 |
| archive-S0-regression | PASS48,94 baseline +94 candidate checks | [Copied S0 regression](../../experiments/remediations/r03-archive-s0-regression/RUNTIME_REVIEW.md); only two reviewed explicit-false oracle additions |
| archive-reference | PASS140 | [Archive reference](../../experiments/remediations/r03-archive-e01-reference/RUNTIME_REVIEW.md); exact caller-adapted assertions/order |
| arity-target | PASS44/88 | [Arity runtime](../../experiments/remediations/r03-recipient-arity/RUNTIME_REVIEW.md); baseline22 differences across11,parity0 |
| arity-archive-regression / arity-S0-regression / arity-reference | PASS67/130,48/94 candidate plus94 baseline,140 | [Three regressions](../../experiments/remediations/r03-arity-regressions/RUNTIME_REVIEW.md); exact arity sources |
| scalar-target | PASS32/64 | [Scalar runtime](../../experiments/remediations/r03-unicode-scalars/RUNTIME_REVIEW.md); four parse layers, exact25 recipes, seven valid Unicode controls |
| scalar-C04-regression | PASS44/88 | [Same scalar handoff](../../experiments/remediations/r03-unicode-scalars/RUNTIME_REVIEW.md); all88 full candidate outputs match original C04 |

The remediation entries record actual independent QA repeats at their respective stage, targeted or reference scopes. Canonical E01 has a separately recorded complete QA rerun. Canonical E02 has independent result/source review; no complete independent22-check repeat is recorded in the cited QA evidence. Its primary PARTIAL22 and missing ordinary-client control remain unchanged. The structured map identifies review mode and whether a scoped QA repeat is recorded for each entry. Security review is distinct from runtime repetition. Later controllers bind complete Rust sources through exact source RPC and owned binary hashes, pin inputs/dependencies and separate assertion success from final qualified results. These are synthetic offline adapters over existing library families, not complete independently implemented NBDP products or a professional cryptographic audit. Partial JS dependency provenance, nonhermetic hosts, post-collection capture caps and best-effort cleanup remain limitations.

The original45 abstract RFC descriptions and frozen later planning corpora retain their original NOT_EXECUTED labels. No task executed the original45 as one signed-wire suite. Clause mapping does not establish complete execution of every proposed mutation or all input combinations.

## C01–C08 readiness map

| Clause | What the scoped evidence supports for normative review | Remaining decision/evidence; responsible roles |
| --- | --- | --- |
| C01 transport | Existing NIP44v2 →1059/13 →14 validation and recorded adapter exchange; narrower application subset is explicit | Final carrier/ordinary-client and kind15 evidence: architect + QA; Q06/Q24, E02/E06 |
| C02 ordered validation | Tested S0/auth/hash/author/routing/classification priorities and exact diagnostics/traces on recorded inputs | Raw-byte acquisition, whole-frame/CPU/allocation limits, generic handoff/effect safety: architect + security + QA; Q04/Q10/E04/R04–R07 |
| C03 local role/pin | Own-field presence, closed role, exact ASCII pin format before wire processing; supplied valid pin equality after authentication | Enrollment, device/business authority and normative API adoption: architect + security; R02/R07, Q02/Q17/Q26 |
| C04 recipients | Every named p counts, including missing value; type/count/arity/key order and valid controls; no tag/content rewrite | Adopt/reject the exact two-cell subset as a profile decision; source-only unrelated empty-tag mismatch: architect + QA + security; G-P-TAGS/Q04/Q07 |
| C05 archive | Remote AND context attribution on recognized kind14; strict boolean/absence, unmatched preservation, incoming non-dispatch on archive path | Production context identity/scope, durable retention, enrollment/effect authority: architect + security; R02/R04/R07/Q13/Q15/Q17 |
| C06 identities/classification | Exact saved rumor/content/tags, wrapper versus operation distinction, lab classification/version/required-feature and non-dispatch controls | Production discriminator/context/whitespace/BOM/extension policy; operation/replay semantics: architect + security; R04/R06/R08/Q07/Q11/Q12/Q26 |
| C07 parsing/schema | Existing lab schema/numeric/duplicate/depth controls; decoded Unicode keys/values across four layers, valid pair/literal/NUL/NFC/NFD preservation | Raw-invalidUTF8 acquisition, malformed-key diagnostics, whole resource budgets and production schema: architect + security + QA; Q04/Q07/Q10/E04 |
| C08 files/effects | Authentication/routing before bounded metadata classification; no archive-context assertion from kind15 URL/caller expectation | Correlation, verified bytes, retrieval permission and effects/authority: architect + security; R04–R07/E06/E07/E08/E09/E12/Q08/Q15/Q27 |

Diagnostics/traces plus source review support the stated ordering. Identical recipient diagnostics alone do not prove internal count/arity/key call order. Return flags and absence of implemented fetch/effect callbacks do not establish general zero effects, durable replay or safe arbitrary consumer behavior. Lab context `synthetic` remains coarse; a matching tuple is local attribution, not enrollment, a globally unique workflow or business authority.

## Reconcile the original gap ledger

| Existing identifier / ledger label | Evidence overlay status | Remaining obligation / owner |
| --- | --- | --- |
| G-ROLE-PIN | Experimental S0 contract implemented/tested on recorded variants; original historical gap observed | Normative presence/type/ordering contract and separate enrollment/authority; architect + security |
| G-P-TAGS | Historical count discrepancy observed and remediated in experimental copies; exact arity separately tested | Two-cell narrowing is not a Nostr repair; unrelated empty tags remain source-only; architect + QA + security |
| G-ARCHIVE-CONTEXT | Local expectation API and tuple attribution tested in lab | Production context semantics/retention/authority unresolved; architect + security |
| G-KIND15-CONTEXT | OPEN: validated metadata remains pending/unattributed | R04/R05 binding and permission before context-qualified handoff/fetch; architect + security |
| R04/R05 | OPEN cross-RFC contract | Exact bytes/revisions/conflicts/file profile/correlation; E06/E07/E09, Q08/Q27; architect + security |
| R06/R07 | OPEN cross-RFC contract | Receipts, persistent replay, authority/revocation/freshness and parallel causal effects; E08/E09/E12–E14/Q15; architect + security + QA |
| R08 / Q07 | OPEN production profile decision | Identifiers/context/version, recognition, optional/required extensions and capabilities; architect + security |
| Q06/Q10/Q24 / G2 | External/runtime prerequisites retained | E02 remains PARTIAL; E04/E06 dependency gates unchanged; architect + QA + security |
| G0/G1/G3 | No promotion from this package | Full threat review, exact normative adoption and separate SDK authorization; Product Owner + architect + security |

None of these ledger labels is silently closed by a PASS. The original RFC remains a provisional historical proposal; the overlay records progress at exact experimental revisions.

## Negative history and explicit open boundaries

Historical signed recipient FAIL4 and S0 baseline FAIL70 over38 descriptions/parity12 remain intact. Their historical security reviews assigned MEDIUM within the documented scope; this package does not change severity or Q classifications. Archive baseline90 over47 descriptions/parity0 reflects new API outcomes, not a demonstrated unsafe consumer. Arity baseline22 over11/parity0 reflects broader tag acceptance/ordering versus the subset, not universal Nostr invalidity. Scalar baseline11 JS differences includes two accepts and nine later refusal diagnostics; Rust0/parity11, no trace differences, no assigned exploit severity.

Initial glue import failure before wire assertions, source-preparation/runner-classification and cleanup HOLDs, simulated bookkeeping failures and corrected planning descriptions remain in their original handoffs. In arity planning, RA34 changed an unrelated `[]` to `["z"]` after a MEDIUM source-only feasibility HOLD; it did not execute or remediate Rust's empty-tag parser discrepancy. C07's exploratory missing-path read likewise is not a protocol failure. No original negative is overwritten or converted to PASS here.

Outstanding boundaries requiring separate treatment are:

- **Source-only discrepancies:** unrelated empty-tag typed parsing; raw-invalidUTF8 string acquisition/decoder differences; malformed-key JS scanner diagnostics. ASCII escaped scalar tests cannot detect bytes already replaced during decoding.
- **Unselected profile decisions:** production identifiers/context/recognition/extensions; exact bilateral arity adoption and treatment of unrelated empty tags; production schema, diagnostic/API and resource policies.
- **Missing external/runtime evidence:** ordinary-client E02 control and gated E04/E06; complete frame/allocation/CPU/queue budgets; file producer/consumer/host and operational retention evidence.
- **Cross-RFC security/business contracts:** file context/commitments/retrieval authorization, signed authority/revocation, replay persistence/restore, concurrent decisions/effects and full threat model. A matched archive or authentic rumor does not solve them.

## Concrete next review step

Prepare one R03 normative-decision worksheet with proposed wording/alternatives for role/pin, recipient subset/empty-tag treatment, archive tuple and production context/recognition, and decoded-scalar versus raw-byte boundaries. Each row should cite this package's exact evidence, residual risk, owner and dependencies and mark whether a normative choice, source investigation or later experiment is required. Independent architecture/security/QA assess it before any clause is adopted. Do not select an alternative by default or treat source quirks as automatic implementation tasks.

This is a bounded path toward an assessable G1 decision. It authorizes no additional experiments, broader reference reruns, SDK, external messages, commit, PR or merge. Historical PR #1/#2 are unrefreshed dependencies; current artifacts remain uncommitted on `feature/persistent-multi-agent-workflow`, HEAD `0967910262855d404d7078472b810305a5970075`.
