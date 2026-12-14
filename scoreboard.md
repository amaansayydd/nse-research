# Scoreboard (forward-only)

Updated 2026-12-14 20:31 IST. Prediction days logged: 22. Days with a matured score: 20.

Only predictions written to `predictions.csv` before their outcome window opened are counted here.
Backtest and dress-rehearsal numbers never appear in this file.

## Rank IC by model and horizon

Target: return from the next session's open to the open h sessions later. `eff_obs` divides the day
count by the horizon because overlapping targets are not independent. An `ic_t` below 2 means nothing
yet. `days needed for t=2` assumes the IC measured so far is the true IC, which early on it is not.

| model | horizon | days | eff_obs | first | last | ic_mean | ic_sd | ic_t | top_excess_mean | top_hit | brier | ic_ex_ref_mean | days needed for t=2 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ear_drift_60 | 1 | 19 | 19.0 | 2026-11-13 | 2026-12-10 | 0.0413 | 0.0634 | 2.84 | 0.19% | 51.99% | 0.2498 | 0.0391 | 9 |
| ear_drift_60 | 5 | 15 | 3.0 | 2026-11-13 | 2026-12-04 | 0.0752 | 0.0564 | 2.31 | 1.40% | 60.56% | 0.2493 | 0.0711 | 11 |
| ens_mom_ear | 1 | 19 | 19.0 | 2026-11-13 | 2026-12-10 | 0.0465 | 0.0803 | 2.52 | 0.09% | 51.16% | 0.2496 | 0.0368 | 12 |
| ens_mom_ear | 5 | 15 | 3.0 | 2026-11-13 | 2026-12-04 | 0.0959 | 0.1009 | 1.65 | 0.68% | 54.27% | 0.2486 | 0.0676 | 22 |
| mom_12_1 | 1 | 20 | 20.0 | 2026-11-12 | 2026-12-10 | 0.0379 | 0.1140 | 1.49 | 0.13% | 52.45% | 0.2497 |  | 36 |
| mom_12_1 | 5 | 16 | 3.2 | 2026-11-12 | 2026-12-04 | 0.0693 | 0.1706 | 0.73 | 1.20% | 59.44% | 0.2492 |  | 121 |
| mom_12_1 | 20 | 1 | 1.0 | 2026-11-12 | 2026-11-12 | 0.0818 |  |  | 2.96% | 61.22% | 0.2484 |  |  |
| random | 1 | 20 | 20.0 | 2026-11-12 | 2026-12-10 | 0.0008 | 0.0419 | 0.08 | -0.03% | 48.90% | 0.2500 | 0.0005 | 12143 |
| random | 5 | 16 | 3.2 | 2026-11-12 | 2026-12-04 | 0.0068 | 0.0329 | 0.37 | -0.17% | 49.00% | 0.2500 | 0.0085 | 466 |
| random | 20 | 1 | 1.0 | 2026-11-12 | 2026-11-12 | -0.0264 |  |  | -1.10% | 40.00% | 0.2500 | -0.0229 |  |
| rev_5 | 1 | 20 | 20.0 | 2026-11-12 | 2026-12-10 | 0.0252 | 0.1211 | 0.93 | 0.04% | 49.10% | 0.2499 | 0.0293 | 92 |
| rev_5 | 5 | 16 | 3.2 | 2026-11-12 | 2026-12-04 | 0.0048 | 0.1148 | 0.07 | -0.29% | 46.00% | 0.2500 | -0.0029 | 11518 |
| rev_5 | 20 | 1 | 1.0 | 2026-11-12 | 2026-11-12 | 0.0464 |  |  | 1.89% | 58.00% | 0.2499 | 0.0420 |  |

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
| universe, equal weight, all 500 (after costs) | 21d | 0.06% | -0.96% | 0.70% | 4.31% | -0.96% | 6.0 | 2.62% | 0.1 | 0.0 |  |  |
| NIFTYBEES buy and hold (no trading costs) | - | 2.31% | 1.49% | 31.54% | 13.86% | -1.63% |  |  |  |  |  |  |
| MOM30IETF buy and hold (Nifty 200 Momentum 30 fund) | - | -0.55% | -0.97% | -6.37% | 12.07% | -3.59% |  |  |  |  |  |  |
| MOMENTUM50 buy and hold (Nifty 500 Momentum 50 fund) | - | 1.26% | 0.66% | 16.23% | 15.50% | -3.64% |  |  |  |  |  |  |
| Nifty 50 price index (not investable) | - | 2.50% |  | 34.47% | 15.76% | -1.92% |  |  |  |  |  |  |
| random top 20 | 5d | -2.61% | -2.91% | -27.20% | 7.88% | -2.42% | 42.0 | 19.00% | 0.0 | 0.0 | -2.61% | 0.0 |
| random top 20 | 20d | -0.64% | -0.94% | -7.41% | 4.70% | -1.16% | 6.6 | 2.89% | 0.0 | 0.0 | -0.64% | 0.0 |
| mom_12_1 top 20 | 5d | 5.90% | 4.48% | 99.06% | 15.32% | -3.23% | 13.0 | 5.81% | 0.0 | 0.0 | 5.90% | 0.0 |
| mom_12_1 top 20 | 20d | 3.32% | 2.39% | 47.90% | 8.41% | -1.34% | 6.2 | 2.71% | 0.0 | 0.0 | 3.32% | 0.0 |
| rev_5 top 20 | 5d | -2.53% | -2.82% | -26.44% | 11.83% | -4.48% | 41.0 | 18.56% | 0.0 | 0.0 | -2.53% | 0.0 |
| rev_5 top 20 | 20d | -1.29% | -1.58% | -14.43% | 6.53% | -2.13% | 6.5 | 2.87% | 0.0 | 0.0 | -1.29% | 0.0 |
| ear_drift_60 top 20 | 5d | 7.57% | 5.80% | 140.00% | 12.31% | -1.09% | 8.6 | 3.81% | 0.0 | 0.0 | 7.57% | 0.0 |
| ear_drift_60 top 20 | 20d | 3.17% | 2.30% | 45.45% | 7.75% | -1.10% | 6.0 | 2.62% | 0.0 | 0.0 | 3.17% | 0.0 |
| ens_mom_ear top 20 | 5d | 6.16% | 4.68% | 104.83% | 11.62% | -1.86% | 10.3 | 4.59% | 0.0 | 0.0 | 6.16% | 0.0 |
| ens_mom_ear top 20 | 20d | 2.36% | 1.62% | 32.28% | 6.31% | -1.52% | 6.0 | 2.62% | 0.0 | 0.0 | 2.36% | 0.0 |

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

