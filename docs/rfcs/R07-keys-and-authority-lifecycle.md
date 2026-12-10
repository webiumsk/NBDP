# R07 — Key custody and authority lifecycle boundaries

Status: **PROVISIONAL DRAFT — NOT ADOPTED**, 2026-10-15. Q01/Q15/Q16/Q17/Q26;
E12/E13/E14 dependencies. Uppercase requirements are proposals. This draft defines
baseline safety boundaries and authority alternatives, not normative signing bytes,
grant tokens, device directories, new kinds/NIPs or a production implementation.
[Cases](R07-cases.json) are abstract and NOT_EXECUTED. No key is generated or used.

[ADR 0001](../../adr/0001-transport-selection.md), [PO decisions](../decisions/PRODUCT_OWNER_DECISIONS_2026-10-11.md),
[risk register](../research/architecture-risk-register.md) and the existing
[authority analysis](../research/multi-device-authority-design.md) govern scope.
Option B stays conditionally accepted; Q01/Q08/Q13/Q15/Q27 remain BLOCKER.
Parallel authorized-device decisions remain required. No SDK, experiment, deployment,
portable document proof or automatic merge is authorized by this document.

## K01 — Distinguish identities, custody and permissions

| Role | Candidate meaning | Does not imply |
| --- | --- | --- |
| Organization trust anchor O | Locally enrolled key with explicitly accepted representative evidence/policy | Legal company identity from a signature alone; continuously online coordinator |
| Device principal D | Independently keyed device with separately verified scoped authority | Access to every document or administrative power |
| Actual transport author | Key authenticated by the R03 seal/rumor validation | Substitution by a claimed organization name or grant label |
| User/account key K | Expected key used for a selected signing/encryption operation | Equality with a signer endpoint or disposable client/session key |
| Signer endpoint S / session client C | Signer connection identity and client access/session material | Organization enrollment, device action authority or the expected user K |
| Encryption destination R | Explicit intended recipient/copy in the selected delivery profile | Permission to make business decisions merely by decrypting |
| Attachment key/nonce | Selected R05 representation material | Transport identity, action authority or safe pair reuse |

**PROPOSED:** preserve these roles even if a selected profile explicitly uses the same
key for more than one role. No implicit O=D=K=S=C=R assumption. R03 validates actual
authorship; R04 scopes original operations to authenticated endpoints/context; R06
qualifies assertions/actions. Never rewrite a historical author into a successor or
organization key. Organization/device equivalence needs a reviewed mapping, not a name.

A raw pinned key remains usable without a mandatory alias, registry, government identity,
host or Satflux. Enrollment must state its evidence and limitations, including TOFU where
chosen. Alias/list/relay changes and valid signatures alone cannot replace a local pin.

## K02 — Custody and explicit signer trust

**PROPOSED:** permit reviewed local/user-controlled custody and optional independently
qualified signer adapters. No central signer is mandatory. Define which component can
access account secrets, session secrets, plaintext, attachment material and backups.
Remote plaintext encryption/decryption operations trust the signer with their inputs
or outputs; they do not hide document plaintext from that signer. A signer may also
deny service or misuse its permissions. Local encrypted storage/export does not repair
a compromised unlocked endpoint or establish organizational authorization.

Keep secrets out of ordinary logs, telemetry, public events/URLs and test fixtures.
Review storage, lock/unlock, export/import and backup/recovery permissions separately.
Do not silently copy an organization/account secret to provision an independent device.
No storage product, key-encryption format, passphrase policy or custom cryptography is
selected here. NIP-07/49/55/46 references in existing research describe components,
not demonstrated NBDP lifecycle compatibility or mandatory supported interfaces.

## K03 — Freeze signer intent and verify the returned operation

**PROPOSED:** bind each operation to the expected user key, selected adapter/session,
method, destination/peer, security scheme, exact input and local permission scope before
authorization. Discovering a signer-reported user key does not enroll it automatically.
Wrong/unexpected user keys hold the request; a connection/client key is not a substitute.
Explicitly require the selected NIP-44 operation for this transport; unavailable or denied
support must not silently fall back to NIP-04, another signer or broader permissions.

