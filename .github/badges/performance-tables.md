Measured 2026-12-12 on `ubuntu26 20261129.15.1` (AMD EPYC 9V45 96-Core Processor, 4 vCPUs, 15.6 GB). Seconds (the hyperfine mean; ¹ marks a single run) and peak RSS (GNU time). "(cached)" rows are warm runs, each a hit on the tool's own load cache.

#### Flat balance report

| tool | 10K txns | 100K txns | 1M txns |
|---|---:|---:|---:|
| rustledger (cached) | 0.01s, 30 MB | 0.06s, 119 MB | 0.41s¹, 883 MB |
| rustledger | 0.02s, 58 MB | 0.11s, 151 MB | 0.77s¹, 853 MB |
| Tackler | 0.04s, 44 MB | 0.19s, 154 MB | 1.2s¹, 1.1 GB |
| hledger | 0.36s, 94 MB | 2.8s, 485 MB | 25s¹, 5.2 GB |
| Ledger | 0.37s, 47 MB | 29s¹, 352 MB | killed, over 5 min |
| Beancount 3 (cached) | 0.60s, 78 MB | 6.8s, 518 MB | 75s¹, 4.7 GB |
| Beancount 3 | 0.99s, 69 MB | 12s¹, 368 MB | 117s¹, 3.2 GB |

#### Print

| tool | 10K txns | 100K txns | 1M txns |
|---|---:|---:|---:|
| rustledger (cached) | <0.01s, 30 MB | 0.05s, 115 MB | 0.41s¹, 879 MB |
| rustledger | 0.02s, 52 MB | 0.11s, 152 MB | 0.78s¹, 863 MB |
| Tackler | 0.03s, 38 MB | 0.22s, 154 MB | 1.7s¹, 1.1 GB |
| hledger | 0.39s, 91 MB | 3.9s, 516 MB | 32s¹, 5.2 GB |
| Beancount 3 (cached) | 0.76s, 78 MB | 10.0s¹, 518 MB | 100s¹, 4.7 GB |
| Beancount 3 | 1.2s, 70 MB | 15s¹, 390 MB | 140s¹, 3.5 GB |
| Ledger | 4.5s, 3.8 GB | killed, over 10 GB | killed, over 10 GB |

#### Register

| tool | 10K txns | 100K txns | 1M txns |
|---|---:|---:|---:|
| rustledger (cached) | 0.01s, 30 MB | 0.07s, 117 MB | 0.59s¹, 875 MB |
| rustledger | 0.02s, 56 MB | 0.13s, 152 MB | 0.92s¹, 851 MB |
| Tackler | 0.04s, 40 MB | 0.35s, 154 MB | 2.6s¹, 1.1 GB |
| hledger | 1.6s, 114 MB | 16s¹, 484 MB | 120s¹, 5.9 GB |
| Beancount 3 (cached) | 3.8s, 99 MB | 42s¹, 700 MB | killed cold |
| Beancount 3 | 4.0s, 100 MB | 43s¹, 709 MB | killed, over 5 min |
| Ledger | 13s¹, 3.8 GB | killed, over 10 GB | killed, over 10 GB |

#### Check (validate, no report)

| tool | 10K txns | 100K txns | 1M txns |
|---|---:|---:|---:|
| rustledger (cached) | <0.01s, 28 MB | 0.04s, 117 MB | 0.34s¹, 879 MB |
| rustledger | 0.01s, 52 MB | 0.09s, 150 MB | 0.70s¹, 855 MB |
| Tackler | 0.02s, 38 MB | 0.15s, 154 MB | 1.1s¹, 1.1 GB |
| Ledger | 0.09s, 38 MB | 1.0s, 298 MB | 9.0s¹, 2.9 GB |
| Beancount 3 (cached) | 0.21s, 70 MB | 2.9s, 511 MB | 34s¹, 4.6 GB |
| hledger | 0.21s, 75 MB | 2.3s, 481 MB | 21s¹, 5.2 GB |
| Beancount 3 | 0.71s, 60 MB | 9.3s¹, 360 MB | 95s¹, 3.2 GB |

#### Throughput, first run (transactions per second, flat balance, cold)

| tool | 10K txns | 100K txns | 1M txns |
|---|---:|---:|---:|
| rustledger | 543k | 896k | 1.30M |
| Tackler | 258k | 533k | 806k |
| Ledger | 27k | 3k | killed |
| hledger | 28k | 36k | 40k |
| Beancount 3 | 10k | 9k | 9k |

#### Booking methods (10K transactions, `check`, cold)

| method | rustledger | Beancount 3 | Beancount / rustledger | hledger | hledger / rustledger | balances agree |
|---|---:|---:|---:|---:|---:|---|
| STRICT | 0.03s, 55 MB | 1.7s, 66 MB | 50x | 1.8s, 139 MB | 55x | Beancount 3: pass, hledger: pass |
| FIFO | 0.03s, 53 MB | 1.5s, 60 MB | 51x | 1.0s, 114 MB | 35x | Beancount 3: pass, hledger: pass |
| LIFO | 0.03s, 53 MB | 1.6s, 60 MB | 54x | 1.0s, 114 MB | 36x | Beancount 3: pass, hledger: pass |
| HIFO | 0.03s, 53 MB | 1.5s, 60 MB | 48x | 1.1s, 114 MB | 36x | Beancount 3: pass, hledger: pass |
| AVERAGE | 0.04s, 47 MB | not supported |  | 2.0s, 360 MB | 51x | hledger: pass, gains to the cent |

#### Beancount-native shape (rustledger and Beancount only)

Flat balance report:

| tool | 10K txns | 100K txns |
|---|---:|---:|
| rustledger (cached) | 0.02s, 38 MB | 0.09s, 170 MB |
| rustledger | 0.02s, 56 MB | 0.16s, 183 MB |
| Beancount 3 (cached) | 0.52s, 87 MB | 7.7s¹, 574 MB |
| Beancount 3 | 1.2s, 72 MB | 21s¹, 426 MB |

Check (validate, no report):

| tool | 10K txns | 100K txns |
|---|---:|---:|
| rustledger (cached) | 0.02s, 38 MB | 0.10s, 167 MB |
| rustledger | 0.03s, 59 MB | 0.17s, 187 MB |
| Beancount 3 (cached) | 0.24s, 80 MB | 3.9s, 566 MB |
| Beancount 3 | 0.94s, 64 MB | 18s¹, 419 MB |

#### Flat balance cross-check (each tool against hledger)

| size | result | rustledger | Tackler | Ledger | hledger | Beancount 3 |
|---|---|---|---|---|---|---|
| 10K | pass | pass, 15333 rows | pass, 15333 rows | pass, 15333 rows | pass, 15333 rows | pass, 15333 rows |
| 100K | pass | pass, 19500 rows | pass, 19500 rows | pass, 19500 rows | pass, 19500 rows | pass, 19500 rows |

#### Versions

- beancount: `3.2.3`
- beanquery: `0.2.0`
- hledger: `hledger 2.0, linux-x86_64`
- hyperfine: `hyperfine 2.0.0`
- ledger: `Ledger 3.4.1-20251025, the command-line accounting tool`
- python: `Python 3.11.18`
- rustledger: `rledger 0.25.0`
- rustledger_build: `release-linux (fat LTO) + mimalloc + PGO, as shipped`
- rustledger_commit: `2fbfe51f96cc`
- rustledger_release: ``
- tackler: `tackler 26.10.1`
