# Scoreboard (forward-only)

Updated 2026-12-22 20:37 IST. Prediction days logged: 28. Days with a matured score: 26.

Only predictions written to `predictions.csv` before their outcome window opened are counted here.
Backtest and dress-rehearsal numbers never appear in this file.

## Rank IC by model and horizon

Target: return from the next session's open to the open h sessions later. `eff_obs` divides the day
count by the horizon because overlapping targets are not independent. An `ic_t` below 2 means nothing
yet. `days needed for t=2` assumes the IC measured so far is the true IC, which early on it is not.

| model | horizon | days | eff_obs | first | last | ic_mean | ic_sd | ic_t | top_excess_mean | top_hit | brier | ic_ex_ref_mean | days needed for t=2 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ear_drift_60 | 1 | 25 | 25.0 | 2026-11-13 | 2026-12-18 | 0.0450 | 0.0616 | 3.66 | 0.19% | 52.79% | 0.2497 | 0.0401 | 7 |
| ear_drift_60 | 5 | 21 | 4.2 | 2026-11-13 | 2026-12-14 | 0.0834 | 0.0515 | 3.32 | 1.14% | 58.30% | 0.2492 | 0.0740 | 8 |
| ear_drift_60 | 20 | 6 | 1.0 | 2026-11-13 | 2026-11-20 | 0.1451 | 0.0128 | 11.36 | 4.62% | 59.85% | 0.2482 | 0.1406 | 1 |
| ens_mom_ear | 1 | 25 | 25.0 | 2026-11-13 | 2026-12-18 | 0.0589 | 0.0887 | 3.32 | 0.13% | 52.88% | 0.2495 | 0.0391 | 9 |
| ens_mom_ear | 5 | 21 | 4.2 | 2026-11-13 | 2026-12-14 | 0.1099 | 0.0970 | 2.32 | 0.65% | 53.90% | 0.2485 | 0.0708 | 16 |
| ens_mom_ear | 20 | 6 | 1.0 | 2026-11-13 | 2026-11-20 | 0.1802 | 0.0391 | 4.60 | 1.54% | 53.00% | 0.2468 | 0.1378 | 4 |
| mom_12_1 | 1 | 26 | 26.0 | 2026-11-12 | 2026-12-18 | 0.0510 | 0.1193 | 2.18 | 0.18% | 53.85% | 0.2496 |  | 22 |
| mom_12_1 | 5 | 22 | 4.4 | 2026-11-12 | 2026-12-14 | 0.0842 | 0.1596 | 1.11 | 0.99% | 58.63% | 0.2490 |  | 72 |
| mom_12_1 | 20 | 7 | 1.0 | 2026-11-12 | 2026-11-20 | 0.1217 | 0.0635 | 1.92 | 3.36% | 58.89% | 0.2480 |  | 22 |
| random | 1 | 26 | 26.0 | 2026-11-12 | 2026-12-18 | 0.0013 | 0.0388 | 0.17 | -0.05% | 49.00% | 0.2500 | 0.0012 | 3638 |
| random | 5 | 22 | 4.4 | 2026-11-12 | 2026-12-14 | 0.0072 | 0.0299 | 0.51 | -0.13% | 48.45% | 0.2500 | 0.0055 | 343 |
| random | 20 | 7 | 1.0 | 2026-11-12 | 2026-11-20 | -0.0096 | 0.0196 | -0.49 | 0.07% | 49.71% | 0.2500 | -0.0105 | 335 |
| rev_5 | 1 | 26 | 26.0 | 2026-11-12 | 2026-12-18 | 0.0083 | 0.1154 | 0.37 | 0.01% | 48.62% | 0.2500 | 0.0130 | 765 |
| rev_5 | 5 | 22 | 4.4 | 2026-11-12 | 2026-12-14 | 0.0015 | 0.1034 | 0.03 | -0.11% | 47.09% | 0.2501 | -0.0039 | 89573 |
| rev_5 | 20 | 7 | 1.0 | 2026-11-12 | 2026-11-20 | -0.0640 | 0.0795 | -0.81 | -1.33% | 41.43% | 0.2502 | -0.0612 | 123 |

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
| universe, equal weight, all 500 (after costs) | 21d | -2.15% | -3.15% | -18.33% | 6.70% | -3.14% | 4.8 | 2.17% | 0.1 | 0.0 |  |  |
| NIFTYBEES buy and hold (no trading costs) | - | 0.77% | 0.27% | 7.46% | 13.05% | -2.04% |  |  |  |  |  |  |
| MOM30IETF buy and hold (Nifty 200 Momentum 30 fund) | - | -1.00% | -1.42% | -8.93% | 11.57% | -3.59% |  |  |  |  |  |  |
| MOMENTUM50 buy and hold (Nifty 500 Momentum 50 fund) | - | 1.32% | 0.70% | 12.98% | 14.98% | -3.64% |  |  |  |  |  |  |
| Nifty 50 price index (not investable) | - | 0.66% |  | 6.29% | 14.42% | -2.62% |  |  |  |  |  |  |
| random top 20 | 5d | -5.75% | -5.98% | -42.49% | 9.22% | -5.57% | 43.0 | 19.46% | 0.0 | 0.0 | -5.75% | 0.0 |
| random top 20 | 20d | -3.13% | -3.36% | -25.70% | 7.20% | -3.64% | 7.8 | 3.45% | 0.0 | 0.0 | -3.13% | 0.0 |
| mom_12_1 top 20 | 5d | 5.43% | 4.10% | 63.75% | 17.43% | -3.26% | 12.0 | 5.35% | 0.0 | 0.0 | 5.43% | 0.0 |
| mom_12_1 top 20 | 20d | 2.29% | 1.51% | 23.48% | 13.59% | -3.64% | 5.7 | 2.52% | 0.0 | 0.0 | 2.29% | 0.0 |
| rev_5 top 20 | 5d | -4.68% | -4.90% | -36.04% | 11.87% | -4.78% | 42.2 | 19.11% | 0.0 | 0.0 | -4.68% | 0.0 |
| rev_5 top 20 | 20d | -4.01% | -4.26% | -31.77% | 7.88% | -4.83% | 7.6 | 3.38% | 0.0 | 0.0 | -4.01% | 0.0 |
| ear_drift_60 top 20 | 5d | 6.31% | 4.80% | 77.03% | 13.72% | -2.51% | 6.7 | 2.97% | 0.0 | 0.0 | 6.31% | 0.0 |
| ear_drift_60 top 20 | 20d | 1.89% | 1.22% | 19.14% | 10.82% | -2.31% | 5.3 | 2.32% | 0.0 | 0.0 | 1.89% | 0.0 |
| ens_mom_ear top 20 | 5d | 3.98% | 2.96% | 44.00% | 14.87% | -3.29% | 9.0 | 4.00% | 0.0 | 0.0 | 3.98% | 0.0 |
| ens_mom_ear top 20 | 20d | 0.76% | 0.27% | 7.32% | 10.47% | -3.06% | 5.3 | 2.34% | 0.0 | 0.0 | 0.76% | 0.0 |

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
| ear_drift_60 | mom_12_1 | 6 | 6 | 0.1451 | 6.22 | 0.1283 | 0.1406 | 4.27 | 4.62% | 2.24 | too early: 6 of 250 sessions |
| ens_mom_ear | mom_12_1 | 6 | 6 | 0.1802 | 2.52 | 0.1283 | 0.1378 | 5.42 | 1.54% | 2.24 | too early: 6 of 250 sessions |

