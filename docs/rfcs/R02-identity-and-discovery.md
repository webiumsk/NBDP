# R02 — Identity enrollment and inbox discovery

Status: **PROVISIONAL DRAFT — NOT ADOPTED**, 2026-10-15. Q02/Q03/Q17/Q26;
E03 and later lifecycle/recovery evidence. This is a bounded identity/discovery
candidate, not an authority-token format, directory, wire extension or implementation.
[Cases](R02-cases.json) are independent abstract **NOT_EXECUTED** descriptions;
no signatures, protocol vectors, network experiments or case outcomes were executed
for this draft. Only existing repository evidence was consulted.

**INHERITED** denotes approved scope; **OBSERVED** denotes recorded actual evidence;
**SOURCE** denotes implementation inspection; **PROPOSED** denotes candidate clauses;
**OPEN** denotes unresolved contract/evidence. Proposed requirements do not alter NIP
semantics or adopt other provisional RFCs. [ADR 0001](../../adr/0001-transport-selection.md),
[PO-001–PO-006](../decisions/PRODUCT_OWNER_DECISIONS_2026-10-11.md),
[risk register](../research/architecture-risk-register.md), [R01](R01-principles-and-terminology.md)
and [R07](R07-keys-and-authority-lifecycle.md) govern scope. Option B remains
**Conditionally Accepted — Architecture Direction Only**.

## I01 — Enroll a local contact without inventing organizational proof

**INHERITED:** raw keys are first-class; no DNS alias, registry, government identity,
Satflux/Evolu account, signer, document format or central discovery operator is mandatory.
Independent implementations may provide different enrollment mechanisms and interfaces.

**PROPOSED:** a local contact association records the exact expected key, intended role
and accepted evidence/policy context. Distinguish an unconfirmed first-contact/TOFU
association, a retained pin and separately accepted out-of-band representative evidence.
These are conceptual distinctions, not mandatory UI labels or new wire trust states.
TOFU records what was first accepted; it does not authenticate the intended company or
exclude a first-contact impostor. A retained pin prevents silent substitution; it does
not retroactively upgrade the quality of its initial evidence. An optional organization
assertion requires independently accepted representative evidence under local policy.

Use R01/R07's distinct organization, independently keyed device, actual transport author,
user/account key, signer endpoint, client session and encryption-destination roles.
Do not infer equality from a shared display name, signature, successful decryption or
connection. Signer-reported keys cannot enroll themselves. Enrollment cannot rewrite
actual historical authors into an organization, expected peer or successor key.
Local policy can be stricter than a selected profile, but cannot waive its required
acceptance/attachment gates. Exact evidence formats and organizational/device authority
mapping remain OPEN; this document does not implement grants or legal verification.

## I02 — Aliases and bootstrap locate evidence; they do not replace trust

**PROPOSED:** freeze the expected enrollment key and intended delivery role before
using discovery results. An alias is optional identification/location information.
If it claims KEY-A while the accepted contact pin is KEY-B, preserve both claims and
their sources, keep KEY-B unchanged and hold affected substitution pending explicit
trust resolution. A signed inbox list by KEY-A cannot repair that mismatch for KEY-B.
An alias returning KEY-B does not independently prove company authority or currentness.

Use bounded, locally approved bootstrap sources, cached observations or directly
exchanged signed metadata to locate expected-key inbox candidates. A source is not
trusted merely because it supplied a valid event; it can suppress, replay, truncate
or selectively answer. No designated indexer is required. Directly supplied metadata
must pass the same validation and freshness/policy checks as retrieved candidates.
An unavailable source is not proof that a key/user/inbox does not exist.

NIP-05 and NIP-65/general relay hints may help locate the expected key's signed inbox
announcement; they are not substitute inbox authorization. Missing/unusable kind 10050
evidence must not release wraps to arbitrary public/general relays or an alias's relay
array. An explicitly configured bootstrap does not automatically become a destination.
No fallback to plaintext, NIP-04, guessed device keys or another identity is authorized.

## I03 — Authenticate candidates before admitting routes

