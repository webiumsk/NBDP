# E06 relay metadata: eight routes and ten replies

Status: **PROPOSED, NOT_EXECUTED, PLANNING ONLY**. This document grants no source-execution, network, experiment or production authority and adopts no normative profile.

The proposed next task observes existing authenticated kind 14 delivery D and kind 15 file F metadata across two isolated lab relays. It does not acquire or decrypt a file. Its inputs are the independently accepted metadata implementations and M3 authenticated D/F fixtures. It does not import or call the original-file recovery worker, its native-error classifier or file consumers. Actual recovery failures35520/39576/67669 remain preserved; B12 namespace-callsite correspondence is OPEN and the selected48/52 recovery profile remains unqualified. This disjoint metadata task does not require that recovery profile to pass.

## Scope and fixed selection

Use already signed M3 invoice and credit-note fixtures, unchanged JS/Rust metadata consumers, the pinned strfry image and the separately accepted rs-relay Close derivative. Each route owns a fresh metadata window. “JS → Rust” and “Rust → JS” mean producer/consumer implementation directions; these fixtures retain the actual document direction A → B.

Let `M` mean `docs/decisions/evidence/invoice-authenticated-carrier/e06-metadata-materialization-r3/primary`.

| Route | Relay | Producer → consumer | Class | Role | D/F payload indices | Existing request/oracle source |
| --- | --- | --- | --- | --- | --- | --- |
| S1 | strfry | JS → Rust | invoice | incoming, F first | 002 / 003 | context189, first two steps |
| S2 | strfry | JS → Rust | invoice | archive | 002 / 003 | context003, sole step |
| S3 | strfry | Rust → JS | credit-note | incoming | 004 / 005 | context004, sole step |
| S4 | strfry | Rust → JS | credit-note | archive | 004 / 005 | context006, sole step |
| R1 | rs-relay derivative | Rust → JS | invoice | incoming, F first | 000 / 001 | context188, first two steps |
| R2 | rs-relay derivative | Rust → JS | invoice | archive | 000 / 001 | context002, sole step |
| R3 | rs-relay derivative | JS → Rust | credit-note | incoming | 006 / 007 | context005, sole step |
| R4 | rs-relay derivative | JS → Rust | credit-note | archive | 006 / 007 | context007, sole step |

Payloads are `M/artifacts/NNN.json`; their actual `rawWires.incoming` and `rawWires.archive` descriptors identify `NNN.incoming.wire` and `NNN.archive.wire`. All eight payloads actually contain BOTH roles. Each has four accepted baseline proofs: both JS/Rust validators for both roles. Archive availability is established by those payloads/proofs, not inferred from sender-copy conventions.

The archive sender is A: use A's synthetic secret, local=A, peer=B. Incoming uses B's synthetic secret, local=B, peer=A. Both pin the original context. Transport-key possession is not company or business authority.

The 108-job recovery preparation's new credit-note F fixtures are incoming-only; they cannot substitute for these M3 archive-bearing fixtures. This proposal uses M3's actual credit-note pair, whose original bytes are an opaque public synthetic vector, not a claim of real invoice syntax or economic semantics.

## Frozen expected observations

Original request files are `M/contexts/NNN.stdin`; expected arrays are `NNN.expected.json`, all bound by the accepted M3 frozen bundle and archive below. Source contexts003/002 are `M01:invoice:archive:RUST/JS`;004/005 are `M01:credit-note:incoming:JS/RUST`;006/007 are `M01:credit-note:archive:JS/RUST`.

Contexts188/189 are `M16:first-association:incoming:JS/RUST`. Select ONLY original stdin lines0 and1 and expected array elements0 and1, in order. Their third duplicate/fresh-wrap step is excluded. This is a fixed projection of preexisting expected data; no new consumer answer supplies or repairs an oracle.

- S1/R1 first retrieve F and submit the original null-D/F request: complete `ORPHAN_PENDING`, `ORPHAN_F`, D0/F1, window D0/F1.
- Only after that observation, publish/retrieve the matching incoming D; submit original D/same-F request in the SAME window: complete `CORRELATED`, `EXACT_D_F_METADATA`, D1/F1, window D1/F1.
- S3/R3 submit their original D/F request: complete `CORRELATED`, D1/F1, window D1/F1.
- S2/S4/R2/R4 submit original archive D/F requests: complete `ARCHIVE_ONLY`, `ARCHIVE_NO_ACQUISITION`, D1/F1, window D1/F1.

