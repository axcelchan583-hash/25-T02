# T02 Pre-Mortem: The Two-Track Framing Is Already Occupied

Date: 2026-06-01

## 0. Verdict

Stop treating "decision-focused severe-congestion forecasting for reliable
routing / EV charging" as a fresh headline. A literature check on 2026-06-01
shows the exact ingredient stack — spatiotemporal congestion forecast →
risk/queue-aware optimizer → operational decision metric — has already been
published in 2025–2026 for **both** tracks. The contribution the previous
design docs assumed was "fresh" is now a replication, not a discovery.

This document is intentionally adversarial. Its job is to falsify the current
plan before any code or data work is spent on it.

## 1. The Three Structural Problems

### 1.1 The method is the textbook example of decision-focused learning

Shortest path under uncertain travel times is the *flagship* benchmark of the
Smart "Predict, then Optimize" (SPO+) framework and is listed as a standard
benchmark in the DFL survey. "Decision-focused congestion forecasting for
routing" is therefore not a new method on a new problem; it is the canonical
DFL teaching example applied to one more speed dataset.

- Elmachtoub & Grigas, *Smart "Predict, then Optimize"* (Management Science) —
  shortest path with predicted travel times is the headline experiment.
- Mandi et al., *Decision-Focused Learning: Foundations, State of the Art,
  Benchmark and Future Opportunities* (arXiv:2307.13565) — shortest-path with
  predicted edge costs is a standard benchmark.

### 1.2 Public data solves "speed," not "decision"

