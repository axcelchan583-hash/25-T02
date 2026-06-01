# T02 Design Index

Current working design: `v1.md`.

Version history:

- `v1.md`: first post-T01 traffic-forecasting pivot. It rejects generic severe-congestion forecasting as too crowded and ranks possible coupled systems: EV charging, reliable routing / logistics, active sensing, mobility-on-demand / robotaxi, metro / transit, weather / disruption, and shared bike / micromobility.
- `algorithm_first_scan_20260530.md`: scan of recent CS conference algorithm families suitable for management-facing traffic forecasting. Current recommendation: contextual optimization / decision-focused learning as the algorithmic spine; spatiotemporal foundation models as base predictors only.

Current stop/go summary:

- Continue only if T02 is tied to a concrete decision value test, not just MAE/RMSE.
- Avoid shared-bike-style multimodal fusion as the headline unless it creates a new decision problem.
- Prefer a coupled system where traffic forecasts have direct operational value: charging station queues, reliable routing, sensor placement / active sensing, or fleet rebalancing.
- If proceeding algorithm-first, prioritize decision-focused / predict-then-optimize learning over another standalone forecasting backbone.
