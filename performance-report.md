# DoltLite Performance Report

> Nightly result: **PASS**
>
> Generated: 2026-11-27 20:29 UTC
>
> Commit: [`c741ef549a0c986248e405c3eee0625ff3b55613`](https://github.com/dolthub/doltlite/commit/c741ef549a0c986248e405c3eee0625ff3b55613)
>
> Runner: ubuntu26 20261122.9.1
>
> [GitHub Actions run](https://github.com/mannyrivera2010/doltlite/actions/runs/46054459752)

This report compares optimized DoltLite against stock SQLite on the same GitHub-hosted runner. Baseline and candidate execution order alternates on each repetition. Reported timings are medians; MAD is the median absolute deviation and describes run-to-run noise.

## SQL workload summary

| Key shape | Workloads | Samples/workload | Wall time | SQLite median total | DoltLite median total | Ratio | Median paired-ratio MAD | Result |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| int | 69 | 55 | 57m 36s | 7.17s | 8.66s | 1.208× | 1.48% | **PASS** |
| textpk | 69 | 55 | 1h 12m 34s | 7.75s | 8.80s | 1.136× | 2.87% | **PASS** |
| blobpk | 69 | 55 | 1h 6m 53s | 6.55s | 7.53s | 1.150× | 2.33% | **PASS** |
| compositepk | 69 | 55 | 1h 18m 26s | 8.39s | 9.72s | 1.159× | 1.64% | **PASS** |

The absolute ceiling is 2.5× per ordinary workload and 2.0× for a section average. Durable autocommit writes use 10.0× and 5.0× ceilings respectively.

<details>
<summary>int workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 18.01ms | 19.27ms | 1.070× | 1.57% | PASS |
| mem_reads | `oltp_range_select` | 8.75ms | 9.17ms | 1.048× | 0.90% | PASS |
| mem_reads | `oltp_sum_range` | 8.18ms | 9.00ms | 1.100× | 1.46% | PASS |
| mem_reads | `oltp_order_range` | 2.17ms | 2.28ms | 1.051× | 1.36% | PASS |
| mem_reads | `oltp_distinct_range` | 2.83ms | 3.00ms | 1.060× | 1.50% | PASS |
| mem_reads | `oltp_index_scan` | 3.08ms | 3.79ms | 1.230× | 1.77% | PASS |
| mem_reads | `select_random_points` | 10.11ms | 9.56ms | 0.945× | 1.47% | PASS |
| mem_reads | `select_random_ranges` | 2.73ms | 2.81ms | 1.030× | 2.74% | PASS |
| mem_reads | `covering_index_scan` | 2.78ms | 2.84ms | 1.022× | 1.43% | PASS |
| mem_reads | `groupby_scan` | 23.93ms | 26.08ms | 1.090× | 0.69% | PASS |
| mem_reads | `index_join` | 4.77ms | 6.35ms | 1.333× | 1.19% | PASS |
| mem_reads | `index_join_scan` | 2.69ms | 4.07ms | 1.512× | 2.10% | PASS |
| mem_reads | `types_table_scan` | 834.38ms | 971.42ms | 1.164× | 0.45% | PASS |
| mem_reads | `table_scan` | 955.38ms | 1.06s | 1.110× | 0.82% | PASS |
| mem_reads | `oltp_read_only` | 78.45ms | 86.09ms | 1.097× | 0.82% | PASS |
| mem_writes | `oltp_bulk_insert` | 113.70ms | 161.82ms | 1.423× | 0.98% | PASS |
| mem_writes | `oltp_insert` | 10.29ms | 18.79ms | 1.826× | 1.63% | PASS |
| mem_writes | `oltp_update_index` | 38.98ms | 79.94ms | 2.051× | 1.29% | PASS |
| mem_writes | `oltp_update_non_index` | 25.59ms | 44.27ms | 1.730× | 1.54% | PASS |
| mem_writes | `oltp_delete_insert` | 34.47ms | 57.76ms | 1.676× | 1.48% | PASS |
| mem_writes | `oltp_write_only` | 17.00ms | 33.14ms | 1.949× | 0.88% | PASS |
| mem_writes | `types_delete_insert` | 18.58ms | 29.55ms | 1.590× | 1.29% | PASS |
| mem_writes | `oltp_read_write` | 50.09ms | 79.11ms | 1.579× | 1.29% | PASS |
| file_reads | `oltp_point_select` | 42.66ms | 27.36ms | 0.641× | 1.24% | PASS |
| file_reads | `oltp_range_select` | 11.56ms | 10.18ms | 0.880× | 1.29% | PASS |
| file_reads | `oltp_sum_range` | 11.21ms | 10.09ms | 0.900× | 1.62% | PASS |
| file_reads | `oltp_order_range` | 2.51ms | 2.43ms | 0.967× | 2.68% | PASS |
| file_reads | `oltp_distinct_range` | 3.13ms | 3.12ms | 0.996× | 1.55% | PASS |
| file_reads | `oltp_index_scan` | 5.91ms | 5.05ms | 0.855× | 1.33% | PASS |
| file_reads | `select_random_points` | 13.70ms | 11.14ms | 0.814× | 2.20% | PASS |
| file_reads | `select_random_ranges` | 5.43ms | 3.67ms | 0.676× | 1.47% | PASS |
| file_reads | `covering_index_scan` | 5.46ms | 4.01ms | 0.735× | 1.38% | PASS |
| file_reads | `groupby_scan` | 24.42ms | 26.30ms | 1.077× | 0.81% | PASS |
| file_reads | `index_join` | 6.34ms | 7.30ms | 1.152× | 1.87% | PASS |
| file_reads | `index_join_scan` | 2.99ms | 4.00ms | 1.337× | 2.93% | PASS |
| file_reads | `types_table_scan` | 803.55ms | 941.16ms | 1.171× | 0.99% | PASS |
| file_reads | `table_scan` | 916.94ms | 1.02s | 1.114× | 1.41% | PASS |
| file_reads | `oltp_read_only` | 112.63ms | 97.03ms | 0.861× | 1.14% | PASS |
| file_writes | `oltp_bulk_insert` | 150.18ms | 209.09ms | 1.392× | 1.44% | PASS |
| file_writes | `oltp_insert` | 19.84ms | 28.50ms | 1.436× | 2.35% | PASS |
| file_writes | `oltp_update_index` | 120.97ms | 132.89ms | 1.099× | 3.29% | PASS |
| file_writes | `oltp_update_non_index` | 97.15ms | 84.65ms | 0.871× | 3.55% | PASS |
| file_writes | `oltp_delete_insert` | 103.32ms | 108.58ms | 1.051× | 3.13% | PASS |
| file_writes | `oltp_write_only` | 72.06ms | 68.96ms | 0.957× | 2.87% | PASS |
| file_writes | `types_delete_insert` | 60.50ms | 49.89ms | 0.825× | 1.16% | PASS |
| file_writes | `oltp_read_write` | 101.94ms | 113.22ms | 1.111× | 3.93% | PASS |
| ac_reads | `oltp_point_select` | 25.95ms | 26.85ms | 1.034× | 1.47% | PASS |
| ac_reads | `oltp_range_select` | 9.80ms | 10.00ms | 1.021× | 1.91% | PASS |
| ac_reads | `oltp_sum_range` | 9.34ms | 9.94ms | 1.063× | 1.47% | PASS |
| ac_reads | `oltp_order_range` | 2.30ms | 2.45ms | 1.067× | 1.86% | PASS |
| ac_reads | `oltp_distinct_range` | 3.05ms | 3.18ms | 1.045× | 1.11% | PASS |
| ac_reads | `oltp_index_scan` | 4.38ms | 5.08ms | 1.161× | 1.46% | PASS |
| ac_reads | `select_random_points` | 12.13ms | 11.15ms | 0.919× | 1.92% | PASS |
| ac_reads | `select_random_ranges` | 3.79ms | 3.66ms | 0.966× | 2.57% | PASS |
| ac_reads | `covering_index_scan` | 3.83ms | 3.91ms | 1.023× | 2.41% | PASS |
| ac_reads | `groupby_scan` | 24.23ms | 26.34ms | 1.087× | 0.80% | PASS |
| ac_reads | `index_join` | 5.51ms | 7.17ms | 1.301× | 2.05% | PASS |
| ac_reads | `index_join_scan` | 2.85ms | 3.99ms | 1.404× | 3.80% | PASS |
| ac_reads | `types_table_scan` | 821.66ms | 959.20ms | 1.167× | 0.62% | PASS |
| ac_reads | `table_scan` | 930.93ms | 1.04s | 1.114× | 0.67% | PASS |
| ac_reads | `oltp_read_only` | 85.08ms | 93.81ms | 1.102× | 1.22% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 31.58ms | 81.98ms | 2.596× | 3.80% | PASS |
| ac_writes | `oltp_insert_ac` | 32.86ms | 94.98ms | 2.890× | 4.41% | PASS |
| ac_writes | `oltp_update_index_ac` | 34.31ms | 104.21ms | 3.037× | 4.98% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 30.90ms | 89.28ms | 2.890× | 5.48% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 33.00ms | 98.23ms | 2.977× | 3.94% | PASS |
| ac_writes | `oltp_write_only_ac` | 32.12ms | 97.35ms | 3.031× | 4.28% | PASS |
| ac_writes | `types_delete_insert_ac` | 30.72ms | 97.32ms | 3.168× | 5.93% | PASS |
| ac_writes | `oltp_read_write_ac` | 35.74ms | 103.40ms | 2.893× | 3.90% | PASS |

</details>

<details>
<summary>textpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 19.92ms | 23.84ms | 1.197× | 1.48% | PASS |
| mem_reads | `oltp_range_select` | 10.87ms | 9.93ms | 0.913× | 1.69% | PASS |
| mem_reads | `oltp_sum_range` | 11.01ms | 9.78ms | 0.888× | 1.57% | PASS |
| mem_reads | `oltp_order_range` | 2.24ms | 2.27ms | 1.013× | 3.20% | PASS |
| mem_reads | `oltp_distinct_range` | 2.83ms | 2.86ms | 1.010× | 2.12% | PASS |
| mem_reads | `oltp_index_scan` | 3.25ms | 4.43ms | 1.360× | 2.21% | PASS |
| mem_reads | `select_random_points` | 14.81ms | 17.31ms | 1.168× | 1.26% | PASS |
| mem_reads | `select_random_ranges` | 3.00ms | 3.81ms | 1.272× | 2.79% | PASS |
| mem_reads | `covering_index_scan` | 2.95ms | 3.16ms | 1.070× | 2.18% | PASS |
| mem_reads | `groupby_scan` | 22.79ms | 23.85ms | 1.046× | 0.97% | PASS |
| mem_reads | `index_join` | 5.52ms | 7.43ms | 1.347× | 2.45% | PASS |
| mem_reads | `index_join_scan` | 4.11ms | 5.08ms | 1.236× | 3.19% | PASS |
| mem_reads | `types_table_scan` | 804.49ms | 864.38ms | 1.074× | 4.18% | PASS |
| mem_reads | `table_scan` | 921.68ms | 930.07ms | 1.009× | 4.32% | PASS |
| mem_reads | `oltp_read_only` | 85.57ms | 91.10ms | 1.065× | 1.79% | PASS |
| mem_writes | `oltp_bulk_insert` | 132.93ms | 208.25ms | 1.567× | 1.41% | PASS |
| mem_writes | `oltp_insert` | 14.47ms | 26.12ms | 1.805× | 1.41% | PASS |
| mem_writes | `oltp_update_index` | 52.37ms | 103.19ms | 1.970× | 2.05% | PASS |
| mem_writes | `oltp_update_non_index` | 34.74ms | 64.10ms | 1.845× | 2.06% | PASS |
| mem_writes | `oltp_delete_insert` | 37.21ms | 77.00ms | 2.069× | 1.22% | PASS |
| mem_writes | `oltp_write_only` | 21.63ms | 46.83ms | 2.165× | 1.66% | PASS |
| mem_writes | `types_delete_insert` | 22.97ms | 40.87ms | 1.779× | 1.95% | PASS |
| mem_writes | `oltp_read_write` | 64.15ms | 101.90ms | 1.588× | 2.03% | PASS |
| file_reads | `oltp_point_select` | 43.80ms | 32.02ms | 0.731× | 1.46% | PASS |
| file_reads | `oltp_range_select` | 14.02ms | 11.07ms | 0.789× | 1.86% | PASS |
| file_reads | `oltp_sum_range` | 14.25ms | 10.97ms | 0.770× | 2.28% | PASS |
| file_reads | `oltp_order_range` | 2.72ms | 2.46ms | 0.903× | 2.67% | PASS |
| file_reads | `oltp_distinct_range` | 3.31ms | 3.10ms | 0.935× | 2.48% | PASS |
| file_reads | `oltp_index_scan` | 6.22ms | 5.72ms | 0.920× | 3.08% | PASS |
| file_reads | `select_random_points` | 18.14ms | 18.51ms | 1.020× | 1.59% | PASS |
| file_reads | `select_random_ranges` | 5.45ms | 4.55ms | 0.835× | 3.33% | PASS |
| file_reads | `covering_index_scan` | 6.18ms | 4.05ms | 0.655× | 2.87% | PASS |
| file_reads | `groupby_scan` | 23.27ms | 24.14ms | 1.037× | 1.27% | PASS |
| file_reads | `index_join` | 8.06ms | 8.34ms | 1.035× | 2.84% | PASS |
| file_reads | `index_join_scan` | 4.60ms | 5.27ms | 1.146× | 3.12% | PASS |
| file_reads | `types_table_scan` | 814.32ms | 892.86ms | 1.096× | 3.69% | PASS |
| file_reads | `table_scan` | 1.01s | 985.04ms | 0.977× | 8.01% | PASS |
| file_reads | `oltp_read_only` | 132.48ms | 111.90ms | 0.845× | 2.50% | PASS |
| file_writes | `oltp_bulk_insert` | 196.10ms | 289.30ms | 1.475× | 3.64% | PASS |
| file_writes | `oltp_insert` | 49.73ms | 51.05ms | 1.027× | 8.42% | PASS |
| file_writes | `oltp_update_index` | 191.40ms | 197.98ms | 1.034× | 3.17% | PASS |
| file_writes | `oltp_update_non_index` | 131.91ms | 128.23ms | 0.972× | 4.12% | PASS |
| file_writes | `oltp_delete_insert` | 151.66ms | 149.70ms | 0.987× | 2.91% | PASS |
| file_writes | `oltp_write_only` | 115.15ms | 99.56ms | 0.865× | 3.58% | PASS |
| file_writes | `types_delete_insert` | 84.93ms | 79.83ms | 0.940× | 9.72% | PASS |
| file_writes | `oltp_read_write` | 159.34ms | 152.71ms | 0.958× | 3.39% | PASS |
| ac_reads | `oltp_point_select` | 27.19ms | 31.49ms | 1.158× | 1.31% | PASS |
| ac_reads | `oltp_range_select` | 12.29ms | 10.86ms | 0.883× | 1.70% | PASS |
| ac_reads | `oltp_sum_range` | 12.45ms | 10.84ms | 0.871× | 2.02% | PASS |
| ac_reads | `oltp_order_range` | 2.51ms | 2.46ms | 0.980× | 3.12% | PASS |
| ac_reads | `oltp_distinct_range` | 3.21ms | 3.23ms | 1.006× | 3.27% | PASS |
| ac_reads | `oltp_index_scan` | 5.04ms | 5.86ms | 1.165× | 3.10% | PASS |
| ac_reads | `select_random_points` | 17.27ms | 19.00ms | 1.100× | 3.71% | PASS |
| ac_reads | `select_random_ranges` | 4.07ms | 4.55ms | 1.118× | 3.06% | PASS |
| ac_reads | `covering_index_scan` | 5.01ms | 4.12ms | 0.823× | 3.35% | PASS |
| ac_reads | `groupby_scan` | 23.18ms | 24.30ms | 1.048× | 2.41% | PASS |
| ac_reads | `index_join` | 7.36ms | 8.34ms | 1.133× | 2.35% | PASS |
| ac_reads | `index_join_scan` | 4.56ms | 5.30ms | 1.162× | 4.87% | PASS |
| ac_reads | `types_table_scan` | 807.48ms | 879.42ms | 1.089× | 4.00% | PASS |
| ac_reads | `table_scan` | 928.52ms | 957.41ms | 1.031× | 4.77% | PASS |
| ac_reads | `oltp_read_only` | 100.70ms | 103.90ms | 1.032× | 2.84% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 36.27ms | 85.64ms | 2.361× | 5.61% | PASS |
| ac_writes | `oltp_insert_ac` | 40.15ms | 97.56ms | 2.430× | 4.95% | PASS |
| ac_writes | `oltp_update_index_ac` | 41.87ms | 108.94ms | 2.602× | 7.16% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 36.34ms | 95.78ms | 2.635× | 6.33% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 39.37ms | 102.76ms | 2.610× | 8.28% | PASS |
| ac_writes | `oltp_write_only_ac` | 40.01ms | 101.34ms | 2.533× | 4.81% | PASS |
| ac_writes | `types_delete_insert_ac` | 31.91ms | 97.27ms | 3.049× | 8.90% | PASS |
| ac_writes | `oltp_read_write_ac` | 42.58ms | 107.40ms | 2.523× | 6.81% | PASS |

</details>

<details>
<summary>blobpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 19.59ms | 22.51ms | 1.149× | 3.26% | PASS |
| mem_reads | `oltp_range_select` | 8.09ms | 8.87ms | 1.095× | 2.50% | PASS |
| mem_reads | `oltp_sum_range` | 8.89ms | 8.96ms | 1.009× | 4.88% | PASS |
| mem_reads | `oltp_order_range` | 1.80ms | 1.96ms | 1.089× | 4.12% | PASS |
| mem_reads | `oltp_distinct_range` | 2.52ms | 2.50ms | 0.992× | 2.56% | PASS |
| mem_reads | `oltp_index_scan` | 2.67ms | 3.63ms | 1.361× | 1.48% | PASS |
| mem_reads | `select_random_points` | 10.86ms | 13.33ms | 1.228× | 2.98% | PASS |
| mem_reads | `select_random_ranges` | 2.63ms | 3.32ms | 1.264× | 6.46% | PASS |
| mem_reads | `covering_index_scan` | 2.48ms | 2.66ms | 1.073× | 2.31% | PASS |
| mem_reads | `groupby_scan` | 20.23ms | 21.17ms | 1.047× | 1.33% | PASS |
| mem_reads | `index_join` | 4.37ms | 5.60ms | 1.281× | 2.78% | PASS |
| mem_reads | `index_join_scan` | 3.01ms | 4.35ms | 1.445× | 10.63% | PASS |
| mem_reads | `types_table_scan` | 701.98ms | 752.98ms | 1.073× | 1.32% | PASS |
| mem_reads | `table_scan` | 783.32ms | 828.39ms | 1.058× | 1.24% | PASS |
| mem_reads | `oltp_read_only` | 62.22ms | 69.72ms | 1.120× | 1.51% | PASS |
| mem_writes | `oltp_bulk_insert` | 139.41ms | 205.24ms | 1.472× | 1.26% | PASS |
| mem_writes | `oltp_insert` | 11.56ms | 24.84ms | 2.149× | 1.13% | PASS |
| mem_writes | `oltp_update_index` | 41.16ms | 88.88ms | 2.159× | 1.20% | PASS |
| mem_writes | `oltp_update_non_index` | 32.64ms | 61.60ms | 1.887× | 1.55% | PASS |
| mem_writes | `oltp_delete_insert` | 31.97ms | 74.40ms | 2.327× | 1.34% | PASS |
| mem_writes | `oltp_write_only` | 19.33ms | 48.22ms | 2.494× | 2.52% | PASS |
| mem_writes | `types_delete_insert` | 21.47ms | 39.60ms | 1.845× | 2.51% | PASS |
| mem_writes | `oltp_read_write` | 52.45ms | 88.76ms | 1.692× | 3.41% | PASS |
| file_reads | `oltp_point_select` | 74.07ms | 41.10ms | 0.555× | 1.46% | PASS |
| file_reads | `oltp_range_select` | 14.22ms | 10.33ms | 0.727× | 2.01% | PASS |
| file_reads | `oltp_sum_range` | 14.12ms | 10.32ms | 0.731× | 2.33% | PASS |
| file_reads | `oltp_order_range` | 2.75ms | 2.33ms | 0.845× | 2.03% | PASS |
| file_reads | `oltp_distinct_range` | 3.43ms | 2.90ms | 0.845× | 1.02% | PASS |
| file_reads | `oltp_index_scan` | 9.35ms | 6.40ms | 0.685× | 1.04% | PASS |
| file_reads | `select_random_points` | 18.39ms | 14.95ms | 0.813× | 2.17% | PASS |
| file_reads | `select_random_ranges` | 8.28ms | 5.20ms | 0.628× | 1.31% | PASS |
| file_reads | `covering_index_scan` | 9.07ms | 4.73ms | 0.521× | 2.10% | PASS |
| file_reads | `groupby_scan` | 21.81ms | 21.24ms | 0.974× | 1.18% | PASS |
| file_reads | `index_join` | 8.48ms | 7.86ms | 0.926× | 3.66% | PASS |
| file_reads | `index_join_scan` | 3.87ms | 4.35ms | 1.124× | 1.97% | PASS |
| file_reads | `types_table_scan` | 708.95ms | 760.54ms | 1.073× | 1.63% | PASS |
| file_reads | `table_scan` | 775.50ms | 813.70ms | 1.049× | 1.11% | PASS |
| file_reads | `oltp_read_only` | 137.46ms | 95.13ms | 0.692× | 1.51% | PASS |
| file_writes | `oltp_bulk_insert` | 182.59ms | 269.54ms | 1.476× | 3.68% | PASS |
| file_writes | `oltp_insert` | 29.67ms | 48.04ms | 1.619× | 2.67% | PASS |
| file_writes | `oltp_update_index` | 154.67ms | 169.79ms | 1.098× | 4.08% | PASS |
| file_writes | `oltp_update_non_index` | 120.95ms | 119.12ms | 0.985× | 4.39% | PASS |
| file_writes | `oltp_delete_insert` | 130.92ms | 138.59ms | 1.059× | 4.88% | PASS |
| file_writes | `oltp_write_only` | 95.35ms | 98.73ms | 1.035× | 3.40% | PASS |
| file_writes | `types_delete_insert` | 84.87ms | 79.37ms | 0.935× | 8.23% | PASS |
| file_writes | `oltp_read_write` | 124.04ms | 135.35ms | 1.091× | 3.06% | PASS |
| ac_reads | `oltp_point_select` | 36.47ms | 40.27ms | 1.104× | 1.16% | PASS |
| ac_reads | `oltp_range_select` | 10.87ms | 10.18ms | 0.937× | 3.42% | PASS |
| ac_reads | `oltp_sum_range` | 9.51ms | 9.75ms | 1.025× | 1.87% | PASS |
| ac_reads | `oltp_order_range` | 2.13ms | 2.17ms | 1.019× | 2.87% | PASS |
| ac_reads | `oltp_distinct_range` | 2.65ms | 2.60ms | 0.979× | 1.25% | PASS |
| ac_reads | `oltp_index_scan` | 4.61ms | 5.63ms | 1.222× | 2.55% | PASS |
| ac_reads | `select_random_points` | 12.98ms | 14.04ms | 1.081× | 2.04% | PASS |
| ac_reads | `select_random_ranges` | 4.39ms | 5.04ms | 1.149× | 2.33% | PASS |
| ac_reads | `covering_index_scan` | 4.69ms | 4.82ms | 1.027× | 5.45% | PASS |
| ac_reads | `groupby_scan` | 20.44ms | 21.44ms | 1.049× | 1.64% | PASS |
| ac_reads | `index_join` | 6.08ms | 7.40ms | 1.217× | 4.03% | PASS |
| ac_reads | `index_join_scan` | 3.49ms | 4.34ms | 1.244× | 2.03% | PASS |
| ac_reads | `types_table_scan` | 672.83ms | 723.32ms | 1.075× | 0.94% | PASS |
| ac_reads | `table_scan` | 772.63ms | 805.12ms | 1.042× | 0.83% | PASS |
| ac_reads | `oltp_read_only` | 91.65ms | 99.20ms | 1.082× | 0.89% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 19.12ms | 49.59ms | 2.594× | 2.05% | PASS |
| ac_writes | `oltp_insert_ac` | 22.93ms | 68.41ms | 2.984× | 6.15% | PASS |
| ac_writes | `oltp_update_index_ac` | 24.40ms | 74.48ms | 3.053× | 2.95% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 19.23ms | 59.31ms | 3.084× | 4.65% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 21.75ms | 68.74ms | 3.160× | 3.82% | PASS |
| ac_writes | `oltp_write_only_ac` | 21.94ms | 68.76ms | 3.134× | 5.53% | PASS |
| ac_writes | `types_delete_insert_ac` | 19.79ms | 64.21ms | 3.245× | 6.16% | PASS |
| ac_writes | `oltp_read_write_ac` | 25.02ms | 76.05ms | 3.039× | 3.61% | PASS |

</details>

<details>
<summary>compositepk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 26.38ms | 28.88ms | 1.095× | 1.66% | PASS |
| mem_reads | `oltp_range_select` | 15.78ms | 15.64ms | 0.992× | 2.21% | PASS |
| mem_reads | `oltp_sum_range` | 13.75ms | 15.19ms | 1.104× | 1.08% | PASS |
| mem_reads | `oltp_order_range` | 2.91ms | 2.98ms | 1.026× | 1.55% | PASS |
| mem_reads | `oltp_distinct_range` | 3.69ms | 3.78ms | 1.025× | 1.09% | PASS |
| mem_reads | `oltp_index_scan` | 3.73ms | 4.60ms | 1.231× | 2.27% | PASS |
| mem_reads | `select_random_points` | 21.16ms | 23.35ms | 1.104× | 2.81% | PASS |
| mem_reads | `select_random_ranges` | 5.83ms | 6.39ms | 1.096× | 1.54% | PASS |
| mem_reads | `covering_index_scan` | 3.32ms | 3.25ms | 0.978× | 2.37% | PASS |
| mem_reads | `groupby_scan` | 30.07ms | 30.80ms | 1.024× | 0.78% | PASS |
| mem_reads | `index_join` | 6.37ms | 7.82ms | 1.228× | 1.31% | PASS |
| mem_reads | `index_join_scan` | 3.42ms | 4.54ms | 1.325× | 1.64% | PASS |
| mem_reads | `types_table_scan` | 864.27ms | 978.65ms | 1.132× | 0.61% | PASS |
| mem_reads | `table_scan` | 993.96ms | 1.06s | 1.066× | 1.24% | PASS |
| mem_reads | `oltp_read_only` | 120.40ms | 125.31ms | 1.041× | 2.32% | PASS |
| mem_writes | `oltp_bulk_insert` | 188.07ms | 265.06ms | 1.409× | 0.81% | PASS |
| mem_writes | `oltp_insert` | 14.76ms | 28.44ms | 1.927× | 0.94% | PASS |
| mem_writes | `oltp_update_index` | 55.01ms | 96.02ms | 1.746× | 1.38% | PASS |
| mem_writes | `oltp_update_non_index` | 41.24ms | 67.29ms | 1.632× | 1.56% | PASS |
| mem_writes | `oltp_delete_insert` | 39.35ms | 76.36ms | 1.941× | 1.04% | PASS |
| mem_writes | `oltp_write_only` | 21.52ms | 47.92ms | 2.227× | 1.27% | PASS |
| mem_writes | `types_delete_insert` | 25.76ms | 42.62ms | 1.655× | 2.07% | PASS |
| mem_writes | `oltp_read_write` | 77.57ms | 116.85ms | 1.506× | 2.33% | PASS |
| file_reads | `oltp_point_select` | 94.37ms | 51.70ms | 0.548× | 1.74% | PASS |
| file_reads | `oltp_range_select` | 23.27ms | 18.12ms | 0.779× | 2.08% | PASS |
| file_reads | `oltp_sum_range` | 21.19ms | 17.52ms | 0.827× | 1.80% | PASS |
| file_reads | `oltp_order_range` | 3.74ms | 3.28ms | 0.877× | 1.07% | PASS |
| file_reads | `oltp_distinct_range` | 4.59ms | 4.11ms | 0.896× | 1.05% | PASS |
| file_reads | `oltp_index_scan` | 10.96ms | 7.30ms | 0.666× | 2.81% | PASS |
| file_reads | `select_random_points` | 28.39ms | 25.85ms | 0.911× | 1.51% | PASS |
| file_reads | `select_random_ranges` | 13.02ms | 8.84ms | 0.679× | 1.27% | PASS |
| file_reads | `covering_index_scan` | 10.45ms | 5.98ms | 0.573× | 2.68% | PASS |
| file_reads | `groupby_scan` | 30.77ms | 31.77ms | 1.032× | 0.83% | PASS |
| file_reads | `index_join` | 10.35ms | 9.94ms | 0.960× | 2.03% | PASS |
| file_reads | `index_join_scan` | 4.20ms | 4.92ms | 1.169× | 1.81% | PASS |
| file_reads | `types_table_scan` | 874.44ms | 983.17ms | 1.124× | 0.85% | PASS |
| file_reads | `table_scan` | 992.93ms | 1.05s | 1.061× | 0.90% | PASS |
| file_reads | `oltp_read_only` | 210.23ms | 156.97ms | 0.747× | 3.49% | PASS |
| file_writes | `oltp_bulk_insert` | 243.32ms | 332.98ms | 1.368× | 3.77% | PASS |
| file_writes | `oltp_insert` | 29.66ms | 51.80ms | 1.747× | 3.85% | PASS |
| file_writes | `oltp_update_index` | 169.39ms | 180.52ms | 1.066× | 4.59% | PASS |
| file_writes | `oltp_update_non_index` | 143.66ms | 131.93ms | 0.918× | 5.22% | PASS |
| file_writes | `oltp_delete_insert` | 141.07ms | 149.13ms | 1.057× | 1.78% | PASS |
| file_writes | `oltp_write_only` | 101.44ms | 106.04ms | 1.045× | 1.70% | PASS |
| file_writes | `types_delete_insert` | 90.40ms | 84.25ms | 0.932× | 4.85% | PASS |
| file_writes | `oltp_read_write` | 164.52ms | 178.52ms | 1.085× | 5.66% | PASS |
| ac_reads | `oltp_point_select` | 47.65ms | 52.37ms | 1.099× | 2.01% | PASS |
| ac_reads | `oltp_range_select` | 18.95ms | 18.17ms | 0.959× | 2.09% | PASS |
| ac_reads | `oltp_sum_range` | 16.59ms | 17.65ms | 1.064× | 1.59% | PASS |
| ac_reads | `oltp_order_range` | 3.35ms | 3.27ms | 0.976× | 0.62% | PASS |
| ac_reads | `oltp_distinct_range` | 4.12ms | 4.11ms | 0.997× | 1.21% | PASS |
| ac_reads | `oltp_index_scan` | 6.17ms | 7.10ms | 1.150× | 1.21% | PASS |
| ac_reads | `select_random_points` | 23.34ms | 25.64ms | 1.099× | 0.98% | PASS |
| ac_reads | `select_random_ranges` | 8.33ms | 8.79ms | 1.054× | 1.13% | PASS |
| ac_reads | `covering_index_scan` | 5.90ms | 5.98ms | 1.014× | 1.09% | PASS |
| ac_reads | `groupby_scan` | 30.32ms | 31.73ms | 1.047× | 0.42% | PASS |
| ac_reads | `index_join` | 8.02ms | 9.82ms | 1.225× | 0.76% | PASS |
| ac_reads | `index_join_scan` | 3.82ms | 4.93ms | 1.292× | 1.37% | PASS |
| ac_reads | `types_table_scan` | 876.91ms | 986.18ms | 1.125× | 0.88% | PASS |
| ac_reads | `table_scan` | 1.00s | 1.06s | 1.055× | 1.36% | PASS |
| ac_reads | `oltp_read_only` | 150.81ms | 159.21ms | 1.056× | 1.28% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 20.22ms | 62.60ms | 3.095× | 19.26% | PASS |
| ac_writes | `oltp_insert_ac` | 24.41ms | 91.19ms | 3.735× | 27.39% | PASS |
| ac_writes | `oltp_update_index_ac` | 25.22ms | 102.28ms | 4.056× | 28.02% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 21.05ms | 73.96ms | 3.513× | 20.28% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 22.90ms | 91.49ms | 3.996× | 19.13% | PASS |
| ac_writes | `oltp_write_only_ac` | 24.54ms | 85.23ms | 3.474× | 34.90% | PASS |
| ac_writes | `types_delete_insert_ac` | 20.11ms | 80.33ms | 3.994× | 32.23% | PASS |
| ac_writes | `oltp_read_write_ac` | 26.63ms | 89.20ms | 3.349× | 20.82% | PASS |

</details>

## Version-control latency

Wall time: 1m 28s. Samples per benchmark: 101.

| Benchmark | Median | Ceiling | Ceiling used | MAD | Result |
|---|---:|---:|---:|---:|---|
| `status_clean_many_tables` | 52.59ms | 200.00ms | 26.3% | 1.56% | PASS |
| `status_dirty_many_tables` | 53.74ms | 200.00ms | 26.9% | 2.32% | PASS |
| `diff_regular_working_one_table` | 48.00ms | 150.00ms | 32.0% | 1.71% | PASS |
| `diff_regular_working_many_tables` | 54.30ms | 200.00ms | 27.2% | 1.16% | PASS |
| `diff_stat_working_many_tables` | 54.73ms | 200.00ms | 27.4% | 1.36% | PASS |
| `diff_schema_working_many_tables` | 56.03ms | 200.00ms | 28.0% | 1.69% | PASS |
| `branch_list_many_branches` | 14.06ms | 100.00ms | 14.1% | 2.89% | PASS |
| `branch_create_delete` | 16.14ms | 100.00ms | 16.1% | 2.04% | PASS |
| `checkout_branch_clean` | 72.72ms | 200.00ms | 36.4% | 0.69% | PASS |
| `merge_data_no_conflicts` | 26.82ms | 150.00ms | 17.9% | 0.76% | PASS |
| `merge_schema_no_conflicts` | 12.26ms | 100.00ms | 12.3% | 0.95% | PASS |
| `merge_data_conflicts` | 52.27ms | 250.00ms | 20.9% | 0.48% | PASS |
| `merge_data_conflicts_with_resolve` | 53.16ms | 250.00ms | 21.3% | 1.45% | PASS |

Version-control ceiling result: **PASS**.

## Reproducing

The workload definitions live in `test/sysbench_compare*.sh` and `test/vc_perf_ceiling.sh`. The nightly workflow retains the complete raw samples and generated reports as Actions artifacts for 30 days.
