# Scoreboard (forward-only)

Updated 2026-12-08 22:30 IST. Prediction days logged: 18. Days with a matured score: 16.

Only predictions written to `predictions.csv` before their outcome window opened are counted here.
Backtest and dress-rehearsal numbers never appear in this file.

## Rank IC by model and horizon

Target: return from the next session's open to the open h sessions later. `eff_obs` divides the day
count by the horizon because overlapping targets are not independent. An `ic_t` below 2 means nothing
yet. `days needed for t=2` assumes the IC measured so far is the true IC, which early on it is not.

| model | horizon | days | eff_obs | first | last | ic_mean | ic_sd | ic_t | top_excess_mean | top_hit | brier | ic_ex_ref_mean | days needed for t=2 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ear_drift_60 | 1 | 15 | 15.0 | 2026-11-13 | 2026-12-04 | 0.0369 | 0.0682 | 2.10 | 0.26% | 53.72% | 0.2498 | 0.0343 | 14 |
| ear_drift_60 | 5 | 11 | 2.2 | 2026-11-13 | 2026-11-30 | 0.0565 | 0.0536 | 1.56 | 1.69% | 62.03% | 0.2495 | 0.0548 | 18 |
| ens_mom_ear | 1 | 15 | 15.0 | 2026-11-13 | 2026-12-04 | 0.0463 | 0.0859 | 2.09 | 0.10% | 52.53% | 0.2496 | 0.0321 | 14 |
| ens_mom_ear | 5 | 11 | 2.2 | 2026-11-13 | 2026-11-30 | 0.0811 | 0.1077 | 1.12 | 0.58% | 53.64% | 0.2488 | 0.0535 | 35 |
| mom_12_1 | 1 | 16 | 16.0 | 2026-11-12 | 2026-12-04 | 0.0430 | 0.1263 | 1.36 | 0.16% | 53.06% | 0.2497 |  | 35 |
| mom_12_1 | 5 | 12 | 2.4 | 2026-11-12 | 2026-11-30 | 0.0621 | 0.1891 | 0.51 | 1.28% | 58.84% | 0.2492 |  | 186 |
| random | 1 | 16 | 16.0 | 2026-11-12 | 2026-12-04 | 0.0009 | 0.0391 | 0.09 | -0.07% | 49.00% | 0.2500 | 0.0012 | 8135 |
| random | 5 | 12 | 2.4 | 2026-11-12 | 2026-11-30 | 0.0055 | 0.0350 | 0.24 | -0.13% | 48.67% | 0.2500 | 0.0060 | 823 |
| rev_5 | 1 | 16 | 16.0 | 2026-11-12 | 2026-12-04 | 0.0161 | 0.1311 | 0.49 | -0.01% | 49.25% | 0.2499 | 0.0214 | 264 |
| rev_5 | 5 | 12 | 2.4 | 2026-11-12 | 2026-11-30 | 0.0146 | 0.1251 | 0.18 | -0.27% | 46.67% | 0.2499 | 0.0013 | 1477 |

`top_excess_mean`: top-decile mean return minus the universe mean, before costs. `top_hit`: share of
top-decile names beating the universe median. `brier`: 0.25 is what a coin flip scores. `ic_ex_ref_mean`:
rank IC left after the reference model's ranks are removed.

## Simulated long-only portfolios after costs

Top 20 names, Rs 1,000,000 paper capital, trades at the next open with 10 bps slippage a side,
full delivery charges, no fill at a locked band. Averaged over every possible start day. Pre-tax, except
`after_tax_total_return`: capital-gains tax paid each financial year (20% short-term, 12.5% long-term above
Rs 1.25 lakh, 4% cess) and the book sold at the end. The funds (NIFTYBEES and the two momentum funds) are
bought once, held and sold the same way, at a stock's charges, which slightly overstates what a fund costs.

