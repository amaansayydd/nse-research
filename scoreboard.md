# Scoreboard (forward-only)

Updated 2026-12-29 22:41 IST. Prediction days logged: 32. Days with a matured score: 30.

Only predictions written to `predictions.csv` before their outcome window opened are counted here.
Backtest and dress-rehearsal numbers never appear in this file.

## Rank IC by model and horizon

Target: return from the next session's open to the open h sessions later. `eff_obs` divides the day
count by the horizon because overlapping targets are not independent. An `ic_t` below 2 means nothing
yet. `days needed for t=2` assumes the IC measured so far is the true IC, which early on it is not.

| model | horizon | days | eff_obs | first | last | ic_mean | ic_sd | ic_t | top_excess_mean | top_hit | brier | ic_ex_ref_mean | days needed for t=2 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ear_drift_60 | 1 | 29 | 29.0 | 2026-11-13 | 2026-12-24 | 0.0433 | 0.0593 | 3.93 | 0.15% | 52.34% | 0.2497 | 0.0393 | 8 |
| ear_drift_60 | 5 | 25 | 5.0 | 2026-11-13 | 2026-12-18 | 0.0804 | 0.0485 | 3.71 | 1.03% | 57.69% | 0.2493 | 0.0701 | 7 |
| ear_drift_60 | 20 | 10 | 1.0 | 2026-11-13 | 2026-11-27 | 0.1302 | 0.0251 | 5.18 | 3.47% | 57.11% | 0.2485 | 0.1227 | 3 |
| ens_mom_ear | 1 | 29 | 29.0 | 2026-11-13 | 2026-12-24 | 0.0557 | 0.0854 | 3.51 | 0.10% | 52.48% | 0.2495 | 0.0388 | 9 |
| ens_mom_ear | 5 | 25 | 5.0 | 2026-11-13 | 2026-12-18 | 0.1155 | 0.0952 | 2.71 | 0.66% | 54.56% | 0.2484 | 0.0683 | 14 |
| ens_mom_ear | 20 | 10 | 1.0 | 2026-11-13 | 2026-11-27 | 0.1999 | 0.0390 | 5.12 | 2.20% | 56.20% | 0.2462 | 0.1225 | 3 |
| mom_12_1 | 1 | 30 | 30.0 | 2026-11-12 | 2026-12-24 | 0.0473 | 0.1177 | 2.20 | 0.10% | 53.88% | 0.2497 |  | 25 |
| mom_12_1 | 5 | 26 | 5.2 | 2026-11-12 | 2026-12-18 | 0.0964 | 0.1548 | 1.42 | 0.95% | 58.48% | 0.2488 |  | 52 |
| mom_12_1 | 20 | 11 | 1.0 | 2026-11-12 | 2026-11-27 | 0.1645 | 0.0791 | 2.08 | 4.25% | 62.15% | 0.2471 |  | 19 |
| random | 1 | 30 | 30.0 | 2026-11-12 | 2026-12-24 | -0.0078 | 0.0449 | -0.95 | -0.05% | 48.67% | 0.2500 | -0.0079 | 134 |
| random | 5 | 26 | 5.2 | 2026-11-12 | 2026-12-18 | 0.0062 | 0.0305 | 0.47 | -0.14% | 48.54% | 0.2500 | 0.0049 | 481 |
| random | 20 | 11 | 1.0 | 2026-11-12 | 2026-11-27 | -0.0001 | 0.0348 | -0.00 | -0.08% | 48.73% | 0.2500 | -0.0008 | 10880165 |
| rev_5 | 1 | 30 | 30.0 | 2026-11-12 | 2026-12-24 | 0.0123 | 0.1100 | 0.61 | -0.02% | 48.47% | 0.2500 | 0.0189 | 322 |
| rev_5 | 5 | 26 | 5.2 | 2026-11-12 | 2026-12-18 | -0.0035 | 0.0966 | -0.08 | -0.16% | 46.23% | 0.2502 | -0.0064 | 15066 |
| rev_5 | 20 | 11 | 1.0 | 2026-11-12 | 2026-11-27 | -0.0676 | 0.0742 | -0.91 | -1.32% | 42.73% | 0.2501 | -0.0718 | 96 |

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
| universe, equal weight, all 500 (after costs) | 21d | -3.08% | -4.08% | -22.46% | 6.81% | -4.07% | 4.2 | 1.97% | 0.1 | 0.0 |  |  |
| NIFTYBEES buy and hold (no trading costs) | - | -0.31% | -0.73% | -2.46% | 12.41% | -3.09% |  |  |  |  |  |  |
| MOM30IETF buy and hold (Nifty 200 Momentum 30 fund) | - | -2.06% | -2.47% | -15.57% | 10.91% | -3.59% |  |  |  |  |  |  |
| MOMENTUM50 buy and hold (Nifty 500 Momentum 50 fund) | - | 0.39% | -0.04% | 3.21% | 14.29% | -3.64% |  |  |  |  |  |  |
| Nifty 50 price index (not investable) | - | -0.10% |  | -0.78% | 13.86% | -3.35% |  |  |  |  |  |  |
| random top 20 | 5d | -6.67% | -6.90% | -42.97% | 9.33% | -6.49% | 43.2 | 19.61% | 0.0 | 0.0 | -6.67% | 0.0 |
| random top 20 | 20d | -3.61% | -3.84% | -25.82% | 7.35% | -4.12% | 8.3 | 3.69% | 0.0 | 0.0 | -3.61% | 0.0 |
| mom_12_1 top 20 | 5d | 3.72% | 2.76% | 34.60% | 18.26% | -4.83% | 11.1 | 4.96% | 0.0 | 0.0 | 3.72% | 0.0 |
| mom_12_1 top 20 | 20d | 0.94% | 0.35% | 7.93% | 14.10% | -4.91% | 5.4 | 2.39% | 0.0 | 0.0 | 0.94% | 0.0 |
| rev_5 top 20 | 5d | -7.50% | -7.72% | -46.94% | 11.99% | -7.60% | 42.6 | 19.29% | 0.0 | 0.0 | -7.50% | 0.0 |
| rev_5 top 20 | 20d | -5.21% | -5.43% | -35.27% | 7.87% | -6.02% | 8.1 | 3.62% | 0.0 | 0.0 | -5.21% | 0.0 |
| ear_drift_60 top 20 | 5d | 6.51% | 4.96% | 66.97% | 12.93% | -2.51% | 5.8 | 2.58% | 0.0 | 0.0 | 6.51% | 0.0 |
| ear_drift_60 top 20 | 20d | 2.15% | 1.44% | 18.91% | 10.24% | -2.31% | 4.9 | 2.17% | 0.0 | 0.0 | 2.15% | 0.0 |
| ens_mom_ear top 20 | 5d | 2.25% | 1.59% | 19.79% | 14.65% | -4.91% | 8.2 | 3.66% | 0.0 | 0.0 | 2.25% | 0.0 |
| ens_mom_ear top 20 | 20d | -0.41% | -0.75% | -3.32% | 10.55% | -4.19% | 5.1 | 2.23% | 0.0 | 0.0 | -0.41% | 0.0 |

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
| ear_drift_60 | mom_12_1 | 10 | 10 | 0.1302 | 3.67 | 0.1728 | 0.1227 | 2.87 | 3.47% | 2.24 | too early: 10 of 250 sessions |
| ens_mom_ear | mom_12_1 | 10 | 10 | 0.1999 | 3.62 | 0.1728 | 0.1225 | 3.36 | 2.20% | 2.24 | too early: 10 of 250 sessions |

