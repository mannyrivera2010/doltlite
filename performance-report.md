# DoltLite Performance Report

> Nightly result: **PASS**
>
> Generated: 2026-12-04 19:48 UTC
>
> Commit: [`c741ef549a0c986248e405c3eee0625ff3b55613`](https://github.com/dolthub/doltlite/commit/c741ef549a0c986248e405c3eee0625ff3b55613)
>
> Runner: ubuntu26 20261129.15.1
>
> [GitHub Actions run](https://github.com/mannyrivera2010/doltlite/actions/runs/47395866396)

This report compares optimized DoltLite against stock SQLite on the same GitHub-hosted runner. Baseline and candidate execution order alternates on each repetition. Reported timings are medians; MAD is the median absolute deviation and describes run-to-run noise.

## SQL workload summary

| Key shape | Workloads | Samples/workload | Wall time | SQLite median total | DoltLite median total | Ratio | Median paired-ratio MAD | Result |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| int | 69 | 55 | 1h 12m 19s | 8.70s | 11.47s | 1.319× | 1.55% | **PASS** |
| textpk | 69 | 55 | 1h 29m 19s | 10.63s | 15.44s | 1.452× | 2.76% | **PASS** |
| blobpk | 69 | 55 | 1h 17m 52s | 8.62s | 10.32s | 1.197× | 1.33% | **PASS** |
| compositepk | 69 | 55 | 54m 49s | 6.82s | 8.01s | 1.173× | 1.09% | **PASS** |

The absolute ceiling is 2.5× per ordinary workload and 2.0× for a section average. Durable autocommit writes use 10.0× and 5.0× ceilings respectively.

<details>
<summary>int workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 23.26ms | 29.45ms | 1.266× | 1.69% | PASS |
| mem_reads | `oltp_range_select` | 9.94ms | 12.40ms | 1.247× | 1.52% | PASS |
| mem_reads | `oltp_sum_range` | 9.13ms | 12.11ms | 1.326× | 1.17% | PASS |
| mem_reads | `oltp_order_range` | 2.58ms | 3.01ms | 1.166× | 0.74% | PASS |
| mem_reads | `oltp_distinct_range` | 3.52ms | 4.13ms | 1.170× | 0.85% | PASS |
| mem_reads | `oltp_index_scan` | 3.71ms | 5.15ms | 1.389× | 1.66% | PASS |
| mem_reads | `select_random_points` | 9.49ms | 11.12ms | 1.171× | 2.48% | PASS |
| mem_reads | `select_random_ranges` | 2.73ms | 3.91ms | 1.432× | 1.76% | PASS |
| mem_reads | `covering_index_scan` | 4.13ms | 4.13ms | 0.999× | 1.09% | PASS |
| mem_reads | `groupby_scan` | 30.98ms | 34.67ms | 1.119× | 2.53% | PASS |
| mem_reads | `index_join` | 5.83ms | 7.83ms | 1.344× | 1.15% | PASS |
| mem_reads | `index_join_scan` | 3.03ms | 4.48ms | 1.479× | 1.75% | PASS |
| mem_reads | `types_table_scan` | 1.03s | 1.31s | 1.278× | 0.34% | PASS |
| mem_reads | `table_scan` | 1.14s | 1.43s | 1.262× | 0.50% | PASS |
| mem_reads | `oltp_read_only` | 103.22ms | 124.42ms | 1.205× | 0.84% | PASS |
| mem_writes | `oltp_bulk_insert` | 179.52ms | 252.74ms | 1.408× | 1.27% | PASS |
| mem_writes | `oltp_insert` | 15.16ms | 27.92ms | 1.842× | 0.90% | PASS |
| mem_writes | `oltp_update_index` | 48.31ms | 104.54ms | 2.164× | 0.94% | PASS |
| mem_writes | `oltp_update_non_index` | 33.06ms | 61.14ms | 1.849× | 0.84% | PASS |
| mem_writes | `oltp_delete_insert` | 42.59ms | 80.01ms | 1.879× | 1.40% | PASS |
| mem_writes | `oltp_write_only` | 21.02ms | 46.47ms | 2.211× | 1.11% | PASS |
| mem_writes | `types_delete_insert` | 24.29ms | 42.13ms | 1.734× | 3.30% | PASS |
| mem_writes | `oltp_read_write` | 65.59ms | 111.44ms | 1.699× | 0.86% | PASS |
| file_reads | `oltp_point_select` | 91.37ms | 53.00ms | 0.580× | 1.06% | PASS |
| file_reads | `oltp_range_select` | 16.91ms | 14.84ms | 0.877× | 1.96% | PASS |
| file_reads | `oltp_sum_range` | 16.44ms | 14.71ms | 0.895× | 2.58% | PASS |
| file_reads | `oltp_order_range` | 3.38ms | 3.31ms | 0.980× | 1.60% | PASS |
| file_reads | `oltp_distinct_range` | 4.39ms | 4.41ms | 1.004× | 2.61% | PASS |
| file_reads | `oltp_index_scan` | 10.66ms | 7.75ms | 0.727× | 1.33% | PASS |
| file_reads | `select_random_points` | 16.95ms | 13.71ms | 0.809× | 4.86% | PASS |
| file_reads | `select_random_ranges` | 9.64ms | 6.33ms | 0.657× | 1.67% | PASS |
| file_reads | `covering_index_scan` | 11.08ms | 6.62ms | 0.597× | 0.90% | PASS |
| file_reads | `groupby_scan` | 31.90ms | 35.21ms | 1.104× | 2.86% | PASS |
| file_reads | `index_join` | 9.83ms | 9.43ms | 0.959× | 1.79% | PASS |
| file_reads | `index_join_scan` | 4.15ms | 5.03ms | 1.212× | 2.57% | PASS |
| file_reads | `types_table_scan` | 1.03s | 1.35s | 1.307× | 0.47% | PASS |
| file_reads | `table_scan` | 1.14s | 1.43s | 1.257× | 0.39% | PASS |
| file_reads | `oltp_read_only` | 203.18ms | 159.77ms | 0.786× | 0.94% | PASS |
| file_writes | `oltp_bulk_insert` | 191.83ms | 272.37ms | 1.420× | 1.09% | PASS |
| file_writes | `oltp_insert` | 21.46ms | 34.46ms | 1.606× | 0.89% | PASS |
| file_writes | `oltp_update_index` | 75.03ms | 131.02ms | 1.746× | 2.36% | PASS |
| file_writes | `oltp_update_non_index` | 55.85ms | 84.44ms | 1.512× | 2.34% | PASS |
| file_writes | `oltp_delete_insert` | 65.61ms | 104.33ms | 1.590× | 1.40% | PASS |
| file_writes | `oltp_write_only` | 43.00ms | 64.12ms | 1.491× | 1.82% | PASS |
| file_writes | `types_delete_insert` | 38.55ms | 51.81ms | 1.344× | 1.36% | PASS |
| file_writes | `oltp_read_write` | 89.73ms | 129.11ms | 1.439× | 1.36% | PASS |
| ac_reads | `oltp_point_select` | 45.53ms | 53.01ms | 1.164× | 0.72% | PASS |
| ac_reads | `oltp_range_select` | 12.57ms | 14.94ms | 1.188× | 1.44% | PASS |
| ac_reads | `oltp_sum_range` | 11.79ms | 14.73ms | 1.250× | 0.85% | PASS |
| ac_reads | `oltp_order_range` | 2.94ms | 3.29ms | 1.122× | 1.55% | PASS |
| ac_reads | `oltp_distinct_range` | 3.90ms | 4.40ms | 1.127× | 1.51% | PASS |
| ac_reads | `oltp_index_scan` | 6.17ms | 7.80ms | 1.265× | 1.32% | PASS |
| ac_reads | `select_random_points` | 12.43ms | 13.78ms | 1.109× | 1.74% | PASS |
| ac_reads | `select_random_ranges` | 5.15ms | 6.35ms | 1.234× | 1.90% | PASS |
| ac_reads | `covering_index_scan` | 6.47ms | 6.59ms | 1.019× | 1.15% | PASS |
| ac_reads | `groupby_scan` | 31.41ms | 36.51ms | 1.163× | 2.24% | PASS |
| ac_reads | `index_join` | 7.40ms | 9.52ms | 1.287× | 1.70% | PASS |
| ac_reads | `index_join_scan` | 3.95ms | 5.09ms | 1.289× | 2.63% | PASS |
| ac_reads | `types_table_scan` | 1.04s | 1.34s | 1.296× | 0.81% | PASS |
| ac_reads | `table_scan` | 1.19s | 1.45s | 1.215× | 4.07% | PASS |
| ac_reads | `oltp_read_only` | 157.04ms | 171.16ms | 1.090× | 1.77% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 20.00ms | 63.38ms | 3.168× | 4.71% | PASS |
| ac_writes | `oltp_insert_ac` | 22.09ms | 77.00ms | 3.486× | 3.04% | PASS |
| ac_writes | `oltp_update_index_ac` | 24.59ms | 91.56ms | 3.724× | 5.95% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 21.77ms | 69.99ms | 3.215× | 7.20% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 22.39ms | 82.21ms | 3.672× | 5.91% | PASS |
| ac_writes | `oltp_write_only_ac` | 22.24ms | 81.17ms | 3.650× | 4.86% | PASS |
| ac_writes | `types_delete_insert_ac` | 20.06ms | 70.01ms | 3.491× | 7.63% | PASS |
| ac_writes | `oltp_read_write_ac` | 26.61ms | 86.85ms | 3.264× | 4.11% | PASS |

</details>

<details>
<summary>textpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 23.89ms | 25.98ms | 1.088× | 1.95% | PASS |
| mem_reads | `oltp_range_select` | 11.60ms | 10.13ms | 0.873× | 3.20% | PASS |
| mem_reads | `oltp_sum_range` | 11.34ms | 10.46ms | 0.922× | 2.75% | PASS |
| mem_reads | `oltp_order_range` | 2.43ms | 2.25ms | 0.923× | 2.30% | PASS |
| mem_reads | `oltp_distinct_range` | 2.93ms | 2.73ms | 0.931× | 1.59% | PASS |
| mem_reads | `oltp_index_scan` | 3.60ms | 4.74ms | 1.314× | 3.63% | PASS |
| mem_reads | `select_random_points` | 15.37ms | 16.09ms | 1.047× | 3.01% | PASS |
| mem_reads | `select_random_ranges` | 3.30ms | 3.84ms | 1.162× | 2.54% | PASS |
| mem_reads | `covering_index_scan` | 3.78ms | 3.56ms | 0.943× | 5.99% | PASS |
| mem_reads | `groupby_scan` | 23.28ms | 22.26ms | 0.956× | 0.95% | PASS |
| mem_reads | `index_join` | 5.55ms | 7.69ms | 1.384× | 3.66% | PASS |
| mem_reads | `index_join_scan` | 3.56ms | 4.46ms | 1.253× | 11.16% | PASS |
| mem_reads | `types_table_scan` | 722.34ms | 769.42ms | 1.065× | 0.65% | PASS |
| mem_reads | `table_scan` | 878.30ms | 877.38ms | 0.999× | 4.59% | PASS |
| mem_reads | `oltp_read_only` | 88.56ms | 83.13ms | 0.939× | 3.60% | PASS |
| mem_writes | `oltp_bulk_insert` | 134.74ms | 205.62ms | 1.526× | 1.49% | PASS |
| mem_writes | `oltp_insert` | 13.05ms | 25.79ms | 1.976× | 2.29% | PASS |
| mem_writes | `oltp_update_index` | 44.03ms | 91.13ms | 2.070× | 2.01% | PASS |
| mem_writes | `oltp_update_non_index` | 31.83ms | 59.29ms | 1.862× | 1.43% | PASS |
| mem_writes | `oltp_delete_insert` | 32.20ms | 69.93ms | 2.172× | 1.31% | PASS |
| mem_writes | `oltp_write_only` | 19.41ms | 46.17ms | 2.379× | 1.62% | PASS |
| mem_writes | `types_delete_insert` | 21.73ms | 39.04ms | 1.796× | 2.59% | PASS |
| mem_writes | `oltp_read_write` | 51.72ms | 85.05ms | 1.644× | 1.66% | PASS |
| file_reads | `oltp_point_select` | 70.22ms | 39.19ms | 0.558× | 1.75% | PASS |
| file_reads | `oltp_range_select` | 15.17ms | 10.26ms | 0.676× | 2.20% | PASS |
| file_reads | `oltp_sum_range` | 14.89ms | 10.48ms | 0.704× | 2.08% | PASS |
| file_reads | `oltp_order_range` | 2.93ms | 2.33ms | 0.794× | 1.61% | PASS |
| file_reads | `oltp_distinct_range` | 3.46ms | 2.81ms | 0.812× | 1.70% | PASS |
| file_reads | `oltp_index_scan` | 9.32ms | 6.34ms | 0.680× | 2.04% | PASS |
| file_reads | `select_random_points` | 19.81ms | 16.17ms | 0.816× | 2.99% | PASS |
| file_reads | `select_random_ranges` | 8.86ms | 5.58ms | 0.630× | 1.46% | PASS |
| file_reads | `covering_index_scan` | 9.98ms | 5.35ms | 0.536× | 1.52% | PASS |
| file_reads | `groupby_scan` | 22.42ms | 21.61ms | 0.964× | 1.83% | PASS |
| file_reads | `index_join` | 8.33ms | 7.53ms | 0.904× | 3.45% | PASS |
| file_reads | `index_join_scan` | 4.42ms | 4.62ms | 1.045× | 3.65% | PASS |
| file_reads | `types_table_scan` | 709.62ms | 744.57ms | 1.049× | 2.22% | PASS |
| file_reads | `table_scan` | 828.69ms | 842.50ms | 1.017× | 2.73% | PASS |
| file_reads | `oltp_read_only` | 149.26ms | 97.51ms | 0.653× | 4.45% | PASS |
| file_writes | `oltp_bulk_insert` | 210.99ms | 298.46ms | 1.415× | 14.42% | PASS |
| file_writes | `oltp_insert` | 81.26ms | 57.65ms | 0.709× | 8.97% | PASS |
| file_writes | `oltp_update_index` | 204.74ms | 199.94ms | 0.977× | 5.84% | PASS |
| file_writes | `oltp_update_non_index` | 155.89ms | 136.19ms | 0.874× | 11.68% | PASS |
| file_writes | `oltp_delete_insert` | 167.43ms | 156.96ms | 0.937× | 4.84% | PASS |
| file_writes | `oltp_write_only` | 134.58ms | 108.88ms | 0.809× | 10.70% | PASS |
| file_writes | `types_delete_insert` | 101.98ms | 89.58ms | 0.878× | 12.99% | PASS |
| file_writes | `oltp_read_write` | 169.30ms | 145.93ms | 0.862× | 8.30% | PASS |
| ac_reads | `oltp_point_select` | 35.42ms | 38.97ms | 1.100× | 1.40% | PASS |
| ac_reads | `oltp_range_select` | 11.13ms | 10.28ms | 0.923× | 2.63% | PASS |
| ac_reads | `oltp_sum_range` | 10.84ms | 10.41ms | 0.960× | 2.87% | PASS |
| ac_reads | `oltp_order_range` | 2.53ms | 2.26ms | 0.893× | 3.03% | PASS |
| ac_reads | `oltp_distinct_range` | 3.04ms | 2.79ms | 0.918× | 1.83% | PASS |
| ac_reads | `oltp_index_scan` | 4.95ms | 5.89ms | 1.190× | 2.14% | PASS |
| ac_reads | `select_random_points` | 14.37ms | 15.21ms | 1.058× | 1.52% | PASS |
| ac_reads | `select_random_ranges` | 4.73ms | 5.33ms | 1.128× | 1.32% | PASS |
| ac_reads | `covering_index_scan` | 4.95ms | 4.72ms | 0.954× | 2.76% | PASS |
| ac_reads | `groupby_scan` | 21.55ms | 21.28ms | 0.987× | 1.94% | PASS |
| ac_reads | `index_join` | 6.26ms | 7.56ms | 1.207× | 3.66% | PASS |
| ac_reads | `index_join_scan` | 4.14ms | 4.66ms | 1.127× | 2.75% | PASS |
| ac_reads | `types_table_scan` | 748.15ms | 788.79ms | 1.054× | 3.00% | PASS |
| ac_reads | `table_scan` | 902.56ms | 890.95ms | 0.987× | 5.47% | PASS |
| ac_reads | `oltp_read_only` | 118.37ms | 112.86ms | 0.953× | 2.92% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 385.15ms | 945.71ms | 2.455× | 15.40% | PASS |
| ac_writes | `oltp_insert_ac` | 461.13ms | 994.48ms | 2.157× | 14.96% | PASS |
| ac_writes | `oltp_update_index_ac` | 421.62ms | 1.01s | 2.401× | 10.55% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 461.02ms | 988.14ms | 2.143× | 17.14% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 419.54ms | 991.81ms | 2.364× | 14.03% | PASS |
| ac_writes | `oltp_write_only_ac` | 419.51ms | 995.91ms | 2.374× | 13.33% | PASS |
| ac_writes | `types_delete_insert_ac` | 429.12ms | 1.04s | 2.413× | 25.02% | PASS |
| ac_writes | `oltp_read_write_ac` | 488.49ms | 1.08s | 2.204× | 16.88% | PASS |

</details>

<details>
<summary>blobpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 25.37ms | 31.90ms | 1.257× | 1.32% | PASS |
| mem_reads | `oltp_range_select` | 11.40ms | 12.41ms | 1.089× | 1.21% | PASS |
| mem_reads | `oltp_sum_range` | 10.94ms | 12.25ms | 1.119× | 1.20% | PASS |
| mem_reads | `oltp_order_range` | 2.59ms | 2.85ms | 1.099× | 0.98% | PASS |
| mem_reads | `oltp_distinct_range` | 3.41ms | 3.73ms | 1.093× | 0.67% | PASS |
| mem_reads | `oltp_index_scan` | 3.87ms | 5.38ms | 1.390× | 1.53% | PASS |
| mem_reads | `select_random_points` | 15.75ms | 19.48ms | 1.237× | 1.27% | PASS |
| mem_reads | `select_random_ranges` | 3.30ms | 4.53ms | 1.373× | 0.88% | PASS |
| mem_reads | `covering_index_scan` | 3.77ms | 4.03ms | 1.069× | 1.55% | PASS |
| mem_reads | `groupby_scan` | 29.66ms | 32.15ms | 1.084× | 0.70% | PASS |
| mem_reads | `index_join` | 6.01ms | 8.62ms | 1.434× | 1.42% | PASS |
| mem_reads | `index_join_scan` | 3.50ms | 5.01ms | 1.434× | 1.08% | PASS |
| mem_reads | `types_table_scan` | 985.35ms | 1.14s | 1.159× | 1.23% | PASS |
| mem_reads | `table_scan` | 1.20s | 1.24s | 1.032× | 1.16% | PASS |
| mem_reads | `oltp_read_only` | 105.89ms | 121.41ms | 1.147× | 0.99% | PASS |
| mem_writes | `oltp_bulk_insert` | 204.96ms | 291.25ms | 1.421× | 1.02% | PASS |
| mem_writes | `oltp_insert` | 17.47ms | 34.33ms | 1.965× | 0.84% | PASS |
| mem_writes | `oltp_update_index` | 59.91ms | 120.67ms | 2.014× | 1.25% | PASS |
| mem_writes | `oltp_update_non_index` | 40.88ms | 73.70ms | 1.803× | 1.07% | PASS |
| mem_writes | `oltp_delete_insert` | 42.07ms | 90.33ms | 2.147× | 0.93% | PASS |
| mem_writes | `oltp_write_only` | 23.22ms | 53.85ms | 2.319× | 0.98% | PASS |
| mem_writes | `types_delete_insert` | 27.13ms | 48.04ms | 1.771× | 1.45% | PASS |
| mem_writes | `oltp_read_write` | 72.78ms | 122.07ms | 1.677× | 1.24% | PASS |
| file_reads | `oltp_point_select` | 55.18ms | 42.71ms | 0.774× | 1.32% | PASS |
| file_reads | `oltp_range_select` | 14.68ms | 13.65ms | 0.930× | 1.40% | PASS |
| file_reads | `oltp_sum_range` | 14.08ms | 13.50ms | 0.959× | 1.52% | PASS |
| file_reads | `oltp_order_range` | 3.00ms | 3.03ms | 1.009× | 1.30% | PASS |
| file_reads | `oltp_distinct_range` | 3.81ms | 3.90ms | 1.022× | 1.48% | PASS |
| file_reads | `oltp_index_scan` | 7.02ms | 6.65ms | 0.947× | 1.65% | PASS |
| file_reads | `select_random_points` | 19.36ms | 21.20ms | 1.095× | 1.71% | PASS |
| file_reads | `select_random_ranges` | 6.23ms | 5.64ms | 0.905× | 1.20% | PASS |
| file_reads | `covering_index_scan` | 6.82ms | 5.20ms | 0.764× | 1.76% | PASS |
| file_reads | `groupby_scan` | 30.07ms | 32.34ms | 1.076× | 0.85% | PASS |
| file_reads | `index_join` | 7.96ms | 9.61ms | 1.208× | 1.48% | PASS |
| file_reads | `index_join_scan` | 4.03ms | 5.28ms | 1.310× | 1.83% | PASS |
| file_reads | `types_table_scan` | 980.71ms | 1.14s | 1.166× | 1.14% | PASS |
| file_reads | `table_scan` | 1.21s | 1.25s | 1.027× | 1.38% | PASS |
| file_reads | `oltp_read_only` | 150.83ms | 137.86ms | 0.914× | 0.89% | PASS |
| file_writes | `oltp_bulk_insert` | 218.73ms | 311.25ms | 1.423× | 0.90% | PASS |
| file_writes | `oltp_insert` | 24.33ms | 43.07ms | 1.770× | 1.86% | PASS |
| file_writes | `oltp_update_index` | 79.37ms | 140.79ms | 1.774× | 1.19% | PASS |
| file_writes | `oltp_update_non_index` | 57.58ms | 90.71ms | 1.575× | 1.64% | PASS |
| file_writes | `oltp_delete_insert` | 59.92ms | 108.86ms | 1.817× | 1.58% | PASS |
| file_writes | `oltp_write_only` | 38.16ms | 70.16ms | 1.838× | 2.35% | PASS |
| file_writes | `types_delete_insert` | 38.53ms | 59.13ms | 1.535× | 1.39% | PASS |
| file_writes | `oltp_read_write` | 89.08ms | 137.58ms | 1.544× | 1.19% | PASS |
| ac_reads | `oltp_point_select` | 35.16ms | 42.31ms | 1.204× | 1.71% | PASS |
| ac_reads | `oltp_range_select` | 12.64ms | 13.61ms | 1.076× | 1.56% | PASS |
| ac_reads | `oltp_sum_range` | 12.23ms | 13.56ms | 1.108× | 1.42% | PASS |
| ac_reads | `oltp_order_range` | 2.80ms | 3.02ms | 1.079× | 1.78% | PASS |
| ac_reads | `oltp_distinct_range` | 3.62ms | 3.89ms | 1.076× | 1.67% | PASS |
| ac_reads | `oltp_index_scan` | 5.18ms | 6.66ms | 1.284× | 1.31% | PASS |
| ac_reads | `select_random_points` | 17.53ms | 21.30ms | 1.215× | 1.11% | PASS |
| ac_reads | `select_random_ranges` | 4.40ms | 5.63ms | 1.279× | 1.19% | PASS |
| ac_reads | `covering_index_scan` | 5.17ms | 5.21ms | 1.009× | 1.33% | PASS |
| ac_reads | `groupby_scan` | 30.00ms | 32.44ms | 1.081× | 0.75% | PASS |
| ac_reads | `index_join` | 7.15ms | 9.58ms | 1.340× | 2.00% | PASS |
| ac_reads | `index_join_scan` | 3.86ms | 5.28ms | 1.368× | 1.29% | PASS |
| ac_reads | `types_table_scan` | 996.56ms | 1.15s | 1.152× | 1.36% | PASS |
| ac_reads | `table_scan` | 1.21s | 1.25s | 1.031× | 1.48% | PASS |
| ac_reads | `oltp_read_only` | 121.11ms | 137.59ms | 1.136× | 1.19% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 14.74ms | 45.66ms | 3.098× | 7.28% | PASS |
| ac_writes | `oltp_insert_ac` | 15.58ms | 62.46ms | 4.009× | 5.96% | PASS |
| ac_writes | `oltp_update_index_ac` | 17.36ms | 71.49ms | 4.118× | 9.44% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 14.73ms | 56.67ms | 3.848× | 6.62% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 16.40ms | 65.05ms | 3.967× | 9.96% | PASS |
| ac_writes | `oltp_write_only_ac` | 16.39ms | 64.75ms | 3.949× | 8.60% | PASS |
| ac_writes | `types_delete_insert_ac` | 14.01ms | 57.18ms | 4.083× | 9.48% | PASS |
| ac_writes | `oltp_read_write_ac` | 21.00ms | 71.74ms | 3.416× | 6.44% | PASS |

</details>

<details>
<summary>compositepk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 20.90ms | 24.90ms | 1.191× | 0.61% | PASS |
| mem_reads | `oltp_range_select` | 13.66ms | 14.14ms | 1.036× | 1.52% | PASS |
| mem_reads | `oltp_sum_range` | 13.28ms | 13.34ms | 1.004× | 0.98% | PASS |
| mem_reads | `oltp_order_range` | 2.60ms | 2.71ms | 1.040× | 0.92% | PASS |
| mem_reads | `oltp_distinct_range` | 3.31ms | 3.41ms | 1.030× | 0.79% | PASS |
| mem_reads | `oltp_index_scan` | 3.21ms | 4.32ms | 1.347× | 0.98% | PASS |
| mem_reads | `select_random_points` | 19.37ms | 22.49ms | 1.161× | 0.89% | PASS |
| mem_reads | `select_random_ranges` | 5.15ms | 5.97ms | 1.159× | 0.96% | PASS |
| mem_reads | `covering_index_scan` | 2.59ms | 2.92ms | 1.129× | 1.50% | PASS |
| mem_reads | `groupby_scan` | 25.48ms | 27.58ms | 1.082× | 0.42% | PASS |
| mem_reads | `index_join` | 5.89ms | 7.89ms | 1.340× | 0.92% | PASS |
| mem_reads | `index_join_scan` | 2.95ms | 4.49ms | 1.525× | 1.77% | PASS |
| mem_reads | `types_table_scan` | 792.58ms | 883.77ms | 1.115× | 0.61% | PASS |
| mem_reads | `table_scan` | 928.19ms | 967.19ms | 1.042× | 2.15% | PASS |
| mem_reads | `oltp_read_only` | 101.57ms | 109.78ms | 1.081× | 0.94% | PASS |
| mem_writes | `oltp_bulk_insert` | 144.30ms | 207.23ms | 1.436× | 0.57% | PASS |
| mem_writes | `oltp_insert` | 12.13ms | 22.57ms | 1.861× | 0.41% | PASS |
| mem_writes | `oltp_update_index` | 45.52ms | 81.25ms | 1.785× | 0.91% | PASS |
| mem_writes | `oltp_update_non_index` | 32.41ms | 56.35ms | 1.739× | 0.98% | PASS |
| mem_writes | `oltp_delete_insert` | 33.11ms | 64.59ms | 1.950× | 0.63% | PASS |
| mem_writes | `oltp_write_only` | 17.61ms | 38.18ms | 2.168× | 0.98% | PASS |
| mem_writes | `types_delete_insert` | 20.43ms | 34.98ms | 1.712× | 1.02% | PASS |
| mem_writes | `oltp_read_write` | 63.38ms | 97.40ms | 1.537× | 0.78% | PASS |
| file_reads | `oltp_point_select` | 42.14ms | 31.53ms | 0.748× | 1.01% | PASS |
| file_reads | `oltp_range_select` | 15.53ms | 14.83ms | 0.955× | 0.87% | PASS |
| file_reads | `oltp_sum_range` | 15.29ms | 14.14ms | 0.925× | 0.91% | PASS |
| file_reads | `oltp_order_range` | 2.82ms | 2.78ms | 0.986× | 1.48% | PASS |
| file_reads | `oltp_distinct_range` | 3.48ms | 3.43ms | 0.985× | 1.37% | PASS |
| file_reads | `oltp_index_scan` | 5.47ms | 5.12ms | 0.934× | 1.37% | PASS |
| file_reads | `select_random_points` | 22.03ms | 23.73ms | 1.077× | 0.71% | PASS |
| file_reads | `select_random_ranges` | 7.48ms | 6.87ms | 0.917× | 1.06% | PASS |
| file_reads | `covering_index_scan` | 4.85ms | 3.79ms | 0.783× | 1.35% | PASS |
| file_reads | `groupby_scan` | 25.92ms | 27.84ms | 1.074× | 0.39% | PASS |
| file_reads | `index_join` | 7.18ms | 8.78ms | 1.222× | 1.12% | PASS |
| file_reads | `index_join_scan` | 3.31ms | 4.73ms | 1.431× | 2.31% | PASS |
| file_reads | `types_table_scan` | 805.91ms | 894.97ms | 1.111× | 0.57% | PASS |
| file_reads | `table_scan` | 913.43ms | 971.11ms | 1.063× | 2.26% | PASS |
| file_reads | `oltp_read_only` | 131.30ms | 121.01ms | 0.922× | 1.85% | PASS |
| file_writes | `oltp_bulk_insert` | 154.11ms | 222.22ms | 1.442× | 0.65% | PASS |
| file_writes | `oltp_insert` | 16.25ms | 29.37ms | 1.808× | 3.43% | PASS |
| file_writes | `oltp_update_index` | 61.35ms | 100.22ms | 1.634× | 1.93% | PASS |
| file_writes | `oltp_update_non_index` | 46.16ms | 70.50ms | 1.527× | 1.43% | PASS |
| file_writes | `oltp_delete_insert` | 47.12ms | 81.11ms | 1.722× | 1.04% | PASS |
| file_writes | `oltp_write_only` | 30.14ms | 51.97ms | 1.724× | 1.82% | PASS |
| file_writes | `types_delete_insert` | 28.84ms | 43.45ms | 1.507× | 1.83% | PASS |
| file_writes | `oltp_read_write` | 76.21ms | 110.79ms | 1.454× | 0.99% | PASS |
| ac_reads | `oltp_point_select` | 28.73ms | 32.99ms | 1.148× | 0.88% | PASS |
| ac_reads | `oltp_range_select` | 15.03ms | 15.18ms | 1.010× | 1.09% | PASS |
| ac_reads | `oltp_sum_range` | 14.52ms | 14.38ms | 0.990× | 1.09% | PASS |
| ac_reads | `oltp_order_range` | 2.77ms | 2.82ms | 1.017× | 1.68% | PASS |
| ac_reads | `oltp_distinct_range` | 3.46ms | 3.52ms | 1.017× | 1.61% | PASS |
| ac_reads | `oltp_index_scan` | 4.18ms | 5.26ms | 1.258× | 1.91% | PASS |
| ac_reads | `select_random_points` | 20.45ms | 23.76ms | 1.162× | 0.82% | PASS |
| ac_reads | `select_random_ranges` | 5.87ms | 6.71ms | 1.142× | 1.50% | PASS |
| ac_reads | `covering_index_scan` | 3.34ms | 3.59ms | 1.074× | 1.60% | PASS |
| ac_reads | `groupby_scan` | 25.59ms | 27.63ms | 1.080× | 0.40% | PASS |
| ac_reads | `index_join` | 6.46ms | 8.49ms | 1.313× | 1.82% | PASS |
| ac_reads | `index_join_scan` | 3.17ms | 4.61ms | 1.453× | 1.31% | PASS |
| ac_reads | `types_table_scan` | 801.37ms | 888.86ms | 1.109× | 0.35% | PASS |
| ac_reads | `table_scan` | 923.66ms | 964.68ms | 1.044× | 1.32% | PASS |
| ac_reads | `oltp_read_only` | 107.19ms | 118.08ms | 1.102× | 1.01% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 8.71ms | 29.56ms | 3.396× | 4.96% | PASS |
| ac_writes | `oltp_insert_ac` | 9.69ms | 41.40ms | 4.273× | 4.11% | PASS |
| ac_writes | `oltp_update_index_ac` | 10.57ms | 49.08ms | 4.644× | 4.71% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 9.42ms | 39.50ms | 4.193× | 9.60% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 11.12ms | 48.94ms | 4.401× | 12.29% | PASS |
| ac_writes | `oltp_write_only_ac` | 10.34ms | 46.08ms | 4.457× | 6.54% | PASS |
| ac_writes | `types_delete_insert_ac` | 8.80ms | 38.25ms | 4.348× | 7.79% | PASS |
| ac_writes | `oltp_read_write_ac` | 13.63ms | 50.41ms | 3.699× | 5.30% | PASS |

</details>

## Version-control latency

Wall time: 2m 1s. Samples per benchmark: 101.

| Benchmark | Median | Ceiling | Ceiling used | MAD | Result |
|---|---:|---:|---:|---:|---|
| `status_clean_many_tables` | 65.06ms | 200.00ms | 32.5% | 1.56% | PASS |
| `status_dirty_many_tables` | 67.55ms | 200.00ms | 33.8% | 1.06% | PASS |
| `diff_regular_working_one_table` | 61.32ms | 150.00ms | 40.9% | 2.07% | PASS |
| `diff_regular_working_many_tables` | 71.89ms | 200.00ms | 35.9% | 0.91% | PASS |
| `diff_stat_working_many_tables` | 71.90ms | 200.00ms | 36.0% | 0.41% | PASS |
| `diff_schema_working_many_tables` | 72.09ms | 200.00ms | 36.0% | 0.53% | PASS |
| `branch_list_many_branches` | 18.42ms | 100.00ms | 18.4% | 2.00% | PASS |
| `branch_create_delete` | 21.71ms | 100.00ms | 21.7% | 2.80% | PASS |
| `checkout_branch_clean` | 95.99ms | 200.00ms | 48.0% | 2.60% | PASS |
| `merge_data_no_conflicts` | 32.62ms | 150.00ms | 21.7% | 6.62% | PASS |
| `merge_schema_no_conflicts` | 19.84ms | 100.00ms | 19.8% | 3.59% | PASS |
| `merge_data_conflicts` | 77.71ms | 250.00ms | 31.1% | 1.00% | PASS |
| `merge_data_conflicts_with_resolve` | 78.47ms | 250.00ms | 31.4% | 1.78% | PASS |

Version-control ceiling result: **PASS**.

## Reproducing

The workload definitions live in `test/sysbench_compare*.sh` and `test/vc_perf_ceiling.sh`. The nightly workflow retains the complete raw samples and generated reports as Actions artifacts for 30 days.