What is publicly obtainable is **road-network speed** (PeMS / TraffiDent /
XTraffic). What is *not* publicly obtainable is the **decision-side ground
truth** — real delivery orders, real charging sessions, real fleet logs. Every
proposed decision layer (Track A and Track B alike) is therefore semi-synthetic.
The previous docs admit this repeatedly ("reviewers may treat the decision layer
as a demo"), but they defer it with "synthetic first, real data later." There is
no credible "later": the decision-side public data structurally does not exist,
so no amount of method cleverness closes the gap. The project's fate is decided
by data availability, not by the algorithm.

### 1.3 T01 already returned a null on the nearest neighbor

T01 tested the incident route on the same speed data and found no meaningful
lower-tail / interval / warning gain over traffic-only controls. T02's implicit
bet is that swapping incident labels for a decision-focused loss rescues the
result. But the binding constraint — whether this speed data carries enough
predictable, decision-relevant tail signal — is unchanged. The most likely T02
outcome is exactly the stop condition the previous docs wrote themselves:
**gains appear in MAE/RMSE and vanish in realized route/decision metrics.**

## 2. Literature Collisions Found (2026-06-01)

### Track B — reliable / risk-aware routing (already published)

| Work | What it does | Why it collides |
| --- | --- | --- |
| *Resilient Routing: Risk-Aware Dynamic Routing in Smart Logistics via Spatiotemporal Graph Learning* (arXiv:2601.13632, Jan 2026) | GCN+GRU forecasts congestion risk → dynamic edge weights → logistics routing; −19.3% congestion-risk exposure at +2.1% distance | This *is* Track B: ST-GNN congestion forecast + risk-aware routing + logistics + realized risk metric |
| 2024 IoT-sensor framework | −17.6% congestion risk exposure at +2.1% distance | Same congestion-aware routing value proposition |
| *Risk-Aware Vessel Scheduling and Routing with CVaR and LSTM-MSNet Prediction* (2025) | CVaR routing on top of a learned predictor | CVaR-routing-on-forecast already done in an adjacent transport domain |

### Track A — EV charging-route / station assignment (already published)

| Work | What it does | Why it collides |
| --- | --- | --- |
| *Congestion Forecasting for EV Charging Scheduling with Fluid Queues* (arXiv:2605.26970) | Forecasts congestion + fluid-queue uncertainty → uncertainty-aware charging decisions | Almost verbatim Track A core (congestion forecast + charging + queue) |
| *Efficient EV Charging Allocation: Two-Stage Optimization* (arXiv:2603.16202) | Queue-informed congestion metric controls worst-station delay → capacitated assignment | This is the "risk-aware station assignment under traffic uncertainty" contribution |
| EV routing w/ waiting constraints (Nature Sci. Rep. 2025) | Congestion-aware routing that avoids congested stations; claims −31.5% waiting time | Occupies the congestion-aware charging-route niche |

Conclusion: the "coupled system is the fresh hook" premise from `v1.md` no
longer holds. Both candidate hooks are taken, with the same forecast→optimizer→
decision-metric structure and the same headline numbers (single-digit % decision
gains) T02 was hoping to claim.

## 3. Forced Go / No-Go

Under the current framing: **No-Go as a headline contribution.** Continuing
would mean entering 2027 review cycles against 2025–2026 papers that already own
the exact pipeline, while carrying a structurally semi-synthetic decision layer
and a null-result prior from T01.

Proceed *only* if the contribution moves to something the collisions above do
**not** cover. Three surviving cracks, ranked by honesty-adjusted upside:

### Crack 1 — A conditions / negative-result study (most defensible, risky genre)

> Under what data and tail conditions does decision-focused congestion
> forecasting actually beat accuracy-focused forecasting on *realized*
> operational metrics — and when is the reported gain an artifact?

- Turns the project's biggest weakness (likely null decision gains) into the
  thesis, and is consistent with T01's null.
- The collision papers all *assume* the pipeline adds value; none rigorously
  characterize when it does not. That is the open question.
- Risk: negative/conditions results are a hard sell at CS venues; better fit for
  an IS / management or OR venue that values honest decision-value auditing.
- Kill-test: replicate one collision pipeline (e.g. ST-GNN congestion risk →
  CVaR routing) on public speed data; if decision gains are stable and large,
  the "it's often an artifact" thesis dies and so does this crack.

### Crack 2 — Value-of-information / active sensing (least collided here)

> Which sensors / probe vehicles to observe so severe congestion is predicted
> with minimal sensing cost — evaluated by downstream decision value, not recall.

- The 2026 routing/charging collision papers assume full observation. The
  partial-observation / sensor-budget angle was not occupied in this scan.
- `v1.md` already flagged this as "strongest method angle," with the caveat that
  the management story needs to be sensor-placement / VoI, not just recall.
- Kill-test: mask 30–80% of sensors; show active selection beats uncertainty
  sampling on *decision* value (route reliability / charging assignment), not
  just top-K recall, by ≥5 pp under equal budget.

### Crack 3 — Stop the traffic-forecasting branch entirely

- If neither crack survives its kill-test, the honest move is to retire this
  branch rather than ship a known-replication. T01 → T02 has now produced a
  consistent signal that this data + this decision framing does not yield a
  defensible management contribution.

## 4. What NOT To Do Next

- Do **not** write a fourth candidate-ranking document. The design space is
  already converged and the convergence point is now occupied.
- Do **not** build the Track A/B smoke skeleton as a *headline* validation —
  passing its gate only proves you re-derived a published result.
- Do **not** defer the decision-data problem again with "synthetic first." If a
  crack is pursued, its kill-test must be run on the cheapest honest version
  immediately.

## 5. Recommended Single Next Action

Pick one crack and run *only its kill-test* — not the full pipeline:

1. Crack 1: replicate one collision pipeline on public speed data and measure
   whether decision gains are real and stable. The answer decides go/no-go.
2. Crack 2: run the masked-sensor active-selection test against
   uncertainty-sampling on a decision metric.

If the chosen kill-test fails, default to Crack 3 (stop) rather than re-opening
the design space.

## 6. Sources Checked (2026-06-01)

- arXiv:1710.08005 — Elmachtoub & Grigas, Smart "Predict, then Optimize".
- arXiv:2307.13565 — Mandi et al., Decision-Focused Learning survey/benchmark.
- arXiv:2601.13632 — Resilient Routing: Risk-Aware Dynamic Routing in Smart
  Logistics via Spatiotemporal Graph Learning.
- arXiv:2605.26970 — Congestion Forecasting for EV Charging Scheduling with
  Fluid Queues.
- arXiv:2603.16202 — Efficient EV Charging Allocation: Two-Stage Optimization.
- Nature Scientific Reports 2025 — Sustainable EV routing under mobility index
  and waiting constraints.
- Risk-Aware Vessel Scheduling and Routing with CVaR and LSTM-MSNet Prediction
  (2025).
