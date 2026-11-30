# DI Benchmark Report

## Summary

- **@brushy/di** is #1 among DI runtimes in **8/8** scenarios (100%).
- Scenarios where @brushy/di is >5% behind #2: none.
- Baseline (`new` direct) is reported separately as theoretical lower bound, not ranked against DI libraries.

## Environment

- **Date:** 2026-11-30T18:42:33.140Z
- **Node:** v22.23.5
- **Platform:** linux (x64)
- **CPUs:** 4 × AMD EPYC 9V74 80-Core Processor
- **Config:** time=3000ms, runs=5

## Executive Summary (throughput p50)

| Scenario | di-core | tsyringe | inversify | awilix | baseline (new) |
|----------|----------|----------|----------|----------|----------|
| singleton_cold | 4.33M/s | 2.43M/s | 140.23K/s | 262.05K/s | 9.01M/s |
| singleton_warm | 7.69M/s | 4.76M/s | 5.85M/s | 5.88M/s | 12.50M/s |
| transient | 5.88M/s | 3.57M/s | 4.76M/s | 4.76M/s | 8.33M/s |
| deep_graph | 12.50M/s | 6.25M/s | 7.69M/s | 8.33M/s | 12.50M/s |
| wide_graph | 11.11M/s | 6.25M/s | 7.69M/s | 7.69M/s | 11.11M/s |
| factory_deps | 7.69M/s | 4.55M/s | 5.26M/s | 5.85M/s | 6.67M/s |
| register_batch | 514.67K/s | 315.96K/s | 12.70K/s | 7.35K/s | 265.53K/s |
| request_scope | 3.69M/s | N/A | N/A | 496.77K/s | N/A |

## DI Framework Ranking by Scenario

### singleton_cold

