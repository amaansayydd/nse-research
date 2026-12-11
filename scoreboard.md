# Scoreboard (forward-only)

Updated 2026-12-11 08:00 IST. Prediction days logged: 20. Days with a matured score: 18.

Only predictions written to `predictions.csv` before their outcome window opened are counted here.
Backtest and dress-rehearsal numbers never appear in this file.

## Rank IC by model and horizon

Target: return from the next session's open to the open h sessions later. `eff_obs` divides the day
count by the horizon because overlapping targets are not independent. An `ic_t` below 2 means nothing
yet. `days needed for t=2` assumes the IC measured so far is the true IC, which early on it is not.

| model | horizon | days | eff_obs | first | last | ic_mean | ic_sd | ic_t | top_excess_mean | top_hit | brier | ic_ex_ref_mean | days needed for t=2 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ear_drift_60 | 1 | 17 | 17.0 | 2026-11-13 | 2026-12-08 | 0.0429 | 0.0661 | 2.67 | 0.22% | 52.93% | 0.2498 | 0.0410 | 10 |
| ear_drift_60 | 5 | 13 | 2.6 | 2026-11-13 | 2026-12-02 | 0.0678 | 0.0570 | 1.92 | 1.58% | 61.72% | 0.2494 | 0.0626 | 14 |
| ens_mom_ear | 1 | 17 | 17.0 | 2026-11-13 | 2026-12-08 | 0.0521 | 0.0820 | 2.62 | 0.12% | 52.12% | 0.2496 | 0.0400 | 10 |
| ens_mom_ear | 5 | 13 | 2.6 | 2026-11-13 | 2026-12-02 | 0.0996 | 0.1082 | 1.48 | 0.72% | 54.62% | 0.2485 | 0.0603 | 24 |
| mom_12_1 | 1 | 18 | 18.0 | 2026-11-12 | 2026-12-08 | 0.0440 | 0.1188 | 1.57 | 0.17% | 52.95% | 0.2497 |  | 29 |
| mom_12_1 | 5 | 14 | 2.8 | 2026-11-12 | 2026-12-02 | 0.0801 | 0.1804 | 0.74 | 1.37% | 60.93% | 0.2490 |  | 101 |
| random | 1 | 18 | 18.0 | 2026-11-12 | 2026-12-08 | -0.0033 | 0.0414 | -0.34 | -0.04% | 48.78% | 0.2500 | -0.0036 | 615 |
| random | 5 | 14 | 2.8 | 2026-11-12 | 2026-12-02 | 0.0071 | 0.0353 | 0.34 | -0.17% | 49.00% | 0.2500 | 0.0079 | 498 |
| rev_5 | 1 | 18 | 18.0 | 2026-11-12 | 2026-12-08 | 0.0221 | 0.1245 | 0.75 | 0.03% | 49.33% | 0.2499 | 0.0276 | 127 |
| rev_5 | 5 | 14 | 2.8 | 2026-11-12 | 2026-12-02 | -0.0003 | 0.1211 | -0.00 | -0.34% | 45.86% | 0.2501 | -0.0066 | 4030178 |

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
| universe, equal weight, all 500 (after costs) | 21d | 0.40% | -0.54% | 5.46% | 4.43% | -0.62% | 6.0 | 2.62% | 0.1 | 0.0 |  |  |
| NIFTYBEES buy and hold (no trading costs) | - | 2.02% | 1.26% | 30.42% | 14.36% | -1.63% |  |  |  |  |  |  |
| MOM30IETF buy and hold (Nifty 200 Momentum 30 fund) | - | -0.06% | -0.49% | -0.85% | 12.65% | -3.59% |  |  |  |  |  |  |
| MOMENTUM50 buy and hold (Nifty 500 Momentum 50 fund) | - | 1.56% | 0.89% | 22.75% | 16.20% | -3.64% |  |  |  |  |  |  |
| Nifty 50 price index (not investable) | - | 1.66% |  | 24.41% | 16.41% | -1.92% |  |  |  |  |  |  |
| random top 20 | 5d | -2.07% | -2.39% | -24.20% | 8.16% | -1.87% | 41.5 | 18.73% | 0.0 | 0.0 | -2.07% | 0.0 |
| random top 20 | 20d | -0.29% | -0.59% | -3.76% | 4.88% | -0.81% | 6.3 | 2.75% | 0.0 | 0.0 | -0.29% | 0.0 |
| mom_12_1 top 20 | 5d | 6.64% | 5.06% | 134.56% | 15.77% | -3.23% | 13.2 | 5.90% | 0.0 | 0.0 | 6.64% | 0.0 |
| mom_12_1 top 20 | 20d | 4.26% | 3.18% | 73.99% | 8.08% | -1.02% | 6.3 | 2.75% | 0.0 | 0.0 | 4.26% | 0.0 |
| rev_5 top 20 | 5d | -1.64% | -1.92% | -19.71% | 12.15% | -4.48% | 40.5 | 18.29% | 0.0 | 0.0 | -1.64% | 0.0 |
| rev_5 top 20 | 20d | 0.02% | -0.31% | 0.24% | 5.97% | -1.26% | 6.3 | 2.75% | 0.0 | 0.0 | 0.02% | 0.0 |
| ear_drift_60 top 20 | 5d | 7.55% | 5.78% | 162.53% | 12.58% | -1.09% | 9.6 | 4.22% | 0.0 | 0.0 | 7.55% | 0.0 |
| ear_drift_60 top 20 | 20d | 3.49% | 2.58% | 57.71% | 7.40% | -0.77% | 6.0 | 2.61% | 0.0 | 0.0 | 3.49% | 0.0 |
| ens_mom_ear top 20 | 5d | 6.90% | 5.27% | 142.36% | 11.71% | -1.86% | 10.8 | 4.78% | 0.0 | 0.0 | 6.90% | 0.0 |
| ens_mom_ear top 20 | 20d | 3.59% | 2.66% | 59.67% | 5.35% | -0.46% | 6.0 | 2.61% | 0.0 | 0.0 | 3.59% | 0.0 |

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
| results_advance_5d | 5 | 11 | 11 | 0 |  |  | 1.96 |  |  | too early: 11 of 250 sessions, 0 of 200 events |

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
| mom_12_1 | 1 | 0.0062 | 18 | 0.0440 | 0.00 | 43.57 | ok | 1064 |  |
| mom_12_1 | 5 | 0.0158 | 3 | 0.0874 | 0.00 | 19.51 | ok | 1175 |  |
| mom_12_1 | 20 | 0.0256 | 0 |  | 0.00 | 10.22 | ok | 1581 |  |
| rev_5 | 1 | 0.0114 | 18 | 0.0221 | 0.12 | 33.22 | ok | 506 |  |
| rev_5 | 5 | 0.0157 | 3 | -0.0350 | 1.11 | 17.71 | ok | 898 |  |
| rev_5 | 20 | 0.0044 | 0 |  | 0.00 | 13.15 | ok | 3420 |  |
| ear_drift_60 | 1 | 0.0072 | 17 | 0.0429 | 0.00 | 30.71 | ok | 412 |  |
| ear_drift_60 | 5 | 0.0135 | 3 | 0.0665 | 0.00 | 15.25 | ok | 605 |  |
| ear_drift_60 | 20 | 0.0205 | 0 |  | 0.00 | 8.25 | ok | 891 |  |
| ens_mom_ear | 1 | 0.0077 | 17 | 0.0521 | 0.00 | 38.71 | ok | 763 |  |
| ens_mom_ear | 5 | 0.0179 | 3 | 0.0808 | 0.00 | 18.07 | ok | 949 |  |
| ens_mom_ear | 20 | 0.0285 | 0 |  | 0.00 | 9.65 | ok | 1347 |  |

## Graduation (Phase 4)

Graduation is the point at which real capital may be considered. It needs every criterion below on
the forward record, and then the owner's explicit decision. Criteria v1.1: fixed on 2026-11-13, and G5
tightened on 2026-11-14 to the better of NIFTYBEES and the momentum fund, before any forward score existed.

There is no champion, so nothing can graduate. Where each challenger stands on the criteria that can already be measured:

| model | scored_sessions | ic_20 | ic_t | t_needed | ic_5 |
|---|---|---|---|---|---|
| ear_drift_60 | 0 of 500 |  |  | 2.0 | 0.0678 |
| ens_mom_ear | 0 of 500 |  |  | 2.0 | 0.0996 |

