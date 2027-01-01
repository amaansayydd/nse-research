# Scoreboard (forward-only)

Updated 2027-01-01 22:30 IST. Prediction days logged: 35. Days with a matured score: 33.

Only predictions written to `predictions.csv` before their outcome window opened are counted here.
Backtest and dress-rehearsal numbers never appear in this file.

## Rank IC by model and horizon

Target: return from the next session's open to the open h sessions later. `eff_obs` divides the day
count by the horizon because overlapping targets are not independent. An `ic_t` below 2 means nothing
yet. `days needed for t=2` assumes the IC measured so far is the true IC, which early on it is not.

| model | horizon | days | eff_obs | first | last | ic_mean | ic_sd | ic_t | top_excess_mean | top_hit | brier | ic_ex_ref_mean | days needed for t=2 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ear_drift_60 | 1 | 32 | 32.0 | 2026-11-13 | 2026-12-30 | 0.0410 | 0.0574 | 4.03 | 0.09% | 52.18% | 0.2497 | 0.0369 | 8 |
| ear_drift_60 | 5 | 28 | 5.6 | 2026-11-13 | 2026-12-23 | 0.0803 | 0.0460 | 4.13 | 0.83% | 57.08% | 0.2492 | 0.0701 | 7 |
| ear_drift_60 | 20 | 13 | 1.0 | 2026-11-13 | 2026-12-02 | 0.1346 | 0.0236 | 5.69 | 2.76% | 55.93% | 0.2484 | 0.1259 | 2 |
| ens_mom_ear | 1 | 32 | 32.0 | 2026-11-13 | 2026-12-30 | 0.0530 | 0.0824 | 3.64 | 0.01% | 51.19% | 0.2496 | 0.0369 | 10 |
| ens_mom_ear | 5 | 28 | 5.6 | 2026-11-13 | 2026-12-23 | 0.1126 | 0.0903 | 2.95 | 0.45% | 53.71% | 0.2484 | 0.0683 | 13 |
| ens_mom_ear | 20 | 13 | 1.0 | 2026-11-13 | 2026-12-02 | 0.2023 | 0.0344 | 5.88 | 1.96% | 55.54% | 0.2461 | 0.1243 | 2 |
| mom_12_1 | 1 | 33 | 33.0 | 2026-11-12 | 2026-12-30 | 0.0449 | 0.1131 | 2.28 | -0.04% | 53.00% | 0.2497 |  | 25 |
| mom_12_1 | 5 | 29 | 5.8 | 2026-11-12 | 2026-12-23 | 0.0928 | 0.1468 | 1.52 | 0.51% | 57.21% | 0.2489 |  | 50 |
| mom_12_1 | 20 | 14 | 1.0 | 2026-11-12 | 2026-12-02 | 0.1683 | 0.0701 | 2.40 | 3.28% | 61.22% | 0.2469 |  | 14 |
| random | 1 | 33 | 33.0 | 2026-11-12 | 2026-12-30 | -0.0046 | 0.0443 | -0.60 | -0.07% | 48.91% | 0.2500 | -0.0045 | 368 |
| random | 5 | 29 | 5.8 | 2026-11-12 | 2026-12-23 | 0.0009 | 0.0351 | 0.06 | -0.15% | 47.59% | 0.2500 | -0.0006 | 30601 |
| random | 20 | 14 | 1.0 | 2026-11-12 | 2026-12-02 | 0.0045 | 0.0381 | 0.12 | -0.14% | 48.86% | 0.2500 | 0.0048 | 5619 |
| rev_5 | 1 | 33 | 33.0 | 2026-11-12 | 2026-12-30 | 0.0105 | 0.1130 | 0.53 | -0.15% | 47.94% | 0.2500 | 0.0173 | 467 |
| rev_5 | 5 | 29 | 5.8 | 2026-11-12 | 2026-12-23 | -0.0077 | 0.0930 | -0.20 | -0.39% | 46.00% | 0.2502 | -0.0069 | 2952 |
| rev_5 | 20 | 14 | 1.0 | 2026-11-12 | 2026-12-02 | -0.0854 | 0.0773 | -1.11 | -1.62% | 40.86% | 0.2502 | -0.0805 | 65 |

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
| universe, equal weight, all 500 (after costs) | 21d | -3.71% | -4.71% | -24.44% | 7.88% | -5.47% | 3.9 | 1.83% | 0.1 | 0.0 |  |  |
| NIFTYBEES buy and hold (no trading costs) | - | 0.36% | -0.06% | 2.71% | 12.13% | -3.55% |  |  |  |  |  |  |
| MOM30IETF buy and hold (Nifty 200 Momentum 30 fund) | - | -3.19% | -3.60% | -21.34% | 11.29% | -4.35% |  |  |  |  |  |  |
| MOMENTUM50 buy and hold (Nifty 500 Momentum 50 fund) | - | -3.78% | -4.19% | -24.86% | 19.00% | -6.68% |  |  |  |  |  |  |
| Nifty 50 price index (not investable) | - | -0.09% |  | -0.70% | 13.63% | -4.10% |  |  |  |  |  |  |
| random top 20 | 5d | -7.52% | -7.74% | -43.97% | 10.14% | -8.06% | 43.5 | 19.74% | 0.0 | 0.2 | -7.52% | 0.0 |
| random top 20 | 20d | -4.46% | -4.69% | -28.68% | 8.21% | -5.56% | 8.5 | 3.82% | 0.0 | 0.1 | -4.46% | 0.0 |
| mom_12_1 top 20 | 5d | -3.09% | -3.34% | -20.76% | 20.97% | -11.08% | 10.5 | 4.69% | 0.0 | 0.4 | -3.09% | 0.0 |
| mom_12_1 top 20 | 20d | -5.78% | -6.01% | -35.69% | 17.67% | -11.24% | 5.2 | 2.28% | 0.0 | 0.1 | -5.78% | 0.0 |
| rev_5 top 20 | 5d | -11.20% | -11.41% | -58.54% | 15.81% | -12.08% | 42.1 | 19.09% | 0.0 | 0.0 | -11.20% | 0.0 |
| rev_5 top 20 | 20d | -6.67% | -6.89% | -40.03% | 11.73% | -8.95% | 8.4 | 3.76% | 0.0 | 0.0 | -6.67% | 0.0 |
| ear_drift_60 top 20 | 5d | 4.52% | 3.39% | 38.76% | 14.98% | -5.11% | 5.3 | 2.36% | 0.0 | 0.0 | 4.52% | 0.0 |
| ear_drift_60 top 20 | 20d | 0.40% | -0.10% | 2.98% | 12.80% | -4.84% | 4.6 | 2.02% | 0.0 | 0.0 | 0.40% | 0.0 |
| ens_mom_ear top 20 | 5d | -2.86% | -3.09% | -19.33% | 17.77% | -9.65% | 7.9 | 3.53% | 0.0 | 0.0 | -2.86% | 0.0 |
| ens_mom_ear top 20 | 20d | -4.96% | -5.19% | -31.41% | 14.44% | -8.56% | 4.8 | 2.13% | 0.0 | 0.0 | -4.96% | 0.0 |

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
| ear_drift_60 | mom_12_1 | 13 | 13 | 0.1346 | 4.59 | 0.1749 | 0.1259 | 3.74 | 2.76% | 2.24 | too early: 13 of 250 sessions |
| ens_mom_ear | mom_12_1 | 13 | 13 | 0.2023 | 4.74 | 0.1749 | 0.1243 | 4.42 | 1.96% | 2.24 | too early: 13 of 250 sessions |