1. **@brushy/di-core** 🥇 - 4.33M/s (p99 0.0004ms) (+77.9% vs #2)
2. **tsyringe** - 2.43M/s (p99 0.0008ms)
3. **awilix** - 262.05K/s (p99 0.0072ms)
4. **inversify** - 140.23K/s (p99 0.0232ms)

### singleton_warm

1. **@brushy/di-core** 🥇 - 7.69M/s (p99 0.0002ms) (+30.8% vs #2)
2. **awilix** - 5.88M/s (p99 0.0003ms)
3. **inversify** - 5.85M/s (p99 0.0003ms)
4. **tsyringe** - 4.76M/s (p99 0.0003ms)

### transient

1. **@brushy/di-core** 🥇 - 5.88M/s (p99 0.0003ms) (+23.5% vs #2)
2. **awilix** - 4.76M/s (p99 0.0003ms)
3. **inversify** - 4.76M/s (p99 0.0003ms)
4. **tsyringe** - 3.57M/s (p99 0.0004ms)

### deep_graph

1. **@brushy/di-core** 🥇 - 12.50M/s (p99 0.0001ms) (+50.0% vs #2)
2. **awilix** - 8.33M/s (p99 0.0002ms)
3. **inversify** - 7.69M/s (p99 0.0002ms)
4. **tsyringe** - 6.25M/s (p99 0.0003ms)

### wide_graph

1. **@brushy/di-core** 🥇 - 11.11M/s (p99 0.0001ms) (+44.4% vs #2)
2. **awilix** - 7.69M/s (p99 0.0002ms)
3. **inversify** - 7.69M/s (p99 0.0002ms)
4. **tsyringe** - 6.25M/s (p99 0.0003ms)

### factory_deps

1. **@brushy/di-core** 🥇 - 7.69M/s (p99 0.0002ms) (+31.5% vs #2)
2. **awilix** - 5.85M/s (p99 0.0003ms)
3. **inversify** - 5.26M/s (p99 0.0003ms)
4. **tsyringe** - 4.55M/s (p99 0.0004ms)

### register_batch

1. **@brushy/di-core** 🥇 - 514.67K/s (p99 0.0031ms) (+62.9% vs #2)
2. **tsyringe** - 315.96K/s (p99 0.0048ms)
3. **inversify** - 12.70K/s (p99 3.0656ms)
4. **awilix** - 7.35K/s (p99 7.8637ms)

### request_scope

1. **@brushy/di-core** 🥇 - 3.69M/s (p99 0.0005ms) (+642.8% vs #2)
2. **awilix** - 496.77K/s (p99 0.0054ms)

## Overhead vs Baseline

| Scenario | brushy vs baseline | tsyringe vs baseline | inversify vs baseline | awilix |
|----------|----------------|----------------|----------------|----------------|
| singleton_cold | +108.1% | +270.3% | +6324.3% | +3337.8% |
| singleton_warm | +62.5% | +162.5% | +113.7% | +112.5% |
| transient | +41.7% | +133.3% | +75.0% | +75.0% |
| deep_graph | +0.0% | +100.0% | +62.5% | +50.0% |
| wide_graph | +0.0% | +77.8% | +44.4% | +44.4% |
| factory_deps | -13.3% | +46.7% | +26.7% | +14.0% |
| register_batch | -48.4% | -16.0% | +1991.0% | +3514.5% |
| request_scope | N/A | N/A | N/A | N/A |

## Brushy vs competitors

| Scenario | tsyringe vs brushy | inversify vs brushy | awilix vs brushy |
|----------|-------------------|---------------------|------------------|
| singleton_cold | -43.8% | -96.8% | -93.9% |
| singleton_warm | -38.1% | -24.0% | -23.5% |
| transient | -39.3% | -19.0% | -19.0% |
| deep_graph | -50.0% | -38.5% | -33.3% |
| wide_graph | -43.7% | -30.8% | -30.8% |
| factory_deps | -40.9% | -31.6% | -24.0% |
| register_batch | -38.6% | -97.5% | -98.6% |
| request_scope | N/A | N/A | -86.5% |

## Detailed Metrics

### singleton_cold

| Lib | hz mean | hz p50 | p50 ms | p99 ms | rme | cv% | samples |
|-----|---------|--------|--------|--------|-----|-----|---------|
| @brushy/di-core | 4.20M/s | 4.33M/s | 0.0002 | 0.0004 | ±4.73% | 25.7 | 6028459 |
| tsyringe | 2.33M/s | 2.43M/s | 0.0004 | 0.0008 | ±4.71% | 10.9 | 3501611 |
| inversify | 136.75K/s | 140.23K/s | 0.0071 | 0.0232 | ±10.28% | 5.4 | 83897 |
| awilix | 255.71K/s | 262.05K/s | 0.0038 | 0.0072 | ±34.34% | 12.6 | 320924 |
| baseline (new) | 8.71M/s | 9.01M/s | 0.0001 | 0.0002 | ±4.60% | 25.8 | 12631643 |

### singleton_warm

| Lib | hz mean | hz p50 | p50 ms | p99 ms | rme | cv% | samples |
|-----|---------|--------|--------|--------|-----|-----|---------|
| @brushy/di-core | 7.81M/s | 7.69M/s | 0.0001 | 0.0002 | ±0.04% | 18.3 | 23007536 |
| tsyringe | 4.73M/s | 4.76M/s | 0.0002 | 0.0003 | ±2.53% | 16.6 | 11793211 |
| inversify | 5.73M/s | 5.85M/s | 0.0002 | 0.0003 | ±4.16% | 25.6 | 9951762 |
| awilix | 5.89M/s | 5.88M/s | 0.0002 | 0.0003 | ±3.42% | 21.3 | 12594270 |
| baseline (new) | 12.11M/s | 12.50M/s | 0.0001 | 0.0001 | ±0.04% | 6.4 | 35636870 |

### transient

| Lib | hz mean | hz p50 | p50 ms | p99 ms | rme | cv% | samples |
|-----|---------|--------|--------|--------|-----|-----|---------|
| @brushy/di-core | 5.91M/s | 5.88M/s | 0.0002 | 0.0003 | ±4.32% | 21.4 | 9949958 |
| tsyringe | 3.57M/s | 3.57M/s | 0.0003 | 0.0004 | ±4.47% | 21.6 | 6166585 |
| inversify | 4.76M/s | 4.76M/s | 0.0002 | 0.0003 | ±3.33% | 29.9 | 10508419 |
| awilix | 4.77M/s | 4.76M/s | 0.0002 | 0.0003 | ±2.37% | 25.2 | 11347191 |
| baseline (new) | 8.46M/s | 8.33M/s | 0.0001 | 0.0002 | ±4.45% | 19.5 | 12670613 |

### deep_graph

| Lib | hz mean | hz p50 | p50 ms | p99 ms | rme | cv% | samples |
|-----|---------|--------|--------|--------|-----|-----|---------|
| @brushy/di-core | 12.01M/s | 12.50M/s | 0.0001 | 0.0001 | ±0.32% | 0.0 | 35228149 |
| tsyringe | 6.07M/s | 6.25M/s | 0.0002 | 0.0003 | ±4.54% | 2.9 | 13742312 |
| inversify | 7.61M/s | 7.69M/s | 0.0001 | 0.0002 | ±4.32% | 8.6 | 12280308 |
| awilix | 8.06M/s | 8.33M/s | 0.0001 | 0.0002 | ±3.33% | 4.3 | 17260005 |
| baseline (new) | 12.44M/s | 12.50M/s | 0.0001 | 0.0002 | ±1.94% | 0.6 | 27245683 |

### wide_graph

| Lib | hz mean | hz p50 | p50 ms | p99 ms | rme | cv% | samples |
|-----|---------|--------|--------|--------|-----|-----|---------|
| @brushy/di-core | 11.71M/s | 11.11M/s | 0.0001 | 0.0001 | ±0.05% | 4.9 | 34438511 |
| tsyringe | 6.33M/s | 6.25M/s | 0.0002 | 0.0003 | ±2.87% | 3.7 | 14452391 |
| inversify | 7.60M/s | 7.69M/s | 0.0001 | 0.0002 | ±4.21% | 6.5 | 12644704 |
| awilix | 7.63M/s | 7.69M/s | 0.0001 | 0.0002 | ±4.05% | 7.7 | 14637650 |
| baseline (new) | 10.87M/s | 11.11M/s | 0.0001 | 0.0002 | ±5.00% | 0.0 | 12024345 |

### factory_deps

| Lib | hz mean | hz p50 | p50 ms | p99 ms | rme | cv% | samples |
|-----|---------|--------|--------|--------|-----|-----|---------|
| @brushy/di-core | 7.49M/s | 7.69M/s | 0.0001 | 0.0002 | ±0.04% | 0.4 | 22033008 |
| tsyringe | 4.47M/s | 4.55M/s | 0.0002 | 0.0004 | ±4.59% | 2.3 | 7534905 |
| inversify | 5.23M/s | 5.26M/s | 0.0002 | 0.0003 | ±0.04% | 2.8 | 15375131 |
| awilix | 5.65M/s | 5.85M/s | 0.0002 | 0.0003 | ±4.73% | 4.0 | 9150739 |
| baseline (new) | 6.53M/s | 6.67M/s | 0.0001 | 0.0002 | ±0.41% | 0.0 | 19083194 |

### register_batch

| Lib | hz mean | hz p50 | p50 ms | p99 ms | rme | cv% | samples |
|-----|---------|--------|--------|--------|-----|-----|---------|
| @brushy/di-core | 509.21K/s | 514.67K/s | 0.0019 | 0.0031 | ±4.11% | 2.0 | 784500 |
| tsyringe | 308.41K/s | 315.96K/s | 0.0032 | 0.0048 | ±5.23% | 2.2 | 401829 |
| inversify | 11.84K/s | 12.70K/s | 0.0787 | 3.0656 | ±16.55% | 6.0 | 19885 |
| awilix | 7.09K/s | 7.35K/s | 0.1361 | 7.8637 | ±7.10% | 0.6 | 10587 |
| baseline (new) | 262.54K/s | 265.53K/s | 0.0038 | 0.0048 | ±0.56% | 3.3 | 775534 |

### request_scope

| Lib | hz mean | hz p50 | p50 ms | p99 ms | rme | cv% | samples |
|-----|---------|--------|--------|--------|-----|-----|---------|
| @brushy/di-core | 3.56M/s | 3.69M/s | 0.0003 | 0.0005 | ±5.20% | 1.4 | 4833113 |
| awilix | 463.35K/s | 496.77K/s | 0.0020 | 0.0054 | ±7.45% | 1.8 | 679715 |

## Notes

- `request_scope`: tsyringe and inversify have no native request scope (N/A).
- Baseline measures direct `new` / property access without a container.
- DI ranking excludes baseline; ties declared within configured margin.
- Results are indicative; run on an idle machine for stable numbers.
