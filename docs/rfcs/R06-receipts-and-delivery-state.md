# R06 — Receipts, delivery observations and durable outcomes

Status: **PROVISIONAL DRAFT — NOT ADOPTED**, 2026-10-15. Q11/Q12/Q15;
later E08/E09/E12. Uppercase requirements below are proposals. They allocate no wire
fields, state/error enums, new kind/NIP, signature format, SDK or runtime permission.
This is a terminology/behavior candidate with [abstract NOT_EXECUTED cases](R06-cases.json).

[ADR 0001](../../adr/0001-transport-selection.md), [PO decisions](../decisions/PRODUCT_OWNER_DECISIONS_2026-10-11.md),
[risk register](../research/architecture-risk-register.md) and the existing
[parallel-authority candidate](../research/multi-device-authority-design.md) govern scope.
Option B remains conditionally accepted. Q01/Q08/Q13/Q15/Q27 remain BLOCKER.
E01 PASS140, E02 PARTIAL22, E03 PASS19, E05 PASS25; E04/E06 NOT EXECUTED.
No receipt, replay, concurrency, crypto or network experiment is executed by this work.

## T01 — Separate observation, assertion and decision

Maintain provenance rather than a single increasing delivery-status number:

| Evidence | Narrow meaning | Does not establish |
| --- | --- | --- |
| Local durable queue record | This client retained an intended operation under its stated durability policy | Network transmission or remote receipt |
| Publication attempt / relay OK | Local attempt or that relay's response for a particular wrap | Recipient persistence, retention, download or business outcome |
| Remote durable-receive assertion | An authenticated qualified issuer claims the bound envelope was durably recorded | File availability, original-byte integrity or truth of a dishonest issuer |
| Remote downloaded assertion | Issuer claims complete bound ciphertext was acquired | AEAD/original verification or current availability |
| Remote integrity assertion | Issuer claims the applicable exact-byte/profile/mapping checks passed | Local verification by the observer, format validity or business consent |
| Remote format assertion | Issuer claims named format/profile/validator checks passed for exact original bytes | Correct business facts, legal validity or authority for a decision |
| Business decision | Qualified issuer asserts a particular outcome for one authorized action | Payment, debt admission, all downstream actions or statutory delivery |
| Failed attempt / exhausted retries | A specified attempt failed or this client stopped attempting it | Remote business rejection; a missing response can leave outcome unknown |

**PROPOSED:** keep local observations separate from remote authenticated assertions,
including issuer, subject, attempt/snapshot and applicable policy. Authenticating a
self-consistent remote claim does not prove remote execution or honesty. Do not relabel
an admitted remote integrity claim as locally verified bytes. Baseline receipts are not
portable document signatures or legal proof; PO-005's portable-proof deferral remains.

No implication chain from relay OK to business acceptance is permitted. Technical
success and failure observations for different attempts can coexist. Old download or
integrity evidence does not promise present retention; later unavailability does not
erase what an earlier, identified snapshot was claimed to establish.

## T02 — Bind the original subject and the actual receipt issuer

**PROPOSED:** before applying a receipt, complete R03 validation/local-role/context
checks and bind an unambiguous original subject: original sender and intended recipient,
profile/version/context, logical operation ID, document ID/revision/exact original
commitment and count, plus the processing action. Include representation/member/profile
and attempt/snapshot qualifications whenever the asserted stage depends on them.
These are conceptual comparison components, not a composite serialization or new hash.
R04's immutable declaration and document-version rules remain in force.

The receipt's routing pair differs from its subject: for original A→B, a direct reply
B→A still refers to **original A→B**. Do not reverse the subject, use the outer routing
recipient, or match a bare ID/digest without its namespace. Compare every binding with
the retained original declaration and local expectations before changing matching state.
Mismatch is unmatched/invalid evidence for that subject, not proof of business rejection.

Qualify the actual authenticated issuer separately from any claimed company/device.
For a direct bilateral identity profile the expected counterparty key must match;
independent device keys need an explicitly reviewed R07 grant/enrollment/delivery
mapping. A declared company name, transport key equality, archive copy, successful
decryption or possession of a cached grant does not establish business authority.
Exact R07 authority objects, signing bytes, freshness and per-action permissions remain
OPEN. Missing or unsupported authority dependencies prevent decision/effect admission.

