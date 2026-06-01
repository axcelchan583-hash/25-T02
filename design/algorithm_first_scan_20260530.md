# Algorithm-First Scan for T02 / Management-Facing Traffic Forecasting

Date: 2026-05-30

## 0. Verdict

If we start from recent computer-science conference algorithms and then adapt them to a management problem, the best first family is:

> Contextual optimization / decision-focused learning / predict-then-optimize under limited or bandit feedback.

This is a better seed than "another traffic foundation model" because it directly converts forecasts into decisions. It can be adapted to routing, EV charging, fleet dispatch, inventory, pricing, promotion allocation, or emergency response.

For T02, the recommended algorithm seed is:

> Decision-focused severe-congestion forecasting for reliable routing / EV charging-route assignment, trained or fine-tuned by downstream route or charging-regret rather than MAE.

## 1. Forced Ranking of Recent Algorithm Families

| Rank | Algorithm family | Recent CS anchor | Why it fits management | Fit to T02 | Risk |
| --- | --- | --- | --- | --- | --- |
| 1 | Contextual optimization / decision-focused learning with bandit or limited feedback | NeurIPS 2024 contextual linear optimization with bandit feedback; AAAI 2025 decision-focused fine-tuning; NeurIPS 2025 dual-guided DFL | Directly optimizes decisions, not prediction accuracy | Excellent | Need a credible decision task and regret metric |
| 2 | Robust / risk-sensitive neural optimization for routing under uncertainty | NeurIPS 2024 robust routing under uncertain travel times | Tail risk, route regret, CVaR, late delivery all map to operations | Excellent | Can become OR/algorithm paper if traffic forecasting is secondary |
| 3 | Spatiotemporal foundation-model adaptation | KDD 2024 UniST / UrbanGPT; OpenCity; KDD 2025 ST foundation model tutorial | Good for representation / transfer / low-data settings | Medium | Easy to become "foundation model predicts better" without management novelty |
| 4 | Causal ML for panel / interference / heterogeneity | ICML 2025 hetero DiD meta-learner; ICML 2025 DML under shared-state interference; CausalPFN | Good for targeting, policy allocation, treatment effects | Medium | Moves away from traffic prediction into causal design; identification burden high |
| 5 | Risk-sensitive / conservative offline RL | ICML 2024 risk-sensitive offline RL; ICML 2025 zero-shot offline RL | Good for sequential dispatch / pricing / inventory | Medium-Low | Needs logged decisions or simulator; too heavy for first gate |
| 6 | Conformal / uncertainty calibration for downstream optimization | NeurIPS 2024 conformal / robust optimization papers | Useful component for service-level guarantees | Medium | Not enough as headline |

## 2. Why Rank 1 Is Best

The core management problem is rarely:

> Can we predict traffic more accurately?

It is usually:

> Does the prediction improve a route, dispatch, charging, inventory, pricing, or allocation decision?

Decision-focused learning matches this perfectly. It trains or fine-tunes a predictor according to the quality of the decision produced by a downstream optimizer.

For T02:

- Prediction target: severe-congestion probability / travel-time distribution.
- Decision: route choice, EV charging-station assignment, dispatch buffer, or service commitment.
- Loss: realized route regret, 90th-percentile delay, CVaR cost, late-arrival penalty, or charging generalized cost.

This makes the algorithmic contribution:

> A scalable decision-focused fine-tuning layer for probabilistic traffic forecasts, where the forecast is optimized for route or charging regret under congestion uncertainty.

That is more defensible than a new GNN / Transformer / Mamba backbone.

## 3. Concrete T02 Translation

### Option A: Reliable Routing

Research question:

> Can decision-focused fine-tuning of severe-congestion forecasts reduce route-level delay regret compared with accuracy-focused forecasts?

Decision:

- choose route `r` from candidate route set `R(o,d,t)`;
- minimize realized cost:

```text
cost = travel time + lambda * late penalty + gamma * CVaR_90(delay)
```

Algorithm:

1. Train a baseline traffic forecaster for link speeds or congestion states.
2. Build route-level predicted costs from link-level forecasts.
3. Choose the route by an optimizer.
4. Fine-tune the forecast model with decision-focused loss or a scalable surrogate.
5. Evaluate on realized route regret.

