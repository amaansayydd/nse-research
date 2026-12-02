# Scoreboard (forward-only)

Updated 2026-12-02 22:30 IST. Prediction days logged: 14. Days with a matured score: 12.

Only predictions written to `predictions.csv` before their outcome window opened are counted here.
Backtest and dress-rehearsal numbers never appear in this file.

## Rank IC by model and horizon

Target: return from the next session's open to the open h sessions later. `eff_obs` divides the day
count by the horizon because overlapping targets are not independent. An `ic_t` below 2 means nothing
yet. `days needed for t=2` assumes the IC measured so far is the true IC, which early on it is not.

| model | horizon | days | eff_obs | first | last | ic_mean | ic_sd | ic_t | top_excess_mean | top_hit | brier | ic_ex_ref_mean | days needed for t=2 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ear_drift_60 | 1 | 11 | 11.0 | 2026-11-13 | 2026-11-30 | 0.0275 | 0.0770 | 1.18 | 0.23% | 53.61% | 0.2498 | 0.0294 | 31 |
| ear_drift_60 | 5 | 7 | 1.4 | 2026-11-13 | 2026-11-23 | 0.0777 | 0.0496 | 1.85 | 1.31% | 60.90% | 0.2493 | 0.0894 | 8 |
| ens_mom_ear | 1 | 11 | 11.0 | 2026-11-13 | 2026-11-30 | 0.0234 | 0.0817 | 0.95 | 0.01% | 51.64% | 0.2498 | 0.0282 | 49 |
| ens_mom_ear | 5 | 7 | 1.4 | 2026-11-13 | 2026-11-23 | 0.0163 | 0.0746 | 0.26 | -0.53% | 45.71% | 0.2498 | 0.0800 | 419 |
| mom_12_1 | 1 | 12 | 12.0 | 2026-11-12 | 2026-11-30 | 0.0202 | 0.1223 | 0.57 | 0.08% | 51.02% | 0.2499 |  | 147 |
| mom_12_1 | 5 | 8 | 1.6 | 2026-11-12 | 2026-11-23 | -0.0403 | 0.1389 | -0.37 | -0.33% | 47.96% | 0.2506 |  | 237 |
| random | 1 | 12 | 12.0 | 2026-11-12 | 2026-11-30 | -0.0050 | 0.0428 | -0.40 | -0.06% | 48.33% | 0.2500 | -0.0054 | 297 |
| random | 5 | 8 | 1.6 | 2026-11-12 | 2026-11-23 | 0.0085 | 0.0295 | 0.36 | 0.03% | 50.00% | 0.2500 | 0.0066 | 241 |
| rev_5 | 1 | 12 | 12.0 | 2026-11-12 | 2026-11-30 | 0.0225 | 0.1443 | 0.54 | 0.02% | 50.00% | 0.2499 | 0.0199 | 164 |
| rev_5 | 5 | 8 | 1.6 | 2026-11-12 | 2026-11-23 | 0.0113 | 0.1091 | 0.13 | -0.63% | 42.75% | 0.2500 | -0.0049 | 1856 |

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
| universe, equal weight, all 500 (after costs) | 21d | 0.14% | -0.48% | 2.82% | 3.79% | -0.42% | 6.0 | 2.62% | 0.1 | 0.0 |  |  |
| NIFTYBEES buy and hold (no trading costs) | - | 1.54% | 0.88% | 34.40% | 17.02% | -1.63% |  |  |  |  |  |  |
| MOM30IETF buy and hold (Nifty 200 Momentum 30 fund) | - | -0.23% | -0.65% | -4.28% | 14.93% | -3.59% |  |  |  |  |  |  |
| MOMENTUM50 buy and hold (Nifty 500 Momentum 50 fund) | - | 0.67% | 0.19% | 13.77% | 19.29% | -3.64% |  |  |  |  |  |  |
| Nifty 50 price index (not investable) | - | 1.47% |  | 32.57% | 19.19% | -1.84% |  |  |  |  |  |  |
| random top 20 | 5d | -1.32% | -1.58% | -22.78% | 8.99% | -1.27% | 38.1 | 17.14% | 0.0 | 0.0 | -1.32% | 0.0 |
| random top 20 | 20d | -0.14% | -0.35% | -2.60% | 3.91% | -0.52% | 6.3 | 2.75% | 0.0 | 0.0 | -0.14% | 0.0 |
| mom_12_1 top 20 | 5d | 4.16% | 3.10% | 120.25% | 18.87% | -3.23% | 15.3 | 6.80% | 0.0 | 0.0 | 4.16% | 0.0 |
| mom_12_1 top 20 | 20d | 3.09% | 2.32% | 80.43% | 9.23% | -1.02% | 6.3 | 2.75% | 0.0 | 0.0 | 3.09% | 0.0 |
| rev_5 top 20 | 5d | -0.90% | -1.21% | -16.03% | 14.38% | -4.48% | 37.9 | 17.04% | 0.0 | 0.0 | -0.90% | 0.0 |
| rev_5 top 20 | 20d | 0.29% | 0.03% | 5.80% | 5.42% | -1.26% | 6.3 | 2.75% | 0.0 | 0.0 | 0.29% | 0.0 |
| ear_drift_60 top 20 | 5d | 6.06% | 4.61% | 213.00% | 11.60% | -0.76% | 10.6 | 4.62% | 0.0 | 0.0 | 6.06% | 0.0 |
| ear_drift_60 top 20 | 20d | 2.77% | 2.08% | 69.91% | 5.56% | -0.19% | 5.8 | 2.54% | 0.0 | 0.0 | 2.77% | 0.0 |
| ens_mom_ear top 20 | 5d | 4.05% | 3.02% | 116.07% | 13.91% | -1.86% | 12.2 | 5.39% | 0.0 | 0.0 | 4.05% | 0.0 |
| ens_mom_ear top 20 | 20d | 2.10% | 1.55% | 49.64% | 5.71% | -0.46% | 5.8 | 2.54% | 0.0 | 0.0 | 2.10% | 0.0 |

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
| results_advance_5d | 5 | 5 | 5 | 0 |  |  | 1.96 |  |  | too early: 5 of 250 sessions, 0 of 200 events |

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
| mom_12_1 | 1 | 0.0062 | 12 | 0.0202 | 0.00 | 43.57 | ok | 1064 |  |
| mom_12_1 | 5 | 0.0158 | 2 | -0.0087 | 0.22 | 19.51 | ok | 1175 |  |
| mom_12_1 | 20 | 0.0256 | 0 |  | 0.00 | 10.22 | ok | 1581 |  |
| rev_5 | 1 | 0.0114 | 12 | 0.0225 | 0.90 | 33.22 | ok | 506 |  |
| rev_5 | 5 | 0.0157 | 2 | -0.0031 | 0.20 | 17.71 | ok | 898 |  |
| rev_5 | 20 | 0.0044 | 0 |  | 0.00 | 13.15 | ok | 3420 |  |
| ear_drift_60 | 1 | 0.0072 | 11 | 0.0275 | 1.97 | 30.71 | ok | 412 |  |
| ear_drift_60 | 5 | 0.0135 | 2 | 0.0675 | 0.00 | 15.25 | ok | 605 |  |
| ear_drift_60 | 20 | 0.0205 | 0 |  | 0.00 | 8.25 | ok | 891 |  |
| ens_mom_ear | 1 | 0.0077 | 11 | 0.0234 | 0.00 | 38.71 | ok | 763 |  |
| ens_mom_ear | 5 | 0.0179 | 2 | 0.0318 | 0.00 | 18.07 | ok | 949 |  |
| ens_mom_ear | 20 | 0.0285 | 0 |  | 0.00 | 9.65 | ok | 1347 |  |

## Graduation (Phase 4)

Graduation is the point at which real capital may be considered. It needs every criterion below on
the forward record, and then the owner's explicit decision. Criteria v1.1: fixed on 2026-11-13, and G5
tightened on 2026-11-14 to the better of NIFTYBEES and the momentum fund, before any forward score existed.

There is no champion, so nothing can graduate. Where each challenger stands on the criteria that can already be measured:

| model | scored_sessions | ic_20 | ic_t | t_needed | ic_5 |
|---|---|---|---|---|---|
| ear_drift_60 | 0 of 500 |  |  | 2.0 | 0.0777 |
| ens_mom_ear | 0 of 500 |  |  | 2.0 | 0.0163 |

