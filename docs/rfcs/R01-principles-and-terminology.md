# R01 — Principles and terminology

Status: **PROVISIONAL DRAFT — NOT ADOPTED**, 2026-10-15. This consolidates
existing decisions and proposed boundaries; it does not approve a wire format,
authority grammar, implementation or conformance claim. [Cases](R01-cases.json)
are independent abstract NOT_EXECUTED descriptions, not signed wire vectors or
evaluated outcomes. No experiment, attachment request or protocol-vector execution
was performed for this draft.

**INHERITED** identifies approved scope or a recorded evidence fact. **PROPOSED**
identifies candidate interoperable meaning requiring independent review and later
G1 disposition. **OPEN** identifies an unresolved decision or evidence obligation.
These labels do not promote other provisional RFC clauses to approved requirements.
[ADR 0001](../../adr/0001-transport-selection.md), [PO-001–PO-006](../decisions/PRODUCT_OWNER_DECISIONS_2026-10-11.md)
and the [risk register](../research/architecture-risk-register.md) take precedence.

## P01 — Independent core and optional adapters

**INHERITED:** Option B is **Conditionally Accepted — Architecture Direction Only**:
reuse existing encrypted Nostr transport for an independently specified application
protocol. NBDP is independent of Satflux, Evolu, any accounting product, database,
document format, storage operator, signer, registry, DNS alias or government identity
infrastructure. No central coordinator or compliance service is mandatory.

**PROPOSED:** core contracts describe interoperable observable behavior and required
checks; adapters supply mechanisms and application integrations. Independent clients
may use different storage, user interfaces and format validators while meeting the
same selected-profile contract. A format-specific adapter can report only its named
validation result; it cannot make a document business-approved or legally compliant
by implication. Compliance/reporting/export requires separate explicit local authority.
Optional adapters cannot bypass required selected-profile acceptance, attachment
verification or resource/security gates. Optionality does not make required behavior
optional when an endpoint claims that profile. See [transport boundaries](../research/transport-boundaries.md).

## P02 — Authenticate a key; qualify authority separately

**INHERITED:** a cryptographic signature authenticates its actual signing key and
signed bytes; it does not establish organization membership, legal representation,
device identity, action permission or the truth of a remote assertion. A claimed
organization cannot replace the actual seal/rumor author. Portable independently
verifiable document-signature proof is deferred under PO-005.

**PROPOSED:** keep these roles distinct, even where a deployment deliberately uses
one key for several roles. Equality requires a reviewed local binding, never inference
from a label, session or ability to decrypt.

| Term | Meaning and boundary |
| --- | --- |
| Organization principal | Locally enrolled trust subject and accepted representative evidence; a key alone does not prove a legal entity |
| Device principal | Independently keyed participant with qualified scope; sharing an account secret does not identify separate devices |
| Transport author | Actual authenticated event/seal/rumor key; historical authorship is not rewritten to an organization or successor |
| User/account key | Intended key for a selected operation; distinct from the endpoint providing a signing service |
| Signer endpoint and client session | Custody/RPC and connection permissions; session approval does not confer business action authority |
| Encryption destination | Explicit recipient or archival-copy destination; plaintext access does not confer decision, delegation or administration authority |
| Attachment material | Profile-specific file key/nonce and descriptors; not a transport identity or permission to fetch |

Raw-key enrollment must remain possible without mandatory aliases or registries.
Enrollment evidence, TOFU disclosure, grant/freshness/revocation rules and recovery
remain OPEN in R02/R07; this table creates no authority object or signature format.
See [R07](R07-keys-and-authority-lifecycle.md) and [authority analysis](../research/multi-device-authority-design.md).

## P03 — Separate bytes, identities, revisions and copies

**PROPOSED:** use the following concepts without allocating wire fields or a new
serialized namespace. All identities are scoped by their reviewed protocol/peer/context
contract; identical opaque strings in unrelated scopes are not automatically conflicts.