Contribution:

- The forecast is no longer judged by MAE alone.
- Errors on links that do not affect the chosen route matter less.
- Errors on bottleneck links matter more.

Gate:

- Continue only if route regret or 90th-percentile delay improves by at least 3-5% over point-forecast routing and accuracy-trained probabilistic routing.

### Option B: EV Charging-Route Assignment

Research question:

> Can decision-focused congestion forecasting improve EV charging-station assignment under travel-time and queue uncertainty?

Decision:

- choose station `s` and route `r`;
- minimize generalized charging trip cost:

```text
cost = route travel time + expected charging wait + price + reliability penalty
```

Algorithm:

- same DFL/PtO core as Option A;
- add station-level queue or waiting-time proxy;
- train the predictor toward charging-assignment regret.

Why stronger than generic routing:

- more novel management setting;
- traffic and energy system are coupled;
- charging station access risk makes congestion forecasts economically meaningful.

Gate:

- Continue only if generalized cost or high-percentile waiting/travel cost improves by at least 3-5%.

## 4. Why Not Start With Foundation Models

Spatiotemporal foundation models are current and important, but they are not the best algorithm seed for a management paper by themselves.

Problem:

- "Use UniST / OpenCity / UrbanGPT to forecast traffic" still sounds like a prediction paper.
- The novelty can be swallowed by CS benchmarks.
- Management journals will ask what decision changes.

Better use:

- Use a foundation model as the base forecaster.
- Put decision-focused fine-tuning or contextual optimization on top.
- Claim the contribution at the predict-then-optimize layer, not at the backbone layer.

## 5. Why Not Start With Causal ML

Causal ML is attractive for management, but it changes the project away from traffic prediction.

It becomes:

- effect of congestion policy;
- effect of mobility shock;
- treatment targeting;
- interference-aware policy evaluation.

That may be a good separate project, but it is not the cleanest continuation of T02 unless we have a strong treatment and outcome.

## 6. One-Week Smoke Test

### Data

- Use existing January-March 2023 TraffiDent / XTraffic speed data.
- Construct severe-congestion labels from node-specific low-speed thresholds.
- Build candidate routes using graph distance or adjacency from the available road network files.

### Baselines

1. Historical route risk.
2. Accuracy-trained traffic forecaster.
3. Probabilistic / quantile forecaster.
4. Risk-aware route choice using the same forecast.
5. Decision-focused fine-tuned route choice.

### Metrics

Prediction metrics:

- top-K severe-congestion recall;
- pinball loss;
- interval score.

Decision metrics:

- realized route regret;
- late-arrival probability;
- realized 90th-percentile delay;
- CVaR delay.

### Stop Rule

Stop if:

- decision-focused fine-tuning does not beat accuracy-trained forecasting on realized route regret by at least 3%;
- gains occur only in MAE/RMSE but not route-level metrics;
- the route / charging task is too synthetic to defend;
- the result depends on one arbitrary OD sampling scheme.

## 7. Literature Anchors Checked

- NeurIPS 2024: Contextual Linear Optimization with Bandit Feedback.
- AAAI 2025: Decision-Focused Fine-Tuning for Smarter Predict-Then-Optimize with Limited Data.
- NeurIPS 2025 workshop / arXiv 2025: A Dual Perspective on Decision-Focused Learning.
- NeurIPS 2024: Neural Combinatorial Optimization for Robust Routing Problem with Uncertain Travel Times.
- KDD 2024: UniST and UrbanGPT as spatiotemporal foundation model anchors.
- ACM TIST 2025: OpenCity as traffic foundation model anchor.
- ICML 2025: heterogeneous DiD meta-learner and DML under shared-state interference as causal ML alternatives.

## 8. Current Recommendation

Proceed with an algorithm-first T02 v2 around:

> Decision-focused probabilistic severe-congestion forecasting for reliable routing and EV charging-route assignment.

Use the recent DFL / contextual optimization papers as the algorithmic spine.

Use spatiotemporal foundation models only as a base predictor or later extension.

Do not commit to causal ML unless the research question changes away from traffic prediction.