Every comparison covers the WHOLE original 13-key metadata result, including association, canonical D/F IDs, native backend validation envelopes, counters, window and limitations. The short descriptions above do not replace those literal objects. All windows have `capacityHeld=false`. No expected field is normalized or stripped.

The denominator is **8 fresh route contexts, 10 whole replies**: two two-step contexts and six one-step contexts. A later source-frozen harness must bind the precise selected lines/elements before any target invocation and retain original full files as provenance. It must compare retrieved signed event objects/bytes with the selected source fixtures before forwarding their exact bound representation to a consumer.

## Existing evidence and finite input anchors

Paths in this table are below `docs/decisions/evidence/invoice-authenticated-carrier/`. Pins bind the entire records and their transitive raw input/proof inventories; an execution manifest must retain exact individual selected descriptors, not trust filenames alone.

| Record | Bytes | SHA256 |
| --- | ---: | --- |
| `e06-metadata-materialization-r3/materialization-acceptance.json` | 1999 | `d02754455657a9050824eb0f99b0ed8f599c93e7020ec1092eaaa5452ea8374c` |
| `e06-metadata-materialization-r3/primary/artifact-manifest.json` | 1736530 | `df0b601684997d6a3cda0b9eb700d47be47057ece92777b7155d3cbb950aec15` |
| `e06-metadata-materialization-r3/primary/proofs.json` | 740469 | `cf7e9455e15a2dddd46785ca702e72dd779ced3941de0e14a596dc8da576af49` |
| `e06-metadata-materialization-r3/primary/frozen-evaluation.json` | 147217 | `f6925a7d5eecbe0ec15fd299ee2465ab8befa1bbae3560b61af3e9046e332342` |
| `e06-metadata-evaluation-r1/metadata-acceptance.json` | 10436 | `0683644f3cd6fd4e7f844019649c204449b8d8267acf65dbb31c3437e4adb0b5` |
| `relay-close-v1-completion-and-next-action.json` | 13241 | `33bf874c9c5080bcec762a83fec5002930bce1eab7b7d7a1a37e260a36fbf58e` |
| `relay-close-v1-plan.json` | 1504686 | `1a9a2cf4b07a71a6342e50fafec7f7b1575a01d6185c5c1fdca66603ef4ed30b` |

Payload-index identities are000=`RUST:D:base`,001=`RUST:F:base`,002=`JS:D:base`,003=`JS:F:base`,004=`RUST:D:credit-note`,005=`RUST:F:credit-note`,006=`JS:D:credit-note`,007=`JS:F:credit-note`.

For these payloads the raw proof-call index ranges are326–329,330–333,334–337,338–341,342–345,346–349,350–353,354–357 respectively. Proof IDs are `ARTIFACT:inspect:ROLE:BACKEND`; each includes exact original request/rawReply descriptors and FULL authenticated-prefix provenance. Preserve original Rust RPC envelopes. Constructor output alone is not validator evidence. Existing metadata212/480 acceptance proves its exact earlier scope; it does not claim these relays transported F.

## Relay assets and proposed lifecycle

- strfry image: `sha256:d72c7eb4e19562e22c24924ea51bc345ea5d22d03ada1429a46e0bb90ea97d40`.
- rs-relay derivative image: `sha256:d3e7c3f67e513687616f9cddc7b71caa3f5980c798fe6f9a41b7b9534a8a19de`. Original stock-image1006 failures remain historical failures.
- `experiments/docker/strfry.conf`:7022B, SHA256 `002d1bb656522dd3e6739ea20e82829fd96bfdefb389f0517eab9367c0bdf2e2`.
- `experiments/docker/rs-relay.toml`:192B, SHA256 `6775940c6258e2714a2a60793584ae549a50111154c743045a87d679af9a0b02`.
- Existing `relay_lab_close_v1.py`:24262B, SHA256 `5a8b5abcf837085bd119ccf370c9a9b0f0496586acd264a69dc72c4504ed1db3`; `relay_wire_worker.mjs`:9879B, SHA256 `a52e1aa713010f2cc260d0888eb94e83e8144052d738fe5c61d38ed764e7c05e`.

Reuse these pinned assets by source relevance, not the old experiment's release or complete40-row controller. A narrowly versioned controller/config must bind this fixed8/10 scope before any execution. No new relay build, browser/Android extension or broad legacy-suite rerun is proposed.

