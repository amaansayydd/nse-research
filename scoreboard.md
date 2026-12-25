# Scoreboard (forward-only)

Updated 2026-12-25 22:38 IST. Prediction days logged: 30. Days with a matured score: 28.

Only predictions written to `predictions.csv` before their outcome window opened are counted here.
Backtest and dress-rehearsal numbers never appear in this file.

## Rank IC by model and horizon

Target: return from the next session's open to the open h sessions later. `eff_obs` divides the day
count by the horizon because overlapping targets are not independent. An `ic_t` below 2 means nothing
yet. `days needed for t=2` assumes the IC measured so far is the true IC, which early on it is not.

| model | horizon | days | eff_obs | first | last | ic_mean | ic_sd | ic_t | top_excess_mean | top_hit | brier | ic_ex_ref_mean | days needed for t=2 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ear_drift_60 | 1 | 27 | 27.0 | 2026-11-13 | 2026-12-22 | 0.0445 | 0.0607 | 3.81 | 0.16% | 52.66% | 0.2497 | 0.0390 | 7 |
| ear_drift_60 | 5 | 23 | 4.6 | 2026-11-13 | 2026-12-16 | 0.0837 | 0.0492 | 3.65 | 1.10% | 58.28% | 0.2492 | 0.0728 | 7 |
| ear_drift_60 | 20 | 8 | 1.0 | 2026-11-13 | 2026-11-25 | 0.1352 | 0.0226 | 5.98 | 4.06% | 58.39% | 0.2484 | 0.1285 | 2 |
| ens_mom_ear | 1 | 27 | 27.0 | 2026-11-13 | 2026-12-22 | 0.0614 | 0.0858 | 3.72 | 0.12% | 53.11% | 0.2495 | 0.0384 | 8 |
| ens_mom_ear | 5 | 23 | 4.6 | 2026-11-13 | 2026-12-16 | 0.1195 | 0.0980 | 2.62 | 0.69% | 54.70% | 0.2483 | 0.0707 | 13 |
| ens_mom_ear | 20 | 8 | 1.0 | 2026-11-13 | 2026-11-25 | 0.1937 | 0.0416 | 4.65 | 1.99% | 55.25% | 0.2465 | 0.1273 | 4 |
| mom_12_1 | 1 | 28 | 28.0 | 2026-11-12 | 2026-12-22 | 0.0549 | 0.1172 | 2.48 | 0.17% | 54.52% | 0.2496 |  | 18 |
| mom_12_1 | 5 | 24 | 4.8 | 2026-11-12 | 2026-12-16 | 0.0987 | 0.1604 | 1.35 | 1.07% | 59.01% | 0.2488 |  | 53 |
| mom_12_1 | 20 | 9 | 1.0 | 2026-11-12 | 2026-11-25 | 0.1503 | 0.0798 | 1.88 | 4.12% | 60.54% | 0.2475 |  | 23 |
| random | 1 | 28 | 28.0 | 2026-11-12 | 2026-12-22 | -0.0014 | 0.0387 | -0.19 | -0.05% | 48.71% | 0.2500 | -0.0013 | 3072 |
| random | 5 | 24 | 4.8 | 2026-11-12 | 2026-12-16 | 0.0091 | 0.0295 | 0.67 | -0.11% | 48.92% | 0.2500 | 0.0073 | 211 |
| random | 20 | 9 | 1.0 | 2026-11-12 | 2026-11-25 | -0.0104 | 0.0255 | -0.41 | -0.10% | 48.67% | 0.2500 | -0.0104 | 486 |
| rev_5 | 1 | 28 | 28.0 | 2026-11-12 | 2026-12-22 | 0.0111 | 0.1136 | 0.52 | 0.01% | 48.79% | 0.2500 | 0.0178 | 418 |
| rev_5 | 5 | 24 | 4.8 | 2026-11-12 | 2026-12-16 | 0.0000 | 0.0991 | 0.00 | -0.12% | 47.00% | 0.2501 | -0.0049 | 81583543 |
| rev_5 | 20 | 9 | 1.0 | 2026-11-12 | 2026-11-25 | -0.0530 | 0.0736 | -0.72 | -1.03% | 42.89% | 0.2501 | -0.0561 | 154 |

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
| universe, equal weight, all 500 (after costs) | 21d | -2.40% | -3.40% | -19.06% | 6.96% | -3.40% | 4.5 | 2.06% | 0.1 | 0.0 |  |  |
| NIFTYBEES buy and hold (no trading costs) | - | 0.11% | -0.32% | 0.94% | 12.73% | -2.69% |  |  |  |  |  |  |
| MOM30IETF buy and hold (Nifty 200 Momentum 30 fund) | - | -1.19% | -1.61% | -9.89% | 11.15% | -3.59% |  |  |  |  |  |  |
| MOMENTUM50 buy and hold (Nifty 500 Momentum 50 fund) | - | 1.50% | 0.85% | 13.83% | 14.47% | -3.64% |  |  |  |  |  |  |
| Nifty 50 price index (not investable) | - | -0.07% |  | -0.65% | 14.22% | -3.33% |  |  |  |  |  |  |
| random top 20 | 5d | -5.87% | -6.10% | -40.90% | 9.49% | -5.69% | 43.1 | 19.55% | 0.0 | 0.0 | -5.87% | 0.0 |
| random top 20 | 20d | -3.12% | -3.36% | -24.08% | 7.53% | -3.64% | 8.0 | 3.58% | 0.0 | 0.0 | -3.12% | 0.0 |
| mom_12_1 top 20 | 5d | 7.26% | 5.55% | 83.85% | 17.10% | -3.26% | 11.4 | 5.11% | 0.0 | 0.0 | 7.26% | 0.0 |
| mom_12_1 top 20 | 20d | 3.48% | 2.49% | 34.57% | 13.29% | -3.64% | 5.5 | 2.43% | 0.0 | 0.0 | 3.48% | 0.0 |
| rev_5 top 20 | 5d | -5.65% | -5.87% | -39.66% | 11.98% | -5.75% | 42.5 | 19.27% | 0.0 | 0.0 | -5.65% | 0.0 |
| rev_5 top 20 | 20d | -4.23% | -4.48% | -31.33% | 8.00% | -5.05% | 8.0 | 3.54% | 0.0 | 0.0 | -4.23% | 0.0 |
| ear_drift_60 top 20 | 5d | 6.59% | 5.02% | 74.12% | 13.32% | -2.51% | 6.3 | 2.76% | 0.0 | 0.0 | 6.59% | 0.0 |
| ear_drift_60 top 20 | 20d | 2.17% | 1.46% | 20.49% | 10.57% | -2.31% | 5.1 | 2.24% | 0.0 | 0.0 | 2.17% | 0.0 |
| ens_mom_ear top 20 | 5d | 4.25% | 3.17% | 43.57% | 14.33% | -3.29% | 8.5 | 3.81% | 0.0 | 0.0 | 4.25% | 0.0 |
| ens_mom_ear top 20 | 20d | 1.12% | 0.60% | 10.20% | 10.12% | -3.06% | 5.2 | 2.27% | 0.0 | 0.0 | 1.12% | 0.0 |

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
| ear_drift_60 | mom_12_1 | 8 | 8 | 0.1352 | 3.78 | 0.1588 | 0.1285 | 2.90 | 4.06% | 2.24 | too early: 8 of 250 sessions |
| ens_mom_ear | mom_12_1 | 8 | 8 | 0.1937 | 2.94 | 0.1588 | 0.1273 | 3.46 | 1.99% | 2.24 | too early: 8 of 250 sessions |

