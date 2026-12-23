# Scoreboard (forward-only)

Updated 2026-12-23 20:33 IST. Prediction days logged: 29. Days with a matured score: 27.

Only predictions written to `predictions.csv` before their outcome window opened are counted here.
Backtest and dress-rehearsal numbers never appear in this file.

## Rank IC by model and horizon

Target: return from the next session's open to the open h sessions later. `eff_obs` divides the day
count by the horizon because overlapping targets are not independent. An `ic_t` below 2 means nothing
yet. `days needed for t=2` assumes the IC measured so far is the true IC, which early on it is not.

| model | horizon | days | eff_obs | first | last | ic_mean | ic_sd | ic_t | top_excess_mean | top_hit | brier | ic_ex_ref_mean | days needed for t=2 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ear_drift_60 | 1 | 26 | 26.0 | 2026-11-13 | 2026-12-21 | 0.0466 | 0.0609 | 3.90 | 0.19% | 52.84% | 0.2497 | 0.0423 | 7 |
| ear_drift_60 | 5 | 22 | 4.4 | 2026-11-13 | 2026-12-15 | 0.0834 | 0.0503 | 3.48 | 1.12% | 58.29% | 0.2492 | 0.0736 | 7 |
| ear_drift_60 | 20 | 7 | 1.0 | 2026-11-13 | 2026-11-23 | 0.1414 | 0.0151 | 9.36 | 4.37% | 59.01% | 0.2482 | 0.1355 | 1 |
| ens_mom_ear | 1 | 26 | 26.0 | 2026-11-13 | 2026-12-21 | 0.0595 | 0.0869 | 3.49 | 0.10% | 52.77% | 0.2495 | 0.0410 | 9 |
| ens_mom_ear | 5 | 22 | 4.4 | 2026-11-13 | 2026-12-15 | 0.1142 | 0.0968 | 2.47 | 0.67% | 54.36% | 0.2484 | 0.0710 | 14 |
| ens_mom_ear | 20 | 7 | 1.0 | 2026-11-13 | 2026-11-23 | 0.1869 | 0.0399 | 4.68 | 1.72% | 54.00% | 0.2466 | 0.1331 | 4 |
| mom_12_1 | 1 | 27 | 27.0 | 2026-11-12 | 2026-12-21 | 0.0504 | 0.1170 | 2.24 | 0.14% | 53.67% | 0.2497 |  | 22 |
| mom_12_1 | 5 | 23 | 4.6 | 2026-11-12 | 2026-12-15 | 0.0906 | 0.1589 | 1.22 | 1.01% | 58.56% | 0.2489 |  | 62 |
| mom_12_1 | 20 | 8 | 1.0 | 2026-11-12 | 2026-11-23 | 0.1351 | 0.0700 | 1.93 | 3.64% | 59.44% | 0.2477 |  | 21 |
| random | 1 | 27 | 27.0 | 2026-11-12 | 2026-12-21 | 0.0001 | 0.0386 | 0.01 | -0.04% | 48.96% | 0.2500 | 0.0001 | 1055965 |
| random | 5 | 23 | 4.6 | 2026-11-12 | 2026-12-15 | 0.0088 | 0.0302 | 0.62 | -0.13% | 48.96% | 0.2500 | 0.0070 | 237 |
| random | 20 | 8 | 1.0 | 2026-11-12 | 2026-11-23 | -0.0052 | 0.0218 | -0.24 | -0.06% | 48.75% | 0.2500 | -0.0072 | 1383 |
| rev_5 | 1 | 27 | 27.0 | 2026-11-12 | 2026-12-21 | 0.0068 | 0.1134 | 0.31 | 0.02% | 48.52% | 0.2500 | 0.0121 | 1104 |
| rev_5 | 5 | 23 | 4.6 | 2026-11-12 | 2026-12-15 | -0.0001 | 0.1014 | -0.00 | -0.14% | 46.96% | 0.2501 | -0.0051 | 40860934 |
| rev_5 | 20 | 8 | 1.0 | 2026-11-12 | 2026-11-23 | -0.0543 | 0.0786 | -0.69 | -1.26% | 41.50% | 0.2501 | -0.0541 | 167 |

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
| universe, equal weight, all 500 (after costs) | 21d | -1.68% | -2.68% | -14.13% | 6.79% | -3.14% | 4.6 | 2.11% | 0.1 | 0.0 |  |  |
| NIFTYBEES buy and hold (no trading costs) | - | 0.75% | 0.26% | 6.95% | 12.81% | -2.07% |  |  |  |  |  |  |
| MOM30IETF buy and hold (Nifty 200 Momentum 30 fund) | - | -1.16% | -1.58% | -9.96% | 11.36% | -3.59% |  |  |  |  |  |  |
| MOMENTUM50 buy and hold (Nifty 500 Momentum 50 fund) | - | 1.65% | 0.97% | 15.87% | 14.72% | -3.64% |  |  |  |  |  |  |
| Nifty 50 price index (not investable) | - | 0.90% |  | 8.36% | 14.17% | -2.62% |  |  |  |  |  |  |
| random top 20 | 5d | -5.08% | -5.34% | -37.45% | 9.47% | -5.57% | 43.0 | 19.47% | 0.0 | 0.0 | -5.08% | 0.0 |
| random top 20 | 20d | -2.46% | -2.71% | -20.11% | 7.47% | -3.64% | 7.9 | 3.51% | 0.0 | 0.0 | -2.46% | 0.0 |
| mom_12_1 top 20 | 5d | 6.76% | 5.16% | 80.11% | 17.40% | -3.26% | 11.7 | 5.24% | 0.0 | 0.0 | 6.76% | 0.0 |
| mom_12_1 top 20 | 20d | 3.14% | 2.21% | 32.06% | 13.52% | -3.64% | 5.6 | 2.48% | 0.0 | 0.0 | 3.14% | 0.0 |
| rev_5 top 20 | 5d | -4.43% | -4.65% | -33.47% | 11.72% | -4.78% | 42.3 | 19.18% | 0.0 | 0.0 | -4.43% | 0.0 |
| rev_5 top 20 | 20d | -3.55% | -3.81% | -27.79% | 7.96% | -4.83% | 7.8 | 3.46% | 0.0 | 0.0 | -3.55% | 0.0 |
| ear_drift_60 top 20 | 5d | 6.82% | 5.21% | 81.14% | 13.49% | -2.51% | 6.5 | 2.86% | 0.0 | 0.0 | 6.82% | 0.0 |
| ear_drift_60 top 20 | 20d | 2.45% | 1.69% | 24.29% | 10.71% | -2.31% | 5.2 | 2.28% | 0.0 | 0.0 | 2.45% | 0.0 |
| ens_mom_ear top 20 | 5d | 4.12% | 3.07% | 43.85% | 14.59% | -3.29% | 8.8 | 3.90% | 0.0 | 0.0 | 4.12% | 0.0 |
| ens_mom_ear top 20 | 20d | 1.01% | 0.50% | 9.47% | 10.30% | -3.06% | 5.2 | 2.31% | 0.0 | 0.0 | 1.01% | 0.0 |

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
| ear_drift_60 | mom_12_1 | 7 | 7 | 0.1414 | 5.53 | 0.1427 | 0.1355 | 3.78 | 4.37% | 2.24 | too early: 7 of 250 sessions |
| ens_mom_ear | mom_12_1 | 7 | 7 | 0.1869 | 2.77 | 0.1427 | 0.1331 | 4.41 | 1.72% | 2.24 | too early: 7 of 250 sessions |

