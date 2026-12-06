# DoltLite Performance Report

> Nightly result: **FAIL**
>
> Generated: 2026-12-06 19:44 UTC
>
> Commit: [`c741ef549a0c986248e405c3eee0625ff3b55613`](https://github.com/dolthub/doltlite/commit/c741ef549a0c986248e405c3eee0625ff3b55613)
>
> Runner: ubuntu26 20261129.15.1
>
> [GitHub Actions run](https://github.com/mannyrivera2010/doltlite/actions/runs/47683229292)

This report compares optimized DoltLite against stock SQLite on the same GitHub-hosted runner. Baseline and candidate execution order alternates on each repetition. Reported timings are medians; MAD is the median absolute deviation and describes run-to-run noise.

## SQL workload summary

| Key shape | Workloads | Samples/workload | Wall time | SQLite median total | DoltLite median total | Ratio | Median paired-ratio MAD | Result |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| int | 69 | 55 | 1h 12m 43s | 8.81s | 11.58s | 1.315× | 1.60% | **PASS** |
| textpk | 69 | 55 | 1h 34m 26s | 10.57s | 11.92s | 1.128× | 1.86% | **PASS** |
| blobpk | 69 | 55 | 1h 6m 34s | 6.70s | 7.54s | 1.126× | 2.74% | **FAIL** |
| compositepk | 69 | 55 | 1h 0m 39s | 6.57s | 7.43s | 1.131× | 2.11% | **PASS** |

The absolute ceiling is 2.5× per ordinary workload and 2.0× for a section average. Durable autocommit writes use 10.0× and 5.0× ceilings respectively.

<details>
<summary>int workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 25.42ms | 29.37ms | 1.155× | 2.05% | PASS |
| mem_reads | `oltp_range_select` | 10.87ms | 12.39ms | 1.140× | 1.93% | PASS |
| mem_reads | `oltp_sum_range` | 9.86ms | 12.15ms | 1.232× | 1.90% | PASS |
| mem_reads | `oltp_order_range` | 2.72ms | 3.07ms | 1.127× | 1.26% | PASS |
| mem_reads | `oltp_distinct_range` | 3.71ms | 4.17ms | 1.123× | 0.91% | PASS |
| mem_reads | `oltp_index_scan` | 4.03ms | 5.26ms | 1.306× | 1.35% | PASS |
| mem_reads | `select_random_points` | 11.28ms | 11.22ms | 0.995× | 2.48% | PASS |
| mem_reads | `select_random_ranges` | 3.14ms | 3.98ms | 1.266× | 1.79% | PASS |
| mem_reads | `covering_index_scan` | 4.16ms | 4.20ms | 1.011× | 1.65% | PASS |
| mem_reads | `groupby_scan` | 31.46ms | 36.32ms | 1.154× | 2.46% | PASS |
| mem_reads | `index_join` | 6.04ms | 7.91ms | 1.311× | 1.70% | PASS |
| mem_reads | `index_join_scan` | 3.47ms | 4.40ms | 1.268× | 2.65% | PASS |
| mem_reads | `types_table_scan` | 1.05s | 1.32s | 1.262× | 1.02% | PASS |
| mem_reads | `table_scan` | 1.16s | 1.46s | 1.260× | 1.10% | PASS |
| mem_reads | `oltp_read_only` | 108.31ms | 125.15ms | 1.156× | 1.26% | PASS |
| mem_writes | `oltp_bulk_insert` | 180.26ms | 253.97ms | 1.409× | 0.72% | PASS |
| mem_writes | `oltp_insert` | 15.31ms | 28.18ms | 1.840× | 0.62% | PASS |
| mem_writes | `oltp_update_index` | 50.66ms | 106.39ms | 2.100× | 1.24% | PASS |
| mem_writes | `oltp_update_non_index` | 35.05ms | 61.50ms | 1.755× | 2.04% | PASS |
| mem_writes | `oltp_delete_insert` | 44.73ms | 81.23ms | 1.816× | 1.39% | PASS |
| mem_writes | `oltp_write_only` | 22.17ms | 46.71ms | 2.107× | 1.09% | PASS |
| mem_writes | `types_delete_insert` | 25.66ms | 42.70ms | 1.664× | 2.63% | PASS |
| mem_writes | `oltp_read_write` | 70.18ms | 111.99ms | 1.596× | 2.17% | PASS |
| file_reads | `oltp_point_select` | 93.72ms | 52.98ms | 0.565× | 1.01% | PASS |
| file_reads | `oltp_range_select` | 18.03ms | 14.83ms | 0.822× | 1.85% | PASS |
| file_reads | `oltp_sum_range` | 17.41ms | 14.81ms | 0.851× | 1.52% | PASS |
| file_reads | `oltp_order_range` | 3.49ms | 3.37ms | 0.965× | 1.74% | PASS |
| file_reads | `oltp_distinct_range` | 4.52ms | 4.46ms | 0.989× | 1.56% | PASS |
| file_reads | `oltp_index_scan` | 11.16ms | 8.04ms | 0.720× | 1.48% | PASS |
| file_reads | `select_random_points` | 18.51ms | 13.67ms | 0.739× | 3.24% | PASS |
| file_reads | `select_random_ranges` | 10.08ms | 6.42ms | 0.637× | 1.50% | PASS |
| file_reads | `covering_index_scan` | 11.26ms | 6.89ms | 0.612× | 1.10% | PASS |
| file_reads | `groupby_scan` | 32.31ms | 36.92ms | 1.143× | 2.11% | PASS |
| file_reads | `index_join` | 10.02ms | 9.96ms | 0.995× | 1.59% | PASS |
| file_reads | `index_join_scan` | 4.41ms | 4.83ms | 1.094× | 1.98% | PASS |
| file_reads | `types_table_scan` | 1.04s | 1.35s | 1.298× | 0.63% | PASS |
| file_reads | `table_scan` | 1.18s | 1.46s | 1.242× | 1.38% | PASS |
| file_reads | `oltp_read_only` | 209.47ms | 160.06ms | 0.764× | 0.81% | PASS |
| file_writes | `oltp_bulk_insert` | 193.31ms | 273.26ms | 1.414× | 1.17% | PASS |
| file_writes | `oltp_insert` | 21.92ms | 34.77ms | 1.586× | 1.54% | PASS |
| file_writes | `oltp_update_index` | 77.55ms | 132.73ms | 1.712× | 1.90% | PASS |
| file_writes | `oltp_update_non_index` | 58.62ms | 85.05ms | 1.451× | 2.09% | PASS |
| file_writes | `oltp_delete_insert` | 68.29ms | 104.83ms | 1.535× | 1.44% | PASS |
| file_writes | `oltp_write_only` | 45.25ms | 64.55ms | 1.427× | 1.58% | PASS |
| file_writes | `types_delete_insert` | 40.89ms | 52.74ms | 1.290× | 2.28% | PASS |
| file_writes | `oltp_read_write` | 95.17ms | 129.85ms | 1.364× | 1.59% | PASS |
| ac_reads | `oltp_point_select` | 47.60ms | 52.74ms | 1.108× | 1.12% | PASS |
| ac_reads | `oltp_range_select` | 13.53ms | 14.86ms | 1.098× | 2.19% | PASS |
| ac_reads | `oltp_sum_range` | 12.68ms | 14.81ms | 1.169× | 1.79% | PASS |
| ac_reads | `oltp_order_range` | 3.09ms | 3.37ms | 1.092× | 1.60% | PASS |
| ac_reads | `oltp_distinct_range` | 4.04ms | 4.48ms | 1.107× | 1.09% | PASS |
| ac_reads | `oltp_index_scan` | 6.67ms | 8.06ms | 1.208× | 1.21% | PASS |
| ac_reads | `select_random_points` | 14.02ms | 13.67ms | 0.975× | 1.99% | PASS |
| ac_reads | `select_random_ranges` | 5.53ms | 6.43ms | 1.163× | 1.45% | PASS |
| ac_reads | `covering_index_scan` | 6.73ms | 6.93ms | 1.030× | 2.04% | PASS |
| ac_reads | `groupby_scan` | 31.76ms | 36.69ms | 1.155× | 1.63% | PASS |
| ac_reads | `index_join` | 7.70ms | 9.99ms | 1.298× | 1.55% | PASS |
| ac_reads | `index_join_scan` | 3.89ms | 4.80ms | 1.234× | 1.64% | PASS |
| ac_reads | `types_table_scan` | 1.04s | 1.35s | 1.299× | 0.54% | PASS |
| ac_reads | `table_scan` | 1.16s | 1.45s | 1.256× | 0.61% | PASS |
| ac_reads | `oltp_read_only` | 142.32ms | 160.98ms | 1.131× | 1.21% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 21.36ms | 63.38ms | 2.968× | 8.70% | PASS |
| ac_writes | `oltp_insert_ac` | 23.11ms | 80.52ms | 3.484× | 7.53% | PASS |
| ac_writes | `oltp_update_index_ac` | 25.03ms | 96.45ms | 3.854× | 5.53% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 21.50ms | 73.58ms | 3.423× | 6.72% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 22.74ms | 86.61ms | 3.809× | 6.24% | PASS |
| ac_writes | `oltp_write_only_ac` | 22.98ms | 83.67ms | 3.641× | 5.32% | PASS |
| ac_writes | `types_delete_insert_ac` | 20.70ms | 73.64ms | 3.557× | 8.10% | PASS |
| ac_writes | `oltp_read_write_ac` | 27.39ms | 90.33ms | 3.297× | 3.85% | PASS |

</details>

<details>
<summary>textpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 30.50ms | 37.94ms | 1.244× | 2.51% | PASS |
| mem_reads | `oltp_range_select` | 14.15ms | 14.60ms | 1.032× | 1.36% | PASS |
| mem_reads | `oltp_sum_range` | 12.20ms | 14.07ms | 1.153× | 1.73% | PASS |
| mem_reads | `oltp_order_range` | 3.13ms | 3.23ms | 1.033× | 1.56% | PASS |
| mem_reads | `oltp_distinct_range` | 4.10ms | 4.34ms | 1.057× | 1.05% | PASS |
| mem_reads | `oltp_index_scan` | 4.56ms | 6.28ms | 1.375× | 1.86% | PASS |
| mem_reads | `select_random_points` | 17.74ms | 20.90ms | 1.178× | 1.68% | PASS |
| mem_reads | `select_random_ranges` | 4.00ms | 5.28ms | 1.321× | 1.50% | PASS |
| mem_reads | `covering_index_scan` | 4.84ms | 4.76ms | 0.985× | 3.47% | PASS |
| mem_reads | `groupby_scan` | 33.56ms | 35.97ms | 1.072× | 2.43% | PASS |
| mem_reads | `index_join` | 6.89ms | 9.43ms | 1.369× | 2.00% | PASS |
| mem_reads | `index_join_scan` | 4.52ms | 5.34ms | 1.182× | 2.13% | PASS |
| mem_reads | `types_table_scan` | 1.12s | 1.26s | 1.118× | 1.39% | PASS |
| mem_reads | `table_scan` | 1.37s | 1.36s | 0.993× | 2.04% | PASS |
| mem_reads | `oltp_read_only` | 125.80ms | 140.09ms | 1.114× | 1.45% | PASS |
| mem_writes | `oltp_bulk_insert` | 231.80ms | 364.84ms | 1.574× | 0.78% | PASS |
| mem_writes | `oltp_insert` | 21.72ms | 40.86ms | 1.881× | 1.29% | PASS |
| mem_writes | `oltp_update_index` | 72.40ms | 140.40ms | 1.939× | 1.32% | PASS |
| mem_writes | `oltp_update_non_index` | 49.35ms | 91.67ms | 1.858× | 1.51% | PASS |
| mem_writes | `oltp_delete_insert` | 51.53ms | 109.84ms | 2.131× | 1.52% | PASS |
| mem_writes | `oltp_write_only` | 29.77ms | 65.89ms | 2.213× | 1.77% | PASS |
| mem_writes | `types_delete_insert` | 33.09ms | 59.44ms | 1.796× | 1.25% | PASS |
| mem_writes | `oltp_read_write` | 90.14ms | 146.52ms | 1.626× | 1.29% | PASS |
| file_reads | `oltp_point_select` | 100.64ms | 62.08ms | 0.617× | 1.26% | PASS |
| file_reads | `oltp_range_select` | 21.79ms | 17.21ms | 0.790× | 1.97% | PASS |
| file_reads | `oltp_sum_range` | 19.90ms | 16.85ms | 0.847× | 1.66% | PASS |
| file_reads | `oltp_order_range` | 3.96ms | 3.53ms | 0.890× | 2.02% | PASS |
| file_reads | `oltp_distinct_range` | 5.06ms | 4.68ms | 0.925× | 1.40% | PASS |
| file_reads | `oltp_index_scan` | 11.94ms | 8.95ms | 0.749× | 1.36% | PASS |
| file_reads | `select_random_points` | 26.40ms | 24.12ms | 0.914× | 1.70% | PASS |
| file_reads | `select_random_ranges` | 11.08ms | 7.70ms | 0.695× | 0.94% | PASS |
| file_reads | `covering_index_scan` | 12.50ms | 7.28ms | 0.582× | 2.99% | PASS |
| file_reads | `groupby_scan` | 34.69ms | 36.83ms | 1.062× | 2.42% | PASS |
| file_reads | `index_join` | 11.50ms | 11.33ms | 0.985× | 2.13% | PASS |
| file_reads | `index_join_scan` | 5.51ms | 5.93ms | 1.076× | 2.05% | PASS |
| file_reads | `types_table_scan` | 1.16s | 1.26s | 1.088× | 3.40% | PASS |
| file_reads | `table_scan` | 1.46s | 1.38s | 0.946× | 2.39% | PASS |
| file_reads | `oltp_read_only` | 233.64ms | 178.52ms | 0.764× | 0.95% | PASS |
| file_writes | `oltp_bulk_insert` | 249.61ms | 395.83ms | 1.586× | 0.98% | PASS |
| file_writes | `oltp_insert` | 51.45ms | 54.79ms | 1.065× | 19.79% | PASS |
| file_writes | `oltp_update_index` | 120.42ms | 180.83ms | 1.502× | 2.13% | PASS |
| file_writes | `oltp_update_non_index` | 96.06ms | 121.10ms | 1.261× | 13.14% | PASS |
| file_writes | `oltp_delete_insert` | 94.21ms | 141.02ms | 1.497× | 2.04% | PASS |
| file_writes | `oltp_write_only` | 91.27ms | 92.03ms | 1.008× | 11.05% | PASS |
| file_writes | `types_delete_insert` | 57.00ms | 78.82ms | 1.383× | 1.57% | PASS |
| file_writes | `oltp_read_write` | 142.96ms | 173.45ms | 1.213× | 7.07% | PASS |
| ac_reads | `oltp_point_select` | 53.52ms | 62.38ms | 1.166× | 1.34% | PASS |
| ac_reads | `oltp_range_select` | 17.53ms | 17.35ms | 0.990× | 1.66% | PASS |
| ac_reads | `oltp_sum_range` | 15.40ms | 16.94ms | 1.100× | 2.12% | PASS |
| ac_reads | `oltp_order_range` | 3.58ms | 3.55ms | 0.993× | 1.26% | PASS |
| ac_reads | `oltp_distinct_range` | 4.60ms | 4.70ms | 1.021× | 1.31% | PASS |
| ac_reads | `oltp_index_scan` | 7.45ms | 8.99ms | 1.207× | 1.79% | PASS |
| ac_reads | `select_random_points` | 21.59ms | 24.77ms | 1.147× | 2.55% | PASS |
| ac_reads | `select_random_ranges` | 6.57ms | 7.78ms | 1.185× | 0.96% | PASS |
| ac_reads | `covering_index_scan` | 8.27ms | 7.31ms | 0.884× | 1.50% | PASS |
| ac_reads | `groupby_scan` | 34.30ms | 36.61ms | 1.067× | 1.80% | PASS |
| ac_reads | `index_join` | 9.43ms | 11.45ms | 1.214× | 2.07% | PASS |
| ac_reads | `index_join_scan` | 5.13ms | 6.01ms | 1.171× | 2.00% | PASS |
| ac_reads | `types_table_scan` | 1.17s | 1.26s | 1.084× | 2.27% | PASS |
| ac_reads | `table_scan` | 1.48s | 1.38s | 0.932× | 2.19% | PASS |
| ac_reads | `oltp_read_only` | 167.89ms | 180.88ms | 1.077× | 1.63% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 22.31ms | 66.56ms | 2.984× | 7.78% | PASS |
| ac_writes | `oltp_insert_ac` | 25.93ms | 83.37ms | 3.216× | 6.84% | PASS |
| ac_writes | `oltp_update_index_ac` | 27.50ms | 99.00ms | 3.601× | 5.51% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 22.46ms | 78.06ms | 3.475× | 7.51% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 25.07ms | 88.86ms | 3.544× | 5.02% | PASS |
| ac_writes | `oltp_write_only_ac` | 25.61ms | 89.92ms | 3.511× | 6.03% | PASS |
| ac_writes | `types_delete_insert_ac` | 22.37ms | 80.97ms | 3.620× | 7.72% | PASS |
| ac_writes | `oltp_read_write_ac` | 31.82ms | 96.05ms | 3.018× | 6.58% | PASS |

</details>

<details>
<summary>blobpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 20.18ms | 22.72ms | 1.126× | 2.94% | PASS |
| mem_reads | `oltp_range_select` | 9.28ms | 8.87ms | 0.956× | 2.74% | PASS |
| mem_reads | `oltp_sum_range` | 9.28ms | 9.00ms | 0.970× | 2.84% | PASS |
| mem_reads | `oltp_order_range` | 2.08ms | 2.04ms | 0.978× | 1.71% | PASS |
| mem_reads | `oltp_distinct_range` | 2.61ms | 2.58ms | 0.987× | 1.46% | PASS |
| mem_reads | `oltp_index_scan` | 3.01ms | 4.39ms | 1.458× | 2.87% | PASS |
| mem_reads | `select_random_points` | 13.43ms | 14.92ms | 1.111× | 2.69% | PASS |
| mem_reads | `select_random_ranges` | 3.00ms | 3.51ms | 1.170× | 3.67% | PASS |
| mem_reads | `covering_index_scan` | 2.40ms | 3.24ms | 1.350× | 5.29% | PASS |
| mem_reads | `groupby_scan` | 21.29ms | 22.29ms | 1.047× | 1.41% | PASS |
| mem_reads | `index_join` | 4.65ms | 7.39ms | 1.588× | 5.86% | PASS |
| mem_reads | `index_join_scan` | 3.31ms | 4.47ms | 1.350× | 3.64% | PASS |
| mem_reads | `types_table_scan` | 684.83ms | 735.30ms | 1.074× | 2.33% | PASS |
| mem_reads | `table_scan` | 868.33ms | 859.26ms | 0.990× | 5.73% | PASS |
| mem_reads | `oltp_read_only` | 77.44ms | 77.19ms | 0.997× | 3.23% | PASS |
| mem_writes | `oltp_bulk_insert` | 135.89ms | 205.88ms | 1.515× | 1.44% | PASS |
| mem_writes | `oltp_insert` | 11.48ms | 25.98ms | 2.263× | 1.19% | PASS |
| mem_writes | `oltp_update_index` | 43.41ms | 92.53ms | 2.132× | 3.08% | PASS |
| mem_writes | `oltp_update_non_index` | 29.61ms | 56.82ms | 1.919× | 1.34% | PASS |
| mem_writes | `oltp_delete_insert` | 29.61ms | 68.09ms | 2.300× | 2.50% | PASS |
| mem_writes | `oltp_write_only` | 17.35ms | 43.22ms | 2.491× | 2.02% | PASS |
| mem_writes | `types_delete_insert` | 20.83ms | 37.10ms | 1.781× | 2.83% | PASS |
| mem_writes | `oltp_read_write` | 45.90ms | 81.18ms | 1.769× | 2.67% | PASS |
| file_reads | `oltp_point_select` | 71.33ms | 39.75ms | 0.557× | 1.44% | PASS |
| file_reads | `oltp_range_select` | 14.19ms | 10.20ms | 0.719× | 2.10% | PASS |
| file_reads | `oltp_sum_range` | 13.62ms | 10.06ms | 0.738× | 1.76% | PASS |
| file_reads | `oltp_order_range` | 2.59ms | 2.17ms | 0.839× | 1.43% | PASS |
| file_reads | `oltp_distinct_range` | 3.12ms | 2.71ms | 0.870× | 1.64% | PASS |
| file_reads | `oltp_index_scan` | 9.09ms | 6.39ms | 0.703× | 1.44% | PASS |
| file_reads | `select_random_points` | 20.18ms | 16.68ms | 0.826× | 2.71% | PASS |
| file_reads | `select_random_ranges` | 8.09ms | 5.16ms | 0.638× | 1.44% | PASS |
| file_reads | `covering_index_scan` | 8.69ms | 4.95ms | 0.569× | 2.73% | PASS |
| file_reads | `groupby_scan` | 21.78ms | 22.56ms | 1.036× | 1.98% | PASS |
| file_reads | `index_join` | 8.03ms | 7.64ms | 0.951× | 1.99% | PASS |
| file_reads | `index_join_scan` | 3.85ms | 4.49ms | 1.167× | 2.74% | PASS |
| file_reads | `types_table_scan` | 681.45ms | 730.98ms | 1.073× | 1.75% | PASS |
| file_reads | `table_scan` | 839.93ms | 834.16ms | 0.993× | 4.23% | PASS |
| file_reads | `oltp_read_only` | 153.52ms | 103.16ms | 0.672× | 1.43% | PASS |
| file_writes | `oltp_bulk_insert` | 186.94ms | 278.75ms | 1.491× | 4.23% | PASS |
| file_writes | `oltp_insert` | 31.71ms | 53.14ms | 1.676× | 5.92% | PASS |
| file_writes | `oltp_update_index` | 161.34ms | 171.96ms | 1.066× | 4.08% | PASS |
| file_writes | `oltp_update_non_index` | 121.48ms | 125.47ms | 1.033× | 4.84% | PASS |
| file_writes | `oltp_delete_insert` | 131.07ms | 139.29ms | 1.063× | 1.09% | PASS |
| file_writes | `oltp_write_only` | 96.62ms | 98.85ms | 1.023× | 3.47% | PASS |
| file_writes | `types_delete_insert` | 80.10ms | 79.24ms | 0.989× | 9.06% | PASS |
| file_writes | `oltp_read_write` | 137.62ms | 146.45ms | 1.064× | 4.53% | PASS |
| ac_reads | `oltp_point_select` | 35.13ms | 38.80ms | 1.104× | 2.29% | PASS |
| ac_reads | `oltp_range_select` | 9.92ms | 9.97ms | 1.005× | 3.30% | PASS |
| ac_reads | `oltp_sum_range` | 10.10ms | 10.01ms | 0.991× | 3.01% | PASS |
| ac_reads | `oltp_order_range` | 2.31ms | 2.18ms | 0.942× | 1.65% | PASS |
| ac_reads | `oltp_distinct_range` | 2.83ms | 2.70ms | 0.954× | 1.43% | PASS |
| ac_reads | `oltp_index_scan` | 5.21ms | 5.93ms | 1.138× | 7.10% | PASS |
| ac_reads | `select_random_points` | 13.89ms | 14.43ms | 1.039× | 3.53% | PASS |
| ac_reads | `select_random_ranges` | 4.67ms | 5.14ms | 1.101× | 3.51% | PASS |
| ac_reads | `covering_index_scan` | 5.15ms | 4.91ms | 0.953× | 10.49% | PASS |
| ac_reads | `groupby_scan` | 20.70ms | 21.96ms | 1.061× | 1.23% | PASS |
| ac_reads | `index_join` | 6.23ms | 7.46ms | 1.198× | 3.05% | PASS |
| ac_reads | `index_join_scan` | 3.55ms | 4.45ms | 1.252× | 1.71% | PASS |
| ac_reads | `types_table_scan` | 681.94ms | 730.97ms | 1.072× | 1.44% | PASS |
| ac_reads | `table_scan` | 774.55ms | 801.73ms | 1.035× | 1.54% | PASS |
| ac_reads | `oltp_read_only` | 87.73ms | 96.02ms | 1.094× | 1.26% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 18.72ms | 50.54ms | 2.700× | 5.53% | PASS |
| ac_writes | `oltp_insert_ac` | 22.69ms | 66.33ms | 2.923× | 5.34% | PASS |
| ac_writes | `oltp_update_index_ac` | 24.23ms | 71.32ms | 2.944× | 3.41% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 18.65ms | 56.42ms | 3.026× | 2.65% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 21.09ms | 65.11ms | 3.087× | 3.63% | PASS |
| ac_writes | `oltp_write_only_ac` | 21.42ms | 64.81ms | 3.025× | 5.08% | PASS |
| ac_writes | `types_delete_insert_ac` | 18.38ms | 58.91ms | 3.206× | 4.41% | PASS |
| ac_writes | `oltp_read_write_ac` | 23.52ms | 68.92ms | 2.931× | 3.56% | PASS |

</details>

<details>
<summary>compositepk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 19.72ms | 22.64ms | 1.148× | 2.29% | PASS |
| mem_reads | `oltp_range_select` | 10.69ms | 11.34ms | 1.061× | 3.08% | PASS |
| mem_reads | `oltp_sum_range` | 10.33ms | 11.35ms | 1.098× | 2.04% | PASS |
| mem_reads | `oltp_order_range` | 2.21ms | 2.26ms | 1.024× | 1.71% | PASS |
| mem_reads | `oltp_distinct_range` | 2.77ms | 2.78ms | 1.006× | 1.47% | PASS |
| mem_reads | `oltp_index_scan` | 2.91ms | 3.75ms | 1.286× | 2.69% | PASS |
| mem_reads | `select_random_points` | 16.77ms | 19.52ms | 1.164× | 1.55% | PASS |
| mem_reads | `select_random_ranges` | 4.62ms | 5.13ms | 1.111× | 1.34% | PASS |
| mem_reads | `covering_index_scan` | 2.32ms | 2.45ms | 1.052× | 2.33% | PASS |
| mem_reads | `groupby_scan` | 21.64ms | 22.23ms | 1.027× | 1.72% | PASS |
| mem_reads | `index_join` | 4.95ms | 6.37ms | 1.288× | 2.73% | PASS |
| mem_reads | `index_join_scan` | 3.02ms | 4.56ms | 1.508× | 2.54% | PASS |
| mem_reads | `types_table_scan` | 715.12ms | 751.79ms | 1.051× | 1.98% | PASS |
| mem_reads | `table_scan` | 770.74ms | 809.26ms | 1.050× | 1.81% | PASS |
| mem_reads | `oltp_read_only` | 77.91ms | 84.69ms | 1.087× | 1.11% | PASS |
| mem_writes | `oltp_bulk_insert` | 138.08ms | 199.71ms | 1.446× | 0.94% | PASS |
| mem_writes | `oltp_insert` | 10.74ms | 22.46ms | 2.092× | 1.15% | PASS |
| mem_writes | `oltp_update_index` | 40.05ms | 75.94ms | 1.896× | 1.98% | PASS |
| mem_writes | `oltp_update_non_index` | 31.44ms | 56.30ms | 1.790× | 1.57% | PASS |
| mem_writes | `oltp_delete_insert` | 29.08ms | 60.92ms | 2.095× | 1.31% | PASS |
| mem_writes | `oltp_write_only` | 16.59ms | 39.81ms | 2.399× | 1.82% | PASS |
| mem_writes | `types_delete_insert` | 20.10ms | 34.69ms | 1.726× | 1.97% | PASS |
| mem_writes | `oltp_read_write` | 54.11ms | 85.55ms | 1.581× | 1.90% | PASS |
| file_reads | `oltp_point_select` | 70.45ms | 40.09ms | 0.569× | 1.69% | PASS |
| file_reads | `oltp_range_select` | 16.28ms | 13.03ms | 0.800× | 1.81% | PASS |
| file_reads | `oltp_sum_range` | 15.49ms | 12.67ms | 0.818× | 1.09% | PASS |
| file_reads | `oltp_order_range` | 2.81ms | 2.42ms | 0.860× | 1.60% | PASS |
| file_reads | `oltp_distinct_range` | 3.31ms | 2.89ms | 0.872× | 0.99% | PASS |
| file_reads | `oltp_index_scan` | 8.34ms | 5.69ms | 0.682× | 2.25% | PASS |
| file_reads | `select_random_points` | 22.44ms | 20.14ms | 0.897× | 2.14% | PASS |
| file_reads | `select_random_ranges` | 9.89ms | 6.90ms | 0.698× | 1.00% | PASS |
| file_reads | `covering_index_scan` | 8.14ms | 4.91ms | 0.603× | 1.55% | PASS |
| file_reads | `groupby_scan` | 22.40ms | 22.64ms | 1.010× | 1.10% | PASS |
| file_reads | `index_join` | 8.03ms | 7.79ms | 0.970× | 4.14% | PASS |
| file_reads | `index_join_scan` | 3.41ms | 4.20ms | 1.233× | 4.37% | PASS |
| file_reads | `types_table_scan` | 678.83ms | 723.53ms | 1.066× | 1.10% | PASS |
| file_reads | `table_scan` | 765.72ms | 806.92ms | 1.054× | 1.02% | PASS |
| file_reads | `oltp_read_only` | 151.32ms | 110.06ms | 0.727× | 1.20% | PASS |
| file_writes | `oltp_bulk_insert` | 189.05ms | 257.71ms | 1.363× | 3.09% | PASS |
| file_writes | `oltp_insert` | 19.38ms | 38.01ms | 1.962× | 2.41% | PASS |
| file_writes | `oltp_update_index` | 140.37ms | 148.74ms | 1.060× | 3.66% | PASS |
| file_writes | `oltp_update_non_index` | 120.06ms | 108.48ms | 0.904× | 1.56% | PASS |
| file_writes | `oltp_delete_insert` | 120.21ms | 118.65ms | 0.987× | 1.97% | PASS |
| file_writes | `oltp_write_only` | 82.15ms | 95.72ms | 1.165× | 4.95% | PASS |
| file_writes | `types_delete_insert` | 70.59ms | 70.85ms | 1.004× | 9.83% | PASS |
| file_writes | `oltp_read_write` | 127.47ms | 138.01ms | 1.083× | 5.50% | PASS |
| ac_reads | `oltp_point_select` | 36.64ms | 40.64ms | 1.109× | 2.37% | PASS |
| ac_reads | `oltp_range_select` | 12.71ms | 12.97ms | 1.021× | 2.11% | PASS |
| ac_reads | `oltp_sum_range` | 12.03ms | 12.81ms | 1.065× | 2.33% | PASS |
| ac_reads | `oltp_order_range` | 2.42ms | 2.42ms | 1.000× | 2.59% | PASS |
| ac_reads | `oltp_distinct_range` | 2.97ms | 2.90ms | 0.975× | 1.90% | PASS |
| ac_reads | `oltp_index_scan` | 4.76ms | 5.67ms | 1.191× | 4.37% | PASS |
| ac_reads | `select_random_points` | 17.73ms | 19.59ms | 1.105× | 2.79% | PASS |
| ac_reads | `select_random_ranges` | 6.49ms | 6.93ms | 1.068× | 2.00% | PASS |
| ac_reads | `covering_index_scan` | 4.80ms | 5.01ms | 1.042× | 2.58% | PASS |
| ac_reads | `groupby_scan` | 22.41ms | 23.00ms | 1.026× | 1.71% | PASS |
| ac_reads | `index_join` | 6.26ms | 7.81ms | 1.247× | 5.35% | PASS |
| ac_reads | `index_join_scan` | 3.16ms | 4.30ms | 1.360× | 4.60% | PASS |
| ac_reads | `types_table_scan` | 681.20ms | 727.30ms | 1.068× | 1.29% | PASS |
| ac_reads | `table_scan` | 783.49ms | 809.77ms | 1.034× | 3.57% | PASS |
| ac_reads | `oltp_read_only` | 120.20ms | 121.50ms | 1.011× | 2.33% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 21.65ms | 53.18ms | 2.456× | 2.94% | PASS |
| ac_writes | `oltp_insert_ac` | 25.31ms | 71.14ms | 2.811× | 4.46% | PASS |
| ac_writes | `oltp_update_index_ac` | 27.00ms | 77.50ms | 2.870× | 4.60% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 20.98ms | 62.10ms | 2.960× | 6.07% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 23.98ms | 69.09ms | 2.881× | 3.76% | PASS |
| ac_writes | `oltp_write_only_ac` | 24.63ms | 69.28ms | 2.813× | 4.77% | PASS |
| ac_writes | `types_delete_insert_ac` | 24.69ms | 58.43ms | 2.367× | 7.03% | PASS |
| ac_writes | `oltp_read_write_ac` | 26.76ms | 73.85ms | 2.760× | 3.62% | PASS |

</details>

## Version-control latency

Wall time: 1m 54s. Samples per benchmark: 101.

| Benchmark | Median | Ceiling | Ceiling used | MAD | Result |
|---|---:|---:|---:|---:|---|
| `status_clean_many_tables` | 63.22ms | 200.00ms | 31.6% | 0.85% | PASS |
| `status_dirty_many_tables` | 66.02ms | 200.00ms | 33.0% | 0.61% | PASS |
| `diff_regular_working_one_table` | 59.39ms | 150.00ms | 39.6% | 0.70% | PASS |
| `diff_regular_working_many_tables` | 70.30ms | 200.00ms | 35.2% | 0.65% | PASS |
| `diff_stat_working_many_tables` | 70.31ms | 200.00ms | 35.2% | 0.54% | PASS |
| `diff_schema_working_many_tables` | 71.27ms | 200.00ms | 35.6% | 0.71% | PASS |
| `branch_list_many_branches` | 17.16ms | 100.00ms | 17.2% | 1.43% | PASS |
| `branch_create_delete` | 19.85ms | 100.00ms | 19.8% | 1.15% | PASS |
| `checkout_branch_clean` | 94.20ms | 200.00ms | 47.1% | 0.52% | PASS |
| `merge_data_no_conflicts` | 32.90ms | 150.00ms | 21.9% | 1.40% | PASS |
| `merge_schema_no_conflicts` | 18.12ms | 100.00ms | 18.1% | 1.66% | PASS |
| `merge_data_conflicts` | 76.47ms | 250.00ms | 30.6% | 0.66% | PASS |
| `merge_data_conflicts_with_resolve` | 76.40ms | 250.00ms | 30.6% | 0.65% | PASS |

Version-control ceiling result: **PASS**.

## Reproducing

The workload definitions live in `test/sysbench_compare*.sh` and `test/vc_perf_ceiling.sh`. The nightly workflow retains the complete raw samples and generated reports as Actions artifacts for 30 days.
