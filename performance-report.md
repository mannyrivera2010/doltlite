# DoltLite Performance Report

> Nightly result: **PASS**
>
> Generated: 2026-12-26 17:22 UTC
>
> Commit: [`c741ef549a0c986248e405c3eee0625ff3b55613`](https://github.com/dolthub/doltlite/commit/c741ef549a0c986248e405c3eee0625ff3b55613)
>
> Runner: ubuntu26 20261214.36.1
>
> [GitHub Actions run](https://github.com/mannyrivera2010/doltlite/actions/runs/51970700897)

This report compares optimized DoltLite against stock SQLite on the same GitHub-hosted runner. Baseline and candidate execution order alternates on each repetition. Reported timings are medians; MAD is the median absolute deviation and describes run-to-run noise.

## SQL workload summary

| Key shape | Workloads | Samples/workload | Wall time | SQLite median total | DoltLite median total | Ratio | Median paired-ratio MAD | Result |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| int | 69 | 55 | 1h 1m 45s | 7.79s | 9.90s | 1.271× | 1.70% | **PASS** |
| textpk | 69 | 55 | 58m 34s | 6.84s | 7.98s | 1.167× | 1.65% | **PASS** |
| blobpk | 69 | 55 | 1h 29m 13s | 9.17s | 11.65s | 1.269× | 1.44% | **PASS** |
| compositepk | 69 | 55 | 1h 10m 35s | 7.95s | 9.42s | 1.184× | 1.25% | **PASS** |

The absolute ceiling is 2.5× per ordinary workload and 2.0× for a section average. Durable autocommit writes use 10.0× and 5.0× ceilings respectively.

<details>
<summary>int workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 22.08ms | 25.27ms | 1.144× | 1.53% | PASS |
| mem_reads | `oltp_range_select` | 9.14ms | 10.80ms | 1.182× | 1.24% | PASS |
| mem_reads | `oltp_sum_range` | 8.94ms | 10.80ms | 1.209× | 1.66% | PASS |
| mem_reads | `oltp_order_range` | 2.38ms | 2.64ms | 1.109× | 1.40% | PASS |
| mem_reads | `oltp_distinct_range` | 3.13ms | 3.49ms | 1.113× | 0.77% | PASS |
| mem_reads | `oltp_index_scan` | 3.52ms | 4.56ms | 1.297× | 1.07% | PASS |
| mem_reads | `select_random_points` | 10.32ms | 10.67ms | 1.034× | 1.95% | PASS |
| mem_reads | `select_random_ranges` | 2.85ms | 3.42ms | 1.198× | 1.34% | PASS |
| mem_reads | `covering_index_scan` | 3.53ms | 3.67ms | 1.040× | 2.05% | PASS |
| mem_reads | `groupby_scan` | 27.89ms | 31.44ms | 1.127× | 0.83% | PASS |
| mem_reads | `index_join` | 5.15ms | 7.30ms | 1.417× | 1.94% | PASS |
| mem_reads | `index_join_scan` | 2.75ms | 4.13ms | 1.500× | 0.87% | PASS |
| mem_reads | `types_table_scan` | 936.22ms | 1.17s | 1.249× | 0.89% | PASS |
| mem_reads | `table_scan` | 1.09s | 1.27s | 1.167× | 0.94% | PASS |
| mem_reads | `oltp_read_only` | 93.36ms | 106.89ms | 1.145× | 1.13% | PASS |
| mem_writes | `oltp_bulk_insert` | 155.49ms | 210.55ms | 1.354× | 0.99% | PASS |
| mem_writes | `oltp_insert` | 13.29ms | 23.70ms | 1.783× | 0.96% | PASS |
| mem_writes | `oltp_update_index` | 44.27ms | 90.44ms | 2.043× | 1.77% | PASS |
| mem_writes | `oltp_update_non_index` | 29.47ms | 50.63ms | 1.718× | 1.88% | PASS |
| mem_writes | `oltp_delete_insert` | 39.60ms | 67.71ms | 1.710× | 1.14% | PASS |
| mem_writes | `oltp_write_only` | 18.88ms | 38.97ms | 2.064× | 1.45% | PASS |
| mem_writes | `types_delete_insert` | 22.40ms | 35.24ms | 1.573× | 1.47% | PASS |
| mem_writes | `oltp_read_write` | 60.49ms | 96.25ms | 1.591× | 1.80% | PASS |
| file_reads | `oltp_point_select` | 50.91ms | 35.05ms | 0.688× | 1.84% | PASS |
| file_reads | `oltp_range_select` | 12.20ms | 12.01ms | 0.984× | 3.04% | PASS |
| file_reads | `oltp_sum_range` | 11.98ms | 12.16ms | 1.015× | 2.72% | PASS |
| file_reads | `oltp_order_range` | 2.75ms | 2.82ms | 1.026× | 1.89% | PASS |
| file_reads | `oltp_distinct_range` | 3.56ms | 3.73ms | 1.046× | 1.88% | PASS |
| file_reads | `oltp_index_scan` | 6.53ms | 5.86ms | 0.898× | 2.23% | PASS |
| file_reads | `select_random_points` | 13.07ms | 11.70ms | 0.895× | 1.90% | PASS |
| file_reads | `select_random_ranges` | 5.68ms | 4.43ms | 0.779× | 1.86% | PASS |
| file_reads | `covering_index_scan` | 6.48ms | 4.87ms | 0.751× | 2.20% | PASS |
| file_reads | `groupby_scan` | 28.27ms | 31.56ms | 1.117× | 0.71% | PASS |
| file_reads | `index_join` | 6.90ms | 8.06ms | 1.168× | 1.41% | PASS |
| file_reads | `index_join_scan` | 3.20ms | 4.33ms | 1.355× | 1.63% | PASS |
| file_reads | `types_table_scan` | 940.80ms | 1.18s | 1.253× | 0.87% | PASS |
| file_reads | `table_scan` | 1.10s | 1.28s | 1.160× | 1.52% | PASS |
| file_reads | `oltp_read_only` | 134.64ms | 121.87ms | 0.905× | 1.70% | PASS |
| file_writes | `oltp_bulk_insert` | 166.73ms | 225.66ms | 1.353× | 1.14% | PASS |
| file_writes | `oltp_insert` | 17.48ms | 27.96ms | 1.600× | 1.92% | PASS |
| file_writes | `oltp_update_index` | 62.54ms | 113.32ms | 1.812× | 2.62% | PASS |
| file_writes | `oltp_update_non_index` | 43.45ms | 67.98ms | 1.564× | 1.44% | PASS |
| file_writes | `oltp_delete_insert` | 52.71ms | 86.59ms | 1.643× | 1.29% | PASS |
| file_writes | `oltp_write_only` | 31.53ms | 50.58ms | 1.604× | 2.02% | PASS |
| file_writes | `types_delete_insert` | 31.25ms | 41.27ms | 1.321× | 2.44% | PASS |
| file_writes | `oltp_read_write` | 72.17ms | 106.09ms | 1.470× | 1.28% | PASS |
| ac_reads | `oltp_point_select` | 30.98ms | 35.11ms | 1.133× | 1.72% | PASS |
| ac_reads | `oltp_range_select` | 10.31ms | 12.02ms | 1.166× | 2.04% | PASS |
| ac_reads | `oltp_sum_range` | 9.89ms | 12.03ms | 1.216× | 1.44% | PASS |
| ac_reads | `oltp_order_range` | 2.53ms | 2.80ms | 1.108× | 1.44% | PASS |
| ac_reads | `oltp_distinct_range` | 3.34ms | 3.68ms | 1.101× | 2.09% | PASS |
| ac_reads | `oltp_index_scan` | 4.67ms | 5.85ms | 1.254× | 2.52% | PASS |
| ac_reads | `select_random_points` | 11.52ms | 11.70ms | 1.016× | 1.97% | PASS |
| ac_reads | `select_random_ranges` | 3.84ms | 4.42ms | 1.154× | 1.49% | PASS |
| ac_reads | `covering_index_scan` | 4.57ms | 4.76ms | 1.043× | 1.99% | PASS |
| ac_reads | `groupby_scan` | 28.06ms | 31.59ms | 1.126× | 0.84% | PASS |
| ac_reads | `index_join` | 5.99ms | 8.32ms | 1.389× | 1.95% | PASS |
| ac_reads | `index_join_scan` | 3.03ms | 4.34ms | 1.432× | 1.46% | PASS |
| ac_reads | `types_table_scan` | 945.29ms | 1.18s | 1.248× | 1.07% | PASS |
| ac_reads | `table_scan` | 1.07s | 1.26s | 1.181× | 1.43% | PASS |
| ac_reads | `oltp_read_only` | 106.46ms | 122.71ms | 1.153× | 1.22% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 15.53ms | 46.69ms | 3.007× | 5.16% | PASS |
| ac_writes | `oltp_insert_ac` | 17.05ms | 59.84ms | 3.510× | 5.07% | PASS |
| ac_writes | `oltp_update_index_ac` | 19.14ms | 71.36ms | 3.730× | 6.03% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 15.53ms | 53.41ms | 3.439× | 9.08% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 16.17ms | 63.51ms | 3.928× | 5.20% | PASS |
| ac_writes | `oltp_write_only_ac` | 16.79ms | 62.37ms | 3.714× | 4.52% | PASS |
| ac_writes | `types_delete_insert_ac` | 14.67ms | 54.89ms | 3.742× | 6.44% | PASS |
| ac_writes | `oltp_read_write_ac` | 20.11ms | 67.70ms | 3.366× | 4.86% | PASS |

</details>

<details>
<summary>textpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 19.81ms | 23.56ms | 1.189× | 2.26% | PASS |
| mem_reads | `oltp_range_select` | 9.90ms | 9.73ms | 0.983× | 4.36% | PASS |
| mem_reads | `oltp_sum_range` | 10.44ms | 9.72ms | 0.931× | 1.75% | PASS |
| mem_reads | `oltp_order_range` | 2.22ms | 2.27ms | 1.022× | 2.77% | PASS |
| mem_reads | `oltp_distinct_range` | 2.82ms | 2.91ms | 1.031× | 2.44% | PASS |
| mem_reads | `oltp_index_scan` | 3.23ms | 4.17ms | 1.290× | 2.60% | PASS |
| mem_reads | `select_random_points` | 14.18ms | 16.49ms | 1.163× | 1.70% | PASS |
| mem_reads | `select_random_ranges` | 2.95ms | 3.69ms | 1.251× | 1.89% | PASS |
| mem_reads | `covering_index_scan` | 3.04ms | 3.09ms | 1.017× | 1.41% | PASS |
| mem_reads | `groupby_scan` | 23.27ms | 24.30ms | 1.044× | 0.82% | PASS |
| mem_reads | `index_join` | 5.22ms | 6.48ms | 1.241× | 1.80% | PASS |
| mem_reads | `index_join_scan` | 3.55ms | 4.59ms | 1.294× | 6.13% | PASS |
| mem_reads | `types_table_scan` | 800.78ms | 882.87ms | 1.103× | 1.28% | PASS |
| mem_reads | `table_scan` | 906.31ms | 969.39ms | 1.070× | 1.37% | PASS |
| mem_reads | `oltp_read_only` | 83.27ms | 91.65ms | 1.101× | 0.82% | PASS |
| mem_writes | `oltp_bulk_insert` | 136.29ms | 209.82ms | 1.540× | 0.28% | PASS |
| mem_writes | `oltp_insert` | 14.50ms | 25.49ms | 1.758× | 0.72% | PASS |
| mem_writes | `oltp_update_index` | 51.59ms | 97.50ms | 1.890× | 0.95% | PASS |
| mem_writes | `oltp_update_non_index` | 33.87ms | 61.49ms | 1.816× | 0.97% | PASS |
| mem_writes | `oltp_delete_insert` | 35.79ms | 72.73ms | 2.032× | 0.77% | PASS |
| mem_writes | `oltp_write_only` | 20.45ms | 43.72ms | 2.138× | 0.71% | PASS |
| mem_writes | `types_delete_insert` | 21.91ms | 38.35ms | 1.750× | 0.71% | PASS |
| mem_writes | `oltp_read_write` | 59.94ms | 96.55ms | 1.611× | 1.12% | PASS |
| file_reads | `oltp_point_select` | 41.91ms | 31.62ms | 0.754× | 0.73% | PASS |
| file_reads | `oltp_range_select` | 12.65ms | 10.94ms | 0.865× | 1.11% | PASS |
| file_reads | `oltp_sum_range` | 12.71ms | 10.71ms | 0.843× | 1.21% | PASS |
| file_reads | `oltp_order_range` | 2.56ms | 2.40ms | 0.937× | 1.99% | PASS |
| file_reads | `oltp_distinct_range` | 3.22ms | 3.10ms | 0.960× | 1.28% | PASS |
| file_reads | `oltp_index_scan` | 5.60ms | 5.27ms | 0.941× | 1.98% | PASS |
| file_reads | `select_random_points` | 16.82ms | 17.79ms | 1.058× | 1.90% | PASS |
| file_reads | `select_random_ranges` | 5.05ms | 4.26ms | 0.844× | 1.69% | PASS |
| file_reads | `covering_index_scan` | 5.26ms | 3.66ms | 0.695× | 2.38% | PASS |
| file_reads | `groupby_scan` | 23.03ms | 24.32ms | 1.056× | 0.72% | PASS |
| file_reads | `index_join` | 6.51ms | 7.29ms | 1.120× | 3.42% | PASS |
| file_reads | `index_join_scan` | 3.93ms | 4.83ms | 1.230× | 7.10% | PASS |
| file_reads | `types_table_scan` | 818.13ms | 893.52ms | 1.092× | 0.91% | PASS |
| file_reads | `table_scan` | 947.19ms | 974.27ms | 1.029× | 1.74% | PASS |
| file_reads | `oltp_read_only` | 119.36ms | 103.21ms | 0.865× | 1.22% | PASS |
| file_writes | `oltp_bulk_insert` | 146.65ms | 225.94ms | 1.541× | 0.79% | PASS |
| file_writes | `oltp_insert` | 22.19ms | 32.95ms | 1.485× | 1.42% | PASS |
| file_writes | `oltp_update_index` | 70.10ms | 114.88ms | 1.639× | 1.25% | PASS |
| file_writes | `oltp_update_non_index` | 48.51ms | 74.00ms | 1.525× | 1.21% | PASS |
| file_writes | `oltp_delete_insert` | 53.31ms | 87.77ms | 1.646× | 1.65% | PASS |
| file_writes | `oltp_write_only` | 34.82ms | 55.71ms | 1.600× | 1.36% | PASS |
| file_writes | `types_delete_insert` | 32.26ms | 47.30ms | 1.466× | 1.86% | PASS |
| file_writes | `oltp_read_write` | 73.94ms | 107.57ms | 1.455× | 1.24% | PASS |
| ac_reads | `oltp_point_select` | 27.43ms | 31.68ms | 1.155× | 0.55% | PASS |
| ac_reads | `oltp_range_select` | 11.78ms | 10.98ms | 0.932× | 0.97% | PASS |
| ac_reads | `oltp_sum_range` | 11.69ms | 10.71ms | 0.916× | 1.16% | PASS |
| ac_reads | `oltp_order_range` | 2.48ms | 2.43ms | 0.979× | 1.71% | PASS |
| ac_reads | `oltp_distinct_range` | 3.13ms | 3.10ms | 0.989× | 1.65% | PASS |
| ac_reads | `oltp_index_scan` | 4.45ms | 5.43ms | 1.220× | 1.67% | PASS |
| ac_reads | `select_random_points` | 15.94ms | 18.16ms | 1.139× | 1.49% | PASS |
| ac_reads | `select_random_ranges` | 3.92ms | 4.50ms | 1.148× | 1.81% | PASS |
| ac_reads | `covering_index_scan` | 4.00ms | 3.90ms | 0.974× | 1.70% | PASS |
| ac_reads | `groupby_scan` | 23.79ms | 24.87ms | 1.045× | 0.43% | PASS |
| ac_reads | `index_join` | 6.44ms | 8.15ms | 1.264× | 2.15% | PASS |
| ac_reads | `index_join_scan` | 4.48ms | 5.03ms | 1.123× | 2.85% | PASS |
| ac_reads | `types_table_scan` | 824.67ms | 902.87ms | 1.095× | 1.38% | PASS |
| ac_reads | `table_scan` | 947.79ms | 976.14ms | 1.030× | 3.72% | PASS |
| ac_reads | `oltp_read_only` | 95.22ms | 103.79ms | 1.090× | 1.20% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 8.56ms | 29.99ms | 3.505× | 5.21% | PASS |
| ac_writes | `oltp_insert_ac` | 10.38ms | 39.25ms | 3.780× | 4.99% | PASS |
| ac_writes | `oltp_update_index_ac` | 11.28ms | 49.42ms | 4.380× | 3.41% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 8.73ms | 36.08ms | 4.132× | 4.03% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 9.99ms | 44.55ms | 4.458× | 3.57% | PASS |
| ac_writes | `oltp_write_only_ac` | 10.07ms | 43.54ms | 4.324× | 4.71% | PASS |
| ac_writes | `types_delete_insert_ac` | 8.41ms | 35.77ms | 4.255× | 7.25% | PASS |
| ac_writes | `oltp_read_write_ac` | 12.99ms | 47.37ms | 3.646× | 4.75% | PASS |

</details>

<details>
<summary>blobpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 29.16ms | 36.51ms | 1.252× | 1.40% | PASS |
| mem_reads | `oltp_range_select` | 12.95ms | 14.14ms | 1.092× | 1.83% | PASS |
| mem_reads | `oltp_sum_range` | 11.34ms | 13.69ms | 1.207× | 1.55% | PASS |
| mem_reads | `oltp_order_range` | 2.88ms | 3.17ms | 1.101× | 1.26% | PASS |
| mem_reads | `oltp_distinct_range` | 3.88ms | 4.29ms | 1.108× | 1.08% | PASS |
| mem_reads | `oltp_index_scan` | 4.30ms | 5.97ms | 1.391× | 1.69% | PASS |
| mem_reads | `select_random_points` | 17.30ms | 20.29ms | 1.173× | 1.56% | PASS |
| mem_reads | `select_random_ranges` | 3.75ms | 5.12ms | 1.367× | 1.47% | PASS |
| mem_reads | `covering_index_scan` | 4.27ms | 4.38ms | 1.026× | 1.26% | PASS |
| mem_reads | `groupby_scan` | 32.67ms | 35.20ms | 1.077× | 2.38% | PASS |
| mem_reads | `index_join` | 6.70ms | 8.87ms | 1.323× | 1.13% | PASS |
| mem_reads | `index_join_scan` | 4.13ms | 5.39ms | 1.305× | 3.54% | PASS |
| mem_reads | `types_table_scan` | 1.04s | 1.27s | 1.220× | 0.32% | PASS |
| mem_reads | `table_scan` | 1.16s | 1.34s | 1.156× | 0.36% | PASS |
| mem_reads | `oltp_read_only` | 118.15ms | 135.17ms | 1.144× | 1.04% | PASS |
| mem_writes | `oltp_bulk_insert` | 233.80ms | 351.57ms | 1.504× | 0.93% | PASS |
| mem_writes | `oltp_insert` | 19.23ms | 39.96ms | 2.079× | 0.83% | PASS |
| mem_writes | `oltp_update_index` | 66.37ms | 131.70ms | 1.984× | 1.05% | PASS |
| mem_writes | `oltp_update_non_index` | 47.69ms | 85.38ms | 1.790× | 0.81% | PASS |
| mem_writes | `oltp_delete_insert` | 47.59ms | 104.55ms | 2.197× | 0.95% | PASS |
| mem_writes | `oltp_write_only` | 27.16ms | 62.99ms | 2.319× | 1.01% | PASS |
| mem_writes | `types_delete_insert` | 32.33ms | 56.08ms | 1.735× | 1.21% | PASS |
| mem_writes | `oltp_read_write` | 82.67ms | 139.81ms | 1.691× | 1.08% | PASS |
| file_reads | `oltp_point_select` | 97.37ms | 61.49ms | 0.632× | 0.85% | PASS |
| file_reads | `oltp_range_select` | 19.95ms | 16.84ms | 0.844× | 1.84% | PASS |
| file_reads | `oltp_sum_range` | 18.46ms | 16.62ms | 0.900× | 0.88% | PASS |
| file_reads | `oltp_order_range` | 3.70ms | 3.50ms | 0.944× | 1.44% | PASS |
| file_reads | `oltp_distinct_range` | 4.73ms | 4.61ms | 0.974× | 1.09% | PASS |
| file_reads | `oltp_index_scan` | 11.30ms | 8.79ms | 0.778× | 1.44% | PASS |
| file_reads | `select_random_points` | 24.74ms | 23.72ms | 0.959× | 2.37% | PASS |
| file_reads | `select_random_ranges` | 10.71ms | 7.61ms | 0.710× | 1.22% | PASS |
| file_reads | `covering_index_scan` | 11.15ms | 7.04ms | 0.631× | 1.54% | PASS |
| file_reads | `groupby_scan` | 33.62ms | 37.06ms | 1.102× | 1.96% | PASS |
| file_reads | `index_join` | 10.54ms | 11.06ms | 1.050× | 1.46% | PASS |
| file_reads | `index_join_scan` | 5.21ms | 5.90ms | 1.133× | 2.42% | PASS |
| file_reads | `types_table_scan` | 1.05s | 1.27s | 1.211× | 0.47% | PASS |
| file_reads | `table_scan` | 1.17s | 1.34s | 1.146× | 0.59% | PASS |
| file_reads | `oltp_read_only` | 217.39ms | 172.88ms | 0.795× | 0.80% | PASS |
| file_writes | `oltp_bulk_insert` | 247.92ms | 379.49ms | 1.531× | 0.82% | PASS |
| file_writes | `oltp_insert` | 30.90ms | 52.86ms | 1.711× | 1.50% | PASS |
| file_writes | `oltp_update_index` | 100.19ms | 167.08ms | 1.668× | 0.94% | PASS |
| file_writes | `oltp_update_non_index` | 77.64ms | 110.92ms | 1.429× | 1.02% | PASS |
| file_writes | `oltp_delete_insert` | 79.75ms | 134.26ms | 1.683× | 1.32% | PASS |
| file_writes | `oltp_write_only` | 55.55ms | 87.47ms | 1.575× | 1.45% | PASS |
| file_writes | `types_delete_insert` | 52.18ms | 72.83ms | 1.396× | 1.85% | PASS |
| file_writes | `oltp_read_write` | 112.75ms | 164.34ms | 1.458× | 1.45% | PASS |
| ac_reads | `oltp_point_select` | 51.85ms | 61.63ms | 1.189× | 0.93% | PASS |
| ac_reads | `oltp_range_select` | 15.64ms | 16.89ms | 1.080× | 2.05% | PASS |
| ac_reads | `oltp_sum_range` | 14.04ms | 16.58ms | 1.181× | 1.26% | PASS |
| ac_reads | `oltp_order_range` | 3.29ms | 3.50ms | 1.064× | 1.93% | PASS |
| ac_reads | `oltp_distinct_range` | 4.26ms | 4.63ms | 1.088× | 1.17% | PASS |
| ac_reads | `oltp_index_scan` | 6.74ms | 8.78ms | 1.304× | 2.26% | PASS |
| ac_reads | `select_random_points` | 20.28ms | 24.02ms | 1.185× | 1.65% | PASS |
| ac_reads | `select_random_ranges` | 6.25ms | 7.62ms | 1.219× | 1.40% | PASS |
| ac_reads | `covering_index_scan` | 6.85ms | 7.00ms | 1.022× | 3.92% | PASS |
| ac_reads | `groupby_scan` | 33.22ms | 37.01ms | 1.114× | 2.92% | PASS |
| ac_reads | `index_join` | 8.21ms | 10.96ms | 1.335× | 2.94% | PASS |
| ac_reads | `index_join_scan` | 4.74ms | 6.07ms | 1.281× | 2.72% | PASS |
| ac_reads | `types_table_scan` | 1.05s | 1.27s | 1.214× | 0.66% | PASS |
| ac_reads | `table_scan` | 1.17s | 1.33s | 1.143× | 0.71% | PASS |
| ac_reads | `oltp_read_only` | 152.02ms | 173.05ms | 1.138× | 0.93% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 19.82ms | 60.00ms | 3.027× | 5.61% | PASS |
| ac_writes | `oltp_insert_ac` | 22.76ms | 80.56ms | 3.540× | 4.49% | PASS |
| ac_writes | `oltp_update_index_ac` | 25.32ms | 91.66ms | 3.620× | 5.48% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 20.57ms | 72.12ms | 3.506× | 5.29% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 22.57ms | 83.16ms | 3.685× | 5.49% | PASS |
| ac_writes | `oltp_write_only_ac` | 23.13ms | 81.08ms | 3.506× | 4.49% | PASS |
| ac_writes | `types_delete_insert_ac` | 19.66ms | 72.52ms | 3.690× | 5.99% | PASS |
| ac_writes | `oltp_read_write_ac` | 27.85ms | 89.63ms | 3.219× | 3.93% | PASS |

</details>

<details>
<summary>compositepk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 22.98ms | 27.24ms | 1.185× | 1.28% | PASS |
| mem_reads | `oltp_range_select` | 13.60ms | 15.86ms | 1.166× | 1.79% | PASS |
| mem_reads | `oltp_sum_range` | 13.14ms | 15.13ms | 1.152× | 1.57% | PASS |
| mem_reads | `oltp_order_range` | 2.77ms | 3.02ms | 1.094× | 1.46% | PASS |
| mem_reads | `oltp_distinct_range` | 3.48ms | 3.84ms | 1.103× | 1.14% | PASS |
| mem_reads | `oltp_index_scan` | 3.32ms | 4.25ms | 1.280× | 1.93% | PASS |
| mem_reads | `select_random_points` | 20.14ms | 23.81ms | 1.183× | 0.64% | PASS |
| mem_reads | `select_random_ranges` | 5.29ms | 6.17ms | 1.168× | 1.38% | PASS |
| mem_reads | `covering_index_scan` | 2.85ms | 2.92ms | 1.022× | 1.21% | PASS |
| mem_reads | `groupby_scan` | 29.45ms | 31.71ms | 1.077× | 1.21% | PASS |
| mem_reads | `index_join` | 6.12ms | 7.89ms | 1.288× | 1.00% | PASS |
| mem_reads | `index_join_scan` | 2.87ms | 4.25ms | 1.482× | 2.82% | PASS |
| mem_reads | `types_table_scan` | 864.07ms | 993.74ms | 1.150× | 0.32% | PASS |
| mem_reads | `table_scan` | 994.31ms | 1.08s | 1.083× | 0.16% | PASS |
| mem_reads | `oltp_read_only` | 107.36ms | 122.66ms | 1.143× | 0.42% | PASS |
| mem_writes | `oltp_bulk_insert` | 163.55ms | 231.69ms | 1.417× | 0.38% | PASS |
| mem_writes | `oltp_insert` | 13.50ms | 24.74ms | 1.833× | 0.47% | PASS |
| mem_writes | `oltp_update_index` | 47.35ms | 85.14ms | 1.798× | 0.99% | PASS |
| mem_writes | `oltp_update_non_index` | 34.27ms | 59.54ms | 1.737× | 1.12% | PASS |
| mem_writes | `oltp_delete_insert` | 35.02ms | 68.60ms | 1.959× | 1.07% | PASS |
| mem_writes | `oltp_write_only` | 18.92ms | 41.81ms | 2.210× | 1.75% | PASS |
| mem_writes | `types_delete_insert` | 22.20ms | 38.27ms | 1.724× | 0.87% | PASS |
| mem_writes | `oltp_read_write` | 67.18ms | 106.23ms | 1.581× | 0.87% | PASS |
| file_reads | `oltp_point_select` | 47.52ms | 35.20ms | 0.741× | 0.62% | PASS |
| file_reads | `oltp_range_select` | 16.70ms | 16.80ms | 1.006× | 1.38% | PASS |
| file_reads | `oltp_sum_range` | 15.93ms | 16.02ms | 1.006× | 1.38% | PASS |
| file_reads | `oltp_order_range` | 3.07ms | 3.17ms | 1.032× | 0.96% | PASS |
| file_reads | `oltp_distinct_range` | 3.85ms | 3.99ms | 1.035× | 1.28% | PASS |
| file_reads | `oltp_index_scan` | 5.96ms | 5.25ms | 0.881× | 2.57% | PASS |
| file_reads | `select_random_points` | 23.24ms | 24.97ms | 1.074× | 1.29% | PASS |
| file_reads | `select_random_ranges` | 7.97ms | 7.13ms | 0.895× | 1.35% | PASS |
| file_reads | `covering_index_scan` | 5.45ms | 3.84ms | 0.704× | 1.41% | PASS |
| file_reads | `groupby_scan` | 29.79ms | 31.75ms | 1.066× | 0.83% | PASS |
| file_reads | `index_join` | 7.62ms | 8.52ms | 1.118× | 0.89% | PASS |
| file_reads | `index_join_scan` | 3.31ms | 4.58ms | 1.381× | 1.75% | PASS |
| file_reads | `types_table_scan` | 868.49ms | 998.08ms | 1.149× | 0.33% | PASS |
| file_reads | `table_scan` | 995.02ms | 1.08s | 1.087× | 0.30% | PASS |
| file_reads | `oltp_read_only` | 142.50ms | 133.84ms | 0.939× | 0.49% | PASS |
| file_writes | `oltp_bulk_insert` | 214.91ms | 294.96ms | 1.372× | 1.95% | PASS |
| file_writes | `oltp_insert` | 27.70ms | 46.18ms | 1.667× | 1.71% | PASS |
| file_writes | `oltp_update_index` | 150.83ms | 158.46ms | 1.051× | 1.26% | PASS |
| file_writes | `oltp_update_non_index` | 124.38ms | 115.81ms | 0.931× | 0.68% | PASS |
| file_writes | `oltp_delete_insert` | 123.76ms | 131.01ms | 1.059× | 1.00% | PASS |
| file_writes | `oltp_write_only` | 90.44ms | 93.86ms | 1.038× | 1.11% | PASS |
| file_writes | `types_delete_insert` | 82.32ms | 74.63ms | 0.907× | 1.36% | PASS |
| file_writes | `oltp_read_write` | 138.56ms | 158.77ms | 1.146× | 0.50% | PASS |
| ac_reads | `oltp_point_select` | 31.28ms | 35.24ms | 1.127× | 0.80% | PASS |
| ac_reads | `oltp_range_select` | 15.10ms | 16.83ms | 1.115× | 0.99% | PASS |
| ac_reads | `oltp_sum_range` | 14.30ms | 16.03ms | 1.121× | 1.25% | PASS |
| ac_reads | `oltp_order_range` | 2.96ms | 3.18ms | 1.077× | 1.27% | PASS |
| ac_reads | `oltp_distinct_range` | 3.72ms | 4.01ms | 1.077× | 0.93% | PASS |
| ac_reads | `oltp_index_scan` | 4.39ms | 5.28ms | 1.202× | 2.14% | PASS |
| ac_reads | `select_random_points` | 21.59ms | 25.01ms | 1.159× | 1.39% | PASS |
| ac_reads | `select_random_ranges` | 6.32ms | 7.10ms | 1.125× | 1.49% | PASS |
| ac_reads | `covering_index_scan` | 3.76ms | 3.87ms | 1.029× | 2.94% | PASS |
| ac_reads | `groupby_scan` | 29.91ms | 31.79ms | 1.063× | 0.90% | PASS |
| ac_reads | `index_join` | 6.82ms | 8.55ms | 1.253× | 1.09% | PASS |
| ac_reads | `index_join_scan` | 3.25ms | 4.62ms | 1.421× | 1.68% | PASS |
| ac_reads | `types_table_scan` | 869.32ms | 997.89ms | 1.148× | 0.31% | PASS |
| ac_reads | `table_scan` | 995.69ms | 1.08s | 1.087× | 0.25% | PASS |
| ac_reads | `oltp_read_only` | 118.55ms | 133.57ms | 1.127× | 0.47% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 24.21ms | 62.10ms | 2.565× | 3.26% | PASS |
| ac_writes | `oltp_insert_ac` | 25.56ms | 75.44ms | 2.951× | 3.29% | PASS |
| ac_writes | `oltp_update_index_ac` | 26.43ms | 82.93ms | 3.137× | 2.80% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 24.31ms | 69.06ms | 2.841× | 2.12% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 25.31ms | 77.39ms | 3.058× | 3.76% | PASS |
| ac_writes | `oltp_write_only_ac` | 25.33ms | 77.67ms | 3.066× | 3.19% | PASS |
| ac_writes | `types_delete_insert_ac` | 23.92ms | 69.96ms | 2.924× | 3.42% | PASS |
| ac_writes | `oltp_read_write_ac` | 28.94ms | 82.88ms | 2.864× | 4.22% | PASS |

</details>

## Version-control latency

Wall time: 2m 8s. Samples per benchmark: 101.

| Benchmark | Median | Ceiling | Ceiling used | MAD | Result |
|---|---:|---:|---:|---:|---|
| `status_clean_many_tables` | 78.92ms | 200.00ms | 39.5% | 0.40% | PASS |
| `status_dirty_many_tables` | 82.50ms | 200.00ms | 41.2% | 0.49% | PASS |
| `diff_regular_working_one_table` | 74.97ms | 150.00ms | 50.0% | 0.40% | PASS |
| `diff_regular_working_many_tables` | 87.52ms | 200.00ms | 43.8% | 0.32% | PASS |
| `diff_stat_working_many_tables` | 87.36ms | 200.00ms | 43.7% | 0.32% | PASS |
| `diff_schema_working_many_tables` | 87.79ms | 200.00ms | 43.9% | 0.37% | PASS |
| `branch_list_many_branches` | 19.00ms | 100.00ms | 19.0% | 2.12% | PASS |
| `branch_create_delete` | 20.79ms | 100.00ms | 20.8% | 1.44% | PASS |
| `checkout_branch_clean` | 51.23ms | 200.00ms | 25.6% | 0.80% | PASS |
| `merge_data_no_conflicts` | 24.78ms | 150.00ms | 16.5% | 1.16% | PASS |
| `merge_schema_no_conflicts` | 17.91ms | 100.00ms | 17.9% | 1.13% | PASS |
| `merge_data_conflicts` | 117.77ms | 250.00ms | 47.1% | 0.35% | PASS |
| `merge_data_conflicts_with_resolve` | 118.15ms | 250.00ms | 47.3% | 0.30% | PASS |

Version-control ceiling result: **PASS**.

## Reproducing

The workload definitions live in `test/sysbench_compare*.sh` and `test/vc_perf_ceiling.sh`. The nightly workflow retains the complete raw samples and generated reports as Actions artifacts for 30 days.
