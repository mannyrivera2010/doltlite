# DoltLite Performance Report

> Nightly result: **PASS**
>
> Generated: 2026-12-11 04:26 UTC
>
> Commit: [`c741ef549a0c986248e405c3eee0625ff3b55613`](https://github.com/dolthub/doltlite/commit/c741ef549a0c986248e405c3eee0625ff3b55613)
>
> Runner: ubuntu26 20261129.15.1
>
> [GitHub Actions run](https://github.com/mannyrivera2010/doltlite/actions/runs/48701151417)

This report compares optimized DoltLite against stock SQLite on the same GitHub-hosted runner. Baseline and candidate execution order alternates on each repetition. Reported timings are medians; MAD is the median absolute deviation and describes run-to-run noise.

## SQL workload summary

| Key shape | Workloads | Samples/workload | Wall time | SQLite median total | DoltLite median total | Ratio | Median paired-ratio MAD | Result |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| int | 69 | 55 | 1h 14m 19s | 9.43s | 11.86s | 1.258× | 1.91% | **PASS** |
| textpk | 69 | 55 | 1h 33m 18s | 10.88s | 11.88s | 1.092× | 1.39% | **PASS** |
| blobpk | 69 | 55 | 55m 33s | 6.56s | 7.78s | 1.185× | 2.03% | **PASS** |
| compositepk | 69 | 55 | 1h 27m 14s | 9.72s | 11.92s | 1.226× | 1.82% | **PASS** |

The absolute ceiling is 2.5× per ordinary workload and 2.0× for a section average. Durable autocommit writes use 10.0× and 5.0× ceilings respectively.

<details>
<summary>int workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 26.42ms | 29.51ms | 1.117× | 2.83% | PASS |
| mem_reads | `oltp_range_select` | 11.81ms | 12.58ms | 1.065× | 1.96% | PASS |
| mem_reads | `oltp_sum_range` | 10.74ms | 12.43ms | 1.158× | 1.78% | PASS |
| mem_reads | `oltp_order_range` | 2.83ms | 3.12ms | 1.102× | 1.20% | PASS |
| mem_reads | `oltp_distinct_range` | 3.77ms | 4.21ms | 1.116× | 1.02% | PASS |
| mem_reads | `oltp_index_scan` | 4.18ms | 5.50ms | 1.316× | 1.82% | PASS |
| mem_reads | `select_random_points` | 12.51ms | 11.29ms | 0.903× | 3.09% | PASS |
| mem_reads | `select_random_ranges` | 3.27ms | 3.99ms | 1.221× | 1.47% | PASS |
| mem_reads | `covering_index_scan` | 4.14ms | 4.33ms | 1.047× | 1.91% | PASS |
| mem_reads | `groupby_scan` | 31.86ms | 34.65ms | 1.088× | 1.73% | PASS |
| mem_reads | `index_join` | 6.22ms | 8.52ms | 1.368× | 2.86% | PASS |
| mem_reads | `index_join_scan` | 3.65ms | 4.56ms | 1.250× | 3.43% | PASS |
| mem_reads | `types_table_scan` | 1.09s | 1.33s | 1.228× | 1.42% | PASS |
| mem_reads | `table_scan` | 1.23s | 1.46s | 1.186× | 1.65% | PASS |
| mem_reads | `oltp_read_only` | 111.39ms | 125.78ms | 1.129× | 1.43% | PASS |
| mem_writes | `oltp_bulk_insert` | 176.98ms | 253.51ms | 1.432× | 1.06% | PASS |
| mem_writes | `oltp_insert` | 15.36ms | 28.58ms | 1.861× | 1.18% | PASS |
| mem_writes | `oltp_update_index` | 55.13ms | 113.52ms | 2.059× | 3.57% | PASS |
| mem_writes | `oltp_update_non_index` | 38.51ms | 64.79ms | 1.682× | 2.77% | PASS |
| mem_writes | `oltp_delete_insert` | 49.44ms | 86.24ms | 1.744× | 2.79% | PASS |
| mem_writes | `oltp_write_only` | 24.30ms | 49.51ms | 2.037× | 2.83% | PASS |
| mem_writes | `types_delete_insert` | 27.84ms | 44.36ms | 1.593× | 2.21% | PASS |
| mem_writes | `oltp_read_write` | 80.77ms | 119.54ms | 1.480× | 2.84% | PASS |
| file_reads | `oltp_point_select` | 97.02ms | 54.35ms | 0.560× | 1.35% | PASS |
| file_reads | `oltp_range_select` | 19.25ms | 15.08ms | 0.784× | 1.40% | PASS |
| file_reads | `oltp_sum_range` | 18.29ms | 14.95ms | 0.817× | 1.62% | PASS |
| file_reads | `oltp_order_range` | 3.78ms | 3.49ms | 0.923× | 1.69% | PASS |
| file_reads | `oltp_distinct_range` | 4.78ms | 4.60ms | 0.963× | 1.75% | PASS |
| file_reads | `oltp_index_scan` | 11.60ms | 8.03ms | 0.692× | 2.07% | PASS |
| file_reads | `select_random_points` | 20.79ms | 13.99ms | 0.673× | 2.91% | PASS |
| file_reads | `select_random_ranges` | 10.35ms | 6.42ms | 0.620× | 0.98% | PASS |
| file_reads | `covering_index_scan` | 11.61ms | 6.89ms | 0.593× | 3.19% | PASS |
| file_reads | `groupby_scan` | 32.91ms | 36.48ms | 1.109× | 2.44% | PASS |
| file_reads | `index_join` | 10.40ms | 9.96ms | 0.958× | 2.67% | PASS |
| file_reads | `index_join_scan` | 4.61ms | 4.92ms | 1.067× | 2.82% | PASS |
| file_reads | `types_table_scan` | 1.12s | 1.38s | 1.231× | 0.63% | PASS |
| file_reads | `table_scan` | 1.28s | 1.48s | 1.158× | 0.64% | PASS |
| file_reads | `oltp_read_only` | 217.74ms | 163.21ms | 0.750× | 0.97% | PASS |
| file_writes | `oltp_bulk_insert` | 189.00ms | 273.93ms | 1.449× | 1.19% | PASS |
| file_writes | `oltp_insert` | 22.99ms | 35.01ms | 1.523× | 2.59% | PASS |
| file_writes | `oltp_update_index` | 84.52ms | 140.72ms | 1.665× | 1.94% | PASS |
| file_writes | `oltp_update_non_index` | 62.70ms | 87.90ms | 1.402× | 1.52% | PASS |
| file_writes | `oltp_delete_insert` | 72.84ms | 108.99ms | 1.496× | 1.51% | PASS |
| file_writes | `oltp_write_only` | 48.32ms | 67.25ms | 1.392× | 1.73% | PASS |
| file_writes | `types_delete_insert` | 43.68ms | 54.09ms | 1.238× | 1.91% | PASS |
| file_writes | `oltp_read_write` | 105.22ms | 135.72ms | 1.290× | 1.50% | PASS |
| ac_reads | `oltp_point_select` | 49.42ms | 53.84ms | 1.089× | 1.18% | PASS |
| ac_reads | `oltp_range_select` | 14.79ms | 15.12ms | 1.022× | 1.52% | PASS |
| ac_reads | `oltp_sum_range` | 13.28ms | 14.98ms | 1.128× | 1.28% | PASS |
| ac_reads | `oltp_order_range` | 3.27ms | 3.47ms | 1.062× | 3.08% | PASS |
| ac_reads | `oltp_distinct_range` | 4.28ms | 4.57ms | 1.069× | 1.64% | PASS |
| ac_reads | `oltp_index_scan` | 6.79ms | 8.00ms | 1.178× | 2.12% | PASS |
| ac_reads | `select_random_points` | 15.31ms | 13.82ms | 0.903× | 2.09% | PASS |
| ac_reads | `select_random_ranges` | 5.65ms | 6.39ms | 1.131× | 1.23% | PASS |
| ac_reads | `covering_index_scan` | 7.01ms | 6.87ms | 0.981× | 2.12% | PASS |
| ac_reads | `groupby_scan` | 32.60ms | 36.73ms | 1.127× | 2.39% | PASS |
| ac_reads | `index_join` | 8.07ms | 10.01ms | 1.241× | 1.75% | PASS |
| ac_reads | `index_join_scan` | 4.28ms | 5.16ms | 1.204× | 4.98% | PASS |
| ac_reads | `types_table_scan` | 1.12s | 1.38s | 1.229× | 0.59% | PASS |
| ac_reads | `table_scan` | 1.27s | 1.48s | 1.166× | 0.69% | PASS |
| ac_reads | `oltp_read_only` | 150.47ms | 163.84ms | 1.089× | 1.19% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 21.97ms | 68.77ms | 3.131× | 7.27% | PASS |
| ac_writes | `oltp_insert_ac` | 27.37ms | 93.28ms | 3.408× | 12.78% | PASS |
| ac_writes | `oltp_update_index_ac` | 28.75ms | 103.94ms | 3.616× | 6.52% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 24.70ms | 85.21ms | 3.449× | 9.43% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 28.41ms | 100.51ms | 3.538× | 10.07% | PASS |
| ac_writes | `oltp_write_only_ac` | 25.44ms | 92.72ms | 3.645× | 6.17% | PASS |
| ac_writes | `types_delete_insert_ac` | 22.52ms | 85.04ms | 3.775× | 8.98% | PASS |
| ac_writes | `oltp_read_write_ac` | 33.20ms | 106.69ms | 3.214× | 8.06% | PASS |

</details>

<details>
<summary>textpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 29.38ms | 34.66ms | 1.180× | 1.13% | PASS |
| mem_reads | `oltp_range_select` | 14.40ms | 13.84ms | 0.961× | 1.82% | PASS |
| mem_reads | `oltp_sum_range` | 12.50ms | 13.48ms | 1.079× | 1.96% | PASS |
| mem_reads | `oltp_order_range` | 3.19ms | 3.24ms | 1.017× | 1.54% | PASS |
| mem_reads | `oltp_distinct_range` | 4.20ms | 4.23ms | 1.007× | 1.04% | PASS |
| mem_reads | `oltp_index_scan` | 4.57ms | 5.91ms | 1.294× | 2.02% | PASS |
| mem_reads | `select_random_points` | 17.89ms | 20.54ms | 1.149× | 1.33% | PASS |
| mem_reads | `select_random_ranges` | 4.09ms | 5.21ms | 1.274× | 1.38% | PASS |
| mem_reads | `covering_index_scan` | 4.83ms | 4.50ms | 0.932× | 1.69% | PASS |
| mem_reads | `groupby_scan` | 35.04ms | 34.89ms | 0.996× | 0.81% | PASS |
| mem_reads | `index_join` | 7.02ms | 9.06ms | 1.291× | 2.45% | PASS |
| mem_reads | `index_join_scan` | 4.84ms | 5.71ms | 1.179× | 2.45% | PASS |
| mem_reads | `types_table_scan` | 1.19s | 1.27s | 1.072× | 1.27% | PASS |
| mem_reads | `table_scan` | 1.47s | 1.39s | 0.946× | 4.26% | PASS |
| mem_reads | `oltp_read_only` | 122.15ms | 130.49ms | 1.068× | 1.26% | PASS |
| mem_writes | `oltp_bulk_insert` | 228.68ms | 345.16ms | 1.509× | 0.81% | PASS |
| mem_writes | `oltp_insert` | 22.07ms | 41.26ms | 1.870× | 0.71% | PASS |
| mem_writes | `oltp_update_index` | 74.93ms | 145.06ms | 1.936× | 1.37% | PASS |
| mem_writes | `oltp_update_non_index` | 51.68ms | 95.69ms | 1.851× | 1.00% | PASS |
| mem_writes | `oltp_delete_insert` | 55.73ms | 115.74ms | 2.077× | 1.69% | PASS |
| mem_writes | `oltp_write_only` | 31.48ms | 70.94ms | 2.254× | 1.31% | PASS |
| mem_writes | `types_delete_insert` | 34.52ms | 61.12ms | 1.771× | 0.85% | PASS |
| mem_writes | `oltp_read_write` | 88.99ms | 142.73ms | 1.604× | 1.81% | PASS |
| file_reads | `oltp_point_select` | 117.57ms | 64.36ms | 0.547× | 0.85% | PASS |
| file_reads | `oltp_range_select` | 23.77ms | 16.96ms | 0.714× | 2.08% | PASS |
| file_reads | `oltp_sum_range` | 21.73ms | 16.62ms | 0.765× | 1.92% | PASS |
| file_reads | `oltp_order_range` | 4.09ms | 3.58ms | 0.873× | 2.23% | PASS |
| file_reads | `oltp_distinct_range` | 5.10ms | 4.57ms | 0.897× | 1.24% | PASS |
| file_reads | `oltp_index_scan` | 13.50ms | 9.15ms | 0.678× | 1.43% | PASS |
| file_reads | `select_random_points` | 26.77ms | 23.78ms | 0.888× | 1.71% | PASS |
| file_reads | `select_random_ranges` | 12.77ms | 8.23ms | 0.644× | 1.30% | PASS |
| file_reads | `covering_index_scan` | 14.11ms | 7.78ms | 0.552× | 1.28% | PASS |
| file_reads | `groupby_scan` | 35.66ms | 35.30ms | 0.990× | 1.14% | PASS |
| file_reads | `index_join` | 12.01ms | 11.35ms | 0.945× | 1.23% | PASS |
| file_reads | `index_join_scan` | 5.97ms | 6.13ms | 1.027× | 1.62% | PASS |
| file_reads | `types_table_scan` | 1.16s | 1.26s | 1.085× | 0.82% | PASS |
| file_reads | `table_scan` | 1.36s | 1.36s | 1.004× | 1.01% | PASS |
| file_reads | `oltp_read_only` | 249.31ms | 173.00ms | 0.694× | 0.68% | PASS |
| file_writes | `oltp_bulk_insert` | 248.41ms | 379.44ms | 1.527× | 0.57% | PASS |
| file_writes | `oltp_insert` | 46.75ms | 55.01ms | 1.177× | 17.98% | PASS |
| file_writes | `oltp_update_index` | 117.39ms | 182.19ms | 1.552× | 0.94% | PASS |
| file_writes | `oltp_update_non_index` | 94.66ms | 123.19ms | 1.301× | 7.86% | PASS |
| file_writes | `oltp_delete_insert` | 92.17ms | 144.12ms | 1.564× | 1.40% | PASS |
| file_writes | `oltp_write_only` | 92.80ms | 95.05ms | 1.024× | 5.18% | PASS |
| file_writes | `types_delete_insert` | 56.08ms | 78.95ms | 1.408× | 1.31% | PASS |
| file_writes | `oltp_read_write` | 140.60ms | 165.70ms | 1.178× | 6.11% | PASS |
| ac_reads | `oltp_point_select` | 56.56ms | 64.33ms | 1.137× | 0.74% | PASS |
| ac_reads | `oltp_range_select` | 18.54ms | 17.01ms | 0.917× | 1.30% | PASS |
| ac_reads | `oltp_sum_range` | 16.11ms | 16.65ms | 1.034× | 1.17% | PASS |
| ac_reads | `oltp_order_range` | 3.70ms | 3.59ms | 0.972× | 1.34% | PASS |
| ac_reads | `oltp_distinct_range` | 4.63ms | 4.60ms | 0.993× | 0.82% | PASS |
| ac_reads | `oltp_index_scan` | 7.86ms | 9.15ms | 1.164× | 1.25% | PASS |
| ac_reads | `select_random_points` | 21.72ms | 23.87ms | 1.099× | 1.39% | PASS |
| ac_reads | `select_random_ranges` | 7.02ms | 8.27ms | 1.178× | 0.69% | PASS |
| ac_reads | `covering_index_scan` | 8.84ms | 7.79ms | 0.881× | 1.58% | PASS |
| ac_reads | `groupby_scan` | 35.48ms | 35.37ms | 0.997× | 0.52% | PASS |
| ac_reads | `index_join` | 9.67ms | 11.57ms | 1.196× | 2.09% | PASS |
| ac_reads | `index_join_scan` | 5.62ms | 6.21ms | 1.106× | 1.45% | PASS |
| ac_reads | `types_table_scan` | 1.18s | 1.27s | 1.076× | 1.30% | PASS |
| ac_reads | `table_scan` | 1.72s | 1.45s | 0.841× | 1.96% | PASS |
| ac_reads | `oltp_read_only` | 173.96ms | 178.62ms | 1.027× | 1.46% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 15.30ms | 52.23ms | 3.413× | 5.05% | PASS |
| ac_writes | `oltp_insert_ac` | 18.88ms | 69.19ms | 3.665× | 4.82% | PASS |
| ac_writes | `oltp_update_index_ac` | 20.73ms | 87.92ms | 4.241× | 4.98% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 15.95ms | 65.72ms | 4.121× | 5.55% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 18.08ms | 77.58ms | 4.291× | 4.72% | PASS |
| ac_writes | `oltp_write_only_ac` | 19.00ms | 77.88ms | 4.100× | 6.77% | PASS |
| ac_writes | `types_delete_insert_ac` | 15.12ms | 65.67ms | 4.342× | 4.39% | PASS |
| ac_writes | `oltp_read_write_ac` | 24.51ms | 85.05ms | 3.469× | 4.37% | PASS |

</details>

<details>
<summary>blobpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 18.89ms | 22.55ms | 1.193× | 2.81% | PASS |
| mem_reads | `oltp_range_select` | 9.13ms | 9.33ms | 1.022× | 5.60% | PASS |
| mem_reads | `oltp_sum_range` | 9.23ms | 9.14ms | 0.991× | 4.74% | PASS |
| mem_reads | `oltp_order_range` | 2.04ms | 2.17ms | 1.063× | 4.28% | PASS |
| mem_reads | `oltp_distinct_range` | 2.69ms | 2.85ms | 1.060× | 2.70% | PASS |
| mem_reads | `oltp_index_scan` | 3.00ms | 3.91ms | 1.302× | 3.60% | PASS |
| mem_reads | `select_random_points` | 12.26ms | 15.10ms | 1.232× | 2.43% | PASS |
| mem_reads | `select_random_ranges` | 2.62ms | 3.43ms | 1.311× | 5.84% | PASS |
| mem_reads | `covering_index_scan` | 2.78ms | 2.75ms | 0.989× | 1.37% | PASS |
| mem_reads | `groupby_scan` | 22.76ms | 24.25ms | 1.065× | 1.00% | PASS |
| mem_reads | `index_join` | 5.20ms | 6.68ms | 1.286× | 1.62% | PASS |
| mem_reads | `index_join_scan` | 2.89ms | 4.38ms | 1.516× | 6.63% | PASS |
| mem_reads | `types_table_scan` | 791.02ms | 882.62ms | 1.116× | 1.08% | PASS |
| mem_reads | `table_scan` | 908.84ms | 961.64ms | 1.058× | 2.31% | PASS |
| mem_reads | `oltp_read_only` | 76.71ms | 86.62ms | 1.129× | 1.56% | PASS |
| mem_writes | `oltp_bulk_insert` | 134.96ms | 200.45ms | 1.485× | 0.32% | PASS |
| mem_writes | `oltp_insert` | 12.71ms | 24.34ms | 1.916× | 0.72% | PASS |
| mem_writes | `oltp_update_index` | 44.51ms | 86.59ms | 1.945× | 1.05% | PASS |
| mem_writes | `oltp_update_non_index` | 30.20ms | 55.30ms | 1.831× | 1.36% | PASS |
| mem_writes | `oltp_delete_insert` | 32.15ms | 67.10ms | 2.087× | 1.07% | PASS |
| mem_writes | `oltp_write_only` | 17.70ms | 40.24ms | 2.273× | 2.01% | PASS |
| mem_writes | `types_delete_insert` | 20.23ms | 35.50ms | 1.754× | 1.08% | PASS |
| mem_writes | `oltp_read_write` | 53.08ms | 88.35ms | 1.664× | 1.57% | PASS |
| file_reads | `oltp_point_select` | 40.46ms | 29.87ms | 0.738× | 1.07% | PASS |
| file_reads | `oltp_range_select` | 11.54ms | 10.13ms | 0.878× | 2.31% | PASS |
| file_reads | `oltp_sum_range` | 11.45ms | 9.90ms | 0.865× | 2.29% | PASS |
| file_reads | `oltp_order_range` | 2.39ms | 2.26ms | 0.947× | 2.52% | PASS |
| file_reads | `oltp_distinct_range` | 3.01ms | 2.94ms | 0.977× | 1.85% | PASS |
| file_reads | `oltp_index_scan` | 5.32ms | 4.74ms | 0.890× | 2.25% | PASS |
| file_reads | `select_random_points` | 15.59ms | 16.22ms | 1.041× | 1.99% | PASS |
| file_reads | `select_random_ranges` | 4.86ms | 4.14ms | 0.852× | 2.03% | PASS |
| file_reads | `covering_index_scan` | 4.99ms | 3.50ms | 0.702× | 0.87% | PASS |
| file_reads | `groupby_scan` | 22.93ms | 24.34ms | 1.062× | 0.63% | PASS |
| file_reads | `index_join` | 6.44ms | 7.22ms | 1.121× | 2.06% | PASS |
| file_reads | `index_join_scan` | 3.67ms | 4.99ms | 1.361× | 3.92% | PASS |
| file_reads | `types_table_scan` | 796.30ms | 888.49ms | 1.116× | 0.68% | PASS |
| file_reads | `table_scan` | 927.69ms | 964.67ms | 1.040× | 1.59% | PASS |
| file_reads | `oltp_read_only` | 107.10ms | 96.62ms | 0.902× | 1.23% | PASS |
| file_writes | `oltp_bulk_insert` | 144.55ms | 214.52ms | 1.484× | 0.51% | PASS |
| file_writes | `oltp_insert` | 17.55ms | 30.98ms | 1.765× | 1.13% | PASS |
| file_writes | `oltp_update_index` | 60.49ms | 102.95ms | 1.702× | 1.58% | PASS |
| file_writes | `oltp_update_non_index` | 42.86ms | 66.59ms | 1.554× | 1.55% | PASS |
| file_writes | `oltp_delete_insert` | 45.52ms | 80.35ms | 1.765× | 2.26% | PASS |
| file_writes | `oltp_write_only` | 29.08ms | 51.13ms | 1.758× | 2.04% | PASS |
| file_writes | `types_delete_insert` | 28.99ms | 42.05ms | 1.450× | 2.17% | PASS |
| file_writes | `oltp_read_write` | 63.88ms | 98.65ms | 1.544× | 1.38% | PASS |
| ac_reads | `oltp_point_select` | 25.25ms | 29.59ms | 1.172× | 1.69% | PASS |
| ac_reads | `oltp_range_select` | 9.26ms | 10.06ms | 1.087× | 5.39% | PASS |
| ac_reads | `oltp_sum_range` | 9.25ms | 9.77ms | 1.056× | 5.36% | PASS |
| ac_reads | `oltp_order_range` | 2.12ms | 2.23ms | 1.049× | 2.90% | PASS |
| ac_reads | `oltp_distinct_range` | 2.79ms | 2.91ms | 1.046× | 2.69% | PASS |
| ac_reads | `oltp_index_scan` | 3.75ms | 4.62ms | 1.234× | 1.94% | PASS |
| ac_reads | `select_random_points` | 13.36ms | 15.82ms | 1.185× | 2.81% | PASS |
| ac_reads | `select_random_ranges` | 3.24ms | 4.03ms | 1.242× | 2.82% | PASS |
| ac_reads | `covering_index_scan` | 3.52ms | 3.46ms | 0.982× | 1.06% | PASS |
| ac_reads | `groupby_scan` | 22.54ms | 24.24ms | 1.076× | 0.61% | PASS |
| ac_reads | `index_join` | 5.50ms | 7.04ms | 1.281× | 1.62% | PASS |
| ac_reads | `index_join_scan` | 2.98ms | 4.32ms | 1.449× | 4.15% | PASS |
| ac_reads | `types_table_scan` | 794.62ms | 888.64ms | 1.118× | 0.83% | PASS |
| ac_reads | `table_scan` | 890.62ms | 965.89ms | 1.085× | 1.22% | PASS |
| ac_reads | `oltp_read_only` | 87.81ms | 96.88ms | 1.103× | 0.88% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 8.34ms | 28.12ms | 3.370× | 6.00% | PASS |
| ac_writes | `oltp_insert_ac` | 9.33ms | 40.91ms | 4.383× | 3.88% | PASS |
| ac_writes | `oltp_update_index_ac` | 10.27ms | 47.33ms | 4.608× | 3.99% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 8.47ms | 33.58ms | 3.963× | 4.16% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 9.11ms | 42.83ms | 4.700× | 4.70% | PASS |
| ac_writes | `oltp_write_only_ac` | 9.29ms | 41.97ms | 4.519× | 3.02% | PASS |
| ac_writes | `types_delete_insert_ac` | 8.16ms | 35.78ms | 4.383× | 6.51% | PASS |
| ac_writes | `oltp_read_write_ac` | 12.06ms | 45.71ms | 3.789× | 4.02% | PASS |

</details>

<details>
<summary>compositepk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 32.53ms | 40.75ms | 1.253× | 1.93% | PASS |
| mem_reads | `oltp_range_select` | 19.40ms | 22.26ms | 1.147× | 3.24% | PASS |
| mem_reads | `oltp_sum_range` | 18.12ms | 20.93ms | 1.155× | 2.17% | PASS |
| mem_reads | `oltp_order_range` | 3.58ms | 3.92ms | 1.094× | 1.47% | PASS |
| mem_reads | `oltp_distinct_range` | 4.65ms | 5.04ms | 1.083× | 1.50% | PASS |
| mem_reads | `oltp_index_scan` | 4.60ms | 6.03ms | 1.311× | 1.55% | PASS |
| mem_reads | `select_random_points` | 27.12ms | 30.89ms | 1.139× | 2.64% | PASS |
| mem_reads | `select_random_ranges` | 7.79ms | 9.06ms | 1.163× | 1.36% | PASS |
| mem_reads | `covering_index_scan` | 4.17ms | 4.29ms | 1.030× | 1.64% | PASS |
| mem_reads | `groupby_scan` | 37.88ms | 41.66ms | 1.100× | 1.87% | PASS |
| mem_reads | `index_join` | 8.20ms | 10.70ms | 1.306× | 2.33% | PASS |
| mem_reads | `index_join_scan` | 4.10ms | 5.54ms | 1.351× | 2.57% | PASS |
| mem_reads | `types_table_scan` | 1.05s | 1.24s | 1.183× | 0.57% | PASS |
| mem_reads | `table_scan` | 1.24s | 1.35s | 1.091× | 2.21% | PASS |
| mem_reads | `oltp_read_only` | 156.41ms | 174.45ms | 1.115× | 1.60% | PASS |
| mem_writes | `oltp_bulk_insert` | 244.27ms | 360.68ms | 1.477× | 0.78% | PASS |
| mem_writes | `oltp_insert` | 18.88ms | 37.53ms | 1.988× | 0.81% | PASS |
| mem_writes | `oltp_update_index` | 67.14ms | 119.87ms | 1.785× | 1.30% | PASS |
| mem_writes | `oltp_update_non_index` | 50.93ms | 86.40ms | 1.696× | 1.48% | PASS |
| mem_writes | `oltp_delete_insert` | 50.01ms | 100.08ms | 2.001× | 1.38% | PASS |
| mem_writes | `oltp_write_only` | 27.51ms | 61.21ms | 2.225× | 1.48% | PASS |
| mem_writes | `types_delete_insert` | 32.89ms | 56.85ms | 1.728× | 1.13% | PASS |
| mem_writes | `oltp_read_write` | 107.01ms | 163.00ms | 1.523× | 1.67% | PASS |
| file_reads | `oltp_point_select` | 104.11ms | 65.12ms | 0.625× | 1.19% | PASS |
| file_reads | `oltp_range_select` | 27.89ms | 25.26ms | 0.906× | 2.01% | PASS |
| file_reads | `oltp_sum_range` | 25.83ms | 24.09ms | 0.933× | 1.69% | PASS |
| file_reads | `oltp_order_range` | 4.63ms | 4.34ms | 0.939× | 1.63% | PASS |
| file_reads | `oltp_distinct_range` | 5.73ms | 5.48ms | 0.957× | 1.19% | PASS |
| file_reads | `oltp_index_scan` | 11.93ms | 9.01ms | 0.755× | 1.94% | PASS |
| file_reads | `select_random_points` | 36.58ms | 34.94ms | 0.955× | 2.11% | PASS |
| file_reads | `select_random_ranges` | 15.30ms | 11.80ms | 0.771× | 1.23% | PASS |
| file_reads | `covering_index_scan` | 11.42ms | 7.14ms | 0.625× | 2.09% | PASS |
| file_reads | `groupby_scan` | 39.26ms | 42.71ms | 1.088× | 1.31% | PASS |
| file_reads | `index_join` | 12.45ms | 12.92ms | 1.038× | 1.82% | PASS |
| file_reads | `index_join_scan` | 5.27ms | 6.02ms | 1.142× | 2.02% | PASS |
| file_reads | `types_table_scan` | 1.06s | 1.24s | 1.167× | 1.21% | PASS |
| file_reads | `table_scan` | 1.23s | 1.35s | 1.100× | 2.51% | PASS |
| file_reads | `oltp_read_only` | 267.07ms | 213.78ms | 0.800× | 0.93% | PASS |
| file_writes | `oltp_bulk_insert` | 259.92ms | 388.87ms | 1.496× | 0.79% | PASS |
| file_writes | `oltp_insert` | 27.12ms | 48.65ms | 1.794× | 2.63% | PASS |
| file_writes | `oltp_update_index` | 103.03ms | 154.52ms | 1.500× | 1.97% | PASS |
| file_writes | `oltp_update_non_index` | 82.09ms | 111.20ms | 1.355× | 1.56% | PASS |
| file_writes | `oltp_delete_insert` | 80.32ms | 127.96ms | 1.593× | 2.07% | PASS |
| file_writes | `oltp_write_only` | 55.43ms | 84.22ms | 1.519× | 1.95% | PASS |
| file_writes | `types_delete_insert` | 51.69ms | 71.64ms | 1.386× | 2.00% | PASS |
| file_writes | `oltp_read_write` | 136.51ms | 184.80ms | 1.354× | 1.47% | PASS |
| ac_reads | `oltp_point_select` | 56.72ms | 65.20ms | 1.150× | 1.35% | PASS |
| ac_reads | `oltp_range_select` | 22.95ms | 25.16ms | 1.096× | 2.33% | PASS |
| ac_reads | `oltp_sum_range` | 20.75ms | 24.13ms | 1.163× | 2.02% | PASS |
| ac_reads | `oltp_order_range` | 4.01ms | 4.33ms | 1.082× | 1.87% | PASS |
| ac_reads | `oltp_distinct_range` | 5.09ms | 5.46ms | 1.074× | 1.80% | PASS |
| ac_reads | `oltp_index_scan` | 7.07ms | 8.89ms | 1.257× | 2.08% | PASS |
| ac_reads | `select_random_points` | 29.45ms | 35.01ms | 1.189× | 1.93% | PASS |
| ac_reads | `select_random_ranges` | 10.12ms | 11.76ms | 1.162× | 1.21% | PASS |
| ac_reads | `covering_index_scan` | 6.55ms | 6.88ms | 1.050× | 1.75% | PASS |
| ac_reads | `groupby_scan` | 38.25ms | 42.72ms | 1.117× | 1.87% | PASS |
| ac_reads | `index_join` | 9.71ms | 12.73ms | 1.311× | 1.74% | PASS |
| ac_reads | `index_join_scan` | 4.57ms | 6.11ms | 1.339× | 2.81% | PASS |
| ac_reads | `types_table_scan` | 1.05s | 1.24s | 1.173× | 1.06% | PASS |
| ac_reads | `table_scan` | 1.19s | 1.34s | 1.126× | 1.67% | PASS |
| ac_reads | `oltp_read_only` | 190.76ms | 211.54ms | 1.109× | 1.35% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 22.73ms | 68.48ms | 3.013× | 7.98% | PASS |
| ac_writes | `oltp_insert_ac` | 24.45ms | 91.92ms | 3.759× | 9.30% | PASS |
| ac_writes | `oltp_update_index_ac` | 28.29ms | 100.61ms | 3.557× | 7.22% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 23.44ms | 79.85ms | 3.406× | 10.30% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 24.56ms | 92.45ms | 3.764× | 9.15% | PASS |
| ac_writes | `oltp_write_only_ac` | 25.45ms | 93.63ms | 3.679× | 6.20% | PASS |
| ac_writes | `types_delete_insert_ac` | 22.64ms | 82.06ms | 3.624× | 10.39% | PASS |
| ac_writes | `oltp_read_write_ac` | 33.23ms | 99.06ms | 2.981× | 4.02% | PASS |

</details>

## Version-control latency

Wall time: 1m 24s. Samples per benchmark: 101.

| Benchmark | Median | Ceiling | Ceiling used | MAD | Result |
|---|---:|---:|---:|---:|---|
| `status_clean_many_tables` | 49.12ms | 200.00ms | 24.6% | 0.59% | PASS |
| `status_dirty_many_tables` | 51.68ms | 200.00ms | 25.8% | 0.74% | PASS |
| `diff_regular_working_one_table` | 46.45ms | 150.00ms | 31.0% | 0.69% | PASS |
| `diff_regular_working_many_tables` | 54.99ms | 200.00ms | 27.5% | 0.69% | PASS |
| `diff_stat_working_many_tables` | 55.16ms | 200.00ms | 27.6% | 0.58% | PASS |
| `diff_schema_working_many_tables` | 55.26ms | 200.00ms | 27.6% | 0.61% | PASS |
| `branch_list_many_branches` | 13.24ms | 100.00ms | 13.2% | 1.38% | PASS |
| `branch_create_delete` | 14.47ms | 100.00ms | 14.5% | 0.92% | PASS |
| `checkout_branch_clean` | 33.74ms | 200.00ms | 16.9% | 0.81% | PASS |
| `merge_data_no_conflicts` | 17.05ms | 150.00ms | 11.4% | 1.51% | PASS |
| `merge_schema_no_conflicts` | 12.76ms | 100.00ms | 12.8% | 1.51% | PASS |
| `merge_data_conflicts` | 58.63ms | 250.00ms | 23.5% | 0.61% | PASS |
| `merge_data_conflicts_with_resolve` | 59.21ms | 250.00ms | 23.7% | 0.44% | PASS |

Version-control ceiling result: **PASS**.

## Reproducing

The workload definitions live in `test/sysbench_compare*.sh` and `test/vc_perf_ceiling.sh`. The nightly workflow retains the complete raw samples and generated reports as Actions artifacts for 30 days.