| portfolio | hold | total_return | after_tax_total_return | cagr | vol | max_drawdown | turnover_per_year | cost_drag_per_year | unfilled_buys | blocked_sells | total_return_if_silent_holdings_go_to_zero | writeoffs |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| universe, equal weight, all 500 (after costs) | 21d | 0.91% | 0.03% | 14.30% | 3.90% | -0.42% | 6.0 | 2.62% | 0.1 | 0.0 |  |  |
| NIFTYBEES buy and hold (no trading costs) | - | 2.80% | 1.87% | 50.58% | 14.86% | -1.63% |  |  |  |  |  |  |
| MOM30IETF buy and hold (Nifty 200 Momentum 30 fund) | - | 0.58% | 0.12% | 8.94% | 13.28% | -3.59% |  |  |  |  |  |  |
| MOMENTUM50 buy and hold (Nifty 500 Momentum 50 fund) | - | 2.00% | 1.24% | 34.17% | 17.06% | -3.64% |  |  |  |  |  |  |
| Nifty 50 price index (not investable) | - | 2.51% |  | 44.49% | 16.89% | -1.92% |  |  |  |  |  |  |
| random top 20 | 5d | -1.30% | -1.68% | -17.69% | 8.15% | -1.50% | 41.0 | 18.48% | 0.0 | 0.0 | -1.30% | 0.0 |
| random top 20 | 20d | 0.35% | 0.00% | 5.38% | 3.97% | -0.69% | 6.3 | 2.75% | 0.0 | 0.0 | 0.35% | 0.0 |
| mom_12_1 top 20 | 5d | 6.45% | 4.92% | 152.75% | 16.57% | -3.23% | 14.1 | 6.30% | 0.0 | 0.0 | 6.45% | 0.0 |
| mom_12_1 top 20 | 20d | 4.50% | 3.40% | 92.07% | 8.14% | -1.02% | 6.3 | 2.75% | 0.0 | 0.0 | 4.50% | 0.0 |
| rev_5 top 20 | 5d | -1.41% | -1.67% | -19.02% | 12.81% | -4.48% | 39.9 | 18.00% | 0.0 | 0.0 | -1.41% | 0.0 |
| rev_5 top 20 | 20d | 0.86% | 0.45% | 13.56% | 5.76% | -1.26% | 6.3 | 2.75% | 0.0 | 0.0 | 0.86% | 0.0 |
| ear_drift_60 top 20 | 5d | 7.74% | 5.94% | 202.06% | 12.98% | -1.09% | 10.7 | 4.71% | 0.0 | 0.0 | 7.74% | 0.0 |
| ear_drift_60 top 20 | 20d | 3.82% | 2.87% | 74.39% | 7.48% | -0.77% | 5.9 | 2.59% | 0.0 | 0.0 | 3.82% | 0.0 |
| ens_mom_ear top 20 | 5d | 6.25% | 4.75% | 145.63% | 12.23% | -1.86% | 11.3 | 5.02% | 0.0 | 0.0 | 6.25% | 0.0 |
| ens_mom_ear top 20 | 20d | 3.48% | 2.60% | 65.96% | 5.17% | -0.46% | 5.9 | 2.59% | 0.0 | 0.0 | 3.48% | 0.0 |

`random` is the control: any model that cannot beat it has shown nothing. The hurdle for a stock-picking
model is the first row (own the whole universe); the hurdle for bothering at all is NIFTYBEES. A model
that leans on momentum must also beat `MOM30IETF`: a fund that follows a published momentum rule and is
taxed only when sold. Fund rows use the fund's own closing price, which can stray from its holdings' value
on a thin day. Graduation criterion G5 is tested against the better of NIFTYBEES and `MOM30IETF` (criteria v1.1).

## Champion and challengers

Champion: **none (seat empty)**. Reference to beat: `mom_12_1`. Challengers ever started: 2.
A challenger is judged only at 250, 375, 500 ... scored sessions at the 20-session horizon. `ic_beyond_reference`
is its rank IC after the reference's ranks are removed; its t-stat must reach `required_t`, which rises
with every challenger ever started. Meeting the rule earns a holdout check by the owner, not a promotion.

| challenger | reference | scored_sessions | judged_on | ic | ic_t | reference_ic | ic_beyond_reference | beyond_t | top_decile_excess | required_t | status |
|---|---|---|---|---|---|---|---|---|---|---|---|
| ear_drift_60 | mom_12_1 | 0 | 0 |  |  |  |  |  |  | 2.24 | too early: 0 of 250 sessions |
| ens_mom_ear | mom_12_1 | 0 | 0 |  |  |  |  |  |  | 2.24 | too early: 0 of 250 sessions |

