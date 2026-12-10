# R08 — Private capabilities and extension boundaries

Status: **PROVISIONAL DRAFT — NOT ADOPTED**, 2026-10-15. Q07/Q21–Q26;
later E02/E04/E14/E15. Uppercase requirements are proposals, not a negotiated wire
format or currently supported feature. [Cases](R08-cases.json) are abstract NOT_EXECUTED
descriptions. No offer is sent, signature generated, key enrolled or experiment executed.

[ADR 0001](../../adr/0001-transport-selection.md), [PO decisions](../decisions/PRODUCT_OWNER_DECISIONS_2026-10-11.md)
and [risk register](../research/architecture-risk-register.md) control scope. Existing
Q22/Q23/Q25 decisions exclude mandatory NIP-96, a present NIP submission and new outer
protocol kinds/messages. No inner kind is allocated; Q24 stays EXPERIMENT_REQUIRED.
Option B remains conditional; Q01/Q08/Q13/Q15/Q27 remain BLOCKER. This draft introduces
no mandatory host, public registry, signer, central coordinator or Satflux dependency.

## X01 — A known bootstrap must precede negotiation

**PROPOSED:** use only a separately reviewed, known encrypted bootstrap carrier/schema
for offers and responses, after R03 authentication and local role/peer/context checks.
If no mutually supported bootstrap is known, report unsupported/unknown under bounded
local policy; do not guess a parser/version or fall back to plaintext/NIP-04.
An offer cannot authorize parsing itself under an unknown mandatory version.

The frozen lab R03 schema recognizes only its declared `NBDP/experiment`, version1,
document type, empty `required` list and closed fields. R08 does not add a capability
message type, optional-field exception or new production identifier to that schema.
Actual future carrier discriminator, offer/response encoding and bootstrap version
remain OPEN. General NIP-17 text transport does not itself implement these semantics.
Ordinary chat or unknown protocol content cannot trigger business dispatch or probing.

## X02 — Bind offer, response and selection without changing identity

**PROPOSED:** retain a bounded immutable offer with its authenticated issuer/intended
peer roles, context, bootstrap/profile versions, offer identity, full offered alternatives,
required features, validity and applicable local policy. A response must refer to that
exact retained offer and outstanding exchange, with the reverse response routing pair
and unchanged original offer subject. Compare the complete offer, not a bare ID.
These are conceptual bindings, not a new signed-object schema or serialized hash.

Correlate to the intended responder and local request; unrelated, stale, orphan or
conflicting same-ID responses cannot install a selection. Preserve both comparands
when one offer identity names different content. Exact duplicates add no new authority
or effects. Response correlation/freshness, expiry, bounded outstanding records and
clock/restart handling need an explicit reviewed implementation contract.

A capability claim cannot enroll a key, replace a pin, map a device to an organization,
grant action authority or update a signer session. R07 continuity/grant/delivery checks
remain separate. Independent devices negotiate their own qualified scopes; do not union
different devices' advertisements into an assumed organization-wide capability. Parallel
authorized decisions remain required; no single active device is selected here.

## X03 — Select a complete supported alternative under local policy

**PROPOSED:** selection requires an explicit common alternative supported by both
qualified endpoints and permitted by local policy/minimum security requirements.
Echoed names, a peer's offer or a numerical maximum version do not establish support.
Distinguish transport crypto version, application schema version, attachment tuple,
document format/validator profile and extension semantics; none substitutes for another.

For attachments, compare R05's complete algorithm/key/nonce/tag/AAD/layout/encoding/
commitment domains. A generic `aes-gcm` label, 16-byte source nonce or one matching
parameter cannot automatically widen the 12-byte lab candidate. Neither candidate is
adopted by an offer. A purported stronger/FS profile requires its own approved security
model and independent evidence; a flag does not supply it. No failed trial decryption,
NIP-04/plaintext downgrade or removal of a required security feature is permitted.

Unknown required features/versions, no common eligible alternative or policy mismatch
leave the operation unsupported/pending explicit policy resolution. Absence of an offer
or response is not agreement, rejection or proof an ordinary client is unsafe. A negotiated
claim is still a scoped peer assertion; actual implementation compatibility needs
independent evidence. Selection grants no authority to execute a business action.

## X04 — Optional extensions need a reviewed ignore boundary