| Term | Meaning and distinction |
| --- | --- |
| Original document bytes | Exact preserved plaintext byte sequence; visual similarity, normalized text or parsed semantic equivalence does not prove byte equality |
| Ciphertext blob | Complete stored encrypted representation under a selected attachment tuple; distinct from original bytes and from its URL |
| Commitment | An authenticated assertion about a specified byte domain/count/profile; verification requires checking the actual corresponding bytes |
| Document identity/revision | Application relationship between versions; a higher number or later timestamp does not establish authority or select a winner |
| Logical operation | Scoped application action with immutable authenticated content; separate from document identity, event/rumor ID and transport attempt |
| Copy role | Incoming delivery versus sender archive view; role or fresh wrapping does not by itself create a new logical operation |
| Locator | A retrieval location, not document identity, plaintext integrity, context proof or fetch authorization |

R04 distinguishes same-operation immutability from same-document-version original-byte
identity. A fresh encrypted representation can describe the same original revision;
different ciphertext, nonce or URL alone does not prove a different original document.
Same scoped operation ID with changed authenticated content must retain both comparands
for conflict handling. Same commitment with changed relevant metadata is not silently
equivalent: reviewed canonical semantic equivalence remains OPEN. No canonicalizer,
new digest framing, global document identifier or portable proof is selected here.
See [R04](R04-document-commitments.md).

## P04 — State who observed what

**PROPOSED:** retain subject, issuer, observer, applicable profile and provenance when
describing evidence. The following distinctions are conceptual, not a replacement for
R06 state names or a new wire taxonomy.

| Observation/assertion | Permitted inference | Inference it cannot supply |
| --- | --- | --- |
| Local queue or transport attempt; relay OK | Local record or relay acceptance under its observed policy | Remote receipt, retention, blob availability or business decision |
| Locally verified bytes | This observer checked the exact snapshot against the selected commitments/profile | Another endpoint performed those checks or accepted the business action |
| Authenticated remote assertion | A qualified key asserted the bound predicate | Truth merely because signed, or this observer's own byte verification |
| Named format-validation result | Declared validator/profile result for its bound input | Universal compliance, organization authority, acceptance, payment or legal delivery |
| Local effect record | Known outcome within its declared local transaction/effect domain | Global once-only behavior or an unknown external sink's outcome |
| Qualified business decision | An action assertion passing the separately required authority/policy checks | Every downstream effect, legal conclusion or other principal's consent |

An observer lacking a blob cannot claim local integrity verification, but absence alone
does not prove a remote integrity assertion false. Dishonest self-consistent issuers
remain possible. Delivery, integrity, format validation and business acceptance are
separate predicates; success of one does not promote the others. [R06](R06-receipts-and-delivery-state.md)
owns their proposed receipt bindings, conflict handling and effect boundaries.

## P05 — Validation and policy precede dispatch

**INHERITED:** candidate bilateral carriers remain experimental: existing encrypted
Nostr transport, kind 1059 wrapping, signed kind 13 seal and unsigned kind 14/15 rumor
conventions are candidates under PO-001, not final NBDP wire approval. This document
allocates no kind, NIP, field, grammar, identifier, cryptographic tuple or limit.

**PROPOSED:** full selected-profile validation includes the required event IDs/signatures,
author consistency, shape/recipient checks, bounded decoding/schema/version/feature
handling and qualified local role/peer/context checks before corresponding dispatch.
Cryptographic success alone cannot authorize business effects. Local policy can impose
additional restrictions but cannot waive a selected profile's mandatory checks.
Unknown required semantics do not permit parser guessing, plaintext/NIP-04 downgrade,
trial-profile decryption or silent security-feature removal.

R03 proposes a closed local incoming/archive selector and valid optional author pin.
Absent pin supplies no enrolled-peer assertion; an archive author pin identifies the
local author, not the remote recipient. Archive attribution needs the distinct local
expected remote recipient and expected context. Missing/mismatched attribution remains
unmatched. Kind 15 URL metadata alone has no authenticated business-envelope context
and cannot trigger fetch or effects. R04/R05 mapping and attachment checks still apply.
Multiple-file assembly remains unsupported/pending a reviewed mapping profile.
Optional extensions need an explicit reviewed ignore boundary; the lab closed envelope
has none by default. See [R03](R03-encrypted-envelope.md), [R05](R05-attachment-profiles.md)
and [R08](R08-private-capabilities-and-extensions.md). Laboratory names, context, tuple
and limits are not adopted production parameters.

