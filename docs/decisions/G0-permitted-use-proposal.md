# G0 permitted-use target: Product Owner input proposal

> **Status notice, 2026-12-09 (coordinator).** This proposal is historical decision input. A later decision, the [target record](G0-invoices-credit-notes-target.md), selects assessment target B for invoices and credit notes. The proposal's text and its synthetic-research boundary are preserved: the selection approves no real-data use and no suitability claim. The text below is unchanged; deleting this paragraph and the blank line after it restores the reviewed file (SHA-256 `8b18f78e421e2a1d2cf24d11e157cf548e19b9c94245583ebb0ea10cdceae2b9`).

Date: 2026-10-17. **DRAFT FUTURE DECISION INPUT — NO OPTION SELECTED.** This is a concrete package for independent security/QA review before a later owner question, not an approval request now.
It selects no production use, sensitivity allowlist, security claim, architecture gate, SDK, deployment or real-data experiment. The project is not blocked by preparing this input.
The present actual boundary remains synthetic research only. Keep that boundary until the owner supplies a concrete intended target and the applicable technical gates pass.

## Existing decisions are inputs, not questions to reopen

[PO-002](PRODUCT_OWNER_DECISIONS_2026-10-11.md#po-002) already accepts the NIP44 baseline without mandatory FS/PCS and the relevant historical-ciphertext exposure risk. Rotation/deletion does not repair captured history.
PO-003 already sets H=7 days offline and R=10 days test retention; these are experimental objectives, not a public-network SLA. PO-004 already requires parallel authorized-device decisions.
This proposal asks for intended classes and consequences against those decisions; it does not ask the owner to approve those same tradeoffs again.
[Q01](../research/architecture-risk-register.md#q01), [transport threats](../research/transport-boundaries.md#preliminary-threat-model) and [R01 P08](../rfcs/R01-principles-and-terminology.md#p08--security-and-metadata-claims-have-an-observer) retain the evidence and disclosure boundaries.
Actual mailbox audit `SECURITY-R03-FUTURE-G0-PRODUCT-BOUNDARY-AUDIT-20261017`, session `/root/s0_reference_runtime_security`, informed this scope; it is not a professional audit or review acceptance of this new file. Coordinator archival is pending.

## Owner requirements versus known conditions and technical work

All owner-specific entries below are NOT SPECIFIED in this proposal. Examples help define a future target; they are not permitted-data declarations.

| Subject/assets | Owner supplies for the selected future target | Known condition / technical responsibility |
| --- | --- | --- |
| Plaintext documents and attachment keys | Exact allowed/excluded document classes and fields; purpose; harm if content/file keys later become accessible | Accepted no-FS/PCS baseline remains; safe bytes and file profiles still need evidence. A class label is not a sensitivity assessment. |
| Private business metadata | Which relationship, transaction, value, timing or organizational information could cause harm if inferred | Operators can correlate activity without learning plaintext; define private/public fields and test actual observer views. |
| Endpoint keys and signer sessions | Intended custody environment; which local/remote signer operators are trusted with which plaintext/key operations | Review component access, permissions, returned bytes and session revocation; no mandatory signer or vendor is selected. |
| Recipient copies and archives | Intended recipients, allowed onward disclosure, archive/back-up exposure and consequences of recipient misuse | Recipients can retain/share plaintext and keys. Encryption cannot enforce honesty, deletion or downstream secrecy. |
| Operation/receipt state and effects | Intended business actions and consequences of unavailable, contradictory or unauthorized decisions | R06/R07 must specify authority, replay, conflict/recovery and local effect boundaries; authentication is not business authority. |
| Trusted contacts and rotation state | Organizational responsibility for enrolling peers and recovering trust after compromise/loss | Exact pin/transition/fork/recovery contracts remain technical work; a valid key/alias does not establish a company or legal role. |
| Durable audit/history and availability | Which workflows are in scope and consequences of incomplete history or unavailable copies | Keep PO-003 objectives; operations must design/test retention, skew, recovery and loss states. No new duration is proposed here. |

For an owner-named class, record allowed fields, excluded fields, intended recipient/operator roles, intended workflow, disclosure consequence and required protection. Leave unknowns explicit rather than writing “ordinary = safe”.
Classification examples only: purchase orders may expose negotiated prices; invoices may contain personal or bank details; delivery notes may expose counterparties, addresses and schedules. No example is automatically allowed.

## All ten existing adversaries remain relevant

These are T01–T10 from the existing threat register, not newly allocated risks or proof of implemented mitigations.

| Adversary | Concrete suitability consequence / controls still requiring review or evidence |
| --- | --- |
| T01 Malicious public relay | Recipient/activity metadata and withheld/deleted history; validation cannot prove completeness or retention. |
| T02 Colluding relay operators | Combined IP, AUTH, timing and size reveal relationship/activity correlations; no traffic-unlinkability claim. |
| T03 Malicious blob host | Reader/uploader activity, missing or transformed bytes, unsafe redirects; exact file/auth/fetch/replica controls remain. |
| T04 Passive network observer | Authenticated TLS still exposes connection endpoints and traffic timing/sizes; it does not expose all application fields by default. |
| T05 Impersonating counterparty | Signed deceptive documents/lookalike aliases; peer enrollment and action authority must be qualified separately. |
| T06 Compromised long-term key holder | Relevant captured history/file keys and forged future assertions; accepted baseline limitation, with recovery/authority controls still open. |
| T07 Compromised client device | Accessible plaintext, secrets, archives and altered UI/state; FS does not protect plaintext already accessible on that endpoint. |
| T08 Malicious authorized participant | Legitimate onward disclosure or false assertions; signatures authenticate an issuer, not truth or honest business behavior. |
| T09 Replay attacker | Duplicate operations/stale state may repeat effects without durable replay/effect controls; decoder success supplies none. |
| T10 Discovery manipulator | Rollback/misleading aliases/dangerous destinations; pin, freshness, bounded discovery and network authorization remain. |

An authorized signer performing plaintext operations can see those inputs/outputs; a compromised signer can expose accessible secrets/history. State the actual custody arrangement rather than assuming every signer is private.
A relay or TLS-terminating operator sees outer recipient/routing fields, actual arrival timing/size and applicable AUTH identity; a blob operator sees requests, ciphertext metadata and applicable storage authorization.
A passive observer of uncompromised authenticated TLS sees endpoints, timing/traffic sizes and potentially visible DNS, not automatically p-tags, JSON, AUTH keys or file paths. Public wraps and profiles are separate sources of correlation.
Do not promise recipient anonymity, hidden trading relationships, traffic-analysis resistance, recipient honesty or prevention of onward disclosure. Stronger encryption alone does not supply those properties.

## Three mutually exclusive target options — all UNSELECTED

| Option | Exact target for subsequent suitability work | Required owner input / exclusions |
| --- | --- | --- |
| A — Synthetic research only | Continue synthetic protocol/design/evidence work; make no permitted-real-data or production-suitability claim. **Recommended current boundary.** | No real-data allowlist is created. R04/R07 and other bounded synthetic technical work can continue. |
| B — Owner-named baseline-use allowlist | Assess a specific future allowlist of business document/data classes under the already accepted baseline limitations; do not authorize real-data use now. | Owner names classes/fields, workflow, disclosure harms and endpoint/signer/recipient trust. Include explicit exclusions. Baseline target requires compatibility with later content/file-key disclosure and operator-visible counterparty activity; no protected-history or hidden-relationship promise. |
| C — Baseline insufficient for intended classes | Treat stronger owner-stated protection requirements as a future separately reviewed profile target; do not widen the current baseline claim. | Owner names classes and exact missing properties/harms. No stronger algorithm/profile is selected. FS would not fix compromised endpoints, dishonest recipients, all metadata or availability. No E16 execution permission follows. |

For B, propose excluding credentials, secret/private signing or encryption keys and recovery seeds as transported business content, and any use requiring confidentiality of captured history or hidden trading relationships from this baseline target.
This content exclusion does not mean experimental implementations lack protocol keys/file keys; those remain protected implementation assets. Owner exclusions may be broader; do not infer an exhaustive allowlist from this proposal.
If any intended class requires a property excluded by B, classify that target under C rather than silently expanding B. If the owner has not named real target classes, retain A without inventing a choice on their behalf.
Selecting a target does not demonstrate its technical suitability, accept unreviewed controls or close a blocker. Mixed classes must be explicitly separated into allowed/excluded entries; no blanket “all invoices” approval is inferred.

## Missing controls and claim dependencies

| Question | Known decision/boundary | Remaining controls/evidence; no closure claimed |
| --- | --- | --- |
| Q01 BLOCKER | No mandatory baseline FS/PCS already accepted | Concrete permitted-use/sensitivity target, endpoint/observer threat mapping and independent security suitability review. |
| Q13 BLOCKER | H=7/R=10 experimental objective already chosen | Retention/eviction/skew/recovery contracts, surviving-copy and separately identified real-duration evidence; no global delivery guarantee. |
| Q15 BLOCKER | Parallel authorized devices required | Reviewed per-device grants/revocations, offline freshness, causal conflicts and replay/effect-domain evidence; no single-writer fallback. |
| Q16 EXPERIMENT_REQUIRED | Signer plaintext/custody trust must be explicit | Supported signer/session conformance, denial/revocation/substitution/timeout evidence; no automatic supported-signer claim. |
| Q17 RFC_REQUIRED | Rotation cannot restore historical secrecy | Exact ordinary transition versus compromised/lost-key recovery, conflict/rollback and archive-key policy; later applicable evidence. |
| Q18 EXPERIMENT_REQUIRED | AUTH identifies activity to operators | Reviewed inbox/access/retry/consent policy and query/reconnect/AUTH-denial/privacy evidence; access control is not operator anonymity. |
| Q21 RFC_REQUIRED | Content confidentiality differs from metadata privacy | Explicit public/private metadata inventory, host/network/adapter disclosure and unauthorized-egress evidence; no hidden-business-relationship claim. |

Q08/Q27 and all other unresolved questions retain their existing classifications. This package resolves none of Q01/Q08/Q13/Q15/Q27 by itself.
Technical editors can specify production API/namespace candidates, byte ownership and R04/R07 contracts under review; missing grammar does not itself require a new owner preference or stop unrelated synthetic work.
Actual business/data protection objectives cannot be inferred from decoder behavior, cryptographic validity, a transport namespace or a successful archive match.

## Evidence snapshot and required later addendum

This is a deliberately incomplete decision-input snapshot. The coordinator must add exact final reports/source pins before presenting a reviewed owner package; do not promote planned outcomes.

| Evidence type | Current bounded record / explicit limit |
| --- | --- |
| Recorded architecture/product decisions | PO-002/003/004 above; scope/risk objectives, not production certification or passed blockers. |
| SOURCE | Existing ten-adversary/observer model, R01 P08 and actual mailbox scope audit; architectural conditions, not new runtime tests or acceptance of this file. |
| Actual bounded checkpoint supplied by coordinator | D03 target19 accepted; exact final report/source pins belong in the later addendum. D03 scalar regression remains PENDING at this snapshot. |
| NOT_EXECUTED at this snapshot | D08 byte-boundary runtime; no raw-byte PASS or permitted-use evidence is asserted. |
| Existing canonical results | E01 PASS140, E02 PARTIAL22, E03 PASS19, E05 PASS25; E04/E06 NOT_EXECUTED. E02 result/source review is not a recorded complete independent22 repeat. |

D03/D08 synthetic validation can strengthen narrow parser contracts; neither demonstrates safe storage, actual endpoint custody, permitted sensitivity, authority, privacy, seven-day recovery or suitability of owner data classes.
E04 requires E01+E02 PASS; E06 also E05 PASS and a reviewed attachment profile. This proposal changes no dependency, whole-G0/G1/G2/G3 gate, SDK authorization or production boundary.

## One suggested future owner question — not issued by this document

„Aký cieľ má mať ďalšie posúdenie vhodnosti G0: A — pokračovať iba v syntetickom výskume, B — posúdiť konkrétne tebou pomenované triedy obchodných dokumentov v rámci už schválených obmedzení základného profilu, alebo C — posúdiť požiadavky, pre ktoré základný profil nestačí; pri B alebo C uveď povolené a vylúčené údaje a použitia, konkrétny dopad ich neskoršieho sprístupnenia, komu dôveruješ pri zariadeniach, podpisovaní a prijatí dát a ktoré informácie o obchodných vzťahoch musia zostať skryté?“

This single question selects the next suitability target, not permission to process real data, deploy, implement an SDK, run E16 or waive technical evidence. It reuses already approved baseline/offline/parallel decisions.
Before asking it, complete the factual evidence addendum and obtain independent security/QA review of this concrete package. Do not claim their acceptance before it exists.
The owner input is needed for the NEXT selected permitted-use claim because only the owner can supply intended classes and business consequences. It is not a prerequisite for all further protocol work.
Keep A as the current actual boundary while that target is unspecified; continue authorized disjoint R04/R07 synthetic technical work. Do not automatically choose B, mark G0 passed, declare the whole project blocked or send an approval request from this file.
