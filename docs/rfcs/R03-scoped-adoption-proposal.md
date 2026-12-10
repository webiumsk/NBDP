# R03 scoped-adoption decision proposal

Date: 2026-10-17. **PROPOSED FOR SCOPED ADOPTION; NOT ADOPTED.** This is the concrete decision slate for option A of D01/D02/D04/D07, with an exact unapplied RFC patch. Recommendations do not change the immutable worksheet, approve an entire clause/RFC or pass G1. No normative option is adopted.

## Concrete change under review

The [exact patch](R03-scoped-adoption-proposal.patch) targets the frozen [original R03](R03-encrypted-envelope.md). The [structured proposal](R03-scoped-adoption-proposal.json) records every before/after string, original/proposed hashes, recommendations, deterministic archive-result table and unchanged evidence lineage. The patch is review data and has not been applied. Original RFCs, sources, cases, results and the [eight-row worksheet](R03-decision-worksheet.md) remain unchanged.

The proposed changes are limited to a scope/history qualification note and four clause parts. The original SOURCE gap paragraphs remain historical observations about their original adapter selection; later copies/evidence are separately pinned. All surrounding RFC text is retained. Production adoption, source implementation and experiments are separate actions.

| Worksheet reference | Recommendation for later recorded adoption | Exact RFC part | Remaining whole-clause boundary |
| --- | --- | --- | --- |
| D01 | A: own role, supplied sender pin, S0 presence/ordering | C03 first proposed paragraph | Enrollment/device/business authority; role values closed, all options keys are not closed |
| D02 | A: count every named p, exactly one two-cell recipient | C04 recipient paragraph | D03 generic minimum-cell candidate alignment; broader Nostr syntax remains valid outside subset |
| D04 | A: optional supplied remote/context with deterministic archive boolean | C05 selectors/unmatched paragraphs | Production context/authority/retention and kind15 correlation |
| D07 | A: decoded scalar keys/values at existing parse boundaries | C07 decoded/raw boundary sentence | D08 strict byte acquisition, resource limits and diagnostic parity |

## Exact proposed clause wording

### R03-D01 — recommend A; adoptedOption null

The caller MUST supply an own role field equal to incoming or archive. A missing, null, unknown or non-string role MUST refuse at S0. A supplied expectedSender MUST be exactly 64 lowercase ASCII hexadecimal characters; property absence MUST differ from null. No trimming or coercion is allowed. Local validation MUST precede protocol JSON processing or decryption. A valid supplied pin MUST equal the authenticated rumor/seal author at S4. The wire MUST NOT select the role. S0 selector precedence is role, expectedSender, expectedRemoteRecipient, expectedContext; the latter two are specified by R03-D04.

Evidence: `S0-target`, `S0-reference`, `archive-target`. Owners: architect, security, qa. Dependencies: R02, R07, Q02, Q17, Q26, R03-D04.

Before adoption: Approve exact local API semantics separately from wire/production authority; map bindings to source selection and preserve S0 precedence.

### R03-D02 — recommend A; adoptedOption null

After S3 general tag-shape validation, S4 MUST count every tag whose first cell is exactly p, including a named p with no value. Exactly one named p MUST exist and it MUST contain exactly two string cells: p and a 64-character lowercase ASCII hexadecimal recipient key. Type, count, arity and key validation MUST preserve their recorded order. Tags and content MUST NOT be stripped, reordered or rewritten to obtain acceptance.

Evidence: `recipient-stage`, `recipient-wire`, `arity-target`, `arity-archive-regression`, `arity-S0-regression`, `arity-reference`, `scalar-C04-regression`. Owners: architect, qa, security. Dependencies: Q04, Q07, R03-D03.

Before adoption: Choose a bilateral subset explicitly; accepting relay hints is a normative profile alternative and cannot be enabled by silently normalizing authenticated tags. Resolve the independent generic minimum-cell issue in R03-D03.

### R03-D04 — recommend A; adoptedOption null

