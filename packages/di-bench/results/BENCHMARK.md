# DI Benchmark Report

## Summary

- **@brushy/di** is #1 among DI runtimes in **8/8** scenarios (100%).
- Scenarios where @brushy/di is >5% behind #2: none.
- Baseline (`new` direct) is reported separately as theoretical lower bound, not ranked against DI libraries.

## Environment

- **Date:** 2026-12-07T18:46:51.420Z
- **Node:** v22.23.5
- **Platform:** linux (x64)
- **CPUs:** 4 × Intel(R) Xeon(R) 6975P-C
- **Config:** time=3000ms, runs=5

## Executive Summary (throughput p50)

| Scenario | di-core | tsyringe | inversify | awilix | baseline (new) |
|----------|----------|----------|----------|----------|----------|
| singleton_cold | 5.21M/s | 3.07M/s | 173.28K/s | 326.48K/s | 10.31M/s |
| singleton_warm | 9.52M/s | 6.02M/s | 7.09M/s | 7.41M/s | 12.50M/s |
| transient | 6.94M/s | 4.50M/s | 6.10M/s | 6.06M/s | 10.42M/s |
| deep_graph | 12.82M/s | 7.87M/s | 8.93M/s | 8.77M/s | 14.08M/s |
| wide_graph | 12.66M/s | 7.81M/s | 8.13M/s | 8.40M/s | 14.71M/s |
| factory_deps | 8.93M/s | 5.85M/s | 6.49M/s | 6.99M/s | 7.69M/s |
| register_batch | 714.80K/s | 424.45K/s | 18.90K/s | 9.49K/s | 303.03K/s |
| request_scope | 4.46M/s | N/A | N/A | 696.38K/s | N/A |

## DI Framework Ranking by Scenario

### singleton_cold

