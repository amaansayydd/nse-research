# Scoreboard (forward-only)

Updated 2026-12-15 20:44 IST. Prediction days logged: 23. Days with a matured score: 21.

Only predictions written to `predictions.csv` before their outcome window opened are counted here.
Backtest and dress-rehearsal numbers never appear in this file.

## Rank IC by model and horizon

Target: return from the next session's open to the open h sessions later. `eff_obs` divides the day
count by the horizon because overlapping targets are not independent. An `ic_t` below 2 means nothing
yet. `days needed for t=2` assumes the IC measured so far is the true IC, which early on it is not.

| model | horizon | days | eff_obs | first | last | ic_mean | ic_sd | ic_t | top_excess_mean | top_hit | brier | ic_ex_ref_mean | days needed for t=2 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ear_drift_60 | 1 | 20 | 20.0 | 2026-11-13 | 2026-12-11 | 0.0448 | 0.0637 | 3.14 | 0.19% | 52.49% | 0.2497 | 0.0431 | 8 |
| ear_drift_60 | 5 | 16 | 3.2 | 2026-11-13 | 2026-12-07 | 0.0782 | 0.0557 | 2.51 | 1.31% | 59.77% | 0.2493 | 0.0741 | 10 |
| ear_drift_60 | 20 | 1 | 1.0 | 2026-11-13 | 2026-11-13 | 0.1491 |  |  | 3.19% | 54.35% | 0.2483 | 0.1591 |  |
| ens_mom_ear | 1 | 20 | 20.0 | 2026-11-13 | 2026-12-11 | 0.0467 | 0.0782 | 2.67 | 0.07% | 51.00% | 0.2496 | 0.0405 | 11 |
| ens_mom_ear | 5 | 16 | 3.2 | 2026-11-13 | 2026-12-07 | 0.0957 | 0.0975 | 1.76 | 0.63% | 53.75% | 0.2486 | 0.0701 | 21 |
| ens_mom_ear | 20 | 1 | 1.0 | 2026-11-13 | 2026-11-13 | 0.1294 |  |  | 0.80% | 52.00% | 0.2476 | 0.1489 |  |
| mom_12_1 | 1 | 21 | 21.0 | 2026-11-12 | 2026-12-11 | 0.0347 | 0.1121 | 1.42 | 0.11% | 52.09% | 0.2497 |  | 42 |
| mom_12_1 | 5 | 17 | 3.4 | 2026-11-12 | 2026-12-07 | 0.0669 | 0.1655 | 0.75 | 1.09% | 58.94% | 0.2492 |  | 122 |
| mom_12_1 | 20 | 2 | 1.0 | 2026-11-12 | 2026-11-13 | 0.0652 | 0.0234 | 2.79 | 2.23% | 56.12% | 0.2489 |  | 10 |
| random | 1 | 21 | 21.0 | 2026-11-12 | 2026-12-11 | 0.0024 | 0.0415 | 0.26 | -0.04% | 48.67% | 0.2500 | 0.0020 | 1228 |
| random | 5 | 17 | 3.4 | 2026-11-12 | 2026-12-07 | 0.0073 | 0.0319 | 0.42 | -0.11% | 49.18% | 0.2500 | 0.0080 | 384 |
| random | 20 | 2 | 1.0 | 2026-11-12 | 2026-11-13 | -0.0147 | 0.0166 | -0.88 | -0.91% | 46.00% | 0.2500 | -0.0173 | 103 |
| rev_5 | 1 | 21 | 21.0 | 2026-11-12 | 2026-12-11 | 0.0176 | 0.1231 | 0.66 | -0.00% | 48.76% | 0.2500 | 0.0208 | 195 |
| rev_5 | 5 | 17 | 3.4 | 2026-11-12 | 2026-12-07 | 0.0094 | 0.1128 | 0.15 | -0.23% | 46.59% | 0.2500 | 0.0020 | 2877 |
| rev_5 | 20 | 2 | 1.0 | 2026-11-12 | 2026-11-13 | 0.0136 | 0.0463 | 0.29 | 1.35% | 52.00% | 0.2500 | 0.0141 | 920 |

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
| universe, equal weight, all 500 (after costs) | 21d | -0.07% | -1.08% | -0.83% | 4.23% | -1.09% | 5.8 | 2.53% | 0.1 | 0.0 |  |  |
| NIFTYBEES buy and hold (no trading costs) | - | 2.63% | 1.74% | 34.68% | 13.54% | -1.63% |  |  |  |  |  |  |
| MOM30IETF buy and hold (Nifty 200 Momentum 30 fund) | - | -0.26% | -0.68% | -2.91% | 11.83% | -3.59% |  |  |  |  |  |  |
| MOMENTUM50 buy and hold (Nifty 500 Momentum 50 fund) | - | 1.48% | 0.83% | 18.37% | 15.14% | -3.64% |  |  |  |  |  |  |
| Nifty 50 price index (not investable) | - | 2.38% |  | 30.87% | 15.40% | -1.92% |  |  |  |  |  |  |
| random top 20 | 5d | -2.56% | -2.86% | -25.66% | 7.71% | -2.42% | 42.2 | 19.08% | 0.0 | 0.0 | -2.56% | 0.0 |
| random top 20 | 20d | -0.69% | -1.00% | -7.67% | 4.59% | -1.22% | 6.9 | 3.02% | 0.0 | 0.0 | -0.69% | 0.0 |
| mom_12_1 top 20 | 5d | 6.96% | 5.32% | 116.11% | 15.15% | -3.23% | 12.9 | 5.77% | 0.0 | 0.0 | 6.96% | 0.0 |
| mom_12_1 top 20 | 20d | 3.98% | 2.96% | 56.45% | 8.37% | -1.34% | 6.1 | 2.67% | 0.0 | 0.0 | 3.98% | 0.0 |
| rev_5 top 20 | 5d | -2.95% | -3.24% | -29.02% | 11.60% | -4.48% | 41.4 | 18.72% | 0.0 | 0.0 | -2.95% | 0.0 |
| rev_5 top 20 | 20d | -1.47% | -1.76% | -15.64% | 6.39% | -2.32% | 6.8 | 3.00% | 0.0 | 0.0 | -1.47% | 0.0 |
| ear_drift_60 top 20 | 5d | 8.40% | 6.45% | 151.82% | 12.10% | -1.09% | 8.2 | 3.64% | 0.0 | 0.0 | 8.40% | 0.0 |
| ear_drift_60 top 20 | 20d | 3.59% | 2.65% | 49.82% | 7.61% | -1.10% | 5.8 | 2.56% | 0.0 | 0.0 | 3.59% | 0.0 |
| ens_mom_ear top 20 | 5d | 6.66% | 5.08% | 109.35% | 11.35% | -1.86% | 10.0 | 4.43% | 0.0 | 0.0 | 6.66% | 0.0 |
| ens_mom_ear top 20 | 20d | 2.42% | 1.69% | 31.56% | 6.16% | -1.52% | 5.9 | 2.57% | 0.0 | 0.0 | 2.42% | 0.0 |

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
| ear_drift_60 | mom_12_1 | 1 | 1 | 0.1491 |  | 0.0487 | 0.1591 |  | 3.19% | 2.24 | too early: 1 of 250 sessions |
| ens_mom_ear | mom_12_1 | 1 | 1 | 0.1294 |  | 0.0487 | 0.1489 |  | 0.80% | 2.24 | too early: 1 of 250 sessions |