**PROPOSED:** unknown optional content may be ignored only at an explicitly reviewed,
bounded extensibility point whose semantics permit that treatment. The current closed
R03 envelope has no general such point. A peer cannot mark an arbitrary unknown
top-level field optional and bypass schema validation. Unknown mandatory fields/features
fail explicitly before effects; duplicate keys, malformed types, oversized/deep inputs
and invalid byte/signature commitments are never negotiable exceptions.

An ignorable extension cannot silently redefine identity, original bytes/commitments,
revision/action meaning, authority, AAD or the selected security profile. Such semantic
dependencies require understood mandatory features under a reviewed version/profile.
Do not execute untrusted extension code, follow embedded URLs, fetch a schema, invoke a
signer or emit telemetry merely to learn an unknown extension. Namespace allocation,
conflict precedence, exact size/entry limits and canonical representation remain OPEN.

## X05 — Cache assertions without reviving stale authority

**PROPOSED:** scope cached offers/selections by actual authenticated endpoints/device
and intended peer roles, context, complete profile/offer identity, authority/session
dependencies and relevant local policy version. Retain provenance and qualified
validity/freshness; a cache is not proof of globally current capabilities or revocations.
Do not reuse an old response for a new outstanding offer or across peers/contexts.

Pin/authority changes, known revocation, policy changes, conflicting offers, uncertain
clock/frontier or stale restore hold affected use pending revalidation. Historical
assertions may be retained without becoming current permissions. No advertised timestamp,
relay completion or larger version overrides these checks. Expiry/retention horizons
are OPEN; seven-day offline/ten-day retention lab goals are not capability validity.
Cache eviction must not turn a replay into a fresh authorized negotiation.

## X06 — Privacy and independence constrain discovery

**PROPOSED:** exchange sensitive capabilities only within qualified encrypted application
context, under local disclosure/attempt/rate policy. Keep business formats, participant/
device mappings, document metadata, keys and original digests out of public capability
events, relay filters, URLs and logs. Do not publish a public invoice/profile index or
send unsolicited discovery bursts. Existing outer recipient/size/timing and applicable
operator AUTH observations remain; encryption is not endpoint anonymity.

Offer/response content never authorizes automatic key enrollment, download, signing,
grant issuance, accounting/compliance disclosure or provider migration. R05 network/auth
and R06 receipt/no-loop rules remain controlling. Unsupported/invalid negotiation input
does not automatically trigger reply/error loops. Concrete disclosure/rate/retention
limits and unauthorized egress need E15 evidence, not a claim of implemented protection.

NIP-96 is not mandatory. Preferred storage candidates still need their own independent
adapter evidence; exclusion of a legacy adapter proves no preferred host compatibility.
No new NIP, inner/outer kind, public capability registry, relay recovery extension or
mandatory directory is introduced. A future standards proposal needs separate evidence
and scope; negotiation cannot allocate those mechanisms implicitly.

## X07 — Evidence and exit gates

| OPEN dependency | Required review/evidence |
| --- | --- |
| R03/R08, Q07/Q26 | Exact known bootstrap, private message/offer/response schema, identities, required/optional semantics and bounded correlation/cache rules |
| R02/R07 | Enrollment, device/organization/delivery mapping, authority/transition/freshness dependencies; absent R01/R02 drafts remain a gap |
| R05, Q08/Q27 | Complete approved attachment selection with independent actual producer/consumer evidence; offers do not resolve ambiguity |
| E02/E04/E14 | Frozen candidates and original prerequisites; independent unknown-feature, foreign/stale offer, binding, downgrade and replay evidence |
| E15, Q21/Q22 | Metadata/egress and compliance/provider independence audit with real adapter observations |

E01 PASS140, E02 PARTIAL22, E03 PASS19, E05 PASS25 and E04/E06 NOT EXECUTED remain.
E04 requires E01+E02 PASS; E06 requires E01+E02+E05 PASS and reviewed attachment
assumptions. E14 requires E02/E03/E08 and provisional R07/R08, plus E13 for signer-supported
transfer. All blockers/dependencies remain; no SDK, FS/PCS, portable proof, legal-delivery
or runtime interoperability claim follows. Existing client noninterpretation can correctly
leave E02 PARTIAL without preventing qualified draft work.

Inputs: [R03](R03-encrypted-envelope.md), [R05](R05-attachment-profiles.md),
[R06](R06-receipts-and-delivery-state.md), [R07](R07-keys-and-authority-lifecycle.md),
[canonical plan](../research/required-experiments.md#e14). See [independent review](R08-review.md)
and [joint gap review](draft-gap-review.md). No new upstream compatibility claim is made.