Require a stable receipt/assertion identity within its reviewed issuer/subject namespace
and preserve its complete immutable claim. Exact duplicates add no second assertion or
effect. Same identity with different claim/bindings is a retained conflict, never an
overwrite. Missing original declarations produce bounded pending/orphan evidence;
they MUST NOT create a document, trigger fetch, infer context or execute an action.
R03 archive copies may supply evidence, never a second incoming business effect.

## T03 — Prerequisites belong to the claimed stage and viewpoint

**PROPOSED emitter contract:** assert durable receive only after the named local
durable record succeeds. Assert downloaded only after complete bounded acquisition of
the bound blob. Assert integrity only after all applicable R04/R05 mapping, actual
encrypted count/x, selected AEAD, original count/ox and same-snapshot checks succeed.
Unknown, missing, failed or unsupported checks cannot become a positive integrity claim.
Multi-file whole-document integrity remains pending without R04's mapping contract.

Format success additionally requires exact checked original bytes and a named
format/profile, validator version and material options. Unsupported validation is
reported as unsupported/unknown, not passed. Bounds, error details and redaction must
avoid executing embedded media or leaking private metadata. No validator is selected here.

**PROPOSED observer contract:** an admitted remote receipt remains the issuer's claim.
Check its declared bindings, prerequisites and authority; retain evidence/provenance and
mark contradictions. A self-consistent dishonest claim may be indistinguishable from an
honest one to the observer. The observer's own missing blob does not refute a qualified
remote claim; it prevents the observer's own integrity verification. Never claim that
transport authentication proves the emitter followed this prerequisite contract.

Business accept/reject are outcomes of the **same action scope**, not separate action
keys. They need explicit reviewed action/authority/precondition policy. A permitted
business refusal need not assert that format validation passed. Conversely format
success grants no decision authority. Action-specific prerequisites and effects remain
OPEN; this draft cannot generate an unconditional business acceptance or accounting hook.

## T04 — Merge facts, retain conflicts and preserve parallel authority

**PROPOSED:** merge qualified immutable technical assertions by keyed set union, retaining
issuer and subject/snapshot/attempt provenance. Reordering the same admissible set under
the same policy should not change the derived result. This requires eventually obtaining
the same retained inputs; relay completion/checkpoints do not prove global completeness.
Contradictory claims about the same predicate and scope remain disputed evidence, not
silently selected by arrival time. Assertions for different attempts need not contradict.

Multiple authorized devices may decide concurrently. Compatible parallel decisions
retain all authors/identities and may derive one compatible semantic outcome; this is
not a count of external effects. Opposing maximal accept/reject heads for the same
subject/action produce CONFLICT and suspend automatic irreversible effects. Do not use
created_at, arrival order, lexical ID, highest revision or a presumed single active device
to choose a winner. Missing causal parents/authority records remain pending.

Supersession/resolution needs a reviewed authorized rule referencing the known relevant
heads. A newly learned incompatible head or concurrent resolution keeps/reopens conflict.
Later authority-fork/revocation evidence requires explicit recomputation/dispute handling;
preserve prior assertions and any already-executed-effect history. Convergence cannot
undo an import/payment. Exact causal grammar, bounded closure/cycle checks, resolver
permissions and compensation remain R07/Q15 dependencies, not an implemented merge.

Known revocation cannot be bypassed with a backdated decision or an older grant. Hidden
revocation under a partition cannot be universally detected. Uncertain required freshness
allows retained provisional records under reviewed policy, not newly authorized
irreversible effects. No stale-authority window is chosen here. This preserves parallel
decision writers without introducing a mandatory central coordinator.

## T05 — No receipt loops; attempts and unknown outcomes

**PROPOSED:** receipts MUST NOT automatically solicit or generate receipts for receipts.
Do not turn receipt rejection/unsupported input into an error→receipt response loop.
Validate and bound input before dispatch. Original-operation receipt emission uses an
explicit local policy, stable assertion identity and durable outbox; ordinary chat or
invalid/unmatched metadata cannot trigger business processing or arbitrary replies.

Duplicate original delivery may permit a bounded retransmission of the exact saved
receipt under reviewed policy, without a new effect, new decision or unbounded response
chain. Receipt transport attempts remain distinct from the logical assertion. Retries,
backoff, cumulative limits and privacy disclosures need an explicit finite policy.

Classify a failure by attempt/stage, subject and retry scope. A missing receipt, timeout
or exhausted retry budget leaves the remote outcome UNKNOWN unless another qualified
observation establishes it. Do not manufacture a business rejection. Re-querying or
retrying transmission does not authorize a fresh external effect. Locally retained
error reasons should be bounded/redacted; this draft fixes no wire error enum.

