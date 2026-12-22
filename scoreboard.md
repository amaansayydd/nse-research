# Scoreboard (forward-only)

Updated 2026-12-22 07:45 IST. Prediction days logged: 27. Days with a matured score: 25.

Only predictions written to `predictions.csv` before their outcome window opened are counted here.
Backtest and dress-rehearsal numbers never appear in this file.

## Rank IC by model and horizon

Target: return from the next session's open to the open h sessions later. `eff_obs` divides the day
count by the horizon because overlapping targets are not independent. An `ic_t` below 2 means nothing
yet. `days needed for t=2` assumes the IC measured so far is the true IC, which early on it is not.

| model | horizon | days | eff_obs | first | last | ic_mean | ic_sd | ic_t | top_excess_mean | top_hit | brier | ic_ex_ref_mean | days needed for t=2 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ear_drift_60 | 1 | 24 | 24.0 | 2026-11-13 | 2026-12-17 | 0.0469 | 0.0622 | 3.69 | 0.19% | 53.16% | 0.2497 | 0.0414 | 7 |
| ear_drift_60 | 5 | 20 | 4.0 | 2026-11-13 | 2026-12-11 | 0.0847 | 0.0525 | 3.23 | 1.16% | 58.42% | 0.2492 | 0.0770 | 8 |
| ear_drift_60 | 20 | 5 | 1.0 | 2026-11-13 | 2026-11-19 | 0.1478 | 0.0122 | 12.09 | 4.44% | 60.22% | 0.2482 | 0.1451 | 1 |
| ens_mom_ear | 1 | 24 | 24.0 | 2026-11-13 | 2026-12-17 | 0.0619 | 0.0893 | 3.40 | 0.14% | 53.17% | 0.2495 | 0.0402 | 8 |
| ens_mom_ear | 5 | 20 | 4.0 | 2026-11-13 | 2026-12-11 | 0.1049 | 0.0967 | 2.17 | 0.58% | 53.20% | 0.2485 | 0.0730 | 17 |
| ens_mom_ear | 20 | 5 | 1.0 | 2026-11-13 | 2026-11-19 | 0.1692 | 0.0317 | 5.34 | 1.16% | 51.20% | 0.2470 | 0.1415 | 3 |
| mom_12_1 | 1 | 25 | 25.0 | 2026-11-12 | 2026-12-17 | 0.0540 | 0.1208 | 2.23 | 0.19% | 53.88% | 0.2496 |  | 20 |
| mom_12_1 | 5 | 21 | 4.2 | 2026-11-12 | 2026-12-11 | 0.0756 | 0.1582 | 0.98 | 0.93% | 57.92% | 0.2491 |  | 88 |
| mom_12_1 | 20 | 6 | 1.0 | 2026-11-12 | 2026-11-19 | 0.1039 | 0.0467 | 2.22 | 2.78% | 56.80% | 0.2483 |  | 16 |
| random | 1 | 25 | 25.0 | 2026-11-12 | 2026-12-17 | 0.0006 | 0.0394 | 0.07 | -0.04% | 48.96% | 0.2500 | 0.0004 | 20217 |
| random | 5 | 21 | 4.2 | 2026-11-12 | 2026-12-11 | 0.0073 | 0.0307 | 0.49 | -0.12% | 48.67% | 0.2500 | 0.0063 | 357 |
| random | 20 | 6 | 1.0 | 2026-11-12 | 2026-11-19 | -0.0078 | 0.0208 | -0.37 | -0.14% | 49.33% | 0.2500 | -0.0110 | 569 |
| rev_5 | 1 | 25 | 25.0 | 2026-11-12 | 2026-12-17 | 0.0109 | 0.1170 | 0.46 | 0.03% | 49.12% | 0.2500 | 0.0151 | 463 |
| rev_5 | 5 | 21 | 4.2 | 2026-11-12 | 2026-12-11 | 0.0069 | 0.1029 | 0.14 | -0.13% | 46.67% | 0.2501 | 0.0009 | 4481 |
| rev_5 | 20 | 6 | 1.0 | 2026-11-12 | 2026-11-19 | -0.0784 | 0.0765 | -1.02 | -1.55% | 40.33% | 0.2502 | -0.0707 | 76 |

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
| universe, equal weight, all 500 (after costs) | 21d | -0.99% | -1.99% | -9.17% | 5.85% | -1.99% | 4.9 | 2.23% | 0.1 | 0.0 |  |  |
| NIFTYBEES buy and hold (no trading costs) | - | 1.22% | 0.63% | 12.45% | 13.23% | -1.63% |  |  |  |  |  |  |
| MOM30IETF buy and hold (Nifty 200 Momentum 30 fund) | - | -0.74% | -1.16% | -6.95% | 11.77% | -3.59% |  |  |  |  |  |  |
| MOMENTUM50 buy and hold (Nifty 500 Momentum 50 fund) | - | 1.69% | 1.00% | 17.61% | 15.21% | -3.64% |  |  |  |  |  |  |
| Nifty 50 price index (not investable) | - | 1.04% |  | 10.55% | 14.65% | -2.25% |  |  |  |  |  |  |
| random top 20 | 5d | -4.06% | -4.31% | -33.07% | 7.95% | -3.87% | 42.7 | 19.33% | 0.0 | 0.0 | -4.06% | 0.0 |
| random top 20 | 20d | -1.79% | -2.04% | -16.04% | 6.12% | -2.31% | 7.6 | 3.37% | 0.0 | 0.0 | -1.79% | 0.0 |
| mom_12_1 top 20 | 5d | 8.35% | 6.41% | 117.50% | 15.11% | -3.23% | 12.3 | 5.51% | 0.0 | 0.0 | 8.35% | 0.0 |
| mom_12_1 top 20 | 20d | 5.32% | 4.02% | 65.23% | 9.99% | -1.34% | 5.8 | 2.56% | 0.0 | 0.0 | 5.32% | 0.0 |
| rev_5 top 20 | 5d | -3.76% | -3.99% | -31.03% | 11.84% | -4.48% | 42.2 | 19.13% | 0.0 | 0.0 | -3.76% | 0.0 |
| rev_5 top 20 | 20d | -2.72% | -3.00% | -23.49% | 7.08% | -3.56% | 7.4 | 3.30% | 0.0 | 0.0 | -2.72% | 0.0 |
| ear_drift_60 top 20 | 5d | 7.38% | 5.65% | 99.41% | 13.42% | -1.53% | 7.0 | 3.08% | 0.0 | 0.0 | 7.38% | 0.0 |
| ear_drift_60 top 20 | 20d | 2.60% | 1.84% | 28.27% | 10.76% | -1.63% | 5.4 | 2.36% | 0.0 | 0.0 | 2.60% | 0.0 |
| ens_mom_ear top 20 | 5d | 6.96% | 5.32% | 92.05% | 11.82% | -1.86% | 9.1 | 4.07% | 0.0 | 0.0 | 6.96% | 0.0 |
| ens_mom_ear top 20 | 20d | 2.97% | 2.15% | 32.78% | 8.04% | -2.32% | 5.4 | 2.39% | 0.0 | 0.0 | 2.97% | 0.0 |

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
| ear_drift_60 | mom_12_1 | 5 | 5 | 0.1478 | 6.05 | 0.1083 | 0.1451 | 4.58 | 4.44% | 2.24 | too early: 5 of 250 sessions |
| ens_mom_ear | mom_12_1 | 5 | 5 | 0.1692 | 2.67 | 0.1083 | 0.1415 | 6.00 | 1.16% | 2.24 | too early: 5 of 250 sessions |

