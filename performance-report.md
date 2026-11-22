# DoltLite Performance Report

> Nightly result: **PASS**
>
> Generated: 2026-11-22 18:52 UTC
>
> Commit: [`c741ef549a0c986248e405c3eee0625ff3b55613`](https://github.com/dolthub/doltlite/commit/c741ef549a0c986248e405c3eee0625ff3b55613)
>
> Runner: ubuntu26 20261116.88.1
>
> [GitHub Actions run](https://github.com/mannyrivera2010/doltlite/actions/runs/45048714925)

This report compares optimized DoltLite against stock SQLite on the same GitHub-hosted runner. Baseline and candidate execution order alternates on each repetition. Reported timings are medians; MAD is the median absolute deviation and describes run-to-run noise.

## SQL workload summary

| Key shape | Workloads | Samples/workload | Wall time | SQLite median total | DoltLite median total | Ratio | Median paired-ratio MAD | Result |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| int | 69 | 55 | 1h 0m 4s | 7.32s | 8.86s | 1.211× | 1.11% | **PASS** |
| textpk | 69 | 55 | 1h 31m 1s | 10.30s | 10.14s | 0.984× | 2.21% | **PASS** |
| blobpk | 69 | 55 | 55m 34s | 6.56s | 7.79s | 1.187× | 1.59% | **PASS** |
| compositepk | 69 | 55 | 1h 27m 22s | 10.57s | 11.99s | 1.135× | 1.17% | **PASS** |

The absolute ceiling is 2.5× per ordinary workload and 2.0× for a section average. Durable autocommit writes use 10.0× and 5.0× ceilings respectively.

<details>
<summary>int workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 18.68ms | 20.25ms | 1.084× | 1.18% | PASS |
| mem_reads | `oltp_range_select` | 8.04ms | 9.68ms | 1.204× | 3.16% | PASS |
| mem_reads | `oltp_sum_range` | 7.61ms | 9.21ms | 1.211× | 2.75% | PASS |
| mem_reads | `oltp_order_range` | 2.12ms | 2.41ms | 1.139× | 1.16% | PASS |
| mem_reads | `oltp_distinct_range` | 2.85ms | 3.24ms | 1.137× | 0.96% | PASS |
| mem_reads | `oltp_index_scan` | 3.11ms | 3.84ms | 1.233× | 0.89% | PASS |
| mem_reads | `select_random_points` | 9.48ms | 9.35ms | 0.986× | 1.41% | PASS |
| mem_reads | `select_random_ranges` | 2.54ms | 2.97ms | 1.171× | 2.13% | PASS |
| mem_reads | `covering_index_scan` | 2.84ms | 3.03ms | 1.068× | 1.61% | PASS |
| mem_reads | `groupby_scan` | 26.01ms | 27.95ms | 1.074× | 0.32% | PASS |
| mem_reads | `index_join` | 4.62ms | 6.20ms | 1.341× | 0.55% | PASS |
| mem_reads | `index_join_scan` | 2.53ms | 3.70ms | 1.460× | 1.07% | PASS |
| mem_reads | `types_table_scan` | 839.71ms | 1.00s | 1.193× | 0.30% | PASS |
| mem_reads | `table_scan` | 956.80ms | 1.08s | 1.130× | 0.29% | PASS |
| mem_reads | `oltp_read_only` | 79.64ms | 91.78ms | 1.152× | 0.52% | PASS |
| mem_writes | `oltp_bulk_insert` | 119.39ms | 168.24ms | 1.409× | 0.62% | PASS |
| mem_writes | `oltp_insert` | 10.84ms | 19.55ms | 1.803× | 1.05% | PASS |
| mem_writes | `oltp_update_index` | 39.11ms | 80.12ms | 2.048× | 1.03% | PASS |
| mem_writes | `oltp_update_non_index` | 25.42ms | 44.20ms | 1.739× | 0.73% | PASS |
| mem_writes | `oltp_delete_insert` | 33.56ms | 57.25ms | 1.706× | 0.83% | PASS |
| mem_writes | `oltp_write_only` | 16.48ms | 33.45ms | 2.030× | 0.96% | PASS |
| mem_writes | `types_delete_insert` | 19.05ms | 30.63ms | 1.608× | 0.94% | PASS |
| mem_writes | `oltp_read_write` | 48.61ms | 78.35ms | 1.612× | 0.88% | PASS |
| file_reads | `oltp_point_select` | 42.52ms | 27.54ms | 0.648× | 0.78% | PASS |
| file_reads | `oltp_range_select` | 10.79ms | 10.62ms | 0.984× | 1.70% | PASS |
| file_reads | `oltp_sum_range` | 10.81ms | 10.31ms | 0.954× | 1.33% | PASS |
| file_reads | `oltp_order_range` | 2.53ms | 2.59ms | 1.024× | 1.32% | PASS |
| file_reads | `oltp_distinct_range` | 3.25ms | 3.39ms | 1.045× | 0.93% | PASS |
| file_reads | `oltp_index_scan` | 5.81ms | 4.90ms | 0.843× | 2.17% | PASS |
| file_reads | `select_random_points` | 12.73ms | 10.60ms | 0.833× | 0.92% | PASS |
| file_reads | `select_random_ranges` | 5.26ms | 3.81ms | 0.725× | 1.60% | PASS |
| file_reads | `covering_index_scan` | 5.52ms | 3.97ms | 0.719× | 2.45% | PASS |
| file_reads | `groupby_scan` | 26.37ms | 28.04ms | 1.064× | 0.63% | PASS |
| file_reads | `index_join` | 6.13ms | 6.73ms | 1.098× | 1.68% | PASS |
| file_reads | `index_join_scan` | 2.91ms | 3.86ms | 1.325× | 1.28% | PASS |
| file_reads | `types_table_scan` | 840.90ms | 1.01s | 1.197× | 0.28% | PASS |
| file_reads | `table_scan` | 953.68ms | 1.08s | 1.134× | 0.33% | PASS |
| file_reads | `oltp_read_only` | 112.64ms | 101.93ms | 0.905× | 0.43% | PASS |
| file_writes | `oltp_bulk_insert` | 164.22ms | 220.47ms | 1.343× | 1.38% | PASS |
| file_writes | `oltp_insert` | 22.82ms | 33.58ms | 1.471× | 0.90% | PASS |
| file_writes | `oltp_update_index` | 130.03ms | 141.22ms | 1.086× | 1.12% | PASS |
| file_writes | `oltp_update_non_index` | 105.18ms | 95.96ms | 0.912× | 1.06% | PASS |
| file_writes | `oltp_delete_insert` | 112.51ms | 114.09ms | 1.014× | 1.25% | PASS |
| file_writes | `oltp_write_only` | 83.13ms | 77.69ms | 0.935× | 1.21% | PASS |
| file_writes | `types_delete_insert` | 72.72ms | 60.53ms | 0.832× | 2.91% | PASS |
| file_writes | `oltp_read_write` | 116.23ms | 122.82ms | 1.057× | 1.27% | PASS |
| ac_reads | `oltp_point_select` | 26.77ms | 27.87ms | 1.041× | 0.98% | PASS |
| ac_reads | `oltp_range_select` | 9.56ms | 10.76ms | 1.125× | 0.98% | PASS |
| ac_reads | `oltp_sum_range` | 9.19ms | 10.32ms | 1.124× | 1.11% | PASS |
| ac_reads | `oltp_order_range` | 2.37ms | 2.60ms | 1.096× | 1.00% | PASS |
| ac_reads | `oltp_distinct_range` | 3.11ms | 3.41ms | 1.095× | 0.76% | PASS |
| ac_reads | `oltp_index_scan` | 4.27ms | 4.85ms | 1.135× | 2.15% | PASS |
| ac_reads | `select_random_points` | 11.03ms | 10.41ms | 0.944× | 1.08% | PASS |
| ac_reads | `select_random_ranges` | 3.61ms | 3.77ms | 1.042× | 1.67% | PASS |
| ac_reads | `covering_index_scan` | 3.78ms | 3.85ms | 1.016× | 1.47% | PASS |
| ac_reads | `groupby_scan` | 26.25ms | 28.08ms | 1.070× | 0.54% | PASS |
| ac_reads | `index_join` | 5.41ms | 6.96ms | 1.287× | 1.42% | PASS |
| ac_reads | `index_join_scan` | 2.84ms | 3.91ms | 1.379× | 1.46% | PASS |
| ac_reads | `types_table_scan` | 842.18ms | 1.01s | 1.196× | 0.36% | PASS |
| ac_reads | `table_scan` | 955.90ms | 1.08s | 1.133× | 0.23% | PASS |
| ac_reads | `oltp_read_only` | 89.97ms | 102.31ms | 1.137× | 0.60% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 23.12ms | 61.52ms | 2.661× | 3.18% | PASS |
| ac_writes | `oltp_insert_ac` | 25.12ms | 74.38ms | 2.961× | 4.02% | PASS |
| ac_writes | `oltp_update_index_ac` | 25.96ms | 82.47ms | 3.177× | 4.69% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 24.12ms | 70.83ms | 2.936× | 5.00% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 24.61ms | 77.42ms | 3.146× | 4.27% | PASS |
| ac_writes | `oltp_write_only_ac` | 24.34ms | 75.41ms | 3.099× | 3.83% | PASS |
| ac_writes | `types_delete_insert_ac` | 23.34ms | 69.68ms | 2.986× | 4.67% | PASS |
| ac_writes | `oltp_read_write_ac` | 27.32ms | 81.83ms | 2.996× | 5.04% | PASS |

</details>

<details>
<summary>textpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 24.75ms | 28.27ms | 1.142× | 1.14% | PASS |
| mem_reads | `oltp_range_select` | 13.23ms | 11.33ms | 0.856× | 2.59% | PASS |
| mem_reads | `oltp_sum_range` | 11.12ms | 11.26ms | 1.012× | 2.54% | PASS |
| mem_reads | `oltp_order_range` | 2.78ms | 2.66ms | 0.957× | 2.13% | PASS |
| mem_reads | `oltp_distinct_range` | 3.56ms | 3.44ms | 0.966× | 2.47% | PASS |
| mem_reads | `oltp_index_scan` | 3.83ms | 4.94ms | 1.289× | 2.62% | PASS |
| mem_reads | `select_random_points` | 14.73ms | 16.81ms | 1.141× | 1.98% | PASS |
| mem_reads | `select_random_ranges` | 3.48ms | 4.34ms | 1.247× | 2.32% | PASS |
| mem_reads | `covering_index_scan` | 3.93ms | 3.76ms | 0.957× | 4.79% | PASS |
| mem_reads | `groupby_scan` | 27.74ms | 27.93ms | 1.007× | 1.22% | PASS |
| mem_reads | `index_join` | 5.84ms | 7.41ms | 1.268× | 3.21% | PASS |
| mem_reads | `index_join_scan` | 4.41ms | 5.18ms | 1.174× | 2.07% | PASS |
| mem_reads | `types_table_scan` | 933.15ms | 1.00s | 1.073× | 3.46% | PASS |
| mem_reads | `table_scan` | 1.07s | 1.07s | 0.996× | 1.96% | PASS |
| mem_reads | `oltp_read_only` | 102.50ms | 104.30ms | 1.018× | 2.87% | PASS |
| mem_writes | `oltp_bulk_insert` | 178.25ms | 269.61ms | 1.513× | 0.80% | PASS |
| mem_writes | `oltp_insert` | 17.38ms | 31.44ms | 1.810× | 0.87% | PASS |
| mem_writes | `oltp_update_index` | 59.58ms | 113.10ms | 1.898× | 1.35% | PASS |
| mem_writes | `oltp_update_non_index` | 41.30ms | 73.50ms | 1.780× | 1.17% | PASS |
| mem_writes | `oltp_delete_insert` | 43.38ms | 88.10ms | 2.031× | 1.37% | PASS |
| mem_writes | `oltp_write_only` | 24.89ms | 53.49ms | 2.149× | 1.34% | PASS |
| mem_writes | `types_delete_insert` | 27.36ms | 46.92ms | 1.715× | 1.31% | PASS |
| mem_writes | `oltp_read_write` | 78.94ms | 115.47ms | 1.463× | 3.10% | PASS |
| file_reads | `oltp_point_select` | 95.43ms | 52.60ms | 0.551× | 1.01% | PASS |
| file_reads | `oltp_range_select` | 21.78ms | 14.10ms | 0.647× | 2.59% | PASS |
| file_reads | `oltp_sum_range` | 19.84ms | 14.57ms | 0.735× | 3.22% | PASS |
| file_reads | `oltp_order_range` | 3.59ms | 2.94ms | 0.819× | 1.85% | PASS |
| file_reads | `oltp_distinct_range` | 4.35ms | 3.68ms | 0.846× | 1.77% | PASS |
| file_reads | `oltp_index_scan` | 11.26ms | 7.59ms | 0.674× | 1.56% | PASS |
| file_reads | `select_random_points` | 23.27ms | 19.42ms | 0.834× | 1.60% | PASS |
| file_reads | `select_random_ranges` | 10.65ms | 6.71ms | 0.631× | 0.78% | PASS |
| file_reads | `covering_index_scan` | 12.50ms | 6.46ms | 0.516× | 1.53% | PASS |
| file_reads | `groupby_scan` | 29.66ms | 28.47ms | 0.960× | 1.20% | PASS |
| file_reads | `index_join` | 10.82ms | 9.78ms | 0.904× | 2.35% | PASS |
| file_reads | `index_join_scan` | 5.29ms | 5.58ms | 1.054× | 3.00% | PASS |
| file_reads | `types_table_scan` | 1.14s | 1.06s | 0.928× | 3.38% | PASS |
| file_reads | `table_scan` | 1.51s | 1.14s | 0.754× | 2.21% | PASS |
| file_reads | `oltp_read_only` | 210.60ms | 140.86ms | 0.669× | 1.16% | PASS |
| file_writes | `oltp_bulk_insert` | 266.81ms | 372.09ms | 1.395× | 7.76% | PASS |
| file_writes | `oltp_insert` | 101.41ms | 69.35ms | 0.684× | 54.39% | PASS |
| file_writes | `oltp_update_index` | 228.28ms | 227.84ms | 0.998× | 4.52% | PASS |
| file_writes | `oltp_update_non_index` | 163.32ms | 154.58ms | 0.946× | 3.33% | PASS |
| file_writes | `oltp_delete_insert` | 185.95ms | 177.89ms | 0.957× | 2.57% | PASS |
| file_writes | `oltp_write_only` | 137.45ms | 125.62ms | 0.914× | 3.28% | PASS |
| file_writes | `types_delete_insert` | 108.59ms | 102.04ms | 0.940× | 4.00% | PASS |
| file_writes | `oltp_read_write` | 191.45ms | 186.49ms | 0.974× | 2.32% | PASS |
| ac_reads | `oltp_point_select` | 46.66ms | 52.10ms | 1.117× | 1.27% | PASS |
| ac_reads | `oltp_range_select` | 16.43ms | 13.85ms | 0.843× | 1.97% | PASS |
| ac_reads | `oltp_sum_range` | 14.32ms | 13.77ms | 0.962× | 1.97% | PASS |
| ac_reads | `oltp_order_range` | 3.21ms | 2.93ms | 0.913× | 1.52% | PASS |
| ac_reads | `oltp_distinct_range` | 3.99ms | 3.77ms | 0.946× | 1.58% | PASS |
| ac_reads | `oltp_index_scan` | 6.73ms | 7.68ms | 1.141× | 1.99% | PASS |
| ac_reads | `select_random_points` | 18.64ms | 19.56ms | 1.049× | 1.66% | PASS |
| ac_reads | `select_random_ranges` | 6.16ms | 6.88ms | 1.118× | 1.26% | PASS |
| ac_reads | `covering_index_scan` | 7.85ms | 6.46ms | 0.823× | 2.29% | PASS |
| ac_reads | `groupby_scan` | 29.06ms | 28.59ms | 0.984× | 1.41% | PASS |
| ac_reads | `index_join` | 8.52ms | 9.82ms | 1.153× | 2.02% | PASS |
| ac_reads | `index_join_scan` | 4.91ms | 5.60ms | 1.140× | 2.51% | PASS |
| ac_reads | `types_table_scan` | 1.15s | 1.06s | 0.926× | 2.55% | PASS |
| ac_reads | `table_scan` | 1.50s | 1.14s | 0.761× | 2.14% | PASS |
| ac_reads | `oltp_read_only` | 137.38ms | 139.30ms | 1.014× | 1.94% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 18.03ms | 56.71ms | 3.145× | 18.59% | PASS |
| ac_writes | `oltp_insert_ac` | 20.40ms | 76.39ms | 3.745× | 22.82% | PASS |
| ac_writes | `oltp_update_index_ac` | 22.42ms | 92.13ms | 4.109× | 18.42% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 17.91ms | 68.63ms | 3.832× | 28.16% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 19.96ms | 78.58ms | 3.936× | 12.99% | PASS |
| ac_writes | `oltp_write_only_ac` | 20.98ms | 81.54ms | 3.887× | 17.66% | PASS |
| ac_writes | `types_delete_insert_ac` | 17.60ms | 66.83ms | 3.796× | 17.54% | PASS |
| ac_writes | `oltp_read_write_ac` | 26.34ms | 85.77ms | 3.256× | 15.47% | PASS |

</details>

<details>
<summary>blobpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 18.97ms | 22.67ms | 1.195× | 2.62% | PASS |
| mem_reads | `oltp_range_select` | 9.13ms | 9.34ms | 1.022× | 5.27% | PASS |
| mem_reads | `oltp_sum_range` | 9.28ms | 9.07ms | 0.977× | 3.79% | PASS |
| mem_reads | `oltp_order_range` | 2.04ms | 2.18ms | 1.066× | 4.51% | PASS |
| mem_reads | `oltp_distinct_range` | 2.79ms | 2.88ms | 1.032× | 1.92% | PASS |
| mem_reads | `oltp_index_scan` | 3.09ms | 3.98ms | 1.290× | 2.40% | PASS |
| mem_reads | `select_random_points` | 12.98ms | 15.36ms | 1.184× | 3.77% | PASS |
| mem_reads | `select_random_ranges` | 2.72ms | 3.46ms | 1.272× | 2.88% | PASS |
| mem_reads | `covering_index_scan` | 2.78ms | 2.84ms | 1.023× | 1.46% | PASS |
| mem_reads | `groupby_scan` | 22.77ms | 24.21ms | 1.063× | 0.90% | PASS |
| mem_reads | `index_join` | 5.14ms | 6.61ms | 1.286× | 1.25% | PASS |
| mem_reads | `index_join_scan` | 2.84ms | 4.34ms | 1.528× | 5.00% | PASS |
| mem_reads | `types_table_scan` | 796.59ms | 882.14ms | 1.107× | 0.53% | PASS |
| mem_reads | `table_scan` | 892.45ms | 960.54ms | 1.076× | 1.95% | PASS |
| mem_reads | `oltp_read_only` | 77.28ms | 86.73ms | 1.122× | 0.90% | PASS |
| mem_writes | `oltp_bulk_insert` | 135.12ms | 201.47ms | 1.491× | 0.29% | PASS |
| mem_writes | `oltp_insert` | 12.76ms | 24.75ms | 1.940× | 0.72% | PASS |
| mem_writes | `oltp_update_index` | 46.62ms | 88.88ms | 1.907× | 0.88% | PASS |
| mem_writes | `oltp_update_non_index` | 31.25ms | 56.14ms | 1.797× | 0.80% | PASS |
| mem_writes | `oltp_delete_insert` | 32.94ms | 68.82ms | 2.089× | 1.03% | PASS |
| mem_writes | `oltp_write_only` | 18.57ms | 40.98ms | 2.207× | 1.03% | PASS |
| mem_writes | `types_delete_insert` | 20.36ms | 35.76ms | 1.756× | 0.70% | PASS |
| mem_writes | `oltp_read_write` | 52.81ms | 88.25ms | 1.671× | 1.50% | PASS |
| file_reads | `oltp_point_select` | 40.94ms | 30.19ms | 0.737× | 0.76% | PASS |
| file_reads | `oltp_range_select` | 11.73ms | 10.26ms | 0.874× | 1.33% | PASS |
| file_reads | `oltp_sum_range` | 11.34ms | 9.89ms | 0.872× | 2.29% | PASS |
| file_reads | `oltp_order_range` | 2.31ms | 2.24ms | 0.967× | 1.92% | PASS |
| file_reads | `oltp_distinct_range` | 3.03ms | 2.94ms | 0.968× | 1.71% | PASS |
| file_reads | `oltp_index_scan` | 5.36ms | 4.76ms | 0.889× | 1.27% | PASS |
| file_reads | `select_random_points` | 15.80ms | 16.45ms | 1.041× | 1.29% | PASS |
| file_reads | `select_random_ranges` | 4.67ms | 4.04ms | 0.865× | 2.64% | PASS |
| file_reads | `covering_index_scan` | 4.98ms | 3.46ms | 0.693× | 0.73% | PASS |
| file_reads | `groupby_scan` | 22.71ms | 24.22ms | 1.067× | 0.45% | PASS |
| file_reads | `index_join` | 6.17ms | 7.12ms | 1.154× | 1.45% | PASS |
| file_reads | `index_join_scan` | 3.15ms | 4.66ms | 1.480× | 5.34% | PASS |
| file_reads | `types_table_scan` | 797.75ms | 887.41ms | 1.112× | 0.55% | PASS |
| file_reads | `table_scan` | 890.49ms | 963.52ms | 1.082× | 1.18% | PASS |
| file_reads | `oltp_read_only` | 105.27ms | 96.09ms | 0.913× | 1.18% | PASS |
| file_writes | `oltp_bulk_insert` | 144.03ms | 214.47ms | 1.489× | 0.72% | PASS |
| file_writes | `oltp_insert` | 17.45ms | 30.73ms | 1.760× | 1.80% | PASS |
| file_writes | `oltp_update_index` | 60.33ms | 103.03ms | 1.708× | 1.33% | PASS |
| file_writes | `oltp_update_non_index` | 42.45ms | 66.06ms | 1.556× | 1.59% | PASS |
| file_writes | `oltp_delete_insert` | 45.58ms | 80.47ms | 1.765× | 1.46% | PASS |
| file_writes | `oltp_write_only` | 30.14ms | 53.28ms | 1.768× | 1.57% | PASS |
| file_writes | `types_delete_insert` | 29.70ms | 44.24ms | 1.490× | 1.87% | PASS |
| file_writes | `oltp_read_write` | 64.46ms | 99.27ms | 1.540× | 1.17% | PASS |
| ac_reads | `oltp_point_select` | 25.90ms | 29.66ms | 1.145× | 1.19% | PASS |
| ac_reads | `oltp_range_select` | 9.86ms | 10.08ms | 1.023× | 2.59% | PASS |
| ac_reads | `oltp_sum_range` | 9.28ms | 9.75ms | 1.051× | 4.05% | PASS |
| ac_reads | `oltp_order_range` | 2.15ms | 2.24ms | 1.040× | 2.19% | PASS |
| ac_reads | `oltp_distinct_range` | 2.80ms | 2.90ms | 1.035× | 2.51% | PASS |
| ac_reads | `oltp_index_scan` | 3.80ms | 4.65ms | 1.224× | 1.43% | PASS |
| ac_reads | `select_random_points` | 13.60ms | 15.85ms | 1.165× | 2.02% | PASS |
| ac_reads | `select_random_ranges` | 3.35ms | 4.06ms | 1.210× | 3.00% | PASS |
| ac_reads | `covering_index_scan` | 3.51ms | 3.45ms | 0.982× | 1.03% | PASS |
| ac_reads | `groupby_scan` | 22.53ms | 24.25ms | 1.076× | 0.48% | PASS |
| ac_reads | `index_join` | 5.66ms | 7.07ms | 1.248× | 1.96% | PASS |
| ac_reads | `index_join_scan` | 3.43ms | 4.64ms | 1.354× | 4.35% | PASS |
| ac_reads | `types_table_scan` | 798.89ms | 886.96ms | 1.110× | 0.57% | PASS |
| ac_reads | `table_scan` | 923.21ms | 962.29ms | 1.042× | 1.98% | PASS |
| ac_reads | `oltp_read_only` | 86.92ms | 96.38ms | 1.109× | 0.98% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 8.60ms | 29.27ms | 3.405× | 5.80% | PASS |
| ac_writes | `oltp_insert_ac` | 9.58ms | 41.69ms | 4.351× | 4.21% | PASS |
| ac_writes | `oltp_update_index_ac` | 10.40ms | 47.06ms | 4.524× | 4.91% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 8.61ms | 34.23ms | 3.977× | 5.16% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 9.33ms | 42.77ms | 4.582× | 3.30% | PASS |
| ac_writes | `oltp_write_only_ac` | 9.69ms | 43.96ms | 4.536× | 4.28% | PASS |
| ac_writes | `types_delete_insert_ac` | 8.77ms | 40.14ms | 4.579× | 8.23% | PASS |
| ac_writes | `oltp_read_write_ac` | 13.67ms | 50.39ms | 3.685× | 6.72% | PASS |

</details>

<details>
<summary>compositepk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 33.12ms | 37.55ms | 1.134× | 1.33% | PASS |
| mem_reads | `oltp_range_select` | 19.80ms | 20.12ms | 1.016× | 1.76% | PASS |
| mem_reads | `oltp_sum_range` | 17.44ms | 19.51ms | 1.119× | 0.71% | PASS |
| mem_reads | `oltp_order_range` | 3.73ms | 3.88ms | 1.040× | 0.84% | PASS |
| mem_reads | `oltp_distinct_range` | 4.76ms | 4.96ms | 1.042× | 1.00% | PASS |
| mem_reads | `oltp_index_scan` | 4.62ms | 5.69ms | 1.232× | 1.42% | PASS |
| mem_reads | `select_random_points` | 25.87ms | 29.02ms | 1.122× | 1.34% | PASS |
| mem_reads | `select_random_ranges` | 7.34ms | 8.10ms | 1.104× | 1.17% | PASS |
| mem_reads | `covering_index_scan` | 4.29ms | 4.12ms | 0.960× | 1.70% | PASS |
| mem_reads | `groupby_scan` | 38.49ms | 39.51ms | 1.027× | 0.67% | PASS |
| mem_reads | `index_join` | 7.92ms | 9.97ms | 1.258× | 1.63% | PASS |
| mem_reads | `index_join_scan` | 4.16ms | 5.68ms | 1.367× | 2.28% | PASS |
| mem_reads | `types_table_scan` | 1.19s | 1.29s | 1.085× | 1.86% | PASS |
| mem_reads | `table_scan` | 1.47s | 1.40s | 0.953× | 1.38% | PASS |
| mem_reads | `oltp_read_only` | 153.11ms | 163.28ms | 1.066× | 1.12% | PASS |
| mem_writes | `oltp_bulk_insert` | 241.52ms | 346.53ms | 1.435× | 0.86% | PASS |
| mem_writes | `oltp_insert` | 18.95ms | 37.89ms | 2.000× | 0.82% | PASS |
| mem_writes | `oltp_update_index` | 69.55ms | 126.05ms | 1.812× | 1.09% | PASS |
| mem_writes | `oltp_update_non_index` | 53.35ms | 90.34ms | 1.694× | 1.23% | PASS |
| mem_writes | `oltp_delete_insert` | 49.85ms | 101.89ms | 2.044× | 1.11% | PASS |
| mem_writes | `oltp_write_only` | 27.41ms | 64.64ms | 2.359× | 1.11% | PASS |
| mem_writes | `types_delete_insert` | 32.77ms | 56.88ms | 1.736× | 0.83% | PASS |
| mem_writes | `oltp_read_write` | 97.86ms | 153.29ms | 1.566× | 0.88% | PASS |
| file_reads | `oltp_point_select` | 121.33ms | 67.14ms | 0.553× | 0.62% | PASS |
| file_reads | `oltp_range_select` | 28.96ms | 23.44ms | 0.809× | 1.56% | PASS |
| file_reads | `oltp_sum_range` | 26.73ms | 22.70ms | 0.849× | 1.00% | PASS |
| file_reads | `oltp_order_range` | 4.71ms | 4.21ms | 0.893× | 1.53% | PASS |
| file_reads | `oltp_distinct_range` | 5.75ms | 5.36ms | 0.931× | 1.61% | PASS |
| file_reads | `oltp_index_scan` | 13.69ms | 9.18ms | 0.670× | 1.11% | PASS |
| file_reads | `select_random_points` | 36.32ms | 32.91ms | 0.906× | 1.68% | PASS |
| file_reads | `select_random_ranges` | 16.24ms | 11.35ms | 0.699× | 0.99% | PASS |
| file_reads | `covering_index_scan` | 13.26ms | 7.53ms | 0.568× | 1.17% | PASS |
| file_reads | `groupby_scan` | 39.33ms | 40.83ms | 1.038× | 0.58% | PASS |
| file_reads | `index_join` | 12.91ms | 12.48ms | 0.967× | 1.06% | PASS |
| file_reads | `index_join_scan` | 5.17ms | 6.17ms | 1.193× | 1.46% | PASS |
| file_reads | `types_table_scan` | 1.18s | 1.28s | 1.084× | 2.59% | PASS |
| file_reads | `table_scan` | 1.45s | 1.40s | 0.962× | 2.47% | PASS |
| file_reads | `oltp_read_only` | 275.89ms | 204.79ms | 0.742× | 0.71% | PASS |
| file_writes | `oltp_bulk_insert` | 258.14ms | 370.46ms | 1.435× | 0.93% | PASS |
| file_writes | `oltp_insert` | 25.84ms | 48.72ms | 1.886× | 0.87% | PASS |
| file_writes | `oltp_update_index` | 101.70ms | 156.86ms | 1.542× | 1.08% | PASS |
| file_writes | `oltp_update_non_index` | 79.38ms | 112.47ms | 1.417× | 1.54% | PASS |
| file_writes | `oltp_delete_insert` | 79.45ms | 129.38ms | 1.629× | 1.29% | PASS |
| file_writes | `oltp_write_only` | 51.27ms | 86.85ms | 1.694× | 1.58% | PASS |
| file_writes | `types_delete_insert` | 51.68ms | 72.42ms | 1.401× | 1.17% | PASS |
| file_writes | `oltp_read_write` | 129.33ms | 178.64ms | 1.381× | 1.44% | PASS |
| ac_reads | `oltp_point_select` | 60.57ms | 67.55ms | 1.115× | 0.88% | PASS |
| ac_reads | `oltp_range_select` | 22.98ms | 23.48ms | 1.022× | 1.17% | PASS |
| ac_reads | `oltp_sum_range` | 20.65ms | 22.77ms | 1.103× | 1.29% | PASS |
| ac_reads | `oltp_order_range` | 4.14ms | 4.23ms | 1.020× | 1.08% | PASS |
| ac_reads | `oltp_distinct_range` | 5.14ms | 5.36ms | 1.043× | 1.06% | PASS |
| ac_reads | `oltp_index_scan` | 7.77ms | 9.15ms | 1.177× | 1.01% | PASS |
| ac_reads | `select_random_points` | 29.43ms | 32.86ms | 1.117× | 1.06% | PASS |
| ac_reads | `select_random_ranges` | 10.40ms | 11.35ms | 1.091× | 0.71% | PASS |
| ac_reads | `covering_index_scan` | 7.45ms | 7.57ms | 1.017× | 0.64% | PASS |
| ac_reads | `groupby_scan` | 38.88ms | 40.92ms | 1.052× | 0.79% | PASS |
| ac_reads | `index_join` | 9.96ms | 12.53ms | 1.258× | 1.12% | PASS |
| ac_reads | `index_join_scan` | 4.66ms | 6.14ms | 1.318× | 1.63% | PASS |
| ac_reads | `types_table_scan` | 1.14s | 1.30s | 1.143× | 1.27% | PASS |
| ac_reads | `table_scan` | 1.29s | 1.39s | 1.070× | 1.11% | PASS |
| ac_reads | `oltp_read_only` | 191.46ms | 206.27ms | 1.077× | 0.91% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 14.84ms | 49.66ms | 3.348× | 4.26% | PASS |
| ac_writes | `oltp_insert_ac` | 17.08ms | 70.62ms | 4.134× | 2.58% | PASS |
| ac_writes | `oltp_update_index_ac` | 18.43ms | 83.89ms | 4.552× | 3.40% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 15.20ms | 61.12ms | 4.022× | 3.24% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 16.63ms | 73.90ms | 4.443× | 2.89% | PASS |
| ac_writes | `oltp_write_only_ac` | 17.16ms | 73.80ms | 4.301× | 3.31% | PASS |
| ac_writes | `types_delete_insert_ac` | 14.67ms | 61.88ms | 4.217× | 4.72% | PASS |
| ac_writes | `oltp_read_write_ac` | 23.65ms | 82.07ms | 3.470× | 3.90% | PASS |

</details>

## Version-control latency

Wall time: 1m 44s. Samples per benchmark: 101.

| Benchmark | Median | Ceiling | Ceiling used | MAD | Result |
|---|---:|---:|---:|---:|---|
| `status_clean_many_tables` | 59.98ms | 200.00ms | 30.0% | 0.80% | PASS |
| `status_dirty_many_tables` | 62.83ms | 200.00ms | 31.4% | 0.82% | PASS |
| `diff_regular_working_one_table` | 56.50ms | 150.00ms | 37.7% | 1.16% | PASS |
| `diff_regular_working_many_tables` | 66.86ms | 200.00ms | 33.4% | 0.91% | PASS |
| `diff_stat_working_many_tables` | 67.37ms | 200.00ms | 33.7% | 1.10% | PASS |
| `diff_schema_working_many_tables` | 67.79ms | 200.00ms | 33.9% | 0.66% | PASS |
| `branch_list_many_branches` | 17.15ms | 100.00ms | 17.1% | 1.49% | PASS |
| `branch_create_delete` | 19.13ms | 100.00ms | 19.1% | 1.58% | PASS |
| `checkout_branch_clean` | 43.80ms | 200.00ms | 21.9% | 0.79% | PASS |
| `merge_data_no_conflicts` | 22.78ms | 150.00ms | 15.2% | 1.75% | PASS |
| `merge_schema_no_conflicts` | 17.51ms | 100.00ms | 17.5% | 2.27% | PASS |
| `merge_data_conflicts` | 73.87ms | 250.00ms | 29.5% | 0.58% | PASS |
| `merge_data_conflicts_with_resolve` | 73.67ms | 250.00ms | 29.5% | 0.48% | PASS |

Version-control ceiling result: **PASS**.

## Reproducing

The workload definitions live in `test/sysbench_compare*.sh` and `test/vc_perf_ceiling.sh`. The nightly workflow retains the complete raw samples and generated reports as Actions artifacts for 30 days.
