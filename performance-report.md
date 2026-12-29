# DoltLite Performance Report

> Nightly result: **PASS**
>
> Generated: 2026-12-29 19:04 UTC
>
> Commit: [`c741ef549a0c986248e405c3eee0625ff3b55613`](https://github.com/dolthub/doltlite/commit/c741ef549a0c986248e405c3eee0625ff3b55613)
>
> Runner: ubuntu26 20261214.36.1
>
> [GitHub Actions run](https://github.com/mannyrivera2010/doltlite/actions/runs/52575074585)

This report compares optimized DoltLite against stock SQLite on the same GitHub-hosted runner. Baseline and candidate execution order alternates on each repetition. Reported timings are medians; MAD is the median absolute deviation and describes run-to-run noise.

## SQL workload summary

| Key shape | Workloads | Samples/workload | Wall time | SQLite median total | DoltLite median total | Ratio | Median paired-ratio MAD | Result |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| int | 69 | 55 | 1h 12m 24s | 8.87s | 11.78s | 1.329× | 1.60% | **PASS** |
| textpk | 69 | 55 | 1h 31m 7s | 9.58s | 11.07s | 1.156× | 1.26% | **PASS** |
| blobpk | 69 | 55 | 1h 30m 16s | 9.31s | 11.74s | 1.260× | 1.80% | **PASS** |
| compositepk | 69 | 55 | 1h 24m 28s | 9.69s | 11.33s | 1.169× | 0.94% | **PASS** |

The absolute ceiling is 2.5× per ordinary workload and 2.0× for a section average. Durable autocommit writes use 10.0× and 5.0× ceilings respectively.

<details>
<summary>int workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 25.23ms | 29.50ms | 1.169× | 1.76% | PASS |
| mem_reads | `oltp_range_select` | 11.36ms | 12.38ms | 1.090× | 1.94% | PASS |
| mem_reads | `oltp_sum_range` | 9.95ms | 12.26ms | 1.232× | 1.62% | PASS |
| mem_reads | `oltp_order_range` | 2.77ms | 3.10ms | 1.120× | 1.13% | PASS |
| mem_reads | `oltp_distinct_range` | 3.70ms | 4.18ms | 1.131× | 1.16% | PASS |
| mem_reads | `oltp_index_scan` | 4.00ms | 5.40ms | 1.352× | 1.53% | PASS |
| mem_reads | `select_random_points` | 11.22ms | 11.26ms | 1.003× | 2.79% | PASS |
| mem_reads | `select_random_ranges` | 3.14ms | 3.94ms | 1.256× | 1.54% | PASS |
| mem_reads | `covering_index_scan` | 4.10ms | 4.30ms | 1.049× | 1.99% | PASS |
| mem_reads | `groupby_scan` | 31.65ms | 36.17ms | 1.143× | 2.45% | PASS |
| mem_reads | `index_join` | 6.05ms | 8.50ms | 1.404× | 2.41% | PASS |
| mem_reads | `index_join_scan` | 3.39ms | 4.62ms | 1.362× | 2.55% | PASS |
| mem_reads | `types_table_scan` | 1.10s | 1.42s | 1.292× | 0.86% | PASS |
| mem_reads | `table_scan` | 1.21s | 1.48s | 1.216× | 1.80% | PASS |
| mem_reads | `oltp_read_only` | 105.59ms | 124.09ms | 1.175× | 1.26% | PASS |
| mem_writes | `oltp_bulk_insert` | 175.33ms | 248.33ms | 1.416× | 1.17% | PASS |
| mem_writes | `oltp_insert` | 15.02ms | 27.94ms | 1.860× | 0.88% | PASS |
| mem_writes | `oltp_update_index` | 49.12ms | 104.93ms | 2.136× | 0.98% | PASS |
| mem_writes | `oltp_update_non_index` | 33.98ms | 61.22ms | 1.802× | 1.60% | PASS |
| mem_writes | `oltp_delete_insert` | 43.13ms | 80.21ms | 1.860× | 1.83% | PASS |
| mem_writes | `oltp_write_only` | 21.27ms | 46.25ms | 2.174× | 1.29% | PASS |
| mem_writes | `types_delete_insert` | 24.18ms | 42.14ms | 1.743× | 1.37% | PASS |
| mem_writes | `oltp_read_write` | 68.50ms | 110.91ms | 1.619× | 2.46% | PASS |
| file_reads | `oltp_point_select` | 92.08ms | 52.53ms | 0.570× | 0.73% | PASS |
| file_reads | `oltp_range_select` | 18.35ms | 14.92ms | 0.813× | 1.99% | PASS |
| file_reads | `oltp_sum_range` | 17.03ms | 14.80ms | 0.869× | 1.50% | PASS |
| file_reads | `oltp_order_range` | 3.68ms | 3.46ms | 0.940× | 1.61% | PASS |
| file_reads | `oltp_distinct_range` | 4.68ms | 4.57ms | 0.976× | 1.28% | PASS |
| file_reads | `oltp_index_scan` | 11.17ms | 8.02ms | 0.718× | 1.54% | PASS |
| file_reads | `select_random_points` | 18.50ms | 13.74ms | 0.743× | 1.59% | PASS |
| file_reads | `select_random_ranges` | 10.02ms | 6.35ms | 0.633× | 1.44% | PASS |
| file_reads | `covering_index_scan` | 11.31ms | 6.76ms | 0.598× | 1.87% | PASS |
| file_reads | `groupby_scan` | 32.40ms | 36.35ms | 1.122× | 2.33% | PASS |
| file_reads | `index_join` | 10.09ms | 9.84ms | 0.975× | 1.17% | PASS |
| file_reads | `index_join_scan` | 4.33ms | 4.94ms | 1.141× | 1.58% | PASS |
| file_reads | `types_table_scan` | 1.03s | 1.39s | 1.347× | 0.62% | PASS |
| file_reads | `table_scan` | 1.15s | 1.46s | 1.264× | 0.75% | PASS |
| file_reads | `oltp_read_only` | 209.90ms | 161.68ms | 0.770× | 0.76% | PASS |
| file_writes | `oltp_bulk_insert` | 189.11ms | 269.43ms | 1.425× | 0.93% | PASS |
| file_writes | `oltp_insert` | 21.99ms | 34.46ms | 1.567× | 1.42% | PASS |
| file_writes | `oltp_update_index` | 78.71ms | 133.95ms | 1.702× | 1.29% | PASS |
| file_writes | `oltp_update_non_index` | 61.32ms | 86.46ms | 1.410× | 2.15% | PASS |
| file_writes | `oltp_delete_insert` | 70.13ms | 107.49ms | 1.533× | 1.41% | PASS |
| file_writes | `oltp_write_only` | 46.63ms | 65.86ms | 1.412× | 1.88% | PASS |
| file_writes | `types_delete_insert` | 42.05ms | 53.62ms | 1.275× | 1.61% | PASS |
| file_writes | `oltp_read_write` | 97.56ms | 130.38ms | 1.336× | 1.96% | PASS |
| ac_reads | `oltp_point_select` | 46.20ms | 52.75ms | 1.142× | 1.14% | PASS |
| ac_reads | `oltp_range_select` | 13.44ms | 14.98ms | 1.115× | 1.50% | PASS |
| ac_reads | `oltp_sum_range` | 12.19ms | 14.82ms | 1.216× | 1.09% | PASS |
| ac_reads | `oltp_order_range` | 3.13ms | 3.45ms | 1.101× | 1.97% | PASS |
| ac_reads | `oltp_distinct_range` | 4.09ms | 4.55ms | 1.110× | 1.53% | PASS |
| ac_reads | `oltp_index_scan` | 6.36ms | 8.01ms | 1.260× | 1.70% | PASS |
| ac_reads | `select_random_points` | 13.57ms | 13.78ms | 1.015× | 2.36% | PASS |
| ac_reads | `select_random_ranges` | 5.56ms | 6.38ms | 1.147× | 1.71% | PASS |
| ac_reads | `covering_index_scan` | 6.81ms | 6.84ms | 1.004× | 1.47% | PASS |
| ac_reads | `groupby_scan` | 32.07ms | 36.52ms | 1.139× | 2.18% | PASS |
| ac_reads | `index_join` | 7.62ms | 9.98ms | 1.310× | 1.70% | PASS |
| ac_reads | `index_join_scan` | 3.85ms | 4.97ms | 1.292× | 1.98% | PASS |
| ac_reads | `types_table_scan` | 1.04s | 1.39s | 1.346× | 0.71% | PASS |
| ac_reads | `table_scan` | 1.15s | 1.45s | 1.267× | 0.85% | PASS |
| ac_reads | `oltp_read_only` | 138.12ms | 159.44ms | 1.154× | 0.80% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 20.07ms | 63.46ms | 3.163× | 5.73% | PASS |
| ac_writes | `oltp_insert_ac` | 22.61ms | 79.07ms | 3.496× | 6.22% | PASS |
| ac_writes | `oltp_update_index_ac` | 25.23ms | 95.56ms | 3.787× | 6.80% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 21.18ms | 72.35ms | 3.416× | 5.98% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 22.70ms | 85.35ms | 3.760× | 3.51% | PASS |
| ac_writes | `oltp_write_only_ac` | 23.15ms | 84.15ms | 3.635× | 5.95% | PASS |
| ac_writes | `types_delete_insert_ac` | 21.83ms | 75.14ms | 3.442× | 6.68% | PASS |
| ac_writes | `oltp_read_write_ac` | 28.61ms | 91.47ms | 3.197× | 3.80% | PASS |

</details>

<details>
<summary>textpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 26.15ms | 30.59ms | 1.170× | 1.13% | PASS |
| mem_reads | `oltp_range_select` | 12.00ms | 12.56ms | 1.047× | 1.38% | PASS |
| mem_reads | `oltp_sum_range` | 11.61ms | 12.02ms | 1.036× | 1.08% | PASS |
| mem_reads | `oltp_order_range` | 2.73ms | 2.91ms | 1.067× | 1.45% | PASS |
| mem_reads | `oltp_distinct_range` | 3.61ms | 3.86ms | 1.071× | 1.47% | PASS |
| mem_reads | `oltp_index_scan` | 4.01ms | 5.16ms | 1.287× | 1.44% | PASS |
| mem_reads | `select_random_points` | 16.50ms | 19.04ms | 1.154× | 1.16% | PASS |
| mem_reads | `select_random_ranges` | 3.34ms | 4.49ms | 1.342× | 1.41% | PASS |
| mem_reads | `covering_index_scan` | 3.79ms | 3.74ms | 0.987× | 1.54% | PASS |
| mem_reads | `groupby_scan` | 32.62ms | 33.03ms | 1.013× | 0.99% | PASS |
| mem_reads | `index_join` | 6.46ms | 8.16ms | 1.263× | 1.36% | PASS |
| mem_reads | `index_join_scan` | 4.20ms | 5.05ms | 1.202× | 1.36% | PASS |
| mem_reads | `types_table_scan` | 1.03s | 1.16s | 1.116× | 0.35% | PASS |
| mem_reads | `table_scan` | 1.20s | 1.26s | 1.052× | 0.44% | PASS |
| mem_reads | `oltp_read_only` | 104.45ms | 117.24ms | 1.122× | 0.92% | PASS |
| mem_writes | `oltp_bulk_insert` | 178.39ms | 276.77ms | 1.552× | 0.54% | PASS |
| mem_writes | `oltp_insert` | 18.27ms | 33.23ms | 1.818× | 1.05% | PASS |
| mem_writes | `oltp_update_index` | 61.84ms | 121.15ms | 1.959× | 1.04% | PASS |
| mem_writes | `oltp_update_non_index` | 41.21ms | 75.58ms | 1.834× | 1.23% | PASS |
| mem_writes | `oltp_delete_insert` | 43.29ms | 91.00ms | 2.102× | 1.00% | PASS |
| mem_writes | `oltp_write_only` | 24.27ms | 54.47ms | 2.245× | 1.22% | PASS |
| mem_writes | `types_delete_insert` | 27.09ms | 49.26ms | 1.819× | 1.15% | PASS |
| mem_writes | `oltp_read_write` | 71.36ms | 119.19ms | 1.670× | 0.97% | PASS |
| file_reads | `oltp_point_select` | 54.91ms | 39.87ms | 0.726× | 1.15% | PASS |
| file_reads | `oltp_range_select` | 15.59ms | 13.73ms | 0.881× | 1.22% | PASS |
| file_reads | `oltp_sum_range` | 15.18ms | 13.18ms | 0.868× | 1.25% | PASS |
| file_reads | `oltp_order_range` | 3.23ms | 3.11ms | 0.961× | 1.30% | PASS |
| file_reads | `oltp_distinct_range` | 4.09ms | 4.03ms | 0.985× | 1.60% | PASS |
| file_reads | `oltp_index_scan` | 7.47ms | 6.55ms | 0.877× | 1.21% | PASS |
| file_reads | `select_random_points` | 20.58ms | 20.66ms | 1.004× | 1.23% | PASS |
| file_reads | `select_random_ranges` | 6.62ms | 5.60ms | 0.846× | 1.55% | PASS |
| file_reads | `covering_index_scan` | 7.73ms | 5.11ms | 0.661× | 1.39% | PASS |
| file_reads | `groupby_scan` | 33.33ms | 33.38ms | 1.002× | 0.84% | PASS |
| file_reads | `index_join` | 8.87ms | 9.62ms | 1.085× | 2.15% | PASS |
| file_reads | `index_join_scan` | 4.81ms | 5.50ms | 1.144× | 1.32% | PASS |
| file_reads | `types_table_scan` | 1.03s | 1.16s | 1.126× | 0.36% | PASS |
| file_reads | `table_scan` | 1.20s | 1.27s | 1.058× | 0.53% | PASS |
| file_reads | `oltp_read_only` | 148.29ms | 131.41ms | 0.886× | 0.99% | PASS |
| file_writes | `oltp_bulk_insert` | 251.32ms | 368.47ms | 1.466× | 1.40% | PASS |
| file_writes | `oltp_insert` | 65.78ms | 67.81ms | 1.031× | 3.40% | PASS |
| file_writes | `oltp_update_index` | 231.36ms | 230.86ms | 0.998× | 1.41% | PASS |
| file_writes | `oltp_update_non_index` | 168.62ms | 155.37ms | 0.921× | 5.13% | PASS |
| file_writes | `oltp_delete_insert` | 189.19ms | 179.49ms | 0.949× | 0.67% | PASS |
| file_writes | `oltp_write_only` | 142.50ms | 126.47ms | 0.887× | 1.38% | PASS |
| file_writes | `types_delete_insert` | 114.20ms | 102.99ms | 0.902× | 2.56% | PASS |
| file_writes | `oltp_read_write` | 187.33ms | 188.16ms | 1.004× | 1.06% | PASS |
| ac_reads | `oltp_point_select` | 35.26ms | 39.39ms | 1.117× | 0.96% | PASS |
| ac_reads | `oltp_range_select` | 13.60ms | 13.65ms | 1.003× | 1.21% | PASS |
| ac_reads | `oltp_sum_range` | 13.34ms | 13.30ms | 0.997× | 1.13% | PASS |
| ac_reads | `oltp_order_range` | 3.01ms | 3.12ms | 1.034× | 1.50% | PASS |
| ac_reads | `oltp_distinct_range` | 3.87ms | 4.07ms | 1.051× | 1.66% | PASS |
| ac_reads | `oltp_index_scan` | 5.58ms | 6.49ms | 1.164× | 1.83% | PASS |
| ac_reads | `select_random_points` | 18.40ms | 20.39ms | 1.108× | 1.14% | PASS |
| ac_reads | `select_random_ranges` | 4.62ms | 5.55ms | 1.201× | 1.49% | PASS |
| ac_reads | `covering_index_scan` | 5.78ms | 5.06ms | 0.875× | 1.40% | PASS |
| ac_reads | `groupby_scan` | 33.39ms | 33.45ms | 1.002× | 0.97% | PASS |
| ac_reads | `index_join` | 8.17ms | 9.68ms | 1.185× | 1.26% | PASS |
| ac_reads | `index_join_scan` | 4.71ms | 5.49ms | 1.166× | 1.43% | PASS |
| ac_reads | `types_table_scan` | 1.04s | 1.16s | 1.123× | 0.37% | PASS |
| ac_reads | `table_scan` | 1.19s | 1.26s | 1.061× | 0.35% | PASS |
| ac_reads | `oltp_read_only` | 118.77ms | 130.10ms | 1.095× | 0.88% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 27.73ms | 74.41ms | 2.684× | 3.10% | PASS |
| ac_writes | `oltp_insert_ac` | 31.16ms | 87.17ms | 2.798× | 4.62% | PASS |
| ac_writes | `oltp_update_index_ac` | 31.70ms | 101.62ms | 3.206× | 3.19% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 27.68ms | 82.31ms | 2.973× | 2.95% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 29.79ms | 93.00ms | 3.122× | 4.75% | PASS |
| ac_writes | `oltp_write_only_ac` | 30.36ms | 93.67ms | 3.085× | 2.86% | PASS |
| ac_writes | `types_delete_insert_ac` | 27.32ms | 84.81ms | 3.105× | 6.58% | PASS |
| ac_writes | `oltp_read_write_ac` | 34.81ms | 102.32ms | 2.939× | 4.82% | PASS |

</details>

<details>
<summary>blobpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 30.78ms | 37.29ms | 1.211× | 1.81% | PASS |
| mem_reads | `oltp_range_select` | 13.56ms | 14.00ms | 1.033× | 2.41% | PASS |
| mem_reads | `oltp_sum_range` | 11.64ms | 13.69ms | 1.176× | 1.49% | PASS |
| mem_reads | `oltp_order_range` | 2.92ms | 3.19ms | 1.090× | 1.28% | PASS |
| mem_reads | `oltp_distinct_range` | 4.00ms | 4.33ms | 1.083× | 1.18% | PASS |
| mem_reads | `oltp_index_scan` | 4.51ms | 6.16ms | 1.365× | 1.69% | PASS |
| mem_reads | `select_random_points` | 18.39ms | 20.25ms | 1.101× | 2.56% | PASS |
| mem_reads | `select_random_ranges` | 4.08ms | 5.24ms | 1.285× | 2.40% | PASS |
| mem_reads | `covering_index_scan` | 4.34ms | 4.56ms | 1.051× | 2.62% | PASS |
| mem_reads | `groupby_scan` | 33.36ms | 36.76ms | 1.102× | 2.67% | PASS |
| mem_reads | `index_join` | 6.81ms | 9.24ms | 1.357× | 2.57% | PASS |
| mem_reads | `index_join_scan` | 4.24ms | 5.34ms | 1.258× | 1.88% | PASS |
| mem_reads | `types_table_scan` | 1.05s | 1.28s | 1.218× | 0.66% | PASS |
| mem_reads | `table_scan` | 1.19s | 1.35s | 1.132× | 1.50% | PASS |
| mem_reads | `oltp_read_only` | 123.03ms | 137.02ms | 1.114× | 1.63% | PASS |
| mem_writes | `oltp_bulk_insert` | 238.16ms | 355.89ms | 1.494× | 0.80% | PASS |
| mem_writes | `oltp_insert` | 19.53ms | 40.57ms | 2.078× | 0.87% | PASS |
| mem_writes | `oltp_update_index` | 67.78ms | 133.78ms | 1.974× | 1.33% | PASS |
| mem_writes | `oltp_update_non_index` | 48.87ms | 86.94ms | 1.779× | 1.43% | PASS |
| mem_writes | `oltp_delete_insert` | 48.22ms | 105.17ms | 2.181× | 1.11% | PASS |
| mem_writes | `oltp_write_only` | 27.78ms | 63.74ms | 2.294× | 0.92% | PASS |
| mem_writes | `types_delete_insert` | 33.08ms | 56.81ms | 1.717× | 1.39% | PASS |
| mem_writes | `oltp_read_write` | 85.95ms | 141.48ms | 1.646× | 1.98% | PASS |
| file_reads | `oltp_point_select` | 99.58ms | 61.34ms | 0.616× | 1.01% | PASS |
| file_reads | `oltp_range_select` | 20.95ms | 16.78ms | 0.801× | 2.73% | PASS |
| file_reads | `oltp_sum_range` | 19.46ms | 16.52ms | 0.849× | 2.05% | PASS |
| file_reads | `oltp_order_range` | 3.98ms | 3.60ms | 0.906× | 2.11% | PASS |
| file_reads | `oltp_distinct_range` | 4.93ms | 4.68ms | 0.948× | 2.37% | PASS |
| file_reads | `oltp_index_scan` | 11.55ms | 8.84ms | 0.766× | 1.80% | PASS |
| file_reads | `select_random_points` | 25.98ms | 23.46ms | 0.903× | 2.27% | PASS |
| file_reads | `select_random_ranges` | 10.88ms | 7.69ms | 0.707× | 1.20% | PASS |
| file_reads | `covering_index_scan` | 11.50ms | 7.13ms | 0.620× | 2.17% | PASS |
| file_reads | `groupby_scan` | 34.55ms | 36.99ms | 1.071× | 1.78% | PASS |
| file_reads | `index_join` | 10.79ms | 11.30ms | 1.047× | 3.45% | PASS |
| file_reads | `index_join_scan` | 5.20ms | 5.81ms | 1.117× | 2.10% | PASS |
| file_reads | `types_table_scan` | 1.05s | 1.27s | 1.212× | 0.55% | PASS |
| file_reads | `table_scan` | 1.18s | 1.34s | 1.138× | 0.71% | PASS |
| file_reads | `oltp_read_only` | 222.70ms | 172.76ms | 0.776× | 0.98% | PASS |
| file_writes | `oltp_bulk_insert` | 253.00ms | 381.75ms | 1.509× | 0.96% | PASS |
| file_writes | `oltp_insert` | 31.19ms | 53.02ms | 1.700× | 1.96% | PASS |
| file_writes | `oltp_update_index` | 102.12ms | 167.35ms | 1.639× | 1.39% | PASS |
| file_writes | `oltp_update_non_index` | 78.87ms | 111.78ms | 1.417× | 1.30% | PASS |
| file_writes | `oltp_delete_insert` | 79.76ms | 133.91ms | 1.679× | 1.64% | PASS |
| file_writes | `oltp_write_only` | 55.56ms | 87.53ms | 1.575× | 1.60% | PASS |
| file_writes | `types_delete_insert` | 52.28ms | 73.45ms | 1.405× | 1.99% | PASS |
| file_writes | `oltp_read_write` | 115.53ms | 164.39ms | 1.423× | 1.70% | PASS |
| ac_reads | `oltp_point_select` | 52.81ms | 61.11ms | 1.157× | 0.89% | PASS |
| ac_reads | `oltp_range_select` | 16.16ms | 16.66ms | 1.031× | 1.57% | PASS |
| ac_reads | `oltp_sum_range` | 14.46ms | 16.40ms | 1.134× | 2.02% | PASS |
| ac_reads | `oltp_order_range` | 3.48ms | 3.56ms | 1.022× | 2.22% | PASS |
| ac_reads | `oltp_distinct_range` | 4.46ms | 4.72ms | 1.057× | 1.50% | PASS |
| ac_reads | `oltp_index_scan` | 7.09ms | 8.80ms | 1.242× | 1.76% | PASS |
| ac_reads | `select_random_points` | 20.94ms | 23.70ms | 1.132× | 2.09% | PASS |
| ac_reads | `select_random_ranges` | 6.42ms | 7.68ms | 1.196× | 1.16% | PASS |
| ac_reads | `covering_index_scan` | 7.17ms | 7.11ms | 0.991× | 3.52% | PASS |
| ac_reads | `groupby_scan` | 33.84ms | 37.05ms | 1.095× | 2.06% | PASS |
| ac_reads | `index_join` | 8.51ms | 11.26ms | 1.323× | 2.03% | PASS |
| ac_reads | `index_join_scan` | 4.71ms | 5.85ms | 1.243× | 2.24% | PASS |
| ac_reads | `types_table_scan` | 1.05s | 1.28s | 1.214× | 0.73% | PASS |
| ac_reads | `table_scan` | 1.18s | 1.34s | 1.136× | 0.83% | PASS |
| ac_reads | `oltp_read_only` | 155.92ms | 172.52ms | 1.106× | 0.88% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 20.88ms | 63.59ms | 3.046× | 5.19% | PASS |
| ac_writes | `oltp_insert_ac` | 24.68ms | 88.05ms | 3.567× | 5.63% | PASS |
| ac_writes | `oltp_update_index_ac` | 25.75ms | 95.75ms | 3.718× | 4.83% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 21.11ms | 74.78ms | 3.541× | 6.75% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 22.55ms | 85.61ms | 3.796× | 4.65% | PASS |
| ac_writes | `oltp_write_only_ac` | 22.84ms | 84.48ms | 3.700× | 3.97% | PASS |
| ac_writes | `types_delete_insert_ac` | 20.05ms | 76.50ms | 3.816× | 5.50% | PASS |
| ac_writes | `oltp_read_write_ac` | 28.72ms | 94.36ms | 3.285× | 5.62% | PASS |

</details>

<details>
<summary>compositepk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 28.23ms | 32.98ms | 1.168× | 1.40% | PASS |
| mem_reads | `oltp_range_select` | 16.58ms | 18.98ms | 1.145× | 1.93% | PASS |
| mem_reads | `oltp_sum_range` | 16.08ms | 18.23ms | 1.134× | 0.95% | PASS |
| mem_reads | `oltp_order_range` | 3.32ms | 3.62ms | 1.091× | 0.75% | PASS |
| mem_reads | `oltp_distinct_range` | 4.23ms | 4.59ms | 1.085× | 0.87% | PASS |
| mem_reads | `oltp_index_scan` | 4.11ms | 5.35ms | 1.301× | 0.85% | PASS |
| mem_reads | `select_random_points` | 24.58ms | 28.85ms | 1.174× | 0.82% | PASS |
| mem_reads | `select_random_ranges` | 6.47ms | 7.54ms | 1.166× | 0.84% | PASS |
| mem_reads | `covering_index_scan` | 3.43ms | 3.76ms | 1.097× | 1.58% | PASS |
| mem_reads | `groupby_scan` | 35.99ms | 38.10ms | 1.059× | 0.41% | PASS |
| mem_reads | `index_join` | 7.29ms | 9.84ms | 1.350× | 1.05% | PASS |
| mem_reads | `index_join_scan` | 3.61ms | 5.16ms | 1.430× | 1.00% | PASS |
| mem_reads | `types_table_scan` | 1.05s | 1.19s | 1.140× | 0.50% | PASS |
| mem_reads | `table_scan` | 1.22s | 1.30s | 1.058× | 0.94% | PASS |
| mem_reads | `oltp_read_only` | 129.99ms | 147.15ms | 1.132× | 0.72% | PASS |
| mem_writes | `oltp_bulk_insert` | 196.23ms | 282.65ms | 1.440× | 0.42% | PASS |
| mem_writes | `oltp_insert` | 16.18ms | 30.75ms | 1.900× | 0.55% | PASS |
| mem_writes | `oltp_update_index` | 58.12ms | 106.67ms | 1.835× | 1.01% | PASS |
| mem_writes | `oltp_update_non_index` | 41.64ms | 73.60ms | 1.768× | 0.66% | PASS |
| mem_writes | `oltp_delete_insert` | 42.30ms | 85.48ms | 2.021× | 0.76% | PASS |
| mem_writes | `oltp_write_only` | 22.91ms | 52.37ms | 2.286× | 0.96% | PASS |
| mem_writes | `types_delete_insert` | 26.68ms | 46.80ms | 1.754× | 0.86% | PASS |
| mem_writes | `oltp_read_write` | 82.49ms | 129.82ms | 1.574× | 0.81% | PASS |
| file_reads | `oltp_point_select` | 57.77ms | 42.22ms | 0.731× | 0.72% | PASS |
| file_reads | `oltp_range_select` | 20.19ms | 20.03ms | 0.992× | 0.65% | PASS |
| file_reads | `oltp_sum_range` | 19.36ms | 19.22ms | 0.993× | 0.95% | PASS |
| file_reads | `oltp_order_range` | 3.73ms | 3.77ms | 1.011× | 1.13% | PASS |
| file_reads | `oltp_distinct_range` | 4.66ms | 4.76ms | 1.020× | 1.11% | PASS |
| file_reads | `oltp_index_scan` | 7.51ms | 6.64ms | 0.884× | 0.68% | PASS |
| file_reads | `select_random_points` | 29.04ms | 30.71ms | 1.058× | 0.91% | PASS |
| file_reads | `select_random_ranges` | 9.87ms | 8.73ms | 0.885× | 0.60% | PASS |
| file_reads | `covering_index_scan` | 6.70ms | 4.97ms | 0.742× | 0.86% | PASS |
| file_reads | `groupby_scan` | 36.74ms | 38.23ms | 1.041× | 0.38% | PASS |
| file_reads | `index_join` | 9.39ms | 10.95ms | 1.167× | 1.18% | PASS |
| file_reads | `index_join_scan` | 4.07ms | 5.43ms | 1.336× | 1.09% | PASS |
| file_reads | `types_table_scan` | 1.06s | 1.20s | 1.133× | 0.66% | PASS |
| file_reads | `table_scan` | 1.22s | 1.30s | 1.063× | 0.87% | PASS |
| file_reads | `oltp_read_only` | 173.84ms | 160.71ms | 0.924× | 0.93% | PASS |
| file_writes | `oltp_bulk_insert` | 249.99ms | 349.99ms | 1.400× | 1.62% | PASS |
| file_writes | `oltp_insert` | 41.87ms | 53.31ms | 1.273× | 4.25% | PASS |
| file_writes | `oltp_update_index` | 171.15ms | 185.78ms | 1.085× | 2.37% | PASS |
| file_writes | `oltp_update_non_index` | 140.71ms | 133.91ms | 0.952× | 1.66% | PASS |
| file_writes | `oltp_delete_insert` | 140.40ms | 154.14ms | 1.098× | 2.26% | PASS |
| file_writes | `oltp_write_only` | 106.88ms | 108.25ms | 1.013× | 1.92% | PASS |
| file_writes | `types_delete_insert` | 92.19ms | 89.38ms | 0.969× | 4.14% | PASS |
| file_writes | `oltp_read_write` | 168.85ms | 189.56ms | 1.123× | 2.04% | PASS |
| ac_reads | `oltp_point_select` | 37.99ms | 42.41ms | 1.116× | 0.73% | PASS |
| ac_reads | `oltp_range_select` | 18.13ms | 19.93ms | 1.100× | 0.76% | PASS |
| ac_reads | `oltp_sum_range` | 17.29ms | 19.23ms | 1.112× | 0.92% | PASS |
| ac_reads | `oltp_order_range` | 3.52ms | 3.76ms | 1.066× | 1.19% | PASS |
| ac_reads | `oltp_distinct_range` | 4.45ms | 4.74ms | 1.067× | 1.10% | PASS |
| ac_reads | `oltp_index_scan` | 5.47ms | 6.59ms | 1.204× | 1.14% | PASS |
| ac_reads | `select_random_points` | 26.37ms | 30.26ms | 1.147× | 0.78% | PASS |
| ac_reads | `select_random_ranges` | 7.78ms | 8.67ms | 1.114× | 0.86% | PASS |
| ac_reads | `covering_index_scan` | 4.67ms | 4.94ms | 1.060× | 0.73% | PASS |
| ac_reads | `groupby_scan` | 36.24ms | 38.02ms | 1.049× | 0.68% | PASS |
| ac_reads | `index_join` | 8.34ms | 10.85ms | 1.302× | 0.83% | PASS |
| ac_reads | `index_join_scan` | 3.91ms | 5.43ms | 1.386× | 1.71% | PASS |
| ac_reads | `types_table_scan` | 1.05s | 1.20s | 1.135× | 0.70% | PASS |
| ac_reads | `table_scan` | 1.26s | 1.31s | 1.037× | 1.63% | PASS |
| ac_reads | `oltp_read_only` | 145.33ms | 161.37ms | 1.110× | 0.86% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 28.05ms | 75.04ms | 2.676× | 4.20% | PASS |
| ac_writes | `oltp_insert_ac` | 30.39ms | 90.83ms | 2.989× | 3.07% | PASS |
| ac_writes | `oltp_update_index_ac` | 31.81ms | 100.87ms | 3.171× | 4.35% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 28.61ms | 84.09ms | 2.939× | 3.76% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 30.03ms | 94.29ms | 3.140× | 3.80% | PASS |
| ac_writes | `oltp_write_only_ac` | 30.15ms | 93.81ms | 3.112× | 3.83% | PASS |
| ac_writes | `types_delete_insert_ac` | 27.72ms | 86.23ms | 3.111× | 6.91% | PASS |
| ac_writes | `oltp_read_write_ac` | 35.27ms | 103.63ms | 2.938× | 3.77% | PASS |

</details>

## Version-control latency

Wall time: 1m 30s. Samples per benchmark: 101.

| Benchmark | Median | Ceiling | Ceiling used | MAD | Result |
|---|---:|---:|---:|---:|---|
| `status_clean_many_tables` | 49.96ms | 200.00ms | 25.0% | 1.28% | PASS |
| `status_dirty_many_tables` | 52.34ms | 200.00ms | 26.2% | 1.51% | PASS |
| `diff_regular_working_one_table` | 48.42ms | 150.00ms | 32.3% | 1.72% | PASS |
| `diff_regular_working_many_tables` | 54.35ms | 200.00ms | 27.2% | 1.45% | PASS |
| `diff_stat_working_many_tables` | 54.85ms | 200.00ms | 27.4% | 1.95% | PASS |
| `diff_schema_working_many_tables` | 56.47ms | 200.00ms | 28.2% | 1.28% | PASS |
| `branch_list_many_branches` | 13.31ms | 100.00ms | 13.3% | 1.92% | PASS |
| `branch_create_delete` | 14.40ms | 100.00ms | 14.4% | 1.99% | PASS |
| `checkout_branch_clean` | 74.71ms | 200.00ms | 37.4% | 7.07% | PASS |
| `merge_data_no_conflicts` | 25.52ms | 150.00ms | 17.0% | 3.49% | PASS |
| `merge_schema_no_conflicts` | 13.43ms | 100.00ms | 13.4% | 2.24% | PASS |
| `merge_data_conflicts` | 56.81ms | 250.00ms | 22.7% | 1.25% | PASS |
| `merge_data_conflicts_with_resolve` | 57.93ms | 250.00ms | 23.2% | 1.27% | PASS |

Version-control ceiling result: **PASS**.

## Reproducing

The workload definitions live in `test/sysbench_compare*.sh` and `test/vc_perf_ceiling.sh`. The nightly workflow retains the complete raw samples and generated reports as Actions artifacts for 30 days.
