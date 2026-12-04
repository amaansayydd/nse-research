# Scoreboard (forward-only)

Updated 2026-12-04 07:46 IST. Prediction days logged: 15. Days with a matured score: 13.

Only predictions written to `predictions.csv` before their outcome window opened are counted here.
Backtest and dress-rehearsal numbers never appear in this file.

## Rank IC by model and horizon

Target: return from the next session's open to the open h sessions later. `eff_obs` divides the day
count by the horizon because overlapping targets are not independent. An `ic_t` below 2 means nothing
yet. `days needed for t=2` assumes the IC measured so far is the true IC, which early on it is not.

| model | horizon | days | eff_obs | first | last | ic_mean | ic_sd | ic_t | top_excess_mean | top_hit | brier | ic_ex_ref_mean | days needed for t=2 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ear_drift_60 | 1 | 12 | 12.0 | 2026-11-13 | 2026-12-01 | 0.0283 | 0.0735 | 1.33 | 0.26% | 54.64% | 0.2498 | 0.0269 | 27 |
| ear_drift_60 | 5 | 8 | 1.6 | 2026-11-13 | 2026-11-25 | 0.0651 | 0.0582 | 1.41 | 1.43% | 61.29% | 0.2494 | 0.0730 | 16 |
| ens_mom_ear | 1 | 12 | 12.0 | 2026-11-13 | 2026-12-01 | 0.0378 | 0.0924 | 1.42 | 0.08% | 52.50% | 0.2497 | 0.0267 | 24 |
| ens_mom_ear | 5 | 8 | 1.6 | 2026-11-13 | 2026-11-25 | 0.0353 | 0.0876 | 0.51 | -0.13% | 48.50% | 0.2495 | 0.0676 | 123 |
| mom_12_1 | 1 | 13 | 13.0 | 2026-11-12 | 2026-12-01 | 0.0386 | 0.1346 | 1.03 | 0.14% | 52.90% | 0.2497 |  | 49 |
| mom_12_1 | 5 | 9 | 1.8 | 2026-11-12 | 2026-11-25 | -0.0066 | 0.1646 | -0.05 | 0.36% | 51.70% | 0.2502 |  | 12446 |
| random | 1 | 13 | 13.0 | 2026-11-12 | 2026-12-01 | -0.0022 | 0.0421 | -0.19 | -0.06% | 48.46% | 0.2500 | -0.0018 | 1482 |
| random | 5 | 9 | 1.8 | 2026-11-12 | 2026-11-25 | 0.0005 | 0.0365 | 0.02 | 0.01% | 50.00% | 0.2500 | 0.0007 | 91705 |
| rev_5 | 1 | 13 | 13.0 | 2026-11-12 | 2026-12-01 | 0.0170 | 0.1396 | 0.44 | 0.02% | 50.00% | 0.2499 | 0.0173 | 270 |
| rev_5 | 5 | 9 | 1.8 | 2026-11-12 | 2026-11-25 | 0.0347 | 0.1238 | 0.38 | -0.26% | 45.56% | 0.2498 | 0.0175 | 255 |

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
| universe, equal weight, all 500 (after costs) | 21d | 0.28% | -0.40% | 5.16% | 3.68% | -0.42% | 6.0 | 2.62% | 0.1 | 0.0 |  |  |
| NIFTYBEES buy and hold (no trading costs) | - | 1.55% | 0.89% | 31.84% | 16.36% | -1.63% |  |  |  |  |  |  |
| MOM30IETF buy and hold (Nifty 200 Momentum 30 fund) | - | 0.26% | -0.17% | 4.74% | 14.50% | -3.59% |  |  |  |  |  |  |
| MOMENTUM50 buy and hold (Nifty 500 Momentum 50 fund) | - | 1.28% | 0.67% | 25.71% | 18.68% | -3.64% |  |  |  |  |  |  |
| Nifty 50 price index (not investable) | - | 1.38% |  | 27.98% | 18.46% | -1.92% |  |  |  |  |  |  |
| random top 20 | 5d | -1.24% | -1.55% | -20.06% | 8.67% | -1.27% | 39.0 | 17.56% | 0.0 | 0.0 | -1.24% | 0.0 |
| random top 20 | 20d | -0.07% | -0.30% | -1.22% | 3.77% | -0.52% | 6.3 | 2.75% | 0.0 | 0.0 | -0.07% | 0.0 |
| mom_12_1 top 20 | 5d | 4.39% | 3.28% | 116.73% | 18.14% | -3.23% | 15.1 | 6.73% | 0.0 | 0.0 | 4.39% | 0.0 |
| mom_12_1 top 20 | 20d | 3.18% | 2.38% | 75.82% | 8.89% | -1.02% | 6.3 | 2.75% | 0.0 | 0.0 | 3.18% | 0.0 |
| rev_5 top 20 | 5d | -1.33% | -1.59% | -21.39% | 13.91% | -4.48% | 38.8 | 17.49% | 0.0 | 0.0 | -1.33% | 0.0 |
| rev_5 top 20 | 20d | 0.50% | 0.20% | 9.43% | 5.27% | -1.26% | 6.3 | 2.75% | 0.0 | 0.0 | 0.50% | 0.0 |
| ear_drift_60 top 20 | 5d | 5.74% | 4.35% | 173.30% | 11.60% | -0.76% | 10.6 | 4.65% | 0.0 | 0.0 | 5.74% | 0.0 |
| ear_drift_60 top 20 | 20d | 2.59% | 1.91% | 58.53% | 5.59% | -0.19% | 5.8 | 2.56% | 0.0 | 0.0 | 2.59% | 0.0 |
| ens_mom_ear top 20 | 5d | 4.89% | 3.68% | 136.18% | 13.53% | -1.86% | 11.9 | 5.25% | 0.0 | 0.0 | 4.89% | 0.0 |
| ens_mom_ear top 20 | 20d | 2.63% | 1.96% | 59.62% | 5.70% | -0.46% | 5.8 | 2.56% | 0.0 | 0.0 | 2.63% | 0.0 |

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
| results_advance_5d | 5 | 6 | 6 | 0 |  |  | 1.96 |  |  | too early: 6 of 250 sessions, 0 of 200 events |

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
| mom_12_1 | 1 | 0.0062 | 13 | 0.0386 | 0.00 | 43.57 | ok | 1064 |  |
| mom_12_1 | 5 | 0.0158 | 2 | -0.0087 | 0.22 | 19.51 | ok | 1175 |  |
| mom_12_1 | 20 | 0.0256 | 0 |  | 0.00 | 10.22 | ok | 1581 |  |
| rev_5 | 1 | 0.0114 | 13 | 0.0170 | 1.37 | 33.22 | ok | 506 |  |
| rev_5 | 5 | 0.0157 | 2 | -0.0031 | 0.20 | 17.71 | ok | 898 |  |
| rev_5 | 20 | 0.0044 | 0 |  | 0.00 | 13.15 | ok | 3420 |  |
| ear_drift_60 | 1 | 0.0072 | 12 | 0.0283 | 1.45 | 30.71 | ok | 412 |  |
| ear_drift_60 | 5 | 0.0135 | 2 | 0.0675 | 0.00 | 15.25 | ok | 605 |  |
| ear_drift_60 | 20 | 0.0205 | 0 |  | 0.00 | 8.25 | ok | 891 |  |
| ens_mom_ear | 1 | 0.0077 | 12 | 0.0378 | 0.00 | 38.71 | ok | 763 |  |
| ens_mom_ear | 5 | 0.0179 | 2 | 0.0318 | 0.00 | 18.07 | ok | 949 |  |
| ens_mom_ear | 20 | 0.0285 | 0 |  | 0.00 | 9.65 | ok | 1347 |  |

## Graduation (Phase 4)

Graduation is the point at which real capital may be considered. It needs every criterion below on
the forward record, and then the owner's explicit decision. Criteria v1.1: fixed on 2026-11-13, and G5
tightened on 2026-11-14 to the better of NIFTYBEES and the momentum fund, before any forward score existed.

There is no champion, so nothing can graduate. Where each challenger stands on the criteria that can already be measured:

| model | scored_sessions | ic_20 | ic_t | t_needed | ic_5 |
|---|---|---|---|---|---|
| ear_drift_60 | 0 of 500 |  |  | 2.0 | 0.0651 |
| ens_mom_ear | 0 of 500 |  |  | 2.0 | 0.0353 |

