# Scoreboard (forward-only)

Updated 2026-12-19 07:46 IST. Prediction days logged: 26. Days with a matured score: 24.

Only predictions written to `predictions.csv` before their outcome window opened are counted here.
Backtest and dress-rehearsal numbers never appear in this file.

## Rank IC by model and horizon

Target: return from the next session's open to the open h sessions later. `eff_obs` divides the day
count by the horizon because overlapping targets are not independent. An `ic_t` below 2 means nothing
yet. `days needed for t=2` assumes the IC measured so far is the true IC, which early on it is not.

| model | horizon | days | eff_obs | first | last | ic_mean | ic_sd | ic_t | top_excess_mean | top_hit | brier | ic_ex_ref_mean | days needed for t=2 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ear_drift_60 | 1 | 23 | 23.0 | 2026-11-13 | 2026-12-16 | 0.0460 | 0.0634 | 3.48 | 0.19% | 53.03% | 0.2497 | 0.0407 | 8 |
| ear_drift_60 | 5 | 19 | 3.8 | 2026-11-13 | 2026-12-10 | 0.0830 | 0.0534 | 3.03 | 1.16% | 58.65% | 0.2492 | 0.0770 | 8 |
| ear_drift_60 | 20 | 4 | 1.0 | 2026-11-13 | 2026-11-18 | 0.1481 | 0.0141 | 10.52 | 4.21% | 60.27% | 0.2481 | 0.1471 | 1 |
| ens_mom_ear | 1 | 23 | 23.0 | 2026-11-13 | 2026-12-16 | 0.0581 | 0.0893 | 3.12 | 0.12% | 53.13% | 0.2495 | 0.0390 | 9 |
| ens_mom_ear | 5 | 19 | 3.8 | 2026-11-13 | 2026-12-10 | 0.0970 | 0.0926 | 2.04 | 0.53% | 52.84% | 0.2486 | 0.0724 | 18 |
| ens_mom_ear | 20 | 4 | 1.0 | 2026-11-13 | 2026-11-18 | 0.1574 | 0.0205 | 7.69 | 0.81% | 50.50% | 0.2471 | 0.1427 | 1 |
| mom_12_1 | 1 | 24 | 24.0 | 2026-11-12 | 2026-12-16 | 0.0495 | 0.1212 | 2.00 | 0.17% | 53.74% | 0.2496 |  | 24 |
| mom_12_1 | 5 | 20 | 4.0 | 2026-11-12 | 2026-12-10 | 0.0655 | 0.1553 | 0.84 | 0.89% | 57.24% | 0.2492 |  | 112 |
| mom_12_1 | 20 | 5 | 1.0 | 2026-11-12 | 2026-11-18 | 0.0880 | 0.0288 | 3.05 | 2.44% | 55.10% | 0.2485 |  | 9 |
| random | 1 | 24 | 24.0 | 2026-11-12 | 2026-12-16 | 0.0000 | 0.0402 | 0.00 | -0.03% | 49.00% | 0.2500 | -0.0003 | 71615152 |
| random | 5 | 20 | 4.0 | 2026-11-12 | 2026-12-10 | 0.0063 | 0.0311 | 0.40 | -0.11% | 48.60% | 0.2500 | 0.0065 | 492 |
| random | 20 | 5 | 1.0 | 2026-11-12 | 2026-11-18 | -0.0094 | 0.0229 | -0.41 | -0.13% | 48.80% | 0.2500 | -0.0144 | 480 |
| rev_5 | 1 | 24 | 24.0 | 2026-11-12 | 2026-12-16 | 0.0163 | 0.1164 | 0.68 | 0.04% | 49.17% | 0.2500 | 0.0194 | 205 |
| rev_5 | 5 | 20 | 4.0 | 2026-11-12 | 2026-12-10 | 0.0106 | 0.1040 | 0.20 | -0.11% | 47.10% | 0.2500 | 0.0040 | 1918 |
| rev_5 | 20 | 5 | 1.0 | 2026-11-12 | 2026-11-18 | -0.0689 | 0.0815 | -0.85 | -1.19% | 41.60% | 0.2502 | -0.0590 | 112 |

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
| universe, equal weight, all 500 (after costs) | 21d | 0.03% | -0.98% | 0.33% | 5.01% | -1.81% | 5.1 | 2.30% | 0.1 | 0.0 |  |  |
| NIFTYBEES buy and hold (no trading costs) | - | 2.09% | 1.31% | 23.12% | 13.17% | -1.63% |  |  |  |  |  |  |
| MOM30IETF buy and hold (Nifty 200 Momentum 30 fund) | - | 0.35% | -0.07% | 3.63% | 11.49% | -3.59% |  |  |  |  |  |  |
| MOMENTUM50 buy and hold (Nifty 500 Momentum 50 fund) | - | 2.73% | 1.81% | 31.14% | 15.11% | -3.64% |  |  |  |  |  |  |
| Nifty 50 price index (not investable) | - | 1.70% |  | 18.48% | 14.78% | -1.92% |  |  |  |  |  |  |
| random top 20 | 5d | -2.98% | -3.30% | -26.28% | 7.47% | -2.97% | 42.7 | 19.32% | 0.0 | 0.0 | -2.98% | 0.0 |
| random top 20 | 20d | -0.64% | -0.95% | -6.26% | 5.11% | -1.88% | 7.4 | 3.28% | 0.0 | 0.0 | -0.64% | 0.0 |
| mom_12_1 top 20 | 5d | 8.98% | 6.91% | 137.96% | 15.13% | -3.23% | 12.4 | 5.53% | 0.0 | 0.0 | 8.98% | 0.0 |
| mom_12_1 top 20 | 20d | 6.15% | 4.67% | 82.52% | 9.66% | -1.34% | 5.9 | 2.57% | 0.0 | 0.0 | 6.15% | 0.0 |
| rev_5 top 20 | 5d | -2.28% | -2.55% | -20.71% | 11.20% | -4.48% | 42.1 | 19.07% | 0.0 | 0.0 | -2.28% | 0.0 |
| rev_5 top 20 | 20d | -1.57% | -1.85% | -14.74% | 6.31% | -2.84% | 7.2 | 3.21% | 0.0 | 0.0 | -1.57% | 0.0 |
| ear_drift_60 top 20 | 5d | 9.05% | 6.97% | 139.38% | 12.33% | -1.09% | 7.3 | 3.20% | 0.0 | 0.0 | 9.05% | 0.0 |
| ear_drift_60 top 20 | 20d | 4.30% | 3.21% | 52.88% | 9.37% | -1.54% | 5.5 | 2.40% | 0.0 | 0.0 | 4.30% | 0.0 |
| ens_mom_ear top 20 | 5d | 7.52% | 5.76% | 107.70% | 11.79% | -1.86% | 9.5 | 4.23% | 0.0 | 0.0 | 7.52% | 0.0 |
| ens_mom_ear top 20 | 20d | 3.40% | 2.50% | 40.13% | 8.01% | -2.32% | 5.5 | 2.41% | 0.0 | 0.0 | 3.40% | 0.0 |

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
| ear_drift_60 | mom_12_1 | 4 | 4 | 0.1481 | 4.70 | 0.0895 | 0.1471 | 3.74 | 4.21% | 2.24 | too early: 4 of 250 sessions |
| ens_mom_ear | mom_12_1 | 4 | 4 | 0.1574 | 3.44 | 0.0895 | 0.1427 | 4.80 | 0.81% | 2.24 | too early: 4 of 250 sessions |