Use fresh uniquely owned container/network/store/output names, internal networking and explicit loopback-only access. Before release, verify actual image/config/tool/current-source pins, UID ownership, finite storage/deadline/stream budgets and cleanup handles. No external relay or real data/key is permitted. Preserve raw container identities/configuration/transcripts and actual teardown outcomes; no global-process or hermetic-host claim.

Publish each selected already signed outer event and query by its exact ID. Across the matrix this proposes16 distinct outer events, eight per relay, each published/retrieved once. In S1/R1, do not publish/deliver that route's matching incoming D until its orphan result is retained. Reuse the one retrieved F for the second metadata call; no second publication or rewrap. Never refresh timestamps, signatures, IDs or nonce/key material to repair a refusal. A stale/future-time rejection is evidence, not permission to change the fixture or relay policy.

Record actual publication ACK, exact complete retrieved EVENT, EOSE/subscription close and strict WebSocket Close1000 under the reviewed lifecycle. Missing/wrong EVENT, wrong ACK, unexpected payload, timeout, Close1006 or uncertain owned cleanup cannot qualify. Record both network raw payloads and complete consumer stdin/stdout/lifecycle separately.

The existing Node/ws wire driver is SHARED transport infrastructure. JS/Rust consumers and independently produced fixtures do not establish two independent complete WebSocket engines. Previous full40 and derivative acceptance remain limited to their own carrier/notice scope.

## Prerequisites, outcomes and limits

Before selecting execution: independently review/freeze this task's source, finite input/oracle projection, current source/tool/image/config closure, actual source-relevant E01/E05 lineage, accepted scoped E02 transport prerequisite, and exact admission/release. Reuse accepted metadata/M3/relay evidence only where source/input correspondence is demonstrated. Original-file recovery success is not a prerequisite for this component: its implementations and inputs are disjoint. This removes a self-imposed workflow edge from the initial proposal; canonical dependencies, security gates and every failed recovery assertion remain unchanged. No future target PASS may be its own preparation prerequisite.

Canonical E06 dependencies are **E01, E02, E05**, with provisional R04/R05 mappings. Apply only the accepted exact transport-sub-evidence prerequisite policy; historical E02 remains PARTIAL. There is **no E04 PASS edge**. New-source/refusal coverage must be checked for relevance; neither old full40 nor this positive matrix automatically grants a dependent gate.

A later scoped PASS requires all8 contexts/10 whole replies, exact received wires/identity/configuration/provenance, complete raw lifecycle/current-pin integrity and strict relay cleanup, followed by actual independent QA/security review. It means ONLY this network metadata composition matched. Failure or incomplete evidence stays preserved as FAIL/PARTIAL/NOT_EXECUTED for its true scope; it never becomes a silent skip or automatic retry.

No file consumer, attachment AEAD/encryption, HTTP acquisition, receipt, durable receive, business approval/payment or SDK belongs to this task. No handler notification or metadata correlation may be presented as file admission. The F URL provides no fetch authority. Any zero-effect evidence must state its fixed component/instrumentation boundary, not infer host-wide absence from missing output.

Original B08–B11's eight authentication-dependent contexts remain unqualified: generic native decrypt errors do not prove `AUTHENTICATION_FAILED`. Their original assertions and raw errors remain intact. Full E06 still needs opaque-host acquisition, same-snapshot original recovery in the composed network path and remaining correlation/lifecycle/nonce/size obligations. This8/10 proposal cannot produce full E06 PASS.

No change to vendor-independent Option B, accepted no-FS baseline risk, parallel-device authority, Q01/Q08/Q13/Q15/Q27 blockers, canonical question/experiment IDs, production/SDK gates or existing normative decisions is proposed. No new NIP or kind is allocated. Routine technical source/config choices remain for the coordinator; this proposal creates no new Product Owner questionnaire.

Source boundaries: [canonical E06](../../research/required-experiments.md), [R05](../../rfcs/R05-attachment-profiles.md), [ADR0001](../../../adr/0001-transport-selection.md), [transport prerequisite policy](../transport-sub-evidence-prerequisite-v1.md), and the immutable evidence anchors above. Independent proposal review remains pending; the author does not approve this design's security.

Revision2026-10-19: the initial proposal is preserved under `../evidence/invoice-authenticated-carrier/e06-relay-metadata-plan-history/initial-plan.md`. Architect dependency audit `ARCH-E06-8X10-RECOVERY-DEPENDENCY-AUDIT-20261019` identifies the former recovery PASS edge as an unnecessary sequencing constraint. Independent QA/security review of this revised planning boundary remains required; no execution is released.
