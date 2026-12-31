# DoltLite Performance Report

> Nightly result: **PASS**
>
> Generated: 2026-12-31 18:46 UTC
>
> Commit: [`c741ef549a0c986248e405c3eee0625ff3b55613`](https://github.com/dolthub/doltlite/commit/c741ef549a0c986248e405c3eee0625ff3b55613)
>
> Runner: ubuntu26 20261214.36.1
>
> [GitHub Actions run](https://github.com/mannyrivera2010/doltlite/actions/runs/53008258001)

This report compares optimized DoltLite against stock SQLite on the same GitHub-hosted runner. Baseline and candidate execution order alternates on each repetition. Reported timings are medians; MAD is the median absolute deviation and describes run-to-run noise.

## SQL workload summary

| Key shape | Workloads | Samples/workload | Wall time | SQLite median total | DoltLite median total | Ratio | Median paired-ratio MAD | Result |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| int | 69 | 55 | 45m 26s | 6.24s | 7.49s | 1.200× | 1.09% | **PASS** |
| textpk | 69 | 55 | 58m 31s | 6.84s | 7.97s | 1.165× | 1.50% | **PASS** |
| blobpk | 69 | 55 | 56m 48s | 6.75s | 7.92s | 1.174× | 1.52% | **PASS** |
| compositepk | 69 | 55 | 1h 15m 41s | 8.26s | 9.54s | 1.155× | 1.44% | **PASS** |

The absolute ceiling is 2.5× per ordinary workload and 2.0× for a section average. Durable autocommit writes use 10.0× and 5.0× ceilings respectively.

<details>
<summary>int workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 16.87ms | 17.93ms | 1.063× | 0.75% | PASS |
| mem_reads | `oltp_range_select` | 8.11ms | 8.46ms | 1.043× | 0.84% | PASS |
| mem_reads | `oltp_sum_range` | 7.31ms | 8.17ms | 1.117× | 2.79% | PASS |
| mem_reads | `oltp_order_range` | 1.98ms | 2.07ms | 1.048× | 1.97% | PASS |
| mem_reads | `oltp_distinct_range` | 2.66ms | 2.77ms | 1.042× | 1.09% | PASS |
| mem_reads | `oltp_index_scan` | 2.85ms | 3.49ms | 1.222× | 1.35% | PASS |
| mem_reads | `select_random_points` | 9.84ms | 9.11ms | 0.926× | 0.97% | PASS |
| mem_reads | `select_random_ranges` | 2.61ms | 2.63ms | 1.010× | 2.67% | PASS |
| mem_reads | `covering_index_scan` | 2.58ms | 2.67ms | 1.035× | 0.90% | PASS |
| mem_reads | `groupby_scan` | 22.16ms | 24.00ms | 1.083× | 0.57% | PASS |
| mem_reads | `index_join` | 4.37ms | 5.83ms | 1.333× | 1.19% | PASS |
| mem_reads | `index_join_scan` | 2.38ms | 3.62ms | 1.519× | 3.49% | PASS |
| mem_reads | `types_table_scan` | 771.90ms | 881.53ms | 1.142× | 0.19% | PASS |
| mem_reads | `table_scan` | 876.46ms | 981.99ms | 1.120× | 0.62% | PASS |
| mem_reads | `oltp_read_only` | 72.65ms | 79.68ms | 1.097× | 0.87% | PASS |
| mem_writes | `oltp_bulk_insert` | 105.39ms | 147.80ms | 1.402× | 0.47% | PASS |
| mem_writes | `oltp_insert` | 9.63ms | 17.39ms | 1.805× | 0.58% | PASS |
| mem_writes | `oltp_update_index` | 36.23ms | 73.71ms | 2.034× | 0.56% | PASS |
| mem_writes | `oltp_update_non_index` | 23.56ms | 40.82ms | 1.733× | 1.00% | PASS |
| mem_writes | `oltp_delete_insert` | 32.03ms | 53.08ms | 1.657× | 0.76% | PASS |
| mem_writes | `oltp_write_only` | 15.68ms | 30.50ms | 1.945× | 0.45% | PASS |
| mem_writes | `types_delete_insert` | 17.10ms | 27.35ms | 1.599× | 0.70% | PASS |
| mem_writes | `oltp_read_write` | 45.90ms | 72.35ms | 1.576× | 1.04% | PASS |
| file_reads | `oltp_point_select` | 38.90ms | 25.23ms | 0.649× | 0.80% | PASS |
| file_reads | `oltp_range_select` | 10.43ms | 9.35ms | 0.896× | 1.03% | PASS |
| file_reads | `oltp_sum_range` | 9.67ms | 9.11ms | 0.942× | 1.10% | PASS |
| file_reads | `oltp_order_range` | 2.28ms | 2.22ms | 0.972× | 1.98% | PASS |
| file_reads | `oltp_distinct_range` | 2.93ms | 2.90ms | 0.990× | 0.97% | PASS |
| file_reads | `oltp_index_scan` | 5.20ms | 4.44ms | 0.854× | 1.56% | PASS |
| file_reads | `select_random_points` | 12.45ms | 10.37ms | 0.833× | 1.09% | PASS |
| file_reads | `select_random_ranges` | 4.74ms | 3.37ms | 0.711× | 1.27% | PASS |
| file_reads | `covering_index_scan` | 4.78ms | 3.37ms | 0.704× | 0.62% | PASS |
| file_reads | `groupby_scan` | 22.95ms | 24.01ms | 1.047× | 0.75% | PASS |
| file_reads | `index_join` | 5.72ms | 6.36ms | 1.111× | 0.93% | PASS |
| file_reads | `index_join_scan` | 2.80ms | 3.85ms | 1.378× | 1.25% | PASS |
| file_reads | `types_table_scan` | 775.15ms | 894.74ms | 1.154× | 0.29% | PASS |
| file_reads | `table_scan` | 879.27ms | 974.65ms | 1.108× | 0.65% | PASS |
| file_reads | `oltp_read_only` | 102.87ms | 89.31ms | 0.868× | 0.99% | PASS |
| file_writes | `oltp_bulk_insert` | 112.53ms | 158.39ms | 1.408× | 0.80% | PASS |
| file_writes | `oltp_insert` | 12.86ms | 20.45ms | 1.590× | 1.56% | PASS |
| file_writes | `oltp_update_index` | 48.65ms | 87.56ms | 1.800× | 1.48% | PASS |
| file_writes | `oltp_update_non_index` | 34.69ms | 53.95ms | 1.555× | 1.19% | PASS |
| file_writes | `oltp_delete_insert` | 42.64ms | 67.89ms | 1.592× | 1.39% | PASS |
| file_writes | `oltp_write_only` | 26.62ms | 39.78ms | 1.495× | 0.85% | PASS |
| file_writes | `types_delete_insert` | 25.08ms | 32.32ms | 1.289× | 1.73% | PASS |
| file_writes | `oltp_read_write` | 56.87ms | 80.40ms | 1.414× | 1.12% | PASS |
| ac_reads | `oltp_point_select` | 23.62ms | 24.69ms | 1.046× | 0.82% | PASS |
| ac_reads | `oltp_range_select` | 8.97ms | 9.30ms | 1.037× | 1.37% | PASS |
| ac_reads | `oltp_sum_range` | 8.39ms | 9.16ms | 1.092× | 1.29% | PASS |
| ac_reads | `oltp_order_range` | 2.17ms | 2.23ms | 1.024× | 1.28% | PASS |
| ac_reads | `oltp_distinct_range` | 2.82ms | 2.90ms | 1.031× | 0.82% | PASS |
| ac_reads | `oltp_index_scan` | 3.78ms | 4.32ms | 1.143× | 1.76% | PASS |
| ac_reads | `select_random_points` | 10.81ms | 10.02ms | 0.927× | 1.13% | PASS |
| ac_reads | `select_random_ranges` | 3.26ms | 3.26ms | 0.998× | 1.73% | PASS |
| ac_reads | `covering_index_scan` | 3.35ms | 3.35ms | 0.999× | 1.31% | PASS |
| ac_reads | `groupby_scan` | 22.82ms | 24.04ms | 1.054× | 0.79% | PASS |
| ac_reads | `index_join` | 5.05ms | 6.38ms | 1.263× | 1.21% | PASS |
| ac_reads | `index_join_scan` | 2.73ms | 3.89ms | 1.422× | 2.39% | PASS |
| ac_reads | `types_table_scan` | 776.06ms | 896.62ms | 1.155× | 0.19% | PASS |
| ac_reads | `table_scan` | 876.86ms | 974.77ms | 1.112× | 0.59% | PASS |
| ac_reads | `oltp_read_only` | 79.87ms | 88.45ms | 1.107× | 0.76% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 8.49ms | 30.18ms | 3.555× | 8.09% | PASS |
| ac_writes | `oltp_insert_ac` | 9.76ms | 39.94ms | 4.091× | 6.12% | PASS |
| ac_writes | `oltp_update_index_ac` | 10.39ms | 47.44ms | 4.566× | 3.80% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 8.73ms | 35.86ms | 4.108× | 5.14% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 9.48ms | 43.27ms | 4.565× | 3.88% | PASS |
| ac_writes | `oltp_write_only_ac` | 9.57ms | 42.20ms | 4.408× | 3.04% | PASS |
| ac_writes | `types_delete_insert_ac` | 8.52ms | 36.49ms | 4.286× | 3.80% | PASS |
| ac_writes | `oltp_read_write_ac` | 12.12ms | 47.36ms | 3.908× | 3.37% | PASS |

</details>

<details>
<summary>textpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 21.03ms | 24.98ms | 1.188× | 1.03% | PASS |
| mem_reads | `oltp_range_select` | 11.08ms | 10.39ms | 0.938× | 2.02% | PASS |
| mem_reads | `oltp_sum_range` | 11.11ms | 10.12ms | 0.910× | 1.44% | PASS |
| mem_reads | `oltp_order_range` | 2.36ms | 2.38ms | 1.008× | 1.25% | PASS |
| mem_reads | `oltp_distinct_range` | 3.00ms | 3.04ms | 1.014× | 1.50% | PASS |
| mem_reads | `oltp_index_scan` | 3.46ms | 4.71ms | 1.363× | 1.19% | PASS |
| mem_reads | `select_random_points` | 14.94ms | 17.41ms | 1.166× | 1.09% | PASS |
| mem_reads | `select_random_ranges` | 3.02ms | 3.85ms | 1.273× | 1.18% | PASS |
| mem_reads | `covering_index_scan` | 3.06ms | 3.33ms | 1.088× | 1.25% | PASS |
| mem_reads | `groupby_scan` | 23.82ms | 24.81ms | 1.042× | 0.52% | PASS |
| mem_reads | `index_join` | 5.64ms | 7.17ms | 1.272× | 1.85% | PASS |
| mem_reads | `index_join_scan` | 4.05ms | 4.84ms | 1.196× | 1.96% | PASS |
| mem_reads | `types_table_scan` | 823.47ms | 887.29ms | 1.078× | 0.79% | PASS |
| mem_reads | `table_scan` | 953.24ms | 978.26ms | 1.026× | 1.26% | PASS |
| mem_reads | `oltp_read_only` | 83.00ms | 91.08ms | 1.097× | 1.03% | PASS |
| mem_writes | `oltp_bulk_insert` | 135.00ms | 207.05ms | 1.534× | 0.39% | PASS |
| mem_writes | `oltp_insert` | 14.42ms | 24.78ms | 1.718× | 0.74% | PASS |
| mem_writes | `oltp_update_index` | 48.78ms | 90.34ms | 1.852× | 1.46% | PASS |
| mem_writes | `oltp_update_non_index` | 30.82ms | 57.38ms | 1.862× | 2.69% | PASS |
| mem_writes | `oltp_delete_insert` | 34.95ms | 69.77ms | 1.996× | 1.12% | PASS |
| mem_writes | `oltp_write_only` | 20.04ms | 42.08ms | 2.100× | 0.81% | PASS |
| mem_writes | `types_delete_insert` | 21.50ms | 37.51ms | 1.745× | 0.91% | PASS |
| mem_writes | `oltp_read_write` | 57.54ms | 93.77ms | 1.630× | 0.86% | PASS |
| file_reads | `oltp_point_select` | 41.62ms | 30.85ms | 0.741× | 0.83% | PASS |
| file_reads | `oltp_range_select` | 12.49ms | 10.76ms | 0.861× | 1.58% | PASS |
| file_reads | `oltp_sum_range` | 12.12ms | 10.40ms | 0.858× | 2.24% | PASS |
| file_reads | `oltp_order_range` | 2.54ms | 2.38ms | 0.937× | 2.34% | PASS |
| file_reads | `oltp_distinct_range` | 3.07ms | 2.98ms | 0.969× | 2.06% | PASS |
| file_reads | `oltp_index_scan` | 5.43ms | 4.84ms | 0.892× | 1.87% | PASS |
| file_reads | `select_random_points` | 16.22ms | 16.85ms | 1.039× | 1.98% | PASS |
| file_reads | `select_random_ranges` | 5.01ms | 4.22ms | 0.842× | 1.18% | PASS |
| file_reads | `covering_index_scan` | 5.28ms | 3.86ms | 0.731× | 1.74% | PASS |
| file_reads | `groupby_scan` | 23.84ms | 24.83ms | 1.041× | 0.68% | PASS |
| file_reads | `index_join` | 6.98ms | 8.34ms | 1.194× | 3.11% | PASS |
| file_reads | `index_join_scan` | 4.44ms | 5.21ms | 1.175× | 3.51% | PASS |
| file_reads | `types_table_scan` | 822.02ms | 902.35ms | 1.098× | 1.51% | PASS |
| file_reads | `table_scan` | 905.52ms | 975.71ms | 1.078× | 1.72% | PASS |
| file_reads | `oltp_read_only` | 110.90ms | 98.19ms | 0.885× | 0.96% | PASS |
| file_writes | `oltp_bulk_insert` | 145.17ms | 223.57ms | 1.540× | 0.85% | PASS |
| file_writes | `oltp_insert` | 21.95ms | 31.87ms | 1.451× | 1.26% | PASS |
| file_writes | `oltp_update_index` | 67.48ms | 109.47ms | 1.622× | 1.30% | PASS |
| file_writes | `oltp_update_non_index` | 47.73ms | 72.72ms | 1.524× | 1.66% | PASS |
| file_writes | `oltp_delete_insert` | 51.63ms | 84.11ms | 1.629× | 1.08% | PASS |
| file_writes | `oltp_write_only` | 34.32ms | 54.09ms | 1.576× | 1.34% | PASS |
| file_writes | `types_delete_insert` | 31.99ms | 45.89ms | 1.435× | 1.72% | PASS |
| file_writes | `oltp_read_write` | 73.43ms | 105.73ms | 1.440× | 1.26% | PASS |
| ac_reads | `oltp_point_select` | 26.81ms | 31.03ms | 1.157× | 1.26% | PASS |
| ac_reads | `oltp_range_select` | 11.57ms | 10.93ms | 0.944× | 1.40% | PASS |
| ac_reads | `oltp_sum_range` | 11.41ms | 10.65ms | 0.933× | 1.50% | PASS |
| ac_reads | `oltp_order_range` | 2.38ms | 2.35ms | 0.985× | 1.65% | PASS |
| ac_reads | `oltp_distinct_range` | 2.99ms | 2.99ms | 0.999× | 1.40% | PASS |
| ac_reads | `oltp_index_scan` | 4.05ms | 4.92ms | 1.214× | 1.75% | PASS |
| ac_reads | `select_random_points` | 15.30ms | 17.43ms | 1.139× | 1.86% | PASS |
| ac_reads | `select_random_ranges` | 3.78ms | 4.28ms | 1.132× | 2.53% | PASS |
| ac_reads | `covering_index_scan` | 4.01ms | 3.85ms | 0.960× | 2.84% | PASS |
| ac_reads | `groupby_scan` | 23.63ms | 24.74ms | 1.047× | 0.52% | PASS |
| ac_reads | `index_join` | 6.37ms | 7.85ms | 1.232× | 3.53% | PASS |
| ac_reads | `index_join_scan` | 4.49ms | 5.04ms | 1.121× | 2.49% | PASS |
| ac_reads | `types_table_scan` | 819.73ms | 897.00ms | 1.094× | 1.24% | PASS |
| ac_reads | `table_scan` | 947.06ms | 976.50ms | 1.031× | 4.01% | PASS |
| ac_reads | `oltp_read_only` | 92.55ms | 100.22ms | 1.083× | 1.28% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 8.83ms | 29.57ms | 3.348× | 4.42% | PASS |
| ac_writes | `oltp_insert_ac` | 11.51ms | 44.23ms | 3.843× | 9.09% | PASS |
| ac_writes | `oltp_update_index_ac` | 14.09ms | 57.78ms | 4.100× | 10.69% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 9.04ms | 37.89ms | 4.192× | 8.35% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 9.99ms | 44.56ms | 4.462× | 5.17% | PASS |
| ac_writes | `oltp_write_only_ac` | 10.22ms | 43.09ms | 4.216× | 5.10% | PASS |
| ac_writes | `types_delete_insert_ac` | 8.67ms | 37.97ms | 4.381× | 8.36% | PASS |
| ac_writes | `oltp_read_write_ac` | 12.92ms | 47.72ms | 3.694× | 4.26% | PASS |

</details>

<details>
<summary>blobpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 20.06ms | 23.83ms | 1.188× | 0.97% | PASS |
| mem_reads | `oltp_range_select` | 10.05ms | 9.76ms | 0.971× | 1.87% | PASS |
| mem_reads | `oltp_sum_range` | 10.01ms | 9.53ms | 0.952× | 1.66% | PASS |
| mem_reads | `oltp_order_range` | 2.16ms | 2.22ms | 1.030× | 2.84% | PASS |
| mem_reads | `oltp_distinct_range` | 2.87ms | 2.94ms | 1.025× | 1.50% | PASS |
| mem_reads | `oltp_index_scan` | 3.34ms | 4.52ms | 1.355× | 1.24% | PASS |
| mem_reads | `select_random_points` | 14.45ms | 16.88ms | 1.168× | 0.88% | PASS |
| mem_reads | `select_random_ranges` | 2.94ms | 3.79ms | 1.290× | 0.99% | PASS |
| mem_reads | `covering_index_scan` | 2.81ms | 3.16ms | 1.124× | 1.04% | PASS |
| mem_reads | `groupby_scan` | 23.30ms | 24.58ms | 1.055× | 0.40% | PASS |
| mem_reads | `index_join` | 5.41ms | 7.52ms | 1.390× | 3.21% | PASS |
| mem_reads | `index_join_scan` | 3.46ms | 4.98ms | 1.439× | 1.94% | PASS |
| mem_reads | `types_table_scan` | 799.79ms | 882.35ms | 1.103× | 1.28% | PASS |
| mem_reads | `table_scan` | 940.40ms | 973.74ms | 1.035× | 1.06% | PASS |
| mem_reads | `oltp_read_only` | 85.41ms | 93.83ms | 1.099× | 1.11% | PASS |
| mem_writes | `oltp_bulk_insert` | 137.42ms | 206.90ms | 1.506× | 0.40% | PASS |
| mem_writes | `oltp_insert` | 13.05ms | 25.93ms | 1.987× | 0.72% | PASS |
| mem_writes | `oltp_update_index` | 49.18ms | 96.35ms | 1.959× | 0.92% | PASS |
| mem_writes | `oltp_update_non_index` | 32.88ms | 59.66ms | 1.815× | 1.05% | PASS |
| mem_writes | `oltp_delete_insert` | 33.65ms | 70.83ms | 2.105× | 0.75% | PASS |
| mem_writes | `oltp_write_only` | 19.39ms | 43.48ms | 2.243× | 1.07% | PASS |
| mem_writes | `types_delete_insert` | 21.11ms | 38.05ms | 1.802× | 0.83% | PASS |
| mem_writes | `oltp_read_write` | 57.58ms | 96.08ms | 1.669× | 1.22% | PASS |
| file_reads | `oltp_point_select` | 41.67ms | 31.25ms | 0.750× | 0.77% | PASS |
| file_reads | `oltp_range_select` | 12.28ms | 10.73ms | 0.873× | 0.90% | PASS |
| file_reads | `oltp_sum_range` | 12.50ms | 10.56ms | 0.845× | 1.10% | PASS |
| file_reads | `oltp_order_range` | 2.50ms | 2.40ms | 0.959× | 2.62% | PASS |
| file_reads | `oltp_distinct_range` | 3.17ms | 3.07ms | 0.967× | 1.88% | PASS |
| file_reads | `oltp_index_scan` | 5.59ms | 5.35ms | 0.957× | 1.88% | PASS |
| file_reads | `select_random_points` | 16.77ms | 17.75ms | 1.058× | 1.40% | PASS |
| file_reads | `select_random_ranges` | 5.03ms | 4.34ms | 0.863× | 1.68% | PASS |
| file_reads | `covering_index_scan` | 5.02ms | 3.79ms | 0.755× | 1.72% | PASS |
| file_reads | `groupby_scan` | 23.24ms | 24.59ms | 1.058× | 0.51% | PASS |
| file_reads | `index_join` | 6.63ms | 7.61ms | 1.148× | 1.78% | PASS |
| file_reads | `index_join_scan` | 3.72ms | 5.05ms | 1.358× | 2.49% | PASS |
| file_reads | `types_table_scan` | 813.20ms | 895.24ms | 1.101× | 0.87% | PASS |
| file_reads | `table_scan` | 935.39ms | 978.05ms | 1.046× | 2.93% | PASS |
| file_reads | `oltp_read_only` | 110.56ms | 98.56ms | 0.891× | 1.17% | PASS |
| file_writes | `oltp_bulk_insert` | 146.20ms | 220.27ms | 1.507× | 0.91% | PASS |
| file_writes | `oltp_insert` | 18.21ms | 32.52ms | 1.786× | 1.32% | PASS |
| file_writes | `oltp_update_index` | 62.85ms | 108.30ms | 1.723× | 1.44% | PASS |
| file_writes | `oltp_update_non_index` | 44.86ms | 69.52ms | 1.550× | 1.97% | PASS |
| file_writes | `oltp_delete_insert` | 47.29ms | 84.08ms | 1.778× | 1.52% | PASS |
| file_writes | `oltp_write_only` | 30.56ms | 53.41ms | 1.748× | 1.53% | PASS |
| file_writes | `types_delete_insert` | 29.83ms | 44.16ms | 1.481× | 2.25% | PASS |
| file_writes | `oltp_read_write` | 66.86ms | 101.27ms | 1.515× | 1.57% | PASS |
| ac_reads | `oltp_point_select` | 26.43ms | 30.25ms | 1.145× | 0.89% | PASS |
| ac_reads | `oltp_range_select` | 10.51ms | 10.40ms | 0.990× | 2.27% | PASS |
| ac_reads | `oltp_sum_range` | 9.84ms | 9.98ms | 1.014× | 3.24% | PASS |
| ac_reads | `oltp_order_range` | 2.26ms | 2.27ms | 1.002× | 2.01% | PASS |
| ac_reads | `oltp_distinct_range` | 2.81ms | 2.93ms | 1.045× | 2.59% | PASS |
| ac_reads | `oltp_index_scan` | 3.80ms | 4.62ms | 1.214× | 1.69% | PASS |
| ac_reads | `select_random_points` | 14.25ms | 16.36ms | 1.148× | 2.03% | PASS |
| ac_reads | `select_random_ranges` | 3.49ms | 4.14ms | 1.185× | 1.95% | PASS |
| ac_reads | `covering_index_scan` | 3.54ms | 3.49ms | 0.985× | 1.13% | PASS |
| ac_reads | `groupby_scan` | 22.63ms | 24.21ms | 1.070× | 0.48% | PASS |
| ac_reads | `index_join` | 5.58ms | 7.04ms | 1.262× | 1.72% | PASS |
| ac_reads | `index_join_scan` | 2.94ms | 4.37ms | 1.487× | 6.44% | PASS |
| ac_reads | `types_table_scan` | 803.97ms | 888.04ms | 1.105× | 0.77% | PASS |
| ac_reads | `table_scan` | 932.29ms | 970.40ms | 1.041× | 1.39% | PASS |
| ac_reads | `oltp_read_only` | 88.40ms | 97.62ms | 1.104× | 0.99% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 8.73ms | 30.62ms | 3.507× | 7.25% | PASS |
| ac_writes | `oltp_insert_ac` | 9.74ms | 42.97ms | 4.410× | 3.64% | PASS |
| ac_writes | `oltp_update_index_ac` | 10.66ms | 48.86ms | 4.582× | 3.35% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 8.82ms | 33.84ms | 3.836× | 3.91% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 9.44ms | 44.06ms | 4.669× | 2.54% | PASS |
| ac_writes | `oltp_write_only_ac` | 9.58ms | 42.38ms | 4.426× | 3.82% | PASS |
| ac_writes | `types_delete_insert_ac` | 8.48ms | 37.92ms | 4.471× | 8.42% | PASS |
| ac_writes | `oltp_read_write_ac` | 12.56ms | 47.87ms | 3.812× | 3.85% | PASS |

</details>

<details>
<summary>compositepk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 25.56ms | 28.71ms | 1.123× | 1.51% | PASS |
| mem_reads | `oltp_range_select` | 15.39ms | 16.36ms | 1.063× | 2.07% | PASS |
| mem_reads | `oltp_sum_range` | 13.55ms | 15.20ms | 1.122× | 1.52% | PASS |
| mem_reads | `oltp_order_range` | 3.26ms | 3.20ms | 0.981× | 1.56% | PASS |
| mem_reads | `oltp_distinct_range` | 4.06ms | 4.00ms | 0.984× | 1.01% | PASS |
| mem_reads | `oltp_index_scan` | 3.82ms | 4.66ms | 1.217× | 1.88% | PASS |
| mem_reads | `select_random_points` | 21.61ms | 23.16ms | 1.072× | 2.69% | PASS |
| mem_reads | `select_random_ranges` | 6.04ms | 6.51ms | 1.078× | 1.53% | PASS |
| mem_reads | `covering_index_scan` | 3.35ms | 3.43ms | 1.025× | 3.09% | PASS |
| mem_reads | `groupby_scan` | 30.16ms | 30.82ms | 1.022× | 0.91% | PASS |
| mem_reads | `index_join` | 6.34ms | 7.83ms | 1.234× | 1.89% | PASS |
| mem_reads | `index_join_scan` | 3.30ms | 4.48ms | 1.356× | 1.44% | PASS |
| mem_reads | `types_table_scan` | 862.84ms | 976.80ms | 1.132× | 0.39% | PASS |
| mem_reads | `table_scan` | 975.22ms | 1.05s | 1.081× | 0.32% | PASS |
| mem_reads | `oltp_read_only` | 121.74ms | 128.97ms | 1.059× | 1.49% | PASS |
| mem_writes | `oltp_bulk_insert` | 188.75ms | 266.47ms | 1.412× | 0.78% | PASS |
| mem_writes | `oltp_insert` | 14.95ms | 28.86ms | 1.930× | 0.81% | PASS |
| mem_writes | `oltp_update_index` | 56.65ms | 99.69ms | 1.760× | 1.55% | PASS |
| mem_writes | `oltp_update_non_index` | 43.72ms | 69.77ms | 1.596× | 1.91% | PASS |
| mem_writes | `oltp_delete_insert` | 41.22ms | 79.34ms | 1.925× | 1.80% | PASS |
| mem_writes | `oltp_write_only` | 22.79ms | 49.73ms | 2.182× | 1.84% | PASS |
| mem_writes | `types_delete_insert` | 27.73ms | 43.78ms | 1.579× | 1.76% | PASS |
| mem_writes | `oltp_read_write` | 80.20ms | 117.76ms | 1.468× | 2.80% | PASS |
| file_reads | `oltp_point_select` | 94.50ms | 51.94ms | 0.550× | 0.87% | PASS |
| file_reads | `oltp_range_select` | 23.23ms | 18.67ms | 0.804× | 2.27% | PASS |
| file_reads | `oltp_sum_range` | 21.61ms | 17.67ms | 0.817× | 1.22% | PASS |
| file_reads | `oltp_order_range` | 4.12ms | 3.51ms | 0.852× | 0.87% | PASS |
| file_reads | `oltp_distinct_range` | 4.92ms | 4.33ms | 0.881× | 1.24% | PASS |
| file_reads | `oltp_index_scan` | 11.01ms | 7.28ms | 0.661× | 0.68% | PASS |
| file_reads | `select_random_points` | 28.30ms | 25.50ms | 0.901× | 1.60% | PASS |
| file_reads | `select_random_ranges` | 13.00ms | 8.88ms | 0.683× | 0.64% | PASS |
| file_reads | `covering_index_scan` | 10.67ms | 5.97ms | 0.560× | 0.94% | PASS |
| file_reads | `groupby_scan` | 31.11ms | 31.74ms | 1.020× | 0.76% | PASS |
| file_reads | `index_join` | 10.33ms | 9.76ms | 0.945× | 0.98% | PASS |
| file_reads | `index_join_scan` | 4.24ms | 4.92ms | 1.161× | 1.36% | PASS |
| file_reads | `types_table_scan` | 871.74ms | 982.46ms | 1.127× | 0.46% | PASS |
| file_reads | `table_scan` | 983.96ms | 1.05s | 1.070× | 0.66% | PASS |
| file_reads | `oltp_read_only` | 219.24ms | 162.03ms | 0.739× | 0.90% | PASS |
| file_writes | `oltp_bulk_insert` | 231.01ms | 320.39ms | 1.387× | 3.81% | PASS |
| file_writes | `oltp_insert` | 28.59ms | 45.60ms | 1.595× | 18.39% | PASS |
| file_writes | `oltp_update_index` | 154.08ms | 165.92ms | 1.077× | 3.86% | PASS |
| file_writes | `oltp_update_non_index` | 130.97ms | 119.24ms | 0.910× | 0.84% | PASS |
| file_writes | `oltp_delete_insert` | 131.04ms | 133.55ms | 1.019× | 2.52% | PASS |
| file_writes | `oltp_write_only` | 91.18ms | 98.74ms | 1.083× | 1.62% | PASS |
| file_writes | `types_delete_insert` | 80.42ms | 82.31ms | 1.024× | 4.34% | PASS |
| file_writes | `oltp_read_write` | 144.92ms | 169.09ms | 1.167× | 2.90% | PASS |
| ac_reads | `oltp_point_select` | 46.83ms | 51.91ms | 1.108× | 0.75% | PASS |
| ac_reads | `oltp_range_select` | 18.08ms | 18.72ms | 1.035× | 1.14% | PASS |
| ac_reads | `oltp_sum_range` | 16.04ms | 17.58ms | 1.096× | 0.71% | PASS |
| ac_reads | `oltp_order_range` | 3.63ms | 3.50ms | 0.961× | 1.04% | PASS |
| ac_reads | `oltp_distinct_range` | 4.43ms | 4.31ms | 0.974× | 0.86% | PASS |
| ac_reads | `oltp_index_scan` | 6.43ms | 7.30ms | 1.135× | 1.10% | PASS |
| ac_reads | `select_random_points` | 24.58ms | 25.83ms | 1.051× | 2.93% | PASS |
| ac_reads | `select_random_ranges` | 8.45ms | 8.93ms | 1.058× | 1.25% | PASS |
| ac_reads | `covering_index_scan` | 6.00ms | 6.01ms | 1.001× | 0.92% | PASS |
| ac_reads | `groupby_scan` | 30.62ms | 31.76ms | 1.037× | 0.75% | PASS |
| ac_reads | `index_join` | 7.90ms | 9.78ms | 1.239× | 0.62% | PASS |
| ac_reads | `index_join_scan` | 3.73ms | 4.93ms | 1.321× | 1.22% | PASS |
| ac_reads | `types_table_scan` | 871.89ms | 983.09ms | 1.128× | 0.71% | PASS |
| ac_reads | `table_scan` | 979.52ms | 1.05s | 1.073× | 0.52% | PASS |
| ac_reads | `oltp_read_only` | 151.50ms | 161.84ms | 1.068× | 0.83% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 19.55ms | 51.73ms | 2.646× | 7.66% | PASS |
| ac_writes | `oltp_insert_ac` | 23.14ms | 73.21ms | 3.164× | 10.58% | PASS |
| ac_writes | `oltp_update_index_ac` | 25.25ms | 79.20ms | 3.137× | 3.85% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 19.36ms | 64.33ms | 3.324× | 6.22% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 22.28ms | 73.36ms | 3.292× | 9.24% | PASS |
| ac_writes | `oltp_write_only_ac` | 22.68ms | 75.45ms | 3.326× | 8.59% | PASS |
| ac_writes | `types_delete_insert_ac` | 24.02ms | 63.13ms | 2.628× | 10.18% | PASS |
| ac_writes | `oltp_read_write_ac` | 26.43ms | 82.50ms | 3.121× | 10.21% | PASS |

</details>

## Version-control latency

Wall time: 1m 45s. Samples per benchmark: 101.

| Benchmark | Median | Ceiling | Ceiling used | MAD | Result |
|---|---:|---:|---:|---:|---|
| `status_clean_many_tables` | 59.80ms | 200.00ms | 29.9% | 0.72% | PASS |
| `status_dirty_many_tables` | 63.33ms | 200.00ms | 31.7% | 1.13% | PASS |
| `diff_regular_working_one_table` | 57.10ms | 150.00ms | 38.1% | 1.05% | PASS |
| `diff_regular_working_many_tables` | 67.88ms | 200.00ms | 33.9% | 0.64% | PASS |
| `diff_stat_working_many_tables` | 68.04ms | 200.00ms | 34.0% | 0.58% | PASS |
| `diff_schema_working_many_tables` | 68.26ms | 200.00ms | 34.1% | 0.51% | PASS |
| `branch_list_many_branches` | 17.91ms | 100.00ms | 17.9% | 1.31% | PASS |
| `branch_create_delete` | 19.74ms | 100.00ms | 19.7% | 1.37% | PASS |
| `checkout_branch_clean` | 44.13ms | 200.00ms | 22.1% | 1.01% | PASS |
| `merge_data_no_conflicts` | 22.65ms | 150.00ms | 15.1% | 1.17% | PASS |
| `merge_schema_no_conflicts` | 17.37ms | 100.00ms | 17.4% | 1.28% | PASS |
| `merge_data_conflicts` | 73.96ms | 250.00ms | 29.6% | 0.37% | PASS |
| `merge_data_conflicts_with_resolve` | 74.31ms | 250.00ms | 29.7% | 0.75% | PASS |

Version-control ceiling result: **PASS**.

## Reproducing

The workload definitions live in `test/sysbench_compare*.sh` and `test/vc_perf_ceiling.sh`. The nightly workflow retains the complete raw samples and generated reports as Actions artifacts for 30 days.
