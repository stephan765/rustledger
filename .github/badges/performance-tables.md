Measured 2026-12-12, 2026-12-17 on `ubuntu26 20261129.15.1` (AMD EPYC 9V45 96-Core Processor, 4 vCPUs, 15.6 GB). Seconds (the hyperfine mean; ¹ marks a single run) and peak RSS (GNU time). "(cached)" rows are warm runs, each a hit on the tool's own load cache.

#### Flat balance report

| tool | 10K txns | 100K txns | 1M txns |
|---|---:|---:|---:|
| rustledger (cached) | 0.02s, 30 MB | 0.09s, 117 MB | 0.41s¹, 883 MB |
| rustledger | 0.03s, 60 MB | 0.19s, 150 MB | 0.77s¹, 853 MB |
| Tackler | 0.04s, 44 MB | 0.24s, 154 MB | 1.2s¹, 1.1 GB |
| hledger | 0.41s, 94 MB | 3.0s, 485 MB | 25s¹, 5.2 GB |
| Ledger | 0.44s, 47 MB | 51s¹, 352 MB | killed, over 5 min |
| Beancount 3 (cached) | 0.63s, 78 MB | 5.4s, 519 MB | 75s¹, 4.7 GB |
| Beancount 3 | 1.2s, 70 MB | 12s¹, 368 MB | 117s¹, 3.2 GB |

#### Print

| tool | 10K txns | 100K txns | 1M txns |
|---|---:|---:|---:|
| rustledger (cached) | 0.01s, 28 MB | 0.08s, 119 MB | 0.41s¹, 879 MB |
| rustledger | 0.02s, 56 MB | 0.18s, 148 MB | 0.78s¹, 863 MB |
| Tackler | 0.03s, 38 MB | 0.29s, 154 MB | 1.7s¹, 1.1 GB |
| hledger | 0.47s, 91 MB | 4.5s, 516 MB | 32s¹, 5.2 GB |
| Beancount 3 (cached) | 0.85s, 78 MB | 9.4s¹, 519 MB | 100s¹, 4.7 GB |
| Beancount 3 | 1.4s, 69 MB | 15s¹, 390 MB | 140s¹, 3.5 GB |
| Ledger | 4.9s, 3.8 GB | killed, over 10 GB | killed, over 10 GB |

#### Register

| tool | 10K txns | 100K txns | 1M txns |
|---|---:|---:|---:|
| rustledger (cached) | 0.02s, 28 MB | 0.11s, 119 MB | 0.59s¹, 875 MB |
| rustledger | 0.03s, 54 MB | 0.18s, 151 MB | 0.92s¹, 851 MB |
| Tackler | 0.05s, 40 MB | 0.41s, 154 MB | 2.6s¹, 1.1 GB |
| hledger | 2.0s, 114 MB | 19s¹, 484 MB | 120s¹, 5.9 GB |
| Beancount 3 (cached) | 4.4s, 99 MB | 45s¹, 700 MB | killed cold |
| Beancount 3 | 4.8s, 100 MB | 50s¹, 709 MB | killed, over 5 min |
| Ledger | 16s¹, 3.8 GB | killed, over 10 GB | killed, over 10 GB |

#### Check (validate, no report)

| tool | 10K txns | 100K txns | 1M txns |
|---|---:|---:|---:|
| rustledger (cached) | 0.01s, 28 MB | 0.07s, 117 MB | 0.34s¹, 879 MB |
| rustledger | 0.02s, 52 MB | 0.14s, 152 MB | 0.70s¹, 855 MB |
| Tackler | 0.03s, 38 MB | 0.20s, 154 MB | 1.1s¹, 1.1 GB |
| Ledger | 0.11s, 38 MB | 1.2s, 298 MB | 9.0s¹, 2.9 GB |
| Beancount 3 (cached) | 0.22s, 70 MB | 2.4s, 511 MB | 34s¹, 4.6 GB |
| hledger | 0.24s, 74 MB | 2.5s, 481 MB | 21s¹, 5.2 GB |
| Beancount 3 | 0.86s, 61 MB | 9.8s¹, 360 MB | 95s¹, 3.2 GB |

#### Throughput, first run (transactions per second, flat balance, cold)

| tool | 10K txns | 100K txns | 1M txns |
|---|---:|---:|---:|
| rustledger | 358k | 539k | 1.30M |
| Tackler | 223k | 410k | 806k |
| Ledger | 23k | 2k | killed |
| hledger | 25k | 33k | 40k |
| Beancount 3 | 8k | 9k | 9k |

#### Booking methods (10K transactions, `check`, cold)

| method | rustledger | Beancount 3 | Beancount / rustledger | hledger | hledger / rustledger | balances agree |
|---|---:|---:|---:|---:|---:|---|
| STRICT | 0.04s, 55 MB | 2.0s, 66 MB | 44x | 2.1s, 139 MB | 46x | Beancount 3: pass, hledger: pass |
| FIFO | 0.04s, 55 MB | 1.7s, 60 MB | 42x | 1.2s, 114 MB | 29x | Beancount 3: pass, hledger: pass |
| LIFO | 0.04s, 53 MB | 1.9s, 60 MB | 49x | 1.2s, 114 MB | 32x | Beancount 3: pass, hledger: pass |
| HIFO | 0.04s, 55 MB | 1.8s, 60 MB | 45x | 1.3s, 114 MB | 33x | Beancount 3: pass, hledger: pass |
| AVERAGE | 0.05s, 49 MB | not supported |  | 2.3s, 361 MB | 48x | hledger: pass, gains to the cent |

#### Beancount-native shape (rustledger and Beancount only)

Flat balance report:

| tool | 10K txns | 100K txns |
|---|---:|---:|
| rustledger (cached) | 0.02s, 38 MB | 0.09s, 170 MB |
| rustledger | 0.03s, 56 MB | 0.16s, 183 MB |
| Beancount 3 (cached) | 0.52s, 87 MB | 7.7s¹, 574 MB |
| Beancount 3 | 1.4s, 72 MB | 21s¹, 426 MB |

Check (validate, no report):

| tool | 10K txns | 100K txns |
|---|---:|---:|
| rustledger (cached) | 0.02s, 38 MB | 0.10s, 167 MB |
| rustledger | 0.04s, 56 MB | 0.17s, 187 MB |
| Beancount 3 (cached) | 0.25s, 80 MB | 3.9s, 566 MB |
| Beancount 3 | 1.1s, 64 MB | 18s¹, 419 MB |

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