Ensemble weights for the latest prediction: `mom_12_1` 0.499, `ear_drift_60` 0.501. They start equal and move only on matured forward 20-session ICs.

## Observed signals

Logged forward without a shadow slot (Phase 3 rules v1.1). An observed signal cannot become champion and
does not change the challengers' margin. Signals ever observed: 1, which sets `required_t`.
The label "confirmed forward" is read only at 250, 375, 500 ... evaluated sessions and needs 200 scored events,
`t` at least `required_t`, and a mean excess above one round trip of costs, also when entering a session later.
Running numbers between checkpoints decide nothing.

| signal | horizon | sessions | judged_on_sessions | events | mean_excess | t | required_t | after_costs | after_costs_one_session_later | status |
|---|---|---|---|---|---|---|---|---|---|---|
| results_advance_5d | 5 | 19 | 19 | 0 |  |  | 1.96 |  |  | too early: 19 of 250 sessions, 0 of 200 events |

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
| mom_12_1 | 1 | 0.0062 | 26 | 0.0510 | 0.21 | 43.57 | ok | 1064 |  |
| mom_12_1 | 5 | 0.0158 | 5 | 0.1026 | 0.00 | 19.51 | ok | 1175 |  |
| mom_12_1 | 20 | 0.0256 | 1 | 0.0818 | 0.00 | 10.22 | ok | 1581 |  |
| rev_5 | 1 | 0.0114 | 26 | 0.0083 | 3.02 | 33.22 | ok | 506 |  |
| rev_5 | 5 | 0.0157 | 5 | -0.0358 | 1.87 | 17.71 | ok | 898 |  |
| rev_5 | 20 | 0.0044 | 1 | 0.0464 | 0.00 | 13.15 | ok | 3420 |  |
| ear_drift_60 | 1 | 0.0072 | 25 | 0.0450 | 0.05 | 30.71 | ok | 412 |  |
| ear_drift_60 | 5 | 0.0135 | 5 | 0.0759 | 0.00 | 15.25 | ok | 605 |  |
| ear_drift_60 | 20 | 0.0205 | 1 | 0.1491 | 0.00 | 8.25 | ok | 891 |  |
| ens_mom_ear | 1 | 0.0077 | 25 | 0.0589 | 0.15 | 38.71 | ok | 763 |  |
| ens_mom_ear | 5 | 0.0179 | 5 | 0.1093 | 0.00 | 18.07 | ok | 949 |  |
| ens_mom_ear | 20 | 0.0285 | 1 | 0.1294 | 0.00 | 9.65 | ok | 1347 |  |

## Graduation (Phase 4)

Graduation is the point at which real capital may be considered. It needs every criterion below on
the forward record, and then the owner's explicit decision. Criteria v1.1: fixed on 2026-11-13, and G5
tightened on 2026-11-14 to the better of NIFTYBEES and the momentum fund, before any forward score existed.

There is no champion, so nothing can graduate. Where each challenger stands on the criteria that can already be measured:

| model | scored_sessions | ic_20 | ic_t | t_needed | ic_5 |
|---|---|---|---|---|---|
| ear_drift_60 | 6 of 500 | 0.1451 | 6.22 | 2.0 | 0.0834 |
| ens_mom_ear | 6 of 500 | 0.1802 | 2.52 | 2.0 | 0.1099 |

