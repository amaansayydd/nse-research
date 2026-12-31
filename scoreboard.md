# Scoreboard (forward-only)

Updated 2026-12-31 22:30 IST. Prediction days logged: 34. Days with a matured score: 32.

Only predictions written to `predictions.csv` before their outcome window opened are counted here.
Backtest and dress-rehearsal numbers never appear in this file.

## Rank IC by model and horizon

Target: return from the next session's open to the open h sessions later. `eff_obs` divides the day
count by the horizon because overlapping targets are not independent. An `ic_t` below 2 means nothing
yet. `days needed for t=2` assumes the IC measured so far is the true IC, which early on it is not.

| model | horizon | days | eff_obs | first | last | ic_mean | ic_sd | ic_t | top_excess_mean | top_hit | brier | ic_ex_ref_mean | days needed for t=2 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ear_drift_60 | 1 | 31 | 31.0 | 2026-11-13 | 2026-12-29 | 0.0425 | 0.0577 | 4.10 | 0.11% | 52.19% | 0.2497 | 0.0382 | 7 |
| ear_drift_60 | 5 | 27 | 5.4 | 2026-11-13 | 2026-12-22 | 0.0807 | 0.0468 | 4.01 | 0.91% | 57.27% | 0.2492 | 0.0704 | 7 |
| ear_drift_60 | 20 | 12 | 1.0 | 2026-11-13 | 2026-12-01 | 0.1329 | 0.0238 | 5.57 | 3.01% | 56.42% | 0.2484 | 0.1244 | 3 |
| ens_mom_ear | 1 | 31 | 31.0 | 2026-11-13 | 2026-12-29 | 0.0554 | 0.0826 | 3.74 | 0.05% | 51.68% | 0.2496 | 0.0378 | 9 |
| ens_mom_ear | 5 | 27 | 5.4 | 2026-11-13 | 2026-12-22 | 0.1142 | 0.0916 | 2.90 | 0.55% | 54.22% | 0.2484 | 0.0683 | 13 |
| ens_mom_ear | 20 | 12 | 1.0 | 2026-11-13 | 2026-12-01 | 0.2026 | 0.0359 | 5.64 | 2.15% | 56.00% | 0.2462 | 0.1236 | 3 |
| mom_12_1 | 1 | 32 | 32.0 | 2026-11-12 | 2026-12-29 | 0.0475 | 0.1139 | 2.36 | 0.04% | 53.70% | 0.2497 |  | 23 |
| mom_12_1 | 5 | 28 | 5.6 | 2026-11-12 | 2026-12-22 | 0.0948 | 0.1491 | 1.50 | 0.72% | 57.94% | 0.2488 |  | 49 |
| mom_12_1 | 20 | 13 | 1.0 | 2026-11-12 | 2026-12-01 | 0.1686 | 0.0730 | 2.31 | 3.76% | 61.70% | 0.2470 |  | 15 |
| random | 1 | 32 | 32.0 | 2026-11-12 | 2026-12-29 | -0.0051 | 0.0449 | -0.65 | -0.05% | 48.94% | 0.2500 | -0.0049 | 305 |
| random | 5 | 28 | 5.6 | 2026-11-12 | 2026-12-22 | 0.0039 | 0.0317 | 0.29 | -0.16% | 47.86% | 0.2500 | 0.0025 | 1299 |
| random | 20 | 13 | 1.0 | 2026-11-12 | 2026-12-01 | 0.0067 | 0.0388 | 0.17 | -0.18% | 48.92% | 0.2500 | 0.0068 | 2719 |
| rev_5 | 1 | 32 | 32.0 | 2026-11-12 | 2026-12-29 | 0.0052 | 0.1107 | 0.27 | -0.10% | 47.81% | 0.2500 | 0.0118 | 1799 |
| rev_5 | 5 | 28 | 5.6 | 2026-11-12 | 2026-12-22 | -0.0053 | 0.0939 | -0.13 | -0.28% | 46.21% | 0.2502 | -0.0056 | 6219 |
| rev_5 | 20 | 13 | 1.0 | 2026-11-12 | 2026-12-01 | -0.0849 | 0.0804 | -1.06 | -1.69% | 40.77% | 0.2502 | -0.0831 | 72 |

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
| universe, equal weight, all 500 (after costs) | 21d | -3.77% | -4.76% | -25.42% | 7.98% | -5.47% | 4.0 | 1.88% | 0.1 | 0.0 |  |  |
| NIFTYBEES buy and hold (no trading costs) | - | -0.06% | -0.48% | -0.42% | 12.26% | -3.55% |  |  |  |  |  |  |
| MOM30IETF buy and hold (Nifty 200 Momentum 30 fund) | - | -3.80% | -4.21% | -25.60% | 11.27% | -4.35% |  |  |  |  |  |  |
| MOMENTUM50 buy and hold (Nifty 500 Momentum 50 fund) | - | -4.13% | -4.54% | -27.56% | 19.25% | -6.68% |  |  |  |  |  |  |
| Nifty 50 price index (not investable) | - | 0.04% |  | 0.32% | 13.84% | -4.10% |  |  |  |  |  |  |
| random top 20 | 5d | -7.60% | -7.82% | -45.30% | 10.26% | -8.06% | 43.4 | 19.69% | 0.0 | 0.2 | -7.60% | 0.0 |
| random top 20 | 20d | -4.56% | -4.79% | -29.98% | 8.31% | -5.56% | 8.4 | 3.77% | 0.0 | 0.1 | -4.56% | 0.0 |
| mom_12_1 top 20 | 5d | -2.19% | -2.45% | -15.54% | 21.17% | -10.25% | 10.6 | 4.73% | 0.0 | 0.2 | -2.19% | 0.0 |
| mom_12_1 top 20 | 20d | -4.80% | -5.03% | -31.34% | 17.77% | -10.32% | 5.2 | 2.31% | 0.0 | 0.1 | -4.80% | 0.0 |
| rev_5 top 20 | 5d | -11.98% | -12.19% | -62.26% | 15.67% | -12.08% | 42.4 | 19.24% | 0.0 | 0.0 | -11.98% | 0.0 |
| rev_5 top 20 | 20d | -7.25% | -7.47% | -43.72% | 11.68% | -8.95% | 8.3 | 3.71% | 0.0 | 0.0 | -7.25% | 0.0 |
| ear_drift_60 top 20 | 5d | 4.19% | 3.13% | 36.85% | 15.20% | -5.11% | 5.5 | 2.43% | 0.0 | 0.0 | 4.19% | 0.0 |
| ear_drift_60 top 20 | 20d | 0.01% | -0.44% | 0.10% | 12.95% | -4.84% | 4.7 | 2.08% | 0.0 | 0.0 | 0.01% | 0.0 |
| ens_mom_ear top 20 | 5d | -2.80% | -3.03% | -19.49% | 18.04% | -9.60% | 8.0 | 3.57% | 0.0 | 0.0 | -2.80% | 0.0 |
| ens_mom_ear top 20 | 20d | -4.95% | -5.18% | -32.13% | 14.65% | -8.55% | 4.9 | 2.16% | 0.0 | 0.0 | -4.95% | 0.0 |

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
| ear_drift_60 | mom_12_1 | 12 | 12 | 0.1329 | 4.32 | 0.1759 | 0.1244 | 3.47 | 3.01% | 2.24 | too early: 12 of 250 sessions |
| ens_mom_ear | mom_12_1 | 12 | 12 | 0.2026 | 4.37 | 0.1759 | 0.1236 | 4.07 | 2.15% | 2.24 | too early: 12 of 250 sessions |

