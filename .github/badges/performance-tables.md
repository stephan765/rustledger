Measured 2026-12-26, 2026-12-30 on `ubuntu26 20261214.36.1` (AMD EPYC 9V74 80-Core Processor, 4 vCPUs, 15.6 GB). Seconds (the hyperfine mean; ¹ marks a single run) and peak RSS (GNU time). "(cached)" rows are warm runs, each a hit on the tool's own load cache.

#### Flat balance report

| tool | 10K txns | 100K txns | 1M txns |
|---|---:|---:|---:|
| rustledger (cached) | <0.01s, 34 MB | 0.05s, 117 MB | 0.54s¹, 883 MB |
| rustledger | 0.02s, 58 MB | 0.08s, 152 MB | 1.2s¹, 836 MB |
| Tackler | 0.03s, 44 MB | 0.14s, 154 MB | 1.7s¹, 1.1 GB |
| hledger | 0.27s, 94 MB | 2.3s, 485 MB | 32s¹, 5.2 GB |
| Ledger | 0.28s, 47 MB | 23s¹, 352 MB | killed, over 5 min |
| Beancount 3 (cached) | 0.54s, 78 MB | 7.1s, 518 MB | 73s¹, 4.7 GB |
| Beancount 3 | 0.71s, 69 MB | 11s¹, 368 MB | 127s¹, 3.2 GB |

#### Print

| tool | 10K txns | 100K txns | 1M txns |
|---|---:|---:|---:|
| rustledger (cached) | <0.01s, 28 MB | 0.05s, 117 MB | 0.52s¹, 879 MB |
| rustledger | 0.01s, 51 MB | 0.08s, 150 MB | 1.1s¹, 809 MB |
| Tackler | 0.02s, 38 MB | 0.17s, 154 MB | 2.4s¹, 1.1 GB |
| hledger | 0.28s, 91 MB | 3.2s, 516 MB | 43s¹, 5.2 GB |
| Beancount 3 (cached) | 0.65s, 78 MB | 9.4s¹, 519 MB | 109s¹, 4.7 GB |
| Beancount 3 | 0.85s, 70 MB | 12s¹, 390 MB | 164s¹, 3.5 GB |
| Ledger | 3.4s, 3.8 GB | killed, over 10 GB | killed, over 10 GB |

#### Register

| tool | 10K txns | 100K txns | 1M txns |
|---|---:|---:|---:|
| rustledger (cached) | <0.01s, 32 MB | 0.06s, 119 MB | 0.76s¹, 879 MB |
| rustledger | 0.02s, 52 MB | 0.10s, 149 MB | 1.4s¹, 837 MB |
| Tackler | 0.03s, 40 MB | 0.26s, 154 MB | 3.8s¹, 1.1 GB |
| hledger | 1.1s, 114 MB | 12s¹, 484 MB | 168s¹, 5.9 GB |
| Beancount 3 (cached) | 2.8s, 99 MB | 33s¹, 700 MB | killed cold |
| Beancount 3 | 2.9s, 100 MB | 34s¹, 709 MB | killed, over 5 min |
| Ledger | 9.4s¹, 3.8 GB | killed, over 10 GB | killed, over 10 GB |

#### Check (validate, no report)

| tool | 10K txns | 100K txns | 1M txns |
|---|---:|---:|---:|
| rustledger (cached) | <0.01s, 30 MB | 0.04s, 117 MB | 0.40s¹, 879 MB |
| rustledger | 0.01s, 58 MB | 0.07s, 150 MB | 1.0s¹, 831 MB |
| Tackler | 0.02s, 37 MB | 0.12s, 154 MB | 1.6s¹, 1.1 GB |
| Ledger | 0.07s, 38 MB | 0.76s, 298 MB | 13s¹, 2.9 GB |
| hledger | 0.15s, 75 MB | 1.9s, 481 MB | 27s¹, 5.2 GB |
| Beancount 3 (cached) | 0.19s, 71 MB | 3.4s, 511 MB | 32s¹, 4.6 GB |
| Beancount 3 | 0.49s, 60 MB | 8.4s¹, 360 MB | 99s¹, 3.2 GB |

#### Throughput, first run (transactions per second, flat balance, cold)

| tool | 10K txns | 100K txns | 1M txns |
|---|---:|---:|---:|
| rustledger | 581k | 1.23M | 847k |
| Tackler | 328k | 722k | 595k |
| Ledger | 36k | 4k | killed |
| hledger | 36k | 44k | 32k |
| Beancount 3 | 14k | 9k | 8k |

#### Booking methods (10K transactions, `check`, cold)

| method | rustledger | Beancount 3 | Beancount / rustledger | hledger | hledger / rustledger | balances agree |
|---|---:|---:|---:|---:|---:|---|
| STRICT | 0.03s, 54 MB | 1.3s, 66 MB | 47x | 1.3s, 142 MB | 50x | Beancount 3: pass, hledger: pass |
| FIFO | 0.03s, 53 MB | 1.1s, 60 MB | 44x | 0.79s, 114 MB | 31x | Beancount 3: pass, hledger: pass |
| LIFO | 0.03s, 51 MB | 1.2s, 60 MB | 48x | 0.80s, 114 MB | 32x | Beancount 3: pass, hledger: pass |
| HIFO | 0.03s, 51 MB | 1.1s, 60 MB | 45x | 0.82s, 114 MB | 32x | Beancount 3: pass, hledger: pass |
| AVERAGE | 0.03s, 49 MB | not supported |  | 1.5s, 361 MB | 47x | hledger: pass, gains to the cent |

#### Beancount-native shape (rustledger and Beancount only)

Flat balance report:

| tool | 10K txns | 100K txns |
|---|---:|---:|
| rustledger (cached) | 0.01s, 38 MB | 0.12s, 169 MB |
| rustledger | 0.02s, 55 MB | 0.20s, 183 MB |
| Beancount 3 (cached) | 0.44s, 87 MB | 8.1s¹, 574 MB |
| Beancount 3 | 0.96s, 72 MB | 26s¹, 426 MB |

Check (validate, no report):

| tool | 10K txns | 100K txns |
|---|---:|---:|
| rustledger (cached) | 0.01s, 33 MB | 0.12s, 169 MB |
| rustledger | 0.02s, 56 MB | 0.21s, 187 MB |
| Beancount 3 (cached) | 0.20s, 80 MB | 3.9s, 566 MB |
| Beancount 3 | 0.79s, 64 MB | 23s¹, 419 MB |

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
