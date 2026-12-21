# DoltLite Performance Report

> Nightly result: **PASS**
>
> Generated: 2026-12-21 20:57 UTC
>
> Commit: [`c741ef549a0c986248e405c3eee0625ff3b55613`](https://github.com/dolthub/doltlite/commit/c741ef549a0c986248e405c3eee0625ff3b55613)
>
> Runner: ubuntu26 20261214.36.1
>
> [GitHub Actions run](https://github.com/mannyrivera2010/doltlite/actions/runs/50879207021)

This report compares optimized DoltLite against stock SQLite on the same GitHub-hosted runner. Baseline and candidate execution order alternates on each repetition. Reported timings are medians; MAD is the median absolute deviation and describes run-to-run noise.

## SQL workload summary

| Key shape | Workloads | Samples/workload | Wall time | SQLite median total | DoltLite median total | Ratio | Median paired-ratio MAD | Result |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| int | 69 | 55 | 1h 15m 5s | 8.70s | 9.85s | 1.132× | 2.33% | **PASS** |
| textpk | 69 | 55 | 58m 17s | 6.86s | 7.97s | 1.161× | 1.49% | **PASS** |
| blobpk | 69 | 55 | 1h 33m 19s | 10.58s | 12.17s | 1.150× | 2.19% | **PASS** |
| compositepk | 69 | 55 | 54m 40s | 6.81s | 7.97s | 1.171× | 1.19% | **PASS** |

The absolute ceiling is 2.5× per ordinary workload and 2.0× for a section average. Durable autocommit writes use 10.0× and 5.0× ceilings respectively.

<details>
<summary>int workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 22.93ms | 22.42ms | 0.978× | 3.11% | PASS |
| mem_reads | `oltp_range_select` | 10.08ms | 9.70ms | 0.962× | 2.52% | PASS |
| mem_reads | `oltp_sum_range` | 8.96ms | 9.49ms | 1.059× | 2.68% | PASS |
| mem_reads | `oltp_order_range` | 2.32ms | 2.39ms | 1.030× | 1.39% | PASS |
| mem_reads | `oltp_distinct_range` | 3.03ms | 3.18ms | 1.048× | 1.23% | PASS |
| mem_reads | `oltp_index_scan` | 3.44ms | 4.17ms | 1.212× | 2.18% | PASS |
| mem_reads | `select_random_points` | 11.65ms | 9.79ms | 0.840× | 7.29% | PASS |
| mem_reads | `select_random_ranges` | 2.94ms | 3.26ms | 1.109× | 2.33% | PASS |
| mem_reads | `covering_index_scan` | 3.38ms | 3.56ms | 1.053× | 3.67% | PASS |
| mem_reads | `groupby_scan` | 26.19ms | 26.93ms | 1.028× | 0.99% | PASS |
| mem_reads | `index_join` | 5.04ms | 6.92ms | 1.372× | 3.88% | PASS |
| mem_reads | `index_join_scan` | 3.20ms | 4.07ms | 1.273× | 3.48% | PASS |
| mem_reads | `types_table_scan` | 973.20ms | 1.05s | 1.074× | 0.60% | PASS |
| mem_reads | `table_scan` | 1.13s | 1.14s | 1.007× | 0.75% | PASS |
| mem_reads | `oltp_read_only` | 91.87ms | 93.30ms | 1.016× | 1.91% | PASS |
| mem_writes | `oltp_bulk_insert` | 140.79ms | 194.59ms | 1.382× | 1.08% | PASS |
| mem_writes | `oltp_insert` | 12.23ms | 22.25ms | 1.819× | 0.96% | PASS |
| mem_writes | `oltp_update_index` | 45.52ms | 88.77ms | 1.950× | 2.69% | PASS |
| mem_writes | `oltp_update_non_index` | 32.70ms | 50.51ms | 1.545× | 2.70% | PASS |
| mem_writes | `oltp_delete_insert` | 39.87ms | 67.02ms | 1.681× | 2.49% | PASS |
| mem_writes | `oltp_write_only` | 19.41ms | 38.13ms | 1.965× | 2.68% | PASS |
| mem_writes | `types_delete_insert` | 22.79ms | 34.08ms | 1.495× | 3.39% | PASS |
| mem_writes | `oltp_read_write` | 61.34ms | 88.04ms | 1.435× | 3.47% | PASS |
| file_reads | `oltp_point_select` | 90.44ms | 44.86ms | 0.496× | 0.74% | PASS |
| file_reads | `oltp_range_select` | 16.81ms | 11.88ms | 0.707× | 2.46% | PASS |
| file_reads | `oltp_sum_range` | 15.73ms | 11.74ms | 0.746× | 2.26% | PASS |
| file_reads | `oltp_order_range` | 3.03ms | 2.61ms | 0.861× | 1.04% | PASS |
| file_reads | `oltp_distinct_range` | 3.76ms | 3.41ms | 0.905× | 1.40% | PASS |
| file_reads | `oltp_index_scan` | 10.56ms | 6.64ms | 0.629× | 1.00% | PASS |
| file_reads | `select_random_points` | 17.98ms | 11.62ms | 0.647× | 2.34% | PASS |
| file_reads | `select_random_ranges` | 9.80ms | 5.55ms | 0.566× | 0.85% | PASS |
| file_reads | `covering_index_scan` | 10.69ms | 5.96ms | 0.558× | 1.04% | PASS |
| file_reads | `groupby_scan` | 26.70ms | 27.01ms | 1.012× | 0.93% | PASS |
| file_reads | `index_join` | 8.85ms | 8.02ms | 0.907× | 1.90% | PASS |
| file_reads | `index_join_scan` | 3.81ms | 4.40ms | 1.155× | 3.50% | PASS |
| file_reads | `types_table_scan` | 971.76ms | 1.05s | 1.076× | 0.79% | PASS |
| file_reads | `table_scan` | 1.13s | 1.13s | 1.000× | 0.74% | PASS |
| file_reads | `oltp_read_only` | 194.59ms | 130.65ms | 0.671× | 0.76% | PASS |
| file_writes | `oltp_bulk_insert` | 189.98ms | 257.44ms | 1.355× | 10.06% | PASS |
| file_writes | `oltp_insert` | 30.43ms | 37.86ms | 1.244× | 9.94% | PASS |
| file_writes | `oltp_update_index` | 147.42ms | 164.18ms | 1.114× | 4.73% | PASS |
| file_writes | `oltp_update_non_index` | 126.56ms | 109.78ms | 0.867× | 12.56% | PASS |
| file_writes | `oltp_delete_insert` | 128.99ms | 129.85ms | 1.007× | 11.55% | PASS |
| file_writes | `oltp_write_only` | 111.44ms | 90.39ms | 0.811× | 23.94% | PASS |
| file_writes | `types_delete_insert` | 78.74ms | 67.91ms | 0.862× | 15.68% | PASS |
| file_writes | `oltp_read_write` | 142.86ms | 139.62ms | 0.977× | 11.43% | PASS |
| ac_reads | `oltp_point_select` | 44.26ms | 45.98ms | 1.039× | 1.06% | PASS |
| ac_reads | `oltp_range_select` | 12.72ms | 12.20ms | 0.959× | 1.93% | PASS |
| ac_reads | `oltp_sum_range` | 11.34ms | 11.98ms | 1.057× | 1.67% | PASS |
| ac_reads | `oltp_order_range` | 2.66ms | 2.63ms | 0.991× | 0.76% | PASS |
| ac_reads | `oltp_distinct_range` | 3.38ms | 3.42ms | 1.015× | 1.03% | PASS |
| ac_reads | `oltp_index_scan` | 6.12ms | 6.83ms | 1.116× | 1.40% | PASS |
| ac_reads | `select_random_points` | 14.58ms | 12.29ms | 0.843× | 3.16% | PASS |
| ac_reads | `select_random_ranges` | 5.18ms | 5.58ms | 1.078× | 0.96% | PASS |
| ac_reads | `covering_index_scan` | 6.04ms | 6.04ms | 0.999× | 1.02% | PASS |
| ac_reads | `groupby_scan` | 26.18ms | 27.11ms | 1.035× | 1.02% | PASS |
| ac_reads | `index_join` | 6.62ms | 8.31ms | 1.255× | 2.86% | PASS |
| ac_reads | `index_join_scan` | 3.35ms | 4.44ms | 1.327× | 2.09% | PASS |
| ac_reads | `types_table_scan` | 954.14ms | 1.04s | 1.093× | 1.52% | PASS |
| ac_reads | `table_scan` | 1.11s | 1.12s | 1.009× | 1.43% | PASS |
| ac_reads | `oltp_read_only` | 125.49ms | 129.31ms | 1.030× | 1.45% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 21.62ms | 130.91ms | 6.055× | 68.05% | PASS |
| ac_writes | `oltp_insert_ac` | 27.87ms | 103.98ms | 3.731× | 45.53% | PASS |
| ac_writes | `oltp_update_index_ac` | 33.28ms | 146.13ms | 4.391× | 53.22% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 24.26ms | 117.26ms | 4.834× | 48.23% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 30.11ms | 124.09ms | 4.121× | 57.48% | PASS |
| ac_writes | `oltp_write_only_ac` | 26.78ms | 139.31ms | 5.201× | 45.48% | PASS |
| ac_writes | `types_delete_insert_ac` | 24.04ms | 94.52ms | 3.932× | 56.07% | PASS |
| ac_writes | `oltp_read_write_ac` | 29.92ms | 138.42ms | 4.626× | 57.59% | PASS |

</details>

<details>
<summary>textpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 20.33ms | 24.21ms | 1.191× | 0.83% | PASS |
| mem_reads | `oltp_range_select` | 10.56ms | 10.08ms | 0.954× | 1.67% | PASS |
| mem_reads | `oltp_sum_range` | 10.67ms | 9.96ms | 0.934× | 1.47% | PASS |
| mem_reads | `oltp_order_range` | 2.29ms | 2.31ms | 1.008× | 2.14% | PASS |
| mem_reads | `oltp_distinct_range` | 2.95ms | 2.98ms | 1.012× | 1.34% | PASS |
| mem_reads | `oltp_index_scan` | 3.39ms | 4.59ms | 1.352× | 1.42% | PASS |
| mem_reads | `select_random_points` | 14.86ms | 17.37ms | 1.169× | 0.95% | PASS |
| mem_reads | `select_random_ranges` | 2.96ms | 3.71ms | 1.254× | 1.84% | PASS |
| mem_reads | `covering_index_scan` | 3.06ms | 3.05ms | 0.997× | 2.81% | PASS |
| mem_reads | `groupby_scan` | 23.58ms | 24.57ms | 1.042× | 0.44% | PASS |
| mem_reads | `index_join` | 5.64ms | 7.20ms | 1.277× | 2.65% | PASS |
| mem_reads | `index_join_scan` | 4.08ms | 4.89ms | 1.199× | 2.18% | PASS |
| mem_reads | `types_table_scan` | 819.11ms | 884.58ms | 1.080× | 0.82% | PASS |
| mem_reads | `table_scan` | 949.62ms | 975.55ms | 1.027× | 1.49% | PASS |
| mem_reads | `oltp_read_only` | 81.01ms | 89.38ms | 1.103× | 1.04% | PASS |
| mem_writes | `oltp_bulk_insert` | 136.01ms | 208.31ms | 1.532× | 0.43% | PASS |
| mem_writes | `oltp_insert` | 14.54ms | 25.19ms | 1.732× | 0.47% | PASS |
| mem_writes | `oltp_update_index` | 51.72ms | 97.26ms | 1.881× | 0.78% | PASS |
| mem_writes | `oltp_update_non_index` | 33.69ms | 60.93ms | 1.808× | 0.70% | PASS |
| mem_writes | `oltp_delete_insert` | 35.76ms | 71.86ms | 2.010× | 0.86% | PASS |
| mem_writes | `oltp_write_only` | 20.62ms | 43.80ms | 2.124× | 0.89% | PASS |
| mem_writes | `types_delete_insert` | 21.79ms | 38.08ms | 1.747× | 0.95% | PASS |
| mem_writes | `oltp_read_write` | 55.25ms | 90.44ms | 1.637× | 1.29% | PASS |
| file_reads | `oltp_point_select` | 40.87ms | 30.41ms | 0.744× | 0.76% | PASS |
| file_reads | `oltp_range_select` | 11.93ms | 10.53ms | 0.883× | 2.64% | PASS |
| file_reads | `oltp_sum_range` | 11.13ms | 10.16ms | 0.913× | 4.38% | PASS |
| file_reads | `oltp_order_range` | 2.31ms | 2.26ms | 0.980× | 2.60% | PASS |
| file_reads | `oltp_distinct_range` | 2.98ms | 2.96ms | 0.993× | 1.91% | PASS |
| file_reads | `oltp_index_scan` | 5.24ms | 4.70ms | 0.897× | 1.48% | PASS |
| file_reads | `select_random_points` | 15.36ms | 16.54ms | 1.077× | 2.23% | PASS |
| file_reads | `select_random_ranges` | 4.67ms | 4.11ms | 0.881× | 1.80% | PASS |
| file_reads | `covering_index_scan` | 5.25ms | 3.54ms | 0.674× | 1.17% | PASS |
| file_reads | `groupby_scan` | 23.28ms | 24.46ms | 1.051× | 0.55% | PASS |
| file_reads | `index_join` | 6.86ms | 7.43ms | 1.084× | 2.82% | PASS |
| file_reads | `index_join_scan` | 4.26ms | 4.99ms | 1.171× | 4.10% | PASS |
| file_reads | `types_table_scan` | 808.67ms | 895.48ms | 1.107× | 1.05% | PASS |
| file_reads | `table_scan` | 949.19ms | 976.95ms | 1.029× | 1.20% | PASS |
| file_reads | `oltp_read_only` | 113.32ms | 100.16ms | 0.884× | 0.77% | PASS |
| file_writes | `oltp_bulk_insert` | 146.43ms | 224.82ms | 1.535× | 0.95% | PASS |
| file_writes | `oltp_insert` | 22.37ms | 31.46ms | 1.406× | 1.34% | PASS |
| file_writes | `oltp_update_index` | 69.33ms | 110.90ms | 1.600× | 1.59% | PASS |
| file_writes | `oltp_update_non_index` | 47.58ms | 71.60ms | 1.505× | 1.44% | PASS |
| file_writes | `oltp_delete_insert` | 51.69ms | 83.96ms | 1.624× | 1.12% | PASS |
| file_writes | `oltp_write_only` | 34.47ms | 53.80ms | 1.561× | 0.93% | PASS |
| file_writes | `types_delete_insert` | 31.47ms | 44.31ms | 1.408× | 2.45% | PASS |
| file_writes | `oltp_read_write` | 73.29ms | 105.20ms | 1.435× | 1.43% | PASS |
| ac_reads | `oltp_point_select` | 27.01ms | 31.13ms | 1.153× | 1.29% | PASS |
| ac_reads | `oltp_range_select` | 11.12ms | 10.66ms | 0.958× | 1.58% | PASS |
| ac_reads | `oltp_sum_range` | 11.65ms | 10.72ms | 0.921× | 1.49% | PASS |
| ac_reads | `oltp_order_range` | 2.45ms | 2.38ms | 0.974× | 1.55% | PASS |
| ac_reads | `oltp_distinct_range` | 3.13ms | 3.10ms | 0.989× | 1.19% | PASS |
| ac_reads | `oltp_index_scan` | 4.32ms | 5.32ms | 1.231× | 1.65% | PASS |
| ac_reads | `select_random_points` | 15.81ms | 18.07ms | 1.143× | 2.18% | PASS |
| ac_reads | `select_random_ranges` | 3.86ms | 4.45ms | 1.151× | 1.76% | PASS |
| ac_reads | `covering_index_scan` | 3.93ms | 3.89ms | 0.989× | 2.89% | PASS |
| ac_reads | `groupby_scan` | 23.68ms | 24.71ms | 1.044× | 0.56% | PASS |
| ac_reads | `index_join` | 6.35ms | 7.84ms | 1.235× | 2.44% | PASS |
| ac_reads | `index_join_scan` | 4.39ms | 4.90ms | 1.116× | 2.39% | PASS |
| ac_reads | `types_table_scan` | 812.73ms | 896.25ms | 1.103× | 1.23% | PASS |
| ac_reads | `table_scan` | 947.92ms | 973.66ms | 1.027× | 1.94% | PASS |
| ac_reads | `oltp_read_only` | 91.70ms | 99.84ms | 1.089× | 0.77% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 9.28ms | 31.72ms | 3.420× | 5.45% | PASS |
| ac_writes | `oltp_insert_ac` | 11.39ms | 41.44ms | 3.638× | 4.15% | PASS |
| ac_writes | `oltp_update_index_ac` | 12.20ms | 53.09ms | 4.353× | 1.96% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 9.24ms | 38.30ms | 4.147× | 5.64% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 10.84ms | 47.01ms | 4.338× | 5.62% | PASS |
| ac_writes | `oltp_write_only_ac` | 10.97ms | 45.74ms | 4.168× | 5.12% | PASS |
| ac_writes | `types_delete_insert_ac` | 9.02ms | 39.30ms | 4.360× | 3.98% | PASS |
| ac_writes | `oltp_read_write_ac` | 14.27ms | 52.07ms | 3.650× | 5.50% | PASS |

</details>

<details>
<summary>blobpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 31.48ms | 37.88ms | 1.203× | 2.71% | PASS |
| mem_reads | `oltp_range_select` | 14.74ms | 14.18ms | 0.962× | 3.54% | PASS |
| mem_reads | `oltp_sum_range` | 12.69ms | 14.18ms | 1.117× | 3.13% | PASS |
| mem_reads | `oltp_order_range` | 3.11ms | 3.26ms | 1.049× | 2.17% | PASS |
| mem_reads | `oltp_distinct_range` | 4.07ms | 4.34ms | 1.067× | 1.44% | PASS |
| mem_reads | `oltp_index_scan` | 4.64ms | 6.32ms | 1.361× | 2.50% | PASS |
| mem_reads | `select_random_points` | 18.75ms | 20.79ms | 1.109× | 3.11% | PASS |
| mem_reads | `select_random_ranges` | 4.17ms | 5.21ms | 1.251× | 2.07% | PASS |
| mem_reads | `covering_index_scan` | 4.53ms | 4.73ms | 1.043× | 5.06% | PASS |
| mem_reads | `groupby_scan` | 33.66ms | 36.91ms | 1.096× | 2.49% | PASS |
| mem_reads | `index_join` | 7.13ms | 9.80ms | 1.373× | 3.41% | PASS |
| mem_reads | `index_join_scan` | 4.44ms | 5.46ms | 1.228× | 5.98% | PASS |
| mem_reads | `types_table_scan` | 1.20s | 1.33s | 1.109× | 1.03% | PASS |
| mem_reads | `table_scan` | 1.38s | 1.39s | 1.005× | 1.67% | PASS |
| mem_reads | `oltp_read_only` | 128.73ms | 140.89ms | 1.094× | 1.76% | PASS |
| mem_writes | `oltp_bulk_insert` | 234.32ms | 356.79ms | 1.523× | 0.99% | PASS |
| mem_writes | `oltp_insert` | 20.01ms | 41.08ms | 2.053× | 1.65% | PASS |
| mem_writes | `oltp_update_index` | 72.28ms | 139.34ms | 1.928× | 2.55% | PASS |
| mem_writes | `oltp_update_non_index` | 50.70ms | 88.95ms | 1.754× | 1.79% | PASS |
| mem_writes | `oltp_delete_insert` | 50.51ms | 108.62ms | 2.150× | 2.06% | PASS |
| mem_writes | `oltp_write_only` | 28.47ms | 65.31ms | 2.294× | 2.02% | PASS |
| mem_writes | `types_delete_insert` | 33.74ms | 58.26ms | 1.727× | 1.41% | PASS |
| mem_writes | `oltp_read_write` | 91.93ms | 146.53ms | 1.594× | 2.42% | PASS |
| file_reads | `oltp_point_select` | 99.87ms | 61.95ms | 0.620× | 1.15% | PASS |
| file_reads | `oltp_range_select` | 22.16ms | 16.85ms | 0.761× | 2.92% | PASS |
| file_reads | `oltp_sum_range` | 20.75ms | 16.81ms | 0.810× | 2.23% | PASS |
| file_reads | `oltp_order_range` | 4.01ms | 3.55ms | 0.884× | 1.41% | PASS |
| file_reads | `oltp_distinct_range` | 5.09ms | 4.68ms | 0.919× | 1.58% | PASS |
| file_reads | `oltp_index_scan` | 12.16ms | 8.96ms | 0.736× | 1.51% | PASS |
| file_reads | `select_random_points` | 27.70ms | 24.52ms | 0.885× | 2.56% | PASS |
| file_reads | `select_random_ranges` | 11.41ms | 7.73ms | 0.677× | 1.50% | PASS |
| file_reads | `covering_index_scan` | 12.66ms | 7.34ms | 0.580× | 2.10% | PASS |
| file_reads | `groupby_scan` | 35.18ms | 37.28ms | 1.060× | 2.58% | PASS |
| file_reads | `index_join` | 12.02ms | 11.61ms | 0.966× | 3.09% | PASS |
| file_reads | `index_join_scan` | 5.66ms | 6.04ms | 1.067× | 6.15% | PASS |
| file_reads | `types_table_scan` | 1.21s | 1.34s | 1.106× | 1.32% | PASS |
| file_reads | `table_scan` | 1.43s | 1.40s | 0.979× | 1.08% | PASS |
| file_reads | `oltp_read_only` | 236.14ms | 179.83ms | 0.762× | 1.32% | PASS |
| file_writes | `oltp_bulk_insert` | 249.81ms | 386.11ms | 1.546× | 0.96% | PASS |
| file_writes | `oltp_insert` | 33.99ms | 54.67ms | 1.608× | 3.12% | PASS |
| file_writes | `oltp_update_index` | 109.93ms | 176.44ms | 1.605× | 2.09% | PASS |
| file_writes | `oltp_update_non_index` | 84.34ms | 116.55ms | 1.382× | 2.19% | PASS |
| file_writes | `oltp_delete_insert` | 87.73ms | 141.19ms | 1.609× | 1.54% | PASS |
| file_writes | `oltp_write_only` | 59.99ms | 90.36ms | 1.506× | 2.40% | PASS |
| file_writes | `types_delete_insert` | 54.28ms | 75.72ms | 1.395× | 2.03% | PASS |
| file_writes | `oltp_read_write` | 123.55ms | 170.31ms | 1.378× | 1.65% | PASS |
| ac_reads | `oltp_point_select` | 54.89ms | 62.38ms | 1.136× | 1.07% | PASS |
| ac_reads | `oltp_range_select` | 17.86ms | 17.04ms | 0.954× | 3.20% | PASS |
| ac_reads | `oltp_sum_range` | 16.14ms | 16.93ms | 1.049× | 2.90% | PASS |
| ac_reads | `oltp_order_range` | 3.64ms | 3.60ms | 0.990× | 1.92% | PASS |
| ac_reads | `oltp_distinct_range` | 4.69ms | 4.74ms | 1.012× | 1.27% | PASS |
| ac_reads | `oltp_index_scan` | 7.63ms | 9.11ms | 1.193× | 1.59% | PASS |
| ac_reads | `select_random_points` | 23.14ms | 25.50ms | 1.102× | 2.77% | PASS |
| ac_reads | `select_random_ranges` | 6.91ms | 7.83ms | 1.132× | 1.73% | PASS |
| ac_reads | `covering_index_scan` | 8.15ms | 7.39ms | 0.906× | 2.68% | PASS |
| ac_reads | `groupby_scan` | 34.56ms | 37.61ms | 1.088× | 2.31% | PASS |
| ac_reads | `index_join` | 9.74ms | 11.59ms | 1.189× | 4.28% | PASS |
| ac_reads | `index_join_scan` | 5.10ms | 5.93ms | 1.163× | 3.97% | PASS |
| ac_reads | `types_table_scan` | 1.21s | 1.33s | 1.102× | 1.35% | PASS |
| ac_reads | `table_scan` | 1.43s | 1.40s | 0.978× | 0.96% | PASS |
| ac_reads | `oltp_read_only` | 168.53ms | 179.84ms | 1.067× | 1.10% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 21.22ms | 65.03ms | 3.065× | 5.69% | PASS |
| ac_writes | `oltp_insert_ac` | 24.25ms | 86.32ms | 3.559× | 5.36% | PASS |
| ac_writes | `oltp_update_index_ac` | 26.98ms | 97.52ms | 3.615× | 7.24% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 22.98ms | 77.49ms | 3.372× | 8.51% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 24.54ms | 90.55ms | 3.689× | 7.98% | PASS |
| ac_writes | `oltp_write_only_ac` | 24.21ms | 87.95ms | 3.633× | 7.02% | PASS |
| ac_writes | `types_delete_insert_ac` | 22.23ms | 80.73ms | 3.632× | 10.61% | PASS |
| ac_writes | `oltp_read_write_ac` | 31.00ms | 95.95ms | 3.095× | 7.45% | PASS |

</details>

<details>
<summary>compositepk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 21.36ms | 25.46ms | 1.192× | 0.97% | PASS |
| mem_reads | `oltp_range_select` | 13.93ms | 14.15ms | 1.016× | 0.78% | PASS |
| mem_reads | `oltp_sum_range` | 13.45ms | 13.42ms | 0.998× | 1.01% | PASS |
| mem_reads | `oltp_order_range` | 2.62ms | 2.70ms | 1.031× | 1.55% | PASS |
| mem_reads | `oltp_distinct_range` | 3.31ms | 3.39ms | 1.024× | 1.00% | PASS |
| mem_reads | `oltp_index_scan` | 3.23ms | 4.33ms | 1.341× | 1.52% | PASS |
| mem_reads | `select_random_points` | 19.59ms | 22.67ms | 1.157× | 0.93% | PASS |
| mem_reads | `select_random_ranges` | 5.20ms | 6.06ms | 1.166× | 1.34% | PASS |
| mem_reads | `covering_index_scan` | 2.59ms | 2.91ms | 1.123× | 2.14% | PASS |
| mem_reads | `groupby_scan` | 25.61ms | 27.53ms | 1.075× | 0.29% | PASS |
| mem_reads | `index_join` | 5.91ms | 8.14ms | 1.376× | 1.34% | PASS |
| mem_reads | `index_join_scan` | 3.00ms | 4.58ms | 1.523× | 1.20% | PASS |
| mem_reads | `types_table_scan` | 797.39ms | 879.96ms | 1.104× | 0.81% | PASS |
| mem_reads | `table_scan` | 906.53ms | 967.51ms | 1.067× | 2.01% | PASS |
| mem_reads | `oltp_read_only` | 99.72ms | 108.51ms | 1.088× | 1.37% | PASS |
| mem_writes | `oltp_bulk_insert` | 144.86ms | 207.60ms | 1.433× | 0.49% | PASS |
| mem_writes | `oltp_insert` | 12.22ms | 22.98ms | 1.881× | 0.72% | PASS |
| mem_writes | `oltp_update_index` | 45.94ms | 82.37ms | 1.793× | 0.94% | PASS |
| mem_writes | `oltp_update_non_index` | 32.15ms | 55.91ms | 1.739× | 0.76% | PASS |
| mem_writes | `oltp_delete_insert` | 33.16ms | 64.77ms | 1.953× | 0.95% | PASS |
| mem_writes | `oltp_write_only` | 18.01ms | 38.97ms | 2.164× | 0.81% | PASS |
| mem_writes | `types_delete_insert` | 20.68ms | 35.59ms | 1.721× | 0.80% | PASS |
| mem_writes | `oltp_read_write` | 65.73ms | 100.82ms | 1.534× | 0.96% | PASS |
| file_reads | `oltp_point_select` | 43.62ms | 33.00ms | 0.756× | 0.71% | PASS |
| file_reads | `oltp_range_select` | 16.42ms | 15.07ms | 0.918× | 1.03% | PASS |
| file_reads | `oltp_sum_range` | 15.94ms | 14.36ms | 0.901× | 0.99% | PASS |
| file_reads | `oltp_order_range` | 2.91ms | 2.84ms | 0.974× | 2.08% | PASS |
| file_reads | `oltp_distinct_range` | 3.58ms | 3.51ms | 0.979× | 1.68% | PASS |
| file_reads | `oltp_index_scan` | 5.54ms | 5.37ms | 0.969× | 1.64% | PASS |
| file_reads | `select_random_points` | 21.73ms | 23.38ms | 1.076× | 0.90% | PASS |
| file_reads | `select_random_ranges` | 7.37ms | 6.73ms | 0.913× | 1.07% | PASS |
| file_reads | `covering_index_scan` | 4.79ms | 3.51ms | 0.733× | 1.67% | PASS |
| file_reads | `groupby_scan` | 25.73ms | 27.57ms | 1.072× | 0.46% | PASS |
| file_reads | `index_join` | 7.15ms | 8.32ms | 1.164× | 1.63% | PASS |
| file_reads | `index_join_scan` | 2.87ms | 4.13ms | 1.438× | 4.20% | PASS |
| file_reads | `types_table_scan` | 804.52ms | 886.48ms | 1.102× | 0.69% | PASS |
| file_reads | `table_scan` | 925.64ms | 967.88ms | 1.046× | 1.77% | PASS |
| file_reads | `oltp_read_only` | 125.61ms | 117.53ms | 0.936× | 0.58% | PASS |
| file_writes | `oltp_bulk_insert` | 153.06ms | 219.03ms | 1.431× | 0.56% | PASS |
| file_writes | `oltp_insert` | 15.26ms | 28.30ms | 1.854× | 1.11% | PASS |
| file_writes | `oltp_update_index` | 58.93ms | 95.80ms | 1.626× | 0.76% | PASS |
| file_writes | `oltp_update_non_index` | 44.75ms | 68.75ms | 1.536× | 1.89% | PASS |
| file_writes | `oltp_delete_insert` | 46.53ms | 80.00ms | 1.719× | 1.19% | PASS |
| file_writes | `oltp_write_only` | 29.42ms | 51.04ms | 1.735× | 1.72% | PASS |
| file_writes | `types_delete_insert` | 29.21ms | 44.08ms | 1.509× | 1.72% | PASS |
| file_writes | `oltp_read_write` | 77.48ms | 112.04ms | 1.446× | 1.08% | PASS |
| ac_reads | `oltp_point_select` | 28.73ms | 33.06ms | 1.151× | 0.92% | PASS |
| ac_reads | `oltp_range_select` | 15.00ms | 15.07ms | 1.005× | 0.84% | PASS |
| ac_reads | `oltp_sum_range` | 13.99ms | 14.15ms | 1.011× | 1.07% | PASS |
| ac_reads | `oltp_order_range` | 2.71ms | 2.78ms | 1.027× | 2.06% | PASS |
| ac_reads | `oltp_distinct_range` | 3.39ms | 3.44ms | 1.014× | 1.32% | PASS |
| ac_reads | `oltp_index_scan` | 4.04ms | 5.05ms | 1.249× | 1.92% | PASS |
| ac_reads | `select_random_points` | 20.24ms | 23.50ms | 1.161× | 1.09% | PASS |
| ac_reads | `select_random_ranges` | 5.88ms | 6.74ms | 1.146× | 1.07% | PASS |
| ac_reads | `covering_index_scan` | 3.37ms | 3.68ms | 1.092× | 1.49% | PASS |
| ac_reads | `groupby_scan` | 25.76ms | 27.67ms | 1.074× | 0.50% | PASS |
| ac_reads | `index_join` | 6.43ms | 8.30ms | 1.291× | 1.29% | PASS |
| ac_reads | `index_join_scan` | 3.12ms | 4.52ms | 1.449× | 2.29% | PASS |
| ac_reads | `types_table_scan` | 804.59ms | 888.05ms | 1.104× | 0.61% | PASS |
| ac_reads | `table_scan` | 924.13ms | 969.45ms | 1.049× | 1.29% | PASS |
| ac_reads | `oltp_read_only` | 108.10ms | 118.46ms | 1.096× | 1.20% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 8.64ms | 29.85ms | 3.453× | 4.25% | PASS |
| ac_writes | `oltp_insert_ac` | 9.63ms | 41.62ms | 4.321× | 4.71% | PASS |
| ac_writes | `oltp_update_index_ac` | 10.57ms | 47.86ms | 4.527× | 4.78% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 9.12ms | 37.62ms | 4.125× | 6.10% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 9.79ms | 45.85ms | 4.686× | 5.72% | PASS |
| ac_writes | `oltp_write_only_ac` | 9.74ms | 43.30ms | 4.447× | 5.34% | PASS |
| ac_writes | `types_delete_insert_ac` | 8.74ms | 37.71ms | 4.313× | 8.26% | PASS |
| ac_writes | `oltp_read_write_ac` | 13.04ms | 48.11ms | 3.688× | 4.05% | PASS |

</details>

## Version-control latency

Wall time: 1m 36s. Samples per benchmark: 101.

| Benchmark | Median | Ceiling | Ceiling used | MAD | Result |
|---|---:|---:|---:|---:|---|
| `status_clean_many_tables` | 53.25ms | 200.00ms | 26.6% | 1.03% | PASS |
| `status_dirty_many_tables` | 55.32ms | 200.00ms | 27.7% | 1.44% | PASS |
| `diff_regular_working_one_table` | 48.95ms | 150.00ms | 32.6% | 1.27% | PASS |
| `diff_regular_working_many_tables` | 58.85ms | 200.00ms | 29.4% | 1.08% | PASS |
| `diff_stat_working_many_tables` | 59.21ms | 200.00ms | 29.6% | 0.88% | PASS |
| `diff_schema_working_many_tables` | 59.81ms | 200.00ms | 29.9% | 1.28% | PASS |
| `branch_list_many_branches` | 14.17ms | 100.00ms | 14.2% | 2.25% | PASS |
| `branch_create_delete` | 16.11ms | 100.00ms | 16.1% | 2.12% | PASS |
| `checkout_branch_clean` | 87.69ms | 200.00ms | 43.8% | 12.62% | PASS |
| `merge_data_no_conflicts` | 25.99ms | 150.00ms | 17.3% | 5.70% | PASS |
| `merge_schema_no_conflicts` | 14.54ms | 100.00ms | 14.5% | 1.46% | PASS |
| `merge_data_conflicts` | 62.86ms | 250.00ms | 25.1% | 0.81% | PASS |
| `merge_data_conflicts_with_resolve` | 63.41ms | 250.00ms | 25.4% | 1.07% | PASS |

Version-control ceiling result: **PASS**.

## Reproducing

The workload definitions live in `test/sysbench_compare*.sh` and `test/vc_perf_ceiling.sh`. The nightly workflow retains the complete raw samples and generated reports as Actions artifacts for 30 days.
