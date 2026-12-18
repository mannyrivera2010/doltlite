# DoltLite Performance Report

> Nightly result: **PASS**
>
> Generated: 2026-12-18 17:31 UTC
>
> Commit: [`c741ef549a0c986248e405c3eee0625ff3b55613`](https://github.com/dolthub/doltlite/commit/c741ef549a0c986248e405c3eee0625ff3b55613)
>
> Runner: ubuntu26 20261214.36.1
>
> [GitHub Actions run](https://github.com/mannyrivera2010/doltlite/actions/runs/50331769166)

This report compares optimized DoltLite against stock SQLite on the same GitHub-hosted runner. Baseline and candidate execution order alternates on each repetition. Reported timings are medians; MAD is the median absolute deviation and describes run-to-run noise.

## SQL workload summary

| Key shape | Workloads | Samples/workload | Wall time | SQLite median total | DoltLite median total | Ratio | Median paired-ratio MAD | Result |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| int | 69 | 55 | 44m 56s | 6.20s | 7.43s | 1.198× | 1.34% | **PASS** |
| textpk | 69 | 55 | 1h 34m 4s | 10.99s | 11.82s | 1.075× | 1.60% | **PASS** |
| blobpk | 69 | 55 | 1h 27m 57s | 9.34s | 11.06s | 1.183× | 1.25% | **PASS** |
| compositepk | 69 | 55 | 1h 27m 25s | 10.56s | 11.93s | 1.129× | 1.08% | **PASS** |

The absolute ceiling is 2.5× per ordinary workload and 2.0× for a section average. Durable autocommit writes use 10.0× and 5.0× ceilings respectively.

<details>
<summary>int workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 16.61ms | 17.85ms | 1.075× | 1.21% | PASS |
| mem_reads | `oltp_range_select` | 7.93ms | 8.41ms | 1.061× | 1.40% | PASS |
| mem_reads | `oltp_sum_range` | 7.15ms | 8.17ms | 1.143× | 2.42% | PASS |
| mem_reads | `oltp_order_range` | 1.94ms | 2.06ms | 1.067× | 1.43% | PASS |
| mem_reads | `oltp_distinct_range` | 2.58ms | 2.73ms | 1.059× | 1.68% | PASS |
| mem_reads | `oltp_index_scan` | 2.71ms | 3.34ms | 1.235× | 1.86% | PASS |
| mem_reads | `select_random_points` | 8.90ms | 8.67ms | 0.974× | 2.84% | PASS |
| mem_reads | `select_random_ranges` | 2.38ms | 2.53ms | 1.067× | 2.94% | PASS |
| mem_reads | `covering_index_scan` | 2.57ms | 2.66ms | 1.034× | 0.64% | PASS |
| mem_reads | `groupby_scan` | 22.19ms | 23.98ms | 1.081× | 0.52% | PASS |
| mem_reads | `index_join` | 4.42ms | 5.86ms | 1.325× | 0.87% | PASS |
| mem_reads | `index_join_scan` | 2.50ms | 3.71ms | 1.485× | 1.49% | PASS |
| mem_reads | `types_table_scan` | 772.13ms | 882.44ms | 1.143× | 0.22% | PASS |
| mem_reads | `table_scan` | 875.60ms | 972.01ms | 1.110× | 0.40% | PASS |
| mem_reads | `oltp_read_only` | 68.61ms | 78.13ms | 1.139× | 0.59% | PASS |
| mem_writes | `oltp_bulk_insert` | 104.87ms | 144.75ms | 1.380× | 0.48% | PASS |
| mem_writes | `oltp_insert` | 9.57ms | 16.83ms | 1.758× | 0.66% | PASS |
| mem_writes | `oltp_update_index` | 35.16ms | 71.67ms | 2.038× | 1.15% | PASS |
| mem_writes | `oltp_update_non_index` | 20.98ms | 37.70ms | 1.797× | 1.57% | PASS |
| mem_writes | `oltp_delete_insert` | 29.36ms | 49.77ms | 1.695× | 1.34% | PASS |
| mem_writes | `oltp_write_only` | 14.29ms | 28.95ms | 2.026× | 1.83% | PASS |
| mem_writes | `types_delete_insert` | 16.83ms | 26.70ms | 1.587× | 0.81% | PASS |
| mem_writes | `oltp_read_write` | 44.44ms | 70.38ms | 1.584× | 1.10% | PASS |
| file_reads | `oltp_point_select` | 37.88ms | 24.52ms | 0.647× | 0.72% | PASS |
| file_reads | `oltp_range_select` | 10.16ms | 9.23ms | 0.909× | 1.58% | PASS |
| file_reads | `oltp_sum_range` | 9.64ms | 9.07ms | 0.940× | 0.97% | PASS |
| file_reads | `oltp_order_range` | 2.26ms | 2.17ms | 0.961× | 1.89% | PASS |
| file_reads | `oltp_distinct_range` | 2.89ms | 2.84ms | 0.982× | 0.93% | PASS |
| file_reads | `oltp_index_scan` | 5.08ms | 4.26ms | 0.839× | 1.20% | PASS |
| file_reads | `select_random_points` | 11.58ms | 9.51ms | 0.821× | 2.98% | PASS |
| file_reads | `select_random_ranges` | 4.57ms | 3.24ms | 0.709× | 1.40% | PASS |
| file_reads | `covering_index_scan` | 4.76ms | 3.30ms | 0.694× | 1.01% | PASS |
| file_reads | `groupby_scan` | 22.84ms | 23.97ms | 1.049× | 0.63% | PASS |
| file_reads | `index_join` | 5.64ms | 6.29ms | 1.115× | 1.09% | PASS |
| file_reads | `index_join_scan` | 2.76ms | 3.79ms | 1.373× | 1.93% | PASS |
| file_reads | `types_table_scan` | 773.73ms | 893.82ms | 1.155× | 0.19% | PASS |
| file_reads | `table_scan` | 877.44ms | 971.57ms | 1.107× | 0.57% | PASS |
| file_reads | `oltp_read_only` | 100.88ms | 88.50ms | 0.877× | 0.73% | PASS |
| file_writes | `oltp_bulk_insert` | 112.18ms | 157.62ms | 1.405× | 0.68% | PASS |
| file_writes | `oltp_insert` | 12.77ms | 20.66ms | 1.619× | 1.54% | PASS |
| file_writes | `oltp_update_index` | 48.83ms | 87.47ms | 1.791× | 2.35% | PASS |
| file_writes | `oltp_update_non_index` | 34.68ms | 53.83ms | 1.552× | 1.28% | PASS |
| file_writes | `oltp_delete_insert` | 41.68ms | 66.24ms | 1.589× | 0.97% | PASS |
| file_writes | `oltp_write_only` | 26.37ms | 39.49ms | 1.497× | 1.50% | PASS |
| file_writes | `types_delete_insert` | 25.07ms | 32.36ms | 1.291× | 1.77% | PASS |
| file_writes | `oltp_read_write` | 56.43ms | 80.17ms | 1.421× | 1.07% | PASS |
| ac_reads | `oltp_point_select` | 23.73ms | 24.94ms | 1.051× | 0.96% | PASS |
| ac_reads | `oltp_range_select` | 8.89ms | 9.24ms | 1.040× | 1.57% | PASS |
| ac_reads | `oltp_sum_range` | 7.75ms | 8.83ms | 1.139× | 2.86% | PASS |
| ac_reads | `oltp_order_range` | 2.05ms | 2.13ms | 1.040× | 1.85% | PASS |
| ac_reads | `oltp_distinct_range` | 2.75ms | 2.83ms | 1.031× | 0.90% | PASS |
| ac_reads | `oltp_index_scan` | 3.69ms | 4.23ms | 1.148× | 1.54% | PASS |
| ac_reads | `select_random_points` | 10.36ms | 9.69ms | 0.935× | 2.96% | PASS |
| ac_reads | `select_random_ranges` | 3.17ms | 3.19ms | 1.004× | 2.08% | PASS |
| ac_reads | `covering_index_scan` | 3.34ms | 3.34ms | 1.000× | 0.91% | PASS |
| ac_reads | `groupby_scan` | 22.69ms | 23.96ms | 1.056× | 0.79% | PASS |
| ac_reads | `index_join` | 4.92ms | 6.29ms | 1.279× | 0.90% | PASS |
| ac_reads | `index_join_scan` | 2.40ms | 3.43ms | 1.425× | 2.00% | PASS |
| ac_reads | `types_table_scan` | 771.61ms | 892.87ms | 1.157× | 0.25% | PASS |
| ac_reads | `table_scan` | 877.78ms | 973.23ms | 1.109× | 0.45% | PASS |
| ac_reads | `oltp_read_only` | 78.10ms | 87.78ms | 1.124× | 0.87% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 8.40ms | 28.79ms | 3.425× | 6.03% | PASS |
| ac_writes | `oltp_insert_ac` | 9.36ms | 39.22ms | 4.189× | 5.63% | PASS |
| ac_writes | `oltp_update_index_ac` | 10.04ms | 47.29ms | 4.710× | 2.97% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 8.60ms | 32.89ms | 3.827× | 5.34% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 9.16ms | 42.16ms | 4.603× | 3.75% | PASS |
| ac_writes | `oltp_write_only_ac` | 9.28ms | 40.57ms | 4.371× | 3.75% | PASS |
| ac_writes | `types_delete_insert_ac` | 8.33ms | 35.28ms | 4.235× | 5.73% | PASS |
| ac_writes | `oltp_read_write_ac` | 11.87ms | 45.99ms | 3.875× | 3.50% | PASS |

</details>

<details>
<summary>textpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 28.22ms | 32.90ms | 1.166× | 1.01% | PASS |
| mem_reads | `oltp_range_select` | 13.13ms | 13.37ms | 1.018× | 1.44% | PASS |
| mem_reads | `oltp_sum_range` | 12.83ms | 12.69ms | 0.989× | 1.60% | PASS |
| mem_reads | `oltp_order_range` | 2.94ms | 3.10ms | 1.054× | 1.50% | PASS |
| mem_reads | `oltp_distinct_range` | 3.85ms | 4.08ms | 1.060× | 1.08% | PASS |
| mem_reads | `oltp_index_scan` | 4.35ms | 5.82ms | 1.340× | 1.25% | PASS |
| mem_reads | `select_random_points` | 18.52ms | 20.92ms | 1.129× | 1.50% | PASS |
| mem_reads | `select_random_ranges` | 3.61ms | 4.84ms | 1.341× | 1.49% | PASS |
| mem_reads | `covering_index_scan` | 3.90ms | 4.27ms | 1.094× | 1.59% | PASS |
| mem_reads | `groupby_scan` | 34.59ms | 34.54ms | 0.998× | 0.67% | PASS |
| mem_reads | `index_join` | 6.84ms | 9.63ms | 1.409× | 1.27% | PASS |
| mem_reads | `index_join_scan` | 4.54ms | 5.54ms | 1.220× | 1.48% | PASS |
| mem_reads | `types_table_scan` | 1.17s | 1.24s | 1.054× | 1.51% | PASS |
| mem_reads | `table_scan` | 1.52s | 1.37s | 0.903× | 0.82% | PASS |
| mem_reads | `oltp_read_only` | 119.83ms | 127.81ms | 1.067× | 2.07% | PASS |
| mem_writes | `oltp_bulk_insert` | 183.10ms | 289.05ms | 1.579× | 0.43% | PASS |
| mem_writes | `oltp_insert` | 19.20ms | 35.43ms | 1.845× | 0.88% | PASS |
| mem_writes | `oltp_update_index` | 67.32ms | 137.97ms | 2.049× | 1.08% | PASS |
| mem_writes | `oltp_update_non_index` | 45.14ms | 83.12ms | 1.842× | 1.76% | PASS |
| mem_writes | `oltp_delete_insert` | 46.71ms | 101.75ms | 2.178× | 1.01% | PASS |
| mem_writes | `oltp_write_only` | 26.25ms | 60.48ms | 2.304× | 1.29% | PASS |
| mem_writes | `types_delete_insert` | 29.04ms | 52.55ms | 1.810× | 1.46% | PASS |
| mem_writes | `oltp_read_write` | 80.76ms | 131.70ms | 1.631× | 1.80% | PASS |
| file_reads | `oltp_point_select` | 58.48ms | 42.36ms | 0.724× | 1.23% | PASS |
| file_reads | `oltp_range_select` | 17.46ms | 14.57ms | 0.834× | 3.66% | PASS |
| file_reads | `oltp_sum_range` | 17.02ms | 13.96ms | 0.820× | 2.49% | PASS |
| file_reads | `oltp_order_range` | 3.46ms | 3.26ms | 0.944× | 1.69% | PASS |
| file_reads | `oltp_distinct_range` | 4.37ms | 4.24ms | 0.970× | 1.45% | PASS |
| file_reads | `oltp_index_scan` | 8.03ms | 6.97ms | 0.868× | 1.45% | PASS |
| file_reads | `select_random_points` | 22.56ms | 22.17ms | 0.983× | 1.51% | PASS |
| file_reads | `select_random_ranges` | 7.08ms | 5.88ms | 0.830× | 1.00% | PASS |
| file_reads | `covering_index_scan` | 8.55ms | 5.36ms | 0.626× | 1.64% | PASS |
| file_reads | `groupby_scan` | 35.41ms | 34.77ms | 0.982× | 0.73% | PASS |
| file_reads | `index_join` | 9.76ms | 10.50ms | 1.076× | 1.79% | PASS |
| file_reads | `index_join_scan` | 5.14ms | 5.84ms | 1.136× | 2.54% | PASS |
| file_reads | `types_table_scan` | 1.18s | 1.25s | 1.056× | 2.37% | PASS |
| file_reads | `table_scan` | 1.52s | 1.38s | 0.908× | 0.96% | PASS |
| file_reads | `oltp_read_only` | 166.42ms | 142.36ms | 0.855× | 1.40% | PASS |
| file_writes | `oltp_bulk_insert` | 245.88ms | 369.90ms | 1.504× | 3.45% | PASS |
| file_writes | `oltp_insert` | 61.05ms | 62.66ms | 1.026× | 4.67% | PASS |
| file_writes | `oltp_update_index` | 204.28ms | 229.84ms | 1.125× | 4.72% | PASS |
| file_writes | `oltp_update_non_index` | 159.26ms | 149.40ms | 0.938× | 3.97% | PASS |
| file_writes | `oltp_delete_insert` | 162.13ms | 179.06ms | 1.104× | 1.61% | PASS |
| file_writes | `oltp_write_only` | 121.51ms | 126.72ms | 1.043× | 4.62% | PASS |
| file_writes | `types_delete_insert` | 100.78ms | 89.66ms | 0.890× | 4.16% | PASS |
| file_writes | `oltp_read_write` | 173.31ms | 198.39ms | 1.145× | 4.75% | PASS |
| ac_reads | `oltp_point_select` | 38.63ms | 42.34ms | 1.096× | 1.56% | PASS |
| ac_reads | `oltp_range_select` | 14.89ms | 14.55ms | 0.977× | 1.78% | PASS |
| ac_reads | `oltp_sum_range` | 14.41ms | 13.94ms | 0.967× | 2.14% | PASS |
| ac_reads | `oltp_order_range` | 3.22ms | 3.27ms | 1.015× | 1.07% | PASS |
| ac_reads | `oltp_distinct_range` | 4.12ms | 4.25ms | 1.032× | 1.22% | PASS |
| ac_reads | `oltp_index_scan` | 6.17ms | 6.98ms | 1.132× | 1.39% | PASS |
| ac_reads | `select_random_points` | 20.67ms | 22.30ms | 1.079× | 1.77% | PASS |
| ac_reads | `select_random_ranges` | 5.15ms | 5.90ms | 1.146× | 1.36% | PASS |
| ac_reads | `covering_index_scan` | 6.68ms | 5.38ms | 0.806× | 1.91% | PASS |
| ac_reads | `groupby_scan` | 35.21ms | 34.81ms | 0.988× | 0.71% | PASS |
| ac_reads | `index_join` | 8.83ms | 10.56ms | 1.196× | 1.68% | PASS |
| ac_reads | `index_join_scan` | 5.11ms | 5.99ms | 1.171× | 1.81% | PASS |
| ac_reads | `types_table_scan` | 1.20s | 1.25s | 1.049× | 1.72% | PASS |
| ac_reads | `table_scan` | 1.51s | 1.38s | 0.909× | 0.77% | PASS |
| ac_reads | `oltp_read_only` | 137.09ms | 143.36ms | 1.046× | 2.64% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 28.14ms | 75.86ms | 2.696× | 3.84% | PASS |
| ac_writes | `oltp_insert_ac` | 31.76ms | 89.47ms | 2.817× | 5.89% | PASS |
| ac_writes | `oltp_update_index_ac` | 32.45ms | 105.57ms | 3.253× | 7.26% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 28.35ms | 87.54ms | 3.088× | 6.67% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 30.81ms | 98.31ms | 3.190× | 8.38% | PASS |
| ac_writes | `oltp_write_only_ac` | 31.24ms | 94.30ms | 3.018× | 6.17% | PASS |
| ac_writes | `types_delete_insert_ac` | 28.96ms | 90.17ms | 3.113× | 8.05% | PASS |
| ac_writes | `oltp_read_write_ac` | 35.25ms | 107.49ms | 3.049× | 6.15% | PASS |

</details>

<details>
<summary>blobpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 26.70ms | 31.17ms | 1.167× | 1.08% | PASS |
| mem_reads | `oltp_range_select` | 11.87ms | 12.72ms | 1.072× | 1.27% | PASS |
| mem_reads | `oltp_sum_range` | 11.63ms | 12.11ms | 1.041× | 0.94% | PASS |
| mem_reads | `oltp_order_range` | 2.75ms | 2.95ms | 1.074× | 1.11% | PASS |
| mem_reads | `oltp_distinct_range` | 3.67ms | 3.93ms | 1.073× | 0.78% | PASS |
| mem_reads | `oltp_index_scan` | 4.08ms | 5.37ms | 1.316× | 1.25% | PASS |
| mem_reads | `select_random_points` | 16.76ms | 19.29ms | 1.151× | 1.34% | PASS |
| mem_reads | `select_random_ranges` | 3.40ms | 4.61ms | 1.356× | 1.05% | PASS |
| mem_reads | `covering_index_scan` | 3.60ms | 3.94ms | 1.096× | 1.67% | PASS |
| mem_reads | `groupby_scan` | 33.03ms | 33.49ms | 1.014× | 0.89% | PASS |
| mem_reads | `index_join` | 6.34ms | 8.39ms | 1.323× | 1.26% | PASS |
| mem_reads | `index_join_scan` | 3.74ms | 5.12ms | 1.368× | 1.16% | PASS |
| mem_reads | `types_table_scan` | 1.03s | 1.16s | 1.129× | 0.26% | PASS |
| mem_reads | `table_scan` | 1.19s | 1.27s | 1.068× | 0.66% | PASS |
| mem_reads | `oltp_read_only` | 104.85ms | 118.05ms | 1.126× | 0.62% | PASS |
| mem_writes | `oltp_bulk_insert` | 184.45ms | 274.44ms | 1.488× | 0.46% | PASS |
| mem_writes | `oltp_insert` | 16.67ms | 33.16ms | 1.990× | 1.28% | PASS |
| mem_writes | `oltp_update_index` | 58.88ms | 118.06ms | 2.005× | 0.86% | PASS |
| mem_writes | `oltp_update_non_index` | 40.05ms | 73.32ms | 1.830× | 1.20% | PASS |
| mem_writes | `oltp_delete_insert` | 41.06ms | 89.33ms | 2.176× | 1.04% | PASS |
| mem_writes | `oltp_write_only` | 22.87ms | 53.79ms | 2.352× | 0.96% | PASS |
| mem_writes | `types_delete_insert` | 26.51ms | 47.97ms | 1.810× | 1.29% | PASS |
| mem_writes | `oltp_read_write` | 69.68ms | 118.88ms | 1.706× | 1.20% | PASS |
| file_reads | `oltp_point_select` | 55.13ms | 39.89ms | 0.724× | 0.80% | PASS |
| file_reads | `oltp_range_select` | 15.00ms | 13.58ms | 0.905× | 1.16% | PASS |
| file_reads | `oltp_sum_range` | 14.51ms | 12.93ms | 0.891× | 1.43% | PASS |
| file_reads | `oltp_order_range` | 3.12ms | 3.06ms | 0.980× | 1.81% | PASS |
| file_reads | `oltp_distinct_range` | 3.97ms | 4.01ms | 1.010× | 1.55% | PASS |
| file_reads | `oltp_index_scan` | 7.17ms | 6.40ms | 0.892× | 1.29% | PASS |
| file_reads | `select_random_points` | 19.64ms | 19.95ms | 1.016× | 0.70% | PASS |
| file_reads | `select_random_ranges` | 6.38ms | 5.51ms | 0.863× | 1.14% | PASS |
| file_reads | `covering_index_scan` | 6.81ms | 4.98ms | 0.731× | 1.76% | PASS |
| file_reads | `groupby_scan` | 32.76ms | 32.95ms | 1.006× | 0.79% | PASS |
| file_reads | `index_join` | 8.21ms | 9.51ms | 1.160× | 1.40% | PASS |
| file_reads | `index_join_scan` | 4.15ms | 5.33ms | 1.284× | 1.31% | PASS |
| file_reads | `types_table_scan` | 1.01s | 1.15s | 1.136× | 0.32% | PASS |
| file_reads | `table_scan` | 1.16s | 1.25s | 1.075× | 0.24% | PASS |
| file_reads | `oltp_read_only` | 143.65ms | 128.86ms | 0.897× | 0.95% | PASS |
| file_writes | `oltp_bulk_insert` | 243.91ms | 349.56ms | 1.433× | 2.72% | PASS |
| file_writes | `oltp_insert` | 59.90ms | 62.90ms | 1.050× | 7.36% | PASS |
| file_writes | `oltp_update_index` | 192.90ms | 225.86ms | 1.171× | 1.90% | PASS |
| file_writes | `oltp_update_non_index` | 149.74ms | 144.81ms | 0.967× | 1.30% | PASS |
| file_writes | `oltp_delete_insert` | 151.14ms | 171.87ms | 1.137× | 1.39% | PASS |
| file_writes | `oltp_write_only` | 120.23ms | 122.73ms | 1.021× | 6.35% | PASS |
| file_writes | `types_delete_insert` | 91.99ms | 100.02ms | 1.087× | 1.62% | PASS |
| file_writes | `oltp_read_write` | 167.70ms | 188.41ms | 1.123× | 1.61% | PASS |
| ac_reads | `oltp_point_select` | 36.49ms | 40.64ms | 1.114× | 0.76% | PASS |
| ac_reads | `oltp_range_select` | 13.23ms | 13.83ms | 1.046× | 0.67% | PASS |
| ac_reads | `oltp_sum_range` | 13.39ms | 13.39ms | 1.000× | 1.18% | PASS |
| ac_reads | `oltp_order_range` | 3.01ms | 3.14ms | 1.045× | 1.23% | PASS |
| ac_reads | `oltp_distinct_range` | 3.89ms | 4.09ms | 1.050× | 1.32% | PASS |
| ac_reads | `oltp_index_scan` | 5.50ms | 6.42ms | 1.169× | 1.24% | PASS |
| ac_reads | `select_random_points` | 18.50ms | 20.40ms | 1.103× | 1.00% | PASS |
| ac_reads | `select_random_ranges` | 4.58ms | 5.51ms | 1.204× | 1.52% | PASS |
| ac_reads | `covering_index_scan` | 5.14ms | 5.01ms | 0.974× | 2.05% | PASS |
| ac_reads | `groupby_scan` | 33.43ms | 33.76ms | 1.010× | 1.41% | PASS |
| ac_reads | `index_join` | 7.63ms | 9.81ms | 1.286× | 1.15% | PASS |
| ac_reads | `index_join_scan` | 4.13ms | 5.49ms | 1.327× | 1.57% | PASS |
| ac_reads | `types_table_scan` | 1.04s | 1.17s | 1.134× | 0.52% | PASS |
| ac_reads | `table_scan` | 1.21s | 1.29s | 1.065× | 1.06% | PASS |
| ac_reads | `oltp_read_only` | 118.54ms | 131.62ms | 1.110× | 0.83% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 28.96ms | 74.72ms | 2.580× | 3.36% | PASS |
| ac_writes | `oltp_insert_ac` | 31.23ms | 94.97ms | 3.041× | 3.37% | PASS |
| ac_writes | `oltp_update_index_ac` | 32.22ms | 105.43ms | 3.272× | 3.00% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 28.68ms | 84.28ms | 2.939× | 1.93% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 30.97ms | 98.29ms | 3.173× | 4.05% | PASS |
| ac_writes | `oltp_write_only_ac` | 31.31ms | 98.04ms | 3.131× | 6.11% | PASS |
| ac_writes | `types_delete_insert_ac` | 28.84ms | 87.91ms | 3.049× | 4.55% | PASS |
| ac_writes | `oltp_read_write_ac` | 35.19ms | 105.09ms | 2.986× | 3.83% | PASS |

</details>

<details>
<summary>compositepk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 32.46ms | 36.41ms | 1.122× | 1.06% | PASS |
| mem_reads | `oltp_range_select` | 19.69ms | 20.35ms | 1.034× | 1.40% | PASS |
| mem_reads | `oltp_sum_range` | 17.53ms | 19.67ms | 1.122× | 0.89% | PASS |
| mem_reads | `oltp_order_range` | 3.67ms | 3.83ms | 1.046× | 0.84% | PASS |
| mem_reads | `oltp_distinct_range` | 4.69ms | 4.88ms | 1.040× | 0.79% | PASS |
| mem_reads | `oltp_index_scan` | 4.67ms | 5.92ms | 1.266× | 0.96% | PASS |
| mem_reads | `select_random_points` | 26.25ms | 29.34ms | 1.118× | 0.97% | PASS |
| mem_reads | `select_random_ranges` | 7.43ms | 8.21ms | 1.105× | 0.55% | PASS |
| mem_reads | `covering_index_scan` | 4.30ms | 4.37ms | 1.017× | 1.20% | PASS |
| mem_reads | `groupby_scan` | 38.48ms | 39.71ms | 1.032× | 0.57% | PASS |
| mem_reads | `index_join` | 7.98ms | 10.48ms | 1.314× | 1.31% | PASS |
| mem_reads | `index_join_scan` | 4.14ms | 5.69ms | 1.374× | 1.13% | PASS |
| mem_reads | `types_table_scan` | 1.17s | 1.28s | 1.093× | 0.70% | PASS |
| mem_reads | `table_scan` | 1.42s | 1.39s | 0.978× | 1.31% | PASS |
| mem_reads | `oltp_read_only` | 150.74ms | 161.33ms | 1.070× | 1.42% | PASS |
| mem_writes | `oltp_bulk_insert` | 241.18ms | 347.86ms | 1.442× | 0.86% | PASS |
| mem_writes | `oltp_insert` | 19.03ms | 38.27ms | 2.011× | 0.62% | PASS |
| mem_writes | `oltp_update_index` | 70.24ms | 128.03ms | 1.823× | 1.41% | PASS |
| mem_writes | `oltp_update_non_index` | 52.58ms | 90.23ms | 1.716× | 0.81% | PASS |
| mem_writes | `oltp_delete_insert` | 50.67ms | 103.51ms | 2.043× | 0.70% | PASS |
| mem_writes | `oltp_write_only` | 27.83ms | 65.54ms | 2.355× | 0.75% | PASS |
| mem_writes | `types_delete_insert` | 33.45ms | 57.54ms | 1.721× | 0.57% | PASS |
| mem_writes | `oltp_read_write` | 101.69ms | 155.79ms | 1.532× | 1.25% | PASS |
| file_reads | `oltp_point_select` | 122.09ms | 67.23ms | 0.551× | 0.64% | PASS |
| file_reads | `oltp_range_select` | 29.12ms | 23.61ms | 0.811× | 1.19% | PASS |
| file_reads | `oltp_sum_range` | 26.72ms | 22.80ms | 0.853× | 0.62% | PASS |
| file_reads | `oltp_order_range` | 4.64ms | 4.19ms | 0.902× | 1.08% | PASS |
| file_reads | `oltp_distinct_range` | 5.68ms | 5.27ms | 0.928× | 1.31% | PASS |
| file_reads | `oltp_index_scan` | 13.65ms | 9.18ms | 0.673× | 0.90% | PASS |
| file_reads | `select_random_points` | 36.05ms | 32.99ms | 0.915× | 1.21% | PASS |
| file_reads | `select_random_ranges` | 16.45ms | 11.32ms | 0.688× | 0.85% | PASS |
| file_reads | `covering_index_scan` | 13.53ms | 7.57ms | 0.559× | 1.22% | PASS |
| file_reads | `groupby_scan` | 39.54ms | 41.14ms | 1.041× | 0.77% | PASS |
| file_reads | `index_join` | 12.97ms | 12.70ms | 0.979× | 1.01% | PASS |
| file_reads | `index_join_scan` | 5.20ms | 6.20ms | 1.191× | 1.31% | PASS |
| file_reads | `types_table_scan` | 1.17s | 1.28s | 1.091× | 1.21% | PASS |
| file_reads | `table_scan` | 1.44s | 1.39s | 0.965× | 2.35% | PASS |
| file_reads | `oltp_read_only` | 279.04ms | 206.45ms | 0.740× | 0.71% | PASS |
| file_writes | `oltp_bulk_insert` | 256.56ms | 370.23ms | 1.443× | 0.76% | PASS |
| file_writes | `oltp_insert` | 25.68ms | 48.66ms | 1.895× | 0.98% | PASS |
| file_writes | `oltp_update_index` | 99.16ms | 153.70ms | 1.550× | 1.06% | PASS |
| file_writes | `oltp_update_non_index` | 79.67ms | 111.89ms | 1.404× | 1.00% | PASS |
| file_writes | `oltp_delete_insert` | 79.69ms | 130.42ms | 1.637× | 1.17% | PASS |
| file_writes | `oltp_write_only` | 52.25ms | 87.13ms | 1.668× | 1.31% | PASS |
| file_writes | `types_delete_insert` | 51.10ms | 71.55ms | 1.400× | 1.04% | PASS |
| file_writes | `oltp_read_write` | 125.96ms | 176.87ms | 1.404× | 0.85% | PASS |
| ac_reads | `oltp_point_select` | 60.97ms | 67.36ms | 1.105× | 0.64% | PASS |
| ac_reads | `oltp_range_select` | 23.27ms | 23.71ms | 1.019× | 1.52% | PASS |
| ac_reads | `oltp_sum_range` | 20.88ms | 22.88ms | 1.096× | 1.32% | PASS |
| ac_reads | `oltp_order_range` | 4.12ms | 4.18ms | 1.015× | 0.98% | PASS |
| ac_reads | `oltp_distinct_range` | 5.14ms | 5.28ms | 1.027× | 1.13% | PASS |
| ac_reads | `oltp_index_scan` | 7.92ms | 9.18ms | 1.160× | 1.37% | PASS |
| ac_reads | `select_random_points` | 30.42ms | 33.30ms | 1.095× | 1.43% | PASS |
| ac_reads | `select_random_ranges` | 10.47ms | 11.39ms | 1.089× | 0.69% | PASS |
| ac_reads | `covering_index_scan` | 7.54ms | 7.58ms | 1.005× | 0.61% | PASS |
| ac_reads | `groupby_scan` | 38.79ms | 41.08ms | 1.059× | 1.08% | PASS |
| ac_reads | `index_join` | 10.04ms | 12.63ms | 1.259× | 1.09% | PASS |
| ac_reads | `index_join_scan` | 4.69ms | 6.18ms | 1.319× | 1.83% | PASS |
| ac_reads | `types_table_scan` | 1.14s | 1.26s | 1.111× | 0.98% | PASS |
| ac_reads | `table_scan` | 1.39s | 1.38s | 0.998× | 4.45% | PASS |
| ac_reads | `oltp_read_only` | 185.91ms | 203.71ms | 1.096× | 0.54% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 15.52ms | 50.69ms | 3.266× | 3.78% | PASS |
| ac_writes | `oltp_insert_ac` | 17.77ms | 72.68ms | 4.090× | 4.08% | PASS |
| ac_writes | `oltp_update_index_ac` | 18.54ms | 83.87ms | 4.524× | 3.41% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 15.31ms | 63.36ms | 4.138× | 6.08% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 16.64ms | 74.58ms | 4.481× | 2.44% | PASS |
| ac_writes | `oltp_write_only_ac` | 17.00ms | 73.51ms | 4.324× | 3.05% | PASS |
| ac_writes | `types_delete_insert_ac` | 14.89ms | 61.96ms | 4.160× | 4.23% | PASS |
| ac_writes | `oltp_read_write_ac` | 24.71ms | 83.38ms | 3.375× | 3.62% | PASS |

</details>

## Version-control latency

Wall time: 2m 20s. Samples per benchmark: 101.

| Benchmark | Median | Ceiling | Ceiling used | MAD | Result |
|---|---:|---:|---:|---:|---|
| `status_clean_many_tables` | 90.25ms | 200.00ms | 45.1% | 0.50% | PASS |
| `status_dirty_many_tables` | 92.92ms | 200.00ms | 46.5% | 0.25% | PASS |
| `diff_regular_working_one_table` | 85.17ms | 150.00ms | 56.8% | 0.23% | PASS |
| `diff_regular_working_many_tables` | 98.12ms | 200.00ms | 49.1% | 0.31% | PASS |
| `diff_stat_working_many_tables` | 98.37ms | 200.00ms | 49.2% | 0.40% | PASS |
| `diff_schema_working_many_tables` | 98.22ms | 200.00ms | 49.1% | 0.25% | PASS |
| `branch_list_many_branches` | 20.68ms | 100.00ms | 20.7% | 0.90% | PASS |
| `branch_create_delete` | 22.25ms | 100.00ms | 22.2% | 1.67% | PASS |
| `checkout_branch_clean` | 56.51ms | 200.00ms | 28.3% | 0.63% | PASS |
| `merge_data_no_conflicts` | 27.44ms | 150.00ms | 18.3% | 0.74% | PASS |
| `merge_schema_no_conflicts` | 19.21ms | 100.00ms | 19.2% | 0.80% | PASS |
| `merge_data_conflicts` | 122.75ms | 250.00ms | 49.1% | 0.37% | PASS |
| `merge_data_conflicts_with_resolve` | 123.13ms | 250.00ms | 49.3% | 0.30% | PASS |

Version-control ceiling result: **PASS**.

## Reproducing

The workload definitions live in `test/sysbench_compare*.sh` and `test/vc_perf_ceiling.sh`. The nightly workflow retains the complete raw samples and generated reports as Actions artifacts for 30 days.