Ensemble weights for the latest prediction: `mom_12_1` 0.510, `ear_drift_60` 0.490. They start equal and move only on matured forward 20-session ICs.

## Observed signals

Logged forward without a shadow slot (Phase 3 rules v1.1). An observed signal cannot become champion and
does not change the challengers' margin. Signals ever observed: 1, which sets `required_t`.
The label "confirmed forward" is read only at 250, 375, 500 ... evaluated sessions and needs 200 scored events,
`t` at least `required_t`, and a mean excess above one round trip of costs, also when entering a session later.
Running numbers between checkpoints decide nothing.

| signal | horizon | sessions | judged_on_sessions | events | mean_excess | t | required_t | after_costs | after_costs_one_session_later | status |
|---|---|---|---|---|---|---|---|---|---|---|
| results_advance_5d | 5 | 23 | 23 | 0 |  |  | 1.96 |  |  | too early: 23 of 250 sessions, 0 of 200 events |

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
| mom_12_1 | 1 | 0.0062 | 30 | 0.0473 | 1.02 | 43.57 | ok | 1064 |  |
| mom_12_1 | 5 | 0.0158 | 6 | 0.0880 | 0.00 | 19.51 | ok | 1175 |  |
| mom_12_1 | 20 | 0.0256 | 1 | 0.0818 | 0.00 | 10.22 | ok | 1581 |  |
| rev_5 | 1 | 0.0114 | 30 | 0.0123 | 1.94 | 33.22 | ok | 506 |  |
| rev_5 | 5 | 0.0157 | 6 | -0.0309 | 1.99 | 17.71 | ok | 898 |  |
| rev_5 | 20 | 0.0044 | 1 | 0.0464 | 0.00 | 13.15 | ok | 3420 |  |
| ear_drift_60 | 1 | 0.0072 | 29 | 0.0433 | 0.00 | 30.71 | ok | 412 |  |
| ear_drift_60 | 5 | 0.0135 | 5 | 0.0759 | 0.00 | 15.25 | ok | 605 |  |
| ear_drift_60 | 20 | 0.0205 | 1 | 0.1491 | 0.00 | 8.25 | ok | 891 |  |
| ens_mom_ear | 1 | 0.0077 | 29 | 0.0557 | 0.45 | 38.71 | ok | 763 |  |
| ens_mom_ear | 5 | 0.0179 | 5 | 0.1093 | 0.00 | 18.07 | ok | 949 |  |
| ens_mom_ear | 20 | 0.0285 | 1 | 0.1294 | 0.00 | 9.65 | ok | 1347 |  |

## Graduation (Phase 4)

Graduation is the point at which real capital may be considered. It needs every criterion below on
the forward record, and then the owner's explicit decision. Criteria v1.1: fixed on 2026-11-13, and G5
tightened on 2026-11-14 to the better of NIFTYBEES and the momentum fund, before any forward score existed.

There is no champion, so nothing can graduate. Where each challenger stands on the criteria that can already be measured:

| model | scored_sessions | ic_20 | ic_t | t_needed | ic_5 |
|---|---|---|---|---|---|
| ear_drift_60 | 10 of 500 | 0.1302 | 3.67 | 2.0 | 0.0804 |
| ens_mom_ear | 10 of 500 | 0.1999 | 3.62 | 2.0 | 0.1155 |

