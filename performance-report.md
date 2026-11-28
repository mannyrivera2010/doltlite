# DoltLite Performance Report

> Nightly result: **PASS**
>
> Generated: 2026-11-28 19:21 UTC
>
> Commit: [`c741ef549a0c986248e405c3eee0625ff3b55613`](https://github.com/dolthub/doltlite/commit/c741ef549a0c986248e405c3eee0625ff3b55613)
>
> Runner: ubuntu26 20261122.9.1
>
> [GitHub Actions run](https://github.com/mannyrivera2010/doltlite/actions/runs/46171978260)

This report compares optimized DoltLite against stock SQLite on the same GitHub-hosted runner. Baseline and candidate execution order alternates on each repetition. Reported timings are medians; MAD is the median absolute deviation and describes run-to-run noise.

## SQL workload summary

| Key shape | Workloads | Samples/workload | Wall time | SQLite median total | DoltLite median total | Ratio | Median paired-ratio MAD | Result |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| int | 69 | 55 | 1h 13m 4s | 8.92s | 11.73s | 1.315× | 1.73% | **PASS** |
| textpk | 69 | 55 | 1h 34m 44s | 10.75s | 11.93s | 1.109× | 2.09% | **PASS** |
| blobpk | 69 | 55 | 57m 12s | 6.70s | 7.96s | 1.187× | 1.61% | **PASS** |
| compositepk | 69 | 55 | 1h 1m 23s | 6.63s | 7.51s | 1.132× | 2.32% | **PASS** |

The absolute ceiling is 2.5× per ordinary workload and 2.0× for a section average. Durable autocommit writes use 10.0× and 5.0× ceilings respectively.

<details>
<summary>int workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 24.36ms | 29.17ms | 1.197× | 1.39% | PASS |
| mem_reads | `oltp_range_select` | 10.87ms | 12.53ms | 1.153× | 1.91% | PASS |
| mem_reads | `oltp_sum_range` | 9.85ms | 12.19ms | 1.238× | 2.02% | PASS |
| mem_reads | `oltp_order_range` | 2.78ms | 3.09ms | 1.113× | 1.08% | PASS |
| mem_reads | `oltp_distinct_range` | 3.76ms | 4.22ms | 1.122× | 1.01% | PASS |
| mem_reads | `oltp_index_scan` | 4.14ms | 5.43ms | 1.310× | 1.71% | PASS |
| mem_reads | `select_random_points` | 11.60ms | 11.17ms | 0.963× | 6.50% | PASS |
| mem_reads | `select_random_ranges` | 3.00ms | 3.95ms | 1.319× | 3.71% | PASS |
| mem_reads | `covering_index_scan` | 4.16ms | 4.17ms | 1.004× | 1.68% | PASS |
| mem_reads | `groupby_scan` | 31.60ms | 36.08ms | 1.142× | 2.48% | PASS |
| mem_reads | `index_join` | 6.03ms | 7.89ms | 1.308× | 1.51% | PASS |
| mem_reads | `index_join_scan` | 3.43ms | 4.40ms | 1.284× | 2.05% | PASS |
| mem_reads | `types_table_scan` | 1.06s | 1.35s | 1.279× | 1.03% | PASS |
| mem_reads | `table_scan` | 1.21s | 1.47s | 1.215× | 1.45% | PASS |
| mem_reads | `oltp_read_only` | 111.76ms | 126.06ms | 1.128× | 2.00% | PASS |
| mem_writes | `oltp_bulk_insert` | 181.07ms | 252.59ms | 1.395× | 1.37% | PASS |
| mem_writes | `oltp_insert` | 15.22ms | 28.09ms | 1.846× | 0.93% | PASS |
| mem_writes | `oltp_update_index` | 50.05ms | 104.73ms | 2.093× | 1.22% | PASS |
| mem_writes | `oltp_update_non_index` | 34.06ms | 61.28ms | 1.799× | 1.74% | PASS |
| mem_writes | `oltp_delete_insert` | 43.84ms | 80.13ms | 1.828× | 1.89% | PASS |
| mem_writes | `oltp_write_only` | 21.67ms | 46.88ms | 2.163× | 1.47% | PASS |
| mem_writes | `types_delete_insert` | 25.68ms | 42.32ms | 1.648× | 1.65% | PASS |
| mem_writes | `oltp_read_write` | 68.06ms | 111.04ms | 1.632× | 1.20% | PASS |
| file_reads | `oltp_point_select` | 92.61ms | 52.85ms | 0.571× | 0.98% | PASS |
| file_reads | `oltp_range_select` | 17.66ms | 15.07ms | 0.853× | 2.00% | PASS |
| file_reads | `oltp_sum_range` | 16.74ms | 14.77ms | 0.882× | 1.47% | PASS |
| file_reads | `oltp_order_range` | 3.62ms | 3.41ms | 0.942× | 2.17% | PASS |
| file_reads | `oltp_distinct_range` | 4.55ms | 4.53ms | 0.996× | 1.97% | PASS |
| file_reads | `oltp_index_scan` | 10.92ms | 7.89ms | 0.722× | 1.45% | PASS |
| file_reads | `select_random_points` | 17.92ms | 13.64ms | 0.761× | 3.51% | PASS |
| file_reads | `select_random_ranges` | 9.89ms | 6.40ms | 0.647× | 1.67% | PASS |
| file_reads | `covering_index_scan` | 11.14ms | 6.78ms | 0.608× | 1.17% | PASS |
| file_reads | `groupby_scan` | 32.38ms | 35.42ms | 1.094× | 2.47% | PASS |
| file_reads | `index_join` | 9.92ms | 9.82ms | 0.990× | 1.92% | PASS |
| file_reads | `index_join_scan` | 4.36ms | 4.87ms | 1.117× | 2.43% | PASS |
| file_reads | `types_table_scan` | 1.03s | 1.37s | 1.326× | 0.50% | PASS |
| file_reads | `table_scan` | 1.16s | 1.46s | 1.255× | 0.77% | PASS |
| file_reads | `oltp_read_only` | 214.46ms | 162.09ms | 0.756× | 0.77% | PASS |
| file_writes | `oltp_bulk_insert` | 193.50ms | 274.21ms | 1.417× | 1.02% | PASS |
| file_writes | `oltp_insert` | 22.07ms | 34.80ms | 1.577× | 1.90% | PASS |
| file_writes | `oltp_update_index` | 77.55ms | 132.35ms | 1.707× | 1.76% | PASS |
| file_writes | `oltp_update_non_index` | 58.41ms | 85.22ms | 1.459× | 1.56% | PASS |
| file_writes | `oltp_delete_insert` | 68.16ms | 105.07ms | 1.542× | 1.92% | PASS |
| file_writes | `oltp_write_only` | 45.24ms | 64.68ms | 1.430× | 3.36% | PASS |
| file_writes | `types_delete_insert` | 41.60ms | 52.97ms | 1.273× | 2.29% | PASS |
| file_writes | `oltp_read_write` | 95.26ms | 130.17ms | 1.367× | 1.70% | PASS |
| ac_reads | `oltp_point_select` | 47.53ms | 52.83ms | 1.112× | 1.13% | PASS |
| ac_reads | `oltp_range_select` | 13.80ms | 15.14ms | 1.097× | 1.73% | PASS |
| ac_reads | `oltp_sum_range` | 12.88ms | 14.85ms | 1.153× | 1.47% | PASS |
| ac_reads | `oltp_order_range` | 3.20ms | 3.46ms | 1.084× | 2.79% | PASS |
| ac_reads | `oltp_distinct_range` | 4.16ms | 4.56ms | 1.095× | 1.89% | PASS |
| ac_reads | `oltp_index_scan` | 6.38ms | 7.93ms | 1.243× | 1.67% | PASS |
| ac_reads | `select_random_points` | 13.40ms | 13.62ms | 1.016× | 2.23% | PASS |
| ac_reads | `select_random_ranges` | 5.58ms | 6.41ms | 1.148× | 1.65% | PASS |
| ac_reads | `covering_index_scan` | 6.65ms | 6.84ms | 1.029× | 2.49% | PASS |
| ac_reads | `groupby_scan` | 31.86ms | 36.55ms | 1.147× | 2.26% | PASS |
| ac_reads | `index_join` | 7.50ms | 9.82ms | 1.309× | 1.70% | PASS |
| ac_reads | `index_join_scan` | 3.83ms | 4.93ms | 1.287× | 1.73% | PASS |
| ac_reads | `types_table_scan` | 1.03s | 1.38s | 1.335× | 0.45% | PASS |
| ac_reads | `table_scan` | 1.22s | 1.48s | 1.219× | 1.59% | PASS |
| ac_reads | `oltp_read_only` | 146.18ms | 162.28ms | 1.110× | 1.22% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 21.44ms | 66.69ms | 3.110× | 5.96% | PASS |
| ac_writes | `oltp_insert_ac` | 24.46ms | 84.32ms | 3.447× | 8.44% | PASS |
| ac_writes | `oltp_update_index_ac` | 27.42ms | 100.12ms | 3.651× | 9.45% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 21.36ms | 78.75ms | 3.688× | 8.10% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 24.75ms | 87.85ms | 3.549× | 7.07% | PASS |
| ac_writes | `oltp_write_only_ac` | 24.02ms | 86.83ms | 3.615× | 6.82% | PASS |
| ac_writes | `types_delete_insert_ac` | 21.25ms | 75.00ms | 3.530× | 6.43% | PASS |
| ac_writes | `oltp_read_write_ac` | 28.79ms | 95.16ms | 3.305× | 5.15% | PASS |

</details>

<details>
<summary>textpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 31.91ms | 38.58ms | 1.209× | 2.09% | PASS |
| mem_reads | `oltp_range_select` | 16.44ms | 14.83ms | 0.902× | 4.06% | PASS |
| mem_reads | `oltp_sum_range` | 13.87ms | 14.35ms | 1.035× | 2.57% | PASS |
| mem_reads | `oltp_order_range` | 3.25ms | 3.27ms | 1.006× | 0.84% | PASS |
| mem_reads | `oltp_distinct_range` | 4.21ms | 4.37ms | 1.037× | 1.40% | PASS |
| mem_reads | `oltp_index_scan` | 4.58ms | 6.30ms | 1.376× | 2.06% | PASS |
| mem_reads | `select_random_points` | 18.61ms | 20.93ms | 1.125× | 3.43% | PASS |
| mem_reads | `select_random_ranges` | 4.07ms | 5.24ms | 1.287× | 1.89% | PASS |
| mem_reads | `covering_index_scan` | 4.65ms | 4.68ms | 1.006× | 3.04% | PASS |
| mem_reads | `groupby_scan` | 33.99ms | 36.62ms | 1.077× | 2.15% | PASS |
| mem_reads | `index_join` | 7.22ms | 9.85ms | 1.364× | 3.60% | PASS |
| mem_reads | `index_join_scan` | 4.87ms | 5.59ms | 1.149× | 4.75% | PASS |
| mem_reads | `types_table_scan` | 1.25s | 1.27s | 1.020× | 4.72% | PASS |
| mem_reads | `table_scan` | 1.46s | 1.37s | 0.937× | 2.78% | PASS |
| mem_reads | `oltp_read_only` | 132.39ms | 141.95ms | 1.072× | 1.18% | PASS |
| mem_writes | `oltp_bulk_insert` | 231.25ms | 363.88ms | 1.574× | 0.91% | PASS |
| mem_writes | `oltp_insert` | 21.74ms | 40.78ms | 1.876× | 1.27% | PASS |
| mem_writes | `oltp_update_index` | 73.72ms | 141.85ms | 1.924× | 1.65% | PASS |
| mem_writes | `oltp_update_non_index` | 50.77ms | 92.53ms | 1.823× | 1.74% | PASS |
| mem_writes | `oltp_delete_insert` | 54.12ms | 112.45ms | 2.078× | 2.10% | PASS |
| mem_writes | `oltp_write_only` | 30.50ms | 66.45ms | 2.179× | 1.94% | PASS |
| mem_writes | `types_delete_insert` | 33.84ms | 60.17ms | 1.778× | 1.77% | PASS |
| mem_writes | `oltp_read_write` | 92.44ms | 147.14ms | 1.592× | 1.45% | PASS |
| file_reads | `oltp_point_select` | 100.45ms | 62.34ms | 0.621× | 1.13% | PASS |
| file_reads | `oltp_range_select` | 22.47ms | 17.25ms | 0.768× | 2.37% | PASS |
| file_reads | `oltp_sum_range` | 20.22ms | 16.73ms | 0.827× | 2.11% | PASS |
| file_reads | `oltp_order_range` | 4.02ms | 3.56ms | 0.884× | 1.90% | PASS |
| file_reads | `oltp_distinct_range` | 5.19ms | 4.74ms | 0.914× | 1.67% | PASS |
| file_reads | `oltp_index_scan` | 12.04ms | 9.03ms | 0.750× | 1.87% | PASS |
| file_reads | `select_random_points` | 26.99ms | 24.46ms | 0.906× | 2.11% | PASS |
| file_reads | `select_random_ranges` | 11.15ms | 7.74ms | 0.695× | 1.00% | PASS |
| file_reads | `covering_index_scan` | 12.54ms | 7.28ms | 0.580× | 3.08% | PASS |
| file_reads | `groupby_scan` | 35.46ms | 37.32ms | 1.052× | 2.70% | PASS |
| file_reads | `index_join` | 11.94ms | 11.42ms | 0.957× | 2.93% | PASS |
| file_reads | `index_join_scan` | 5.98ms | 6.09ms | 1.017× | 5.45% | PASS |
| file_reads | `types_table_scan` | 1.25s | 1.28s | 1.017× | 1.51% | PASS |
| file_reads | `table_scan` | 1.43s | 1.37s | 0.955× | 1.97% | PASS |
| file_reads | `oltp_read_only` | 233.02ms | 177.81ms | 0.763× | 0.81% | PASS |
| file_writes | `oltp_bulk_insert` | 248.79ms | 394.02ms | 1.584× | 1.30% | PASS |
| file_writes | `oltp_insert` | 47.94ms | 54.92ms | 1.146× | 14.20% | PASS |
| file_writes | `oltp_update_index` | 120.58ms | 180.50ms | 1.497× | 1.28% | PASS |
| file_writes | `oltp_update_non_index` | 108.35ms | 121.81ms | 1.124× | 12.14% | PASS |
| file_writes | `oltp_delete_insert` | 96.21ms | 144.49ms | 1.502× | 1.32% | PASS |
| file_writes | `oltp_write_only` | 83.83ms | 93.25ms | 1.112× | 9.62% | PASS |
| file_writes | `types_delete_insert` | 57.78ms | 79.88ms | 1.382× | 1.84% | PASS |
| file_writes | `oltp_read_write` | 143.72ms | 170.17ms | 1.184× | 5.61% | PASS |
| ac_reads | `oltp_point_select` | 53.15ms | 61.67ms | 1.160× | 1.52% | PASS |
| ac_reads | `oltp_range_select` | 17.52ms | 17.10ms | 0.976× | 2.00% | PASS |
| ac_reads | `oltp_sum_range` | 15.51ms | 16.82ms | 1.084× | 2.16% | PASS |
| ac_reads | `oltp_order_range` | 3.59ms | 3.55ms | 0.989× | 1.29% | PASS |
| ac_reads | `oltp_distinct_range` | 4.62ms | 4.69ms | 1.014× | 1.48% | PASS |
| ac_reads | `oltp_index_scan` | 7.41ms | 8.90ms | 1.201× | 1.37% | PASS |
| ac_reads | `select_random_points` | 21.41ms | 24.01ms | 1.121× | 1.47% | PASS |
| ac_reads | `select_random_ranges` | 6.59ms | 7.72ms | 1.172× | 1.43% | PASS |
| ac_reads | `covering_index_scan` | 8.84ms | 7.47ms | 0.845× | 2.64% | PASS |
| ac_reads | `groupby_scan` | 35.34ms | 37.72ms | 1.067× | 1.78% | PASS |
| ac_reads | `index_join` | 10.57ms | 12.05ms | 1.140× | 5.17% | PASS |
| ac_reads | `index_join_scan` | 5.39ms | 6.04ms | 1.121× | 4.38% | PASS |
| ac_reads | `types_table_scan` | 1.16s | 1.27s | 1.091× | 1.74% | PASS |
| ac_reads | `table_scan` | 1.36s | 1.36s | 1.000× | 4.53% | PASS |
| ac_reads | `oltp_read_only` | 169.22ms | 180.23ms | 1.065× | 1.56% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 20.98ms | 64.87ms | 3.092× | 9.03% | PASS |
| ac_writes | `oltp_insert_ac` | 25.17ms | 80.62ms | 3.203× | 6.09% | PASS |
| ac_writes | `oltp_update_index_ac` | 28.27ms | 97.96ms | 3.465× | 7.29% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 21.98ms | 76.16ms | 3.465× | 8.71% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 24.00ms | 88.41ms | 3.683× | 7.26% | PASS |
| ac_writes | `oltp_write_only_ac` | 24.54ms | 86.55ms | 3.527× | 7.60% | PASS |
| ac_writes | `types_delete_insert_ac` | 21.11ms | 78.41ms | 3.715× | 9.05% | PASS |
| ac_writes | `oltp_read_write_ac` | 30.37ms | 94.28ms | 3.105× | 5.53% | PASS |

</details>

<details>
<summary>blobpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 20.31ms | 24.23ms | 1.193× | 1.01% | PASS |
| mem_reads | `oltp_range_select` | 10.01ms | 9.74ms | 0.973× | 1.30% | PASS |
| mem_reads | `oltp_sum_range` | 9.83ms | 9.34ms | 0.950× | 2.77% | PASS |
| mem_reads | `oltp_order_range` | 2.11ms | 2.21ms | 1.049× | 2.02% | PASS |
| mem_reads | `oltp_distinct_range` | 2.78ms | 2.89ms | 1.039× | 2.12% | PASS |
| mem_reads | `oltp_index_scan` | 3.23ms | 4.15ms | 1.285× | 2.68% | PASS |
| mem_reads | `select_random_points` | 13.05ms | 15.55ms | 1.192× | 2.02% | PASS |
| mem_reads | `select_random_ranges` | 2.80ms | 3.54ms | 1.264× | 1.92% | PASS |
| mem_reads | `covering_index_scan` | 2.78ms | 3.02ms | 1.086× | 4.10% | PASS |
| mem_reads | `groupby_scan` | 23.02ms | 24.47ms | 1.063× | 0.44% | PASS |
| mem_reads | `index_join` | 5.28ms | 6.89ms | 1.305× | 1.78% | PASS |
| mem_reads | `index_join_scan` | 3.21ms | 4.61ms | 1.436× | 3.70% | PASS |
| mem_reads | `types_table_scan` | 798.64ms | 882.56ms | 1.105× | 0.61% | PASS |
| mem_reads | `table_scan` | 893.84ms | 966.40ms | 1.081× | 1.22% | PASS |
| mem_reads | `oltp_read_only` | 80.86ms | 89.82ms | 1.111× | 1.11% | PASS |
| mem_writes | `oltp_bulk_insert` | 136.35ms | 204.52ms | 1.500× | 0.39% | PASS |
| mem_writes | `oltp_insert` | 12.85ms | 25.30ms | 1.970× | 0.73% | PASS |
| mem_writes | `oltp_update_index` | 46.61ms | 89.49ms | 1.920× | 1.42% | PASS |
| mem_writes | `oltp_update_non_index` | 31.02ms | 55.78ms | 1.798× | 1.30% | PASS |
| mem_writes | `oltp_delete_insert` | 33.51ms | 70.73ms | 2.111× | 0.94% | PASS |
| mem_writes | `oltp_write_only` | 18.87ms | 42.05ms | 2.229× | 0.93% | PASS |
| mem_writes | `types_delete_insert` | 20.64ms | 36.64ms | 1.775× | 1.57% | PASS |
| mem_writes | `oltp_read_write` | 54.41ms | 90.95ms | 1.672× | 1.06% | PASS |
| file_reads | `oltp_point_select` | 41.32ms | 30.78ms | 0.745× | 0.71% | PASS |
| file_reads | `oltp_range_select` | 11.64ms | 10.19ms | 0.876× | 1.74% | PASS |
| file_reads | `oltp_sum_range` | 11.26ms | 9.91ms | 0.881× | 2.84% | PASS |
| file_reads | `oltp_order_range` | 2.42ms | 2.31ms | 0.953× | 1.64% | PASS |
| file_reads | `oltp_distinct_range` | 3.02ms | 2.95ms | 0.978× | 1.56% | PASS |
| file_reads | `oltp_index_scan` | 5.39ms | 4.87ms | 0.903× | 1.94% | PASS |
| file_reads | `select_random_points` | 16.29ms | 16.79ms | 1.031× | 1.66% | PASS |
| file_reads | `select_random_ranges` | 5.01ms | 4.24ms | 0.846× | 1.58% | PASS |
| file_reads | `covering_index_scan` | 5.03ms | 3.87ms | 0.769× | 2.43% | PASS |
| file_reads | `groupby_scan` | 23.31ms | 24.74ms | 1.061× | 0.61% | PASS |
| file_reads | `index_join` | 6.64ms | 8.11ms | 1.220× | 3.34% | PASS |
| file_reads | `index_join_scan` | 3.70ms | 5.07ms | 1.370× | 2.78% | PASS |
| file_reads | `types_table_scan` | 808.35ms | 895.77ms | 1.108× | 0.85% | PASS |
| file_reads | `table_scan` | 906.93ms | 975.91ms | 1.076× | 2.35% | PASS |
| file_reads | `oltp_read_only` | 115.38ms | 102.32ms | 0.887× | 0.97% | PASS |
| file_writes | `oltp_bulk_insert` | 146.80ms | 221.32ms | 1.508× | 0.84% | PASS |
| file_writes | `oltp_insert` | 18.30ms | 33.16ms | 1.812× | 1.81% | PASS |
| file_writes | `oltp_update_index` | 65.40ms | 115.88ms | 1.772× | 1.59% | PASS |
| file_writes | `oltp_update_non_index` | 46.40ms | 72.40ms | 1.560× | 1.31% | PASS |
| file_writes | `oltp_delete_insert` | 48.43ms | 87.20ms | 1.800× | 1.29% | PASS |
| file_writes | `oltp_write_only` | 32.27ms | 56.83ms | 1.761× | 2.48% | PASS |
| file_writes | `types_delete_insert` | 31.51ms | 48.05ms | 1.525× | 1.85% | PASS |
| file_writes | `oltp_read_write` | 74.93ms | 111.64ms | 1.490× | 2.27% | PASS |
| ac_reads | `oltp_point_select` | 27.82ms | 31.98ms | 1.150× | 0.87% | PASS |
| ac_reads | `oltp_range_select` | 11.47ms | 10.79ms | 0.941× | 1.14% | PASS |
| ac_reads | `oltp_sum_range` | 11.47ms | 10.57ms | 0.922× | 1.18% | PASS |
| ac_reads | `oltp_order_range` | 2.38ms | 2.38ms | 1.000× | 2.36% | PASS |
| ac_reads | `oltp_distinct_range` | 3.02ms | 3.04ms | 1.008× | 1.61% | PASS |
| ac_reads | `oltp_index_scan` | 4.18ms | 5.15ms | 1.233× | 1.51% | PASS |
| ac_reads | `select_random_points` | 15.10ms | 16.89ms | 1.118× | 1.22% | PASS |
| ac_reads | `select_random_ranges` | 3.75ms | 4.36ms | 1.162× | 1.44% | PASS |
| ac_reads | `covering_index_scan` | 3.60ms | 3.89ms | 1.083× | 1.25% | PASS |
| ac_reads | `groupby_scan` | 23.38ms | 24.94ms | 1.067× | 0.64% | PASS |
| ac_reads | `index_join` | 5.97ms | 7.96ms | 1.333× | 1.62% | PASS |
| ac_reads | `index_join_scan` | 3.71ms | 4.85ms | 1.309× | 3.42% | PASS |
| ac_reads | `types_table_scan` | 804.09ms | 898.63ms | 1.118× | 1.42% | PASS |
| ac_reads | `table_scan` | 949.03ms | 976.65ms | 1.029× | 3.95% | PASS |
| ac_reads | `oltp_read_only` | 97.75ms | 104.12ms | 1.065× | 1.26% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 9.15ms | 31.70ms | 3.464× | 6.16% | PASS |
| ac_writes | `oltp_insert_ac` | 10.23ms | 44.27ms | 4.327× | 4.19% | PASS |
| ac_writes | `oltp_update_index_ac` | 11.24ms | 50.34ms | 4.477× | 3.59% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 9.12ms | 38.81ms | 4.255× | 5.22% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 9.87ms | 45.52ms | 4.614× | 2.48% | PASS |
| ac_writes | `oltp_write_only_ac` | 10.30ms | 43.97ms | 4.268× | 4.27% | PASS |
| ac_writes | `types_delete_insert_ac` | 8.80ms | 37.09ms | 4.213× | 5.69% | PASS |
| ac_writes | `oltp_read_write_ac` | 13.46ms | 50.15ms | 3.725× | 3.86% | PASS |

</details>

<details>
<summary>compositepk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 20.63ms | 23.61ms | 1.145× | 2.25% | PASS |
| mem_reads | `oltp_range_select` | 10.97ms | 11.16ms | 1.017× | 2.53% | PASS |
| mem_reads | `oltp_sum_range` | 10.33ms | 11.18ms | 1.082× | 2.35% | PASS |
| mem_reads | `oltp_order_range` | 2.22ms | 2.19ms | 0.989× | 1.17% | PASS |
| mem_reads | `oltp_distinct_range` | 2.73ms | 2.68ms | 0.982× | 2.09% | PASS |
| mem_reads | `oltp_index_scan` | 2.87ms | 3.73ms | 1.303× | 4.23% | PASS |
| mem_reads | `select_random_points` | 15.90ms | 18.54ms | 1.166× | 2.49% | PASS |
| mem_reads | `select_random_ranges` | 4.42ms | 4.96ms | 1.122× | 1.44% | PASS |
| mem_reads | `covering_index_scan` | 2.24ms | 2.52ms | 1.126× | 5.80% | PASS |
| mem_reads | `groupby_scan` | 21.23ms | 22.20ms | 1.046× | 1.25% | PASS |
| mem_reads | `index_join` | 4.78ms | 6.38ms | 1.336× | 3.80% | PASS |
| mem_reads | `index_join_scan` | 2.85ms | 4.17ms | 1.462× | 2.12% | PASS |
| mem_reads | `types_table_scan` | 685.32ms | 733.20ms | 1.070× | 1.18% | PASS |
| mem_reads | `table_scan` | 769.37ms | 805.94ms | 1.048× | 1.01% | PASS |
| mem_reads | `oltp_read_only` | 75.77ms | 83.26ms | 1.099× | 1.23% | PASS |
| mem_writes | `oltp_bulk_insert` | 138.07ms | 197.77ms | 1.432× | 0.83% | PASS |
| mem_writes | `oltp_insert` | 10.75ms | 22.40ms | 2.084× | 1.66% | PASS |
| mem_writes | `oltp_update_index` | 41.33ms | 78.85ms | 1.908× | 2.10% | PASS |
| mem_writes | `oltp_update_non_index` | 32.49ms | 58.36ms | 1.796× | 1.53% | PASS |
| mem_writes | `oltp_delete_insert` | 30.68ms | 65.82ms | 2.145× | 1.84% | PASS |
| mem_writes | `oltp_write_only` | 17.63ms | 43.50ms | 2.467× | 2.50% | PASS |
| mem_writes | `types_delete_insert` | 19.94ms | 35.30ms | 1.770× | 3.43% | PASS |
| mem_writes | `oltp_read_write` | 51.79ms | 85.04ms | 1.642× | 2.60% | PASS |
| file_reads | `oltp_point_select` | 70.94ms | 40.08ms | 0.565× | 1.72% | PASS |
| file_reads | `oltp_range_select` | 16.09ms | 12.79ms | 0.795× | 1.29% | PASS |
| file_reads | `oltp_sum_range` | 15.86ms | 13.03ms | 0.822× | 1.59% | PASS |
| file_reads | `oltp_order_range` | 2.84ms | 2.43ms | 0.856× | 0.98% | PASS |
| file_reads | `oltp_distinct_range` | 3.29ms | 2.88ms | 0.874× | 1.33% | PASS |
| file_reads | `oltp_index_scan` | 8.38ms | 5.42ms | 0.647× | 2.11% | PASS |
| file_reads | `select_random_points` | 21.02ms | 19.08ms | 0.908× | 1.47% | PASS |
| file_reads | `select_random_ranges` | 9.62ms | 6.57ms | 0.683× | 1.24% | PASS |
| file_reads | `covering_index_scan` | 7.96ms | 4.24ms | 0.533× | 1.99% | PASS |
| file_reads | `groupby_scan` | 22.13ms | 22.89ms | 1.035× | 1.44% | PASS |
| file_reads | `index_join` | 8.13ms | 7.15ms | 0.879× | 2.28% | PASS |
| file_reads | `index_join_scan` | 3.48ms | 4.30ms | 1.237× | 2.96% | PASS |
| file_reads | `types_table_scan` | 698.04ms | 746.33ms | 1.069× | 1.16% | PASS |
| file_reads | `table_scan` | 779.41ms | 807.84ms | 1.036× | 1.33% | PASS |
| file_reads | `oltp_read_only` | 152.32ms | 111.58ms | 0.733× | 1.32% | PASS |
| file_writes | `oltp_bulk_insert` | 189.99ms | 261.84ms | 1.378× | 3.95% | PASS |
| file_writes | `oltp_insert` | 19.44ms | 38.00ms | 1.955× | 2.69% | PASS |
| file_writes | `oltp_update_index` | 155.21ms | 167.35ms | 1.078× | 6.13% | PASS |
| file_writes | `oltp_update_non_index` | 129.00ms | 118.84ms | 0.921× | 6.11% | PASS |
| file_writes | `oltp_delete_insert` | 129.56ms | 128.75ms | 0.994× | 7.69% | PASS |
| file_writes | `oltp_write_only` | 89.19ms | 98.23ms | 1.101× | 6.83% | PASS |
| file_writes | `types_delete_insert` | 79.86ms | 79.17ms | 0.991× | 4.91% | PASS |
| file_writes | `oltp_read_write` | 125.92ms | 143.58ms | 1.140× | 3.33% | PASS |
| ac_reads | `oltp_point_select` | 35.26ms | 40.24ms | 1.141× | 1.70% | PASS |
| ac_reads | `oltp_range_select` | 12.12ms | 12.85ms | 1.060× | 1.65% | PASS |
| ac_reads | `oltp_sum_range` | 11.36ms | 12.54ms | 1.104× | 1.48% | PASS |
| ac_reads | `oltp_order_range` | 2.48ms | 2.44ms | 0.984× | 3.54% | PASS |
| ac_reads | `oltp_distinct_range` | 2.93ms | 2.90ms | 0.990× | 2.32% | PASS |
| ac_reads | `oltp_index_scan` | 4.86ms | 6.02ms | 1.238× | 4.02% | PASS |
| ac_reads | `select_random_points` | 19.16ms | 21.10ms | 1.101× | 4.76% | PASS |
| ac_reads | `select_random_ranges` | 7.35ms | 7.47ms | 1.016× | 21.78% | PASS |
| ac_reads | `covering_index_scan` | 5.39ms | 5.31ms | 0.985× | 7.29% | PASS |
| ac_reads | `groupby_scan` | 23.61ms | 24.62ms | 1.043× | 2.23% | PASS |
| ac_reads | `index_join` | 7.14ms | 9.31ms | 1.304× | 8.01% | PASS |
| ac_reads | `index_join_scan` | 3.38ms | 4.75ms | 1.407× | 7.26% | PASS |
| ac_reads | `types_table_scan` | 684.06ms | 728.41ms | 1.065× | 1.09% | PASS |
| ac_reads | `table_scan` | 797.15ms | 808.97ms | 1.015× | 2.46% | PASS |
| ac_reads | `oltp_read_only` | 106.92ms | 112.55ms | 1.053× | 2.21% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 21.39ms | 54.55ms | 2.551× | 4.35% | PASS |
| ac_writes | `oltp_insert_ac` | 24.91ms | 68.83ms | 2.763× | 3.93% | PASS |
| ac_writes | `oltp_update_index_ac` | 26.58ms | 79.44ms | 2.988× | 4.96% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 21.16ms | 63.25ms | 2.989× | 4.55% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 24.41ms | 70.95ms | 2.906× | 3.43% | PASS |
| ac_writes | `oltp_write_only_ac` | 24.69ms | 70.60ms | 2.860× | 5.75% | PASS |
| ac_writes | `types_delete_insert_ac` | 25.12ms | 59.48ms | 2.368× | 10.05% | PASS |
| ac_writes | `oltp_read_write_ac` | 26.28ms | 74.45ms | 2.833× | 3.06% | PASS |

</details>

## Version-control latency

Wall time: 1m 56s. Samples per benchmark: 101.

| Benchmark | Median | Ceiling | Ceiling used | MAD | Result |
|---|---:|---:|---:|---:|---|
| `status_clean_many_tables` | 62.16ms | 200.00ms | 31.1% | 0.75% | PASS |
| `status_dirty_many_tables` | 65.27ms | 200.00ms | 32.6% | 1.07% | PASS |
| `diff_regular_working_one_table` | 58.17ms | 150.00ms | 38.8% | 0.59% | PASS |
| `diff_regular_working_many_tables` | 68.97ms | 200.00ms | 34.5% | 0.64% | PASS |
| `diff_stat_working_many_tables` | 69.30ms | 200.00ms | 34.6% | 0.86% | PASS |
| `diff_schema_working_many_tables` | 69.07ms | 200.00ms | 34.5% | 0.67% | PASS |
| `branch_list_many_branches` | 17.43ms | 100.00ms | 17.4% | 1.47% | PASS |
| `branch_create_delete` | 24.98ms | 100.00ms | 25.0% | 4.51% | PASS |
| `checkout_branch_clean` | 85.65ms | 200.00ms | 42.8% | 3.92% | PASS |
| `merge_data_no_conflicts` | 31.60ms | 150.00ms | 21.1% | 3.97% | PASS |
| `merge_schema_no_conflicts` | 16.92ms | 100.00ms | 16.9% | 2.22% | PASS |
| `merge_data_conflicts` | 95.15ms | 250.00ms | 38.1% | 0.32% | PASS |
| `merge_data_conflicts_with_resolve` | 95.51ms | 250.00ms | 38.2% | 0.25% | PASS |

Version-control ceiling result: **PASS**.

## Reproducing

The workload definitions live in `test/sysbench_compare*.sh` and `test/vc_perf_ceiling.sh`. The nightly workflow retains the complete raw samples and generated reports as Actions artifacts for 30 days.