## P06 — Preserve uncertainty and conflict

**PROPOSED:** distinguish insufficient knowledge from affirmative failure of a checked
condition, and both from incompatible qualified evidence. Missing acknowledgment does
not mean business rejection; an unsupported profile does not mean a negative business
decision. Missing bytes, dependencies, authority frontier or context cannot be filled
with invented positive facts. Retain bounded unmatched/pending input under applicable
policy without dispatch, unsolicited replies or automatic URL retrieval.

When two records conflict within the same qualified scope, preserve both and their
provenance; do not silently overwrite evidence or resolve by arrival order, timestamp,
higher revision or lexical identifier. Foreign scopes do not become current-scope
conflicts merely by sharing a label. R06/R07 define the proposed distinctions for
unknown effects, pending dependencies, decision conflict and disputed authority. R01
adds no state enum, transition, error code or assertion-emission permission.

## P07 — Parallel devices and bounded effect claims

**INHERITED:** PO-004 requires parallel authorized-device business decisions; a single
active authority is not an approved fallback. Compatible decisions can converge while
retaining authorship; opposing decisions on the same action require explicit conflict
handling. CRDT/set convergence does not supply authority or reverse executed effects.

**PROPOSED:** claim deterministic reconciliation only for the same relevant validated
records and policy. Known revocation cannot be bypassed by an old claimed timestamp;
a partition may hide newer revocation or decisions. Authority freshness and permitted
provisional offline actions need explicit review. Historical readability is not current
effect permission. Duplicate copies/retries must not blindly repeat effects; stable
operation comparisons, durable local intent/outcome and a declared effect domain are
needed. Crash after an external effect before acknowledgment can leave an unknown
outcome requiring reconciliation. Disconnected non-idempotent sinks cannot acquire
global exactly-once behavior merely by later merging records. No mandatory coordinator,
grant schema, total-order service or compensation authority is introduced.

## P08 — Security and metadata claims have an observer

**INHERITED:** NIP-44 baseline provides neither forward secrecy nor post-compromise
security. Relevant long-term-key compromise may expose captured history and file keys;
rotation or deletion does not retroactively protect it. Copies/backups and trusted
signers/endpoints enlarge exposure. E16 is a conditional, separately scoped stronger-
profile investigation; a capability flag or a newer version does not supply FS/PCS.

**PROPOSED:** business metadata, original digests, filenames/media and file secrets stay
inside qualified private application context. Public ciphertext hashes/size and actual
operator observations are separate exposures. A relay/TLS-terminating operator can
observe outer routing/recipient metadata, timing/size and applicable AUTH identity;
a blob operator observes requests, ciphertext metadata and applicable storage auth.
A passive TLS observer has a different view; do not imply it can read all those fields.
Encryption does not promise endpoint anonymity, dishonest-issuer truth, safe compromised
devices or absence of logs. Network authorization, disclosure and signer trust remain
separate from cryptographic validity. Complete threat-model/metadata review remains
OPEN in Q01/Q16/Q18/Q21 and the relevant later evidence.

## P09 — Availability is conditional

**INHERITED:** PO-003 sets H=7 days offline and test relay/blob R=10 days retention as
experimental objectives with surviving-copy, backdating and clock assumptions. They
are not public-network guarantees, capability lifetimes, authority freshness windows
or an SLA. Relay acceptance proves neither retention nor recoverable completeness.
All-copy loss must remain unavailable/incomplete rather than invented delivery success.
Real-duration evidence must be distinguished from accelerated simulation. E01–E06 do
not establish the seven-day objective; Q13 stays BLOCKER and later E07/E09/E10/E11
remain relevant. Concrete retry/skew/grace/reconciliation policy is not selected here.

