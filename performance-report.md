# DoltLite Performance Report

> Nightly result: **PASS**
>
> Generated: 2026-12-27 18:07 UTC
>
> Commit: [`c741ef549a0c986248e405c3eee0625ff3b55613`](https://github.com/dolthub/doltlite/commit/c741ef549a0c986248e405c3eee0625ff3b55613)
>
> Runner: ubuntu26 20261214.36.1
>
> [GitHub Actions run](https://github.com/mannyrivera2010/doltlite/actions/runs/52137805149)

This report compares optimized DoltLite against stock SQLite on the same GitHub-hosted runner. Baseline and candidate execution order alternates on each repetition. Reported timings are medians; MAD is the median absolute deviation and describes run-to-run noise.

## SQL workload summary

| Key shape | Workloads | Samples/workload | Wall time | SQLite median total | DoltLite median total | Ratio | Median paired-ratio MAD | Result |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| int | 69 | 55 | 1h 9m 9s | 8.41s | 9.57s | 1.139× | 2.03% | **PASS** |
| textpk | 69 | 55 | 1h 34m 25s | 10.39s | 10.72s | 1.032× | 2.19% | **PASS** |
| blobpk | 69 | 55 | 1h 14m 51s | 8.18s | 9.53s | 1.165× | 1.96% | **PASS** |
| compositepk | 69 | 55 | 1h 28m 21s | 10.16s | 12.18s | 1.199× | 1.50% | **PASS** |

The absolute ceiling is 2.5× per ordinary workload and 2.0× for a section average. Durable autocommit writes use 10.0× and 5.0× ceilings respectively.

<details>
<summary>int workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 24.76ms | 25.73ms | 1.039× | 1.96% | PASS |
| mem_reads | `oltp_range_select` | 9.30ms | 10.18ms | 1.095× | 1.88% | PASS |
| mem_reads | `oltp_sum_range` | 8.47ms | 10.20ms | 1.204× | 2.29% | PASS |
| mem_reads | `oltp_order_range` | 2.35ms | 2.50ms | 1.066× | 1.31% | PASS |
| mem_reads | `oltp_distinct_range` | 3.06ms | 3.20ms | 1.044× | 1.73% | PASS |
| mem_reads | `oltp_index_scan` | 3.53ms | 4.34ms | 1.229× | 3.63% | PASS |
| mem_reads | `select_random_points` | 12.70ms | 11.40ms | 0.898× | 3.14% | PASS |
| mem_reads | `select_random_ranges` | 2.92ms | 3.48ms | 1.193× | 1.79% | PASS |
| mem_reads | `covering_index_scan` | 3.22ms | 3.54ms | 1.101× | 6.95% | PASS |
| mem_reads | `groupby_scan` | 25.32ms | 26.99ms | 1.066× | 1.20% | PASS |
| mem_reads | `index_join` | 4.08ms | 5.46ms | 1.340× | 4.87% | PASS |
| mem_reads | `index_join_scan` | 2.87ms | 4.08ms | 1.425× | 2.82% | PASS |
| mem_reads | `types_table_scan` | 852.11ms | 939.32ms | 1.102× | 1.16% | PASS |
| mem_reads | `table_scan` | 989.19ms | 1.07s | 1.085× | 1.58% | PASS |
| mem_reads | `oltp_read_only` | 76.76ms | 83.48ms | 1.088× | 2.19% | PASS |
| mem_writes | `oltp_bulk_insert` | 135.19ms | 191.42ms | 1.416× | 1.60% | PASS |
| mem_writes | `oltp_insert` | 11.50ms | 22.83ms | 1.985× | 2.13% | PASS |
| mem_writes | `oltp_update_index` | 40.30ms | 89.18ms | 2.213× | 2.86% | PASS |
| mem_writes | `oltp_update_non_index` | 30.09ms | 54.46ms | 1.810× | 1.53% | PASS |
| mem_writes | `oltp_delete_insert` | 36.91ms | 70.92ms | 1.921× | 1.80% | PASS |
| mem_writes | `oltp_write_only` | 18.77ms | 43.46ms | 2.316× | 1.93% | PASS |
| mem_writes | `types_delete_insert` | 22.51ms | 38.02ms | 1.689× | 1.73% | PASS |
| mem_writes | `oltp_read_write` | 53.20ms | 88.01ms | 1.654× | 1.59% | PASS |
| file_reads | `oltp_point_select` | 93.53ms | 48.02ms | 0.513× | 1.30% | PASS |
| file_reads | `oltp_range_select` | 15.68ms | 11.84ms | 0.755× | 1.43% | PASS |
| file_reads | `oltp_sum_range` | 15.41ms | 12.15ms | 0.789× | 1.79% | PASS |
| file_reads | `oltp_order_range` | 3.08ms | 2.72ms | 0.883× | 1.28% | PASS |
| file_reads | `oltp_distinct_range` | 3.81ms | 3.41ms | 0.895× | 1.57% | PASS |
| file_reads | `oltp_index_scan` | 11.25ms | 7.21ms | 0.641× | 1.18% | PASS |
| file_reads | `select_random_points` | 19.09ms | 13.21ms | 0.692× | 1.89% | PASS |
| file_reads | `select_random_ranges` | 10.08ms | 5.86ms | 0.581× | 1.17% | PASS |
| file_reads | `covering_index_scan` | 11.10ms | 6.37ms | 0.574× | 1.12% | PASS |
| file_reads | `groupby_scan` | 25.99ms | 27.10ms | 1.043× | 1.00% | PASS |
| file_reads | `index_join` | 9.26ms | 8.61ms | 0.929× | 2.67% | PASS |
| file_reads | `index_join_scan` | 3.97ms | 4.66ms | 1.176× | 3.66% | PASS |
| file_reads | `types_table_scan` | 954.83ms | 1.05s | 1.095× | 1.04% | PASS |
| file_reads | `table_scan` | 1.15s | 1.18s | 1.032× | 2.21% | PASS |
| file_reads | `oltp_read_only` | 193.62ms | 129.21ms | 0.667× | 1.46% | PASS |
| file_writes | `oltp_bulk_insert` | 187.81ms | 259.84ms | 1.384× | 2.10% | PASS |
| file_writes | `oltp_insert` | 21.02ms | 37.36ms | 1.777× | 6.70% | PASS |
| file_writes | `oltp_update_index` | 147.41ms | 174.02ms | 1.181× | 3.50% | PASS |
| file_writes | `oltp_update_non_index` | 113.87ms | 109.79ms | 0.964× | 3.06% | PASS |
| file_writes | `oltp_delete_insert` | 121.38ms | 139.05ms | 1.146× | 1.96% | PASS |
| file_writes | `oltp_write_only` | 81.63ms | 93.16ms | 1.141× | 5.57% | PASS |
| file_writes | `types_delete_insert` | 71.01ms | 69.65ms | 0.981× | 1.84% | PASS |
| file_writes | `oltp_read_write` | 119.81ms | 138.47ms | 1.156× | 5.48% | PASS |
| ac_reads | `oltp_point_select` | 47.18ms | 50.45ms | 1.069× | 2.17% | PASS |
| ac_reads | `oltp_range_select` | 11.28ms | 12.26ms | 1.087× | 2.11% | PASS |
| ac_reads | `oltp_sum_range` | 10.87ms | 12.45ms | 1.145× | 2.32% | PASS |
| ac_reads | `oltp_order_range` | 2.72ms | 2.83ms | 1.041× | 2.06% | PASS |
| ac_reads | `oltp_distinct_range` | 3.47ms | 3.56ms | 1.026× | 2.41% | PASS |
| ac_reads | `oltp_index_scan` | 6.79ms | 7.66ms | 1.128× | 2.03% | PASS |
| ac_reads | `select_random_points` | 15.90ms | 14.16ms | 0.891× | 2.42% | PASS |
| ac_reads | `select_random_ranges` | 5.41ms | 5.92ms | 1.095× | 2.35% | PASS |
| ac_reads | `covering_index_scan` | 6.01ms | 6.14ms | 1.022× | 1.65% | PASS |
| ac_reads | `groupby_scan` | 24.55ms | 26.12ms | 1.064× | 1.13% | PASS |
| ac_reads | `index_join` | 6.61ms | 8.31ms | 1.258× | 4.29% | PASS |
| ac_reads | `index_join_scan` | 3.58ms | 4.82ms | 1.346× | 3.93% | PASS |
| ac_reads | `types_table_scan` | 990.36ms | 1.10s | 1.107× | 1.12% | PASS |
| ac_reads | `table_scan` | 1.21s | 1.24s | 1.025× | 1.57% | PASS |
| ac_reads | `oltp_read_only` | 125.28ms | 132.03ms | 1.054× | 1.46% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 22.05ms | 60.92ms | 2.764× | 4.38% | PASS |
| ac_writes | `oltp_insert_ac` | 23.73ms | 76.19ms | 3.211× | 2.86% | PASS |
| ac_writes | `oltp_update_index_ac` | 25.89ms | 90.31ms | 3.488× | 1.94% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 22.35ms | 69.38ms | 3.104× | 3.03% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 23.96ms | 82.36ms | 3.438× | 4.72% | PASS |
| ac_writes | `oltp_write_only_ac` | 23.94ms | 80.11ms | 3.347× | 2.48% | PASS |
| ac_writes | `types_delete_insert_ac` | 21.22ms | 74.93ms | 3.532× | 2.91% | PASS |
| ac_writes | `oltp_read_write_ac` | 26.65ms | 83.03ms | 3.115× | 3.45% | PASS |

</details>

<details>
<summary>textpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 27.34ms | 30.12ms | 1.102× | 2.17% | PASS |
| mem_reads | `oltp_range_select` | 15.19ms | 11.91ms | 0.784× | 3.33% | PASS |
| mem_reads | `oltp_sum_range` | 12.30ms | 11.85ms | 0.963× | 2.48% | PASS |
| mem_reads | `oltp_order_range` | 2.79ms | 2.62ms | 0.937× | 1.86% | PASS |
| mem_reads | `oltp_distinct_range` | 3.52ms | 3.39ms | 0.963× | 1.17% | PASS |
| mem_reads | `oltp_index_scan` | 3.88ms | 5.01ms | 1.292× | 2.47% | PASS |
| mem_reads | `select_random_points` | 16.24ms | 17.08ms | 1.052× | 4.94% | PASS |
| mem_reads | `select_random_ranges` | 3.62ms | 4.29ms | 1.187× | 1.32% | PASS |
| mem_reads | `covering_index_scan` | 4.34ms | 3.88ms | 0.894× | 4.33% | PASS |
| mem_reads | `groupby_scan` | 28.00ms | 27.55ms | 0.984× | 1.25% | PASS |
| mem_reads | `index_join` | 5.86ms | 7.55ms | 1.289× | 5.08% | PASS |
| mem_reads | `index_join_scan` | 4.22ms | 4.74ms | 1.124× | 4.78% | PASS |
| mem_reads | `types_table_scan` | 889.80ms | 988.48ms | 1.111× | 1.79% | PASS |
| mem_reads | `table_scan` | 1.09s | 1.07s | 0.984× | 5.03% | PASS |
| mem_reads | `oltp_read_only` | 101.69ms | 103.44ms | 1.017× | 3.72% | PASS |
| mem_writes | `oltp_bulk_insert` | 177.81ms | 275.18ms | 1.548× | 0.97% | PASS |
| mem_writes | `oltp_insert` | 18.99ms | 32.92ms | 1.734× | 2.65% | PASS |
| mem_writes | `oltp_update_index` | 68.26ms | 123.01ms | 1.802× | 2.51% | PASS |
| mem_writes | `oltp_update_non_index` | 41.86ms | 73.98ms | 1.767× | 1.81% | PASS |
| mem_writes | `oltp_delete_insert` | 42.91ms | 86.11ms | 2.007× | 1.73% | PASS |
| mem_writes | `oltp_write_only` | 25.39ms | 53.72ms | 2.116× | 2.50% | PASS |
| mem_writes | `types_delete_insert` | 27.81ms | 46.26ms | 1.664× | 2.11% | PASS |
| mem_writes | `oltp_read_write` | 75.78ms | 112.49ms | 1.484× | 3.83% | PASS |
| file_reads | `oltp_point_select` | 94.40ms | 52.39ms | 0.555× | 0.90% | PASS |
| file_reads | `oltp_range_select` | 22.08ms | 14.35ms | 0.650× | 2.28% | PASS |
| file_reads | `oltp_sum_range` | 18.95ms | 13.91ms | 0.734× | 1.79% | PASS |
| file_reads | `oltp_order_range` | 3.54ms | 2.88ms | 0.813× | 1.22% | PASS |
| file_reads | `oltp_distinct_range` | 4.26ms | 3.63ms | 0.851× | 1.14% | PASS |
| file_reads | `oltp_index_scan` | 11.10ms | 7.43ms | 0.669× | 0.90% | PASS |
| file_reads | `select_random_points` | 22.29ms | 18.63ms | 0.836× | 1.23% | PASS |
| file_reads | `select_random_ranges` | 10.50ms | 6.61ms | 0.630× | 0.87% | PASS |
| file_reads | `covering_index_scan` | 12.25ms | 6.30ms | 0.514× | 0.89% | PASS |
| file_reads | `groupby_scan` | 29.12ms | 28.23ms | 0.970× | 1.37% | PASS |
| file_reads | `index_join` | 10.90ms | 9.76ms | 0.895× | 1.43% | PASS |
| file_reads | `index_join_scan` | 5.39ms | 5.51ms | 1.022× | 4.96% | PASS |
| file_reads | `types_table_scan` | 1.15s | 1.08s | 0.941× | 0.47% | PASS |
| file_reads | `table_scan` | 1.47s | 1.17s | 0.798× | 0.83% | PASS |
| file_reads | `oltp_read_only` | 217.02ms | 146.14ms | 0.673× | 1.06% | PASS |
| file_writes | `oltp_bulk_insert` | 258.65ms | 373.39ms | 1.444× | 7.99% | PASS |
| file_writes | `oltp_insert` | 88.25ms | 65.92ms | 0.747× | 18.47% | PASS |
| file_writes | `oltp_update_index` | 238.41ms | 229.61ms | 0.963× | 4.54% | PASS |
| file_writes | `oltp_update_non_index` | 177.32ms | 155.79ms | 0.879× | 9.27% | PASS |
| file_writes | `oltp_delete_insert` | 207.85ms | 179.32ms | 0.863× | 8.06% | PASS |
| file_writes | `oltp_write_only` | 163.47ms | 126.16ms | 0.772× | 12.23% | PASS |
| file_writes | `types_delete_insert` | 124.97ms | 101.90ms | 0.815× | 21.62% | PASS |
| file_writes | `oltp_read_write` | 200.50ms | 188.66ms | 0.941× | 6.48% | PASS |
| ac_reads | `oltp_point_select` | 46.48ms | 52.26ms | 1.124× | 1.74% | PASS |
| ac_reads | `oltp_range_select` | 15.61ms | 13.70ms | 0.877× | 2.27% | PASS |
| ac_reads | `oltp_sum_range` | 13.48ms | 13.57ms | 1.007× | 1.60% | PASS |
| ac_reads | `oltp_order_range` | 3.11ms | 2.88ms | 0.927× | 1.16% | PASS |
| ac_reads | `oltp_distinct_range` | 3.82ms | 3.63ms | 0.950× | 1.16% | PASS |
| ac_reads | `oltp_index_scan` | 6.47ms | 7.42ms | 1.147× | 1.10% | PASS |
| ac_reads | `select_random_points` | 17.58ms | 18.88ms | 1.074× | 1.03% | PASS |
| ac_reads | `select_random_ranges` | 5.82ms | 6.60ms | 1.133× | 0.92% | PASS |
| ac_reads | `covering_index_scan` | 7.62ms | 6.30ms | 0.827× | 1.58% | PASS |
| ac_reads | `groupby_scan` | 28.61ms | 28.24ms | 0.987× | 0.67% | PASS |
| ac_reads | `index_join` | 8.17ms | 9.54ms | 1.168× | 2.19% | PASS |
| ac_reads | `index_join_scan` | 4.64ms | 5.24ms | 1.128× | 1.32% | PASS |
| ac_reads | `types_table_scan` | 1.10s | 1.06s | 0.959× | 2.51% | PASS |
| ac_reads | `table_scan` | 1.42s | 1.14s | 0.804× | 2.24% | PASS |
| ac_reads | `oltp_read_only` | 140.09ms | 141.81ms | 1.012× | 1.23% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 26.46ms | 78.08ms | 2.951× | 32.32% | PASS |
| ac_writes | `oltp_insert_ac` | 30.68ms | 115.41ms | 3.762× | 57.71% | PASS |
| ac_writes | `oltp_update_index_ac` | 36.49ms | 174.71ms | 4.788× | 42.68% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 29.18ms | 109.20ms | 3.742× | 54.52% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 42.07ms | 135.28ms | 3.215× | 59.07% | PASS |
| ac_writes | `oltp_write_only_ac` | 55.72ms | 179.98ms | 3.230× | 61.77% | PASS |
| ac_writes | `types_delete_insert_ac` | 41.73ms | 152.88ms | 3.663× | 68.89% | PASS |
| ac_writes | `oltp_read_write_ac` | 74.78ms | 174.75ms | 2.337× | 58.36% | PASS |

</details>

<details>
<summary>blobpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 22.23ms | 26.65ms | 1.199× | 1.24% | PASS |
| mem_reads | `oltp_range_select` | 11.16ms | 10.83ms | 0.971× | 1.68% | PASS |
| mem_reads | `oltp_sum_range` | 11.46ms | 10.72ms | 0.936× | 1.96% | PASS |
| mem_reads | `oltp_order_range` | 2.45ms | 2.53ms | 1.033× | 2.34% | PASS |
| mem_reads | `oltp_distinct_range` | 3.19ms | 3.27ms | 1.027× | 1.43% | PASS |
| mem_reads | `oltp_index_scan` | 3.62ms | 4.98ms | 1.376× | 1.37% | PASS |
| mem_reads | `select_random_points` | 15.59ms | 18.29ms | 1.173× | 1.73% | PASS |
| mem_reads | `select_random_ranges` | 3.19ms | 4.16ms | 1.304× | 1.42% | PASS |
| mem_reads | `covering_index_scan` | 3.01ms | 3.51ms | 1.166× | 1.43% | PASS |
| mem_reads | `groupby_scan` | 25.34ms | 26.83ms | 1.059× | 0.69% | PASS |
| mem_reads | `index_join` | 5.82ms | 7.90ms | 1.359× | 2.73% | PASS |
| mem_reads | `index_join_scan` | 3.71ms | 5.36ms | 1.446× | 2.35% | PASS |
| mem_reads | `types_table_scan` | 910.25ms | 978.64ms | 1.075× | 4.18% | PASS |
| mem_reads | `table_scan` | 1.12s | 1.09s | 0.975× | 10.96% | PASS |
| mem_reads | `oltp_read_only` | 94.29ms | 104.00ms | 1.103× | 2.32% | PASS |
| mem_writes | `oltp_bulk_insert` | 149.57ms | 226.40ms | 1.514× | 0.54% | PASS |
| mem_writes | `oltp_insert` | 14.20ms | 29.09ms | 2.049× | 0.80% | PASS |
| mem_writes | `oltp_update_index` | 55.21ms | 113.91ms | 2.063× | 1.19% | PASS |
| mem_writes | `oltp_update_non_index` | 37.34ms | 68.58ms | 1.837× | 1.82% | PASS |
| mem_writes | `oltp_delete_insert` | 38.38ms | 84.39ms | 2.199× | 0.92% | PASS |
| mem_writes | `oltp_write_only` | 21.67ms | 49.60ms | 2.289× | 1.62% | PASS |
| mem_writes | `types_delete_insert` | 23.02ms | 41.99ms | 1.824× | 1.35% | PASS |
| mem_writes | `oltp_read_write` | 60.29ms | 103.44ms | 1.716× | 2.33% | PASS |
| file_reads | `oltp_point_select` | 46.30ms | 34.37ms | 0.742× | 1.01% | PASS |
| file_reads | `oltp_range_select` | 14.12ms | 11.80ms | 0.836× | 1.43% | PASS |
| file_reads | `oltp_sum_range` | 14.35ms | 11.65ms | 0.812× | 1.56% | PASS |
| file_reads | `oltp_order_range` | 2.79ms | 2.65ms | 0.947× | 1.73% | PASS |
| file_reads | `oltp_distinct_range` | 3.48ms | 3.38ms | 0.970× | 1.57% | PASS |
| file_reads | `oltp_index_scan` | 6.48ms | 5.92ms | 0.914× | 1.88% | PASS |
| file_reads | `select_random_points` | 19.02ms | 19.43ms | 1.021× | 1.75% | PASS |
| file_reads | `select_random_ranges` | 5.75ms | 4.92ms | 0.856× | 1.99% | PASS |
| file_reads | `covering_index_scan` | 6.13ms | 4.47ms | 0.730× | 2.29% | PASS |
| file_reads | `groupby_scan` | 25.66ms | 27.00ms | 1.052× | 0.73% | PASS |
| file_reads | `index_join` | 7.69ms | 9.01ms | 1.171× | 3.41% | PASS |
| file_reads | `index_join_scan` | 4.14ms | 5.51ms | 1.333× | 2.57% | PASS |
| file_reads | `types_table_scan` | 877.61ms | 969.25ms | 1.104× | 1.00% | PASS |
| file_reads | `table_scan` | 1.02s | 1.06s | 1.039× | 3.49% | PASS |
| file_reads | `oltp_read_only` | 130.52ms | 114.64ms | 0.878× | 1.59% | PASS |
| file_writes | `oltp_bulk_insert` | 199.42ms | 290.76ms | 1.458× | 2.07% | PASS |
| file_writes | `oltp_insert` | 34.06ms | 55.08ms | 1.617× | 7.79% | PASS |
| file_writes | `oltp_update_index` | 168.13ms | 189.69ms | 1.128× | 2.60% | PASS |
| file_writes | `oltp_update_non_index` | 123.83ms | 128.84ms | 1.040× | 2.70% | PASS |
| file_writes | `oltp_delete_insert` | 131.27ms | 148.44ms | 1.131× | 4.30% | PASS |
| file_writes | `oltp_write_only` | 93.14ms | 99.62ms | 1.070× | 4.23% | PASS |
| file_writes | `types_delete_insert` | 79.80ms | 79.87ms | 1.001× | 8.35% | PASS |
| file_writes | `oltp_read_write` | 134.90ms | 154.30ms | 1.144× | 2.88% | PASS |
| ac_reads | `oltp_point_select` | 29.96ms | 34.81ms | 1.162× | 1.02% | PASS |
| ac_reads | `oltp_range_select` | 12.38ms | 11.79ms | 0.952× | 1.24% | PASS |
| ac_reads | `oltp_sum_range` | 12.54ms | 11.59ms | 0.925× | 2.02% | PASS |
| ac_reads | `oltp_order_range` | 2.62ms | 2.68ms | 1.024× | 2.20% | PASS |
| ac_reads | `oltp_distinct_range` | 3.37ms | 3.42ms | 1.014× | 1.31% | PASS |
| ac_reads | `oltp_index_scan` | 5.04ms | 5.90ms | 1.172× | 1.57% | PASS |
| ac_reads | `select_random_points` | 17.32ms | 19.41ms | 1.120× | 1.62% | PASS |
| ac_reads | `select_random_ranges` | 4.24ms | 4.84ms | 1.143× | 2.10% | PASS |
| ac_reads | `covering_index_scan` | 4.51ms | 4.46ms | 0.989× | 1.66% | PASS |
| ac_reads | `groupby_scan` | 25.43ms | 26.95ms | 1.060× | 0.49% | PASS |
| ac_reads | `index_join` | 7.02ms | 8.97ms | 1.276× | 2.52% | PASS |
| ac_reads | `index_join_scan` | 3.86ms | 5.29ms | 1.371× | 2.73% | PASS |
| ac_reads | `types_table_scan` | 873.80ms | 966.23ms | 1.106× | 0.93% | PASS |
| ac_reads | `table_scan` | 1.02s | 1.06s | 1.040× | 2.54% | PASS |
| ac_reads | `oltp_read_only` | 102.17ms | 111.55ms | 1.092× | 1.66% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 31.96ms | 85.05ms | 2.661× | 6.00% | PASS |
| ac_writes | `oltp_insert_ac` | 34.19ms | 101.71ms | 2.975× | 6.03% | PASS |
| ac_writes | `oltp_update_index_ac` | 35.92ms | 110.36ms | 3.072× | 6.34% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 32.32ms | 94.74ms | 2.931× | 4.91% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 33.81ms | 103.60ms | 3.064× | 5.34% | PASS |
| ac_writes | `oltp_write_only_ac` | 34.28ms | 105.05ms | 3.064× | 6.41% | PASS |
| ac_writes | `types_delete_insert_ac` | 32.33ms | 96.48ms | 2.984× | 6.91% | PASS |
| ac_writes | `oltp_read_write_ac` | 37.80ms | 109.57ms | 2.898× | 6.01% | PASS |

</details>

<details>
<summary>compositepk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 34.84ms | 41.06ms | 1.179× | 2.01% | PASS |
| mem_reads | `oltp_range_select` | 20.38ms | 21.32ms | 1.046× | 1.58% | PASS |
| mem_reads | `oltp_sum_range` | 18.61ms | 21.20ms | 1.139× | 1.22% | PASS |
| mem_reads | `oltp_order_range` | 3.75ms | 3.95ms | 1.054× | 0.89% | PASS |
| mem_reads | `oltp_distinct_range` | 4.75ms | 5.09ms | 1.072× | 0.83% | PASS |
| mem_reads | `oltp_index_scan` | 4.72ms | 6.32ms | 1.339× | 1.40% | PASS |
| mem_reads | `select_random_points` | 28.38ms | 31.64ms | 1.115× | 1.35% | PASS |
| mem_reads | `select_random_ranges` | 8.01ms | 9.06ms | 1.131× | 1.29% | PASS |
| mem_reads | `covering_index_scan` | 4.22ms | 4.59ms | 1.087× | 1.84% | PASS |
| mem_reads | `groupby_scan` | 38.42ms | 41.55ms | 1.081× | 1.90% | PASS |
| mem_reads | `index_join` | 8.27ms | 10.94ms | 1.322× | 1.54% | PASS |
| mem_reads | `index_join_scan` | 4.25ms | 5.48ms | 1.290× | 1.81% | PASS |
| mem_reads | `types_table_scan` | 1.12s | 1.32s | 1.181× | 1.19% | PASS |
| mem_reads | `table_scan` | 1.36s | 1.38s | 1.016× | 0.59% | PASS |
| mem_reads | `oltp_read_only` | 160.36ms | 174.62ms | 1.089× | 0.92% | PASS |
| mem_writes | `oltp_bulk_insert` | 245.09ms | 366.39ms | 1.495× | 1.49% | PASS |
| mem_writes | `oltp_insert` | 18.97ms | 37.88ms | 1.997× | 0.72% | PASS |
| mem_writes | `oltp_update_index` | 69.68ms | 124.83ms | 1.791× | 1.22% | PASS |
| mem_writes | `oltp_update_non_index` | 52.45ms | 89.06ms | 1.698× | 1.32% | PASS |
| mem_writes | `oltp_delete_insert` | 50.96ms | 101.72ms | 1.996× | 1.17% | PASS |
| mem_writes | `oltp_write_only` | 28.10ms | 62.64ms | 2.229× | 1.11% | PASS |
| mem_writes | `types_delete_insert` | 34.02ms | 58.31ms | 1.714× | 1.25% | PASS |
| mem_writes | `oltp_read_write` | 111.86ms | 165.91ms | 1.483× | 1.77% | PASS |
| file_reads | `oltp_point_select` | 105.99ms | 66.57ms | 0.628× | 1.20% | PASS |
| file_reads | `oltp_range_select` | 28.22ms | 24.17ms | 0.857× | 1.27% | PASS |
| file_reads | `oltp_sum_range` | 25.81ms | 23.93ms | 0.927× | 1.68% | PASS |
| file_reads | `oltp_order_range` | 4.54ms | 4.24ms | 0.934× | 1.46% | PASS |
| file_reads | `oltp_distinct_range` | 5.66ms | 5.40ms | 0.955× | 1.44% | PASS |
| file_reads | `oltp_index_scan` | 11.82ms | 8.90ms | 0.754× | 1.45% | PASS |
| file_reads | `select_random_points` | 35.97ms | 34.63ms | 0.963× | 1.49% | PASS |
| file_reads | `select_random_ranges` | 15.27ms | 11.74ms | 0.769× | 1.12% | PASS |
| file_reads | `covering_index_scan` | 11.17ms | 7.03ms | 0.630× | 1.04% | PASS |
| file_reads | `groupby_scan` | 38.96ms | 42.89ms | 1.101× | 1.78% | PASS |
| file_reads | `index_join` | 12.35ms | 12.67ms | 1.026× | 1.72% | PASS |
| file_reads | `index_join_scan` | 5.27ms | 5.91ms | 1.121× | 1.67% | PASS |
| file_reads | `types_table_scan` | 1.07s | 1.30s | 1.217× | 1.60% | PASS |
| file_reads | `table_scan` | 1.31s | 1.37s | 1.045× | 2.69% | PASS |
| file_reads | `oltp_read_only` | 263.05ms | 211.64ms | 0.805× | 1.22% | PASS |
| file_writes | `oltp_bulk_insert` | 257.93ms | 385.15ms | 1.493× | 1.12% | PASS |
| file_writes | `oltp_insert` | 26.38ms | 47.64ms | 1.806× | 2.08% | PASS |
| file_writes | `oltp_update_index` | 100.34ms | 150.50ms | 1.500× | 2.26% | PASS |
| file_writes | `oltp_update_non_index` | 79.18ms | 109.26ms | 1.380× | 1.67% | PASS |
| file_writes | `oltp_delete_insert` | 79.40ms | 124.86ms | 1.572× | 1.71% | PASS |
| file_writes | `oltp_write_only` | 52.78ms | 81.72ms | 1.548× | 1.75% | PASS |
| file_writes | `types_delete_insert` | 51.98ms | 72.18ms | 1.389× | 1.74% | PASS |
| file_writes | `oltp_read_write` | 135.78ms | 182.44ms | 1.344× | 1.47% | PASS |
| ac_reads | `oltp_point_select` | 56.78ms | 65.09ms | 1.146× | 1.31% | PASS |
| ac_reads | `oltp_range_select` | 22.88ms | 23.96ms | 1.047× | 1.66% | PASS |
| ac_reads | `oltp_sum_range` | 20.91ms | 24.06ms | 1.151× | 1.49% | PASS |
| ac_reads | `oltp_order_range` | 4.08ms | 4.25ms | 1.042× | 1.39% | PASS |
| ac_reads | `oltp_distinct_range` | 5.16ms | 5.40ms | 1.046× | 1.10% | PASS |
| ac_reads | `oltp_index_scan` | 7.37ms | 8.92ms | 1.210× | 1.56% | PASS |
| ac_reads | `select_random_points` | 30.47ms | 34.67ms | 1.138× | 1.80% | PASS |
| ac_reads | `select_random_ranges` | 10.36ms | 11.73ms | 1.132× | 1.50% | PASS |
| ac_reads | `covering_index_scan` | 6.86ms | 7.06ms | 1.029× | 1.75% | PASS |
| ac_reads | `groupby_scan` | 38.57ms | 43.08ms | 1.117× | 1.47% | PASS |
| ac_reads | `index_join` | 9.99ms | 12.63ms | 1.264× | 1.69% | PASS |
| ac_reads | `index_join_scan` | 4.68ms | 5.87ms | 1.253× | 2.18% | PASS |
| ac_reads | `types_table_scan` | 1.08s | 1.31s | 1.206× | 0.88% | PASS |
| ac_reads | `table_scan` | 1.31s | 1.37s | 1.041× | 1.57% | PASS |
| ac_reads | `oltp_read_only` | 192.21ms | 211.78ms | 1.102× | 1.06% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 21.85ms | 64.93ms | 2.972× | 7.82% | PASS |
| ac_writes | `oltp_insert_ac` | 24.73ms | 86.40ms | 3.494× | 7.60% | PASS |
| ac_writes | `oltp_update_index_ac` | 26.42ms | 99.34ms | 3.760× | 7.92% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 22.48ms | 77.35ms | 3.441× | 7.65% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 23.57ms | 88.93ms | 3.773× | 9.12% | PASS |
| ac_writes | `oltp_write_only_ac` | 25.11ms | 87.59ms | 3.488× | 8.30% | PASS |
| ac_writes | `types_delete_insert_ac` | 21.80ms | 79.97ms | 3.668× | 8.59% | PASS |
| ac_writes | `oltp_read_write_ac` | 32.57ms | 97.58ms | 2.996× | 5.18% | PASS |

</details>

## Version-control latency

Wall time: 2m 6s. Samples per benchmark: 101.

| Benchmark | Median | Ceiling | Ceiling used | MAD | Result |
|---|---:|---:|---:|---:|---|
| `status_clean_many_tables` | 80.12ms | 200.00ms | 40.1% | 0.78% | PASS |
| `status_dirty_many_tables` | 83.88ms | 200.00ms | 41.9% | 0.55% | PASS |
| `diff_regular_working_one_table` | 74.56ms | 150.00ms | 49.7% | 0.64% | PASS |
| `diff_regular_working_many_tables` | 87.37ms | 200.00ms | 43.7% | 0.69% | PASS |
| `diff_stat_working_many_tables` | 86.84ms | 200.00ms | 43.4% | 0.54% | PASS |
| `diff_schema_working_many_tables` | 87.12ms | 200.00ms | 43.6% | 0.40% | PASS |
| `branch_list_many_branches` | 18.41ms | 100.00ms | 18.4% | 0.72% | PASS |
| `branch_create_delete` | 20.54ms | 100.00ms | 20.5% | 1.34% | PASS |
| `checkout_branch_clean` | 50.32ms | 200.00ms | 25.2% | 0.73% | PASS |
| `merge_data_no_conflicts` | 24.36ms | 150.00ms | 16.2% | 0.84% | PASS |
| `merge_schema_no_conflicts` | 17.57ms | 100.00ms | 17.6% | 1.01% | PASS |
| `merge_data_conflicts` | 108.98ms | 250.00ms | 43.6% | 0.46% | PASS |
| `merge_data_conflicts_with_resolve` | 108.83ms | 250.00ms | 43.5% | 0.27% | PASS |

Version-control ceiling result: **PASS**.

## Reproducing

The workload definitions live in `test/sysbench_compare*.sh` and `test/vc_perf_ceiling.sh`. The nightly workflow retains the complete raw samples and generated reports as Actions artifacts for 30 days.