Ensemble weights for the latest prediction: `mom_12_1` 0.499, `ear_drift_60` 0.501. They start equal and move only on matured forward 20-session ICs.

## Observed signals

Logged forward without a shadow slot (Phase 3 rules v1.1). An observed signal cannot become champion and
does not change the challengers' margin. Signals ever observed: 1, which sets `required_t`.
The label "confirmed forward" is read only at 250, 375, 500 ... evaluated sessions and needs 200 scored events,
`t` at least `required_t`, and a mean excess above one round trip of costs, also when entering a session later.
Running numbers between checkpoints decide nothing.

| signal | horizon | sessions | judged_on_sessions | events | mean_excess | t | required_t | after_costs | after_costs_one_session_later | status |
|---|---|---|---|---|---|---|---|---|---|---|
| results_advance_5d | 5 | 14 | 14 | 0 |  |  | 1.96 |  |  | too early: 14 of 250 sessions, 0 of 200 events |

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
| mom_12_1 | 1 | 0.0062 | 21 | 0.0347 | 0.60 | 43.57 | ok | 1064 |  |
| mom_12_1 | 5 | 0.0158 | 4 | 0.0593 | 0.22 | 19.51 | ok | 1175 |  |
| mom_12_1 | 20 | 0.0256 | 1 | 0.0818 | 0.00 | 10.22 | ok | 1581 |  |
| rev_5 | 1 | 0.0114 | 21 | 0.0176 | 1.48 | 33.22 | ok | 506 |  |
| rev_5 | 5 | 0.0157 | 4 | -0.0277 | 1.22 | 17.71 | ok | 898 |  |
| rev_5 | 20 | 0.0044 | 1 | 0.0464 | 0.00 | 13.15 | ok | 3420 |  |
| ear_drift_60 | 1 | 0.0072 | 20 | 0.0448 | 0.00 | 30.71 | ok | 412 |  |
| ear_drift_60 | 5 | 0.0135 | 4 | 0.0806 | 0.00 | 15.25 | ok | 605 |  |
| ear_drift_60 | 20 | 0.0205 | 1 | 0.1491 | 0.00 | 8.25 | ok | 891 |  |
| ens_mom_ear | 1 | 0.0077 | 20 | 0.0467 | 0.00 | 38.71 | ok | 763 |  |
| ens_mom_ear | 5 | 0.0179 | 4 | 0.0840 | 0.00 | 18.07 | ok | 949 |  |
| ens_mom_ear | 20 | 0.0285 | 1 | 0.1294 | 0.00 | 9.65 | ok | 1347 |  |

## Graduation (Phase 4)

Graduation is the point at which real capital may be considered. It needs every criterion below on
the forward record, and then the owner's explicit decision. Criteria v1.1: fixed on 2026-11-13, and G5
tightened on 2026-11-14 to the better of NIFTYBEES and the momentum fund, before any forward score existed.

There is no champion, so nothing can graduate. Where each challenger stands on the criteria that can already be measured:

| model | scored_sessions | ic_20 | ic_t | t_needed | ic_5 |
|---|---|---|---|---|---|
| ear_drift_60 | 1 of 500 | 0.1491 |  | 2.0 | 0.0782 |
| ens_mom_ear | 1 of 500 | 0.1294 |  | 2.0 | 0.0957 |