Ensemble weights for the latest prediction: `mom_12_1` 0.502, `ear_drift_60` 0.498. They start equal and move only on matured forward 20-session ICs.

## Observed signals

Logged forward without a shadow slot (Phase 3 rules v1.1). An observed signal cannot become champion and
does not change the challengers' margin. Signals ever observed: 1, which sets `required_t`.
The label "confirmed forward" is read only at 250, 375, 500 ... evaluated sessions and needs 200 scored events,
`t` at least `required_t`, and a mean excess above one round trip of costs, also when entering a session later.
Running numbers between checkpoints decide nothing.

| signal | horizon | sessions | judged_on_sessions | events | mean_excess | t | required_t | after_costs | after_costs_one_session_later | status |
|---|---|---|---|---|---|---|---|---|---|---|
| results_advance_5d | 5 | 20 | 20 | 0 |  |  | 1.96 |  |  | too early: 20 of 250 sessions, 0 of 200 events |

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
| mom_12_1 | 1 | 0.0062 | 27 | 0.0504 | 0.00 | 43.57 | ok | 1064 |  |
| mom_12_1 | 5 | 0.0158 | 5 | 0.1026 | 0.00 | 19.51 | ok | 1175 |  |
| mom_12_1 | 20 | 0.0256 | 1 | 0.0818 | 0.00 | 10.22 | ok | 1581 |  |
| rev_5 | 1 | 0.0114 | 27 | 0.0068 | 3.34 | 33.22 | ok | 506 |  |
| rev_5 | 5 | 0.0157 | 5 | -0.0358 | 1.87 | 17.71 | ok | 898 |  |
| rev_5 | 20 | 0.0044 | 1 | 0.0464 | 0.00 | 13.15 | ok | 3420 |  |
| ear_drift_60 | 1 | 0.0072 | 26 | 0.0466 | 0.00 | 30.71 | ok | 412 |  |
| ear_drift_60 | 5 | 0.0135 | 5 | 0.0759 | 0.00 | 15.25 | ok | 605 |  |
| ear_drift_60 | 20 | 0.0205 | 1 | 0.1491 | 0.00 | 8.25 | ok | 891 |  |
| ens_mom_ear | 1 | 0.0077 | 26 | 0.0595 | 0.00 | 38.71 | ok | 763 |  |
| ens_mom_ear | 5 | 0.0179 | 5 | 0.1093 | 0.00 | 18.07 | ok | 949 |  |
| ens_mom_ear | 20 | 0.0285 | 1 | 0.1294 | 0.00 | 9.65 | ok | 1347 |  |

## Graduation (Phase 4)

Graduation is the point at which real capital may be considered. It needs every criterion below on
the forward record, and then the owner's explicit decision. Criteria v1.1: fixed on 2026-11-13, and G5
tightened on 2026-11-14 to the better of NIFTYBEES and the momentum fund, before any forward score existed.

There is no champion, so nothing can graduate. Where each challenger stands on the criteria that can already be measured:

| model | scored_sessions | ic_20 | ic_t | t_needed | ic_5 |
|---|---|---|---|---|---|
| ear_drift_60 | 7 of 500 | 0.1414 | 5.53 | 2.0 | 0.0834 |
| ens_mom_ear | 7 of 500 | 0.1869 | 2.77 | 2.0 | 0.1142 |