Supplied expectedRemoteRecipient MUST be exactly 64 lowercase ASCII hexadecimal characters; supplied expectedContext MUST be a nonempty Unicode-scalar-valid string. Absence differs from null; malformed supplied selectors MUST refuse at S0 without trimming or coercion. On a valid recognized kind14 archive, matched attribution MUST be true only when both selectors are supplied and exactly match authenticated inner p/envelope to and envelope context. Missing either or a valid mismatch MUST produce authenticated unmatched archive metadata, with no incoming dispatch, file handoff/fetch or business effect. Earlier authentication, routing, schema or sender-pin failures MUST refuse, never be salvaged as unmatched archive.

Evidence: `archive-target`, `archive-S0-regression`, `archive-reference`, `arity-archive-regression`. Owners: architect, security, qa. Dependencies: R02, R04, R07, Q13, Q15, Q17, R03-D01, R03-D05.

Before adoption: Review API choice and exact boolean/absence semantics; production use requires R04/R07 context identity and authorization binding. Kind15 remains separate and pending/unattributed.

### R03-D07 — recommend A; adoptedOption null

At each existing JSON parse boundary S1, S2, S3 and recognized S5, decoded strings and object keys MUST contain only Unicode scalar values; surviving unpaired UTF-16 surrogates MUST refuse before shape/schema checks at that boundary. Existing scanner/token/depth checks and authentication precedence MUST be preserved. Valid surrogate pairs/non-BMP scalars, NUL, NFC/NFD distinctions and exact content/tag/hash values MUST remain unchanged. This rule MUST NOT introduce JSON parsing of non-candidate chat or kind15 URL content.

Evidence: `scalar-target`, `scalar-C04-regression`. Owners: architect, security, qa. Dependencies: Q04, Q07, Q10, E04, R03-D06, R03-D08.

Before adoption: Review exact decoded-boundary restriction separately from raw byte acquisition, scanner precedence, malformed-key diagnostics and production schemas.

## Deterministic archive result and unchanged validation ordering

The patch explicitly names the already implemented local `archiveConversationMatched` metadata and spells out **true if and only if** both valid selectors are supplied and both authenticated comparisons match; false otherwise. This clarifies the worksheet phrase “true only when” against its actual tested contract. It creates no wire field. The field contract is only for valid recognized kind14 archive results. Invalid supplied selectors fail S0; bad authentication/routing/schema/sender pin refuses at its existing stage. None becomes a valid unmatched result. Incoming, chat and kind15 receive no new result-field rule.

| Remote supplied | Context supplied | Remote equal | Context equal | Archive matched |
| --- | --- | --- | --- | --- |
| false | false | false | false | false |
| true | false | true | false | false |
| false | true | false | true | false |
| true | true | false | false | false |
| true | true | true | false | false |
| true | true | false | true | false |
| true | true | true | true | true |

Missing-selector equality columns are illustrative placeholders, not evaluated comparisons. On both-supplied rows they show the full four-way AND behavior. Earlier incoming/local-author/from/to and local archive sender-pin bindings remain. Preservation is bounded local handling, not proof of durable storage or a retention service level. Selector equality supplies local attribution, never organization/device/business authority.

S0 role/sender/remote/context precedence remains before protocol processing. S3 general tag types precede S4 recipient count, arity and key; no stripping/reordering/content rewriting. Existing scanner/token/depth and authenticated-decryption ordering remain before later parse/shape/schema checks. C07 applies at existing S1/S2/S3/recognized S5, with no newly parsed chat/kind15 URL. Valid Unicode, NUL and NFC/NFD/content/hash distinctions remain exact.

## Evidence sufficient for scoped text review

The [accepted readiness map](R03-evidence-readiness.json) and [worksheet review](R03-decision-worksheet-review.md) provide the exact copied15-entry evidence index and six source lineages in this proposal. IDs refer to those exact entries, not new tests. Stage probes, signed-wire evidence and frozen-reference results remain different evidence classes. Counts overlap; do not sum them as unique coverage.

