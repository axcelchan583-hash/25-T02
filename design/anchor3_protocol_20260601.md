# T02 Anchor 3 Protocol: A Value-Conditions Map for Decision-Focused Congestion Analytics

Date: 2026-06-01

Selected direction (owner decision, 2026-06-01): Anchor 3 from
`management_framing_20260601.md` — the value-of-analytics contingency map, with
routing as the transparent operating decision.

## 0. One-Sentence Thesis

> Decision-focused congestion forecasting does not uniformly beat
> accuracy-focused forecasting on realized operating cost; the value gap is
> systematically heterogeneous across congestion, network, and predictability
> regimes, and that structure yields an operator decision rule for *when* the
> sophisticated analytics is worth its cost.

The 2025–2026 collision papers are the **baseline being audited**, not
competitors to beat. The contribution is the *shape and rule*, not a win.

## 1. Managerial Research Question and Hypotheses

RQ: For congestion-coupled operating decisions, how much does the training
objective of the forecast (accuracy- vs decision-focused) change the *realized*
operating cost, and under what conditions is the change large enough to justify
the added analytics cost?

- H1 (heterogeneity): the realized value gap is non-constant across regimes
  (this is the paper's success condition).
- H2 (direction): the gap concentrates where tail risk is predictable and
  routes traverse bottleneck links (to be confirmed, not assumed).
- H3 (actionable threshold): there exists a measurable regime signature an
  operator can compute ex-ante that predicts whether the gap is worth it.

If H1 fails (gap uniform), there is no management paper — route to stop.

## 2. The Central Estimand

Define the **Value of Decision-Focused Analytics (VoDFA)** on a task `i`:

```text
VoDFA_i = ( RealizedCost(policy_acc, i) - RealizedCost(policy_dfl, i) )
          / RealizedCost(policy_acc, i)
```

- `RealizedCost` uses the *realized* (ground-truth, out-of-sample) congestion,
  not the forecast — this is what makes it a value measurement, not a
  self-fulfilling prediction score.
- `policy_acc`: route chosen by the accuracy-trained forecaster + the same
  optimizer.
- `policy_dfl`: route chosen by the decision-focused / probabilistic forecaster
  + the same optimizer.
- Same base model family and capacity for both; only the training objective
  differs, so VoDFA is attributable to the objective, not to model size.

The paper studies the *distribution and conditioning* of VoDFA, not its mean.

## 3. Operating Decision (kept transparent)

- Task: choose route `r` from a small candidate set `R(o,d,t)` (3–5 routes).
- Operating cost: `travel_time + lambda * late_penalty + gamma * CVaR_90(delay)`.
- This is deliberately the textbook routing decision — its familiarity is a
  feature, because the contribution is the value map, not the optimizer.

## 4. Conditioning Dimensions (the contingency axes)

Each task is tagged with ex-ante-computable regime features, so VoDFA can be
sliced and a rule learned:

1. Tail severity / predictability: how heavy and how forecastable the link delay
   tail is (e.g. realized 90th/50th ratio; seasonal-vs-residual tail share).
2. Network position: whether candidate routes share a bottleneck link
   (betweenness / load concentration of the route set).
3. Route-set competition: how close the candidate routes are in expected cost
   (when routes are far apart, no forecast changes the argmax → expect VoDFA≈0).
4. Forecast horizon: 15 / 30 / 60 min.
5. Demand/OD structure: corridor vs cross-network OD, peak vs off-peak.

Hypothesis to test, not assume: VoDFA is near zero when route-set competition is
low (axis 3) regardless of tail severity — i.e. the value of better analytics is
gated by *decision sensitivity*, not just prediction difficulty. If true, that is
a clean, non-obvious managerial message (invest in analytics where decisions are
close, not where prediction is hard).

## 5. Policies / Baselines (base model fixed)

1. `acc-point`: accuracy-trained point forecast → expected-cost route.
2. `acc-prob`: accuracy-trained probabilistic/quantile forecast → CVaR route.
3. `dfl`: decision-focused-trained forecast → CVaR route.
4. Reference: oracle (realized-cost) route, for regret normalization.

No neural backbone before a CPU gate passes; LightGBM/quantile + a simple
graph-lag forecaster are enough to measure VoDFA structure.

## 6. Data

- Public road-network speed (PeMS / TraffiDent / XTraffic), Jan–Mar.
- Severe-congestion / delay tails from node-specific low-speed thresholds.
- Candidate routes from the road graph adjacency / distance.
- OD tasks sampled under **multiple schemes** (corridor, random, POI-pair) and
  reported separately, so no result hinges on one arbitrary sampling scheme.

## 7. Kill-Test and Go/No-Go

Run only the VoDFA measurement, sliced by the axes in §4.

GO (a management paper exists) requires **all** of:

- H1 holds: VoDFA is statistically and economically heterogeneous across regimes
  (not uniform);
- the heterogeneity is **stable across the OD sampling schemes** (§6);
- at least one **non-obvious, actionable** finding survives — a regime signature
  (e.g. decision-sensitivity gating in §4) that an operator can compute ex-ante
  and that predicts VoDFA better than the naive "heavier tail ⇒ more value"
  heuristic.

NO-GO (→ Crack 3, stop the branch) if any of:

- VoDFA ≈ 0 everywhere (nothing to manage);
- VoDFA uniformly large and flat (just the CS papers' result, no management
  insight);
- heterogeneity exists but is entirely explained by the obvious "heavier tail ⇒
  more value" with no actionable ex-ante threshold;
- the structure flips sign across OD sampling schemes (artifact, not a rule).

## 8. Managerial Deliverable (what ships if GO)

- A VoDFA contingency map over the §4 axes.
- An operator decision rule: an ex-ante regime signature that says "use
  decision-focused analytics here; accuracy-focused is sufficient and cheaper
  there," with the realized-cost saving quantified.
- Positioning: value/conditions audit of decision-focused analytics, in the
  prescriptive-analytics / value-of-information tradition — not a new predictor.

## 9. Immediate Next Action

1. Assemble Jan–Mar public speed data and the road graph (kill-test input).
2. Build `acc-point`, `acc-prob`, `dfl` on a shared base; compute VoDFA on a
   first OD scheme.
3. Slice VoDFA by §4 axes; check H1 + decision-sensitivity gating.
4. Only if §7 GO holds, expand schemes and write the management paper; otherwise
   record the null and stop.

## 10. Anchors To Verify Before Writing

- Bertsimas & Kallus, From Predictive to Prescriptive Analytics
  (Management Science) — positioning anchor.
- Value-of-information / forecast-value in OM — value-measurement framing.
- Decision-focused / predict-then-optimize in management/OR venues — to confirm
  a value-conditions audit is timely, not derivative.
