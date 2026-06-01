# T02 Design Index

Current working design: `v1.md`.

Version history:

- `v1.md`: first post-T01 traffic-forecasting pivot. It rejects generic severe-congestion forecasting as too crowded and ranks possible coupled systems: EV charging, reliable routing / logistics, active sensing, mobility-on-demand / robotaxi, metro / transit, weather / disruption, and shared bike / micromobility.
- `algorithm_first_scan_20260530.md`: scan of recent CS conference algorithm families suitable for management-facing traffic forecasting. Current recommendation: contextual optimization / decision-focused learning as the algorithmic spine; spatiotemporal foundation models as base predictors only.
- `premortem_20260601.md`: adversarial pre-mortem + 2026-06-01 literature check. Finding: both headline tracks (reliable/risk-aware routing and EV charging-route/station assignment) are already published in 2025–2026 with the same forecast→optimizer→decision-metric stack, and the method is the textbook DFL shortest-path example. Supersedes the optimistic framing in `v1.md` / `algorithm_first_scan_20260530.md`.
- `management_framing_20260601.md`: pivots the project identity to a management contribution per the owner's constraint ("must be management-leaning"). Reframes from "a better prediction method" (collided) to "the operational value/conditions of congestion-prediction analytics" (open). Anchors it in the prescriptive-analytics / value-of-information stream; gives three managerial anchors and a value-heterogeneity kill-test.
- `anchor3_protocol_20260601.md`: executable protocol for the selected direction (Anchor 3, value-conditions map). Defines the central estimand VoDFA (realized-cost gap between accuracy- and decision-focused policies on a fixed base model), the contingency axes, and a kill-test where heterogeneous + actionable value structure is GO and uniform value is NO-GO (→ stop).

Selected direction (2026-06-01): Anchor 3 — value-conditions map. See `anchor3_protocol_20260601.md`.

Current stop/go summary (updated 2026-06-01):

- The two-track framing (decision-focused congestion forecast for reliable routing / EV charging) is **No-Go as a headline** — it is now a replication, not a discovery. See `premortem_20260601.md` for the collisions.
- Do not write another candidate-ranking doc; the design space has converged and the convergence point is occupied.
- Proceed only via one of the surviving cracks, decided by its kill-test, not by more design:
  - Crack 1: a conditions / negative-result study — when does decision-focused congestion forecasting actually beat accuracy-focused forecasting on realized metrics, and when is the gain an artifact?
  - Crack 2: value-of-information / active sensing under partial observation, evaluated on decision value rather than recall.
  - Crack 3: stop the traffic-forecasting branch (T01→T02 has produced a consistent null signal).
