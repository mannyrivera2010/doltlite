# DoltLite Performance Report

> Nightly result: **FAIL**
>
> Generated: 2026-12-03 13:26 UTC
>
> Commit: [`c741ef549a0c986248e405c3eee0625ff3b55613`](https://github.com/dolthub/doltlite/commit/c741ef549a0c986248e405c3eee0625ff3b55613)
>
> Runner: ubuntu26 20261129.15.1
>
> [GitHub Actions run](https://github.com/mannyrivera2010/doltlite/actions/runs/47100668130)

This report compares optimized DoltLite against stock SQLite on the same GitHub-hosted runner. Baseline and candidate execution order alternates on each repetition. Reported timings are medians; MAD is the median absolute deviation and describes run-to-run noise.

## SQL workload summary

| Key shape | Workloads | Samples/workload | Wall time | SQLite median total | DoltLite median total | Ratio | Median paired-ratio MAD | Result |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| int | 69 | 55 | 1h 3m 47s | 7.77s | 9.42s | 1.213× | 1.95% | **PASS** |
| textpk | 69 | 55 | 1h 27m 15s | 9.18s | 9.97s | 1.087× | 1.68% | **PASS** |
| blobpk | 69 | 55 | 1h 10m 31s | 7.56s | 8.20s | 1.084× | 2.99% | **FAIL** |
| compositepk | 69 | 55 | 1h 19m 25s | 8.57s | 9.65s | 1.125× | 1.54% | **PASS** |

The absolute ceiling is 2.5× per ordinary workload and 2.0× for a section average. Durable autocommit writes use 10.0× and 5.0× ceilings respectively.

<details>
<summary>int workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 19.87ms | 21.45ms | 1.080× | 1.46% | PASS |
| mem_reads | `oltp_range_select` | 8.64ms | 10.22ms | 1.182× | 3.25% | PASS |
| mem_reads | `oltp_sum_range` | 8.26ms | 9.85ms | 1.193× | 3.31% | PASS |
| mem_reads | `oltp_order_range` | 2.38ms | 2.63ms | 1.103× | 3.47% | PASS |
| mem_reads | `oltp_distinct_range` | 3.19ms | 3.57ms | 1.118× | 2.30% | PASS |
| mem_reads | `oltp_index_scan` | 3.41ms | 4.09ms | 1.199× | 2.20% | PASS |
| mem_reads | `select_random_points` | 10.41ms | 10.03ms | 0.963× | 1.82% | PASS |
| mem_reads | `select_random_ranges` | 2.82ms | 3.13ms | 1.110× | 2.71% | PASS |
| mem_reads | `covering_index_scan` | 3.15ms | 3.23ms | 1.024× | 4.19% | PASS |
| mem_reads | `groupby_scan` | 28.12ms | 30.16ms | 1.072× | 1.37% | PASS |
| mem_reads | `index_join` | 4.94ms | 6.41ms | 1.298× | 2.79% | PASS |
| mem_reads | `index_join_scan` | 2.62ms | 3.79ms | 1.442× | 3.55% | PASS |
| mem_reads | `types_table_scan` | 900.02ms | 1.08s | 1.199× | 0.71% | PASS |
| mem_reads | `table_scan` | 1.01s | 1.14s | 1.128× | 0.77% | PASS |
| mem_reads | `oltp_read_only` | 84.24ms | 97.66ms | 1.159× | 1.55% | PASS |
| mem_writes | `oltp_bulk_insert` | 131.13ms | 184.41ms | 1.406× | 1.13% | PASS |
| mem_writes | `oltp_insert` | 12.07ms | 21.78ms | 1.804× | 1.19% | PASS |
| mem_writes | `oltp_update_index` | 42.65ms | 87.21ms | 2.045× | 1.54% | PASS |
| mem_writes | `oltp_update_non_index` | 27.80ms | 48.61ms | 1.748× | 1.57% | PASS |
| mem_writes | `oltp_delete_insert` | 37.17ms | 63.40ms | 1.706× | 1.71% | PASS |
| mem_writes | `oltp_write_only` | 17.85ms | 36.40ms | 2.039× | 1.24% | PASS |
| mem_writes | `types_delete_insert` | 20.64ms | 33.37ms | 1.617× | 1.34% | PASS |
| mem_writes | `oltp_read_write` | 52.92ms | 86.23ms | 1.629× | 1.64% | PASS |
| file_reads | `oltp_point_select` | 47.31ms | 30.45ms | 0.644× | 1.53% | PASS |
| file_reads | `oltp_range_select` | 12.18ms | 11.82ms | 0.970× | 1.57% | PASS |
| file_reads | `oltp_sum_range` | 11.77ms | 11.26ms | 0.957× | 2.78% | PASS |
| file_reads | `oltp_order_range` | 2.73ms | 2.78ms | 1.018× | 3.35% | PASS |
| file_reads | `oltp_distinct_range` | 3.51ms | 3.70ms | 1.053× | 3.68% | PASS |
| file_reads | `oltp_index_scan` | 6.39ms | 5.29ms | 0.829× | 1.61% | PASS |
| file_reads | `select_random_points` | 13.71ms | 11.42ms | 0.833× | 1.48% | PASS |
| file_reads | `select_random_ranges` | 5.68ms | 4.13ms | 0.727× | 2.32% | PASS |
| file_reads | `covering_index_scan` | 6.08ms | 4.37ms | 0.719× | 2.98% | PASS |
| file_reads | `groupby_scan` | 28.88ms | 30.88ms | 1.069× | 1.70% | PASS |
| file_reads | `index_join` | 6.84ms | 7.85ms | 1.147× | 2.00% | PASS |
| file_reads | `index_join_scan` | 3.21ms | 4.21ms | 1.312× | 1.74% | PASS |
| file_reads | `types_table_scan` | 912.61ms | 1.09s | 1.192× | 0.73% | PASS |
| file_reads | `table_scan` | 1.01s | 1.15s | 1.135× | 0.82% | PASS |
| file_reads | `oltp_read_only` | 119.78ms | 108.21ms | 0.903× | 1.38% | PASS |
| file_writes | `oltp_bulk_insert` | 172.56ms | 232.94ms | 1.350× | 1.12% | PASS |
| file_writes | `oltp_insert` | 24.12ms | 36.51ms | 1.514× | 1.94% | PASS |
| file_writes | `oltp_update_index` | 136.03ms | 151.95ms | 1.117× | 1.72% | PASS |
| file_writes | `oltp_update_non_index` | 108.90ms | 102.99ms | 0.946× | 1.95% | PASS |
| file_writes | `oltp_delete_insert` | 116.24ms | 121.35ms | 1.044× | 1.28% | PASS |
| file_writes | `oltp_write_only` | 85.45ms | 80.81ms | 0.946× | 1.31% | PASS |
| file_writes | `types_delete_insert` | 74.56ms | 63.96ms | 0.858× | 3.02% | PASS |
| file_writes | `oltp_read_write` | 121.39ms | 130.02ms | 1.071× | 1.73% | PASS |
| ac_reads | `oltp_point_select` | 28.99ms | 29.97ms | 1.034× | 2.06% | PASS |
| ac_reads | `oltp_range_select` | 10.36ms | 11.47ms | 1.108× | 2.10% | PASS |
| ac_reads | `oltp_sum_range` | 10.01ms | 11.35ms | 1.134× | 1.38% | PASS |
| ac_reads | `oltp_order_range` | 2.54ms | 2.73ms | 1.075× | 3.71% | PASS |
| ac_reads | `oltp_distinct_range` | 3.25ms | 3.64ms | 1.120× | 4.74% | PASS |
| ac_reads | `oltp_index_scan` | 4.57ms | 5.18ms | 1.132× | 3.24% | PASS |
| ac_reads | `select_random_points` | 11.70ms | 11.07ms | 0.946× | 1.74% | PASS |
| ac_reads | `select_random_ranges` | 3.89ms | 4.00ms | 1.029× | 2.50% | PASS |
| ac_reads | `covering_index_scan` | 4.26ms | 4.31ms | 1.011× | 3.55% | PASS |
| ac_reads | `groupby_scan` | 28.60ms | 30.55ms | 1.068× | 2.06% | PASS |
| ac_reads | `index_join` | 5.83ms | 7.51ms | 1.290× | 3.66% | PASS |
| ac_reads | `index_join_scan` | 3.00ms | 4.12ms | 1.373× | 3.33% | PASS |
| ac_reads | `types_table_scan` | 880.39ms | 1.05s | 1.198× | 1.03% | PASS |
| ac_reads | `table_scan` | 994.42ms | 1.13s | 1.136× | 0.76% | PASS |
| ac_reads | `oltp_read_only` | 94.53ms | 107.41ms | 1.136× | 0.94% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 24.99ms | 63.67ms | 2.548× | 4.80% | PASS |
| ac_writes | `oltp_insert_ac` | 26.67ms | 77.42ms | 2.903× | 5.19% | PASS |
| ac_writes | `oltp_update_index_ac` | 28.30ms | 88.10ms | 3.113× | 3.68% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 25.41ms | 74.32ms | 2.925× | 4.93% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 26.42ms | 80.51ms | 3.048× | 4.15% | PASS |
| ac_writes | `oltp_write_only_ac` | 26.25ms | 79.61ms | 3.033× | 3.52% | PASS |
| ac_writes | `types_delete_insert_ac` | 25.62ms | 74.17ms | 2.895× | 5.39% | PASS |
| ac_writes | `oltp_read_write_ac` | 29.65ms | 85.73ms | 2.892× | 4.37% | PASS |

</details>

<details>
<summary>textpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 23.94ms | 27.10ms | 1.132× | 1.76% | PASS |
| mem_reads | `oltp_range_select` | 12.22ms | 10.89ms | 0.891× | 3.28% | PASS |
| mem_reads | `oltp_sum_range` | 10.63ms | 10.63ms | 1.000× | 3.28% | PASS |
| mem_reads | `oltp_order_range` | 2.60ms | 2.53ms | 0.976× | 1.25% | PASS |
| mem_reads | `oltp_distinct_range` | 3.36ms | 3.31ms | 0.986× | 0.69% | PASS |
| mem_reads | `oltp_index_scan` | 3.64ms | 4.67ms | 1.284× | 1.99% | PASS |
| mem_reads | `select_random_points` | 14.66ms | 15.97ms | 1.089× | 2.43% | PASS |
| mem_reads | `select_random_ranges` | 3.41ms | 4.17ms | 1.225× | 0.97% | PASS |
| mem_reads | `covering_index_scan` | 3.76ms | 3.62ms | 0.963× | 2.73% | PASS |
| mem_reads | `groupby_scan` | 27.79ms | 27.48ms | 0.989× | 1.24% | PASS |
| mem_reads | `index_join` | 5.62ms | 7.22ms | 1.285× | 2.69% | PASS |
| mem_reads | `index_join_scan` | 4.10ms | 4.67ms | 1.138× | 1.85% | PASS |
| mem_reads | `types_table_scan` | 913.34ms | 997.80ms | 1.092× | 1.86% | PASS |
| mem_reads | `table_scan` | 1.19s | 1.10s | 0.919× | 2.06% | PASS |
| mem_reads | `oltp_read_only` | 99.27ms | 102.18ms | 1.029× | 2.02% | PASS |
| mem_writes | `oltp_bulk_insert` | 177.35ms | 268.28ms | 1.513× | 0.58% | PASS |
| mem_writes | `oltp_insert` | 17.44ms | 31.68ms | 1.816× | 0.84% | PASS |
| mem_writes | `oltp_update_index` | 60.28ms | 112.88ms | 1.873× | 2.15% | PASS |
| mem_writes | `oltp_update_non_index` | 41.73ms | 72.82ms | 1.745× | 1.68% | PASS |
| mem_writes | `oltp_delete_insert` | 43.13ms | 87.28ms | 2.024× | 1.75% | PASS |
| mem_writes | `oltp_write_only` | 25.14ms | 53.23ms | 2.118× | 1.92% | PASS |
| mem_writes | `types_delete_insert` | 27.11ms | 46.03ms | 1.697× | 0.94% | PASS |
| mem_writes | `oltp_read_write` | 71.23ms | 109.84ms | 1.542× | 2.43% | PASS |
| file_reads | `oltp_point_select` | 92.38ms | 50.45ms | 0.546× | 0.60% | PASS |
| file_reads | `oltp_range_select` | 19.84ms | 13.41ms | 0.676× | 1.46% | PASS |
| file_reads | `oltp_sum_range` | 17.98ms | 13.16ms | 0.732× | 1.08% | PASS |
| file_reads | `oltp_order_range` | 3.52ms | 2.84ms | 0.807× | 1.36% | PASS |
| file_reads | `oltp_distinct_range` | 4.30ms | 3.61ms | 0.838× | 0.86% | PASS |
| file_reads | `oltp_index_scan` | 11.04ms | 7.34ms | 0.665× | 0.67% | PASS |
| file_reads | `select_random_points` | 22.13ms | 18.57ms | 0.839× | 1.01% | PASS |
| file_reads | `select_random_ranges` | 10.41ms | 6.56ms | 0.631× | 0.53% | PASS |
| file_reads | `covering_index_scan` | 12.14ms | 6.26ms | 0.515× | 0.95% | PASS |
| file_reads | `groupby_scan` | 28.75ms | 27.95ms | 0.972× | 1.05% | PASS |
| file_reads | `index_join` | 10.26ms | 9.18ms | 0.895× | 0.83% | PASS |
| file_reads | `index_join_scan` | 4.88ms | 5.04ms | 1.033× | 0.86% | PASS |
| file_reads | `types_table_scan` | 915.39ms | 1.00s | 1.097× | 1.50% | PASS |
| file_reads | `table_scan` | 1.22s | 1.10s | 0.902× | 2.53% | PASS |
| file_reads | `oltp_read_only` | 200.87ms | 136.04ms | 0.677× | 1.02% | PASS |
| file_writes | `oltp_bulk_insert` | 239.91ms | 357.72ms | 1.491× | 3.03% | PASS |
| file_writes | `oltp_insert` | 63.45ms | 62.09ms | 0.979× | 7.06% | PASS |
| file_writes | `oltp_update_index` | 208.64ms | 212.92ms | 1.020× | 5.47% | PASS |
| file_writes | `oltp_update_non_index` | 159.59ms | 145.40ms | 0.911× | 5.94% | PASS |
| file_writes | `oltp_delete_insert` | 171.41ms | 170.53ms | 0.995× | 9.66% | PASS |
| file_writes | `oltp_write_only` | 127.84ms | 122.70ms | 0.960× | 7.67% | PASS |
| file_writes | `types_delete_insert` | 104.13ms | 89.73ms | 0.862× | 9.19% | PASS |
| file_writes | `oltp_read_write` | 187.18ms | 177.75ms | 0.950× | 8.55% | PASS |
| ac_reads | `oltp_point_select` | 45.00ms | 50.56ms | 1.124× | 0.87% | PASS |
| ac_reads | `oltp_range_select` | 15.30ms | 13.41ms | 0.876× | 1.40% | PASS |
| ac_reads | `oltp_sum_range` | 13.32ms | 13.29ms | 0.998× | 0.99% | PASS |
| ac_reads | `oltp_order_range` | 3.06ms | 2.84ms | 0.928× | 1.13% | PASS |
| ac_reads | `oltp_distinct_range` | 3.80ms | 3.60ms | 0.947× | 0.69% | PASS |
| ac_reads | `oltp_index_scan` | 6.43ms | 7.37ms | 1.146× | 0.80% | PASS |
| ac_reads | `select_random_points` | 17.61ms | 18.77ms | 1.066× | 1.14% | PASS |
| ac_reads | `select_random_ranges` | 5.80ms | 6.59ms | 1.137× | 0.69% | PASS |
| ac_reads | `covering_index_scan` | 7.39ms | 6.25ms | 0.845× | 0.84% | PASS |
| ac_reads | `groupby_scan` | 28.02ms | 27.86ms | 0.994× | 0.68% | PASS |
| ac_reads | `index_join` | 7.96ms | 9.16ms | 1.151× | 0.81% | PASS |
| ac_reads | `index_join_scan` | 4.54ms | 5.07ms | 1.117× | 0.96% | PASS |
| ac_reads | `types_table_scan` | 922.51ms | 1.00s | 1.089× | 1.49% | PASS |
| ac_reads | `table_scan` | 1.15s | 1.08s | 0.945× | 2.24% | PASS |
| ac_reads | `oltp_read_only` | 128.98ms | 135.35ms | 1.049× | 1.87% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 19.35ms | 69.68ms | 3.602× | 21.94% | PASS |
| ac_writes | `oltp_insert_ac` | 26.27ms | 88.28ms | 3.361× | 26.30% | PASS |
| ac_writes | `oltp_update_index_ac` | 26.15ms | 115.15ms | 4.403× | 34.71% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 23.18ms | 90.45ms | 3.901× | 27.37% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 23.24ms | 101.11ms | 4.351× | 43.22% | PASS |
| ac_writes | `oltp_write_only_ac` | 25.51ms | 88.85ms | 3.484× | 28.11% | PASS |
| ac_writes | `types_delete_insert_ac` | 23.30ms | 84.70ms | 3.636× | 45.59% | PASS |
| ac_writes | `oltp_read_write_ac` | 34.37ms | 103.10ms | 3.000× | 32.21% | PASS |

</details>

<details>
<summary>blobpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 18.66ms | 21.78ms | 1.167× | 3.06% | PASS |
| mem_reads | `oltp_range_select` | 8.32ms | 8.38ms | 1.006× | 2.80% | PASS |
| mem_reads | `oltp_sum_range` | 8.97ms | 8.81ms | 0.982× | 3.49% | PASS |
| mem_reads | `oltp_order_range` | 2.00ms | 2.02ms | 1.009× | 2.62% | PASS |
| mem_reads | `oltp_distinct_range` | 2.51ms | 2.45ms | 0.978× | 1.69% | PASS |
| mem_reads | `oltp_index_scan` | 2.89ms | 4.11ms | 1.423× | 3.34% | PASS |
| mem_reads | `select_random_points` | 12.94ms | 13.98ms | 1.080× | 4.51% | PASS |
| mem_reads | `select_random_ranges` | 3.10ms | 3.64ms | 1.175× | 2.28% | PASS |
| mem_reads | `covering_index_scan` | 2.48ms | 3.18ms | 1.279× | 4.02% | PASS |
| mem_reads | `groupby_scan` | 22.45ms | 21.89ms | 0.975× | 1.20% | PASS |
| mem_reads | `index_join` | 4.69ms | 7.70ms | 1.642× | 4.10% | PASS |
| mem_reads | `index_join_scan` | 3.67ms | 5.14ms | 1.400× | 4.90% | PASS |
| mem_reads | `types_table_scan` | 750.13ms | 787.27ms | 1.050× | 2.74% | PASS |
| mem_reads | `table_scan` | 913.55ms | 895.20ms | 0.980× | 4.01% | PASS |
| mem_reads | `oltp_read_only` | 84.17ms | 82.66ms | 0.982× | 4.07% | PASS |
| mem_writes | `oltp_bulk_insert` | 141.12ms | 215.43ms | 1.527× | 1.58% | PASS |
| mem_writes | `oltp_insert` | 12.30ms | 27.62ms | 2.245× | 2.22% | PASS |
| mem_writes | `oltp_update_index` | 43.38ms | 92.35ms | 2.129× | 2.07% | PASS |
| mem_writes | `oltp_update_non_index` | 32.28ms | 59.99ms | 1.858× | 1.59% | PASS |
| mem_writes | `oltp_delete_insert` | 31.70ms | 73.72ms | 2.325× | 2.41% | PASS |
| mem_writes | `oltp_write_only` | 19.72ms | 49.22ms | 2.497× | 2.45% | PASS |
| mem_writes | `types_delete_insert` | 21.90ms | 40.67ms | 1.857× | 2.02% | PASS |
| mem_writes | `oltp_read_write` | 53.09ms | 89.13ms | 1.679× | 4.00% | PASS |
| file_reads | `oltp_point_select` | 72.09ms | 39.80ms | 0.552× | 1.83% | PASS |
| file_reads | `oltp_range_select` | 14.40ms | 10.52ms | 0.730× | 2.18% | PASS |
| file_reads | `oltp_sum_range` | 14.55ms | 10.54ms | 0.724× | 2.34% | PASS |
| file_reads | `oltp_order_range` | 2.72ms | 2.30ms | 0.846× | 2.01% | PASS |
| file_reads | `oltp_distinct_range` | 3.30ms | 2.80ms | 0.848× | 1.74% | PASS |
| file_reads | `oltp_index_scan` | 9.03ms | 6.31ms | 0.699× | 1.20% | PASS |
| file_reads | `select_random_points` | 18.33ms | 15.34ms | 0.837× | 2.94% | PASS |
| file_reads | `select_random_ranges` | 8.53ms | 5.44ms | 0.637× | 2.53% | PASS |
| file_reads | `covering_index_scan` | 9.15ms | 5.16ms | 0.563× | 1.61% | PASS |
| file_reads | `groupby_scan` | 21.45ms | 20.95ms | 0.977× | 2.55% | PASS |
| file_reads | `index_join` | 8.26ms | 8.06ms | 0.975× | 2.76% | PASS |
| file_reads | `index_join_scan` | 4.12ms | 4.88ms | 1.185× | 5.36% | PASS |
| file_reads | `types_table_scan` | 857.67ms | 849.00ms | 0.990× | 3.09% | PASS |
| file_reads | `table_scan` | 1.11s | 959.78ms | 0.864× | 1.99% | PASS |
| file_reads | `oltp_read_only` | 165.02ms | 110.04ms | 0.667× | 2.27% | PASS |
| file_writes | `oltp_bulk_insert` | 193.76ms | 297.76ms | 1.537× | 4.96% | PASS |
| file_writes | `oltp_insert` | 38.41ms | 57.19ms | 1.489× | 9.05% | PASS |
| file_writes | `oltp_update_index` | 183.84ms | 208.15ms | 1.132× | 4.98% | PASS |
| file_writes | `oltp_update_non_index` | 135.29ms | 133.61ms | 0.988× | 4.50% | PASS |
| file_writes | `oltp_delete_insert` | 130.60ms | 148.47ms | 1.137× | 5.14% | PASS |
| file_writes | `oltp_write_only` | 100.06ms | 104.40ms | 1.043× | 4.43% | PASS |
| file_writes | `types_delete_insert` | 89.62ms | 84.83ms | 0.947× | 7.26% | PASS |
| file_writes | `oltp_read_write` | 137.54ms | 148.13ms | 1.077× | 5.21% | PASS |
| ac_reads | `oltp_point_select` | 38.21ms | 42.05ms | 1.101× | 2.48% | PASS |
| ac_reads | `oltp_range_select` | 11.41ms | 10.57ms | 0.926× | 4.42% | PASS |
| ac_reads | `oltp_sum_range` | 11.29ms | 10.64ms | 0.943× | 3.12% | PASS |
| ac_reads | `oltp_order_range` | 2.34ms | 2.26ms | 0.964× | 2.99% | PASS |
| ac_reads | `oltp_distinct_range` | 2.88ms | 2.75ms | 0.954× | 2.80% | PASS |
| ac_reads | `oltp_index_scan` | 5.39ms | 6.22ms | 1.153× | 2.63% | PASS |
| ac_reads | `select_random_points` | 15.55ms | 15.58ms | 1.002× | 4.57% | PASS |
| ac_reads | `select_random_ranges` | 4.97ms | 5.47ms | 1.100× | 2.06% | PASS |
| ac_reads | `covering_index_scan` | 5.59ms | 5.21ms | 0.931× | 2.42% | PASS |
| ac_reads | `groupby_scan` | 21.99ms | 21.64ms | 0.984× | 1.43% | PASS |
| ac_reads | `index_join` | 6.32ms | 7.71ms | 1.220× | 5.40% | PASS |
| ac_reads | `index_join_scan` | 3.69ms | 4.64ms | 1.258× | 3.75% | PASS |
| ac_reads | `types_table_scan` | 717.87ms | 761.84ms | 1.061× | 2.25% | PASS |
| ac_reads | `table_scan` | 890.21ms | 891.34ms | 1.001× | 4.17% | PASS |
| ac_reads | `oltp_read_only` | 104.20ms | 106.79ms | 1.025× | 2.14% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 22.18ms | 54.36ms | 2.451× | 5.66% | PASS |
| ac_writes | `oltp_insert_ac` | 25.90ms | 68.98ms | 2.664× | 6.50% | PASS |
| ac_writes | `oltp_update_index_ac` | 28.46ms | 81.19ms | 2.852× | 9.15% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 21.66ms | 64.67ms | 2.986× | 7.02% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 24.82ms | 71.78ms | 2.892× | 7.46% | PASS |
| ac_writes | `oltp_write_only_ac` | 24.78ms | 71.47ms | 2.884× | 3.93% | PASS |
| ac_writes | `types_delete_insert_ac` | 20.80ms | 66.47ms | 3.196× | 11.12% | PASS |
| ac_writes | `oltp_read_write_ac` | 27.53ms | 78.13ms | 2.838× | 9.81% | PASS |

</details>

<details>
<summary>compositepk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 27.26ms | 29.33ms | 1.076× | 1.82% | PASS |
| mem_reads | `oltp_range_select` | 16.79ms | 15.90ms | 0.947× | 2.54% | PASS |
| mem_reads | `oltp_sum_range` | 14.93ms | 15.55ms | 1.042× | 1.95% | PASS |
| mem_reads | `oltp_order_range` | 3.06ms | 3.04ms | 0.994× | 1.26% | PASS |
| mem_reads | `oltp_distinct_range` | 3.80ms | 3.81ms | 1.001× | 1.33% | PASS |
| mem_reads | `oltp_index_scan` | 3.71ms | 4.54ms | 1.226× | 2.18% | PASS |
| mem_reads | `select_random_points` | 20.56ms | 23.44ms | 1.140× | 2.11% | PASS |
| mem_reads | `select_random_ranges` | 6.15ms | 6.58ms | 1.069× | 1.92% | PASS |
| mem_reads | `covering_index_scan` | 3.37ms | 3.60ms | 1.069× | 2.88% | PASS |
| mem_reads | `groupby_scan` | 30.79ms | 31.03ms | 1.008× | 0.93% | PASS |
| mem_reads | `index_join` | 6.50ms | 8.61ms | 1.324× | 3.35% | PASS |
| mem_reads | `index_join_scan` | 3.47ms | 4.70ms | 1.354× | 2.65% | PASS |
| mem_reads | `types_table_scan` | 868.04ms | 978.92ms | 1.128× | 0.62% | PASS |
| mem_reads | `table_scan` | 1.23s | 1.10s | 0.896× | 1.54% | PASS |
| mem_reads | `oltp_read_only` | 124.86ms | 126.57ms | 1.014× | 2.78% | PASS |
| mem_writes | `oltp_bulk_insert` | 187.78ms | 263.55ms | 1.403× | 0.58% | PASS |
| mem_writes | `oltp_insert` | 14.72ms | 28.35ms | 1.926× | 0.47% | PASS |
| mem_writes | `oltp_update_index` | 53.45ms | 93.56ms | 1.750× | 1.14% | PASS |
| mem_writes | `oltp_update_non_index` | 41.39ms | 67.26ms | 1.625× | 1.31% | PASS |
| mem_writes | `oltp_delete_insert` | 39.84ms | 77.20ms | 1.938× | 1.10% | PASS |
| mem_writes | `oltp_write_only` | 21.62ms | 48.16ms | 2.228× | 1.25% | PASS |
| mem_writes | `types_delete_insert` | 25.55ms | 42.26ms | 1.654× | 1.87% | PASS |
| mem_writes | `oltp_read_write` | 75.91ms | 115.69ms | 1.524× | 0.91% | PASS |
| file_reads | `oltp_point_select` | 94.53ms | 52.20ms | 0.552× | 0.71% | PASS |
| file_reads | `oltp_range_select` | 23.20ms | 18.19ms | 0.784× | 1.68% | PASS |
| file_reads | `oltp_sum_range` | 21.31ms | 17.62ms | 0.827× | 0.85% | PASS |
| file_reads | `oltp_order_range` | 3.72ms | 3.31ms | 0.890× | 2.16% | PASS |
| file_reads | `oltp_distinct_range` | 4.56ms | 4.11ms | 0.901× | 1.46% | PASS |
| file_reads | `oltp_index_scan` | 10.89ms | 7.34ms | 0.674× | 1.09% | PASS |
| file_reads | `select_random_points` | 29.45ms | 26.30ms | 0.893× | 2.11% | PASS |
| file_reads | `select_random_ranges` | 12.95ms | 8.96ms | 0.692× | 1.37% | PASS |
| file_reads | `covering_index_scan` | 10.65ms | 6.05ms | 0.568× | 1.86% | PASS |
| file_reads | `groupby_scan` | 31.59ms | 32.03ms | 1.014× | 1.50% | PASS |
| file_reads | `index_join` | 10.31ms | 10.01ms | 0.971× | 1.21% | PASS |
| file_reads | `index_join_scan` | 4.18ms | 5.02ms | 1.200× | 1.15% | PASS |
| file_reads | `types_table_scan` | 874.97ms | 982.52ms | 1.123× | 1.10% | PASS |
| file_reads | `table_scan` | 981.65ms | 1.05s | 1.070× | 0.58% | PASS |
| file_reads | `oltp_read_only` | 213.84ms | 156.76ms | 0.733× | 0.64% | PASS |
| file_writes | `oltp_bulk_insert` | 238.41ms | 337.00ms | 1.414× | 3.40% | PASS |
| file_writes | `oltp_insert` | 35.65ms | 52.45ms | 1.471× | 14.04% | PASS |
| file_writes | `oltp_update_index` | 169.14ms | 179.57ms | 1.062× | 3.01% | PASS |
| file_writes | `oltp_update_non_index` | 138.83ms | 131.02ms | 0.944× | 8.00% | PASS |
| file_writes | `oltp_delete_insert` | 137.09ms | 148.06ms | 1.080× | 3.41% | PASS |
| file_writes | `oltp_write_only` | 98.79ms | 107.47ms | 1.088× | 2.85% | PASS |
| file_writes | `types_delete_insert` | 88.89ms | 85.21ms | 0.959× | 4.95% | PASS |
| file_writes | `oltp_read_write` | 160.78ms | 177.76ms | 1.106× | 4.86% | PASS |
| ac_reads | `oltp_point_select` | 47.76ms | 52.49ms | 1.099× | 1.33% | PASS |
| ac_reads | `oltp_range_select` | 19.06ms | 18.29ms | 0.960× | 1.74% | PASS |
| ac_reads | `oltp_sum_range` | 16.81ms | 17.69ms | 1.053× | 1.42% | PASS |
| ac_reads | `oltp_order_range` | 3.38ms | 3.29ms | 0.975× | 1.08% | PASS |
| ac_reads | `oltp_distinct_range` | 4.12ms | 4.10ms | 0.996× | 0.79% | PASS |
| ac_reads | `oltp_index_scan` | 6.29ms | 7.29ms | 1.159× | 0.89% | PASS |
| ac_reads | `select_random_points` | 23.41ms | 25.73ms | 1.099× | 0.84% | PASS |
| ac_reads | `select_random_ranges` | 8.41ms | 8.95ms | 1.065× | 0.83% | PASS |
| ac_reads | `covering_index_scan` | 5.95ms | 6.02ms | 1.011× | 0.79% | PASS |
| ac_reads | `groupby_scan` | 30.48ms | 31.80ms | 1.043× | 0.84% | PASS |
| ac_reads | `index_join` | 8.02ms | 9.97ms | 1.242× | 1.27% | PASS |
| ac_reads | `index_join_scan` | 3.79ms | 5.01ms | 1.320× | 1.60% | PASS |
| ac_reads | `types_table_scan` | 874.12ms | 983.34ms | 1.125× | 0.88% | PASS |
| ac_reads | `table_scan` | 1.00s | 1.06s | 1.056× | 1.71% | PASS |
| ac_reads | `oltp_read_only` | 149.31ms | 157.69ms | 1.056× | 1.41% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 17.41ms | 52.87ms | 3.037× | 6.84% | PASS |
| ac_writes | `oltp_insert_ac` | 20.21ms | 73.66ms | 3.644× | 8.57% | PASS |
| ac_writes | `oltp_update_index_ac` | 21.47ms | 82.73ms | 3.852× | 22.88% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 18.21ms | 63.69ms | 3.497× | 9.22% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 18.86ms | 78.37ms | 4.155× | 15.44% | PASS |
| ac_writes | `oltp_write_only_ac` | 19.18ms | 74.89ms | 3.905× | 7.76% | PASS |
| ac_writes | `types_delete_insert_ac` | 17.02ms | 65.32ms | 3.839× | 8.24% | PASS |
| ac_writes | `oltp_read_write_ac` | 24.88ms | 79.63ms | 3.201× | 6.67% | PASS |

</details>

## Version-control latency

Wall time: 1m 18s. Samples per benchmark: 101.

| Benchmark | Median | Ceiling | Ceiling used | MAD | Result |
|---|---:|---:|---:|---:|---|
| `status_clean_many_tables` | 46.53ms | 200.00ms | 23.3% | 0.75% | PASS |
| `status_dirty_many_tables` | 47.47ms | 200.00ms | 23.7% | 0.62% | PASS |
| `diff_regular_working_one_table` | 43.12ms | 150.00ms | 28.7% | 0.64% | PASS |
| `diff_regular_working_many_tables` | 51.16ms | 200.00ms | 25.6% | 0.91% | PASS |
| `diff_stat_working_many_tables` | 51.40ms | 200.00ms | 25.7% | 0.58% | PASS |
| `diff_schema_working_many_tables` | 51.85ms | 200.00ms | 25.9% | 0.98% | PASS |
| `branch_list_many_branches` | 12.20ms | 100.00ms | 12.2% | 0.64% | PASS |
| `branch_create_delete` | 13.39ms | 100.00ms | 13.4% | 0.81% | PASS |
| `checkout_branch_clean` | 31.46ms | 200.00ms | 15.7% | 1.13% | PASS |
| `merge_data_no_conflicts` | 15.97ms | 150.00ms | 10.6% | 0.90% | PASS |
| `merge_schema_no_conflicts` | 12.14ms | 100.00ms | 12.1% | 1.29% | PASS |
| `merge_data_conflicts` | 56.43ms | 250.00ms | 22.6% | 0.67% | PASS |
| `merge_data_conflicts_with_resolve` | 56.70ms | 250.00ms | 22.7% | 0.91% | PASS |

Version-control ceiling result: **PASS**.

## Reproducing

The workload definitions live in `test/sysbench_compare*.sh` and `test/vc_perf_ceiling.sh`. The nightly workflow retains the complete raw samples and generated reports as Actions artifacts for 30 days.