**PROPOSED:** process a bounded immutable snapshot of candidate events. Before using
any destination, validate the selected profile's input/event shape, numeric/encoding
constraints, exact event ID and signature, expected publisher key and kind 10050.
Validate tag/destination structure under that reviewed profile before route admission.
Neither a relay query filter nor a successful parser/helper substitutes for those checks.
Keep exact signed observations and provenance; do not rewrite tags, normalize signed
content or mutate an event to make its hash/signature appear acceptable.

Only an authenticated candidate by the already expected delivery key can inform its
inbox route. A valid foreign author's list remains foreign, even if a source or alias
labels it as the intended peer. An inbox announcement authorizes neither signer use,
decryption, device enrollment, business actions nor disclosure to arbitrary endpoints.
Actual network permission is separately required under I08.

**SOURCE:** [JS discovery](../../experiments/shared/discovery.mjs) and
[Rust discovery](../../experiments/shared/rust/src/main.rs) verify expected-key kind
10050 candidates and compare timestamp/list observations. JS invokes event verification
on a copied object; Rust uses its event verifier after local shape checks. Their checked
inputs are bounded lab fixtures, not evidence of complete hostile-input equivalence.
The final common parser, duplicate-key handling, numeric grammar, extension/tag policy,
URL normalization/deduplication and exact resource limits remain OPEN. R02 allocates no
new schema, serializer or expiry field and does not promote lab constraints to NIP rules.

## I04 — Freshness and conflict are qualified local knowledge

**PROPOSED:** compare candidates only within the same expected-key/kind/profile scope
and preserve the signed comparands relevant to a decision. Exact duplicate observations
add provenance, not new authority. Apply the reviewed candidate-selection and freshness
policy before admitting routes. Within the E03-style conservative candidate, different
IDs at the newest observed equal timestamp hold routing as a conflict, rather than
silently selecting a destination set. This is a proposed conservative local acceptance
policy, **not a change to NIP-01 replacement/tie semantics** or a universal client mandate.

Do not accept known rollback below the retained qualified observation frontier, silently
discard an unresolved tied conflict, or fall back to an older permissive list when the
current selected observation is malformed/empty/unusable. A newer authenticated list
still needs shape, time and route-policy validation; a larger timestamp is not complete
proof of currentness or permission. Stale/future-beyond-policy, invalid, empty, malformed,
unavailable and conflicting evidence must remain distinguishable local observations
with no substitute publication. These terms add no state enum, wire error or automatic
reply. A missing route is neither business rejection nor a negative receipt.

**OPEN:** concrete freshness/clock/skew rules, candidate ordering across sources,
conflict resolution/clearance, repeated observations and bounded history retention.
No finite source set, signed timestamp, cache hit, relay completion or query response
proves globally latest metadata, absence of equivocation or completeness. Selection
must disclose those limits; inability to prove latestness does not invent a replacement
authority service. H=7/R=10 availability objectives are not inbox validity periods.

## I05 — Preserve pins and accepted observations across restart/restore

**PROPOSED:** persist local enrollment evidence/pins, their accepted transitions and
qualified discovery observations/frontier with provenance under a reviewed local
durability/recovery contract. Preserve conflict comparands rather than only the chosen
URL. Local cache eviction cannot silently turn known rollback/substitution into first
contact. A stale backup must not reactivate obsolete pins/routes or erase unresolved
conflict; reconcile its known frontier and retained evidence before affected release.
If required trust/history cannot be established, keep affected operations pending under
bounded policy rather than manufacture readiness. No database or persistence layout
is mandatory; confidentiality, crash consistency, retention and resource bounds need
explicit implementation review.

**SOURCE/OBSERVED limit:** discovery receives a caller-supplied `seen` value; E03 tests
rollback comparison with that input. It does not implement a durable pin/frontier store,
atomic route adoption, crash recovery or rollback-resistant backup restoration. Its
queued JSON fixture is not proof of durable outbox behavior. The preceding durability
clauses are PROPOSED, not observed E03 results. Later E09/E10/E11/E14 evidence must
bind cache/enrollment/recovery behavior to the applicable profile and authority policy.

## I06 — Separate peer readiness, sender archive and publication facts

