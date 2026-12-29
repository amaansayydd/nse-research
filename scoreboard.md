# Scoreboard (forward-only)

Updated 2026-12-29 07:49 IST. Prediction days logged: 31. Days with a matured score: 29.

Only predictions written to `predictions.csv` before their outcome window opened are counted here.
Backtest and dress-rehearsal numbers never appear in this file.

## Rank IC by model and horizon

Target: return from the next session's open to the open h sessions later. `eff_obs` divides the day
count by the horizon because overlapping targets are not independent. An `ic_t` below 2 means nothing
yet. `days needed for t=2` assumes the IC measured so far is the true IC, which early on it is not.

| model | horizon | days | eff_obs | first | last | ic_mean | ic_sd | ic_t | top_excess_mean | top_hit | brier | ic_ex_ref_mean | days needed for t=2 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ear_drift_60 | 1 | 28 | 28.0 | 2026-11-13 | 2026-12-23 | 0.0427 | 0.0603 | 3.75 | 0.16% | 52.70% | 0.2497 | 0.0374 | 8 |
| ear_drift_60 | 5 | 24 | 4.8 | 2026-11-13 | 2026-12-17 | 0.0817 | 0.0491 | 3.65 | 1.07% | 57.85% | 0.2492 | 0.0708 | 7 |
| ear_drift_60 | 20 | 9 | 1.0 | 2026-11-13 | 2026-11-26 | 0.1298 | 0.0266 | 4.88 | 3.75% | 57.23% | 0.2485 | 0.1223 | 3 |
| ens_mom_ear | 1 | 28 | 28.0 | 2026-11-13 | 2026-12-23 | 0.0587 | 0.0853 | 3.64 | 0.12% | 53.00% | 0.2495 | 0.0365 | 8 |
| ens_mom_ear | 5 | 24 | 4.8 | 2026-11-13 | 2026-12-17 | 0.1187 | 0.0959 | 2.71 | 0.69% | 54.58% | 0.2484 | 0.0690 | 13 |
| ens_mom_ear | 20 | 9 | 1.0 | 2026-11-13 | 2026-11-26 | 0.1976 | 0.0407 | 4.86 | 2.13% | 55.78% | 0.2464 | 0.1218 | 3 |
| mom_12_1 | 1 | 29 | 29.0 | 2026-11-12 | 2026-12-23 | 0.0530 | 0.1156 | 2.47 | 0.17% | 54.75% | 0.2496 |  | 19 |
| mom_12_1 | 5 | 25 | 5.0 | 2026-11-12 | 2026-12-17 | 0.0996 | 0.1571 | 1.42 | 1.06% | 58.86% | 0.2488 |  | 50 |
| mom_12_1 | 20 | 10 | 1.0 | 2026-11-12 | 2026-11-26 | 0.1611 | 0.0826 | 1.95 | 4.36% | 62.04% | 0.2472 |  | 21 |
| random | 1 | 29 | 29.0 | 2026-11-12 | 2026-12-23 | -0.0055 | 0.0439 | -0.67 | -0.06% | 48.55% | 0.2500 | -0.0055 | 256 |
| random | 5 | 25 | 5.0 | 2026-11-12 | 2026-12-17 | 0.0083 | 0.0292 | 0.64 | -0.12% | 48.72% | 0.2500 | 0.0066 | 246 |
| random | 20 | 10 | 1.0 | 2026-11-12 | 2026-11-26 | -0.0076 | 0.0256 | -0.30 | -0.14% | 48.40% | 0.2500 | -0.0080 | 907 |
| rev_5 | 1 | 29 | 29.0 | 2026-11-12 | 2026-12-23 | 0.0106 | 0.1116 | 0.51 | -0.02% | 48.69% | 0.2500 | 0.0174 | 444 |
| rev_5 | 5 | 25 | 5.0 | 2026-11-12 | 2026-12-17 | -0.0034 | 0.0986 | -0.08 | -0.15% | 46.48% | 0.2502 | -0.0069 | 16902 |
| rev_5 | 20 | 10 | 1.0 | 2026-11-12 | 2026-11-26 | -0.0586 | 0.0716 | -0.82 | -1.12% | 43.20% | 0.2501 | -0.0639 | 119 |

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
| universe, equal weight, all 500 (after costs) | 21d | -2.67% | -3.67% | -20.33% | 6.86% | -3.66% | 4.3 | 2.01% | 0.1 | 0.0 |  |  |
| NIFTYBEES buy and hold (no trading costs) | - | 0.25% | -0.17% | 2.12% | 12.52% | -2.69% |  |  |  |  |  |  |
| MOM30IETF buy and hold (Nifty 200 Momentum 30 fund) | - | -1.77% | -2.19% | -13.93% | 11.07% | -3.59% |  |  |  |  |  |  |
| MOMENTUM50 buy and hold (Nifty 500 Momentum 50 fund) | - | 0.50% | 0.06% | 4.28% | 14.53% | -3.64% |  |  |  |  |  |  |
| Nifty 50 price index (not investable) | - | 0.36% |  | 3.07% | 14.03% | -3.33% |  |  |  |  |  |  |
| random top 20 | 5d | -5.93% | -6.15% | -40.16% | 9.34% | -5.74% | 43.2 | 19.60% | 0.0 | 0.0 | -5.93% | 0.0 |
| random top 20 | 20d | -3.17% | -3.41% | -23.74% | 7.41% | -3.69% | 8.2 | 3.63% | 0.0 | 0.0 | -3.17% | 0.0 |
| mom_12_1 top 20 | 5d | 5.00% | 3.77% | 50.66% | 18.14% | -3.65% | 11.2 | 5.02% | 0.0 | 0.0 | 5.00% | 0.0 |
| mom_12_1 top 20 | 20d | 1.62% | 0.93% | 14.47% | 14.19% | -4.27% | 5.5 | 2.42% | 0.0 | 0.0 | 1.62% | 0.0 |
| rev_5 top 20 | 5d | -6.66% | -6.88% | -43.95% | 12.04% | -6.76% | 42.7 | 19.34% | 0.0 | 0.0 | -6.66% | 0.0 |
| rev_5 top 20 | 20d | -4.67% | -4.89% | -33.07% | 7.91% | -5.48% | 8.0 | 3.57% | 0.0 | 0.0 | -4.67% | 0.0 |
| ear_drift_60 top 20 | 5d | 6.78% | 5.17% | 73.45% | 13.08% | -2.51% | 6.0 | 2.67% | 0.0 | 0.0 | 6.78% | 0.0 |
| ear_drift_60 top 20 | 20d | 2.34% | 1.61% | 21.45% | 10.39% | -2.31% | 5.0 | 2.21% | 0.0 | 0.0 | 2.34% | 0.0 |
| ens_mom_ear top 20 | 5d | 2.75% | 1.99% | 25.64% | 14.81% | -4.43% | 8.4 | 3.75% | 0.0 | 0.0 | 2.75% | 0.0 |
| ens_mom_ear top 20 | 20d | -0.23% | -0.59% | -1.90% | 10.71% | -4.01% | 5.1 | 2.25% | 0.0 | 0.0 | -0.23% | 0.0 |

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
| ear_drift_60 | mom_12_1 | 9 | 9 | 0.1298 | 3.27 | 0.1699 | 0.1223 | 2.56 | 3.75% | 2.24 | too early: 9 of 250 sessions |
| ens_mom_ear | mom_12_1 | 9 | 9 | 0.1976 | 3.26 | 0.1699 | 0.1218 | 3.00 | 2.13% | 2.24 | too early: 9 of 250 sessions |

