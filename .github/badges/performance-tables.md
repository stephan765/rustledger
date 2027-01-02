Measured 2027-01-01, 2027-01-02 on `ubuntu26 20261220.41.1` (AMD EPYC 9V45 96-Core Processor, 4 vCPUs, 15.6 GB). Seconds (the hyperfine mean; ¹ marks a single run) and peak RSS (GNU time). "(cached)" rows are warm runs, each a hit on the tool's own load cache.

#### Flat balance report

| tool | 10K txns | 100K txns | 1M txns |
|---|---:|---:|---:|
| rustledger (cached) | 0.01s, 32 MB | 0.07s, 117 MB | 0.40s¹, 881 MB |
| rustledger | 0.02s, 60 MB | 0.13s, 151 MB | 1.2s¹, 866 MB |
| Tackler | 0.03s, 44 MB | 0.18s, 154 MB | 1.3s¹, 1.1 GB |
| hledger | 0.29s, 94 MB | 2.3s, 485 MB | 26s¹, 5.2 GB |
| Ledger | 0.33s, 47 MB | 45s¹, 352 MB | killed, over 5 min |
| Beancount 3 (cached) | 0.48s, 78 MB | 4.1s, 519 MB | 78s¹, 4.7 GB |
| Beancount 3 | 0.85s, 69 MB | 8.7s¹, 368 MB | 118s¹, 3.2 GB |

#### Print

| tool | 10K txns | 100K txns | 1M txns |
|---|---:|---:|---:|
| rustledger (cached) | 0.01s, 28 MB | 0.07s, 119 MB | 0.39s¹, 877 MB |
| rustledger | 0.02s, 52 MB | 0.12s, 151 MB | 0.83s¹, 865 MB |
| Tackler | 0.02s, 38 MB | 0.21s, 154 MB | 1.8s¹, 1.1 GB |
| hledger | 0.32s, 91 MB | 3.3s, 516 MB | 34s¹, 5.2 GB |
| Beancount 3 (cached) | 0.61s, 78 MB | 7.1s, 519 MB | 103s¹, 4.7 GB |
| Beancount 3 | 1.0s, 70 MB | 11s¹, 390 MB | 149s¹, 3.5 GB |
| Ledger | 3.6s, 3.8 GB | killed, over 10 GB | killed, over 10 GB |

#### Register

| tool | 10K txns | 100K txns | 1M txns |
|---|---:|---:|---:|
| rustledger (cached) | 0.01s, 28 MB | 0.09s, 119 MB | 0.56s¹, 877 MB |
| rustledger | 0.02s, 52 MB | 0.14s, 152 MB | 0.98s¹, 851 MB |
| Tackler | 0.03s, 40 MB | 0.30s, 154 MB | 2.8s¹, 1.1 GB |
| hledger | 1.5s, 114 MB | 15s¹, 484 MB | 125s¹, 5.9 GB |
| Beancount 3 (cached) | 3.2s, 99 MB | 33s¹, 700 MB | killed cold |
| Beancount 3 | 3.4s, 100 MB | 36s¹, 709 MB | killed, over 5 min |
| Ledger | 12s¹, 3.8 GB | killed, over 10 GB | killed, over 10 GB |

#### Check (validate, no report)

| tool | 10K txns | 100K txns | 1M txns |
|---|---:|---:|---:|
| rustledger (cached) | <0.01s, 28 MB | 0.05s, 120 MB | 0.32s¹, 878 MB |
| rustledger | 0.02s, 52 MB | 0.11s, 152 MB | 0.73s¹, 855 MB |
| Tackler | 0.02s, 37 MB | 0.15s, 154 MB | 1.2s¹, 1.1 GB |
| Ledger | 0.07s, 38 MB | 0.87s, 298 MB | 10s¹, 2.9 GB |
| hledger | 0.17s, 74 MB | 1.9s, 481 MB | 21s¹, 5.2 GB |
| Beancount 3 (cached) | 0.18s, 71 MB | 2.0s, 511 MB | 38s¹, 4.6 GB |
| Beancount 3 | 0.61s, 61 MB | 7.0s, 360 MB | 91s¹, 3.2 GB |

#### Throughput, first run (transactions per second, flat balance, cold)

| tool | 10K txns | 100K txns | 1M txns |
|---|---:|---:|---:|
| rustledger | 541k | 786k | 813k |
| Tackler | 333k | 560k | 781k |
| Ledger | 30k | 2k | killed |
| hledger | 34k | 44k | 39k |
| Beancount 3 | 12k | 12k | 8k |

#### Booking methods (10K transactions, `check`, cold)

| method | rustledger | Beancount 3 | Beancount / rustledger | hledger | hledger / rustledger | balances agree |
|---|---:|---:|---:|---:|---:|---|
| STRICT | 0.03s, 53 MB | 1.5s, 66 MB | 46x | 1.5s, 142 MB | 48x | Beancount 3: pass, hledger: pass |
| FIFO | 0.03s, 55 MB | 1.3s, 60 MB | 45x | 0.86s, 114 MB | 30x | Beancount 3: pass, hledger: pass |
| LIFO | 0.03s, 53 MB | 1.4s, 60 MB | 49x | 0.88s, 114 MB | 31x | Beancount 3: pass, hledger: pass |
| HIFO | 0.03s, 53 MB | 1.3s, 60 MB | 44x | 0.94s, 114 MB | 31x | Beancount 3: pass, hledger: pass |
| AVERAGE | 0.04s, 51 MB | not supported |  | 1.7s, 361 MB | 48x | hledger: pass, gains to the cent |

#### Beancount-native shape (rustledger and Beancount only)

Flat balance report:

| tool | 10K txns | 100K txns |
|---|---:|---:|
| rustledger (cached) | 0.02s, 38 MB | 0.10s, 169 MB |
| rustledger | 0.02s, 54 MB | 0.16s, 183 MB |
| Beancount 3 (cached) | 0.39s, 87 MB | 8.0s¹, 574 MB |
| Beancount 3 | 1.0s, 72 MB | 21s¹, 426 MB |

Check (validate, no report):

| tool | 10K txns | 100K txns |
|---|---:|---:|
| rustledger (cached) | 0.02s, 38 MB | 0.10s, 169 MB |
| rustledger | 0.02s, 56 MB | 0.17s, 187 MB |
| Beancount 3 (cached) | 0.19s, 80 MB | 4.1s, 566 MB |
| Beancount 3 | 0.82s, 64 MB | 17s¹, 419 MB |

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
