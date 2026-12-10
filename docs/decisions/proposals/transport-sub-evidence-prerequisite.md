# Transport sub-evidence prerequisite for isolated E04/E06 candidates

Date: 2026-10-18. **PROPOSED_UNADOPTED — technical experimental prerequisite only.**
This document proposes a decision; it applies no amendment, changes no enforcement and authorizes no execution. All historical decisions, sources, experiment results and blocker classifications remain unchanged.

## Problem and proposed decision

The [canonical experiment plan](../../research/required-experiments.md#execution-order-and-dependencies), [validation summary](../../research/experimental-validation-summary.md) and [actual QA disposition](../../../experiments/results/qa-review.md#final-status-discipline-at-follow-up) require E02 PASS before E04/E06. Historical E02 remains **PARTIAL: 22 passing checks, ordinary-client rendering control unexecuted**. Its successful process exit is not full PASS; independent review of its results/source is not a recorded independent complete 22-check rerun. No historical evidence is rewritten here.

Propose allowing **separately accepted current-source E02 transport sub-evidence** to satisfy only the E02 prerequisite of a specifically named isolated E04 or E06 candidate. This is not `PARTIAL == PASS`, a new canonical experiment ID, or a general exemption for every E02-dependent experiment. E08–E15 dependencies and all other gates stay unchanged.

Ordinary-client inability to interpret NBDP business semantics is not an NBDP conformance failure. Missing UI/rendering observations nevertheless remain missing: this proposal establishes no safe rendering, field retention, ecosystem compatibility or ordinary-client producer/consumer support. Browser/Android lab expansion is outside this proposal. A demonstrated destructive or unsafe compatibility behavior must be retained and assessed; it cannot be dismissed merely as semantic ignorance.

## Required current transport evidence

All rows are mandatory before the substitute prerequisite can be accepted; none is supplied by this proposal or by codec unit success alone.

| Requirement | Evidence needed for the exact dependent candidate |
| --- | --- |
| E01 provenance | Accepted crypto/full-chain validation for the exact current transport sources, dependencies and profile. Historical PASS140 and later narrowly scoped remediations cannot be pooled into an invented latest-source full-suite PASS. Changed relevant inputs require fresh applicable validation or an explicit independently reviewed coverage/lineage justification. |
| Independent implementations | Separately authored JS and Rust producers/consumers, with pinned actual library/build/runtime sources and no shared parser/crypto implementation for the property claimed independent. Record raw requests, full outputs and actual commands/exits. |
| Carrier and both relays | Bidirectional exchange through each of the pinned isolated strfry and nostr-rs-relay builds/configurations. Publish and retrieve actual wire events; relay OK alone is insufficient. Preserve one canonical rumor across peer/archive wraps and compare exact recovered content bytes, operation subject, sender, intended recipient and context. |
| Authentication before body use | Full outer/seal/rumor validation, role-specific routing and expected peer/context checks precede application interpretation. Include bad signature/ID, author/routing/context and archive-role controls with stage/effect evidence. Neither decryption nor a matching supplied key string substitutes for authentication. |
| Exact application candidate | Bind the new delivery/receipt codec and serializer to the authenticated carrier. Both independent sides must produce and consume the same candidate body/whole subject, including original A→B receipt subject and supplied D/F references. Old NBDP/experiment's 22 checks do not automatically cover the new [invoice draft](../../requirements/invoice-delivery-wire-proposal.md). This does not prove file bytes or receipt durability. |
| Refusal and no effects | Ordinary chat, foreign/disabled discriminator, unsupported version/required features, malformed recognized content and unmatched archive cases have the frozen non-dispatch/refusal behavior. Sender copies create no incoming effect. Retain scoped actual effect observations; a codec's exclusion declaration alone is not instrumentation proof. |
| Actual acceptance | Frozen oracle and raw evidence, natural successful completion, no skipped mandatory transport path, source/fixture integrity, actual separate QA repeat of this newly selected scope and independent security acceptance. Record reviewer scope accurately. Missing environments, failures or incomplete capture cannot become accepted sub-evidence. |

Historical E02 evidence remains useful for its exact frozen candidate. Reuse requires explicit pin/scope correspondence; it is not a waiver of the current-source rows above. New transport checks are contributions to a bounded evidence package, not a claim that historical E02's unexecuted control ran.

## Preserved E04/E06 obligations

For E04, retain the frozen serializer/limits, both deployments' complete nested inputs and full publication frames, UTF8/tag/manifest boundaries, below/equal/above proposed limits, actual relay caps, bounded hostile-input refusal and reproducible CPU/memory/latency measurements. Codec size checks or L0–L2 storage tests do not establish these results. No 16 KiB operational budget is adopted by this prerequisite decision.

For E06, retain E01 and accepted source-relevant E05 evidence; freeze the exact reviewed attachment byte/encoding/correlation profile. Require independent producers/consumers, actual kind15 metadata, both directions, same-snapshot encrypted count/hash → AEAD → original count/hash, and exact whole-original recovery. Retain received-metadata/key/nonce/tag/hash/count negatives, orphan/missing/reordered/conflicting files, duplicate/fresh-wrap/archive behavior, immutable ciphertext retry and no unsafe thumbnail/nonce reuse. Ordinary-client compatibility stays separately reported, never assumed from candidate agreement. Q08/Q27 remain BLOCKER.

Candidate bytes may remain experimental without normative adoption. Neither this prerequisite nor a successful run closes G0/G1/G2/G3, Q01/Q08/Q13/Q15/Q27, H7/R10 availability, authority/revocation/parallel-device questions, or production/SDK gates. No new kind/NIP, custom crypto, real data or company authority is introduced.

## Future enforcement and rejection contract

If adopted later, create a **new explicitly selected versioned prerequisite gate**, local policy label `transport-sub-evidence-v1`, plus an adoption record and separate candidate manifests/results. Preserve the historical `experiments/shared/run.mjs`, canonical plan text and E01–E06 result JSON/Markdown byte-for-byte. An adopted overlay must identify the canonical dependency edge it qualifies; it must not pretend that the historical runner now permits execution. No `--ignore-prerequisites`, environment bypass, synthetic PASS file or patched result is acceptable.

The future gate must require: its adopted policy/version and review records; exact target E04 or E06; candidate/profile/schema/serializer and transitive source/lock/build/binary/fixture pins; relay binaries/configuration; accepted transport evidence and E01 provenance; and E05/profile evidence for E06. Referenced acceptance records must carry exact evidence hashes, actual reviewer identities/scope and limitations. The gate must compare those pins with the selected execution inputs before importing or invoking any dependent test module. A policy is permission to attempt a reviewed run, not proof of its result.

Reject before dependent execution for an unadopted/unknown policy, unsupported target, absent/stale/mismatching pins, unavailable independent path/relay, missing actual review/repeat, failed/skipped/incomplete mandatory evidence, unresolved relevant contradiction, or a dependent scope wider than the accepted profile. Emit a separate NOT_EXECUTED record with the precise reason and zero dependent checks; keep raw gate failures. A historical result must never be overwritten. Source preparation, offline builds, network activation and primary/QA execution each need their bounded reviewed release under existing delegated authority; adopting the policy alone starts none of them.

Before release, independent QA/security must review the new gate source and a frozen refusal matrix, including stale source/binary/fixture/configuration, changed codec/profile, forged or missing acceptance reference, absent E05, wrong target and unadopted policy. Exercise those gate controls only after separate authorization. No alternate launcher may import an equivalent full E04/E06 workload before this gate; relabeling it “local” or “prototype” does not remove its dependency.

## Authority and next decision

The owner's ordinary-client principle and instruction to continue under broad routine delegation are recorded in [current state](../../PROJECT_STATE.md); [PO-001–PO-006](../PRODUCT_OWNER_DECISIONS_2026-10-11.md) conditionally approve Option B and isolated E01–E06 engineering. These authorize preparing and independently reviewing this technical proposal, not silently treating the existing prerequisite as satisfied. [ADR 0001](../../../adr/0001-transport-selection.md), the [risk register](../../research/architecture-risk-register.md) and approved parallel-device scope remain binding.

**Recommendation:** after actual architecture, QA and security acceptance of the exact proposal, the coordinator may record adoption of this purely experimental prerequisite change under the existing delegated technical authority, without another Product Owner question. Adoption must explicitly state the narrow edge/scope, preserved unknown compatibility, accepted evidence conditions and unchanged architectural/blocker limits. Gate/source/runtime releases then follow sequentially. Review acceptance and this recommendation are not adoption; this file remains PROPOSED_UNADOPTED.

A new Product Owner decision is necessary only if the concrete follow-up instead changes the approved product/risk scope: for example, claims ordinary-client compatibility without evidence, accepts a demonstrated harmful incompatibility to support those clients, changes carrier/architecture or parallel authority, or requests production/SDK/new-kind scope. None is requested here. Remaining work is technical: freeze the exact current transport candidate and independent evidence/oracles; accept this proposal explicitly; review the versioned enforcement package; then release the required current-source checks before dependent E04/E06 execution. No new product questionnaire or browser lab is a prerequisite to that bounded sequence.