Ensemble weights for the latest prediction: `mom_12_1` 0.496, `ear_drift_60` 0.504. They start equal and move only on matured forward 20-session ICs.

## Observed signals

Logged forward without a shadow slot (Phase 3 rules v1.1). An observed signal cannot become champion and
does not change the challengers' margin. Signals ever observed: 1, which sets `required_t`.
The label "confirmed forward" is read only at 250, 375, 500 ... evaluated sessions and needs 200 scored events,
`t` at least `required_t`, and a mean excess above one round trip of costs, also when entering a session later.
Running numbers between checkpoints decide nothing.

| signal | horizon | sessions | judged_on_sessions | events | mean_excess | t | required_t | after_costs | after_costs_one_session_later | status |
|---|---|---|---|---|---|---|---|---|---|---|
| results_advance_5d | 5 | 17 | 17 | 0 |  |  | 1.96 |  |  | too early: 17 of 250 sessions, 0 of 200 events |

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
| mom_12_1 | 1 | 0.0062 | 24 | 0.0495 | 0.00 | 43.57 | ok | 1064 |  |
| mom_12_1 | 5 | 0.0158 | 4 | 0.0593 | 0.22 | 19.51 | ok | 1175 |  |
| mom_12_1 | 20 | 0.0256 | 1 | 0.0818 | 0.00 | 10.22 | ok | 1581 |  |
| rev_5 | 1 | 0.0114 | 24 | 0.0163 | 1.46 | 33.22 | ok | 506 |  |
| rev_5 | 5 | 0.0157 | 4 | -0.0277 | 1.22 | 17.71 | ok | 898 |  |
| rev_5 | 20 | 0.0044 | 1 | 0.0464 | 0.00 | 13.15 | ok | 3420 |  |
| ear_drift_60 | 1 | 0.0072 | 23 | 0.0460 | 0.00 | 30.71 | ok | 412 |  |
| ear_drift_60 | 5 | 0.0135 | 4 | 0.0806 | 0.00 | 15.25 | ok | 605 |  |
| ear_drift_60 | 20 | 0.0205 | 1 | 0.1491 | 0.00 | 8.25 | ok | 891 |  |
| ens_mom_ear | 1 | 0.0077 | 23 | 0.0581 | 0.00 | 38.71 | ok | 763 |  |
| ens_mom_ear | 5 | 0.0179 | 4 | 0.0840 | 0.00 | 18.07 | ok | 949 |  |
| ens_mom_ear | 20 | 0.0285 | 1 | 0.1294 | 0.00 | 9.65 | ok | 1347 |  |

## Graduation (Phase 4)

Graduation is the point at which real capital may be considered. It needs every criterion below on
the forward record, and then the owner's explicit decision. Criteria v1.1: fixed on 2026-11-13, and G5
tightened on 2026-11-14 to the better of NIFTYBEES and the momentum fund, before any forward score existed.

There is no champion, so nothing can graduate. Where each challenger stands on the criteria that can already be measured:

| model | scored_sessions | ic_20 | ic_t | t_needed | ic_5 |
|---|---|---|---|---|---|
| ear_drift_60 | 4 of 500 | 0.1481 | 4.70 | 2.0 | 0.0830 |
| ens_mom_ear | 4 of 500 | 0.1574 | 3.44 | 2.0 | 0.0970 |

