# R03 normative-decision worksheet

Date: 2026-10-17. **UNSELECTED PROPOSALS FOR INDEPENDENT REVIEW ONLY.** The coordinator authors this worksheet; independent specialists review it separately. Every MUST/MAY below is conditional proposed wording, not an adopted clause. All eight local decisions remain UNSELECTED and selectedOption is null. Local R03-D identifiers are worksheet labels, not new canonical E/Q/G identifiers.

The [structured worksheet](R03-decision-worksheet.json) is the machine counterpart. The [accepted evidence/readiness overlay](R03-evidence-readiness.md), [exact evidence map](R03-evidence-readiness.json) and [prior review handoff](R03-evidence-readiness-review.md) remain unchanged. This document proposes no source edit, experiment, new NIP/kind, production identifier, public error-code allocation or gate promotion.

## Source and evidence constraints

The [actual read-only researcher report](evidence/r03-decisions/source-research.json) pins the following source facts. [NIP-01 tags](https://github.com/nostr-protocol/nips/blob/a79e21d90fce5465b50ef385dd368bba99ec4a0b/01.md#tags) require one or more strings per item. `tags:[]` differs from `tags:[[]]`; the latter is outside that format. [NIP-59 seal tags](https://github.com/nostr-protocol/nips/blob/a79e21d90fce5465b50ef385dd368bba99ec4a0b/59.md#2-the-seal-event-kind) use the empty collection. [Pinned Rust Tag::parse](https://github.com/nostrdevkit/nostr/blob/463f0c2d48e1d3c9e295cc231715d8a3855c65d3/nostr/src/event/tag/mod.rs#L120-L138) refuses an empty vector. D03 proposes an explicit lower bound; it does not correct an upstream ambiguity or establish a Rust parser defect.

[RFC8259 section 2](https://www.rfc-editor.org/rfc/rfc8259.html#section-2) defines four JSON whitespace characters; [section 8.1](https://www.rfc-editor.org/rfc/rfc8259.html#section-8.1) treats BOM separately. [Section 8.2](https://www.rfc-editor.org/rfc/rfc8259.html#section-8.2) permits lone-surrogate escape syntax through its grammar. Decoded scalar restrictions differ from [RFC3629 UTF8 byte validity](https://www.rfc-editor.org/rfc/rfc3629.html#section-3).

Evidence IDs below refer exactly to the copied evidenceIndex and sourceLineage in the structured worksheet and the original readiness map; report paths, source hashes, count units and per-entry QA evidence modes are retained. Counts overlap and are not unique totals. Latest scalar source has only32/64 target and44/88 regression evidence; full67/48/140 passes belong to predecessor selections. Canonical E02 is PARTIAL22, independently result/source reviewed, without a recorded complete independent22-check repeat. Original45 abstract R03 cases were not executed as one suite.

## Decision slate

| Local decision | Subject | Nonbinding recommendation | Status |
| --- | --- | --- | --- |
| R03-D01 | Local role and sender-pin API | Prefer A for clause review of the tested candidate; no selection is made. | UNSELECTED |
| R03-D02 | Bilateral recipient count and arity | Prefer A for the already tested bilateral candidate. Broader Nostr syntax is not thereby invalid. | UNSELECTED |
| R03-D03 | Generic empty tag-item lower bound | Recommend A as a source-backed proposed clarification, conditional on reviewed candidate alignment and future evidence. It is not an already completed remediation. | UNSELECTED |
| R03-D04 | Kind14 archive tuple and selector API | Prefer A for the scoped experimental API. Production context/authority remains R03-D05. | UNSELECTED |
| R03-D05 | Lab context versus production identity contract | Retain lab-only scope while production specification work is outstanding. B is exact prerequisite wording, not a complete selectable production wire contract. | UNSELECTED |
| R03-D06 | Recognition, whitespace and BOM policy | A is the reproducible lab reference. Production selection remains open with R08; no default production choice is made. | UNSELECTED |
| R03-D07 | Decoded Unicode scalar contract | Prefer A for exact decoded-scalar clause review of the latest tested selection. B is deferred research, not an equivalent ready implementation. | UNSELECTED |
| R03-D08 | Raw UTF8 acquisition ownership | Do not select a boundary owner until the exact API and authentication/decoder ordering are specified. A/B divide responsibility; neither waives strictness. | UNSELECTED |

## R03-D01 — Local role and sender-pin API

**UNSELECTED; selectedOption: null.** Clauses: C02, C03. Named gaps: G-ROLE-PIN. Evidence: `S0-target`, `S0-reference`, `archive-target`.

### Option A — Presence-aware local options

Kind: `CANDIDATE_CLAUSE`. Readiness: `SCOPED_IMPLEMENTATION_EVIDENCE_NOT_ADOPTED`.

**Conditional proposed wording:** The caller MUST supply an own role field equal to incoming or archive. A missing, null, unknown or non-string role MUST refuse at S0. A supplied expectedSender MUST be exactly 64 lowercase ASCII hexadecimal characters; property absence MUST differ from null. No trimming or coercion is allowed. Local validation MUST precede protocol JSON processing or decryption. A valid supplied pin MUST equal the authenticated rumor/seal author at S4. The wire MUST NOT select the role. S0 selector precedence is role, expectedSender, expectedRemoteRecipient, expectedContext; the latter two are specified by R03-D04.

### Option B — Separate explicit local entrypoints

Kind: `UNIMPLEMENTED_API_ALTERNATIVE`. Readiness: `API_DESIGN_AND_INDEPENDENT_EVIDENCE_REQUIRED`.

**Conditional proposed wording:** The local API MUST expose distinct incoming and archive entrypoints, binding the role before protocol processing. Neither entrypoint may infer a role from wire data or default an omitted selector. Supplied sender pins MUST obey option A presence, format, comparison and validation-order rules. The exact language bindings and conflict handling MUST be reviewed before use.

**Nonbinding recommendation:** Prefer A for clause review of the tested candidate; no selection is made.

**Current evidence and limits:**

- S0-target is PASS48/94 on the local-preflight selection; S0-reference is PASS140 with two explicit incoming-role caller adaptations. Archive adds supplied-selector validation on its own pinned sources.
- This closes the role value set, not the entire options-object key set; existing cap/resource options are not prohibited. Hex syntax is not proof of a curve point, enrollment or business/device authority. Latest scalar source has not repeated the full48/140.

**Before adoption:**

- Approve exact local API semantics separately from wire/production authority; map bindings to source selection and preserve S0 precedence.

**Proposed acceptance criteria — NOT EXECUTED by this task:**

- Absent/null/non-string/unknown roles and supplied malformed pins refuse before protocol parsing/decryption; a valid supplied pin is compared only to an authenticated author.
- Exercise both roles, absent versus null pins and multi-fault precedence on coherently authenticated controls; no default-role or truthiness bypass.

**Owners:** architect, security, qa. **Dependencies:** R02, R07, Q02, Q17, Q26, R03-D04.

## R03-D02 — Bilateral recipient count and arity

**UNSELECTED; selectedOption: null.** Clauses: C04. Named gaps: G-P-TAGS. Evidence: `recipient-stage`, `recipient-wire`, `arity-target`, `arity-archive-regression`, `arity-S0-regression`, `arity-reference`, `scalar-C04-regression`.

### Option A — Exact two-cell recipient subset

Kind: `CANDIDATE_CLAUSE`. Readiness: `SCOPED_IMPLEMENTATION_EVIDENCE_NOT_ADOPTED`.

**Conditional proposed wording:** After S3 general tag-shape validation, S4 MUST count every tag whose first cell is exactly p, including a named p with no value. Exactly one named p MUST exist and it MUST contain exactly two string cells: p and a 64-character lowercase ASCII hexadecimal recipient key. Type, count, arity and key validation MUST preserve their recorded order. Tags and content MUST NOT be stripped, reordered or rewritten to obtain acceptance.

### Option B — One recipient with optional opaque hint

Kind: `UNIMPLEMENTED_PROFILE_ALTERNATIVE`. Readiness: `NEW_PROFILE_IMPLEMENTATION_AND_INDEPENDENT_EVIDENCE_REQUIRED`.

**Conditional proposed wording:** The same general-shape, complete named-p counting, uniqueness, validation order and key rules as option A MUST apply, except the unique p tag MUST contain exactly two or three string cells. The optional third cell MUST be preserved as an opaque relay hint and MUST NOT authorize fetching, routing or a business effect. More than three cells MUST refuse. No group or additional recipient is admitted.

**Nonbinding recommendation:** Prefer A for the already tested bilateral candidate. Broader Nostr syntax is not thereby invalid.

**Current evidence and limits:**

- Arity-target is PASS44/88 on the arity selection. Its source-bound regressions are 67/130,48/94 candidate plus94 baseline,140. Latest scalar-C04-regression is only44/88, with whole results equal to original C04.
- Recipient-stage is a source-bound stage probe, distinct from the signed recipient-wire evidence. Earlier broad acceptance of hints does not establish conformance to option B. Arity historical22 differences reflect a candidate-profile choice; signed recipient FAIL4 is retained.

**Before adoption:**

- Choose a bilateral subset explicitly; accepting relay hints is a normative profile alternative and cannot be enabled by silently normalizing authenticated tags. Resolve the independent generic minimum-cell issue in R03-D03.

**Proposed acceptance criteria — NOT EXECUTED by this task:**

- Coherent signed-wire tests cover absent/duplicate/bare p, invalid cell type, third/fourth cells, valid controls, S3-before-S4 order and exact preservation.
- A rejects any third cell; B accepts exactly one opaque third string only, with no fetch/routing/effect authorization. Neither filters malformed named p before counting.

**Owners:** architect, qa, security. **Dependencies:** Q04, Q07, R03-D03.

## R03-D03 — Generic empty tag-item lower bound

**UNSELECTED; selectedOption: null.** Clauses: C04. Named gaps: no new G identifier. Evidence: source-only; no runtime evidence claimed.

### Option A — Make the upstream minimum explicit

Kind: `PROPOSED_SOURCE_BACKED_CLARIFICATION`. Readiness: `SOURCE_BACKED_RULE_REQUIRES_CANDIDATE_ALIGNMENT_AND_NEW_EVIDENCE`.

**Conditional proposed wording:** At S3, rumor tags MUST be an array of at most 64 tag items. Each item MUST be an array of one through eight string cells. This minimum applies to each item, not to the outer tags collection; it does not require a generic minimum of two cells or a nonempty tag name. The kind13 seal MUST retain its separately specified empty tags collection. Recipient existence and p-specific arity MUST still be checked at S4.

### Option B — Defer the omitted lower-bound clause

Kind: `DEFER_CLAUSE`. Readiness: `DEFERRAL_ONLY_NOT_AN_ALTERNATIVE_CONFORMING_WIRE_RULE`.

**Conditional proposed wording:** Adoption of the generic minimum-cell clause MUST remain deferred until the candidate implementations and source-bound acceptance evidence are reconciled. A zero-cell tag item MUST NOT be described as conforming to the pinned NIP-01 tag format. This deferral does not authorize accepting such an item or alter the empty seal-tag collection rule.

**Nonbinding recommendation:** Recommend A as a source-backed proposed clarification, conditional on reviewed candidate alignment and future evidence. It is not an already completed remediation.

**Current evidence and limits:**

- Actual read-only researcher pinned NIP-01: each tag item has one or more strings. tags:[] is distinct from tags:[[]]. Current at-most8 draft wording omits the lower bound.
- Pinned Rust Tag::parse rejects an empty vector; JS permits it in general-shape validation. No signed-wire runtime observation for this unrelated empty-tag case is claimed. Earlier RA34 [] to ["z"] was a source-only planning correction, not a parser fix. This is not an upstream ambiguity or a Rust parser defect.

**Before adoption:**

- Architect/security review the exact proposed clarification; scope a later candidate-alignment task before any implementation or runtime claim. Keep the original RFC/source/results frozen in this task.

**Proposed acceptance criteria — NOT EXECUTED by this task:**

- Future coherent controls distinguish empty collection, zero-cell item, ["x"], [""], named bare p and a valid p plus unrelated empty item; member-type negatives and duplicate-p ordering remain covered.
- Zero-cell rumor item refuses at S3; no generic nonempty-name/minimum2 rule is introduced. Seal tags:[] continues to pass its own empty-collection rule. These are proposed tests, not executed evidence.

**Owners:** architect, qa, security. **Dependencies:** Q04, Q07, pinned NIP-01, pinned NIP-59, R03-D02.

## R03-D04 — Kind14 archive tuple and selector API

**UNSELECTED; selectedOption: null.** Clauses: C03, C05. Named gaps: G-ARCHIVE-CONTEXT. Evidence: `archive-target`, `archive-S0-regression`, `archive-reference`, `arity-archive-regression`.

### Option A — Optional selectors with unmatched result

Kind: `CANDIDATE_CLAUSE`. Readiness: `SCOPED_IMPLEMENTATION_EVIDENCE_NOT_ADOPTED`.

**Conditional proposed wording:** Supplied expectedRemoteRecipient MUST be exactly 64 lowercase ASCII hexadecimal characters; supplied expectedContext MUST be a nonempty Unicode-scalar-valid string. Absence differs from null; malformed supplied selectors MUST refuse at S0 without trimming or coercion. On a valid recognized kind14 archive, matched attribution MUST be true only when both selectors are supplied and exactly match authenticated inner p/envelope to and envelope context. Missing either or a valid mismatch MUST produce authenticated unmatched archive metadata, with no incoming dispatch, file handoff/fetch or business effect. Earlier authentication, routing, schema or sender-pin failures MUST refuse, never be salvaged as unmatched archive.

### Option B — Require both selectors at archive entry

Kind: `UNIMPLEMENTED_API_ALTERNATIVE`. Readiness: `API_NARROWING_AND_INDEPENDENT_EVIDENCE_REQUIRED`.

**Conditional proposed wording:** The context-qualified archive entrypoint MUST require both expectedRemoteRecipient and expectedContext at S0 and MUST enforce option A supplied-value validation. A valid mismatch MUST remain authenticated unmatched archive, never incoming dispatch. The exact entrypoint binding and missing-selector diagnostic order MUST be reviewed before use; no unqualified archive call may claim matched context.

**Nonbinding recommendation:** Prefer A for the scoped experimental API. Production context/authority remains R03-D05.

**Current evidence and limits:**

- Archive-target is PASS67/130 on archive sources; its S0 regression and reference are separately pinned. Later arity-archive regression covers67/130 on arity sources, not on the latest scalar JS.
- Archive requires local authenticated author; its sender pin matches that local author, not the remote peer. Matching selectors give local attribution only, not enrollment/authority. matched is result metadata, not a new wire field. Preserved metadata requires bounded local policy; no durable persistence or retention duration is proven. Incoming-role selectors cannot convert role or grant context authority.

**Before adoption:**

- Review API choice and exact boolean/absence semantics; production use requires R04/R07 context identity and authorization binding. Kind15 remains separate and pending/unattributed.

**Proposed acceptance criteria — NOT EXECUTED by this task:**

- Exercise selector absence/null/type/Unicode/format, single-field/multi-field mismatch, exact context including NUL/non-normalized Unicode, and invalid authenticated prefix failures.
- Valid unmatched archive preserves exact authenticated data under bounded local handling with no incoming dispatch/fetch/effect; bad wire or sender pin remains refusal.

**Owners:** architect, security, qa. **Dependencies:** R02, R04, R07, Q13, Q15, Q17, R03-D01, R03-D05.

## R03-D05 — Lab context versus production identity contract

**UNSELECTED; selectedOption: null.** Clauses: C05, C06. Named gaps: G-ARCHIVE-CONTEXT. Evidence: `canonical-E02`, `archive-target`.

### Option A — Retain the lab-only profile boundary

Kind: `LAB_SCOPE_CLAUSE`. Readiness: `LAB_BOUNDARY_ONLY_NO_PRODUCTION_ADOPTION`.

**Conditional proposed wording:** NBDP/experiment, integer version 1 and context synthetic MUST remain synthetic lab-only values. They MUST NOT assert production protocol registration, organization, workflow, enrollment or business authority. Production context identity and authorization binding MUST remain deferred.

### Option B — Define production contract prerequisites

Kind: `FUTURE_CONTRACT_GATING_TEXT_ONLY`. Readiness: `BLOCKED_EXACT_GRAMMAR_AND_AUTHORITY_BINDINGS_NOT_SPECIFIED`.

**Conditional proposed wording:** Before a production context clause may be proposed for adoption, R04/R07 MUST specify the exact context issuer, namespace, scope, comparison, collision handling and authorization binding; R08 MUST specify the exact recognized profile/discriminator and bootstrap/extension policy. Context equality alone MUST NOT establish authority. No production profile is usable until the exact grammar and cross-RFC bindings receive independent architecture/security/QA review.

**Nonbinding recommendation:** Retain lab-only scope while production specification work is outstanding. B is exact prerequisite wording, not a complete selectable production wire contract.

**Current evidence and limits:**

- Lab archive and E02 support only fixed synthetic context and experimental classification. E02 is PARTIAL22 with independent result/source review; a complete independent22-check repeat is not recorded.
- Neither option allocates a production identifier or wire field, or proves collision resistance, organization/device authority, durable replay safety or parallel-device behavior.

**Before adoption:**

- Complete precise R04/R07 identity/authority objects and R08 profile contract. B cannot be adopted as a complete production wire rule with the currently missing grammar.

**Proposed acceptance criteria — NOT EXECUTED by this task:**

- Future production review must demonstrate exact comparison/scope and authenticated bindings, with cross-organization/context mismatch and collision handling controls.
- Keep lab evidence separate from future production conformance; no successful archive match or ordinary chat display may stand in for authority.

**Owners:** architect, security, qa. **Dependencies:** R02, R04, R07, R08, Q13, Q15, Q17, Q26, R03-D04, R03-D06.

## R03-D06 — Recognition, whitespace and BOM policy

**UNSELECTED; selectedOption: null.** Clauses: C06, C07. Named gaps: no new G identifier. Evidence: `canonical-E01`, `canonical-E02`, `archive-target`, `scalar-target`.

### Option A — Literal leading object marker

Kind: `LAB_POLICY_CANDIDATE`. Readiness: `RECORDED_LAB_BEHAVIOR_NOT_PRODUCTION_POLICY`.

**Conditional proposed wording:** For kind14, candidate-object recognition MUST require the literal first content character {. Leading whitespace or U+FEFF BOM, arrays and other text MUST remain non-dispatching. A recognized candidate MUST be parsed from the original unchanged content; malformed object candidates MUST refuse. Parsed objects lacking the exact selected-profile discriminator MUST remain non-dispatching; recognized envelopes with unsupported version or required feature MUST refuse. Crypto/version failures MUST NOT trigger plaintext or weaker-crypto fallback.

### Option B — Inspect JSON whitespace only

Kind: `UNIMPLEMENTED_PROFILE_ALTERNATIVE`. Readiness: `NEW_RECOGNITION_POLICY_REQUIRES_INDEPENDENT_EVIDENCE`.

**Conditional proposed wording:** For kind14, recognition MUST inspect past zero or more leading characters drawn only from U+0020, U+0009, U+000A and U+000D. The first remaining character MUST determine recognition: if it is {, the content MUST be a candidate; otherwise it MUST remain non-dispatching. A candidate MUST begin with { there and MUST be parsed from the original unchanged content. U+FEFF BOM MUST NOT be skipped and MUST remain non-dispatching. Arrays and other text MUST remain non-dispatching. Malformed object candidates MUST refuse; exact profile discrimination, version/required-feature refusal and no-downgrade rules MUST be the same as option A. Trimming, general-whitespace skipping, normalization and hash-domain rewriting are forbidden.

**Nonbinding recommendation:** A is the reproducible lab reference. Production selection remains open with R08; no default production choice is made.

**Current evidence and limits:**

- Existing lab behavior uses exact protocol NBDP/experiment, integer1 and empty required list, with an exact schema. This worksheet allocates no production discriminator or extension.
- RFC8259 defines precisely four JSON whitespace characters. BOM is separate; parsers may ignore it but this proposal explicitly does not recognize it. Matching a parsed discriminator is distinct from malformed-key diagnostic ordering, which remains an open lab parity issue.

**Before adoption:**

- R08 must select exact recognition/discriminator/schema/extension policy; ensure no effect or automatic reply from non-dispatching content. Preserve all existing S0-S4 checks before S5.

**Proposed acceptance criteria — NOT EXECUTED by this task:**

- Future controls distinguish literal object, four individual/combined JSON whitespace prefixes, BOM, whitespace+BOM, arrays, plain text, foreign discriminator, malformed candidate, unsupported version and required feature. If A is selected, whitespace-prefixed objects MUST remain non-dispatching; if B is selected, a literal object after zero or more of the four allowed whitespace characters MUST be recognized consistently as a candidate. Both exclude BOM and nonobjects from recognition.
- Compare exact original authenticated content/hash and non-dispatch/fetch/effect traces; no stable public diagnostic codes are allocated here.

**Owners:** architect, security, qa. **Dependencies:** R08, Q07, Q11, Q12, Q26, R03-D05, R03-D07.

## R03-D07 — Decoded Unicode scalar contract

**UNSELECTED; selectedOption: null.** Clauses: C02, C07. Named gaps: no new G identifier. Evidence: `scalar-target`, `scalar-C04-regression`.

### Option A — Reject surviving unpaired surrogates

Kind: `CANDIDATE_CLAUSE`. Readiness: `SCOPED_IMPLEMENTATION_EVIDENCE_NOT_ADOPTED`.

**Conditional proposed wording:** At each existing JSON parse boundary S1, S2, S3 and recognized S5, decoded strings and object keys MUST contain only Unicode scalar values; surviving unpaired UTF-16 surrogates MUST refuse before shape/schema checks at that boundary. Existing scanner/token/depth checks and authentication precedence MUST be preserved. Valid surrogate pairs/non-BMP scalars, NUL, NFC/NFD distinctions and exact content/tag/hash values MUST remain unchanged. This rule MUST NOT introduce JSON parsing of non-candidate chat or kind15 URL content.

### Option B — Defer pending reversible string model

Kind: `DEFERRED_RESEARCH_CONTRACT`. Readiness: `BLOCKED_NO_COMPLETE_IMPLEMENTABLE_ALTERNATIVE_SPECIFIED`.

**Conditional proposed wording:** If grammar-permitted unpaired-surrogate escapes are to be accepted, adoption MUST remain deferred until an exact reversible cross-language string, serialization and hashing representation is specified and independently implemented/tested. Replacement with U+FFFD, normalization or silent re-encoding MUST NOT substitute for that contract. Existing Rust String/Value cannot represent these lone values.

**Nonbinding recommendation:** Prefer A for exact decoded-scalar clause review of the latest tested selection. B is deferred research, not an equivalent ready implementation.

**Current evidence and limits:**

- Latest scalar-target is PASS32/64 and unchanged C04 regression PASS44/88, each with actual independent QA repeat and security review. No latest-source full67/48/140 repeat is recorded.
- Historical JS11 differences versus Rust0/parity11 include two accepted inputs and nine later-refusal diagnostics, with no trace difference or assigned severity. Original negatives remain. Scalar-only acceptance restricts JSON grammar; it does not make all lone-surrogate escapes universally invalid JSON. Literal U+FFFD is valid and does not certify source bytes.

**Before adoption:**

- Review exact decoded-boundary restriction separately from raw byte acquisition, scanner precedence, malformed-key diagnostics and production schemas.

**Proposed acceptance criteria — NOT EXECUTED by this task:**

- Future clause acceptance must map surviving lone high/low surrogates in keys/values across the four existing boundaries and valid escaped/literal pairs, NUL and normalization distinctions to exact recorded/future cases.
- Keep hash/content equality and no-effect ordering evidence; do not describe string-only coverage as invalid-UTF8 byte coverage.

**Owners:** architect, security, qa. **Dependencies:** Q04, Q07, Q10, E04, R03-D06, R03-D08.

## R03-D08 — Raw UTF8 acquisition ownership

**UNSELECTED; selectedOption: null.** Clauses: C02, C07. Named gaps: no new G identifier. Evidence: source-only; no runtime evidence claimed.

### Option A — Strict byte decoder in validation pipeline

Kind: `UNIMPLEMENTED_BOUNDARY_ALTERNATIVE`. Readiness: `NOT_EXECUTED_EXACT_BYTE_API_AND_ORDERING_REQUIRED`.

**Conditional proposed wording:** The byte-acquisition/validation pipeline MUST reject invalid UTF8 without replacement before interpreting protocol JSON. At decrypted boundaries, the enclosing signature and NIP44 authentication MUST complete before strict decoding and JSON interpretation of the resulting plaintext. Logical S0 local-input validation MUST precede protocol JSON processing/decryption. The reviewed API MUST identify the exact byte owner, decoder and failure boundary; no replacement-decoded string may certify original-byte validity.

### Option B — Strict acquisition adapter before string core

Kind: `UNIMPLEMENTED_BOUNDARY_ALTERNATIVE`. Readiness: `NOT_EXECUTED_EXACT_ADAPTER_CONTRACT_AND_ORDERING_REQUIRED`.

**Conditional proposed wording:** A separately reviewed strict byte-acquisition adapter MAY deliver Unicode-scalar-valid strings to a validation core, provided the complete pipeline enforces the same invalid-byte rejection, no-replacement and enclosing-authentication order as option A. Caller booleans or attestations MUST NOT substitute for byte-boundary evidence. A string-only core may claim only its declared string subset; full byte-profile conformance MUST include the adapter and source-bound invalid-byte evidence. External framing acquisition does not authorize protocol JSON interpretation before logical S0.

**Nonbinding recommendation:** Do not select a boundary owner until the exact API and authentication/decoder ordering are specified. A/B divide responsibility; neither waives strictness.

**Current evidence and limits:**

- No raw-invalidUTF8 experiment was executed for this worksheet or established by the scalar32/64 suite. Re-encoding an already replacement-decoded string cannot recover original byte validity.
- RFC3629 excludes surrogate encodings; JSON ASCII escape syntax is a different layer. No new crypto primitive, public error code or native-frame acquisition oracle is allocated. Existing limits do not prove complete frame, CPU, allocation or queue safety.

**Before adoption:**

- Specify exact byte-bearing entrypoints and plaintext ownership, strict decoder behavior, authenticated-decryption/signature ordering, framing/resource limits and independent review. Then scope any implementation and runtime evidence separately.

**Proposed acceptance criteria — NOT EXECUTED by this task:**

- Proposed future vectors distinguish overlong, truncated, invalid continuation and UTF8-surrogate byte encodings from valid U+FFFD bytes, valid non-BMP UTF8 and literal ASCII surrogate escapes.
- Independent source-bound results must show invalid bytes refuse without replacement or effects, authenticated envelopes are checked before decrypted plaintext interpretation, and S0 is not bypassed by protocol parsing. These vectors are NOT EXECUTED.

**Owners:** architect, security, qa. **Dependencies:** Q04, Q07, Q10, E04, R03-D07.

## Unchanged gates and decision procedure

- C01 final carrier selection remains conditionally Option B; no new NIP/kind.
- Whole resource/frame/CPU/allocation/queue budgets, diagnostic normalization and production schema remain open.
- C08/G-KIND15-CONTEXT stays pending metadata only; R04/R05 authenticated correlation, commitment, retrieval and privacy gates precede any context-qualified file handling.
- R04 multi-file mapping; R05 Q08/Q27 profile, durable nonce and byte-integration; R06/R07 parallel-device authority/replay/conflict and later E08/E09/E12 remain separate.
- G0/G1/G2/G3 adoption and production SDK remain ungranted. Baseline NIP44 provides no FS/PCS; parallel authorized devices remain required.

1. Review exact clause/option text against pinned evidence and cross-RFC dependencies; record independent findings.
2. Record an explicit scoped normative decision and rationale in a later decision record. This worksheet leaves every selectedOption null; review acceptance is not adoption.
3. For an unimplemented/blocked option, finish its specified contract and separately scope candidate changes and independent evidence. No automatic implementation or rerun follows.
4. Evaluate clause-specific evidence without requiring every experiment to PASS. E02 may correctly remain PARTIAL for ordinary clients outside NBDP conformance; preserve canonical E04/E06 prerequisites without a waiver.

Canonical E01 PASS140, E02 PARTIAL22, E03 PASS19, E05 PASS25; E04/E06 NOT EXECUTED. E04 requires E01+E02 PASS; E06 additionally requires E05 PASS and a reviewed attachment profile. Ordinary chat clients need not understand the NBDP business envelope; that observation can justify retaining PARTIAL without blocking appropriately scoped RFC work. It does not waive the canonical E04/E06 prerequisites. Q01/Q08/Q13/Q15/Q27 remain BLOCKER. R01–R08 remain provisional/unadopted.

Independent acceptance of this worksheet means the proposals and limits are assessable; it does not select an option, pass G1, authorize an SDK or qualify an experiment not performed. Subsequent normative decisions and any separately scoped implementation/evidence work require their own explicit records. The coordinator owns shared state and publication; reviewers do not edit files or approve their own authored security changes.