- D01: local-preflight target48/94 and caller-adapted reference140 on those sources; archive adds remote/context presence/ordering on its own selection.
- D02: arity target44/88 with predecessor-source archive67/130, S0 candidate94 plus baseline94 and reference140; latest scalar C04 regression44/88 reproduces all88 whole candidate outputs exactly.
- D04: archive target67/130 and source-specific S0/reference regressions, later arity archive67/130. No latest-scalar full67 result is recorded.
- D07: latest scalar target32/64 and C04 regression44/88, each with actual independent QA repeat/security review. No latest-source full67/48/140 result exists.

The original case-description JSON files remain NOT_EXECUTED planning inputs; their later actual executions are in the linked runtime archives. Original45 abstract R03 cases were not executed as one suite. Existing signed-recipient FAIL4, S0 baseline70 deviations/parity12, archive90, arity22, scalar11 JS differences and earlier preparation/review negatives remain in their original qualified records. No historical failure is overwritten. Canonical E02 is PARTIAL22 with independent result/source review, not a recorded complete independent22-check repeat.

These records support assessing exact scoped text. They are not a complete latest-source, whole-clause, raw-byte, independent-client or production conformance certification. New experiment runs are not warranted just to review an unapplied text patch. A later code change or uncovered behavioral requirement needs its own exact evidence assessment.

## Explicitly deferred decisions and gates

- R03-D03: Source-backed minimum1 tag item needs separately reviewed candidate alignment/evidence; source-only finding is no runtime result.
- R03-D05: Production context grammar and R04/R07 authority/R08 profile bindings incomplete.
- R03-D06: Lab recognition remains historical; no production recognition option is selected; corrected B remains unimplemented.
- R03-D08: Exact raw-byte acquisition API/decoder ownership and independent invalid-byte evidence missing.

D02 depends on D03 for completion of the generic tag contract; recommending the recipient rule does not close that dependency or implicitly allow zero-cell items. D04 does not solve D05 production context; D07 does not solve D08 raw bytes. Production recognition stays under R08. C01 carrier finalization, complete C02/C07 resource safety, C08 kind15 correlation, R04 multi-file mapping, R05 Q08/Q27 bytes/nonce/retrieval, R06/R07 replay/parallel authority and later E08/E09/E12 remain open.

Canonical E01 PASS140, E02 PARTIAL22, E03 PASS19, E05 PASS25; E04/E06 NOT EXECUTED. E04 requires E01+E02 PASS; E06 also E05 PASS and a reviewed attachment profile. An ordinary chat client need not understand NBDP business JSON; retaining PARTIAL can be correct and does not stop qualified RFC work or waive those experiment prerequisites. Q01/Q08/Q13/Q15/Q27 remain BLOCKER. Option B remains conditional; baseline NIP44 provides no FS/PCS; parallel authorized devices remain required. No SDK, production deployment, new NIP/kind or production identifier is authorized.

## Acceptance and later decision record

1. Patch reconstructed from declared exact changes against the pinned original RFC; hypothetical resulting hash matches; patch is not applied.
2. Only the global scope/history note and C03 first proposed paragraph, C04 recipient paragraph, C05 selector/unmatched paragraphs and C07 decoded/raw boundary sentence differ. All remaining original text is preserved.
3. Four recommendations are A; adoptedOption remains null. Original eight-row worksheet remains byte-for-byte UNSELECTED/null. Deferred rows and all canonical gates remain unchanged.
4. Each recommended clause keeps exact option-A wording with explicit scope qualifications; archive iff truth table matches the already recorded boolean contract. No new wire field, identifier or public diagnostic is allocated.
5. Independent architecture/QA/security review must accept exact text/evidence scope before a later recorded adoption. Review acceptance itself selects no normative clause.
6. No new protocol execution is necessary to validate this document. Any future source change or material uncovered behavior requires its own bounded implementation/evidence scope.

Final clause adoption needs a separate explicit decision recording exact scope/text, rationale, applicable source evidence and residual gates. This continuation prepares the proposal and independent review; routine approval delegation does not establish whole-RFC/G1/G3 adoption. Until that record exists, adoptedOption remains null and this patch stays unapplied. No automatic implementation, broader rerun or publication follows.