Ensemble weights for the latest prediction: `mom_12_1` 0.500, `ear_drift_60` 0.500. They start equal and move only on matured forward 20-session ICs.

## Observed signals

Logged forward without a shadow slot (Phase 3 rules v1.1). An observed signal cannot become champion and
does not change the challengers' margin. Signals ever observed: 1, which sets `required_t`.
The label "confirmed forward" is read only at 250, 375, 500 ... evaluated sessions and needs 200 scored events,
`t` at least `required_t`, and a mean excess above one round trip of costs, also when entering a session later.
Running numbers between checkpoints decide nothing.

| signal | horizon | sessions | judged_on_sessions | events | mean_excess | t | required_t | after_costs | after_costs_one_session_later | status |
|---|---|---|---|---|---|---|---|---|---|---|
| results_advance_5d | 5 | 9 | 9 | 0 |  |  | 1.96 |  |  | too early: 9 of 250 sessions, 0 of 200 events |

Reported, not required:

| signal | hit_rate | median_excess | mean_minus_momentum_tenth | mean_excess_rank_1-100 | mean_excess_rank_101-250 | mean_excess_rank_251-500 |
|---|---|---|---|---|---|---|
| results_advance_5d |  |  |  |  |  |  |

## Decay monitor

One-sided CUSUM on each model's forward rank IC, sampled every h sessions. `expected_ic` is half the
backtest IC; an alarm means the IC has run below that for long enough to look like a change, and
gives the estimated start. `sessions_to_detect_total_loss` is how long an edge that vanished today
would take to raise the alarm: weak signals decay quietly.

| model | horizon | expected_ic | observations | forward_ic | cusum | alarm_at | state | sessions_to_detect_total_loss | retire_rule_met |
|---|---|---|---|---|---|---|---|---|---|
| mom_12_1 | 1 | 0.0062 | 16 | 0.0430 | 0.05 | 43.57 | ok | 1064 |  |
| mom_12_1 | 5 | 0.0158 | 3 | 0.0874 | 0.00 | 19.51 | ok | 1175 |  |
| mom_12_1 | 20 | 0.0256 | 0 |  | 0.00 | 10.22 | ok | 1581 |  |
| rev_5 | 1 | 0.0114 | 16 | 0.0161 | 1.20 | 33.22 | ok | 506 |  |
| rev_5 | 5 | 0.0157 | 3 | -0.0350 | 1.11 | 17.71 | ok | 898 |  |
| rev_5 | 20 | 0.0044 | 0 |  | 0.00 | 13.15 | ok | 3420 |  |
| ear_drift_60 | 1 | 0.0072 | 15 | 0.0369 | 0.00 | 30.71 | ok | 412 |  |
| ear_drift_60 | 5 | 0.0135 | 3 | 0.0665 | 0.00 | 15.25 | ok | 605 |  |
| ear_drift_60 | 20 | 0.0205 | 0 |  | 0.00 | 8.25 | ok | 891 |  |
| ens_mom_ear | 1 | 0.0077 | 15 | 0.0463 | 0.00 | 38.71 | ok | 763 |  |
| ens_mom_ear | 5 | 0.0179 | 3 | 0.0808 | 0.00 | 18.07 | ok | 949 |  |
| ens_mom_ear | 20 | 0.0285 | 0 |  | 0.00 | 9.65 | ok | 1347 |  |

## Graduation (Phase 4)

Graduation is the point at which real capital may be considered. It needs every criterion below on
the forward record, and then the owner's explicit decision. Criteria v1.1: fixed on 2026-11-13, and G5
tightened on 2026-11-14 to the better of NIFTYBEES and the momentum fund, before any forward score existed.

There is no champion, so nothing can graduate. Where each challenger stands on the criteria that can already be measured:

| model | scored_sessions | ic_20 | ic_t | t_needed | ic_5 |
|---|---|---|---|---|---|
| ear_drift_60 | 0 of 500 |  |  | 2.0 | 0.0565 |
| ens_mom_ear | 0 of 500 |  |  | 2.0 | 0.0811 |