Ensemble weights for the latest prediction: `mom_12_1` 0.502, `ear_drift_60` 0.498. They start equal and move only on matured forward 20-session ICs.

## Observed signals

Logged forward without a shadow slot (Phase 3 rules v1.1). An observed signal cannot become champion and
does not change the challengers' margin. Signals ever observed: 1, which sets `required_t`.
The label "confirmed forward" is read only at 250, 375, 500 ... evaluated sessions and needs 200 scored events,
`t` at least `required_t`, and a mean excess above one round trip of costs, also when entering a session later.
Running numbers between checkpoints decide nothing.

| signal | horizon | sessions | judged_on_sessions | events | mean_excess | t | required_t | after_costs | after_costs_one_session_later | status |
|---|---|---|---|---|---|---|---|---|---|---|
| results_advance_5d | 5 | 13 | 13 | 0 |  |  | 1.96 |  |  | too early: 13 of 250 sessions, 0 of 200 events |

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
| mom_12_1 | 1 | 0.0062 | 20 | 0.0379 | 0.32 | 43.57 | ok | 1064 |  |
| mom_12_1 | 5 | 0.0158 | 4 | 0.0593 | 0.22 | 19.51 | ok | 1175 |  |
| mom_12_1 | 20 | 0.0256 | 1 | 0.0818 | 0.00 | 10.22 | ok | 1581 |  |
| rev_5 | 1 | 0.0114 | 20 | 0.0252 | 0.30 | 33.22 | ok | 506 |  |
| rev_5 | 5 | 0.0157 | 4 | -0.0277 | 1.22 | 17.71 | ok | 898 |  |
| rev_5 | 20 | 0.0044 | 1 | 0.0464 | 0.00 | 13.15 | ok | 3420 |  |
| ear_drift_60 | 1 | 0.0072 | 19 | 0.0413 | 0.00 | 30.71 | ok | 412 |  |
| ear_drift_60 | 5 | 0.0135 | 3 | 0.0665 | 0.00 | 15.25 | ok | 605 |  |
| ear_drift_60 | 20 | 0.0205 | 0 |  | 0.00 | 8.25 | ok | 891 |  |
| ens_mom_ear | 1 | 0.0077 | 19 | 0.0465 | 0.09 | 38.71 | ok | 763 |  |
| ens_mom_ear | 5 | 0.0179 | 3 | 0.0808 | 0.00 | 18.07 | ok | 949 |  |
| ens_mom_ear | 20 | 0.0285 | 0 |  | 0.00 | 9.65 | ok | 1347 |  |

## Graduation (Phase 4)

Graduation is the point at which real capital may be considered. It needs every criterion below on
the forward record, and then the owner's explicit decision. Criteria v1.1: fixed on 2026-11-13, and G5
tightened on 2026-11-14 to the better of NIFTYBEES and the momentum fund, before any forward score existed.

There is no champion, so nothing can graduate. Where each challenger stands on the criteria that can already be measured:

| model | scored_sessions | ic_20 | ic_t | t_needed | ic_5 |
|---|---|---|---|---|---|
| ear_drift_60 | 0 of 500 |  |  | 2.0 | 0.0752 |
| ens_mom_ear | 0 of 500 |  |  | 2.0 | 0.0959 |

