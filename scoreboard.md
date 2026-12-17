# Scoreboard (forward-only)

Updated 2026-12-17 07:46 IST. Prediction days logged: 24. Days with a matured score: 22.

Only predictions written to `predictions.csv` before their outcome window opened are counted here.
Backtest and dress-rehearsal numbers never appear in this file.

## Rank IC by model and horizon

Target: return from the next session's open to the open h sessions later. `eff_obs` divides the day
count by the horizon because overlapping targets are not independent. An `ic_t` below 2 means nothing
yet. `days needed for t=2` assumes the IC measured so far is the true IC, which early on it is not.

| model | horizon | days | eff_obs | first | last | ic_mean | ic_sd | ic_t | top_excess_mean | top_hit | brier | ic_ex_ref_mean | days needed for t=2 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ear_drift_60 | 1 | 21 | 21.0 | 2026-11-13 | 2026-12-14 | 0.0451 | 0.0621 | 3.32 | 0.20% | 52.56% | 0.2497 | 0.0428 | 8 |
| ear_drift_60 | 5 | 17 | 3.4 | 2026-11-13 | 2026-12-08 | 0.0818 | 0.0559 | 2.70 | 1.25% | 59.31% | 0.2492 | 0.0774 | 9 |
| ear_drift_60 | 20 | 2 | 1.0 | 2026-11-13 | 2026-11-16 | 0.1577 | 0.0123 | 12.88 | 3.83% | 61.55% | 0.2479 | 0.1611 | 0 |
| ens_mom_ear | 1 | 21 | 21.0 | 2026-11-13 | 2026-12-14 | 0.0475 | 0.0763 | 2.85 | 0.09% | 51.62% | 0.2496 | 0.0401 | 10 |
| ens_mom_ear | 5 | 17 | 3.4 | 2026-11-13 | 2026-12-08 | 0.0955 | 0.0944 | 1.87 | 0.57% | 53.41% | 0.2486 | 0.0728 | 20 |
| ens_mom_ear | 20 | 2 | 1.0 | 2026-11-13 | 2026-11-16 | 0.1499 | 0.0289 | 5.19 | 0.99% | 53.00% | 0.2469 | 0.1530 | 3 |
| mom_12_1 | 1 | 22 | 22.0 | 2026-11-12 | 2026-12-14 | 0.0353 | 0.1095 | 1.51 | 0.11% | 52.41% | 0.2497 |  | 38 |
| mom_12_1 | 5 | 18 | 3.6 | 2026-11-12 | 2026-12-08 | 0.0640 | 0.1610 | 0.75 | 0.97% | 58.05% | 0.2492 |  | 127 |
| mom_12_1 | 20 | 3 | 1.0 | 2026-11-12 | 2026-11-16 | 0.0739 | 0.0223 | 3.31 | 2.24% | 55.10% | 0.2488 |  | 7 |
| random | 1 | 22 | 22.0 | 2026-11-12 | 2026-12-14 | 0.0011 | 0.0409 | 0.13 | -0.04% | 48.73% | 0.2500 | 0.0010 | 5415 |
| random | 5 | 18 | 3.6 | 2026-11-12 | 2026-12-08 | 0.0088 | 0.0316 | 0.53 | -0.11% | 48.89% | 0.2500 | 0.0095 | 257 |
| random | 20 | 3 | 1.0 | 2026-11-12 | 2026-11-16 | -0.0167 | 0.0123 | -1.36 | -0.65% | 48.67% | 0.2500 | -0.0211 | 43 |
| rev_5 | 1 | 22 | 22.0 | 2026-11-12 | 2026-12-14 | 0.0150 | 0.1208 | 0.58 | 0.00% | 48.55% | 0.2500 | 0.0175 | 259 |
| rev_5 | 5 | 18 | 3.6 | 2026-11-12 | 2026-12-08 | 0.0110 | 0.1096 | 0.19 | -0.17% | 46.89% | 0.2500 | 0.0041 | 1975 |
| rev_5 | 20 | 3 | 1.0 | 2026-11-12 | 2026-11-16 | -0.0389 | 0.0967 | -0.40 | -0.41% | 44.67% | 0.2501 | -0.0338 | 495 |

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
| universe, equal weight, all 500 (after costs) | 21d | -0.80% | -1.80% | -8.45% | 4.78% | -1.81% | 5.5 | 2.45% | 0.1 | 0.0 |  |  |
| NIFTYBEES buy and hold (no trading costs) | - | 1.75% | 1.04% | 20.92% | 13.62% | -1.63% |  |  |  |  |  |  |
| MOM30IETF buy and hold (Nifty 200 Momentum 30 fund) | - | -0.74% | -1.16% | -7.82% | 11.67% | -3.59% |  |  |  |  |  |  |
| MOMENTUM50 buy and hold (Nifty 500 Momentum 50 fund) | - | 0.63% | 0.16% | 7.13% | 15.09% | -3.64% |  |  |  |  |  |  |
| Nifty 50 price index (not investable) | - | 1.45% |  | 17.11% | 15.42% | -1.92% |  |  |  |  |  |  |
| random top 20 | 5d | -3.16% | -3.45% | -29.66% | 7.72% | -2.97% | 42.3 | 19.13% | 0.0 | 0.0 | -3.16% | 0.0 |
| random top 20 | 20d | -1.35% | -1.63% | -13.88% | 4.95% | -1.88% | 7.0 | 3.10% | 0.0 | 0.0 | -1.35% | 0.0 |
| mom_12_1 top 20 | 5d | 6.28% | 4.78% | 94.97% | 15.13% | -3.23% | 12.7 | 5.68% | 0.0 | 0.0 | 6.28% | 0.0 |
| mom_12_1 top 20 | 20d | 3.41% | 2.48% | 44.37% | 8.53% | -1.34% | 6.0 | 2.63% | 0.0 | 0.0 | 3.41% | 0.0 |
| rev_5 top 20 | 5d | -3.22% | -3.50% | -30.14% | 11.34% | -4.48% | 41.6 | 18.85% | 0.0 | 0.0 | -3.22% | 0.0 |
| rev_5 top 20 | 20d | -2.00% | -2.25% | -19.85% | 6.43% | -2.84% | 6.9 | 3.04% | 0.0 | 0.0 | -2.00% | 0.0 |
| ear_drift_60 top 20 | 5d | 7.34% | 5.62% | 117.36% | 12.62% | -1.09% | 7.9 | 3.48% | 0.0 | 0.0 | 7.34% | 0.0 |
| ear_drift_60 top 20 | 20d | 2.29% | 1.59% | 28.16% | 8.79% | -1.54% | 5.7 | 2.50% | 0.0 | 0.0 | 2.29% | 0.0 |
| ens_mom_ear top 20 | 5d | 5.88% | 4.46% | 86.98% | 11.61% | -1.86% | 9.8 | 4.37% | 0.0 | 0.0 | 5.88% | 0.0 |
| ens_mom_ear top 20 | 20d | 1.52% | 0.93% | 18.02% | 6.85% | -2.32% | 5.7 | 2.52% | 0.0 | 0.0 | 1.52% | 0.0 |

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
| ear_drift_60 | mom_12_1 | 2 | 2 | 0.1577 | 4.07 | 0.0699 | 0.1611 | 18.63 | 3.83% | 2.24 | too early: 2 of 250 sessions |
| ens_mom_ear | mom_12_1 | 2 | 2 | 0.1499 | 1.64 | 0.0699 | 0.1530 | 8.39 | 0.99% | 2.24 | too early: 2 of 250 sessions |

