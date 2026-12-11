# NBDP roadmap

Updated 2026-12-10 after the Product Owner's E02 decision. The previous roadmap text is preserved
byte-for-byte as local, unpublished history file `docs/ROADMAP.history-20261208-r7.md` (SHA-256
`bc045c13e6314602868e1064d92d31a09d47d0694858f0a0ce7eca9adcf23f17`). Current facts and the
authority behind each item are in the [project state](PROJECT_STATE.md).

## Milestones

| # | Milestone | Status |
| --- | --- | --- |
| M1 | Research, ADR 0001 and Product Owner decisions PO-001–PO-006 | Done (initial commits and PR #1) |
| M2 | Canonical experiments E01, E03, E05 | PASS (PR #1) |
| M3 | RFC candidates R01–R08, provisional reviews, R03 laboratory clause parts | Drafted 2026-10-15/17; published by PR #5 |
| M4 | Invoice and credit-note delivery requirements; G0 assessment target B selected | Design input reviewed 2026-10-17; published by PR #5 |
| M5 | Transport evidence gate: E02 complete, E04 and E06 executed | **Active under option 1**: E02 ordinary-client control parked, E02 stays PARTIAL; E04 then E06 full matrices under `transport-sub-evidence-v1` |
| M6 | G0: threat model, permitted-use suitability, Q01 | Open; target selected only |
| M7 | G1: normative RFC contracts with independent security review | Not started |
| M8 | G2 evidence beyond E01–E06 (E07–E15) for Q13/Q15 and privacy/storage gates | Not started |
| M9 | G3: SDK implementation authorization | Not authorized |

## Decision: E02 ordinary-client control

The canonical E02 plan requires an observation of how an existing ordinary chat client
(pinned Amethyst) renders NBDP kind 14 fixtures and whether it retains content and private
tags. That observation has not been obtained after six weeks and more than twenty attempts;
see the [project state](PROJECT_STATE.md#e02-ordinary-client-control-parked-by-product-owner-decision).

**Product Owner decision, 2026-12-10: option 1.** The text below is kept as the record of
what was presented.

What depends on it:

- **Canonical E02 PASS**, and with it the carrier questions Q06, Q07, Q09 and Q24.
- **E08, E09, E10, E13, E14 and E15**, which list E02 as a dependency. The existing
  `transport-sub-evidence-v1` policy grants them nothing.
- **Not E04 and E06 by themselves.** E04 does not use Amethyst. E06 uses it only as an
  optional, separately reported compatibility control. Under `transport-sub-evidence-v1`
  named E04/E06 candidates may already satisfy their E02 edge with accepted current-source
  transport sub-evidence, and scoped overlays were accepted that way in late October. Their
  full matrices stalled on their own gaps, not on Amethyst.

The options were for the Product Owner. The coordinator did not select one, and none
turns PARTIAL into PASS by relabeling.

| Option | What it means | Cost and risk |
| --- | --- | --- |
| **1 — park the control, finish E04/E06 under the existing policy** | E02 stays PARTIAL and the ordinary-client observation stays an open, tracked item. Effort moves to the E04 and E06 full matrices under `transport-sub-evidence-v1`, keeping every technical condition of that policy: current-source E01 provenance, an independent QA repeat, a versioned fail-closed gate and no launcher bypass. The canonical runner keeps refusing E04/E06; results are overlay evidence until E02 passes. | No scope revision is needed. Q06/Q07/Q09/Q24 stay open on ordinary-client compatibility and E08–E15 stay gated. If the control later shows harmful kind 14 behaviour, E04/E06 measurements on that carrier may need redoing. The E04/E06 matrices have their own unresolved gaps and unknown effort. |
| **2 — one simplified, time-boxed control** | Replace the guard, lease and export-helper stack with a plain procedure: isolated emulator, one local relay, pinned Amethyst, fixtures published after login, screenshots plus the client's own raw-JSON copy compared with the frozen rumor. The procedure, its acceptance checks and a fixed attempt budget are reviewed by independent QA/security before the first run. It must state whether the previous completion criteria (two roles, five client exports, current primary 22) are kept or reduced, and it must keep network egress isolation; a relay setting alone does not prove isolation. | Needs about 8 GiB free disk and the volatile `/tmp` assets. In eight of the last ten attempts the first recorded terminal condition was raised by the guard and fixture stack this option removes. The project state records only those first observed conditions; their causes are unresolved, so removing the stack is not known to remove them. No attempt has reached fixture rendering, so the UI path beyond relay setup is untested. Custody evidence would be weaker than the previous method aimed for. E02 can be re-run for PASS only if independent QA/security accept that the simplified control meets the canonical criterion. |
| 3 — continue the previous method | Another guard/consumer generation and another attempt. | The loop has not converged in ten consecutive attempts and each iteration costs a full re-qualification. |

Options 1 and 2 are compatible. **Coordinator recommendation: 1 now, 2 as a separate
bounded item afterwards; not 3.** This recommendation is the coordinator's opinion at
handoff. It has no recorded architect or security review, which the project rules require
before a material protocol or security change is adopted.

A stronger variant, removing E02 from the canonical E04/E06 dependencies altogether, is not
proposed: it would replace reviewed technical conditions with a scope waiver.

## Next bounded work

### E04 under option 1

A read-only coordinator inventory on 2026-12-10 (not independently reviewed) found that
finishing E04 is more than closing the gaps listed in October:

- The accepted E04 overlay of 2026-10-18 (`E04/invoice-carrier-frame-v1`, frozen-consumer
  PARTIAL) was a local run on the invoice-carrier candidate with **no relay involved**. The
  canonical harness `experiments/e04-frame-limits/test.mjs` has never run and targets the
  older `NBDP/experiment` candidate.
- Its prerequisite chain cannot be re-admitted as it stands. Both Rust binaries, the Rust
  toolchain, the Cargo cache and both relay images are gone, and the v1 prerequisite gate
  pins them. Candidate sources, frozen fixtures, the JS side and the pinned Node and Python
  interpreters are intact.
- The recorded peak-memory values are unusable: every process in a run reports the same
  figure.
- The recorded byte data shows that the 8192-byte content limit and the 16,384-byte frame
  guard are inconsistent: content between 6144 and 7168 bytes already produces frames that
  the consumers refuse. Neither limit is an adopted budget.
- The E04 harness, the carrier sources and their evidence exist only as one local,
  unversioned copy.

Ordered steps. None touches a canonical record; canonical E04 stays NOT EXECUTED and its
results stay overlay evidence until E02 passes. Steps 1, 3 and later builds need network
access. Implementers do not approve their own security findings; every runtime step has a
primary run and an independent QA repeat.

| # | Step | Done when |
| --- | --- | --- |
| 0 | Product Owner confirms network use for builds; back up the local-only E04 assets | Confirmation recorded; backup verified by hash |
| 1 | Rebuild the Rust adapter from the invoice-carrier sources with Rust 1.90.0 and the locked dependencies, in a durable path | Build exits 0, lock file unchanged, binary and image digests recorded, provenance reviewed |
| 2 | Current-source E01 (legacy 140) on the rebuilt binary | 140/140 in primary and QA runs, accepted for the new pins |
| 3 | Rebuild both relay images; decide stock or close-flush-patched rs-relay | Image identities recorded; the lab's close control passes or its change is reviewed |
| 4 | Re-establish carrier transport sub-evidence on the new pins (consumer, handler, two-relay exchange) | Same counts as October with 0 failures, primary and QA equal |
| 5 | Prerequisite gate v2 with a new closure in durable paths and a refusal matrix | Every negative refuses before any target import; independently accepted |
| 6 | Freeze the E04 v2 matrix: relay caps, NIP-44 length boundary, Unicode, tag and multifile scope, hostile input, resource method | Every canonical E04 step has a named case or a reviewed deferral |
| 7 | Implement the v2 harness beside v1 | Source and admission controls accepted with no workload launched |
| 8 | Materialize, freeze and execute the local matrix | 0 unexpected failures, primary and QA outputs identical |
| 9 | Relay-cap phase against both relays | Accept/refuse recorded below, at and above each cap; advertised and actual caps compared |
| 10 | Resource run with a valid per-process memory method | Distinct plausible values, repeatable within a stated tolerance |
| 11 | Aggregate independent review | Byte, latency and memory tables accepted as a complete overlay matrix |
| 12 | Proposed limits with rationale | Reviewed proposal; adopting any limit is a Product Owner decision |

Step 6 includes an architect decision on which candidate the full matrix is completed on,
and goes to the Product Owner only if scope is reduced relative to canonical E04. A later
change to the carrier, or a harmful result from a future ordinary-client control, would
require redoing the affected measurements.

### E06

Not started under this decision. E06 does not depend on E04 passing, but it needs steps 1–4
above and its own gate including E05. Its recorded blockers are two failed real LOCAL runs
on an unexplained reply deadline and the unexecuted mandatory negative, order, duplicate,
conflict and revision scope.

### Independent of E02

Each item needs Product Owner task selection unless noted:

- Invoice approval proposal, interim projection rule: corrected on 2026-12-10 at the Product
  Owner's request and accepted by independent QA and security as proposal text only after
  three review rounds; no further task is selected. The accepted rule is fail-closed and
  makes R07 decisions prerequisites of any implementation gate: historical validity of
  decisions after revocation or grant expiry, an authorized release of a held view, and
  ancestor re-delivery. The open items are listed in the
  [requirements index](requirements/README.md).
- G1 review preparation for R01, R02, R06, R07 and R08.
- Reconciliation of the invoice delivery wire proposal with the R03 laboratory clause parts.
- G0 threat-model work for target B.
- Housekeeping: disposition of the local-only evidence sets (about 3.1 GiB).

## Unchanged gates

Q01, Q08, Q13, Q15 and Q27 remain BLOCKER. Option B (transport architecture) remains
conditionally approved, direction only. No production SDK, deployment, real user data,
production keys, automatic merge, new NIP or new event kind. R03 laboratory clause parts
are local experimental contracts, not G1 approval.