Ensemble weights for the latest prediction: `mom_12_1` 0.509, `ear_drift_60` 0.491. They start equal and move only on matured forward 20-session ICs.

## Observed signals

Logged forward without a shadow slot (Phase 3 rules v1.1). An observed signal cannot become champion and
does not change the challengers' margin. Signals ever observed: 1, which sets `required_t`.
The label "confirmed forward" is read only at 250, 375, 500 ... evaluated sessions and needs 200 scored events,
`t` at least `required_t`, and a mean excess above one round trip of costs, also when entering a session later.
Running numbers between checkpoints decide nothing.

| signal | horizon | sessions | judged_on_sessions | events | mean_excess | t | required_t | after_costs | after_costs_one_session_later | status |
|---|---|---|---|---|---|---|---|---|---|---|
| results_advance_5d | 5 | 22 | 22 | 0 |  |  | 1.96 |  |  | too early: 22 of 250 sessions, 0 of 200 events |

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
| mom_12_1 | 1 | 0.0062 | 29 | 0.0530 | 0.03 | 43.57 | ok | 1064 |  |
| mom_12_1 | 5 | 0.0158 | 5 | 0.1026 | 0.00 | 19.51 | ok | 1175 |  |
| mom_12_1 | 20 | 0.0256 | 1 | 0.0818 | 0.00 | 10.22 | ok | 1581 |  |
| rev_5 | 1 | 0.0114 | 29 | 0.0106 | 2.40 | 33.22 | ok | 506 |  |
| rev_5 | 5 | 0.0157 | 5 | -0.0358 | 1.87 | 17.71 | ok | 898 |  |
| rev_5 | 20 | 0.0044 | 1 | 0.0464 | 0.00 | 13.15 | ok | 3420 |  |
| ear_drift_60 | 1 | 0.0072 | 28 | 0.0427 | 0.36 | 30.71 | ok | 412 |  |
| ear_drift_60 | 5 | 0.0135 | 5 | 0.0759 | 0.00 | 15.25 | ok | 605 |  |
| ear_drift_60 | 20 | 0.0205 | 1 | 0.1491 | 0.00 | 8.25 | ok | 891 |  |
| ens_mom_ear | 1 | 0.0077 | 28 | 0.0587 | 0.15 | 38.71 | ok | 763 |  |
| ens_mom_ear | 5 | 0.0179 | 5 | 0.1093 | 0.00 | 18.07 | ok | 949 |  |
| ens_mom_ear | 20 | 0.0285 | 1 | 0.1294 | 0.00 | 9.65 | ok | 1347 |  |

## Graduation (Phase 4)

Graduation is the point at which real capital may be considered. It needs every criterion below on
the forward record, and then the owner's explicit decision. Criteria v1.1: fixed on 2026-11-13, and G5
tightened on 2026-11-14 to the better of NIFTYBEES and the momentum fund, before any forward score existed.

There is no champion, so nothing can graduate. Where each challenger stands on the criteria that can already be measured:

| model | scored_sessions | ic_20 | ic_t | t_needed | ic_5 |
|---|---|---|---|---|---|
| ear_drift_60 | 9 of 500 | 0.1298 | 3.27 | 2.0 | 0.0817 |
| ens_mom_ear | 9 of 500 | 0.1976 | 3.26 | 2.0 | 0.1187 |

