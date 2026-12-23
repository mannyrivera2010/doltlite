# DoltLite Performance Report

> Nightly result: **PASS**
>
> Generated: 2026-12-23 18:25 UTC
>
> Commit: [`c741ef549a0c986248e405c3eee0625ff3b55613`](https://github.com/dolthub/doltlite/commit/c741ef549a0c986248e405c3eee0625ff3b55613)
>
> Runner: ubuntu26 20261214.36.1
>
> [GitHub Actions run](https://github.com/mannyrivera2010/doltlite/actions/runs/51386289703)

This report compares optimized DoltLite against stock SQLite on the same GitHub-hosted runner. Baseline and candidate execution order alternates on each repetition. Reported timings are medians; MAD is the median absolute deviation and describes run-to-run noise.

## SQL workload summary

| Key shape | Workloads | Samples/workload | Wall time | SQLite median total | DoltLite median total | Ratio | Median paired-ratio MAD | Result |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| int | 69 | 55 | 1h 12m 39s | 8.69s | 11.70s | 1.347× | 1.66% | **PASS** |
| textpk | 69 | 55 | 1h 14m 42s | 7.93s | 9.13s | 1.151× | 2.39% | **PASS** |
| blobpk | 69 | 55 | 1h 32m 15s | 9.94s | 10.59s | 1.066× | 2.66% | **PASS** |
| compositepk | 69 | 55 | 1h 10m 4s | 7.93s | 9.43s | 1.189× | 1.51% | **PASS** |

The absolute ceiling is 2.5× per ordinary workload and 2.0× for a section average. Durable autocommit writes use 10.0× and 5.0× ceilings respectively.

<details>
<summary>int workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 25.77ms | 29.80ms | 1.156× | 2.39% | PASS |
| mem_reads | `oltp_range_select` | 11.44ms | 12.37ms | 1.081× | 2.43% | PASS |
| mem_reads | `oltp_sum_range` | 10.05ms | 12.14ms | 1.208× | 2.35% | PASS |
| mem_reads | `oltp_order_range` | 2.67ms | 3.04ms | 1.140× | 1.51% | PASS |
| mem_reads | `oltp_distinct_range` | 3.66ms | 4.14ms | 1.130× | 0.84% | PASS |
| mem_reads | `oltp_index_scan` | 3.87ms | 5.09ms | 1.315× | 1.30% | PASS |
| mem_reads | `select_random_points` | 10.30ms | 11.00ms | 1.067× | 2.94% | PASS |
| mem_reads | `select_random_ranges` | 2.99ms | 3.94ms | 1.314× | 2.34% | PASS |
| mem_reads | `covering_index_scan` | 4.15ms | 4.13ms | 0.996× | 1.46% | PASS |
| mem_reads | `groupby_scan` | 31.38ms | 35.97ms | 1.146× | 1.83% | PASS |
| mem_reads | `index_join` | 5.98ms | 7.71ms | 1.288× | 0.95% | PASS |
| mem_reads | `index_join_scan` | 3.36ms | 4.45ms | 1.325× | 2.88% | PASS |
| mem_reads | `types_table_scan` | 1.03s | 1.40s | 1.362× | 0.59% | PASS |
| mem_reads | `table_scan` | 1.14s | 1.46s | 1.280× | 0.45% | PASS |
| mem_reads | `oltp_read_only` | 105.34ms | 124.16ms | 1.179× | 0.91% | PASS |
| mem_writes | `oltp_bulk_insert` | 179.81ms | 252.67ms | 1.405× | 1.01% | PASS |
| mem_writes | `oltp_insert` | 15.26ms | 28.19ms | 1.848× | 0.74% | PASS |
| mem_writes | `oltp_update_index` | 49.83ms | 105.83ms | 2.124× | 1.12% | PASS |
| mem_writes | `oltp_update_non_index` | 33.89ms | 61.38ms | 1.811× | 1.66% | PASS |
| mem_writes | `oltp_delete_insert` | 43.72ms | 80.17ms | 1.834× | 1.22% | PASS |
| mem_writes | `oltp_write_only` | 21.29ms | 46.25ms | 2.172× | 1.53% | PASS |
| mem_writes | `types_delete_insert` | 24.74ms | 42.38ms | 1.713× | 2.50% | PASS |
| mem_writes | `oltp_read_write` | 66.95ms | 109.85ms | 1.641× | 1.25% | PASS |
| file_reads | `oltp_point_select` | 93.24ms | 52.63ms | 0.564× | 0.96% | PASS |
| file_reads | `oltp_range_select` | 17.85ms | 14.62ms | 0.819× | 3.59% | PASS |
| file_reads | `oltp_sum_range` | 17.08ms | 14.68ms | 0.859× | 2.07% | PASS |
| file_reads | `oltp_order_range` | 3.52ms | 3.38ms | 0.962× | 2.12% | PASS |
| file_reads | `oltp_distinct_range` | 4.52ms | 4.48ms | 0.992× | 1.75% | PASS |
| file_reads | `oltp_index_scan` | 11.22ms | 7.82ms | 0.698× | 2.54% | PASS |
| file_reads | `select_random_points` | 18.58ms | 13.56ms | 0.730× | 4.55% | PASS |
| file_reads | `select_random_ranges` | 10.03ms | 6.44ms | 0.642× | 1.79% | PASS |
| file_reads | `covering_index_scan` | 11.43ms | 6.76ms | 0.591× | 1.53% | PASS |
| file_reads | `groupby_scan` | 32.39ms | 36.49ms | 1.127× | 2.54% | PASS |
| file_reads | `index_join` | 9.94ms | 9.60ms | 0.966× | 2.02% | PASS |
| file_reads | `index_join_scan` | 4.45ms | 4.95ms | 1.113× | 1.96% | PASS |
| file_reads | `types_table_scan` | 1.03s | 1.39s | 1.349× | 0.45% | PASS |
| file_reads | `table_scan` | 1.14s | 1.45s | 1.273× | 0.38% | PASS |
| file_reads | `oltp_read_only` | 207.47ms | 159.94ms | 0.771× | 0.89% | PASS |
| file_writes | `oltp_bulk_insert` | 192.22ms | 273.42ms | 1.422× | 1.21% | PASS |
| file_writes | `oltp_insert` | 22.33ms | 35.68ms | 1.598× | 2.23% | PASS |
| file_writes | `oltp_update_index` | 77.35ms | 131.76ms | 1.703× | 1.58% | PASS |
| file_writes | `oltp_update_non_index` | 57.50ms | 84.82ms | 1.475× | 1.50% | PASS |
| file_writes | `oltp_delete_insert` | 67.98ms | 104.00ms | 1.530× | 1.09% | PASS |
| file_writes | `oltp_write_only` | 45.95ms | 65.19ms | 1.419× | 2.18% | PASS |
| file_writes | `types_delete_insert` | 40.87ms | 52.57ms | 1.286× | 1.40% | PASS |
| file_writes | `oltp_read_write` | 93.51ms | 127.97ms | 1.368× | 1.29% | PASS |
| ac_reads | `oltp_point_select` | 46.68ms | 52.81ms | 1.131× | 1.33% | PASS |
| ac_reads | `oltp_range_select` | 13.27ms | 14.76ms | 1.112× | 1.44% | PASS |
| ac_reads | `oltp_sum_range` | 12.29ms | 14.72ms | 1.198× | 1.32% | PASS |
| ac_reads | `oltp_order_range` | 3.04ms | 3.38ms | 1.110× | 1.47% | PASS |
| ac_reads | `oltp_distinct_range` | 4.01ms | 4.46ms | 1.111× | 1.04% | PASS |
| ac_reads | `oltp_index_scan` | 6.32ms | 7.83ms | 1.240× | 1.66% | PASS |
| ac_reads | `select_random_points` | 13.40ms | 13.60ms | 1.015× | 2.83% | PASS |
| ac_reads | `select_random_ranges` | 5.48ms | 6.41ms | 1.169× | 1.73% | PASS |
| ac_reads | `covering_index_scan` | 6.68ms | 6.74ms | 1.009× | 2.33% | PASS |
| ac_reads | `groupby_scan` | 31.72ms | 35.20ms | 1.110× | 2.17% | PASS |
| ac_reads | `index_join` | 7.48ms | 9.62ms | 1.287× | 1.45% | PASS |
| ac_reads | `index_join_scan` | 3.83ms | 4.91ms | 1.283× | 1.81% | PASS |
| ac_reads | `types_table_scan` | 1.03s | 1.39s | 1.348× | 0.44% | PASS |
| ac_reads | `table_scan` | 1.15s | 1.46s | 1.269× | 0.80% | PASS |
| ac_reads | `oltp_read_only` | 143.64ms | 160.45ms | 1.117× | 1.09% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 19.63ms | 60.36ms | 3.076× | 5.36% | PASS |
| ac_writes | `oltp_insert_ac` | 22.14ms | 78.91ms | 3.564× | 7.21% | PASS |
| ac_writes | `oltp_update_index_ac` | 23.99ms | 92.39ms | 3.852× | 5.55% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 21.25ms | 72.42ms | 3.407× | 8.21% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 22.54ms | 85.13ms | 3.777× | 5.26% | PASS |
| ac_writes | `oltp_write_only_ac` | 22.35ms | 80.93ms | 3.621× | 4.16% | PASS |
| ac_writes | `types_delete_insert_ac` | 18.98ms | 68.66ms | 3.618× | 5.04% | PASS |
| ac_writes | `oltp_read_write_ac` | 27.49ms | 87.68ms | 3.189× | 4.43% | PASS |

</details>

<details>
<summary>textpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 20.80ms | 25.21ms | 1.212× | 2.40% | PASS |
| mem_reads | `oltp_range_select` | 10.05ms | 10.46ms | 1.040× | 5.74% | PASS |
| mem_reads | `oltp_sum_range` | 10.18ms | 10.20ms | 1.002× | 5.20% | PASS |
| mem_reads | `oltp_order_range` | 2.31ms | 2.39ms | 1.037× | 2.63% | PASS |
| mem_reads | `oltp_distinct_range` | 3.01ms | 3.12ms | 1.037× | 1.86% | PASS |
| mem_reads | `oltp_index_scan` | 3.30ms | 4.42ms | 1.339× | 2.57% | PASS |
| mem_reads | `select_random_points` | 14.33ms | 17.06ms | 1.190× | 3.23% | PASS |
| mem_reads | `select_random_ranges` | 2.96ms | 3.74ms | 1.264× | 4.47% | PASS |
| mem_reads | `covering_index_scan` | 3.24ms | 3.06ms | 0.945× | 1.93% | PASS |
| mem_reads | `groupby_scan` | 25.14ms | 26.29ms | 1.046× | 1.66% | PASS |
| mem_reads | `index_join` | 5.90ms | 7.20ms | 1.220× | 1.87% | PASS |
| mem_reads | `index_join_scan` | 4.00ms | 5.01ms | 1.251× | 5.03% | PASS |
| mem_reads | `types_table_scan` | 854.38ms | 940.64ms | 1.101× | 2.08% | PASS |
| mem_reads | `table_scan` | 992.44ms | 1.03s | 1.035× | 2.58% | PASS |
| mem_reads | `oltp_read_only` | 86.82ms | 95.61ms | 1.101× | 0.82% | PASS |
| mem_writes | `oltp_bulk_insert` | 145.67ms | 225.31ms | 1.547× | 1.15% | PASS |
| mem_writes | `oltp_insert` | 15.68ms | 27.27ms | 1.739× | 1.49% | PASS |
| mem_writes | `oltp_update_index` | 53.74ms | 99.92ms | 1.859× | 1.54% | PASS |
| mem_writes | `oltp_update_non_index` | 34.73ms | 63.88ms | 1.839× | 1.99% | PASS |
| mem_writes | `oltp_delete_insert` | 37.76ms | 76.44ms | 2.024× | 0.96% | PASS |
| mem_writes | `oltp_write_only` | 21.55ms | 45.44ms | 2.108× | 1.95% | PASS |
| mem_writes | `types_delete_insert` | 23.11ms | 40.51ms | 1.753× | 1.82% | PASS |
| mem_writes | `oltp_read_write` | 60.71ms | 99.26ms | 1.635× | 1.64% | PASS |
| file_reads | `oltp_point_select` | 45.02ms | 33.52ms | 0.745× | 1.80% | PASS |
| file_reads | `oltp_range_select` | 13.84ms | 11.76ms | 0.850× | 2.69% | PASS |
| file_reads | `oltp_sum_range` | 13.27ms | 11.35ms | 0.855× | 2.34% | PASS |
| file_reads | `oltp_order_range` | 2.63ms | 2.51ms | 0.955× | 2.56% | PASS |
| file_reads | `oltp_distinct_range` | 3.36ms | 3.25ms | 0.968× | 1.70% | PASS |
| file_reads | `oltp_index_scan` | 5.88ms | 5.31ms | 0.904× | 3.16% | PASS |
| file_reads | `select_random_points` | 17.18ms | 18.34ms | 1.068× | 2.53% | PASS |
| file_reads | `select_random_ranges` | 5.45ms | 4.54ms | 0.832× | 2.18% | PASS |
| file_reads | `covering_index_scan` | 5.72ms | 3.92ms | 0.686× | 2.38% | PASS |
| file_reads | `groupby_scan` | 25.25ms | 26.43ms | 1.046× | 1.79% | PASS |
| file_reads | `index_join` | 7.39ms | 8.14ms | 1.102× | 3.88% | PASS |
| file_reads | `index_join_scan` | 4.46ms | 5.24ms | 1.174× | 3.90% | PASS |
| file_reads | `types_table_scan` | 857.87ms | 952.01ms | 1.110× | 1.27% | PASS |
| file_reads | `table_scan` | 973.78ms | 1.04s | 1.070× | 2.39% | PASS |
| file_reads | `oltp_read_only` | 119.82ms | 106.31ms | 0.887× | 1.22% | PASS |
| file_writes | `oltp_bulk_insert` | 204.27ms | 299.56ms | 1.467× | 2.95% | PASS |
| file_writes | `oltp_insert` | 48.53ms | 51.40ms | 1.059× | 7.14% | PASS |
| file_writes | `oltp_update_index` | 191.21ms | 190.03ms | 0.994× | 2.88% | PASS |
| file_writes | `oltp_update_non_index` | 131.34ms | 128.95ms | 0.982× | 3.72% | PASS |
| file_writes | `oltp_delete_insert` | 151.82ms | 149.69ms | 0.986× | 1.24% | PASS |
| file_writes | `oltp_write_only` | 111.14ms | 99.54ms | 0.896× | 2.02% | PASS |
| file_writes | `types_delete_insert` | 85.02ms | 79.56ms | 0.936× | 8.43% | PASS |
| file_writes | `oltp_read_write` | 154.98ms | 154.69ms | 0.998× | 3.43% | PASS |
| ac_reads | `oltp_point_select` | 29.34ms | 34.00ms | 1.159× | 1.64% | PASS |
| ac_reads | `oltp_range_select` | 12.62ms | 11.81ms | 0.936× | 1.75% | PASS |
| ac_reads | `oltp_sum_range` | 12.68ms | 11.61ms | 0.916× | 1.61% | PASS |
| ac_reads | `oltp_order_range` | 2.58ms | 2.58ms | 1.000× | 2.05% | PASS |
| ac_reads | `oltp_distinct_range` | 3.27ms | 3.30ms | 1.011× | 2.10% | PASS |
| ac_reads | `oltp_index_scan` | 4.65ms | 5.51ms | 1.184× | 3.52% | PASS |
| ac_reads | `select_random_points` | 16.55ms | 18.78ms | 1.134× | 1.93% | PASS |
| ac_reads | `select_random_ranges` | 3.88ms | 4.54ms | 1.172× | 2.56% | PASS |
| ac_reads | `covering_index_scan` | 4.46ms | 4.19ms | 0.938× | 4.99% | PASS |
| ac_reads | `groupby_scan` | 25.27ms | 26.53ms | 1.050× | 1.08% | PASS |
| ac_reads | `index_join` | 6.80ms | 8.11ms | 1.193× | 6.00% | PASS |
| ac_reads | `index_join_scan` | 4.53ms | 5.18ms | 1.144× | 3.64% | PASS |
| ac_reads | `types_table_scan` | 855.36ms | 956.23ms | 1.118× | 1.52% | PASS |
| ac_reads | `table_scan` | 969.89ms | 1.04s | 1.071× | 1.50% | PASS |
| ac_reads | `oltp_read_only` | 99.20ms | 107.15ms | 1.080× | 1.16% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 31.65ms | 68.48ms | 2.164× | 5.47% | PASS |
| ac_writes | `oltp_insert_ac` | 34.90ms | 78.65ms | 2.254× | 8.77% | PASS |
| ac_writes | `oltp_update_index_ac` | 36.97ms | 89.32ms | 2.416× | 7.28% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 31.65ms | 74.28ms | 2.347× | 6.59% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 34.43ms | 82.10ms | 2.385× | 4.67% | PASS |
| ac_writes | `oltp_write_only_ac` | 34.78ms | 84.12ms | 2.418× | 8.42% | PASS |
| ac_writes | `types_delete_insert_ac` | 26.43ms | 75.90ms | 2.871× | 8.48% | PASS |
| ac_writes | `oltp_read_write_ac` | 37.40ms | 87.11ms | 2.329× | 6.17% | PASS |

</details>

<details>
<summary>blobpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 25.51ms | 28.68ms | 1.124× | 2.95% | PASS |
| mem_reads | `oltp_range_select` | 11.57ms | 11.24ms | 0.972× | 4.13% | PASS |
| mem_reads | `oltp_sum_range` | 10.45ms | 10.91ms | 1.044× | 4.03% | PASS |
| mem_reads | `oltp_order_range` | 2.54ms | 2.58ms | 1.019× | 2.10% | PASS |
| mem_reads | `oltp_distinct_range` | 3.33ms | 3.38ms | 1.014× | 1.17% | PASS |
| mem_reads | `oltp_index_scan` | 3.78ms | 5.00ms | 1.323× | 2.90% | PASS |
| mem_reads | `select_random_points` | 14.87ms | 16.37ms | 1.100× | 4.37% | PASS |
| mem_reads | `select_random_ranges` | 3.69ms | 4.37ms | 1.184× | 1.99% | PASS |
| mem_reads | `covering_index_scan` | 3.90ms | 3.94ms | 1.012× | 4.63% | PASS |
| mem_reads | `groupby_scan` | 27.89ms | 27.80ms | 0.997× | 1.21% | PASS |
| mem_reads | `index_join` | 5.92ms | 8.21ms | 1.386× | 4.92% | PASS |
| mem_reads | `index_join_scan` | 4.05ms | 4.90ms | 1.210× | 4.53% | PASS |
| mem_reads | `types_table_scan` | 1.02s | 1.05s | 1.025× | 2.66% | PASS |
| mem_reads | `table_scan` | 1.15s | 1.09s | 0.952× | 3.94% | PASS |
| mem_reads | `oltp_read_only` | 102.23ms | 104.64ms | 1.024× | 2.51% | PASS |
| mem_writes | `oltp_bulk_insert` | 179.60ms | 267.44ms | 1.489× | 0.91% | PASS |
| mem_writes | `oltp_insert` | 15.84ms | 32.20ms | 2.033× | 1.75% | PASS |
| mem_writes | `oltp_update_index` | 57.49ms | 114.65ms | 1.994× | 2.90% | PASS |
| mem_writes | `oltp_update_non_index` | 39.45ms | 69.39ms | 1.759× | 1.79% | PASS |
| mem_writes | `oltp_delete_insert` | 40.79ms | 86.60ms | 2.123× | 2.33% | PASS |
| mem_writes | `oltp_write_only` | 24.17ms | 53.87ms | 2.229× | 1.60% | PASS |
| mem_writes | `types_delete_insert` | 27.45ms | 46.61ms | 1.698× | 2.15% | PASS |
| mem_writes | `oltp_read_write` | 73.18ms | 113.09ms | 1.545× | 4.31% | PASS |
| file_reads | `oltp_point_select` | 93.17ms | 51.07ms | 0.548× | 1.43% | PASS |
| file_reads | `oltp_range_select` | 18.90ms | 13.23ms | 0.700× | 2.00% | PASS |
| file_reads | `oltp_sum_range` | 17.78ms | 13.13ms | 0.739× | 2.66% | PASS |
| file_reads | `oltp_order_range` | 3.37ms | 2.86ms | 0.848× | 1.22% | PASS |
| file_reads | `oltp_distinct_range` | 4.22ms | 3.65ms | 0.865× | 1.49% | PASS |
| file_reads | `oltp_index_scan` | 11.57ms | 7.84ms | 0.678× | 2.79% | PASS |
| file_reads | `select_random_points` | 25.52ms | 21.39ms | 0.838× | 5.56% | PASS |
| file_reads | `select_random_ranges` | 10.95ms | 6.83ms | 0.624× | 2.02% | PASS |
| file_reads | `covering_index_scan` | 12.44ms | 6.35ms | 0.511× | 3.11% | PASS |
| file_reads | `groupby_scan` | 29.06ms | 28.36ms | 0.976× | 1.09% | PASS |
| file_reads | `index_join` | 11.29ms | 10.33ms | 0.914× | 5.79% | PASS |
| file_reads | `index_join_scan` | 4.88ms | 5.36ms | 1.098× | 5.12% | PASS |
| file_reads | `types_table_scan` | 1.05s | 1.05s | 1.002× | 1.24% | PASS |
| file_reads | `table_scan` | 1.28s | 1.12s | 0.870× | 1.70% | PASS |
| file_reads | `oltp_read_only` | 203.12ms | 138.31ms | 0.681× | 1.65% | PASS |
| file_writes | `oltp_bulk_insert` | 261.88ms | 364.68ms | 1.393× | 9.15% | PASS |
| file_writes | `oltp_insert` | 102.42ms | 71.92ms | 0.702× | 46.99% | PASS |
| file_writes | `oltp_update_index` | 198.77ms | 227.91ms | 1.147× | 9.23% | PASS |
| file_writes | `oltp_update_non_index` | 200.57ms | 170.97ms | 0.852× | 23.95% | PASS |
| file_writes | `oltp_delete_insert` | 216.47ms | 189.68ms | 0.876× | 32.61% | PASS |
| file_writes | `oltp_write_only` | 148.27ms | 131.63ms | 0.888× | 27.85% | PASS |
| file_writes | `types_delete_insert` | 112.60ms | 101.99ms | 0.906× | 29.93% | PASS |
| file_writes | `oltp_read_write` | 176.57ms | 186.42ms | 1.056× | 8.61% | PASS |
| ac_reads | `oltp_point_select` | 47.00ms | 52.08ms | 1.108× | 1.42% | PASS |
| ac_reads | `oltp_range_select` | 15.44ms | 13.77ms | 0.892× | 2.62% | PASS |
| ac_reads | `oltp_sum_range` | 13.54ms | 13.57ms | 1.002× | 2.21% | PASS |
| ac_reads | `oltp_order_range` | 2.95ms | 2.87ms | 0.974× | 1.43% | PASS |
| ac_reads | `oltp_distinct_range` | 3.71ms | 3.66ms | 0.986× | 1.42% | PASS |
| ac_reads | `oltp_index_scan` | 6.57ms | 7.59ms | 1.155× | 2.13% | PASS |
| ac_reads | `select_random_points` | 17.43ms | 19.40ms | 1.113× | 3.36% | PASS |
| ac_reads | `select_random_ranges` | 5.88ms | 6.59ms | 1.121× | 1.39% | PASS |
| ac_reads | `covering_index_scan` | 6.79ms | 6.17ms | 0.909× | 0.85% | PASS |
| ac_reads | `groupby_scan` | 27.65ms | 27.86ms | 1.008× | 1.15% | PASS |
| ac_reads | `index_join` | 7.56ms | 9.21ms | 1.218× | 1.58% | PASS |
| ac_reads | `index_join_scan` | 4.14ms | 5.15ms | 1.243× | 2.06% | PASS |
| ac_reads | `types_table_scan` | 1.04s | 1.05s | 1.010× | 1.46% | PASS |
| ac_reads | `table_scan` | 1.29s | 1.13s | 0.870× | 0.93% | PASS |
| ac_reads | `oltp_read_only` | 136.88ms | 141.49ms | 1.034× | 1.81% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 28.27ms | 89.74ms | 3.174× | 58.59% | PASS |
| ac_writes | `oltp_insert_ac` | 28.83ms | 126.86ms | 4.400× | 44.70% | PASS |
| ac_writes | `oltp_update_index_ac` | 33.40ms | 117.01ms | 3.504× | 44.92% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 20.44ms | 114.16ms | 5.586× | 67.12% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 35.61ms | 125.46ms | 3.524× | 48.49% | PASS |
| ac_writes | `oltp_write_only_ac` | 34.31ms | 147.91ms | 4.311× | 55.05% | PASS |
| ac_writes | `types_delete_insert_ac` | 22.64ms | 124.41ms | 5.494× | 47.90% | PASS |
| ac_writes | `oltp_read_write_ac` | 53.39ms | 173.58ms | 3.251× | 63.71% | PASS |

</details>

<details>
<summary>compositepk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 23.27ms | 27.30ms | 1.173× | 1.28% | PASS |
| mem_reads | `oltp_range_select` | 13.75ms | 15.98ms | 1.162× | 2.10% | PASS |
| mem_reads | `oltp_sum_range` | 12.81ms | 15.14ms | 1.182× | 1.84% | PASS |
| mem_reads | `oltp_order_range` | 2.62ms | 3.04ms | 1.157× | 1.38% | PASS |
| mem_reads | `oltp_distinct_range` | 3.39ms | 3.88ms | 1.145× | 1.05% | PASS |
| mem_reads | `oltp_index_scan` | 3.21ms | 4.15ms | 1.295× | 2.09% | PASS |
| mem_reads | `select_random_points` | 20.12ms | 23.61ms | 1.174× | 1.70% | PASS |
| mem_reads | `select_random_ranges` | 5.14ms | 6.12ms | 1.190× | 1.94% | PASS |
| mem_reads | `covering_index_scan` | 2.87ms | 2.96ms | 1.034× | 1.20% | PASS |
| mem_reads | `groupby_scan` | 28.87ms | 31.76ms | 1.100× | 0.75% | PASS |
| mem_reads | `index_join` | 5.95ms | 7.78ms | 1.308× | 1.28% | PASS |
| mem_reads | `index_join_scan` | 2.77ms | 3.80ms | 1.369× | 1.81% | PASS |
| mem_reads | `types_table_scan` | 871.30ms | 1.00s | 1.148× | 0.33% | PASS |
| mem_reads | `table_scan` | 1.00s | 1.08s | 1.082× | 0.37% | PASS |
| mem_reads | `oltp_read_only` | 107.59ms | 123.44ms | 1.147× | 0.91% | PASS |
| mem_writes | `oltp_bulk_insert` | 164.52ms | 233.74ms | 1.421× | 0.64% | PASS |
| mem_writes | `oltp_insert` | 13.49ms | 24.80ms | 1.839× | 0.71% | PASS |
| mem_writes | `oltp_update_index` | 47.60ms | 85.23ms | 1.790× | 1.67% | PASS |
| mem_writes | `oltp_update_non_index` | 34.04ms | 59.86ms | 1.759× | 1.93% | PASS |
| mem_writes | `oltp_delete_insert` | 34.65ms | 69.26ms | 1.999× | 1.38% | PASS |
| mem_writes | `oltp_write_only` | 18.64ms | 41.86ms | 2.246× | 1.85% | PASS |
| mem_writes | `types_delete_insert` | 22.46ms | 38.58ms | 1.718× | 1.01% | PASS |
| mem_writes | `oltp_read_write` | 68.72ms | 107.45ms | 1.564× | 1.12% | PASS |
| file_reads | `oltp_point_select` | 47.75ms | 34.96ms | 0.732× | 1.15% | PASS |
| file_reads | `oltp_range_select` | 16.24ms | 16.82ms | 1.036× | 2.07% | PASS |
| file_reads | `oltp_sum_range` | 15.68ms | 16.06ms | 1.024× | 1.42% | PASS |
| file_reads | `oltp_order_range` | 3.11ms | 3.19ms | 1.027× | 2.24% | PASS |
| file_reads | `oltp_distinct_range` | 3.83ms | 3.99ms | 1.043× | 1.15% | PASS |
| file_reads | `oltp_index_scan` | 5.93ms | 5.12ms | 0.862× | 2.03% | PASS |
| file_reads | `select_random_points` | 23.14ms | 25.14ms | 1.086× | 1.41% | PASS |
| file_reads | `select_random_ranges` | 7.98ms | 7.18ms | 0.900× | 1.97% | PASS |
| file_reads | `covering_index_scan` | 5.55ms | 4.04ms | 0.728× | 1.73% | PASS |
| file_reads | `groupby_scan` | 29.98ms | 31.97ms | 1.067× | 1.11% | PASS |
| file_reads | `index_join` | 7.70ms | 8.72ms | 1.132× | 1.76% | PASS |
| file_reads | `index_join_scan` | 3.28ms | 4.50ms | 1.372× | 2.81% | PASS |
| file_reads | `types_table_scan` | 875.92ms | 1.00s | 1.147× | 0.42% | PASS |
| file_reads | `table_scan` | 1.00s | 1.09s | 1.086× | 0.42% | PASS |
| file_reads | `oltp_read_only` | 142.89ms | 134.28ms | 0.940× | 0.73% | PASS |
| file_writes | `oltp_bulk_insert` | 209.87ms | 288.74ms | 1.376× | 1.91% | PASS |
| file_writes | `oltp_insert` | 19.62ms | 38.93ms | 1.984× | 1.78% | PASS |
| file_writes | `oltp_update_index` | 140.65ms | 149.91ms | 1.066× | 0.70% | PASS |
| file_writes | `oltp_update_non_index` | 111.28ms | 109.48ms | 0.984× | 7.37% | PASS |
| file_writes | `oltp_delete_insert` | 120.21ms | 119.75ms | 0.996× | 1.23% | PASS |
| file_writes | `oltp_write_only` | 80.55ms | 89.07ms | 1.106× | 0.78% | PASS |
| file_writes | `types_delete_insert` | 70.03ms | 69.63ms | 0.994× | 1.51% | PASS |
| file_writes | `oltp_read_write` | 130.47ms | 158.13ms | 1.212× | 4.79% | PASS |
| ac_reads | `oltp_point_select` | 31.38ms | 35.23ms | 1.123× | 0.87% | PASS |
| ac_reads | `oltp_range_select` | 15.18ms | 16.93ms | 1.115× | 1.85% | PASS |
| ac_reads | `oltp_sum_range` | 14.16ms | 16.15ms | 1.140× | 1.73% | PASS |
| ac_reads | `oltp_order_range` | 2.91ms | 3.18ms | 1.094× | 1.55% | PASS |
| ac_reads | `oltp_distinct_range` | 3.64ms | 4.00ms | 1.099× | 1.26% | PASS |
| ac_reads | `oltp_index_scan` | 4.24ms | 5.09ms | 1.201× | 2.09% | PASS |
| ac_reads | `select_random_points` | 21.21ms | 24.77ms | 1.167× | 1.35% | PASS |
| ac_reads | `select_random_ranges` | 6.09ms | 6.99ms | 1.147× | 1.82% | PASS |
| ac_reads | `covering_index_scan` | 3.77ms | 3.79ms | 1.006× | 1.51% | PASS |
| ac_reads | `groupby_scan` | 29.49ms | 31.81ms | 1.079× | 1.43% | PASS |
| ac_reads | `index_join` | 6.75ms | 8.48ms | 1.256× | 1.05% | PASS |
| ac_reads | `index_join_scan` | 3.02ms | 4.16ms | 1.374× | 3.31% | PASS |
| ac_reads | `types_table_scan` | 873.35ms | 1.00s | 1.147× | 0.28% | PASS |
| ac_reads | `table_scan` | 998.64ms | 1.09s | 1.088× | 0.33% | PASS |
| ac_reads | `oltp_read_only` | 118.99ms | 133.93ms | 1.126× | 0.54% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 23.99ms | 63.26ms | 2.637× | 3.57% | PASS |
| ac_writes | `oltp_insert_ac` | 26.73ms | 78.34ms | 2.931× | 5.05% | PASS |
| ac_writes | `oltp_update_index_ac` | 29.39ms | 88.13ms | 2.999× | 5.48% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 23.98ms | 72.27ms | 3.014× | 3.61% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 25.61ms | 79.81ms | 3.117× | 3.20% | PASS |
| ac_writes | `oltp_write_only_ac` | 25.22ms | 79.71ms | 3.160× | 5.39% | PASS |
| ac_writes | `types_delete_insert_ac` | 28.51ms | 72.02ms | 2.527× | 10.17% | PASS |
| ac_writes | `oltp_read_write_ac` | 29.18ms | 87.39ms | 2.995× | 4.06% | PASS |

</details>

## Version-control latency

Wall time: 1m 47s. Samples per benchmark: 101.

| Benchmark | Median | Ceiling | Ceiling used | MAD | Result |
|---|---:|---:|---:|---:|---|
| `status_clean_many_tables` | 59.75ms | 200.00ms | 29.9% | 0.69% | PASS |
| `status_dirty_many_tables` | 62.21ms | 200.00ms | 31.1% | 0.65% | PASS |
| `diff_regular_working_one_table` | 55.75ms | 150.00ms | 37.2% | 0.65% | PASS |
| `diff_regular_working_many_tables` | 66.39ms | 200.00ms | 33.2% | 0.75% | PASS |
| `diff_stat_working_many_tables` | 66.25ms | 200.00ms | 33.1% | 0.75% | PASS |
| `diff_schema_working_many_tables` | 66.79ms | 200.00ms | 33.4% | 0.62% | PASS |
| `branch_list_many_branches` | 15.90ms | 100.00ms | 15.9% | 1.48% | PASS |
| `branch_create_delete` | 25.06ms | 100.00ms | 25.1% | 1.55% | PASS |
| `checkout_branch_clean` | 86.72ms | 200.00ms | 43.4% | 0.65% | PASS |
| `merge_data_no_conflicts` | 31.22ms | 150.00ms | 20.8% | 1.46% | PASS |
| `merge_schema_no_conflicts` | 16.32ms | 100.00ms | 16.3% | 1.05% | PASS |
| `merge_data_conflicts` | 72.41ms | 250.00ms | 29.0% | 0.64% | PASS |
| `merge_data_conflicts_with_resolve` | 71.67ms | 250.00ms | 28.7% | 0.75% | PASS |

Version-control ceiling result: **PASS**.

## Reproducing

The workload definitions live in `test/sysbench_compare*.sh` and `test/vc_perf_ceiling.sh`. The nightly workflow retains the complete raw samples and generated reports as Actions artifacts for 30 days.
