# Scoreboard (forward-only)

Updated 2026-12-17 20:30 IST. Prediction days logged: 25. Days with a matured score: 23.

Only predictions written to `predictions.csv` before their outcome window opened are counted here.
Backtest and dress-rehearsal numbers never appear in this file.

## Rank IC by model and horizon

Target: return from the next session's open to the open h sessions later. `eff_obs` divides the day
count by the horizon because overlapping targets are not independent. An `ic_t` below 2 means nothing
yet. `days needed for t=2` assumes the IC measured so far is the true IC, which early on it is not.

| model | horizon | days | eff_obs | first | last | ic_mean | ic_sd | ic_t | top_excess_mean | top_hit | brier | ic_ex_ref_mean | days needed for t=2 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ear_drift_60 | 1 | 22 | 22.0 | 2026-11-13 | 2026-12-15 | 0.0422 | 0.0621 | 3.18 | 0.17% | 52.35% | 0.2497 | 0.0391 | 9 |
| ear_drift_60 | 5 | 18 | 3.6 | 2026-11-13 | 2026-12-09 | 0.0811 | 0.0543 | 2.84 | 1.18% | 58.91% | 0.2492 | 0.0764 | 9 |
| ear_drift_60 | 20 | 3 | 1.0 | 2026-11-13 | 2026-11-17 | 0.1534 | 0.0115 | 13.36 | 4.00% | 60.37% | 0.2480 | 0.1545 | 0 |
| ens_mom_ear | 1 | 22 | 22.0 | 2026-11-13 | 2026-12-15 | 0.0473 | 0.0745 | 2.98 | 0.08% | 51.82% | 0.2496 | 0.0371 | 10 |
| ens_mom_ear | 5 | 18 | 3.6 | 2026-11-13 | 2026-12-09 | 0.0921 | 0.0927 | 1.89 | 0.52% | 52.67% | 0.2487 | 0.0714 | 20 |
| ens_mom_ear | 20 | 3 | 1.0 | 2026-11-13 | 2026-11-17 | 0.1516 | 0.0206 | 7.34 | 0.82% | 52.00% | 0.2470 | 0.1481 | 1 |
| mom_12_1 | 1 | 23 | 23.0 | 2026-11-12 | 2026-12-15 | 0.0371 | 0.1073 | 1.66 | 0.11% | 52.53% | 0.2497 |  | 33 |
| mom_12_1 | 5 | 19 | 3.8 | 2026-11-12 | 2026-12-09 | 0.0600 | 0.1575 | 0.74 | 0.88% | 57.14% | 0.2493 |  | 138 |
| mom_12_1 | 20 | 4 | 1.0 | 2026-11-12 | 2026-11-17 | 0.0776 | 0.0197 | 3.94 | 2.15% | 54.59% | 0.2487 |  | 5 |
| random | 1 | 23 | 23.0 | 2026-11-12 | 2026-12-15 | 0.0018 | 0.0401 | 0.22 | -0.03% | 48.96% | 0.2500 | 0.0015 | 1934 |
| random | 5 | 19 | 3.8 | 2026-11-12 | 2026-12-09 | 0.0069 | 0.0319 | 0.42 | -0.08% | 48.53% | 0.2500 | 0.0072 | 425 |
| random | 20 | 4 | 1.0 | 2026-11-12 | 2026-11-17 | -0.0187 | 0.0108 | -1.73 | -0.34% | 48.50% | 0.2500 | -0.0223 | 27 |
| rev_5 | 1 | 23 | 23.0 | 2026-11-12 | 2026-12-15 | 0.0135 | 0.1182 | 0.55 | 0.03% | 48.78% | 0.2500 | 0.0161 | 305 |
| rev_5 | 5 | 19 | 3.8 | 2026-11-12 | 2026-12-09 | 0.0122 | 0.1067 | 0.22 | -0.13% | 46.95% | 0.2500 | 0.0052 | 1539 |
| rev_5 | 20 | 4 | 1.0 | 2026-11-12 | 2026-11-17 | -0.0518 | 0.0831 | -0.62 | -0.62% | 43.00% | 0.2502 | -0.0433 | 206 |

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
| universe, equal weight, all 500 (after costs) | 21d | -0.47% | -1.48% | -4.86% | 4.83% | -1.81% | 5.3 | 2.37% | 0.1 | 0.0 |  |  |
| NIFTYBEES buy and hold (no trading costs) | - | 1.53% | 0.87% | 17.24% | 13.36% | -1.63% |  |  |  |  |  |  |
| MOM30IETF buy and hold (Nifty 200 Momentum 30 fund) | - | -0.39% | -0.81% | -3.98% | 11.48% | -3.59% |  |  |  |  |  |  |
| MOMENTUM50 buy and hold (Nifty 500 Momentum 50 fund) | - | 1.72% | 1.02% | 19.66% | 15.15% | -3.64% |  |  |  |  |  |  |
| Nifty 50 price index (not investable) | - | 1.43% |  | 16.04% | 15.08% | -1.92% |  |  |  |  |  |  |
| random top 20 | 5d | -3.17% | -3.46% | -28.67% | 7.56% | -2.97% | 42.4 | 19.20% | 0.0 | 0.0 | -3.17% | 0.0 |
| random top 20 | 20d | -1.10% | -1.39% | -11.00% | 4.95% | -1.88% | 7.2 | 3.20% | 0.0 | 0.0 | -1.10% | 0.0 |
| mom_12_1 top 20 | 5d | 7.73% | 5.93% | 118.56% | 15.21% | -3.23% | 12.6 | 5.60% | 0.0 | 0.0 | 7.73% | 0.0 |
| mom_12_1 top 20 | 20d | 4.87% | 3.66% | 64.75% | 9.30% | -1.34% | 5.9 | 2.61% | 0.0 | 0.0 | 4.87% | 0.0 |
| rev_5 top 20 | 5d | -2.77% | -3.03% | -25.57% | 11.26% | -4.48% | 42.0 | 19.03% | 0.0 | 0.0 | -2.77% | 0.0 |
| rev_5 top 20 | 20d | -1.86% | -2.13% | -17.91% | 6.33% | -2.84% | 7.1 | 3.12% | 0.0 | 0.0 | -1.86% | 0.0 |
| ear_drift_60 top 20 | 5d | 8.49% | 6.52% | 135.19% | 12.59% | -1.09% | 7.6 | 3.34% | 0.0 | 0.0 | 8.49% | 0.0 |
| ear_drift_60 top 20 | 20d | 3.61% | 2.67% | 45.10% | 9.42% | -1.54% | 5.6 | 2.45% | 0.0 | 0.0 | 3.61% | 0.0 |
| ens_mom_ear top 20 | 5d | 7.43% | 5.69% | 112.29% | 12.02% | -1.86% | 9.7 | 4.31% | 0.0 | 0.0 | 7.43% | 0.0 |
| ens_mom_ear top 20 | 20d | 3.05% | 2.22% | 37.07% | 8.15% | -2.32% | 5.6 | 2.47% | 0.0 | 0.0 | 3.05% | 0.0 |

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
| ear_drift_60 | mom_12_1 | 3 | 3 | 0.1534 | 5.18 | 0.0762 | 0.1545 | 5.17 | 4.00% | 2.24 | too early: 3 of 250 sessions |
| ens_mom_ear | mom_12_1 | 3 | 3 | 0.1516 | 2.84 | 0.0762 | 0.1481 | 6.04 | 0.82% | 2.24 | too early: 3 of 250 sessions |

