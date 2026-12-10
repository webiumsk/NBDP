# NBDP roadmap

Updated 2026-12-08 with the coordinator handoff. The previous roadmap text is preserved
byte-for-byte as local, unpublished history file `docs/ROADMAP.history-20261208-r7.md` (SHA-256
`bc045c13e6314602868e1064d92d31a09d47d0694858f0a0ce7eca9adcf23f17`). Current facts and the
authority behind each item are in the [project state](PROJECT_STATE.md).

## Milestones

| # | Milestone | Status |
| --- | --- | --- |
| M1 | Research, ADR 0001 and Product Owner decisions PO-001–PO-006 | Done (initial commits and PR #1) |
| M2 | Canonical experiments E01, E03, E05 | PASS (PR #1) |
| M3 | RFC candidates R01–R08, provisional reviews, R03 laboratory clause parts | Drafted 2026-10-15/17; included in the handoff PR |
| M4 | Invoice and credit-note delivery requirements; G0 assessment target B selected | Design input reviewed 2026-10-17; included in the handoff PR |
| M5 | Transport evidence gate: E02 complete, E04 and E06 executed | **Stalled**: E02 ordinary-client control paused; E04/E06 full matrices incomplete |
| M6 | G0: threat model, permitted-use suitability, Q01 | Open; target selected only |
| M7 | G1: normative RFC contracts with independent security review | Not started |
| M8 | G2 evidence beyond E01–E06 (E07–E15) for Q13/Q15 and privacy/storage gates | Not started |
| M9 | G3: SDK implementation authorization | Not authorized |

## Decision required: E02 ordinary-client control

The canonical E02 plan requires an observation of how an existing ordinary chat client
(pinned Amethyst) renders NBDP kind 14 fixtures and whether it retains content and private
tags. That observation has not been obtained after six weeks and more than twenty attempts;
see the [project state](PROJECT_STATE.md#e02-ordinary-client-control-paused-decision-required).

What depends on it:

- **Canonical E02 PASS**, and with it the carrier questions Q06, Q07, Q09 and Q24.
- **E08, E09, E10, E13, E14 and E15**, which list E02 as a dependency. The existing
  `transport-sub-evidence-v1` policy grants them nothing.
- **Not E04 and E06 by themselves.** E04 does not use Amethyst. E06 uses it only as an
  optional, separately reported compatibility control. Under `transport-sub-evidence-v1`
  named E04/E06 candidates may already satisfy their E02 edge with accepted current-source
  transport sub-evidence, and scoped overlays were accepted that way in late October. Their
  full matrices stalled on their own gaps, not on Amethyst.

The options below are for the Product Owner. The coordinator does not select one, and none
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

1. **Now:** Product Owner reviews the handoff PR (specification core, 64 files). No merge
   without approval.
2. **After the E02 decision**, each item below still needs Product Owner task selection:
   - Option 1: rebuild the Rust adapter, re-establish current-source E01/E02 transport
     sub-evidence, then close the recorded E04 gaps (actual relay caps, broader fixtures,
     resource ceilings) before returning to E06.
   - Option 2: free disk, confirm the `/tmp` assets, write the control procedure and
     acceptance checks, obtain independent review, then run within the agreed budget.
3. **Independent of E02, subject to task selection:** G1 review preparation for R01, R02,
   R06, R07 and R08; reconciliation of the invoice delivery wire proposal with the R03
   laboratory clause parts; G0 threat-model work for target B; and one open review
   finding on the [invoice approval proposal](requirements/invoice-approval-proposal.md):
   while a decision node waits for a missing parent, the text does not say whether only
   that node or the whole subject/action projection is held. Scenario IC-16 specifies that
   the node itself stays pending until its dependency is qualified, but not what the
   subject/action projection shows during that interval. Both files are hash-pinned
   reviewed inputs, so the correction needs architect authorship and independent
   QA/security review.
4. **Housekeeping decision:** disposition of the local-only evidence sets (about 3.1 GiB)
   and of the system-disk shortage.

## Unchanged gates

Q01, Q08, Q13, Q15 and Q27 remain BLOCKER. Option B (transport architecture) remains
conditionally approved, direction only. No production SDK, deployment, real user data,
production keys, automatic merge, new NIP or new event kind. R03 laboratory clause parts
are local experimental contracts, not G1 approval.
