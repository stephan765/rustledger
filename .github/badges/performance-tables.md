Measured 2026-12-11 on `ubuntu26 20261129.15.1` (Intel(R) Xeon(R) 6973P-C, 4 vCPUs, 15.6 GB). Seconds (the hyperfine mean; ¹ marks a single run) and peak RSS (GNU time). "(cached)" rows are warm runs, each a hit on the tool's own load cache.

#### Flat balance report

| tool | 10K txns | 100K txns |
|---|---:|---:|
| rustledger (cached) | 0.01s, 32 MB | 0.09s, 119 MB |
| rustledger | 0.02s, 58 MB | 0.15s, 150 MB |
| Tackler | 0.04s, 44 MB | 0.20s, 154 MB |
| hledger | 0.35s, 121 MB | 2.7s, 511 MB |
| Ledger | 0.38s, 47 MB | 47s¹, 352 MB |
| Beancount 3 (cached) | 0.54s, 78 MB | 5.5s, 519 MB |
| Beancount 3 | 0.98s, 69 MB | 10s¹, 368 MB |

#### Print

| tool | 10K txns | 100K txns |
|---|---:|---:|
| rustledger (cached) | 0.01s, 30 MB | 0.08s, 117 MB |
| rustledger | 0.02s, 52 MB | 0.14s, 150 MB |
| Tackler | 0.03s, 38 MB | 0.23s, 154 MB |
| hledger | 0.38s, 118 MB | 3.8s, 543 MB |
| Beancount 3 (cached) | 0.69s, 78 MB | 8.3s¹, 519 MB |
| Beancount 3 | 1.2s, 70 MB | 13s¹, 390 MB |
| Ledger | 4.1s, 3.8 GB | killed, over 10 GB |

#### Register

| tool | 10K txns | 100K txns |
|---|---:|---:|
| rustledger (cached) | 0.02s, 28 MB | 0.09s, 117 MB |
| rustledger | 0.02s, 54 MB | 0.16s, 151 MB |
| Tackler | 0.04s, 40 MB | 0.34s, 154 MB |
| hledger | 1.6s, 140 MB | 16s¹, 510 MB |
| Beancount 3 (cached) | 3.5s, 99 MB | 37s¹, 700 MB |
| Beancount 3 | 3.8s, 100 MB | 42s¹, 709 MB |
| Ledger | 13s¹, 3.8 GB | killed, over 10 GB |

#### Check (validate, no report)

| tool | 10K txns | 100K txns |
|---|---:|---:|
| rustledger (cached) | 0.01s, 28 MB | 0.07s, 119 MB |
| rustledger | 0.02s, 52 MB | 0.13s, 149 MB |
| Tackler | 0.02s, 37 MB | 0.17s, 154 MB |
| Ledger | 0.08s, 38 MB | 0.97s, 298 MB |
| Beancount 3 (cached) | 0.20s, 71 MB | 2.5s, 511 MB |
| hledger | 0.20s, 100 MB | 2.2s, 506 MB |
| Beancount 3 | 0.69s, 60 MB | 8.2s¹, 360 MB |

#### Throughput, first run (transactions per second, flat balance, cold)

| tool | 10K txns | 100K txns |
|---|---:|---:|
| rustledger | 431k | 689k |
| Tackler | 267k | 495k |
| Ledger | 27k | 2k |
| hledger | 28k | 37k |
| Beancount 3 | 10k | 10k |

#### Booking methods (10K transactions, `check`, cold)

| method | rustledger | Beancount 3 | Beancount / rustledger | hledger | hledger / rustledger | balances agree |
|---|---:|---:|---:|---:|---:|---|
| STRICT | 0.04s, 55 MB | 1.6s, 66 MB | 42x | 1.7s, 164 MB | 45x | Beancount 3: pass, hledger: pass |
| FIFO | 0.03s, 53 MB | 1.4s, 60 MB | 44x | 0.98s, 139 MB | 31x | Beancount 3: pass, hledger: pass |
| LIFO | 0.03s, 53 MB | 1.5s, 60 MB | 45x | 1.00s, 139 MB | 30x | Beancount 3: pass, hledger: pass |
| HIFO | 0.04s, 53 MB | 1.5s, 60 MB | 41x | 1.1s, 139 MB | 30x | Beancount 3: pass, hledger: pass |
| AVERAGE | 0.04s, 49 MB | not supported |  | 2.0s, 386 MB | 48x | hledger: pass, gains to the cent |

#### Beancount-native shape (rustledger and Beancount only)

Flat balance report:

| tool | 10K txns |
|---|---:|
| rustledger (cached) | 0.02s, 38 MB |
| rustledger | 0.03s, 56 MB |
| Beancount 3 (cached) | 0.45s, 87 MB |
| Beancount 3 | 1.1s, 72 MB |

Check (validate, no report):

| tool | 10K txns |
|---|---:|
| rustledger (cached) | 0.02s, 33 MB |
| rustledger | 0.03s, 56 MB |
| Beancount 3 (cached) | 0.22s, 80 MB |
| Beancount 3 | 0.93s, 64 MB |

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
