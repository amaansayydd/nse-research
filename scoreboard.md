# Scoreboard (forward-only)

Updated 2026-12-30 20:30 IST. Prediction days logged: 33. Days with a matured score: 31.

Only predictions written to `predictions.csv` before their outcome window opened are counted here.
Backtest and dress-rehearsal numbers never appear in this file.

## Rank IC by model and horizon

Target: return from the next session's open to the open h sessions later. `eff_obs` divides the day
count by the horizon because overlapping targets are not independent. An `ic_t` below 2 means nothing
yet. `days needed for t=2` assumes the IC measured so far is the true IC, which early on it is not.

| model | horizon | days | eff_obs | first | last | ic_mean | ic_sd | ic_t | top_excess_mean | top_hit | brier | ic_ex_ref_mean | days needed for t=2 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ear_drift_60 | 1 | 30 | 30.0 | 2026-11-13 | 2026-12-28 | 0.0436 | 0.0583 | 4.10 | 0.15% | 52.59% | 0.2497 | 0.0391 | 7 |
| ear_drift_60 | 5 | 26 | 5.2 | 2026-11-13 | 2026-12-21 | 0.0812 | 0.0476 | 3.88 | 0.99% | 57.70% | 0.2492 | 0.0710 | 7 |
| ear_drift_60 | 20 | 11 | 1.0 | 2026-11-13 | 2026-11-30 | 0.1309 | 0.0239 | 5.47 | 3.21% | 56.65% | 0.2485 | 0.1230 | 3 |
| ens_mom_ear | 1 | 30 | 30.0 | 2026-11-13 | 2026-12-28 | 0.0560 | 0.0839 | 3.66 | 0.09% | 52.33% | 0.2495 | 0.0383 | 9 |
| ens_mom_ear | 5 | 26 | 5.2 | 2026-11-13 | 2026-12-21 | 0.1150 | 0.0934 | 2.81 | 0.62% | 54.62% | 0.2484 | 0.0688 | 13 |
| ens_mom_ear | 20 | 11 | 1.0 | 2026-11-13 | 2026-11-30 | 0.2010 | 0.0372 | 5.40 | 2.24% | 56.00% | 0.2462 | 0.1228 | 3 |
| mom_12_1 | 1 | 31 | 31.0 | 2026-11-12 | 2026-12-28 | 0.0477 | 0.1158 | 2.30 | 0.09% | 53.98% | 0.2497 |  | 24 |
| mom_12_1 | 5 | 27 | 5.4 | 2026-11-12 | 2026-12-21 | 0.0953 | 0.1519 | 1.46 | 0.84% | 58.35% | 0.2488 |  | 51 |
| mom_12_1 | 20 | 12 | 1.0 | 2026-11-12 | 2026-11-30 | 0.1666 | 0.0758 | 2.20 | 4.09% | 61.90% | 0.2471 |  | 17 |
| random | 1 | 31 | 31.0 | 2026-11-12 | 2026-12-28 | -0.0070 | 0.0444 | -0.88 | -0.05% | 48.77% | 0.2500 | -0.0067 | 162 |
| random | 5 | 27 | 5.4 | 2026-11-12 | 2026-12-21 | 0.0039 | 0.0323 | 0.28 | -0.14% | 48.00% | 0.2500 | 0.0029 | 1370 |
| random | 20 | 12 | 1.0 | 2026-11-12 | 2026-11-30 | 0.0066 | 0.0405 | 0.16 | 0.00% | 49.17% | 0.2500 | 0.0065 | 2993 |
| rev_5 | 1 | 31 | 31.0 | 2026-11-12 | 2026-12-28 | 0.0102 | 0.1088 | 0.52 | -0.03% | 48.26% | 0.2500 | 0.0165 | 453 |
| rev_5 | 5 | 27 | 5.4 | 2026-11-12 | 2026-12-21 | -0.0029 | 0.0947 | -0.07 | -0.15% | 46.30% | 0.2502 | -0.0046 | 21378 |
| rev_5 | 20 | 12 | 1.0 | 2026-11-12 | 2026-11-30 | -0.0789 | 0.0809 | -0.98 | -1.55% | 42.00% | 0.2502 | -0.0795 | 84 |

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
| universe, equal weight, all 500 (after costs) | 21d | -4.49% | -5.49% | -30.38% | 7.71% | -5.47% | 4.1 | 1.92% | 0.1 | 0.0 |  |  |
| NIFTYBEES buy and hold (no trading costs) | - | -0.77% | -1.19% | -5.93% | 12.28% | -3.55% |  |  |  |  |  |  |
| MOM30IETF buy and hold (Nifty 200 Momentum 30 fund) | - | -3.51% | -3.92% | -24.51% | 11.44% | -4.06% |  |  |  |  |  |  |
| MOMENTUM50 buy and hold (Nifty 500 Momentum 50 fund) | - | 0.70% | 0.22% | 5.69% | 14.09% | -3.64% |  |  |  |  |  |  |
| Nifty 50 price index (not investable) | - | -0.87% |  | -6.67% | 13.81% | -4.10% |  |  |  |  |  |  |
| random top 20 | 5d | -8.24% | -8.46% | -49.22% | 10.06% | -8.06% | 43.4 | 19.69% | 0.0 | 0.0 | -8.24% | 0.0 |
| random top 20 | 20d | -5.06% | -5.29% | -33.58% | 8.22% | -5.56% | 8.4 | 3.74% | 0.0 | 0.0 | -5.06% | 0.0 |
| mom_12_1 top 20 | 5d | 0.50% | 0.02% | 3.99% | 20.13% | -7.78% | 10.9 | 4.88% | 0.0 | 0.0 | 0.50% | 0.0 |
| mom_12_1 top 20 | 20d | -2.42% | -2.70% | -17.56% | 16.79% | -8.08% | 5.3 | 2.35% | 0.0 | 0.0 | -2.42% | 0.0 |
| rev_5 top 20 | 5d | -11.22% | -11.44% | -60.84% | 15.86% | -11.32% | 42.7 | 19.36% | 0.0 | 0.0 | -11.22% | 0.0 |
| rev_5 top 20 | 20d | -8.17% | -8.38% | -48.87% | 11.32% | -8.95% | 8.2 | 3.66% | 0.0 | 0.0 | -8.17% | 0.0 |
| ear_drift_60 top 20 | 5d | 3.47% | 2.56% | 30.80% | 15.35% | -5.11% | 5.7 | 2.50% | 0.0 | 0.0 | 3.47% | 0.0 |
| ear_drift_60 top 20 | 20d | -0.75% | -1.12% | -5.74% | 12.97% | -4.84% | 4.9 | 2.14% | 0.0 | 0.0 | -0.75% | 0.0 |
| ens_mom_ear top 20 | 5d | -1.64% | -1.87% | -12.18% | 18.05% | -8.52% | 8.1 | 3.62% | 0.0 | 0.0 | -1.64% | 0.0 |
| ens_mom_ear top 20 | 20d | -4.15% | -4.38% | -28.38% | 14.76% | -7.78% | 5.0 | 2.20% | 0.0 | 0.0 | -4.15% | 0.0 |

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
| ear_drift_60 | mom_12_1 | 11 | 11 | 0.1309 | 4.05 | 0.1743 | 0.1230 | 3.18 | 3.21% | 2.24 | too early: 11 of 250 sessions |
| ens_mom_ear | mom_12_1 | 11 | 11 | 0.2010 | 4.01 | 0.1743 | 0.1228 | 3.72 | 2.24% | 2.24 | too early: 11 of 250 sessions |