1. **@brushy/di-core** 🥇 - 5.21M/s (p99 0.0003ms) (+69.8% vs #2)
2. **tsyringe** - 3.07M/s (p99 0.0006ms)
3. **awilix** - 326.48K/s (p99 0.0067ms)
4. **inversify** - 173.28K/s (p99 0.0169ms)

### singleton_warm

1. **@brushy/di-core** 🥇 - 9.52M/s (p99 0.0002ms) (+28.6% vs #2)
2. **awilix** - 7.41M/s (p99 0.0002ms)
3. **inversify** - 7.09M/s (p99 0.0002ms)
4. **tsyringe** - 6.02M/s (p99 0.0003ms)

### transient

1. **@brushy/di-core** 🥇 - 6.94M/s (p99 0.0002ms) (+13.9% vs #2)
2. **inversify** - 6.10M/s (p99 0.0003ms)
3. **awilix** - 6.06M/s (p99 0.0003ms)
4. **tsyringe** - 4.50M/s (p99 0.0004ms)

### deep_graph

1. **@brushy/di-core** 🥇 - 12.82M/s (p99 0.0001ms) (+43.6% vs #2)
2. **inversify** - 8.93M/s (p99 0.0002ms)
3. **awilix** - 8.77M/s (p99 0.0002ms)
4. **tsyringe** - 7.87M/s (p99 0.0002ms)

### wide_graph

1. **@brushy/di-core** 🥇 - 12.66M/s (p99 0.0002ms) (+50.6% vs #2)
2. **awilix** - 8.40M/s (p99 0.0002ms)
3. **inversify** - 8.13M/s (p99 0.0002ms)
4. **tsyringe** - 7.81M/s (p99 0.0002ms)

### factory_deps

1. **@brushy/di-core** 🥇 - 8.93M/s (p99 0.0002ms) (+27.7% vs #2)
2. **awilix** - 6.99M/s (p99 0.0003ms)
3. **inversify** - 6.49M/s (p99 0.0002ms)
4. **tsyringe** - 5.85M/s (p99 0.0003ms)

### register_batch

1. **@brushy/di-core** 🥇 - 714.80K/s (p99 0.0022ms) (+68.4% vs #2)
2. **tsyringe** - 424.45K/s (p99 0.0035ms)
3. **inversify** - 18.90K/s (p99 2.9583ms)
4. **awilix** - 9.49K/s (p99 2.9568ms)

### request_scope

1. **@brushy/di-core** 🥇 - 4.46M/s (p99 0.0003ms) (+541.1% vs #2)
2. **awilix** - 696.38K/s (p99 0.0036ms)

## Overhead vs Baseline

| Scenario | brushy vs baseline | tsyringe vs baseline | inversify vs baseline | awilix |
|----------|----------------|----------------|----------------|----------------|
| singleton_cold | +97.9% | +236.1% | +5849.5% | +3057.7% |
| singleton_warm | +31.3% | +107.5% | +76.3% | +68.8% |
| transient | +50.0% | +131.2% | +70.8% | +71.9% |
| deep_graph | +9.9% | +78.9% | +57.7% | +60.6% |
| wide_graph | +16.2% | +88.2% | +80.9% | +75.0% |
| factory_deps | -13.8% | +31.5% | +18.5% | +10.0% |
| register_batch | -57.6% | -28.6% | +1503.5% | +3092.6% |
| request_scope | N/A | N/A | N/A | N/A |

## Brushy vs competitors

| Scenario | tsyringe vs brushy | inversify vs brushy | awilix vs brushy |
|----------|-------------------|---------------------|------------------|
| singleton_cold | -41.1% | -96.7% | -93.7% |
| singleton_warm | -36.7% | -25.5% | -22.2% |
| transient | -35.1% | -12.2% | -12.7% |
| deep_graph | -38.6% | -30.4% | -31.6% |
| wide_graph | -38.3% | -35.8% | -33.6% |
| factory_deps | -34.5% | -27.3% | -21.7% |
| register_batch | -40.6% | -97.4% | -98.7% |
| request_scope | N/A | N/A | -84.4% |

## Detailed Metrics

### singleton_cold

| Lib | hz mean | hz p50 | p50 ms | p99 ms | rme | cv% | samples |
|-----|---------|--------|--------|--------|-----|-----|---------|
| @brushy/di-core | 5.05M/s | 5.21M/s | 0.0002 | 0.0003 | ±4.40% | 27.0 | 7031935 |
| tsyringe | 2.97M/s | 3.07M/s | 0.0003 | 0.0006 | ±4.81% | 12.9 | 4119739 |
| inversify | 171.42K/s | 173.28K/s | 0.0058 | 0.0169 | ±51.62% | 6.0 | 140997 |
| awilix | 316.71K/s | 326.48K/s | 0.0031 | 0.0067 | ±32.37% | 11.6 | 420555 |
| baseline (new) | 10.01M/s | 10.31M/s | 0.0001 | 0.0002 | ±2.88% | 24.0 | 17879456 |

### singleton_warm

| Lib | hz mean | hz p50 | p50 ms | p99 ms | rme | cv% | samples |
|-----|---------|--------|--------|--------|-----|-----|---------|
| @brushy/di-core | 9.32M/s | 9.52M/s | 0.0001 | 0.0002 | ±1.67% | 19.6 | 26674433 |
| tsyringe | 5.86M/s | 6.02M/s | 0.0002 | 0.0003 | ±2.30% | 15.8 | 13930407 |
| inversify | 6.96M/s | 7.09M/s | 0.0001 | 0.0002 | ±2.55% | 15.0 | 13976052 |
| awilix | 7.19M/s | 7.41M/s | 0.0001 | 0.0002 | ±3.03% | 21.9 | 15388695 |
| baseline (new) | 12.46M/s | 12.50M/s | 0.0001 | 0.0001 | ±0.08% | 3.2 | 36011842 |

### transient

| Lib | hz mean | hz p50 | p50 ms | p99 ms | rme | cv% | samples |
|-----|---------|--------|--------|--------|-----|-----|---------|
| @brushy/di-core | 6.83M/s | 6.94M/s | 0.0001 | 0.0002 | ±3.75% | 26.3 | 13397025 |
| tsyringe | 4.35M/s | 4.50M/s | 0.0002 | 0.0004 | ±4.16% | 17.6 | 7194561 |
| inversify | 5.96M/s | 6.10M/s | 0.0002 | 0.0003 | ±2.28% | 28.5 | 14009005 |
| awilix | 5.89M/s | 6.06M/s | 0.0002 | 0.0003 | ±3.56% | 30.2 | 13492821 |
| baseline (new) | 10.07M/s | 10.42M/s | 0.0001 | 0.0002 | ±3.58% | 20.2 | 16276750 |

### deep_graph

| Lib | hz mean | hz p50 | p50 ms | p99 ms | rme | cv% | samples |
|-----|---------|--------|--------|--------|-----|-----|---------|
| @brushy/di-core | 12.66M/s | 12.82M/s | 0.0001 | 0.0001 | ±0.08% | 2.6 | 36603472 |
| tsyringe | 7.73M/s | 7.87M/s | 0.0001 | 0.0002 | ±1.57% | 3.4 | 19172709 |
| inversify | 8.83M/s | 8.93M/s | 0.0001 | 0.0002 | ±1.89% | 4.2 | 18905746 |
| awilix | 8.62M/s | 8.77M/s | 0.0001 | 0.0002 | ±2.63% | 1.1 | 19184976 |
| baseline (new) | 13.64M/s | 14.08M/s | 0.0001 | 0.0001 | ±3.03% | 3.4 | 24724914 |

### wide_graph

| Lib | hz mean | hz p50 | p50 ms | p99 ms | rme | cv% | samples |
|-----|---------|--------|--------|--------|-----|-----|---------|
| @brushy/di-core | 12.38M/s | 12.66M/s | 0.0001 | 0.0002 | ±0.08% | 0.9 | 35651140 |
| tsyringe | 7.66M/s | 7.81M/s | 0.0001 | 0.0002 | ±1.99% | 1.4 | 18482291 |
| inversify | 8.05M/s | 8.13M/s | 0.0001 | 0.0002 | ±3.52% | 3.4 | 18301776 |
| awilix | 8.20M/s | 8.40M/s | 0.0001 | 0.0002 | ±2.36% | 5.2 | 18280354 |
| baseline (new) | 14.62M/s | 14.71M/s | 0.0001 | 0.0001 | ±0.13% | 5.4 | 42292259 |

### factory_deps

| Lib | hz mean | hz p50 | p50 ms | p99 ms | rme | cv% | samples |
|-----|---------|--------|--------|--------|-----|-----|---------|
| @brushy/di-core | 8.81M/s | 8.93M/s | 0.0001 | 0.0002 | ±0.10% | 1.6 | 25491137 |
| tsyringe | 5.74M/s | 5.85M/s | 0.0002 | 0.0003 | ±1.85% | 0.8 | 12702338 |
| inversify | 6.43M/s | 6.49M/s | 0.0002 | 0.0002 | ±0.08% | 4.4 | 18620978 |
| awilix | 6.77M/s | 6.99M/s | 0.0001 | 0.0003 | ±2.60% | 2.9 | 13460748 |
| baseline (new) | 7.46M/s | 7.69M/s | 0.0001 | 0.0002 | ±0.14% | 0.9 | 21469131 |

### register_batch

| Lib | hz mean | hz p50 | p50 ms | p99 ms | rme | cv% | samples |
|-----|---------|--------|--------|--------|-----|-----|---------|
| @brushy/di-core | 699.40K/s | 714.80K/s | 0.0014 | 0.0022 | ±3.70% | 3.1 | 988540 |
| tsyringe | 417.23K/s | 424.45K/s | 0.0024 | 0.0035 | ±2.63% | 4.4 | 850743 |
| inversify | 17.29K/s | 18.90K/s | 0.0529 | 2.9583 | ±91.68% | 0.9 | 13475 |
| awilix | 9.08K/s | 9.49K/s | 0.1054 | 2.9568 | ±22.87% | 0.6 | 16217 |
| baseline (new) | 300.81K/s | 303.03K/s | 0.0033 | 0.0041 | ±0.24% | 3.1 | 891196 |

### request_scope

| Lib | hz mean | hz p50 | p50 ms | p99 ms | rme | cv% | samples |
|-----|---------|--------|--------|--------|-----|-----|---------|
| @brushy/di-core | 4.37M/s | 4.46M/s | 0.0002 | 0.0003 | ±1.16% | 1.1 | 10383000 |
| awilix | 666.89K/s | 696.38K/s | 0.0014 | 0.0036 | ±12.50% | 1.9 | 1219186 |

## Notes

- `request_scope`: tsyringe and inversify have no native request scope (N/A).
- Baseline measures direct `new` / property access without a container.
- DI ranking excludes baseline; ties declared within configured margin.
- Results are indicative; run on an idle machine for stable numbers.
