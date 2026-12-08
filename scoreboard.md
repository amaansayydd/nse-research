# Scoreboard (forward-only)

Updated 2026-12-08 07:50 IST. Prediction days logged: 17. Days with a matured score: 15.

Only predictions written to `predictions.csv` before their outcome window opened are counted here.
Backtest and dress-rehearsal numbers never appear in this file.

## Rank IC by model and horizon

Target: return from the next session's open to the open h sessions later. `eff_obs` divides the day
count by the horizon because overlapping targets are not independent. An `ic_t` below 2 means nothing
yet. `days needed for t=2` assumes the IC measured so far is the true IC, which early on it is not.

| model | horizon | days | eff_obs | first | last | ic_mean | ic_sd | ic_t | top_excess_mean | top_hit | brier | ic_ex_ref_mean | days needed for t=2 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ear_drift_60 | 1 | 14 | 14.0 | 2026-11-13 | 2026-12-03 | 0.0341 | 0.0699 | 1.83 | 0.23% | 53.27% | 0.2498 | 0.0309 | 17 |
| ear_drift_60 | 5 | 10 | 2.0 | 2026-11-13 | 2026-11-27 | 0.0557 | 0.0564 | 1.40 | 1.59% | 61.83% | 0.2495 | 0.0566 | 21 |
| ens_mom_ear | 1 | 14 | 14.0 | 2026-11-13 | 2026-12-03 | 0.0467 | 0.0891 | 1.96 | 0.09% | 52.57% | 0.2496 | 0.0294 | 15 |
| ens_mom_ear | 5 | 10 | 2.0 | 2026-11-13 | 2026-11-27 | 0.0713 | 0.1083 | 0.93 | 0.39% | 53.20% | 0.2490 | 0.0548 | 46 |
| mom_12_1 | 1 | 15 | 15.0 | 2026-11-12 | 2026-12-03 | 0.0460 | 0.1301 | 1.37 | 0.17% | 53.20% | 0.2497 |  | 32 |
| mom_12_1 | 5 | 11 | 2.2 | 2026-11-12 | 2026-11-27 | 0.0491 | 0.1927 | 0.38 | 1.13% | 57.51% | 0.2494 |  | 308 |
| random | 1 | 15 | 15.0 | 2026-11-12 | 2026-12-03 | 0.0003 | 0.0404 | 0.03 | -0.08% | 48.67% | 0.2500 | -0.0002 | 54693 |
| random | 5 | 11 | 2.2 | 2026-11-12 | 2026-11-27 | 0.0012 | 0.0332 | 0.05 | -0.09% | 48.73% | 0.2500 | 0.0004 | 16135 |
| rev_5 | 1 | 15 | 15.0 | 2026-11-12 | 2026-12-03 | 0.0131 | 0.1351 | 0.38 | -0.01% | 49.73% | 0.2499 | 0.0189 | 424 |
| rev_5 | 5 | 11 | 2.2 | 2026-11-12 | 2026-11-27 | 0.0289 | 0.1204 | 0.36 | -0.17% | 47.27% | 0.2498 | 0.0118 | 346 |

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
| universe, equal weight, all 500 (after costs) | 21d | 0.54% | -0.26% | 8.80% | 3.80% | -0.42% | 6.0 | 2.62% | 0.1 | 0.0 |  |  |
| NIFTYBEES buy and hold (no trading costs) | - | 2.39% | 1.55% | 45.00% | 15.31% | -1.63% |  |  |  |  |  |  |
| MOM30IETF buy and hold (Nifty 200 Momentum 30 fund) | - | -0.00% | -0.42% | -0.00% | 13.52% | -3.59% |  |  |  |  |  |  |
| MOMENTUM50 buy and hold (Nifty 500 Momentum 50 fund) | - | 1.45% | 0.81% | 25.38% | 17.53% | -3.64% |  |  |  |  |  |  |
| Nifty 50 price index (not investable) | - | 2.46% |  | 46.59% | 17.44% | -1.92% |  |  |  |  |  |  |
| random top 20 | 5d | -1.63% | -1.95% | -22.79% | 8.24% | -1.50% | 40.3 | 18.18% | 0.0 | 0.0 | -1.63% | 0.0 |
| random top 20 | 20d | 0.02% | -0.27% | 0.33% | 3.89% | -0.69% | 6.3 | 2.75% | 0.0 | 0.0 | 0.02% | 0.0 |
| mom_12_1 top 20 | 5d | 6.11% | 4.64% | 154.51% | 17.11% | -3.23% | 14.5 | 6.46% | 0.0 | 0.0 | 6.11% | 0.0 |
| mom_12_1 top 20 | 20d | 4.10% | 3.09% | 88.27% | 8.39% | -1.02% | 6.3 | 2.75% | 0.0 | 0.0 | 4.10% | 0.0 |
| rev_5 top 20 | 5d | -1.83% | -2.08% | -25.23% | 13.06% | -4.48% | 39.5 | 17.81% | 0.0 | 0.0 | -1.83% | 0.0 |
| rev_5 top 20 | 20d | 0.35% | 0.05% | 5.65% | 5.62% | -1.26% | 6.3 | 2.75% | 0.0 | 0.0 | 0.35% | 0.0 |
| ear_drift_60 top 20 | 5d | 6.89% | 5.26% | 185.42% | 13.31% | -1.09% | 10.7 | 4.69% | 0.0 | 0.0 | 6.89% | 0.0 |
| ear_drift_60 top 20 | 20d | 3.33% | 2.49% | 67.45% | 7.65% | -0.77% | 5.9 | 2.58% | 0.0 | 0.0 | 3.33% | 0.0 |
| ens_mom_ear top 20 | 5d | 5.61% | 4.25% | 136.37% | 12.59% | -1.86% | 11.5 | 5.10% | 0.0 | 0.0 | 5.61% | 0.0 |
| ens_mom_ear top 20 | 20d | 3.19% | 2.37% | 63.97% | 5.33% | -0.46% | 5.9 | 2.58% | 0.0 | 0.0 | 3.19% | 0.0 |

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
| results_advance_5d | 5 | 8 | 8 | 0 |  |  | 1.96 |  |  | too early: 8 of 250 sessions, 0 of 200 events |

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
| mom_12_1 | 1 | 0.0062 | 15 | 0.0460 | 0.00 | 43.57 | ok | 1064 |  |
| mom_12_1 | 5 | 0.0158 | 3 | 0.0874 | 0.00 | 19.51 | ok | 1175 |  |
| mom_12_1 | 20 | 0.0256 | 0 |  | 0.00 | 10.22 | ok | 1581 |  |
| rev_5 | 1 | 0.0114 | 15 | 0.0131 | 1.67 | 33.22 | ok | 506 |  |
| rev_5 | 5 | 0.0157 | 3 | -0.0350 | 1.11 | 17.71 | ok | 898 |  |
| rev_5 | 20 | 0.0044 | 0 |  | 0.00 | 13.15 | ok | 3420 |  |
| ear_drift_60 | 1 | 0.0072 | 14 | 0.0341 | 0.00 | 30.71 | ok | 412 |  |
| ear_drift_60 | 5 | 0.0135 | 2 | 0.0675 | 0.00 | 15.25 | ok | 605 |  |
| ear_drift_60 | 20 | 0.0205 | 0 |  | 0.00 | 8.25 | ok | 891 |  |
| ens_mom_ear | 1 | 0.0077 | 14 | 0.0467 | 0.00 | 38.71 | ok | 763 |  |
| ens_mom_ear | 5 | 0.0179 | 2 | 0.0318 | 0.00 | 18.07 | ok | 949 |  |
| ens_mom_ear | 20 | 0.0285 | 0 |  | 0.00 | 9.65 | ok | 1347 |  |

## Graduation (Phase 4)

Graduation is the point at which real capital may be considered. It needs every criterion below on
the forward record, and then the owner's explicit decision. Criteria v1.1: fixed on 2026-11-13, and G5
tightened on 2026-11-14 to the better of NIFTYBEES and the momentum fund, before any forward score existed.

There is no champion, so nothing can graduate. Where each challenger stands on the criteria that can already be measured:

| model | scored_sessions | ic_20 | ic_t | t_needed | ic_5 |
|---|---|---|---|---|---|
| ear_drift_60 | 0 of 500 |  |  | 2.0 | 0.0557 |
| ens_mom_ear | 0 of 500 |  |  | 2.0 | 0.0713 |