**PROPOSED:** qualify the expected peer delivery identity and the sender archival
identity separately. For the candidate requiring both signed inboxes before release,
missing/unusable required sender inbox prevents release even if the peer route is ready.
This preflight concerns the current qualified observations; it cannot guarantee later
relay acceptance or retention. No publication is inferred merely from a discovery result.

After an authorized attempt, retain distinct peer and archive outcomes. Peer relay OK
plus sender archive refusal is a partial publication observation, not complete archival
success, recipient receipt, durable retention or business approval. Preserve uncertainty
and retry/reconciliation scope under R06; this draft supplies no retry algorithm or
exactly-once effect claim. One canonical rumor's incoming/archive copies preserve the
remote inner recipient and actual author; a new wrapper or copy is not a new operation.

R03's local incoming/archive role and valid optional `expectedSender` remain distinct
from enrollment. An absent pin can allow authenticated inbox/schema handling without
an enrolled-peer assertion. Supplying a valid pin requires exact actual-author match;
it does not supply organization/action authority. For an archive the author pin refers
to the **local author**; the remote recipient and expected context are separate local
expectations. Both must match authenticated kind 14 fields for positive attribution.
Missing/mismatch remains unmatched, with no dispatch/fetch/effect. A kind 15 URL alone
does not authenticate business context; discovery cannot repair that gap or bypass
R04/R05 mapping and verification. R01/R06 evidence distinctions remain controlling.

## I07 — Route changes are not authority or recovery transitions

**PROPOSED:** an accepted-key inbox update can change eligible locations under I03–I05;
it cannot replace an enrollment pin, grant business/device authority, enroll another
encryption recipient or broaden a signer session. Organization/device fanout requires
reviewed mapping, delivery descriptors and separate authority context. Do not assume
O=D=K, treat a business grant as a delivery descriptor or infer an organization's current
device set from one key's relay list. Missing descriptors leave delivery pending.

R07 distinguishes ordinary endorsed transition, assuming old authority remains safe,
from compromised/lost-key recovery requiring independently accepted out-of-band
re-enrollment. Neither a newer alias nor an old-key endorsement alone establishes
safe recovery after compromise. Preserve old/new/fork comparands and historical
authorship; do not select a successor by larger epoch/timestamp or resurrect one through
stale cache/session state. Exact transition signatures/bytes, qualified ancestry,
organization/device routing/grant/freshness and archive recovery remain OPEN in
R07/Q15/Q17/Q26 and later evidence. No authority format or automatic migration is adopted.
Parallel authorized-device decisions remain required; no single active writer is added.

## I08 — Routing validity is separate from network permission and privacy

**PROPOSED:** before fetching alias/bootstrap metadata or connecting/publishing to an
advertised route, apply separately approved bounded local network/transport policy.
Signed URLs and lists are untrusted network instructions, not authorization to contact
every address. Bound input/response/frame sizes, sources, attempts, time, redirects,
connections and resource use; no untrusted URL may invoke a signer, fetch attachments
or leak document metadata merely to discover support. Refuse URL userinfo/implicit
credential forwarding. Do not follow untrusted redirects or inherit ambient credentials;
any reviewed redirect/proxy policy must requalify destination/credentials and disclosure.
Validate the selected route's actual connection/TLS identity and address policy, rather
than assuming a hostname string or signature proves a safe network destination.

Exact supported transports, schemes, URL normalization, DNS/connected-peer and proxy
rules, local/private-network exceptions, limits and adapter credential/AUTH permissions
remain OPEN for independent review. Do not copy E03's loopback-only experiment rule into
a universal NBDP production profile; conversely do not interpret a valid public URL as
unrestricted egress approval. No networking adapter is implemented or exercised here.

Public inbox lists reveal relay choices; discovery queries reveal the requested identity
to their serving operators. Connecting relays learn the applicable outer-event routing,
timing/size and AUTH observations; a passive TLS observer has a different view. Avoid
publishing private business profiles, document metadata, capability/device mappings or
secrets in discovery events, queries and logs. No anonymity/completeness guarantee
follows. Q01/Q18/Q21 and later privacy/AUTH evidence remain open. Baseline NIP-44 has
no FS/PCS; changing routes, keys or deleting events does not retroactively protect history.