## P10 — Evidence, dependencies and exit gates

**INHERITED OBSERVED:** canonical records remain E01 **PASS 140**, E02 **PARTIAL 22**,
E03 **PASS 19**, E05 **PASS 25**; E04 and E06 **NOT_EXECUTED**. See the
[validation summary](../research/experimental-validation-summary.md) and
[experiment plan](../research/required-experiments.md). Independent NBDP interoperability
is the substantive application-semantics target. An ordinary chat client is not
automatically NBDP-compatible: safe display without interpreting business envelopes
need not block the project. Missing ordinary-client control evidence still leaves E02
PARTIAL; its recorded mandatory criteria and downstream dependencies are not waived.
E04 requires E01+E02 PASS. E06 additionally requires E05 PASS and a reviewed attachment
profile. A scoped PARTIAL can be an honest final result without halting unrelated work.

Historical full signed-wire recipient parity **FAIL 4** remains separate evidence;
the correction is only in a reviewed experimental variant. Targeted local corrected
assertions and the variant's frozen E01 reference matrix **PASS 140/140** do not replace
the original adapter, erase FAIL 4 or rerun canonical E02/E04/E06. See
[signed-wire review](../../experiments/remediations/r03-recipient-wire/REVIEW.md) and
[reference-matrix review](../../experiments/remediations/r03-e01-reference/REVIEW.md).
Abstract case descriptions and independent document review are not runtime conformance.

| Gate | Retained meaning; this draft cannot claim completion |
| --- | --- |
| G0 | Architecture/security/product scope: PO and Security review of threat model, objectives, authority scope and risk acceptance |
| G1 | Normative candidate contract: exact bytes, checks, failure/state/authority semantics and vectors specified and independently reviewed |
| G2 | Isolated runtime/conformance evidence: independent implementations and relay/host policies meet required evidence; privacy/failure results disclosed |
| G3 | Separate PO SDK implementation authorization after relevant G0/G1/G2 criteria; not granted |

| Area | R01 boundary and dependent work |
| --- | --- |
| R02 — identity/discovery | P01/P02/P09; Q02/Q03/Q17: enrollment, inbox freshness/failure and device/delivery mapping; E03 is scoped evidence, not a complete identity contract |
| R03 — encrypted envelope | P03/P05/P06; Q04/Q06/Q07/Q10/Q24/Q26; E01/E02/E04 and broader independent acceptance evidence |
| R04 — commitments | P03/P04/P06; Q09/Q12/Q15; later E06/E07/E09; exact scope, immutable comparisons and multi-file mapping remain review obligations |
| R05 — attachments | P01/P05/P08; Q08/Q19/Q20/Q21/Q27; E05 plus later E06/E07/E15; no selected production tuple or host-compatibility claim |
| R06 — assertions/effects | P04/P06/P07; Q11/Q12/Q15; later E08/E09/E12; assertion honesty, convergence and effect-domain limits remain explicit |
| R07 — keys/authority | P02/P07/P08; Q02/Q15/Q16/Q17/Q26; later E12/E13/E14 and freshness/compromise review |
| R08 — private capabilities | P01/P05/P08; Q07/Q21–Q26; later E02/E04/E14/E15; negotiation does not allocate a kind or grant authority |

**OPEN:** Q01/Q08/Q13/Q15/Q27 remain BLOCKER. R01 does not close them or change any
canonical Q/E classification. Residual decisions include threat-model/sensitivity
policy; exact carrier/validation/resource contract; enrollment and authority freshness,
revocation/forks/recovery; attachment bytes/selection and producer compatibility;
document/multi-file mapping; receipt bindings and effect recovery; offline availability;
private version/feature negotiation. Portable proof remains deferred. R03–R08 remain
provisional even where independently reviewed. R01 requires independent QA/security
review and PO disposition for its candidate boundary; it grants no further experiment,
SDK, production deployment, wire approval or standards-publication authority.