Ensemble weights for the latest prediction: `mom_12_1` 0.497, `ear_drift_60` 0.503. They start equal and move only on matured forward 20-session ICs.

## Observed signals

Logged forward without a shadow slot (Phase 3 rules v1.1). An observed signal cannot become champion and
does not change the challengers' margin. Signals ever observed: 1, which sets `required_t`.
The label "confirmed forward" is read only at 250, 375, 500 ... evaluated sessions and needs 200 scored events,
`t` at least `required_t`, and a mean excess above one round trip of costs, also when entering a session later.
Running numbers between checkpoints decide nothing.

| signal | horizon | sessions | judged_on_sessions | events | mean_excess | t | required_t | after_costs | after_costs_one_session_later | status |
|---|---|---|---|---|---|---|---|---|---|---|
| results_advance_5d | 5 | 18 | 18 | 0 |  |  | 1.96 |  |  | too early: 18 of 250 sessions, 0 of 200 events |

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
| mom_12_1 | 1 | 0.0062 | 25 | 0.0540 | 0.00 | 43.57 | ok | 1064 |  |
| mom_12_1 | 5 | 0.0158 | 5 | 0.1026 | 0.00 | 19.51 | ok | 1175 |  |
| mom_12_1 | 20 | 0.0256 | 1 | 0.0818 | 0.00 | 10.22 | ok | 1581 |  |
| rev_5 | 1 | 0.0114 | 25 | 0.0109 | 2.50 | 33.22 | ok | 506 |  |
| rev_5 | 5 | 0.0157 | 5 | -0.0358 | 1.87 | 17.71 | ok | 898 |  |
| rev_5 | 20 | 0.0044 | 1 | 0.0464 | 0.00 | 13.15 | ok | 3420 |  |
| ear_drift_60 | 1 | 0.0072 | 24 | 0.0469 | 0.00 | 30.71 | ok | 412 |  |
| ear_drift_60 | 5 | 0.0135 | 4 | 0.0806 | 0.00 | 15.25 | ok | 605 |  |
| ear_drift_60 | 20 | 0.0205 | 1 | 0.1491 | 0.00 | 8.25 | ok | 891 |  |
| ens_mom_ear | 1 | 0.0077 | 24 | 0.0619 | 0.00 | 38.71 | ok | 763 |  |
| ens_mom_ear | 5 | 0.0179 | 4 | 0.0840 | 0.00 | 18.07 | ok | 949 |  |
| ens_mom_ear | 20 | 0.0285 | 1 | 0.1294 | 0.00 | 9.65 | ok | 1347 |  |

## Graduation (Phase 4)

Graduation is the point at which real capital may be considered. It needs every criterion below on
the forward record, and then the owner's explicit decision. Criteria v1.1: fixed on 2026-11-13, and G5
tightened on 2026-11-14 to the better of NIFTYBEES and the momentum fund, before any forward score existed.

There is no champion, so nothing can graduate. Where each challenger stands on the criteria that can already be measured:

| model | scored_sessions | ic_20 | ic_t | t_needed | ic_5 |
|---|---|---|---|---|---|
| ear_drift_60 | 5 of 500 | 0.1478 | 6.05 | 2.0 | 0.0847 |
| ens_mom_ear | 5 of 500 | 0.1692 | 2.67 | 2.0 | 0.1049 |