Ensemble weights for the latest prediction: `mom_12_1` 0.512, `ear_drift_60` 0.488. They start equal and move only on matured forward 20-session ICs.

## Observed signals

Logged forward without a shadow slot (Phase 3 rules v1.1). An observed signal cannot become champion and
does not change the challengers' margin. Signals ever observed: 1, which sets `required_t`.
The label "confirmed forward" is read only at 250, 375, 500 ... evaluated sessions and needs 200 scored events,
`t` at least `required_t`, and a mean excess above one round trip of costs, also when entering a session later.
Running numbers between checkpoints decide nothing.

| signal | horizon | sessions | judged_on_sessions | events | mean_excess | t | required_t | after_costs | after_costs_one_session_later | status |
|---|---|---|---|---|---|---|---|---|---|---|
| results_advance_5d | 5 | 26 | 26 | 0 |  |  | 1.96 |  |  | too early: 26 of 250 sessions, 0 of 200 events |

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
| mom_12_1 | 1 | 0.0062 | 33 | 0.0449 | 0.59 | 43.57 | ok | 1064 |  |
| mom_12_1 | 5 | 0.0158 | 6 | 0.0880 | 0.00 | 19.51 | ok | 1175 |  |
| mom_12_1 | 20 | 0.0256 | 1 | 0.0818 | 0.00 | 10.22 | ok | 1581 |  |
| rev_5 | 1 | 0.0114 | 33 | 0.0105 | 2.27 | 33.22 | ok | 506 |  |
| rev_5 | 5 | 0.0157 | 6 | -0.0309 | 1.99 | 17.71 | ok | 898 |  |
| rev_5 | 20 | 0.0044 | 1 | 0.0464 | 0.00 | 13.15 | ok | 3420 |  |
| ear_drift_60 | 1 | 0.0072 | 32 | 0.0410 | 0.16 | 30.71 | ok | 412 |  |
| ear_drift_60 | 5 | 0.0135 | 6 | 0.0799 | 0.00 | 15.25 | ok | 605 |  |
| ear_drift_60 | 20 | 0.0205 | 1 | 0.1491 | 0.00 | 8.25 | ok | 891 |  |
| ens_mom_ear | 1 | 0.0077 | 32 | 0.0530 | 0.23 | 38.71 | ok | 763 |  |
| ens_mom_ear | 5 | 0.0179 | 6 | 0.1079 | 0.00 | 18.07 | ok | 949 |  |
| ens_mom_ear | 20 | 0.0285 | 1 | 0.1294 | 0.00 | 9.65 | ok | 1347 |  |

## Graduation (Phase 4)

Graduation is the point at which real capital may be considered. It needs every criterion below on
the forward record, and then the owner's explicit decision. Criteria v1.1: fixed on 2026-11-13, and G5
tightened on 2026-11-14 to the better of NIFTYBEES and the momentum fund, before any forward score existed.

There is no champion, so nothing can graduate. Where each challenger stands on the criteria that can already be measured:

| model | scored_sessions | ic_20 | ic_t | t_needed | ic_5 |
|---|---|---|---|---|---|
| ear_drift_60 | 13 of 500 | 0.1346 | 4.59 | 2.0 | 0.0803 |
| ens_mom_ear | 13 of 500 | 0.2023 | 4.74 | 2.0 | 0.1126 |