Ensemble weights for the latest prediction: `mom_12_1` 0.511, `ear_drift_60` 0.489. They start equal and move only on matured forward 20-session ICs.

## Observed signals

Logged forward without a shadow slot (Phase 3 rules v1.1). An observed signal cannot become champion and
does not change the challengers' margin. Signals ever observed: 1, which sets `required_t`.
The label "confirmed forward" is read only at 250, 375, 500 ... evaluated sessions and needs 200 scored events,
`t` at least `required_t`, and a mean excess above one round trip of costs, also when entering a session later.
Running numbers between checkpoints decide nothing.

| signal | horizon | sessions | judged_on_sessions | events | mean_excess | t | required_t | after_costs | after_costs_one_session_later | status |
|---|---|---|---|---|---|---|---|---|---|---|
| results_advance_5d | 5 | 24 | 24 | 0 |  |  | 1.96 |  |  | too early: 24 of 250 sessions, 0 of 200 events |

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
| mom_12_1 | 1 | 0.0062 | 31 | 0.0477 | 0.55 | 43.57 | ok | 1064 |  |
| mom_12_1 | 5 | 0.0158 | 6 | 0.0880 | 0.00 | 19.51 | ok | 1175 |  |
| mom_12_1 | 20 | 0.0256 | 1 | 0.0818 | 0.00 | 10.22 | ok | 1581 |  |
| rev_5 | 1 | 0.0114 | 31 | 0.0102 | 2.41 | 33.22 | ok | 506 |  |
| rev_5 | 5 | 0.0157 | 6 | -0.0309 | 1.99 | 17.71 | ok | 898 |  |
| rev_5 | 20 | 0.0044 | 1 | 0.0464 | 0.00 | 13.15 | ok | 3420 |  |
| ear_drift_60 | 1 | 0.0072 | 30 | 0.0436 | 0.00 | 30.71 | ok | 412 |  |
| ear_drift_60 | 5 | 0.0135 | 6 | 0.0799 | 0.00 | 15.25 | ok | 605 |  |
| ear_drift_60 | 20 | 0.0205 | 1 | 0.1491 | 0.00 | 8.25 | ok | 891 |  |
| ens_mom_ear | 1 | 0.0077 | 30 | 0.0560 | 0.00 | 38.71 | ok | 763 |  |
| ens_mom_ear | 5 | 0.0179 | 6 | 0.1079 | 0.00 | 18.07 | ok | 949 |  |
| ens_mom_ear | 20 | 0.0285 | 1 | 0.1294 | 0.00 | 9.65 | ok | 1347 |  |

## Graduation (Phase 4)

Graduation is the point at which real capital may be considered. It needs every criterion below on
the forward record, and then the owner's explicit decision. Criteria v1.1: fixed on 2026-11-13, and G5
tightened on 2026-11-14 to the better of NIFTYBEES and the momentum fund, before any forward score existed.

There is no champion, so nothing can graduate. Where each challenger stands on the criteria that can already be measured:

| model | scored_sessions | ic_20 | ic_t | t_needed | ic_5 |
|---|---|---|---|---|---|
| ear_drift_60 | 11 of 500 | 0.1309 | 4.05 | 2.0 | 0.0812 |
| ens_mom_ear | 11 of 500 | 0.2010 | 4.01 | 2.0 | 0.1150 |

