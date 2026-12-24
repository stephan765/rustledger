Measured 2026-12-19, 2026-12-24 on `ubuntu26 20261214.36.1` (AMD EPYC 7763 64-Core Processor, 4 vCPUs, 15.6 GB). Seconds (the hyperfine mean; ¹ marks a single run) and peak RSS (GNU time). "(cached)" rows are warm runs, each a hit on the tool's own load cache.

#### Flat balance report

| tool | 10K txns | 100K txns | 1M txns |
|---|---:|---:|---:|
| rustledger (cached) | 0.01s, 30 MB | 0.08s, 117 MB | 0.58s¹, 875 MB |
| rustledger | 0.02s, 60 MB | 0.11s, 150 MB | 1.3s¹, 807 MB |
| Tackler | 0.03s, 44 MB | 0.15s, 154 MB | 2.0s¹, 1.1 GB |
| Ledger | 0.29s, 48 MB | 39s¹, 352 MB | killed, over 5 min |
| hledger | 0.33s, 94 MB | 2.5s, 484 MB | 36s¹, 5.2 GB |
| Beancount 3 (cached) | 0.83s, 78 MB | 8.0s¹, 518 MB | 62s¹, 4.7 GB |
| Beancount 3 | 1.00s, 69 MB | 12s¹, 368 MB | 133s¹, 3.2 GB |

#### Print

| tool | 10K txns | 100K txns | 1M txns |
|---|---:|---:|---:|
| rustledger (cached) | <0.01s, 28 MB | 0.05s, 116 MB | 0.60s¹, 873 MB |
| rustledger | 0.01s, 52 MB | 0.09s, 150 MB | 1.3s¹, 807 MB |
| Tackler | 0.02s, 38 MB | 0.18s, 154 MB | 2.8s¹, 1.1 GB |
| hledger | 0.33s, 91 MB | 3.4s, 516 MB | 54s¹, 5.2 GB |
| Beancount 3 (cached) | 0.96s, 78 MB | 11s¹, 519 MB | 108s¹, 4.7 GB |
| Beancount 3 | 1.2s, 69 MB | 14s¹, 390 MB | 181s¹, 3.5 GB |
| Ledger | 3.5s, 3.8 GB | killed, over 10 GB | killed, over 10 GB |

#### Register

| tool | 10K txns | 100K txns | 1M txns |
|---|---:|---:|---:|
| rustledger (cached) | 0.01s, 32 MB | 0.07s, 117 MB | 0.90s¹, 873 MB |
| rustledger | 0.02s, 54 MB | 0.11s, 151 MB | 1.6s¹, 806 MB |
| Tackler | 0.03s, 40 MB | 0.30s, 154 MB | 4.3s¹, 1.1 GB |
| hledger | 1.3s, 114 MB | 12s¹, 484 MB | 229s¹, 5.9 GB |
| Beancount 3 (cached) | 3.3s, 99 MB | 36s¹, 700 MB | killed cold |
| Beancount 3 | 3.3s, 100 MB | 36s¹, 709 MB | killed, over 5 min |
| Ledger | 9.7s¹, 3.8 GB | killed, over 10 GB | killed, over 10 GB |

#### Check (validate, no report)

| tool | 10K txns | 100K txns | 1M txns |
|---|---:|---:|---:|
| rustledger (cached) | <0.01s, 30 MB | 0.04s, 118 MB | 0.47s¹, 873 MB |
| rustledger | 0.01s, 52 MB | 0.08s, 151 MB | 1.2s¹, 809 MB |
| Tackler | 0.02s, 37 MB | 0.12s, 154 MB | 1.8s¹, 1.1 GB |
| Ledger | 0.07s, 38 MB | 0.89s, 298 MB | 15s¹, 2.9 GB |
| hledger | 0.18s, 74 MB | 2.0s, 481 MB | 31s¹, 5.2 GB |
| Beancount 3 (cached) | 0.27s, 70 MB | 3.9s, 511 MB | 29s¹, 4.6 GB |
| Beancount 3 | 0.67s, 60 MB | 9.2s¹, 360 MB | 113s¹, 3.2 GB |

#### Throughput, first run (transactions per second, flat balance, cold)

| tool | 10K txns | 100K txns | 1M txns |
|---|---:|---:|---:|
| rustledger | 599k | 871k | 763k |
| Tackler | 309k | 656k | 503k |
| Ledger | 35k | 3k | killed |
| hledger | 30k | 40k | 28k |
| Beancount 3 | 10k | 8k | 8k |

#### Booking methods (10K transactions, `check`, cold)

| method | rustledger | Beancount 3 | Beancount / rustledger | hledger | hledger / rustledger | balances agree |
|---|---:|---:|---:|---:|---:|---|
| STRICT | 0.03s, 55 MB | 1.5s, 66 MB | 50x | 1.5s, 139 MB | 49x | Beancount 3: pass, hledger: pass |
| FIFO | 0.03s, 53 MB | 1.3s, 60 MB | 50x | 0.88s, 114 MB | 33x | Beancount 3: pass, hledger: pass |
| LIFO | 0.03s, 51 MB | 1.3s, 60 MB | 51x | 0.88s, 114 MB | 33x | Beancount 3: pass, hledger: pass |
| HIFO | 0.03s, 52 MB | 1.3s, 60 MB | 42x | 0.96s, 114 MB | 32x | Beancount 3: pass, hledger: pass |
| AVERAGE | 0.03s, 49 MB | not supported |  | 1.7s, 361 MB | 49x | hledger: pass, gains to the cent |

#### Beancount-native shape (rustledger and Beancount only)

Flat balance report:

| tool | 10K txns | 100K txns |
|---|---:|---:|
| rustledger (cached) | 0.01s, 33 MB | 0.13s, 169 MB |
| rustledger | 0.02s, 54 MB | 0.23s, 183 MB |
| Beancount 3 (cached) | 0.69s, 87 MB | 7.0s, 574 MB |
| Beancount 3 | 1.2s, 72 MB | 30s¹, 426 MB |

Check (validate, no report):

| tool | 10K txns | 100K txns |
|---|---:|---:|
| rustledger (cached) | 0.01s, 33 MB | 0.14s, 169 MB |
| rustledger | 0.02s, 56 MB | 0.24s, 187 MB |
| Beancount 3 (cached) | 0.27s, 80 MB | 3.5s, 566 MB |
| Beancount 3 | 0.89s, 64 MB | 27s¹, 419 MB |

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
