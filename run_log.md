# Run log

One line per scheduled run: timestamp (IST), outcome, data date, rows written, errors.
Missed or failed days are logged and skipped. Predictions are never backfilled.

| run at (IST) | outcome | data date | predictions written | notes |
|---|---|---|---|---|
| 2026-11-12 | manual | – | 0 | Phase 0 build: historical download + cleaned research dataset. No scheduled runs yet. |
| 2026-11-12 11:55 | NO_NEW_SESSION | 2026-11-11 | 0 | no forward-period session published yet |
| 2026-11-12 20:30 | OK | 2026-11-12 | 1489 |  |
| 2026-11-12 22:30 | ALREADY_DONE | 2026-11-12 | 0 |  |
| 2026-11-12 23:10 | ALREADY_DONE | 2026-11-12 | 0 |  |
| 2026-11-13 07:56 | FAIL | - | 0 | TypeError: ufunc 'isfinite' not supported for the input types, and the inputs could not be safely coerced to any supported types according to the casting rule ''safe'' |
| 2026-11-13 10:21 | ALREADY_DONE | 2026-11-12 | 0 |  |
| 2026-11-13 11:15 | ALREADY_DONE | 2026-11-12 | 0 |  |
| 2026-11-13 20:30 | OK | 2026-11-13 | 2452 |  |
| 2026-11-13 22:30 | ALREADY_DONE | 2026-11-13 | 0 |  |
| 2026-11-14 07:57 | ALREADY_DONE | 2026-11-13 | 0 | pr 2026-11-14: error:ConnectionError; mto 2026-11-14: error:ConnectionError; symbolchange ConnectionError; register refresh failed (ConnectionError); using previous copy |
| 2026-11-14 20:30 | ALREADY_DONE | 2026-11-13 | 0 |  |
| 2026-11-14 22:30 | ALREADY_DONE | 2026-11-13 | 0 |  |
| 2026-11-15 10:47 | ALREADY_DONE | 2026-11-13 | 0 |  |
| 2026-11-15 20:30 | ALREADY_DONE | 2026-11-13 | 0 |  |
| 2026-11-15 22:30 | ALREADY_DONE | 2026-11-13 | 0 |  |
| 2026-11-16 07:46 | ALREADY_DONE | 2026-11-13 | 0 | pr 2026-11-14: error:ConnectionError; mto 2026-11-14: error:ConnectionError; pr 2026-11-15: error:ConnectionError; mto 2026-11-15: error:ConnectionError; pr 2026-11-16: error:ConnectionError; mto 2026-11-16: error:ConnectionError; symbolchange ConnectionError; register refresh failed (ConnectionError); using previous copy |
| 2026-11-16 20:30 | OK | 2026-11-16 | 2472 | scored 3 date-model-horizon results |
| 2026-11-16 22:30 | ALREADY_DONE | 2026-11-16 | 0 |  |
| 2026-11-17 07:56 | ALREADY_DONE | 2026-11-16 | 0 | pr 2026-11-14: error:ConnectionError; mto 2026-11-14: error:ConnectionError; pr 2026-11-15: error:ConnectionError; mto 2026-11-15: error:ConnectionError; pr 2026-11-17: error:ConnectionError; symbolchange ReadTimeout |
| 2026-11-17 20:32 | OK | 2026-11-17 | 2485 | scored 5 date-model-horizon results |
| 2026-11-17 22:30 | ALREADY_DONE | 2026-11-17 | 0 |  |
| 2026-11-18 07:46 | ALREADY_DONE | 2026-11-17 | 0 | pr 2026-11-14: error:ConnectionError; mto 2026-11-14: error:ConnectionError; pr 2026-11-15: error:ConnectionError; register refresh failed (SSLError); using previous copy |
| 2026-11-18 20:30 | OK | 2026-11-18 | 2485 | scored 5 date-model-horizon results |
| 2026-11-18 22:30 | ALREADY_DONE | 2026-11-18 | 0 |  |
| 2026-11-19 07:45 | ALREADY_DONE | 2026-11-18 | 0 |  |
| 2026-11-19 20:42 | OK | 2026-11-19 | 2485 | scored 5 date-model-horizon results |
| 2026-11-19 22:30 | ALREADY_DONE | 2026-11-19 | 0 |  |
| 2026-11-20 07:46 | ALREADY_DONE | 2026-11-19 | 0 |  |
| 2026-11-20 20:30 | OK | 2026-11-20 | 2485 | scored 8 date-model-horizon results |
| 2026-11-20 22:30 | ALREADY_DONE | 2026-11-20 | 0 |  |
| 2026-11-21 10:52 | ALREADY_DONE | 2026-11-20 | 0 |  |
| 2026-11-21 20:30 | ALREADY_DONE | 2026-11-20 | 0 |  |
| 2026-11-21 22:30 | ALREADY_DONE | 2026-11-20 | 0 |  |
| 2026-11-22 07:45 | ALREADY_DONE | 2026-11-20 | 0 | pr 2026-11-21: error:ConnectionError; mto 2026-11-21: error:ConnectionError |
| 2026-11-22 20:30 | ALREADY_DONE | 2026-11-20 | 0 |  |
| 2026-11-22 22:38 | ALREADY_DONE | 2026-11-20 | 0 |  |
| 2026-11-23 07:56 | ALREADY_DONE | 2026-11-20 | 0 | pr 2026-11-21: error:ConnectionError; mto 2026-11-21: error:ConnectionError; pr 2026-11-22: error:ConnectionError; mto 2026-11-22: error:ConnectionError; register refresh failed (SSLError); using previous copy |
| 2026-11-23 20:30 | OK | 2026-11-23 | 2485 | scored 10 date-model-horizon results |
| 2026-11-23 22:30 | ALREADY_DONE | 2026-11-23 | 0 |  |
| 2026-11-24 07:48 | ALREADY_DONE | 2026-11-23 | 0 | pr 2026-11-21: error:ConnectionError; mto 2026-11-21: error:ConnectionError; pr 2026-11-22: error:ConnectionError; mto 2026-11-22: error:ConnectionError |
| 2026-11-24 20:30 | ALREADY_DONE | 2026-11-23 | 0 |  |
| 2026-11-24 22:30 | ALREADY_DONE | 2026-11-23 | 0 |  |
| 2026-11-25 07:45 | ALREADY_DONE | 2026-11-23 | 0 |  |
| 2026-11-25 20:30 | OK | 2026-11-25 | 2485 | scored 10 date-model-horizon results |
| 2026-11-25 22:30 | ALREADY_DONE | 2026-11-25 | 0 |  |
| 2026-11-26 07:56 | ALREADY_DONE | 2026-11-25 | 0 | pr 2026-11-22: error:ConnectionError; mto 2026-11-22: error:ConnectionError; pr 2026-11-24: error:ConnectionError; mto 2026-11-24: error:ConnectionError; register refresh failed (ReadTimeout); using previous copy |
| 2026-11-26 20:30 | OK | 2026-11-26 | 2487 | register refresh failed (ConnectionError); using previous copy; scored 10 date-model-horizon results |
| 2026-11-26 22:30 | ALREADY_DONE | 2026-11-26 | 0 |  |
| 2026-11-27 07:45 | ALREADY_DONE | 2026-11-26 | 0 |  |
| 2026-11-27 20:30 | OK | 2026-11-27 | 2487 | scored 10 date-model-horizon results |
| 2026-11-27 22:30 | ALREADY_DONE | 2026-11-27 | 0 |  |
| 2026-11-28 07:45 | ALREADY_DONE | 2026-11-27 | 0 | pr 2026-11-24: error:ConnectionError; mto 2026-11-24: error:ConnectionError; pr 2026-11-28: error:ConnectionError; mto 2026-11-28: error:ConnectionError; symbolchange ConnectionError; register refresh failed (ConnectionError); using previous copy |
| 2026-11-28 20:30 | ALREADY_DONE | 2026-11-27 | 0 |  |
| 2026-11-28 22:30 | ALREADY_DONE | 2026-11-27 | 0 |  |
| 2026-11-29 08:00 | ALREADY_DONE | 2026-11-27 | 0 | pr 2026-11-28: error:ConnectionError; mto 2026-11-28: error:ConnectionError; pr 2026-11-29: error:ConnectionError; mto 2026-11-29: error:ConnectionError; symbolchange ConnectionError; register refresh failed (ConnectionError); using previous copy |
| 2026-11-29 20:30 | ALREADY_DONE | 2026-11-27 | 0 |  |
| 2026-11-29 22:30 | ALREADY_DONE | 2026-11-27 | 0 |  |
| 2026-11-30 10:13 | ALREADY_DONE | 2026-11-27 | 0 |  |
| 2026-11-30 20:30 | OK | 2026-11-30 | 2487 | scored 10 date-model-horizon results |
| 2026-11-30 22:30 | ALREADY_DONE | 2026-11-30 | 0 |  |
| 2026-12-01 14:55 | ALREADY_DONE | 2026-11-30 | 0 |  |
| 2026-12-01 20:33 | OK | 2026-12-01 | 2484 | scored 10 date-model-horizon results |
| 2026-12-01 22:31 | ALREADY_DONE | 2026-12-01 | 0 |  |
| 2026-12-02 07:49 | ALREADY_DONE | 2026-12-01 | 0 | pr 2026-11-28: error:ConnectionError; mto 2026-11-28: error:ConnectionError; pr 2026-11-29: error:ConnectionError; mto 2026-11-29: error:ConnectionError; register refresh failed (SSLError); using previous copy |
| 2026-12-02 20:30 | OK | 2026-12-02 | 2484 | scored 10 date-model-horizon results |
| 2026-12-02 22:30 | ALREADY_DONE | 2026-12-02 | 0 |  |
| 2026-12-03 08:00 | ALREADY_DONE | 2026-12-02 | 0 | pr 2026-11-29: error:ConnectionError |
| 2026-12-03 20:30 | OK | 2026-12-03 | 2484 | register refresh failed (RuntimeError); using previous copy; scored 10 date-model-horizon results |
| 2026-12-03 22:30 | ALREADY_DONE | 2026-12-03 | 0 | register refresh failed (RuntimeError); using previous copy |
| 2026-12-04 07:46 | ALREADY_DONE | 2026-12-03 | 0 | pr 2026-12-04: error:ConnectionError; mto 2026-12-04: error:ConnectionError; symbolchange ConnectionError; register refresh failed (ConnectionError); using previous copy |
| 2026-12-04 20:30 | OK | 2026-12-04 | 2484 | scored 10 date-model-horizon results |
| 2026-12-04 22:30 | ALREADY_DONE | 2026-12-04 | 0 |  |
| 2026-12-05 07:50 | ALREADY_DONE | 2026-12-04 | 0 | pr 2026-12-05: error:ConnectionError; mto 2026-12-05: error:ConnectionError; symbolchange ConnectionError; register refresh failed (ConnectionError); using previous copy |
| 2026-12-05 20:30 | ALREADY_DONE | 2026-12-04 | 0 |  |
| 2026-12-05 22:30 | ALREADY_DONE | 2026-12-04 | 0 |  |
| 2026-12-06 08:00 | ALREADY_DONE | 2026-12-04 | 0 | pr 2026-12-05: error:ConnectionError; mto 2026-12-05: error:ConnectionError; pr 2026-12-06: error:ConnectionError; mto 2026-12-06: error:ConnectionError; symbolchange ConnectionError; register refresh failed (ConnectionError); using previous copy |
| 2026-12-06 20:30 | ALREADY_DONE | 2026-12-04 | 0 |  |
| 2026-12-06 22:30 | ALREADY_DONE | 2026-12-04 | 0 |  |
| 2026-12-07 07:49 | ALREADY_DONE | 2026-12-04 | 0 | pr 2026-12-05: error:ConnectionError; register refresh failed (ConnectionError); using previous copy |
| 2026-12-07 20:39 | OK | 2026-12-07 | 2484 | scored 10 date-model-horizon results |
| 2026-12-07 22:30 | ALREADY_DONE | 2026-12-07 | 0 |  |
| 2026-12-08 07:50 | ALREADY_DONE | 2026-12-07 | 0 |  |
| 2026-12-08 20:30 | OK | 2026-12-08 | 2484 | scored 10 date-model-horizon results |
| 2026-12-08 22:30 | ALREADY_DONE | 2026-12-08 | 0 |  |
| 2026-12-09 09:18 | ALREADY_DONE | 2026-12-08 | 0 |  |
| 2026-12-09 20:30 | OK | 2026-12-09 | 2484 | scored 10 date-model-horizon results |
| 2026-12-09 22:44 | ALREADY_DONE | 2026-12-09 | 0 |  |
| 2026-12-10 07:57 | ALREADY_DONE | 2026-12-09 | 0 | pr 2026-12-06: error:ConnectionError; mto 2026-12-06: error:ConnectionError; pr 2026-12-10: error:ConnectionError; mto 2026-12-10: error:ConnectionError; symbolchange ConnectionError; register refresh failed (ConnectionError); using previous copy |
| 2026-12-10 20:30 | OK | 2026-12-10 | 2484 | scored 10 date-model-horizon results |
| 2026-12-10 22:37 | ALREADY_DONE | 2026-12-10 | 0 |  |
| 2026-12-11 08:00 | ALREADY_DONE | 2026-12-10 | 0 | pr 2026-12-11: error:ConnectionError; mto 2026-12-11: error:ConnectionError; symbolchange ConnectionError; register refresh failed (ConnectionError); using previous copy |
| 2026-12-11 20:44 | OK | 2026-12-11 | 2484 | scored 10 date-model-horizon results |
| 2026-12-11 22:30 | ALREADY_DONE | 2026-12-11 | 0 |  |
| 2026-12-12 07:50 | ALREADY_DONE | 2026-12-11 | 0 | pr 2026-12-12: error:ConnectionError; mto 2026-12-12: error:ConnectionError; symbolchange ConnectionError; register refresh failed (ConnectionError); using previous copy |
| 2026-12-12 20:30 | ALREADY_DONE | 2026-12-11 | 0 |  |
| 2026-12-12 22:30 | ALREADY_DONE | 2026-12-11 | 0 |  |
| 2026-12-13 07:45 | ALREADY_DONE | 2026-12-11 | 0 |  |
| 2026-12-13 20:30 | ALREADY_DONE | 2026-12-11 | 0 |  |
| 2026-12-13 22:30 | ALREADY_DONE | 2026-12-11 | 0 |  |
| 2026-12-14 07:54 | ALREADY_DONE | 2026-12-11 | 0 | pr 2026-12-12: error:ConnectionError; mto 2026-12-12: error:ConnectionError; pr 2026-12-13: error:ConnectionError |
| 2026-12-14 20:31 | OK | 2026-12-14 | 2484 | scored 13 date-model-horizon results |
| 2026-12-14 22:30 | ALREADY_DONE | 2026-12-14 | 0 |  |
| 2026-12-15 07:55 | ALREADY_DONE | 2026-12-14 | 0 | pr 2026-12-12: error:ConnectionError; mto 2026-12-12: error:ConnectionError; pr 2026-12-13: error:ConnectionError; mto 2026-12-13: error:ConnectionError; pr 2026-12-15: error:ConnectionError; mto 2026-12-15: error:ConnectionError; symbolchange ConnectionError; register refresh failed (ConnectionError); using previous copy |
| 2026-12-15 20:44 | OK | 2026-12-15 | 2484 | scored 15 date-model-horizon results |
| 2026-12-15 22:30 | ALREADY_DONE | 2026-12-15 | 0 |  |
| 2026-12-16 07:55 | ALREADY_DONE | 2026-12-15 | 0 | pr 2026-12-12: error:ConnectionError; mto 2026-12-12: error:ConnectionError; pr 2026-12-13: error:ConnectionError; mto 2026-12-13: error:ConnectionError; pr 2026-12-16: error:ConnectionError; mto 2026-12-16: error:ConnectionError; symbolchange ConnectionError; register refresh failed (ConnectionError); using previous copy |
| 2026-12-16 20:30 | OK | 2026-12-16 | 2486 | scored 15 date-model-horizon results |
| 2026-12-16 22:30 | ALREADY_DONE | 2026-12-16 | 0 |  |
| 2026-12-17 07:46 | ALREADY_DONE | 2026-12-16 | 0 | pr 2026-12-13: error:ConnectionError |
| 2026-12-17 20:30 | OK | 2026-12-17 | 2486 | scored 15 date-model-horizon results |
| 2026-12-17 22:30 | ALREADY_DONE | 2026-12-17 | 0 |  |
| 2026-12-18 07:48 | ALREADY_DONE | 2026-12-17 | 0 | pr 2026-12-18: error:ConnectionError; mto 2026-12-18: error:ConnectionError; symbolchange ConnectionError; register refresh failed (ConnectionError); using previous copy |
| 2026-12-18 20:30 | OK | 2026-12-18 | 2486 | scored 15 date-model-horizon results |
| 2026-12-18 22:31 | ALREADY_DONE | 2026-12-18 | 0 | symbolchange ConnectionError; register refresh failed (ConnectionError); using previous copy |
| 2026-12-19 07:46 | ALREADY_DONE | 2026-12-18 | 0 |  |
| 2026-12-19 20:33 | ALREADY_DONE | 2026-12-18 | 0 |  |
| 2026-12-19 22:32 | ALREADY_DONE | 2026-12-18 | 0 |  |
| 2026-12-20 07:55 | ALREADY_DONE | 2026-12-18 | 0 |  |
| 2026-12-20 20:30 | ALREADY_DONE | 2026-12-18 | 0 | pr 2026-12-19: error:ConnectionError; mto 2026-12-19: error:ConnectionError; pr 2026-12-20: error:ConnectionError; mto 2026-12-20: error:ConnectionError; symbolchange ConnectionError; register refresh failed (ConnectionError); using previous copy |
| 2026-12-20 23:07 | ALREADY_DONE | 2026-12-18 | 0 | pr 2026-12-19: error:ConnectionError; mto 2026-12-19: error:ConnectionError; pr 2026-12-20: error:ConnectionError; mto 2026-12-20: error:ConnectionError; symbolchange ConnectionError; register refresh failed (ConnectionError); using previous copy |
| 2026-12-21 07:45 | ALREADY_DONE | 2026-12-18 | 0 |  |
| 2026-12-21 20:31 | OK | 2026-12-21 | 2486 | scored 15 date-model-horizon results |
| 2026-12-21 22:30 | ALREADY_DONE | 2026-12-21 | 0 |  |
| 2026-12-22 07:45 | ALREADY_DONE | 2026-12-21 | 0 |  |
| 2026-12-22 20:37 | OK | 2026-12-22 | 2486 | scored 15 date-model-horizon results |
| 2026-12-22 22:38 | ALREADY_DONE | 2026-12-22 | 0 |  |
| 2026-12-23 10:33 | ALREADY_DONE | 2026-12-22 | 0 |  |
| 2026-12-23 20:33 | OK | 2026-12-23 | 2486 | scored 15 date-model-horizon results |
| 2026-12-23 22:30 | ALREADY_DONE | 2026-12-23 | 0 |  |
| 2026-12-24 07:45 | ALREADY_DONE | 2026-12-23 | 0 |  |
| 2026-12-24 20:42 | OK | 2026-12-24 | 2486 | scored 15 date-model-horizon results |
| 2026-12-25 08:36 | ALREADY_DONE | 2026-12-24 | 0 | pr 2026-12-25: error:ConnectionError; mto 2026-12-25: error:ConnectionError; symbolchange ConnectionError; register refresh failed (ConnectionError); using previous copy |
| 2026-12-25 20:42 | ALREADY_DONE | 2026-12-24 | 0 |  |
| 2026-12-25 22:38 | ALREADY_DONE | 2026-12-24 | 0 |  |
| 2026-12-26 07:45 | ALREADY_DONE | 2026-12-24 | 0 | pr 2026-12-25: error:ConnectionError; mto 2026-12-25: error:ConnectionError; pr 2026-12-26: error:ConnectionError; mto 2026-12-26: error:ConnectionError; symbolchange ConnectionError; register refresh failed (ConnectionError); using previous copy |
| 2026-12-26 20:30 | ALREADY_DONE | 2026-12-24 | 0 | pr 2026-12-25: error:ConnectionError; mto 2026-12-25: error:ConnectionError; pr 2026-12-26: error:ConnectionError; mto 2026-12-26: error:ConnectionError; symbolchange ConnectionError; register refresh failed (ConnectionError); using previous copy |
| 2026-12-27 07:57 | ALREADY_DONE | 2026-12-24 | 0 | pr 2026-12-25: error:ConnectionError; mto 2026-12-25: error:ConnectionError; pr 2026-12-26: error:ConnectionError; mto 2026-12-26: error:ConnectionError; pr 2026-12-27: error:ConnectionError; mto 2026-12-27: error:ConnectionError; symbolchange ConnectionError; register refresh failed (ConnectionError); using previous copy |
| 2026-12-27 20:35 | ALREADY_DONE | 2026-12-24 | 0 | pr 2026-12-25: error:ConnectionError; mto 2026-12-25: error:ConnectionError |
| 2026-12-28 07:45 | ALREADY_DONE | 2026-12-24 | 0 | pr 2026-12-25: error:ConnectionError; mto 2026-12-25: error:ConnectionError; pr 2026-12-26: error:ConnectionError; register refresh failed (ConnectionError); using previous copy |
| 2026-12-28 20:30 | OK | 2026-12-28 | 2486 | scored 15 date-model-horizon results |
| 2026-12-28 22:30 | ALREADY_DONE | 2026-12-28 | 0 |  |
| 2026-12-29 07:49 | ALREADY_DONE | 2026-12-28 | 0 | pr 2026-12-25: error:ConnectionError; mto 2026-12-25: error:ConnectionError; pr 2026-12-26: error:ConnectionError; register refresh failed (ConnectionError); using previous copy |
| 2026-12-29 20:43 | OK | 2026-12-29 | 2490 | scored 15 date-model-horizon results; results_advance_5d flagged 4 |
| 2026-12-29 22:41 | ALREADY_DONE | 2026-12-29 | 0 |  |
| 2026-12-30 07:52 | ALREADY_DONE | 2026-12-29 | 0 | pr 2026-12-26: error:ConnectionError; mto 2026-12-26: error:ConnectionError; pr 2026-12-27: error:ConnectionError; mto 2026-12-27: error:ConnectionError |
| 2026-12-30 20:30 | OK | 2026-12-30 | 2487 | scored 15 date-model-horizon results; results_advance_5d flagged 1 |
| 2026-12-30 22:30 | ALREADY_DONE | 2026-12-30 | 0 |  |
| 2026-12-31 10:18 | ALREADY_DONE | 2026-12-30 | 0 | pr 2026-12-27: error:ConnectionError; mto 2026-12-27: error:ConnectionError; pr 2026-12-31: error:ConnectionError; mto 2026-12-31: error:ConnectionError; symbolchange ConnectionError; register refresh failed (ConnectionError); using previous copy |
| 2026-12-31 20:30 | OK | 2026-12-31 | 2487 | scored 15 date-model-horizon results |
| 2026-12-31 22:30 | ALREADY_DONE | 2026-12-31 | 0 |  |
| 2027-01-01 07:54 | ALREADY_DONE | 2026-12-31 | 0 | pr 2027-01-01: error:ConnectionError; mto 2027-01-01: error:ConnectionError; symbolchange ConnectionError; register refresh failed (ConnectionError); using previous copy |
| 2027-01-01 20:34 | OK | 2027-01-01 | 2489 | scored 15 date-model-horizon results; scored 4 observed event rows; results_advance_5d flagged 3 |
| 2027-01-01 22:30 | ALREADY_DONE | 2027-01-01 | 0 |  |
| 2027-01-02 07:47 | ALREADY_DONE | 2027-01-01 | 0 |  |