Ensemble weights for the latest prediction: `mom_12_1` 0.512, `ear_drift_60` 0.488. They start equal and move only on matured forward 20-session ICs.

## Observed signals

Logged forward without a shadow slot (Phase 3 rules v1.1). An observed signal cannot become champion and
does not change the challengers' margin. Signals ever observed: 1, which sets `required_t`.
The label "confirmed forward" is read only at 250, 375, 500 ... evaluated sessions and needs 200 scored events,
`t` at least `required_t`, and a mean excess above one round trip of costs, also when entering a session later.
Running numbers between checkpoints decide nothing.

| signal | horizon | sessions | judged_on_sessions | events | mean_excess | t | required_t | after_costs | after_costs_one_session_later | status |
|---|---|---|---|---|---|---|---|---|---|---|
| results_advance_5d | 5 | 25 | 25 | 0 |  |  | 1.96 |  |  | too early: 25 of 250 sessions, 0 of 200 events |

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
| mom_12_1 | 1 | 0.0062 | 32 | 0.0475 | 0.24 | 43.57 | ok | 1064 |  |
| mom_12_1 | 5 | 0.0158 | 6 | 0.0880 | 0.00 | 19.51 | ok | 1175 |  |
| mom_12_1 | 20 | 0.0256 | 1 | 0.0818 | 0.00 | 10.22 | ok | 1581 |  |
| rev_5 | 1 | 0.0114 | 32 | 0.0052 | 3.73 | 33.22 | ok | 506 |  |
| rev_5 | 5 | 0.0157 | 6 | -0.0309 | 1.99 | 17.71 | ok | 898 |  |
| rev_5 | 20 | 0.0044 | 1 | 0.0464 | 0.00 | 13.15 | ok | 3420 |  |
| ear_drift_60 | 1 | 0.0072 | 31 | 0.0425 | 0.00 | 30.71 | ok | 412 |  |
| ear_drift_60 | 5 | 0.0135 | 6 | 0.0799 | 0.00 | 15.25 | ok | 605 |  |
| ear_drift_60 | 20 | 0.0205 | 1 | 0.1491 | 0.00 | 8.25 | ok | 891 |  |
| ens_mom_ear | 1 | 0.0077 | 31 | 0.0554 | 0.00 | 38.71 | ok | 763 |  |
| ens_mom_ear | 5 | 0.0179 | 6 | 0.1079 | 0.00 | 18.07 | ok | 949 |  |
| ens_mom_ear | 20 | 0.0285 | 1 | 0.1294 | 0.00 | 9.65 | ok | 1347 |  |

## Graduation (Phase 4)

Graduation is the point at which real capital may be considered. It needs every criterion below on
the forward record, and then the owner's explicit decision. Criteria v1.1: fixed on 2026-11-13, and G5
tightened on 2026-11-14 to the better of NIFTYBEES and the momentum fund, before any forward score existed.

There is no champion, so nothing can graduate. Where each challenger stands on the criteria that can already be measured:

| model | scored_sessions | ic_20 | ic_t | t_needed | ic_5 |
|---|---|---|---|---|---|
| ear_drift_60 | 12 of 500 | 0.1329 | 4.32 | 2.0 | 0.0807 |
| ens_mom_ear | 12 of 500 | 0.2026 | 4.37 | 2.0 | 0.1142 |

