Measured 2026-12-19, 2026-12-20 on `ubuntu26 20261214.36.1` (AMD EPYC 7763 64-Core Processor, 4 vCPUs, 15.6 GB). Seconds (the hyperfine mean; ¹ marks a single run) and peak RSS (GNU time). "(cached)" rows are warm runs, each a hit on the tool's own load cache.

#### Flat balance report

| tool | 10K txns | 100K txns | 1M txns |
|---|---:|---:|---:|
| rustledger (cached) | 0.02s, 30 MB | 0.10s, 117 MB | 0.58s¹, 875 MB |
| rustledger | 0.02s, 58 MB | 0.19s, 150 MB | 1.3s¹, 807 MB |
| Tackler | 0.05s, 44 MB | 0.23s, 154 MB | 2.0s¹, 1.1 GB |
| hledger | 0.46s, 94 MB | 3.7s, 484 MB | 36s¹, 5.2 GB |
| Ledger | 0.53s, 47 MB | 88s¹, 352 MB | killed, over 5 min |
| Beancount 3 (cached) | 0.99s, 78 MB | 7.0s, 518 MB | 62s¹, 4.7 GB |
| Beancount 3 | 1.6s, 69 MB | 15s¹, 368 MB | 133s¹, 3.2 GB |

#### Print

| tool | 10K txns | 100K txns | 1M txns |
|---|---:|---:|---:|
| rustledger (cached) | 0.01s, 28 MB | 0.07s, 119 MB | 0.60s¹, 873 MB |
| rustledger | 0.02s, 58 MB | 0.15s, 152 MB | 1.3s¹, 807 MB |
| Tackler | 0.04s, 38 MB | 0.29s, 154 MB | 2.8s¹, 1.1 GB |
| hledger | 0.56s, 90 MB | 5.6s, 516 MB | 54s¹, 5.2 GB |
| Beancount 3 (cached) | 1.3s, 78 MB | 11s¹, 519 MB | 108s¹, 4.7 GB |
| Beancount 3 | 1.9s, 70 MB | 19s¹, 390 MB | 181s¹, 3.5 GB |
| Ledger | 5.8s, 3.8 GB | killed, over 10 GB | killed, over 10 GB |

#### Register

| tool | 10K txns | 100K txns | 1M txns |
|---|---:|---:|---:|
| rustledger (cached) | 0.02s, 30 MB | 0.10s, 118 MB | 0.90s¹, 873 MB |
| rustledger | 0.02s, 52 MB | 0.18s, 151 MB | 1.6s¹, 806 MB |
| Tackler | 0.05s, 40 MB | 0.45s, 154 MB | 4.3s¹, 1.1 GB |
| hledger | 2.4s, 114 MB | 23s¹, 484 MB | 229s¹, 5.9 GB |
| Beancount 3 (cached) | 5.5s, 99 MB | 53s¹, 700 MB | killed cold |
| Beancount 3 | 5.8s, 100 MB | 58s¹, 709 MB | killed, over 5 min |
| Ledger | 16s¹, 3.8 GB | killed, over 10 GB | killed, over 10 GB |

#### Check (validate, no report)

| tool | 10K txns | 100K txns | 1M txns |
|---|---:|---:|---:|
| rustledger (cached) | 0.01s, 28 MB | 0.06s, 119 MB | 0.47s¹, 873 MB |
| rustledger | 0.02s, 54 MB | 0.13s, 152 MB | 1.2s¹, 809 MB |
| Tackler | 0.03s, 38 MB | 0.19s, 154 MB | 1.8s¹, 1.1 GB |
| Ledger | 0.11s, 38 MB | 1.4s, 298 MB | 15s¹, 2.9 GB |
| Beancount 3 (cached) | 0.30s, 70 MB | 3.1s, 511 MB | 29s¹, 4.6 GB |
| hledger | 0.33s, 74 MB | 3.1s, 481 MB | 31s¹, 5.2 GB |
| Beancount 3 | 1.1s, 60 MB | 12s¹, 360 MB | 113s¹, 3.2 GB |

#### Throughput, first run (transactions per second, flat balance, cold)

| tool | 10K txns | 100K txns | 1M txns |
|---|---:|---:|---:|
| rustledger | 437k | 534k | 763k |
| Tackler | 208k | 428k | 503k |
| Ledger | 19k | 1k | killed |
| hledger | 22k | 27k | 28k |
| Beancount 3 | 6k | 7k | 8k |

#### Booking methods (10K transactions, `check`, cold)

| method | rustledger | Beancount 3 | Beancount / rustledger | hledger | hledger / rustledger | balances agree |
|---|---:|---:|---:|---:|---:|---|
| STRICT | 0.04s, 53 MB | 2.5s, 66 MB | 57x | 2.8s, 142 MB | 63x | Beancount 3: pass, hledger: pass |
| FIFO | 0.04s, 55 MB | 2.2s, 60 MB | 58x | 1.5s, 114 MB | 40x | Beancount 3: pass, hledger: pass |
| LIFO | 0.04s, 51 MB | 2.4s, 60 MB | 62x | 1.5s, 114 MB | 39x | Beancount 3: pass, hledger: pass |
| HIFO | 0.04s, 53 MB | 2.2s, 60 MB | 58x | 1.6s, 114 MB | 42x | Beancount 3: pass, hledger: pass |
| AVERAGE | 0.05s, 49 MB | not supported |  | 2.7s, 361 MB | 55x | hledger: pass, gains to the cent |

#### Beancount-native shape (rustledger and Beancount only)

Flat balance report:

| tool | 10K txns | 100K txns |
|---|---:|---:|
| rustledger (cached) | 0.02s, 34 MB | 0.13s, 169 MB |
| rustledger | 0.03s, 54 MB | 0.23s, 183 MB |
| Beancount 3 (cached) | 0.80s, 87 MB | 7.0s, 574 MB |
| Beancount 3 | 1.9s, 72 MB | 30s¹, 426 MB |

Check (validate, no report):

| tool | 10K txns | 100K txns |
|---|---:|---:|
| rustledger (cached) | 0.02s, 33 MB | 0.14s, 169 MB |
| rustledger | 0.03s, 52 MB | 0.24s, 187 MB |
| Beancount 3 (cached) | 0.32s, 80 MB | 3.5s, 566 MB |
| Beancount 3 | 1.4s, 64 MB | 27s¹, 419 MB |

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
