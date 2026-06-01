# T02 Management Framing: From "Better Prediction" to "Value of Prediction"

Date: 2026-06-01

## 0. Why This Note Exists

Constraint stated by the project owner: the output must be a **management**
contribution (management-leaning venue), not a CS method paper.

That constraint changes the scoring. The 2026-06-01 pre-mortem
(`premortem_20260601.md`) killed the two-track framing *as a CS headline* and
flagged Crack 1 (a conditions / negative-result study) as "defensible but a
risky genre." Under a management lens that judgment flips: characterizing the
**value and conditions** of an analytics intervention is not a risky genre in
management research — it is a recognized, respected one.

## 1. The Reframe

Wrong identity (dead, collided):

> A better decision-focused severe-congestion forecasting method for routing /
> EV charging.

Right identity (open, management):

> The operational value of congestion-prediction analytics: how much does
> forecast quality (accuracy- vs decision-focused) actually improve
> congestion-coupled operating decisions, under what network / tail / demand
> conditions, and what should an operator therefore do?

The 2025–2026 collision papers all *assert* value ("our pipeline cuts realized
risk by 17–31%"). None characterize **when the value exists, when it
disappears, and what the operator should invest in.** That contingency / ROI
question is the management contribution, and it is exactly the question those
papers leave open.

## 2. Why a Management Venue Rewards This

This sits in an established stream, not a fringe one:

- Prescriptive analytics / predict-to-prescribe: Bertsimas & Kallus,
  *From Predictive to Prescriptive Analytics* (Management Science) — turning
  predictions into decisions and asking what the prediction is worth.
- Value of information / forecast value in OM: a long literature on how much
  forecast accuracy is worth to an operating decision, and when accuracy stops
  paying off.
- Decision-focused / predict-then-optimize is now itself appearing in
  management/OR venues, which makes a *contingency audit* of it timely rather
  than derivative.

In these venues a credible "here is the boundary of the value, and the decision
rule that follows" result is a contribution. The earlier "negative results are
hard to sell" caveat was a CS-venue caveat; it does not bind here.

## 3. Three Managerial Anchors (pick one)

The forecasting core is shared; the management identity comes from the decision
context the value is measured against.

### Anchor 1 — Service-level commitment (logistics / emergency)

> How should an operator set delivery-time promises / buffers as a function of
> congestion-forecast quality, and what is the value of better forecasts to the
> realized service level vs buffer cost?

- Management flavor: newsvendor-style service-level / reliability decision.
- Decision variable the operator actually controls: promised time, buffer, route
  reliability target — not just "pick the best route."
- Data: public speed data + transparent synthetic OD/time-window tasks; the
  contribution is the value-conditions map, so semi-synthetic tasks are
  defensible (we are not claiming a deployed system, we are measuring value).
- Managerial deliverable: a buffer/commitment policy and the conditions under
  which forecast investment changes it.

### Anchor 2 — Analytics investment ROI (EV charging operator)

> Should a charging-network operator invest in congestion-aware scheduling /
> routing analytics, and when does it pay back?

- Management flavor: technology / analytics investment decision under
  uncertainty.
- Stronger managerial novelty, higher data risk (needs station-side
  assumptions).
- Managerial deliverable: an ROI / break-even condition for analytics investment
  across congestion regimes.

### Anchor 3 — Value-of-analytics contingency map (no single scenario)

> When does decision-focused congestion forecasting actually beat
> accuracy-focused forecasting on realized operating cost, and when is the gap
> an artifact?

- Management flavor: value-of-information / value-of-analytics study; gives
  operators a rule for *whether* the sophisticated pipeline is worth it.
- Most honest (consistent with the T01 null), least data-dependent, closest to a
  Management Science "value of analytics" paper.
- Managerial deliverable: a contingency map + a go/no-go rule on decision-focused
  analytics.

## 4. Recommendation

Default to **Anchor 3** as the spine, optionally instantiated through Anchor 1
as the concrete decision context (service-level commitment gives the abstract
"value" a managerially legible unit: promised-time reliability vs buffer cost).
Anchor 2 only if charging-side assumptions can be defended.

This keeps the project:

- management-identified (value / ROI / decision rule, not benchmark wins);
- collision-proof (the published pipelines are the *baseline being audited*, not
  the competitor we must beat);
- consistent with T01 (the likely null becomes evidence for the value-boundary
  thesis rather than a failure).

## 5. Kill-Test (same effort either way)

Run *only* the value-measurement, not a new pipeline:

1. Reproduce one published-style pipeline (accuracy-trained forecast →
   risk/CVaR routing) on public speed data as the **baseline operating policy**.
2. Add the decision-focused / probabilistic variant.
3. Measure the *realized operating-cost gap* and slice it by congestion regime,
   network position, and tail severity.

Go/No-Go:

- Go (management paper exists) if the value gap is **non-trivially
  heterogeneous** — large in some regimes, ~0 in others — because then there is
  a real contingency map and decision rule to report.
- No-Go if the gap is uniformly ~0 (nothing to manage) **or** uniformly large
  and stable (then it is just the CS papers' result again, no management
  insight). Either uniform outcome routes to Crack 3 (stop).

Note: a *heterogeneous* value gap is the success condition here — the opposite of
a CS paper, which wants a uniformly large win.

## 6. Management Literature Anchors To Verify

- Bertsimas & Kallus, From Predictive to Prescriptive Analytics
  (Management Science).
- Value-of-information / forecast-value literature in operations management.
- Recent predict-then-optimize / decision-focused learning appearing in
  management / OR venues (to position the audit as timely, not derivative).
- Service-level / reliability commitment and buffering under travel-time
  uncertainty (for Anchor 1).