## T06 — Durable replay and uncertain effects

**PROPOSED:** compare the R04 scoped logical operation/immutable declaration, not a wrap
ID, as the basis for duplicate processing. Fresh wraps and sender archives do not create
new work. Preserve durable receive/comparison records, effect intent/outcome and receipt
outbox. For each effect declare the actual coordinated consumer/sink domain and stable
operation/action idempotency scope. No new composite-key bytes/hash are specified here.

Where one local transaction can commit a local effect and its records/outbox, require
that atomic relationship or an equivalently reviewed recovery contract. An external sink
is a separate failure boundary: a local intent/log entry is not atomic with remote import
or payment. After crash-after-effect/before-outcome, reconcile by the same stable sink
key against authoritative outcome evidence. If the result cannot be established, retain
UNKNOWN_EFFECT and hold blind retries/contradictory effects; never assume failure from
a missing ACK. Do not emit a completed-effect assertion before durable outcome evidence.

Two disconnected databases/non-idempotent sinks are not a shared idempotency domain.
Parallel decision convergence cannot promise one global effect. A later conflict cannot
roll back an already executed effect automatically; compensation requires separately
authorized business policy. No mandatory global coordinator or exactly-once network
delivery is promised. Required crash/retry behavior is unimplemented, not proven by the
volatile lab correlator or nonce planner.

## T07 — Expiry, restore and retained uncertainty

**PROPOSED:** explicitly review operation validity, clock/skew assumptions, comparison/
effect/receipt record horizons and reconciliation frontiers together. A new wrapper,
timestamp or retry must not renew an original operation's authority or validity.
Expired previously unknown operations do not create fresh effects. Known duplicate
evidence remains evidence of the original result; handling or re-sending saved assertions
still needs current local policy and grants no new effect authority.

Stale restores, missing/pruned replay records or unknown sink outcomes suspend affected
effects until reconciliation. Absence from an old backup is not proof of a new operation.
Retained read-only evidence may still be inspected. Tombstone expiry must not silently
permit an otherwise replayable old effect. If relevant history/clock validity cannot be
established, retain explicit uncertainty rather than treating it as a safe first arrival.

Record horizon D and trusted clock/freshness policies remain OPEN with Q12/Q13/R07.
The seven-day offline/ten-day transport-retention lab objective is not a replay-record
horizon, business validity interval, grant lifetime or operational guarantee.

## T08 — Evidence and exit gates

This draft organizes existing design constraints; no receipt/replay implementation,
wire fixture, generated key/signature/hash, effect sink or executable state machine is
supplied. Cases use opaque labels and hypothetical inputs; all are NOT_EXECUTED.
Historical E01/E02/E03/E05 results do not validate T01–T07.

| OPEN dependency | Evidence needed before adoption/implementation claims |
| --- | --- |
| R06/R03/R04 | Exact carrier discriminator/schema/subject and assertion identity/encoding; bounded parsing; independent positive/negative receipt vectors |
| R05/E06/E07 | Exact profile/mapping and received-byte evidence before attachment-stage assertions can be certified |
| R07/Q15 | Organization/device issuer mapping, signed authority/causal objects, grants/revocations/freshness and resolution rules; parallel decisions remain required |
| Q11/E08 | Frozen receipt/authority candidate, E01+E02; E06/E07 for attachment states; independently checked issuer/subject/prerequisite/no-loop behavior |
| Q12/Q13/E09 | E02+E08 and reviewed validity/record horizons; independent persistent ledgers, crash/restore and recoverable sink schedules |
| Q15/E12 | E08+E09, reviewed R06/R07 and Product scope; independent concurrent partition/conflict/removal/rejoin/effect evidence |

E04 still requires E01+E02 PASS; E06 requires E01+E02+E05 PASS and reviewed attachment
assumptions. No experiment dependency or blocker is waived. No SDK, production, FS/PCS,
portable proof, legal-delivery or organization-authority guarantee follows. The next
drafting task is qualified R07 key/authority lifecycle work, preserving its open decisions.

Project inputs: [delivery boundaries](../research/transport-boundaries.md#delivery-state-receipts-and-business-authority),
[authority design](../research/multi-device-authority-design.md), [canonical experiments](../research/required-experiments.md#e08),
[R03](R03-encrypted-envelope.md), [R04](R04-document-commitments.md),
[R05](R05-attachment-profiles.md). Actual independent review is recorded in
[R06 review](R06-review.md); drafting acceptance is distinct from G1/G2/G3.
