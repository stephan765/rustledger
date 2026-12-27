Measured 2026-12-26, 2026-12-27 on `ubuntu26 20261214.36.1` (AMD EPYC 9V74 80-Core Processor, 4 vCPUs, 15.6 GB). Seconds (the hyperfine mean; ¹ marks a single run) and peak RSS (GNU time). "(cached)" rows are warm runs, each a hit on the tool's own load cache.

#### Flat balance report

| tool | 10K txns | 100K txns | 1M txns |
|---|---:|---:|---:|
| rustledger (cached) | 0.02s, 30 MB | 0.08s, 115 MB | 0.54s¹, 883 MB |
| rustledger | 0.02s, 58 MB | 0.15s, 150 MB | 1.2s¹, 836 MB |
| Tackler | 0.05s, 44 MB | 0.23s, 154 MB | 1.7s¹, 1.1 GB |
| hledger | 0.50s, 94 MB | 3.6s, 485 MB | 32s¹, 5.2 GB |
| Ledger | 0.56s, 48 MB | 56s¹, 352 MB | killed, over 5 min |
| Beancount 3 (cached) | 0.82s, 78 MB | 7.2s, 519 MB | 73s¹, 4.7 GB |
| Beancount 3 | 1.4s, 70 MB | 15s¹, 368 MB | 127s¹, 3.2 GB |

#### Print

| tool | 10K txns | 100K txns | 1M txns |
|---|---:|---:|---:|
| rustledger (cached) | 0.01s, 30 MB | 0.08s, 117 MB | 0.52s¹, 879 MB |
| rustledger | 0.02s, 52 MB | 0.14s, 153 MB | 1.1s¹, 809 MB |
| Tackler | 0.04s, 38 MB | 0.29s, 154 MB | 2.4s¹, 1.1 GB |
| hledger | 0.57s, 91 MB | 5.5s, 516 MB | 43s¹, 5.2 GB |
| Beancount 3 (cached) | 1.0s, 78 MB | 12s¹, 519 MB | 109s¹, 4.7 GB |
| Beancount 3 | 1.9s, 70 MB | 19s¹, 390 MB | 164s¹, 3.5 GB |
| Ledger | 6.1s, 3.8 GB | killed, over 10 GB | killed, over 10 GB |

#### Register

| tool | 10K txns | 100K txns | 1M txns |
|---|---:|---:|---:|
| rustledger (cached) | 0.02s, 28 MB | 0.10s, 117 MB | 0.76s¹, 879 MB |
| rustledger | 0.03s, 54 MB | 0.17s, 149 MB | 1.4s¹, 837 MB |
| Tackler | 0.05s, 40 MB | 0.44s, 154 MB | 3.8s¹, 1.1 GB |
| hledger | 2.4s, 114 MB | 23s¹, 484 MB | 168s¹, 5.9 GB |
| Beancount 3 (cached) | 5.2s, 98 MB | 53s¹, 700 MB | killed cold |
| Beancount 3 | 5.6s, 100 MB | 58s¹, 709 MB | killed, over 5 min |
| Ledger | 16s¹, 3.8 GB | killed, over 10 GB | killed, over 10 GB |

#### Check (validate, no report)

| tool | 10K txns | 100K txns | 1M txns |
|---|---:|---:|---:|
| rustledger (cached) | 0.01s, 28 MB | 0.06s, 117 MB | 0.40s¹, 879 MB |
| rustledger | 0.02s, 54 MB | 0.13s, 152 MB | 1.0s¹, 831 MB |
| Tackler | 0.02s, 38 MB | 0.19s, 154 MB | 1.6s¹, 1.1 GB |
| Ledger | 0.12s, 38 MB | 1.4s, 298 MB | 13s¹, 2.9 GB |
| Beancount 3 (cached) | 0.26s, 70 MB | 3.1s, 511 MB | 32s¹, 4.6 GB |
| hledger | 0.29s, 74 MB | 3.0s, 481 MB | 27s¹, 5.2 GB |
| Beancount 3 | 1.1s, 60 MB | 13s¹, 360 MB | 99s¹, 3.2 GB |

#### Throughput, first run (transactions per second, flat balance, cold)

| tool | 10K txns | 100K txns | 1M txns |
|---|---:|---:|---:|
| rustledger | 407k | 689k | 847k |
| Tackler | 211k | 434k | 595k |
| Ledger | 18k | 2k | killed |
| hledger | 20k | 28k | 32k |
| Beancount 3 | 7k | 7k | 8k |

#### Booking methods (10K transactions, `check`, cold)

| method | rustledger | Beancount 3 | Beancount / rustledger | hledger | hledger / rustledger | balances agree |
|---|---:|---:|---:|---:|---:|---|
| STRICT | 0.04s, 55 MB | 2.5s, 66 MB | 60x | 2.7s, 139 MB | 66x | Beancount 3: pass, hledger: pass |
| FIFO | 0.04s, 55 MB | 2.2s, 60 MB | 59x | 1.5s, 114 MB | 40x | Beancount 3: pass, hledger: pass |
| LIFO | 0.04s, 53 MB | 2.4s, 60 MB | 58x | 1.5s, 114 MB | 36x | Beancount 3: pass, hledger: pass |
| HIFO | 0.04s, 53 MB | 2.2s, 60 MB | 57x | 1.6s, 114 MB | 41x | Beancount 3: pass, hledger: pass |
| AVERAGE | 0.05s, 47 MB | not supported |  | 2.7s, 361 MB | 58x | hledger: pass, gains to the cent |

#### Beancount-native shape (rustledger and Beancount only)

Flat balance report:

| tool | 10K txns | 100K txns |
|---|---:|---:|
| rustledger (cached) | 0.02s, 33 MB | 0.12s, 169 MB |
| rustledger | 0.03s, 54 MB | 0.20s, 183 MB |
| Beancount 3 (cached) | 0.80s, 87 MB | 8.1s¹, 574 MB |
| Beancount 3 | 1.8s, 72 MB | 26s¹, 426 MB |

Check (validate, no report):

| tool | 10K txns | 100K txns |
|---|---:|---:|
| rustledger (cached) | 0.02s, 37 MB | 0.12s, 169 MB |
| rustledger | 0.03s, 54 MB | 0.21s, 187 MB |
| Beancount 3 (cached) | 0.31s, 80 MB | 3.9s, 566 MB |
| Beancount 3 | 1.4s, 63 MB | 23s¹, 419 MB |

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