Ensemble weights for the latest prediction: `mom_12_1` 0.497, `ear_drift_60` 0.503. They start equal and move only on matured forward 20-session ICs.

## Observed signals

Logged forward without a shadow slot (Phase 3 rules v1.1). An observed signal cannot become champion and
does not change the challengers' margin. Signals ever observed: 1, which sets `required_t`.
The label "confirmed forward" is read only at 250, 375, 500 ... evaluated sessions and needs 200 scored events,
`t` at least `required_t`, and a mean excess above one round trip of costs, also when entering a session later.
Running numbers between checkpoints decide nothing.

| signal | horizon | sessions | judged_on_sessions | events | mean_excess | t | required_t | after_costs | after_costs_one_session_later | status |
|---|---|---|---|---|---|---|---|---|---|---|
| results_advance_5d | 5 | 15 | 15 | 0 |  |  | 1.96 |  |  | too early: 15 of 250 sessions, 0 of 200 events |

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
| mom_12_1 | 1 | 0.0062 | 22 | 0.0353 | 0.23 | 43.57 | ok | 1064 |  |
| mom_12_1 | 5 | 0.0158 | 4 | 0.0593 | 0.22 | 19.51 | ok | 1175 |  |
| mom_12_1 | 20 | 0.0256 | 1 | 0.0818 | 0.00 | 10.22 | ok | 1581 |  |
| rev_5 | 1 | 0.0114 | 22 | 0.0150 | 1.87 | 33.22 | ok | 506 |  |
| rev_5 | 5 | 0.0157 | 4 | -0.0277 | 1.22 | 17.71 | ok | 898 |  |
| rev_5 | 20 | 0.0044 | 1 | 0.0464 | 0.00 | 13.15 | ok | 3420 |  |
| ear_drift_60 | 1 | 0.0072 | 21 | 0.0451 | 0.00 | 30.71 | ok | 412 |  |
| ear_drift_60 | 5 | 0.0135 | 4 | 0.0806 | 0.00 | 15.25 | ok | 605 |  |
| ear_drift_60 | 20 | 0.0205 | 1 | 0.1491 | 0.00 | 8.25 | ok | 891 |  |
| ens_mom_ear | 1 | 0.0077 | 21 | 0.0475 | 0.00 | 38.71 | ok | 763 |  |
| ens_mom_ear | 5 | 0.0179 | 4 | 0.0840 | 0.00 | 18.07 | ok | 949 |  |
| ens_mom_ear | 20 | 0.0285 | 1 | 0.1294 | 0.00 | 9.65 | ok | 1347 |  |

## Graduation (Phase 4)

Graduation is the point at which real capital may be considered. It needs every criterion below on
the forward record, and then the owner's explicit decision. Criteria v1.1: fixed on 2026-11-13, and G5
tightened on 2026-11-14 to the better of NIFTYBEES and the momentum fund, before any forward score existed.

There is no champion, so nothing can graduate. Where each challenger stands on the criteria that can already be measured:

| model | scored_sessions | ic_20 | ic_t | t_needed | ic_5 |
|---|---|---|---|---|---|
| ear_drift_60 | 2 of 500 | 0.1577 | 4.07 | 2.0 | 0.0818 |
| ens_mom_ear | 2 of 500 | 0.1499 | 1.64 | 2.0 | 0.0955 |

