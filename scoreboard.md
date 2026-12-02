# Scoreboard (forward-only)

Updated 2026-12-02 07:49 IST. Prediction days logged: 13. Days with a matured score: 11.

Only predictions written to `predictions.csv` before their outcome window opened are counted here.
Backtest and dress-rehearsal numbers never appear in this file.

## Rank IC by model and horizon

Target: return from the next session's open to the open h sessions later. `eff_obs` divides the day
count by the horizon because overlapping targets are not independent. An `ic_t` below 2 means nothing
yet. `days needed for t=2` assumes the IC measured so far is the true IC, which early on it is not.

| model | horizon | days | eff_obs | first | last | ic_mean | ic_sd | ic_t | top_excess_mean | top_hit | brier | ic_ex_ref_mean | days needed for t=2 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ear_drift_60 | 1 | 10 | 10.0 | 2026-11-13 | 2026-11-27 | 0.0335 | 0.0784 | 1.35 | 0.18% | 52.97% | 0.2498 | 0.0369 | 22 |
| ear_drift_60 | 5 | 6 | 1.2 | 2026-11-13 | 2026-11-20 | 0.0932 | 0.0305 | 3.35 | 1.24% | 60.39% | 0.2492 | 0.1076 | 2 |
| ens_mom_ear | 1 | 10 | 10.0 | 2026-11-13 | 2026-11-27 | 0.0192 | 0.0848 | 0.72 | -0.08% | 50.40% | 0.2499 | 0.0336 | 78 |
| ens_mom_ear | 5 | 6 | 1.2 | 2026-11-13 | 2026-11-20 | 0.0036 | 0.0730 | 0.05 | -0.86% | 42.00% | 0.2500 | 0.0953 | 8162 |
| mom_12_1 | 1 | 11 | 11.0 | 2026-11-12 | 2026-11-27 | 0.0119 | 0.1246 | 0.32 | -0.03% | 49.17% | 0.2499 |  | 441 |
| mom_12_1 | 5 | 7 | 1.4 | 2026-11-12 | 2026-11-20 | -0.0681 | 0.1236 | -0.65 | -0.96% | 44.31% | 0.2509 |  | 66 |
| random | 1 | 11 | 11.0 | 2026-11-12 | 2026-11-27 | -0.0052 | 0.0448 | -0.39 | -0.04% | 49.09% | 0.2500 | -0.0063 | 297 |
| random | 5 | 7 | 1.4 | 2026-11-12 | 2026-11-20 | 0.0045 | 0.0294 | 0.18 | 0.03% | 50.86% | 0.2500 | 0.0040 | 859 |
| rev_5 | 1 | 11 | 11.0 | 2026-11-12 | 2026-11-27 | 0.0251 | 0.1511 | 0.55 | 0.03% | 50.36% | 0.2499 | 0.0200 | 145 |
| rev_5 | 5 | 7 | 1.4 | 2026-11-12 | 2026-11-20 | -0.0136 | 0.0898 | -0.18 | -0.96% | 40.00% | 0.2503 | -0.0308 | 868 |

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
| universe, equal weight, all 500 (after costs) | 21d | 0.56% | -0.04% | 12.53% | 3.34% | -0.37% | 6.0 | 2.62% | 0.1 | 0.0 |  |  |
| NIFTYBEES buy and hold (no trading costs) | - | 2.88% | 1.93% | 81.39% | 16.30% | -1.63% |  |  |  |  |  |  |
| MOM30IETF buy and hold (Nifty 200 Momentum 30 fund) | - | 0.35% | -0.07% | 7.70% | 15.34% | -3.59% |  |  |  |  |  |  |
| MOMENTUM50 buy and hold (Nifty 500 Momentum 50 fund) | - | 1.28% | 0.67% | 30.60% | 19.88% | -3.64% |  |  |  |  |  |  |
| Nifty 50 price index (not investable) | - | 2.35% |  | 62.79% | 19.44% | -1.75% |  |  |  |  |  |  |
| random top 20 | 5d | -0.34% | -0.70% | -6.96% | 8.29% | -1.27% | 37.6 | 16.90% | 0.0 | 0.0 | -0.34% | 0.0 |
| random top 20 | 20d | 0.39% | 0.14% | 8.49% | 3.19% | -0.34% | 6.3 | 2.75% | 0.0 | 0.0 | 0.39% | 0.0 |
| mom_12_1 top 20 | 5d | 3.55% | 2.62% | 107.87% | 19.67% | -3.23% | 15.6 | 6.89% | 0.0 | 0.0 | 3.55% | 0.0 |
| mom_12_1 top 20 | 20d | 2.68% | 2.01% | 74.42% | 9.61% | -1.02% | 6.3 | 2.75% | 0.0 | 0.0 | 2.68% | 0.0 |
| rev_5 top 20 | 5d | -0.73% | -1.08% | -14.30% | 15.01% | -4.48% | 36.8 | 16.55% | 0.0 | 0.0 | -0.73% | 0.0 |
| rev_5 top 20 | 20d | 0.59% | 0.33% | 13.22% | 5.43% | -1.26% | 6.3 | 2.75% | 0.0 | 0.0 | 0.59% | 0.0 |
| ear_drift_60 top 20 | 5d | 5.77% | 4.38% | 225.06% | 12.08% | -0.76% | 10.5 | 4.59% | 0.0 | 0.0 | 5.77% | 0.0 |
| ear_drift_60 top 20 | 20d | 2.59% | 1.95% | 71.11% | 5.80% | -0.19% | 5.8 | 2.53% | 0.0 | 0.0 | 2.59% | 0.0 |
| ens_mom_ear top 20 | 5d | 3.72% | 2.75% | 115.31% | 14.53% | -1.86% | 12.4 | 5.45% | 0.0 | 0.0 | 3.72% | 0.0 |
| ens_mom_ear top 20 | 20d | 1.96% | 1.44% | 50.17% | 5.97% | -0.46% | 5.8 | 2.53% | 0.0 | 0.0 | 1.96% | 0.0 |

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
| results_advance_5d | 5 | 4 | 4 | 0 |  |  | 1.96 |  |  | too early: 4 of 250 sessions, 0 of 200 events |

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
| mom_12_1 | 1 | 0.0062 | 11 | 0.0119 | 0.32 | 43.57 | ok | 1064 |  |
| mom_12_1 | 5 | 0.0158 | 2 | -0.0087 | 0.22 | 19.51 | ok | 1175 |  |
| mom_12_1 | 20 | 0.0256 | 0 |  | 0.00 | 10.22 | ok | 1581 |  |
| rev_5 | 1 | 0.0114 | 11 | 0.0251 | 0.80 | 33.22 | ok | 506 |  |
| rev_5 | 5 | 0.0157 | 2 | -0.0031 | 0.20 | 17.71 | ok | 898 |  |
| rev_5 | 20 | 0.0044 | 0 |  | 0.00 | 13.15 | ok | 3420 |  |
| ear_drift_60 | 1 | 0.0072 | 10 | 0.0335 | 1.40 | 30.71 | ok | 412 |  |
| ear_drift_60 | 5 | 0.0135 | 2 | 0.0675 | 0.00 | 15.25 | ok | 605 |  |
| ear_drift_60 | 20 | 0.0205 | 0 |  | 0.00 | 8.25 | ok | 891 |  |
| ens_mom_ear | 1 | 0.0077 | 10 | 0.0192 | 0.00 | 38.71 | ok | 763 |  |
| ens_mom_ear | 5 | 0.0179 | 2 | 0.0318 | 0.00 | 18.07 | ok | 949 |  |
| ens_mom_ear | 20 | 0.0285 | 0 |  | 0.00 | 9.65 | ok | 1347 |  |

## Graduation (Phase 4)

Graduation is the point at which real capital may be considered. It needs every criterion below on
the forward record, and then the owner's explicit decision. Criteria v1.1: fixed on 2026-11-13, and G5
tightened on 2026-11-14 to the better of NIFTYBEES and the momentum fund, before any forward score existed.

There is no champion, so nothing can graduate. Where each challenger stands on the criteria that can already be measured:

| model | scored_sessions | ic_20 | ic_t | t_needed | ic_5 |
|---|---|---|---|---|---|
| ear_drift_60 | 0 of 500 |  |  | 2.0 | 0.0932 |
| ens_mom_ear | 0 of 500 |  |  | 2.0 | 0.0036 |