Ensemble weights for the latest prediction: `mom_12_1` 0.496, `ear_drift_60` 0.504. They start equal and move only on matured forward 20-session ICs.

## Observed signals

Logged forward without a shadow slot (Phase 3 rules v1.1). An observed signal cannot become champion and
does not change the challengers' margin. Signals ever observed: 1, which sets `required_t`.
The label "confirmed forward" is read only at 250, 375, 500 ... evaluated sessions and needs 200 scored events,
`t` at least `required_t`, and a mean excess above one round trip of costs, also when entering a session later.
Running numbers between checkpoints decide nothing.

| signal | horizon | sessions | judged_on_sessions | events | mean_excess | t | required_t | after_costs | after_costs_one_session_later | status |
|---|---|---|---|---|---|---|---|---|---|---|
| results_advance_5d | 5 | 16 | 16 | 0 |  |  | 1.96 |  |  | too early: 16 of 250 sessions, 0 of 200 events |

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
| mom_12_1 | 1 | 0.0062 | 23 | 0.0371 | 0.00 | 43.57 | ok | 1064 |  |
| mom_12_1 | 5 | 0.0158 | 4 | 0.0593 | 0.22 | 19.51 | ok | 1175 |  |
| mom_12_1 | 20 | 0.0256 | 1 | 0.0818 | 0.00 | 10.22 | ok | 1581 |  |
| rev_5 | 1 | 0.0114 | 23 | 0.0135 | 2.08 | 33.22 | ok | 506 |  |
| rev_5 | 5 | 0.0157 | 4 | -0.0277 | 1.22 | 17.71 | ok | 898 |  |
| rev_5 | 20 | 0.0044 | 1 | 0.0464 | 0.00 | 13.15 | ok | 3420 |  |
| ear_drift_60 | 1 | 0.0072 | 22 | 0.0422 | 0.35 | 30.71 | ok | 412 |  |
| ear_drift_60 | 5 | 0.0135 | 4 | 0.0806 | 0.00 | 15.25 | ok | 605 |  |
| ear_drift_60 | 20 | 0.0205 | 1 | 0.1491 | 0.00 | 8.25 | ok | 891 |  |
| ens_mom_ear | 1 | 0.0077 | 22 | 0.0473 | 0.00 | 38.71 | ok | 763 |  |
| ens_mom_ear | 5 | 0.0179 | 4 | 0.0840 | 0.00 | 18.07 | ok | 949 |  |
| ens_mom_ear | 20 | 0.0285 | 1 | 0.1294 | 0.00 | 9.65 | ok | 1347 |  |

## Graduation (Phase 4)

Graduation is the point at which real capital may be considered. It needs every criterion below on
the forward record, and then the owner's explicit decision. Criteria v1.1: fixed on 2026-11-13, and G5
tightened on 2026-11-14 to the better of NIFTYBEES and the momentum fund, before any forward score existed.

There is no champion, so nothing can graduate. Where each challenger stands on the criteria that can already be measured:

| model | scored_sessions | ic_20 | ic_t | t_needed | ic_5 |
|---|---|---|---|---|---|
| ear_drift_60 | 3 of 500 | 0.1534 | 5.18 | 2.0 | 0.0811 |
| ens_mom_ear | 3 of 500 | 0.1516 | 2.84 | 2.0 | 0.0921 |