## I09 — Recorded evidence, open decisions and gates

**OBSERVED:** [E03 result](../../experiments/results/E03.md) and
[machine record](../../experiments/results/E03.json) report **PASS 19**. The
[complete E03 source](../../experiments/e03-discovery/test.mjs) exercises thirteen
JS/Rust-agreeing direct/missing/empty/invalid/stale/rollback/future/tied/malformed/
foreign/unsafe/credential/NIP-65-only discovery cases; two signed-list relay query
checks; alias-change pin preservation; no-follow redirect; missing-sender no-publication;
and separate peer-accepted/archive-refused outcomes. Counts sum to nineteen, not nineteen
distinct claims about durability or authority. The alias scenario used local HTTPS;
the archive refusal deliberately corrupted the sender wrap signature. Neither proves
production alias interoperability, normal archive failure handling completeness,
outbox crash durability, retained availability, signer compatibility or global latestness.
Optional signers were not tested. No E03 rerun occurred for R02.

**SOURCE lab policies:** ten-day age, 300-second future skew, at most 64 tags,
strict two-cell `relay` tags with every tag required to be such a relay tag, loopback
`ws` destinations, sorted/deduplicated URL strings and conservative equal-time conflict
are E03 candidate choices. They are not normative NIP requirements, a production expiry
profile, universal extension policy or a final normalization algorithm. Existing NIP
references remain the repository's pinned corpus
[a79e21d90fce5465b50ef385dd368bba99ec4a0b](https://github.com/nostr-protocol/nips/tree/a79e21d90fce5465b50ef385dd368bba99ec4a0b),
not a newly researched latest-version assessment. See the
[frozen profile](../../experiments/shared/candidate-profile.md) and
[E03 scope](../../experiments/e03-discovery/README.md).

| OPEN decision/evidence | Boundary and dependencies |
| --- | --- |
| Q02/R01/R07 | Exact enrollment evidence/scope, TOFU and explicit transitions; no mandatory registry/UI or legal-identity inference |
| Q03 | Complete shared parser/numeric/tag/URL rules, conservative conflict disposition, clock/freshness, durable cache/frontier/restore and finite network policy |
| Q17/Q26/R07/R08 | Ordinary rotation versus compromise recovery, device/delivery/authority mapping, private continuity/capabilities, stale/forked transitions; E14 and applicable E13 remain separate |
| R03/R04/R05 | Exact role/author/remote/context binding and attachment acceptance; no kind 15 context inference, tuple selection or multi-file mapping from discovery |
| R06/Q12/Q13/Q15 | Durable outbox/replay/effect and offline recovery, parallel decision/revocation/freshness limits; later E08/E09/E10/E11/E12 evidence, not E03 completion |
| Q16/Q18/Q21 | Independent signer, relay AUTH and bounded disclosure/network-adapter evidence; later E13/E15 and relevant relay tests |

Canonical E01 **PASS 140**, E02 **PARTIAL 22**, E03 **PASS 19**, E05 **PASS 25** and
E04/E06 **NOT_EXECUTED** are unchanged. E04 needs E01+E02 PASS; E06 additionally
needs E05 PASS and a reviewed attachment profile. Ordinary chat noninterpretation alone
is not NBDP nonconformance; missing E02 control evidence is still missing. Historical
signed-wire recipient **FAIL 4**, the correction only in the reviewed experimental
variant, and its separate frozen E01 reference **PASS 140/140** remain distinct evidence
under [R01 P10](R01-principles-and-terminology.md#p10--evidence-dependencies-and-exit-gates).

Q01/Q08/Q13/Q15/Q27 stay **BLOCKER**; all canonical classifications are retained.
G0 architecture/security/product scope still needs applicable PO/security acceptance;
G1 requires precise reviewed contracts/vectors; G2 requires independent actual isolated
conformance evidence; G3 is separate SDK implementation authorization after relevant
criteria. This provisional draft and its NOT_EXECUTED cases complete none of those gates.
Portable document proof remains deferred; E16 is conditional and separately scoped.
No new kind/NIP, cryptography, authority token, wire field/state enum, chosen production
limit/expiry/profile, SDK, deployment, experiment or publication is authorized.