For event signing, freeze the complete intended unsigned event fields before requesting
the signature: author, kind, created_at, ordered tags and exact content. Any permitted
field construction/default must be decided before that freeze. Verify returned event
identity/signature using the standard profile and compare every requested field to the
frozen intent. A valid signature over changed tags/content/time/author is insufficient.
Do not normalize returned strings, reorder tags or accept post-hoc defaults to make them
match. This selects no new serializer/hash and does not predict signature bytes.

Correlate responses to outstanding requests and the live approved session; refuse stale,
unsolicited or mismatched responses. Denial, unsupported method, timeout, disconnect and
relay switch have explicit bounded outcomes. An ambiguous result is not permission to
repeat an irreversible action or emit an R06 completed-effect assertion. Exact method
encodings, response correlation, permission granularity, timeout/retry and relay-switch
semantics remain adapter-specific E13 evidence gates. No adapter is implemented here.

## K04 — Session revocation is distinct from secret or action revocation

**PROPOSED:** minimize signer permissions, expire/close sessions under an explicit local
policy and reject locally known closed/revoked session responses. Reconnection requires
freshly qualified session/intent binding, not automatic restoration of old permissions.
Signer transport relocation does not change the pinned user or organization identity.
Do not automatically connect/sign from an untrusted pairing/challenge or broaden scope.

Closing a signer session can remove that session's tested access path. It cannot stop a
device holding a copied account secret from independently signing/decrypting. Conversely,
revoking business action authority does not erase learned plaintext or necessarily stop
all transport access. State the separate session, credential, delivery and business
authority revocation outcomes. Shared account-key devices are cryptographically
indistinguishable for that key; selective device revocation needs a different reviewed
identity/authorization profile. E13 must test both no-secret-copy and copied-secret cases.

## K05 — Device authority remains a bounded alternative contract

The existing design recommends independent device keys plus bounded signed authority/
decision records. This draft preserves that candidate; it does not adopt its grammar.
**PROPOSED review requirements:** bind O, actual D, grant identity, context/document/action
scope, validity/epoch and authority predecessors; verify the issuer already has the
required administrative authority. A device's business grant must not mint grants,
revoke peers or resolve conflicts unless that administrative/resolver scope is explicitly
authorized. Further delegation is unsupported until its exact bounded policy is reviewed.

Revocations must identify their target/scope and qualified administrative issuer. Enforce
locally known revocations/epochs against fresh action admission; neither backdating nor
old cached grants can bypass them. Missing parents, unknown required features, cycles,
unsupported signatures/versions and conflicting same-ID records prevent dependent
authority admission. Retain bounded evidence instead of granting broader authority.

OPEN: signing domain/bytes, standard verification construction, schema, namespace,
record/parent/chain bounds, expiry/clock rules, administrative forks, root recovery and
resolver permissions. A signature authenticates a scoped assertion, not an honest or
complete history. No NIP-26 delegation, new event kind or mandatory public registry is
adopted as a shortcut. Do not implement an invented token from these conceptual fields.

Independently authorized devices must remain able to decide concurrently. R06 retains
same-action opposing heads and authorized causal resolution; no single active writer,
timestamp winner or global effect guarantee is introduced. Decision convergence does
not make separate external sinks atomic or undo earlier effects.

## K06 — Freshness, rollback and delivery access

**PROPOSED:** track accepted authority/transition records and their qualified frontier
durably. Higher numeric epochs/timestamps without qualified ancestry are not authority.
Forked or stale restored history holds affected fresh actions pending reconciliation.
Under partition a signed checkpoint cannot prove absence of hidden revocations; when
required freshness is unknown, retain provisional evidence and hold newly authorized
irreversible effects. Read-only retention is separate. No stale-authority duration is
chosen; the seven-day offline/ten-day retention objective is not a grant lifetime.

Encryption access and device action grants are separate. Independent-device fanout needs
reviewed private recipient descriptors, authenticated organization/device mapping, copy
roles and inbox discovery. Do not send new documents to a guessed device key, treat a
grant as a delivery descriptor, or replace original endpoint scope with a local device.
Missing/withheld descriptors leave delivery pending; no automatic alias/public-relay
fallback. Exact R03/R04/R06 integration and sender archives remain OPEN. Revocation can
stop future qualified actions/copies at informed clients; it cannot revoke prior knowledge.

