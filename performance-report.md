# DoltLite Performance Report

> Nightly result: **PASS**
>
> Generated: 2026-11-26 20:52 UTC
>
> Commit: [`c741ef549a0c986248e405c3eee0625ff3b55613`](https://github.com/dolthub/doltlite/commit/c741ef549a0c986248e405c3eee0625ff3b55613)
>
> Runner: ubuntu26 20261116.202.1
>
> [GitHub Actions run](https://github.com/mannyrivera2010/doltlite/actions/runs/45882091608)

This report compares optimized DoltLite against stock SQLite on the same GitHub-hosted runner. Baseline and candidate execution order alternates on each repetition. Reported timings are medians; MAD is the median absolute deviation and describes run-to-run noise.

## SQL workload summary

| Key shape | Workloads | Samples/workload | Wall time | SQLite median total | DoltLite median total | Ratio | Median paired-ratio MAD | Result |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| int | 69 | 55 | 53m 44s | 6.29s | 7.19s | 1.145× | 2.60% | **PASS** |
| textpk | 69 | 55 | 1h 35m 46s | 11.74s | 12.11s | 1.031× | 1.89% | **PASS** |
| blobpk | 69 | 55 | 1h 6m 42s | 6.61s | 7.53s | 1.139× | 2.27% | **PASS** |
| compositepk | 69 | 55 | 1h 16m 9s | 8.25s | 9.53s | 1.156× | 0.77% | **PASS** |

The absolute ceiling is 2.5× per ordinary workload and 2.0× for a section average. Durable autocommit writes use 10.0× and 5.0× ceilings respectively.

<details>
<summary>int workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 17.17ms | 17.77ms | 1.035× | 1.51% | PASS |
| mem_reads | `oltp_range_select` | 6.55ms | 7.21ms | 1.100× | 1.62% | PASS |
| mem_reads | `oltp_sum_range` | 6.20ms | 7.31ms | 1.179× | 1.34% | PASS |
| mem_reads | `oltp_order_range` | 1.74ms | 1.82ms | 1.048× | 1.69% | PASS |
| mem_reads | `oltp_distinct_range` | 2.26ms | 2.38ms | 1.053× | 1.24% | PASS |
| mem_reads | `oltp_index_scan` | 2.69ms | 3.39ms | 1.258× | 2.06% | PASS |
| mem_reads | `select_random_points` | 10.02ms | 9.10ms | 0.908× | 3.52% | PASS |
| mem_reads | `select_random_ranges` | 2.23ms | 2.58ms | 1.155× | 2.60% | PASS |
| mem_reads | `covering_index_scan` | 2.33ms | 2.53ms | 1.087× | 3.46% | PASS |
| mem_reads | `groupby_scan` | 18.98ms | 20.85ms | 1.098× | 1.67% | PASS |
| mem_reads | `index_join` | 3.81ms | 5.11ms | 1.340× | 3.58% | PASS |
| mem_reads | `index_join_scan` | 2.63ms | 3.87ms | 1.473× | 4.36% | PASS |
| mem_reads | `types_table_scan` | 695.73ms | 753.37ms | 1.083× | 2.18% | PASS |
| mem_reads | `table_scan` | 807.96ms | 866.31ms | 1.072× | 2.39% | PASS |
| mem_reads | `oltp_read_only` | 63.22ms | 68.72ms | 1.087× | 2.64% | PASS |
| mem_writes | `oltp_bulk_insert` | 109.04ms | 153.05ms | 1.404× | 2.21% | PASS |
| mem_writes | `oltp_insert` | 9.39ms | 18.10ms | 1.926× | 2.19% | PASS |
| mem_writes | `oltp_update_index` | 33.35ms | 74.00ms | 2.219× | 1.63% | PASS |
| mem_writes | `oltp_update_non_index` | 23.51ms | 41.91ms | 1.783× | 2.82% | PASS |
| mem_writes | `oltp_delete_insert` | 28.44ms | 54.34ms | 1.911× | 3.43% | PASS |
| mem_writes | `oltp_write_only` | 14.42ms | 32.11ms | 2.227× | 2.34% | PASS |
| mem_writes | `types_delete_insert` | 17.22ms | 28.47ms | 1.653× | 2.99% | PASS |
| mem_writes | `oltp_read_write` | 39.40ms | 65.40ms | 1.660× | 1.72% | PASS |
| file_reads | `oltp_point_select` | 71.18ms | 36.58ms | 0.514× | 1.31% | PASS |
| file_reads | `oltp_range_select` | 12.31ms | 9.21ms | 0.749× | 2.15% | PASS |
| file_reads | `oltp_sum_range` | 11.82ms | 9.39ms | 0.794× | 1.75% | PASS |
| file_reads | `oltp_order_range` | 2.36ms | 2.05ms | 0.871× | 2.40% | PASS |
| file_reads | `oltp_distinct_range` | 2.91ms | 2.61ms | 0.898× | 1.85% | PASS |
| file_reads | `oltp_index_scan` | 8.50ms | 5.20ms | 0.611× | 4.50% | PASS |
| file_reads | `select_random_points` | 15.39ms | 10.42ms | 0.677× | 2.26% | PASS |
| file_reads | `select_random_ranges` | 7.76ms | 4.47ms | 0.576× | 1.49% | PASS |
| file_reads | `covering_index_scan` | 8.21ms | 4.57ms | 0.557× | 4.44% | PASS |
| file_reads | `groupby_scan` | 19.26ms | 20.70ms | 1.074× | 1.99% | PASS |
| file_reads | `index_join` | 7.04ms | 6.24ms | 0.887× | 5.93% | PASS |
| file_reads | `index_join_scan` | 3.29ms | 4.06ms | 1.232× | 4.30% | PASS |
| file_reads | `types_table_scan` | 701.80ms | 772.07ms | 1.100× | 1.32% | PASS |
| file_reads | `table_scan` | 788.49ms | 846.70ms | 1.074× | 1.37% | PASS |
| file_reads | `oltp_read_only` | 134.99ms | 91.92ms | 0.681× | 0.71% | PASS |
| file_writes | `oltp_bulk_insert` | 147.55ms | 203.32ms | 1.378× | 2.72% | PASS |
| file_writes | `oltp_insert` | 19.89ms | 27.90ms | 1.403× | 1.21% | PASS |
| file_writes | `oltp_update_index` | 121.77ms | 132.37ms | 1.087× | 4.29% | PASS |
| file_writes | `oltp_update_non_index` | 101.11ms | 88.91ms | 0.879× | 4.54% | PASS |
| file_writes | `oltp_delete_insert` | 104.72ms | 108.43ms | 1.035× | 3.54% | PASS |
| file_writes | `oltp_write_only` | 71.58ms | 73.43ms | 1.026× | 5.39% | PASS |
| file_writes | `types_delete_insert` | 60.82ms | 49.90ms | 0.820× | 3.00% | PASS |
| file_writes | `oltp_read_write` | 101.28ms | 108.77ms | 1.074× | 4.56% | PASS |
| ac_reads | `oltp_point_select` | 33.71ms | 36.42ms | 1.080× | 1.64% | PASS |
| ac_reads | `oltp_range_select` | 8.23ms | 9.05ms | 1.100× | 2.92% | PASS |
| ac_reads | `oltp_sum_range` | 8.11ms | 9.27ms | 1.144× | 3.19% | PASS |
| ac_reads | `oltp_order_range` | 1.93ms | 2.01ms | 1.043× | 2.60% | PASS |
| ac_reads | `oltp_distinct_range` | 2.51ms | 2.61ms | 1.039× | 2.40% | PASS |
| ac_reads | `oltp_index_scan` | 4.48ms | 5.22ms | 1.166× | 2.90% | PASS |
| ac_reads | `select_random_points` | 11.79ms | 10.70ms | 0.908× | 4.28% | PASS |
| ac_reads | `select_random_ranges` | 4.24ms | 4.55ms | 1.074× | 2.38% | PASS |
| ac_reads | `covering_index_scan` | 4.85ms | 5.00ms | 1.030× | 1.78% | PASS |
| ac_reads | `groupby_scan` | 19.64ms | 21.40ms | 1.090× | 1.48% | PASS |
| ac_reads | `index_join` | 5.57ms | 7.24ms | 1.300× | 3.42% | PASS |
| ac_reads | `index_join_scan` | 2.95ms | 4.09ms | 1.386× | 4.55% | PASS |
| ac_reads | `types_table_scan` | 704.99ms | 773.33ms | 1.097× | 1.82% | PASS |
| ac_reads | `table_scan` | 775.80ms | 824.34ms | 1.063× | 1.91% | PASS |
| ac_reads | `oltp_read_only` | 80.09ms | 87.82ms | 1.097× | 1.64% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 21.39ms | 57.36ms | 2.681× | 4.71% | PASS |
| ac_writes | `oltp_insert_ac` | 22.75ms | 67.59ms | 2.970× | 5.12% | PASS |
| ac_writes | `oltp_update_index_ac` | 23.07ms | 74.50ms | 3.230× | 4.63% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 20.11ms | 59.85ms | 2.977× | 4.57% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 21.07ms | 68.07ms | 3.231× | 4.47% | PASS |
| ac_writes | `oltp_write_only_ac` | 21.77ms | 67.12ms | 3.082× | 5.86% | PASS |
| ac_writes | `types_delete_insert_ac` | 19.67ms | 64.97ms | 3.303× | 4.98% | PASS |
| ac_writes | `oltp_read_write_ac` | 24.91ms | 73.27ms | 2.942× | 5.63% | PASS |

</details>

<details>
<summary>textpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 29.74ms | 34.60ms | 1.163× | 1.64% | PASS |
| mem_reads | `oltp_range_select` | 15.81ms | 14.12ms | 0.893× | 3.91% | PASS |
| mem_reads | `oltp_sum_range` | 14.03ms | 14.20ms | 1.012× | 1.99% | PASS |
| mem_reads | `oltp_order_range` | 3.24ms | 3.21ms | 0.991× | 1.54% | PASS |
| mem_reads | `oltp_distinct_range` | 4.24ms | 4.25ms | 1.002× | 1.23% | PASS |
| mem_reads | `oltp_index_scan` | 4.49ms | 5.86ms | 1.305× | 1.34% | PASS |
| mem_reads | `select_random_points` | 17.63ms | 20.34ms | 1.154× | 3.04% | PASS |
| mem_reads | `select_random_ranges` | 4.13ms | 5.26ms | 1.273× | 1.53% | PASS |
| mem_reads | `covering_index_scan` | 4.74ms | 4.41ms | 0.930× | 1.02% | PASS |
| mem_reads | `groupby_scan` | 34.41ms | 34.87ms | 1.013× | 0.68% | PASS |
| mem_reads | `index_join` | 7.06ms | 9.29ms | 1.316× | 3.17% | PASS |
| mem_reads | `index_join_scan` | 5.11ms | 6.14ms | 1.203× | 5.60% | PASS |
| mem_reads | `types_table_scan` | 1.38s | 1.32s | 0.959× | 2.23% | PASS |
| mem_reads | `table_scan` | 1.74s | 1.43s | 0.821× | 2.60% | PASS |
| mem_reads | `oltp_read_only` | 127.76ms | 132.21ms | 1.035× | 2.35% | PASS |
| mem_writes | `oltp_bulk_insert` | 227.87ms | 349.46ms | 1.534× | 0.62% | PASS |
| mem_writes | `oltp_insert` | 24.27ms | 42.92ms | 1.769× | 1.77% | PASS |
| mem_writes | `oltp_update_index` | 81.59ms | 153.38ms | 1.880× | 2.26% | PASS |
| mem_writes | `oltp_update_non_index` | 53.12ms | 96.57ms | 1.818× | 1.37% | PASS |
| mem_writes | `oltp_delete_insert` | 56.18ms | 116.97ms | 2.082× | 1.60% | PASS |
| mem_writes | `oltp_write_only` | 32.66ms | 72.15ms | 2.209× | 2.15% | PASS |
| mem_writes | `types_delete_insert` | 35.08ms | 61.80ms | 1.762× | 1.53% | PASS |
| mem_writes | `oltp_read_write` | 97.66ms | 147.57ms | 1.511× | 1.31% | PASS |
| file_reads | `oltp_point_select` | 119.59ms | 65.13ms | 0.545× | 1.29% | PASS |
| file_reads | `oltp_range_select` | 25.75ms | 17.38ms | 0.675× | 2.59% | PASS |
| file_reads | `oltp_sum_range` | 24.13ms | 17.86ms | 0.740× | 2.86% | PASS |
| file_reads | `oltp_order_range` | 4.54ms | 3.82ms | 0.842× | 1.23% | PASS |
| file_reads | `oltp_distinct_range` | 5.64ms | 4.92ms | 0.872× | 1.06% | PASS |
| file_reads | `oltp_index_scan` | 15.00ms | 9.91ms | 0.660× | 1.34% | PASS |
| file_reads | `select_random_points` | 30.13ms | 25.34ms | 0.841× | 4.15% | PASS |
| file_reads | `select_random_ranges` | 13.14ms | 8.40ms | 0.639× | 1.42% | PASS |
| file_reads | `covering_index_scan` | 15.15ms | 7.90ms | 0.522× | 2.92% | PASS |
| file_reads | `groupby_scan` | 35.97ms | 35.48ms | 0.986× | 0.92% | PASS |
| file_reads | `index_join` | 12.52ms | 11.50ms | 0.919× | 2.24% | PASS |
| file_reads | `index_join_scan` | 6.13ms | 6.46ms | 1.053× | 3.40% | PASS |
| file_reads | `types_table_scan` | 1.15s | 1.27s | 1.101× | 1.06% | PASS |
| file_reads | `table_scan` | 1.75s | 1.44s | 0.822× | 1.60% | PASS |
| file_reads | `oltp_read_only` | 259.99ms | 177.55ms | 0.683× | 0.95% | PASS |
| file_writes | `oltp_bulk_insert` | 248.95ms | 384.40ms | 1.544× | 0.84% | PASS |
| file_writes | `oltp_insert` | 50.70ms | 56.53ms | 1.115× | 20.57% | PASS |
| file_writes | `oltp_update_index` | 122.51ms | 187.85ms | 1.533× | 1.68% | PASS |
| file_writes | `oltp_update_non_index` | 115.39ms | 124.23ms | 1.077× | 14.04% | PASS |
| file_writes | `oltp_delete_insert` | 94.24ms | 145.49ms | 1.544× | 1.66% | PASS |
| file_writes | `oltp_write_only` | 84.54ms | 96.12ms | 1.137× | 9.19% | PASS |
| file_writes | `types_delete_insert` | 57.54ms | 79.84ms | 1.387× | 1.68% | PASS |
| file_writes | `oltp_read_write` | 163.87ms | 175.71ms | 1.072× | 6.92% | PASS |
| ac_reads | `oltp_point_select` | 57.57ms | 65.27ms | 1.134× | 0.78% | PASS |
| ac_reads | `oltp_range_select` | 18.73ms | 17.06ms | 0.910× | 2.27% | PASS |
| ac_reads | `oltp_sum_range` | 16.24ms | 16.79ms | 1.034× | 1.21% | PASS |
| ac_reads | `oltp_order_range` | 3.66ms | 3.57ms | 0.976× | 1.51% | PASS |
| ac_reads | `oltp_distinct_range` | 4.84ms | 4.83ms | 0.998× | 0.97% | PASS |
| ac_reads | `oltp_index_scan` | 7.91ms | 9.23ms | 1.167× | 0.83% | PASS |
| ac_reads | `select_random_points` | 21.59ms | 23.50ms | 1.088× | 1.38% | PASS |
| ac_reads | `select_random_ranges` | 7.00ms | 8.28ms | 1.183× | 0.64% | PASS |
| ac_reads | `covering_index_scan` | 8.82ms | 7.71ms | 0.874× | 1.89% | PASS |
| ac_reads | `groupby_scan` | 35.33ms | 35.54ms | 1.006× | 0.78% | PASS |
| ac_reads | `index_join` | 9.86ms | 11.54ms | 1.170× | 2.46% | PASS |
| ac_reads | `index_join_scan` | 6.06ms | 6.80ms | 1.122× | 3.85% | PASS |
| ac_reads | `types_table_scan` | 1.35s | 1.31s | 0.970× | 3.99% | PASS |
| ac_reads | `table_scan` | 1.46s | 1.37s | 0.943× | 6.33% | PASS |
| ac_reads | `oltp_read_only` | 166.94ms | 174.95ms | 1.048× | 2.15% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 16.75ms | 54.32ms | 3.242× | 5.64% | PASS |
| ac_writes | `oltp_insert_ac` | 18.67ms | 70.06ms | 3.753× | 3.70% | PASS |
| ac_writes | `oltp_update_index_ac` | 21.23ms | 91.03ms | 4.289× | 4.54% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 17.26ms | 69.13ms | 4.006× | 6.30% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 19.13ms | 80.72ms | 4.219× | 5.81% | PASS |
| ac_writes | `oltp_write_only_ac` | 19.85ms | 83.70ms | 4.216× | 6.83% | PASS |
| ac_writes | `types_delete_insert_ac` | 15.88ms | 67.28ms | 4.238× | 5.44% | PASS |
| ac_writes | `oltp_read_write_ac` | 25.49ms | 85.02ms | 3.336× | 5.81% | PASS |

</details>

<details>
<summary>blobpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 16.45ms | 20.36ms | 1.238× | 3.98% | PASS |
| mem_reads | `oltp_range_select` | 8.29ms | 8.18ms | 0.987× | 4.28% | PASS |
| mem_reads | `oltp_sum_range` | 8.49ms | 8.46ms | 0.997× | 3.35% | PASS |
| mem_reads | `oltp_order_range` | 1.98ms | 1.97ms | 0.995× | 2.20% | PASS |
| mem_reads | `oltp_distinct_range` | 2.52ms | 2.47ms | 0.978× | 1.39% | PASS |
| mem_reads | `oltp_index_scan` | 2.90ms | 4.06ms | 1.400× | 2.90% | PASS |
| mem_reads | `select_random_points` | 11.81ms | 13.38ms | 1.132× | 6.10% | PASS |
| mem_reads | `select_random_ranges` | 2.88ms | 3.40ms | 1.181× | 2.85% | PASS |
| mem_reads | `covering_index_scan` | 2.31ms | 2.56ms | 1.109× | 4.17% | PASS |
| mem_reads | `groupby_scan` | 20.76ms | 20.39ms | 0.983× | 1.50% | PASS |
| mem_reads | `index_join` | 4.29ms | 6.08ms | 1.419× | 7.74% | PASS |
| mem_reads | `index_join_scan` | 3.38ms | 4.67ms | 1.380× | 4.73% | PASS |
| mem_reads | `types_table_scan` | 695.95ms | 731.57ms | 1.051× | 1.01% | PASS |
| mem_reads | `table_scan` | 823.72ms | 848.49ms | 1.030× | 3.21% | PASS |
| mem_reads | `oltp_read_only` | 64.69ms | 71.80ms | 1.110× | 2.91% | PASS |
| mem_writes | `oltp_bulk_insert` | 133.58ms | 201.64ms | 1.509× | 0.91% | PASS |
| mem_writes | `oltp_insert` | 11.93ms | 26.29ms | 2.203× | 1.66% | PASS |
| mem_writes | `oltp_update_index` | 53.22ms | 107.39ms | 2.018× | 5.94% | PASS |
| mem_writes | `oltp_update_non_index` | 35.32ms | 64.28ms | 1.820× | 2.24% | PASS |
| mem_writes | `oltp_delete_insert` | 31.57ms | 73.01ms | 2.313× | 1.94% | PASS |
| mem_writes | `oltp_write_only` | 19.48ms | 48.28ms | 2.479× | 2.00% | PASS |
| mem_writes | `types_delete_insert` | 21.25ms | 38.03ms | 1.790× | 2.54% | PASS |
| mem_writes | `oltp_read_write` | 45.26ms | 80.97ms | 1.789× | 2.27% | PASS |
| file_reads | `oltp_point_select` | 72.66ms | 41.00ms | 0.564× | 1.70% | PASS |
| file_reads | `oltp_range_select` | 14.49ms | 10.23ms | 0.706× | 2.42% | PASS |
| file_reads | `oltp_sum_range` | 14.10ms | 10.21ms | 0.724× | 2.30% | PASS |
| file_reads | `oltp_order_range` | 2.62ms | 2.21ms | 0.845× | 1.08% | PASS |
| file_reads | `oltp_distinct_range` | 3.15ms | 2.71ms | 0.861× | 1.29% | PASS |
| file_reads | `oltp_index_scan` | 8.65ms | 6.06ms | 0.701× | 1.71% | PASS |
| file_reads | `select_random_points` | 18.37ms | 15.36ms | 0.836× | 3.91% | PASS |
| file_reads | `select_random_ranges` | 8.21ms | 5.24ms | 0.637× | 1.42% | PASS |
| file_reads | `covering_index_scan` | 9.04ms | 5.09ms | 0.563× | 1.26% | PASS |
| file_reads | `groupby_scan` | 22.58ms | 21.30ms | 0.943× | 1.85% | PASS |
| file_reads | `index_join` | 8.37ms | 7.90ms | 0.944× | 3.39% | PASS |
| file_reads | `index_join_scan` | 4.00ms | 4.59ms | 1.148× | 3.52% | PASS |
| file_reads | `types_table_scan` | 681.12ms | 728.15ms | 1.069× | 1.78% | PASS |
| file_reads | `table_scan` | 764.31ms | 800.74ms | 1.048× | 0.69% | PASS |
| file_reads | `oltp_read_only` | 136.95ms | 95.51ms | 0.697× | 1.40% | PASS |
| file_writes | `oltp_bulk_insert` | 180.02ms | 268.94ms | 1.494× | 2.83% | PASS |
| file_writes | `oltp_insert` | 29.77ms | 48.08ms | 1.615× | 3.96% | PASS |
| file_writes | `oltp_update_index` | 155.81ms | 166.33ms | 1.068× | 3.31% | PASS |
| file_writes | `oltp_update_non_index` | 121.25ms | 118.82ms | 0.980× | 0.52% | PASS |
| file_writes | `oltp_delete_insert` | 131.07ms | 135.68ms | 1.035× | 4.02% | PASS |
| file_writes | `oltp_write_only` | 95.82ms | 98.76ms | 1.031× | 3.93% | PASS |
| file_writes | `types_delete_insert` | 80.70ms | 79.63ms | 0.987× | 8.20% | PASS |
| file_writes | `oltp_read_write` | 130.71ms | 139.52ms | 1.067× | 3.74% | PASS |
| ac_reads | `oltp_point_select` | 36.00ms | 40.42ms | 1.123× | 1.79% | PASS |
| ac_reads | `oltp_range_select` | 10.00ms | 10.27ms | 1.027× | 1.60% | PASS |
| ac_reads | `oltp_sum_range` | 9.92ms | 10.29ms | 1.038× | 1.63% | PASS |
| ac_reads | `oltp_order_range` | 2.22ms | 2.24ms | 1.010× | 1.78% | PASS |
| ac_reads | `oltp_distinct_range` | 2.81ms | 2.78ms | 0.990× | 1.08% | PASS |
| ac_reads | `oltp_index_scan` | 4.92ms | 5.88ms | 1.195× | 1.50% | PASS |
| ac_reads | `select_random_points` | 13.96ms | 14.92ms | 1.069× | 2.06% | PASS |
| ac_reads | `select_random_ranges` | 4.62ms | 5.32ms | 1.152× | 1.81% | PASS |
| ac_reads | `covering_index_scan` | 4.57ms | 4.73ms | 1.035× | 1.96% | PASS |
| ac_reads | `groupby_scan` | 20.96ms | 21.34ms | 1.018× | 1.57% | PASS |
| ac_reads | `index_join` | 5.87ms | 7.20ms | 1.226× | 3.31% | PASS |
| ac_reads | `index_join_scan` | 3.58ms | 4.60ms | 1.284× | 2.19% | PASS |
| ac_reads | `types_table_scan` | 690.15ms | 738.96ms | 1.071× | 1.84% | PASS |
| ac_reads | `table_scan` | 822.62ms | 860.05ms | 1.046× | 1.27% | PASS |
| ac_reads | `oltp_read_only` | 94.60ms | 102.12ms | 1.079× | 1.69% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 18.84ms | 49.99ms | 2.654× | 4.23% | PASS |
| ac_writes | `oltp_insert_ac` | 22.47ms | 63.11ms | 2.809× | 4.53% | PASS |
| ac_writes | `oltp_update_index_ac` | 24.14ms | 71.42ms | 2.959× | 5.15% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 18.64ms | 56.95ms | 3.055× | 3.23% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 21.08ms | 65.23ms | 3.095× | 4.79% | PASS |
| ac_writes | `oltp_write_only_ac` | 21.26ms | 63.24ms | 2.975× | 3.45% | PASS |
| ac_writes | `types_delete_insert_ac` | 18.54ms | 58.21ms | 3.140× | 7.39% | PASS |
| ac_writes | `oltp_read_write_ac` | 23.29ms | 68.16ms | 2.926× | 2.73% | PASS |

</details>

<details>
<summary>compositepk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 25.73ms | 28.72ms | 1.116× | 0.99% | PASS |
| mem_reads | `oltp_range_select` | 14.99ms | 15.55ms | 1.037× | 0.94% | PASS |
| mem_reads | `oltp_sum_range` | 13.42ms | 15.02ms | 1.119× | 0.59% | PASS |
| mem_reads | `oltp_order_range` | 2.87ms | 2.92ms | 1.019× | 1.33% | PASS |
| mem_reads | `oltp_distinct_range` | 3.69ms | 3.72ms | 1.010× | 0.71% | PASS |
| mem_reads | `oltp_index_scan` | 3.65ms | 4.39ms | 1.201× | 0.82% | PASS |
| mem_reads | `select_random_points` | 20.30ms | 22.70ms | 1.118× | 0.67% | PASS |
| mem_reads | `select_random_ranges` | 5.84ms | 6.27ms | 1.074× | 1.34% | PASS |
| mem_reads | `covering_index_scan` | 3.33ms | 3.18ms | 0.953× | 1.09% | PASS |
| mem_reads | `groupby_scan` | 30.19ms | 30.74ms | 1.018× | 0.77% | PASS |
| mem_reads | `index_join` | 6.33ms | 7.83ms | 1.237× | 0.80% | PASS |
| mem_reads | `index_join_scan` | 3.26ms | 4.58ms | 1.404× | 0.66% | PASS |
| mem_reads | `types_table_scan` | 866.05ms | 978.22ms | 1.130× | 0.57% | PASS |
| mem_reads | `table_scan` | 979.69ms | 1.05s | 1.077× | 0.37% | PASS |
| mem_reads | `oltp_read_only` | 113.44ms | 122.62ms | 1.081× | 0.54% | PASS |
| mem_writes | `oltp_bulk_insert` | 188.39ms | 263.29ms | 1.398× | 0.71% | PASS |
| mem_writes | `oltp_insert` | 14.79ms | 28.39ms | 1.920× | 0.81% | PASS |
| mem_writes | `oltp_update_index` | 52.60ms | 93.28ms | 1.773× | 0.67% | PASS |
| mem_writes | `oltp_update_non_index` | 40.02ms | 66.77ms | 1.668× | 0.54% | PASS |
| mem_writes | `oltp_delete_insert` | 38.85ms | 76.00ms | 1.956× | 0.49% | PASS |
| mem_writes | `oltp_write_only` | 21.37ms | 47.73ms | 2.233× | 0.51% | PASS |
| mem_writes | `types_delete_insert` | 25.25ms | 42.26ms | 1.674× | 0.72% | PASS |
| mem_writes | `oltp_read_write` | 74.56ms | 115.03ms | 1.543× | 0.63% | PASS |
| file_reads | `oltp_point_select` | 94.15ms | 51.94ms | 0.552× | 0.53% | PASS |
| file_reads | `oltp_range_select` | 22.29ms | 18.03ms | 0.809× | 0.77% | PASS |
| file_reads | `oltp_sum_range` | 20.68ms | 17.52ms | 0.847× | 0.87% | PASS |
| file_reads | `oltp_order_range` | 3.64ms | 3.27ms | 0.898× | 1.09% | PASS |
| file_reads | `oltp_distinct_range` | 4.45ms | 4.08ms | 0.917× | 1.20% | PASS |
| file_reads | `oltp_index_scan` | 10.65ms | 7.20ms | 0.676× | 1.15% | PASS |
| file_reads | `select_random_points` | 27.63ms | 25.35ms | 0.917× | 1.05% | PASS |
| file_reads | `select_random_ranges` | 12.84ms | 8.87ms | 0.691× | 0.69% | PASS |
| file_reads | `covering_index_scan` | 10.52ms | 5.99ms | 0.569× | 0.64% | PASS |
| file_reads | `groupby_scan` | 31.08ms | 31.92ms | 1.027× | 0.84% | PASS |
| file_reads | `index_join` | 10.27ms | 9.80ms | 0.954× | 0.64% | PASS |
| file_reads | `index_join_scan` | 4.12ms | 4.88ms | 1.183× | 0.80% | PASS |
| file_reads | `types_table_scan` | 870.75ms | 980.48ms | 1.126× | 0.48% | PASS |
| file_reads | `table_scan` | 984.63ms | 1.05s | 1.067× | 0.38% | PASS |
| file_reads | `oltp_read_only` | 212.81ms | 156.54ms | 0.736× | 0.47% | PASS |
| file_writes | `oltp_bulk_insert` | 241.32ms | 329.22ms | 1.364× | 2.05% | PASS |
| file_writes | `oltp_insert` | 29.61ms | 51.67ms | 1.745× | 1.23% | PASS |
| file_writes | `oltp_update_index` | 164.27ms | 172.45ms | 1.050× | 0.69% | PASS |
| file_writes | `oltp_update_non_index` | 137.76ms | 127.77ms | 0.928× | 0.59% | PASS |
| file_writes | `oltp_delete_insert` | 135.93ms | 145.00ms | 1.067× | 0.88% | PASS |
| file_writes | `oltp_write_only` | 98.75ms | 105.45ms | 1.068× | 0.98% | PASS |
| file_writes | `types_delete_insert` | 89.42ms | 83.28ms | 0.931× | 3.44% | PASS |
| file_writes | `oltp_read_write` | 152.59ms | 172.57ms | 1.131× | 1.16% | PASS |
| ac_reads | `oltp_point_select` | 47.08ms | 51.99ms | 1.104× | 0.60% | PASS |
| ac_reads | `oltp_range_select` | 17.88ms | 18.07ms | 1.011× | 0.78% | PASS |
| ac_reads | `oltp_sum_range` | 16.25ms | 17.52ms | 1.078× | 0.61% | PASS |
| ac_reads | `oltp_order_range` | 3.30ms | 3.27ms | 0.992× | 0.62% | PASS |
| ac_reads | `oltp_distinct_range` | 4.10ms | 4.08ms | 0.994× | 0.81% | PASS |
| ac_reads | `oltp_index_scan` | 6.25ms | 7.21ms | 1.154× | 0.57% | PASS |
| ac_reads | `select_random_points` | 23.20ms | 25.35ms | 1.093× | 0.74% | PASS |
| ac_reads | `select_random_ranges` | 8.36ms | 8.86ms | 1.061× | 0.84% | PASS |
| ac_reads | `covering_index_scan` | 5.94ms | 6.00ms | 1.010× | 0.79% | PASS |
| ac_reads | `groupby_scan` | 30.66ms | 31.83ms | 1.038× | 0.68% | PASS |
| ac_reads | `index_join` | 8.04ms | 9.86ms | 1.226× | 0.69% | PASS |
| ac_reads | `index_join_scan` | 3.79ms | 4.88ms | 1.289× | 1.25% | PASS |
| ac_reads | `types_table_scan` | 872.18ms | 981.92ms | 1.126× | 0.69% | PASS |
| ac_reads | `table_scan` | 983.62ms | 1.05s | 1.068× | 0.40% | PASS |
| ac_reads | `oltp_read_only` | 145.18ms | 156.72ms | 1.079× | 0.49% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 17.25ms | 52.91ms | 3.068× | 7.14% | PASS |
| ac_writes | `oltp_insert_ac` | 19.11ms | 71.09ms | 3.720× | 9.06% | PASS |
| ac_writes | `oltp_update_index_ac` | 20.23ms | 79.55ms | 3.932× | 5.01% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 17.16ms | 64.17ms | 3.739× | 7.65% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 18.75ms | 73.11ms | 3.900× | 5.55% | PASS |
| ac_writes | `oltp_write_only_ac` | 19.66ms | 70.92ms | 3.608× | 7.80% | PASS |
| ac_writes | `types_delete_insert_ac` | 16.73ms | 64.36ms | 3.846× | 7.86% | PASS |
| ac_writes | `oltp_read_write_ac` | 24.40ms | 79.31ms | 3.251× | 5.70% | PASS |

</details>

## Version-control latency

Wall time: 1m 55s. Samples per benchmark: 101.

| Benchmark | Median | Ceiling | Ceiling used | MAD | Result |
|---|---:|---:|---:|---:|---|
| `status_clean_many_tables` | 62.02ms | 200.00ms | 31.0% | 0.47% | PASS |
| `status_dirty_many_tables` | 64.00ms | 200.00ms | 32.0% | 0.40% | PASS |
| `diff_regular_working_one_table` | 57.91ms | 150.00ms | 38.6% | 0.41% | PASS |
| `diff_regular_working_many_tables` | 67.56ms | 200.00ms | 33.8% | 0.21% | PASS |
| `diff_stat_working_many_tables` | 67.73ms | 200.00ms | 33.9% | 0.32% | PASS |
| `diff_schema_working_many_tables` | 68.22ms | 200.00ms | 34.1% | 0.49% | PASS |
| `branch_list_many_branches` | 15.81ms | 100.00ms | 15.8% | 1.56% | PASS |
| `branch_create_delete` | 17.60ms | 100.00ms | 17.6% | 2.84% | PASS |
| `checkout_branch_clean` | 88.19ms | 200.00ms | 44.1% | 8.95% | PASS |
| `merge_data_no_conflicts` | 24.37ms | 150.00ms | 16.2% | 5.08% | PASS |
| `merge_schema_no_conflicts` | 15.15ms | 100.00ms | 15.2% | 1.15% | PASS |
| `merge_data_conflicts` | 94.20ms | 250.00ms | 37.7% | 0.26% | PASS |
| `merge_data_conflicts_with_resolve` | 94.23ms | 250.00ms | 37.7% | 0.37% | PASS |

Version-control ceiling result: **PASS**.

## Reproducing

The workload definitions live in `test/sysbench_compare*.sh` and `test/vc_perf_ceiling.sh`. The nightly workflow retains the complete raw samples and generated reports as Actions artifacts for 30 days.