Ensemble weights for the latest prediction: `mom_12_1` 0.506, `ear_drift_60` 0.494. They start equal and move only on matured forward 20-session ICs.

## Observed signals

Logged forward without a shadow slot (Phase 3 rules v1.1). An observed signal cannot become champion and
does not change the challengers' margin. Signals ever observed: 1, which sets `required_t`.
The label "confirmed forward" is read only at 250, 375, 500 ... evaluated sessions and needs 200 scored events,
`t` at least `required_t`, and a mean excess above one round trip of costs, also when entering a session later.
Running numbers between checkpoints decide nothing.

| signal | horizon | sessions | judged_on_sessions | events | mean_excess | t | required_t | after_costs | after_costs_one_session_later | status |
|---|---|---|---|---|---|---|---|---|---|---|
| results_advance_5d | 5 | 21 | 21 | 0 |  |  | 1.96 |  |  | too early: 21 of 250 sessions, 0 of 200 events |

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
| mom_12_1 | 1 | 0.0062 | 28 | 0.0549 | 0.00 | 43.57 | ok | 1064 |  |
| mom_12_1 | 5 | 0.0158 | 5 | 0.1026 | 0.00 | 19.51 | ok | 1175 |  |
| mom_12_1 | 20 | 0.0256 | 1 | 0.0818 | 0.00 | 10.22 | ok | 1581 |  |
| rev_5 | 1 | 0.0114 | 28 | 0.0111 | 2.32 | 33.22 | ok | 506 |  |
| rev_5 | 5 | 0.0157 | 5 | -0.0358 | 1.87 | 17.71 | ok | 898 |  |
| rev_5 | 20 | 0.0044 | 1 | 0.0464 | 0.00 | 13.15 | ok | 3420 |  |
| ear_drift_60 | 1 | 0.0072 | 27 | 0.0445 | 0.22 | 30.71 | ok | 412 |  |
| ear_drift_60 | 5 | 0.0135 | 5 | 0.0759 | 0.00 | 15.25 | ok | 605 |  |
| ear_drift_60 | 20 | 0.0205 | 1 | 0.1491 | 0.00 | 8.25 | ok | 891 |  |
| ens_mom_ear | 1 | 0.0077 | 27 | 0.0614 | 0.00 | 38.71 | ok | 763 |  |
| ens_mom_ear | 5 | 0.0179 | 5 | 0.1093 | 0.00 | 18.07 | ok | 949 |  |
| ens_mom_ear | 20 | 0.0285 | 1 | 0.1294 | 0.00 | 9.65 | ok | 1347 |  |

## Graduation (Phase 4)

Graduation is the point at which real capital may be considered. It needs every criterion below on
the forward record, and then the owner's explicit decision. Criteria v1.1: fixed on 2026-11-13, and G5
tightened on 2026-11-14 to the better of NIFTYBEES and the momentum fund, before any forward score existed.

There is no champion, so nothing can graduate. Where each challenger stands on the criteria that can already be measured:

| model | scored_sessions | ic_20 | ic_t | t_needed | ic_5 |
|---|---|---|---|---|---|
| ear_drift_60 | 8 of 500 | 0.1352 | 3.78 | 2.0 | 0.0837 |
| ens_mom_ear | 8 of 500 | 0.1937 | 2.94 | 2.0 | 0.1195 |