## K07 — Ordinary transition and compromised-key recovery

**PROPOSED:** ordinary rotation assumes the accepted old authority is still trustworthy.
Review old/new key-control endorsements bound to the intended peer/organization,
context, predecessor/epoch, effective policy and local enrollment decision. Endorsement
alone does not automatically replace a pin. Preserve old/new comparison records and
original message authorship. Reject replay/rollback and retain conflicting successors
as a fork; a newer timestamp or larger epoch cannot select a winner by itself.

Compromised/lost-key recovery is a separate trust event. An old-key endorsement cannot
prove recovery when that authority is unsafe; new-key possession alone cannot prove the
intended representative. Require independently accepted out-of-band re-enrollment under
explicit local policy. If that trust cannot be established, leave the contact/authority
unresolved and hold affected new actions. No mandatory DNS/government registry is needed.

Re-enrollment must explicitly reconcile accepted roots/epochs, device grants, sessions,
pending decisions, delivery destinations and unresolved effects. Old authority must not
silently reappear through an alias, saved session or stale backup. Do not erase prior
assertions/effects or silently validate provisional decisions. Exact transition signatures,
clock/fork rules and recovery evidence remain R07/R08/E14 dependencies.

## K08 — Archive recovery and security exclusions

**PROPOSED:** explicitly choose whether/how historical decryption material and encrypted
archives are retained/exported/recovered, with separate authorization and secrecy policy.
Retained old secrets may recover old ciphertext and also increase compromise exposure;
missing necessary material can make archives unavailable. A new signing key cannot
magically decrypt old traffic. Rotation/revocation or deletion requests do not retroactively
provide FS/PCS or erase copies held by others. Baseline NIP-44 has no FS/PCS.

Keep archive readability separate from current business authority. Successful old-message
decryption and old-key signatures do not reactivate grants, reset replay history or create
new imports. Restored custody/archives must also reconcile R06 effect/authority frontiers;
otherwise hold affected actions. Do not re-encrypt/replace an immutable operation or reuse
attachment pairs as an automatic recovery step; R04/R05 remain controlling.

## K09 — Evidence and exit gates

| OPEN dependency | Required review/evidence |
| --- | --- |
| Q01 | Sensitivity/endpoint threat model and accepted exclusions; no FS/PCS/anonymity claim |
| Q15/R06/R07 | Exact authority/causal/freshness/resolver contracts; parallel E08/E09/E12, signer E13 and transition E14 evidence |
| Q16/E13 | E01+E02 and reviewed signer consent/session policy; pinned independent adapters, returned-field/user checks, denial/revocation/outage/plaintext inventory |
| Q17/Q26/E14 | E02+E03+E08 and provisional R07/R08; E13 for signer-supported transfer; rotation/fork/rollback/recovery/archive and private capability cases |
| R08 | Exact private offers, replay/freshness/version/required-feature rules, no downgrade or automatic key enrollment |

Historical E01 PASS140/E02 PARTIAL22/E03 PASS19/E05 PASS25 are unchanged; E04/E06
remain NOT EXECUTED. Their existing prerequisites remain intact. Custody/signer/lifecycle
runtime compatibility is not inferred from transport crypto tests. No Q classification,
G1/G2/G3 gate or Product/security policy is closed by drafting.

Inputs: [signer/key research](../research/nostr-landscape.md#6-multi-device-use-and-key-rotation),
[authority analysis](../research/multi-device-authority-design.md),
[E13/E14 plan](../research/required-experiments.md#e13), [R03](R03-encrypted-envelope.md),
[R04](R04-document-commitments.md), [R05](R05-attachment-profiles.md),
[R06](R06-receipts-and-delivery-state.md). No new upstream claim or latest-version
compatibility assessment is made. See [independent review](R07-review.md).
The next bounded drafting task is R08 private capabilities/extensions, not a lifecycle implementation.
