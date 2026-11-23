# DoltLite Performance Report

> Nightly result: **PASS**
>
> Generated: 2026-11-23 23:12 UTC
>
> Commit: [`c741ef549a0c986248e405c3eee0625ff3b55613`](https://github.com/dolthub/doltlite/commit/c741ef549a0c986248e405c3eee0625ff3b55613)
>
> Runner: ubuntu26 20261116.202.1
>
> [GitHub Actions run](https://github.com/mannyrivera2010/doltlite/actions/runs/45271489093)

This report compares optimized DoltLite against stock SQLite on the same GitHub-hosted runner. Baseline and candidate execution order alternates on each repetition. Reported timings are medians; MAD is the median absolute deviation and describes run-to-run noise.

## SQL workload summary

| Key shape | Workloads | Samples/workload | Wall time | SQLite median total | DoltLite median total | Ratio | Median paired-ratio MAD | Result |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| int | 69 | 55 | 58m 51s | 7.23s | 8.84s | 1.222× | 1.54% | **PASS** |
| textpk | 69 | 55 | 1h 24m 31s | 8.92s | 10.28s | 1.152× | 1.89% | **PASS** |
| blobpk | 69 | 55 | 1h 32m 3s | 9.75s | 11.77s | 1.207× | 1.72% | **PASS** |
| compositepk | 69 | 55 | 1h 29m 10s | 10.45s | 12.16s | 1.164× | 1.86% | **PASS** |

The absolute ceiling is 2.5× per ordinary workload and 2.0× for a section average. Durable autocommit writes use 10.0× and 5.0× ceilings respectively.

<details>
<summary>int workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 18.36ms | 20.00ms | 1.089× | 1.54% | PASS |
| mem_reads | `oltp_range_select` | 8.04ms | 9.52ms | 1.183× | 3.99% | PASS |
| mem_reads | `oltp_sum_range` | 7.45ms | 9.16ms | 1.231× | 3.26% | PASS |
| mem_reads | `oltp_order_range` | 2.11ms | 2.43ms | 1.150× | 1.09% | PASS |
| mem_reads | `oltp_distinct_range` | 2.80ms | 3.16ms | 1.126× | 1.35% | PASS |
| mem_reads | `oltp_index_scan` | 3.03ms | 3.72ms | 1.229× | 1.43% | PASS |
| mem_reads | `select_random_points` | 9.37ms | 9.24ms | 0.986× | 1.33% | PASS |
| mem_reads | `select_random_ranges` | 2.53ms | 2.94ms | 1.162× | 2.25% | PASS |
| mem_reads | `covering_index_scan` | 2.83ms | 2.95ms | 1.043× | 2.53% | PASS |
| mem_reads | `groupby_scan` | 25.87ms | 27.83ms | 1.076× | 0.43% | PASS |
| mem_reads | `index_join` | 4.59ms | 6.12ms | 1.333× | 0.88% | PASS |
| mem_reads | `index_join_scan` | 2.51ms | 3.63ms | 1.448× | 0.83% | PASS |
| mem_reads | `types_table_scan` | 838.16ms | 1.00s | 1.195× | 0.28% | PASS |
| mem_reads | `table_scan` | 953.18ms | 1.08s | 1.130× | 0.35% | PASS |
| mem_reads | `oltp_read_only` | 77.90ms | 90.71ms | 1.165× | 0.50% | PASS |
| mem_writes | `oltp_bulk_insert` | 119.10ms | 164.88ms | 1.384× | 0.52% | PASS |
| mem_writes | `oltp_insert` | 10.72ms | 18.88ms | 1.762× | 0.64% | PASS |
| mem_writes | `oltp_update_index` | 36.64ms | 74.60ms | 2.036× | 1.66% | PASS |
| mem_writes | `oltp_update_non_index` | 23.67ms | 41.71ms | 1.762× | 2.18% | PASS |
| mem_writes | `oltp_delete_insert` | 32.16ms | 54.83ms | 1.705× | 1.28% | PASS |
| mem_writes | `oltp_write_only` | 15.09ms | 31.74ms | 2.103× | 2.53% | PASS |
| mem_writes | `types_delete_insert` | 18.22ms | 29.62ms | 1.626× | 1.46% | PASS |
| mem_writes | `oltp_read_write` | 47.60ms | 76.62ms | 1.610× | 0.98% | PASS |
| file_reads | `oltp_point_select` | 42.19ms | 27.36ms | 0.649× | 0.85% | PASS |
| file_reads | `oltp_range_select` | 10.50ms | 10.49ms | 0.998× | 2.10% | PASS |
| file_reads | `oltp_sum_range` | 10.10ms | 10.09ms | 1.000× | 1.85% | PASS |
| file_reads | `oltp_order_range` | 2.45ms | 2.54ms | 1.037× | 1.37% | PASS |
| file_reads | `oltp_distinct_range` | 3.17ms | 3.33ms | 1.049× | 1.09% | PASS |
| file_reads | `oltp_index_scan` | 5.61ms | 4.57ms | 0.816× | 1.83% | PASS |
| file_reads | `select_random_points` | 12.13ms | 10.15ms | 0.837× | 1.33% | PASS |
| file_reads | `select_random_ranges` | 5.00ms | 3.67ms | 0.735× | 2.33% | PASS |
| file_reads | `covering_index_scan` | 5.40ms | 3.72ms | 0.689× | 1.63% | PASS |
| file_reads | `groupby_scan` | 25.73ms | 27.81ms | 1.081× | 0.69% | PASS |
| file_reads | `index_join` | 6.07ms | 6.65ms | 1.097× | 1.19% | PASS |
| file_reads | `index_join_scan` | 2.87ms | 3.79ms | 1.321× | 1.56% | PASS |
| file_reads | `types_table_scan` | 841.04ms | 1.01s | 1.197× | 0.47% | PASS |
| file_reads | `table_scan` | 952.87ms | 1.08s | 1.136× | 0.53% | PASS |
| file_reads | `oltp_read_only` | 112.81ms | 101.96ms | 0.904× | 0.61% | PASS |
| file_writes | `oltp_bulk_insert` | 150.43ms | 217.17ms | 1.444× | 2.35% | PASS |
| file_writes | `oltp_insert` | 19.89ms | 28.64ms | 1.440× | 0.87% | PASS |
| file_writes | `oltp_update_index` | 122.93ms | 132.60ms | 1.079× | 3.32% | PASS |
| file_writes | `oltp_update_non_index` | 90.50ms | 95.69ms | 1.057× | 0.97% | PASS |
| file_writes | `oltp_delete_insert` | 103.97ms | 109.00ms | 1.048× | 3.55% | PASS |
| file_writes | `oltp_write_only` | 70.96ms | 69.39ms | 0.978× | 1.38% | PASS |
| file_writes | `types_delete_insert` | 60.35ms | 53.41ms | 0.885× | 1.96% | PASS |
| file_writes | `oltp_read_write` | 111.89ms | 115.87ms | 1.036× | 1.13% | PASS |
| ac_reads | `oltp_point_select` | 25.84ms | 27.31ms | 1.057× | 1.29% | PASS |
| ac_reads | `oltp_range_select` | 8.73ms | 10.33ms | 1.183× | 2.59% | PASS |
| ac_reads | `oltp_sum_range` | 8.05ms | 9.89ms | 1.229× | 3.47% | PASS |
| ac_reads | `oltp_order_range` | 2.23ms | 2.51ms | 1.128× | 1.73% | PASS |
| ac_reads | `oltp_distinct_range` | 2.95ms | 3.30ms | 1.120× | 1.50% | PASS |
| ac_reads | `oltp_index_scan` | 3.97ms | 4.50ms | 1.133× | 2.20% | PASS |
| ac_reads | `select_random_points` | 10.29ms | 9.98ms | 0.970× | 2.08% | PASS |
| ac_reads | `select_random_ranges` | 3.44ms | 3.64ms | 1.059× | 3.23% | PASS |
| ac_reads | `covering_index_scan` | 3.76ms | 3.82ms | 1.016× | 1.76% | PASS |
| ac_reads | `groupby_scan` | 25.95ms | 27.96ms | 1.078× | 0.86% | PASS |
| ac_reads | `index_join` | 5.27ms | 6.69ms | 1.270× | 1.70% | PASS |
| ac_reads | `index_join_scan` | 2.79ms | 3.83ms | 1.377× | 1.54% | PASS |
| ac_reads | `types_table_scan` | 841.26ms | 1.01s | 1.198× | 0.40% | PASS |
| ac_reads | `table_scan` | 952.59ms | 1.08s | 1.136× | 0.25% | PASS |
| ac_reads | `oltp_read_only` | 89.98ms | 102.12ms | 1.135× | 0.73% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 25.10ms | 65.56ms | 2.612× | 3.60% | PASS |
| ac_writes | `oltp_insert_ac` | 26.68ms | 78.52ms | 2.943× | 3.05% | PASS |
| ac_writes | `oltp_update_index_ac` | 27.23ms | 90.29ms | 3.316× | 3.18% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 25.31ms | 74.80ms | 2.955× | 4.75% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 26.32ms | 82.45ms | 3.132× | 3.63% | PASS |
| ac_writes | `oltp_write_only_ac` | 27.06ms | 82.28ms | 3.040× | 3.44% | PASS |
| ac_writes | `types_delete_insert_ac` | 25.40ms | 80.92ms | 3.185× | 4.59% | PASS |
| ac_writes | `oltp_read_write_ac` | 29.38ms | 86.74ms | 2.953× | 3.29% | PASS |

</details>

<details>
<summary>textpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 25.11ms | 29.40ms | 1.171× | 1.09% | PASS |
| mem_reads | `oltp_range_select` | 11.86ms | 12.06ms | 1.017× | 1.75% | PASS |
| mem_reads | `oltp_sum_range` | 11.59ms | 11.61ms | 1.002× | 1.74% | PASS |
| mem_reads | `oltp_order_range` | 2.71ms | 2.87ms | 1.062× | 2.88% | PASS |
| mem_reads | `oltp_distinct_range` | 3.52ms | 3.74ms | 1.062× | 2.38% | PASS |
| mem_reads | `oltp_index_scan` | 3.96ms | 5.13ms | 1.297× | 2.09% | PASS |
| mem_reads | `select_random_points` | 16.22ms | 18.82ms | 1.161× | 1.49% | PASS |
| mem_reads | `select_random_ranges` | 3.33ms | 4.47ms | 1.340× | 1.73% | PASS |
| mem_reads | `covering_index_scan` | 3.63ms | 3.65ms | 1.006× | 2.49% | PASS |
| mem_reads | `groupby_scan` | 30.51ms | 30.51ms | 1.000× | 2.39% | PASS |
| mem_reads | `index_join` | 6.12ms | 7.74ms | 1.265× | 3.31% | PASS |
| mem_reads | `index_join_scan` | 4.13ms | 4.96ms | 1.202× | 2.50% | PASS |
| mem_reads | `types_table_scan` | 945.84ms | 1.06s | 1.126× | 1.00% | PASS |
| mem_reads | `table_scan` | 1.11s | 1.16s | 1.042× | 1.04% | PASS |
| mem_reads | `oltp_read_only` | 96.56ms | 108.01ms | 1.119× | 1.81% | PASS |
| mem_writes | `oltp_bulk_insert` | 164.43ms | 252.35ms | 1.535× | 1.46% | PASS |
| mem_writes | `oltp_insert` | 17.01ms | 30.31ms | 1.782× | 1.93% | PASS |
| mem_writes | `oltp_update_index` | 57.44ms | 108.69ms | 1.892× | 1.70% | PASS |
| mem_writes | `oltp_update_non_index` | 38.47ms | 69.71ms | 1.812× | 1.89% | PASS |
| mem_writes | `oltp_delete_insert` | 39.30ms | 80.62ms | 2.052× | 0.93% | PASS |
| mem_writes | `oltp_write_only` | 22.12ms | 48.18ms | 2.178× | 1.10% | PASS |
| mem_writes | `types_delete_insert` | 24.68ms | 43.82ms | 1.775× | 1.26% | PASS |
| mem_writes | `oltp_read_write` | 67.83ms | 112.42ms | 1.657× | 1.71% | PASS |
| file_reads | `oltp_point_select` | 51.94ms | 37.42ms | 0.720× | 1.46% | PASS |
| file_reads | `oltp_range_select` | 15.28ms | 13.16ms | 0.861× | 1.75% | PASS |
| file_reads | `oltp_sum_range` | 14.26ms | 12.18ms | 0.854× | 2.65% | PASS |
| file_reads | `oltp_order_range` | 3.11ms | 3.00ms | 0.965× | 2.85% | PASS |
| file_reads | `oltp_distinct_range` | 3.99ms | 3.94ms | 0.986× | 1.91% | PASS |
| file_reads | `oltp_index_scan` | 6.92ms | 6.21ms | 0.898× | 2.87% | PASS |
| file_reads | `select_random_points` | 19.21ms | 19.65ms | 1.023× | 1.31% | PASS |
| file_reads | `select_random_ranges` | 6.29ms | 5.38ms | 0.856× | 1.90% | PASS |
| file_reads | `covering_index_scan` | 7.21ms | 4.88ms | 0.678× | 3.34% | PASS |
| file_reads | `groupby_scan` | 32.63ms | 31.97ms | 0.980× | 0.86% | PASS |
| file_reads | `index_join` | 8.45ms | 9.35ms | 1.107× | 2.33% | PASS |
| file_reads | `index_join_scan` | 4.68ms | 5.35ms | 1.145× | 1.84% | PASS |
| file_reads | `types_table_scan` | 974.44ms | 1.11s | 1.135× | 0.69% | PASS |
| file_reads | `table_scan` | 1.14s | 1.19s | 1.037× | 0.89% | PASS |
| file_reads | `oltp_read_only` | 140.64ms | 123.04ms | 0.875× | 1.25% | PASS |
| file_writes | `oltp_bulk_insert` | 231.76ms | 345.97ms | 1.493× | 5.60% | PASS |
| file_writes | `oltp_insert` | 58.91ms | 62.13ms | 1.055× | 2.29% | PASS |
| file_writes | `oltp_update_index` | 210.87ms | 214.88ms | 1.019× | 1.69% | PASS |
| file_writes | `oltp_update_non_index` | 153.00ms | 145.88ms | 0.953× | 1.40% | PASS |
| file_writes | `oltp_delete_insert` | 173.19ms | 167.99ms | 0.970× | 1.22% | PASS |
| file_writes | `oltp_write_only` | 129.10ms | 117.59ms | 0.911× | 1.75% | PASS |
| file_writes | `types_delete_insert` | 104.07ms | 96.08ms | 0.923× | 2.05% | PASS |
| file_writes | `oltp_read_write` | 176.95ms | 178.68ms | 1.010× | 1.77% | PASS |
| ac_reads | `oltp_point_select` | 33.92ms | 37.58ms | 1.108× | 1.97% | PASS |
| ac_reads | `oltp_range_select` | 13.53ms | 13.18ms | 0.974× | 1.39% | PASS |
| ac_reads | `oltp_sum_range` | 13.09ms | 12.59ms | 0.962× | 1.91% | PASS |
| ac_reads | `oltp_order_range` | 2.99ms | 3.03ms | 1.014× | 2.65% | PASS |
| ac_reads | `oltp_distinct_range` | 3.75ms | 3.77ms | 1.005× | 3.23% | PASS |
| ac_reads | `oltp_index_scan` | 5.15ms | 5.96ms | 1.157× | 4.46% | PASS |
| ac_reads | `select_random_points` | 17.91ms | 19.70ms | 1.100× | 1.68% | PASS |
| ac_reads | `select_random_ranges` | 4.55ms | 5.40ms | 1.187× | 2.66% | PASS |
| ac_reads | `covering_index_scan` | 5.47ms | 4.75ms | 0.868× | 4.46% | PASS |
| ac_reads | `groupby_scan` | 31.69ms | 31.30ms | 0.988× | 1.76% | PASS |
| ac_reads | `index_join` | 7.93ms | 9.40ms | 1.184× | 1.82% | PASS |
| ac_reads | `index_join_scan` | 4.61ms | 5.37ms | 1.165× | 2.68% | PASS |
| ac_reads | `types_table_scan` | 945.11ms | 1.07s | 1.128× | 0.75% | PASS |
| ac_reads | `table_scan` | 1.12s | 1.18s | 1.052× | 1.45% | PASS |
| ac_reads | `oltp_read_only` | 119.02ms | 127.79ms | 1.074× | 1.27% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 25.37ms | 66.95ms | 2.639× | 4.38% | PASS |
| ac_writes | `oltp_insert_ac` | 27.78ms | 78.45ms | 2.824× | 4.67% | PASS |
| ac_writes | `oltp_update_index_ac` | 29.06ms | 91.01ms | 3.132× | 4.55% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 24.74ms | 74.82ms | 3.024× | 5.25% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 27.32ms | 84.17ms | 3.081× | 3.38% | PASS |
| ac_writes | `oltp_write_only_ac` | 27.39ms | 84.50ms | 3.085× | 5.15% | PASS |
| ac_writes | `types_delete_insert_ac` | 25.22ms | 75.61ms | 2.998× | 6.56% | PASS |
| ac_writes | `oltp_read_write_ac` | 31.37ms | 90.78ms | 2.894× | 4.03% | PASS |

</details>

<details>
<summary>blobpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 31.23ms | 38.61ms | 1.236× | 1.53% | PASS |
| mem_reads | `oltp_range_select` | 13.94ms | 14.50ms | 1.040× | 1.76% | PASS |
| mem_reads | `oltp_sum_range` | 11.62ms | 13.72ms | 1.181× | 1.73% | PASS |
| mem_reads | `oltp_order_range` | 3.02ms | 3.22ms | 1.067× | 1.07% | PASS |
| mem_reads | `oltp_distinct_range` | 4.03ms | 4.36ms | 1.081× | 0.76% | PASS |
| mem_reads | `oltp_index_scan` | 4.49ms | 6.18ms | 1.375× | 1.44% | PASS |
| mem_reads | `select_random_points` | 18.26ms | 20.64ms | 1.131× | 1.94% | PASS |
| mem_reads | `select_random_ranges` | 4.08ms | 5.34ms | 1.310× | 2.13% | PASS |
| mem_reads | `covering_index_scan` | 4.79ms | 4.97ms | 1.037× | 3.57% | PASS |
| mem_reads | `groupby_scan` | 33.64ms | 35.83ms | 1.065× | 1.53% | PASS |
| mem_reads | `index_join` | 6.88ms | 10.01ms | 1.453× | 4.10% | PASS |
| mem_reads | `index_join_scan` | 4.17ms | 5.42ms | 1.299× | 3.48% | PASS |
| mem_reads | `types_table_scan` | 1.10s | 1.26s | 1.144× | 1.67% | PASS |
| mem_reads | `table_scan` | 1.31s | 1.36s | 1.040× | 1.89% | PASS |
| mem_reads | `oltp_read_only` | 127.17ms | 139.89ms | 1.100× | 1.66% | PASS |
| mem_writes | `oltp_bulk_insert` | 237.66ms | 360.30ms | 1.516× | 1.12% | PASS |
| mem_writes | `oltp_insert` | 19.57ms | 40.78ms | 2.084× | 0.98% | PASS |
| mem_writes | `oltp_update_index` | 68.22ms | 136.54ms | 2.002× | 1.51% | PASS |
| mem_writes | `oltp_update_non_index` | 49.38ms | 87.88ms | 1.780× | 1.25% | PASS |
| mem_writes | `oltp_delete_insert` | 48.76ms | 107.41ms | 2.203× | 1.50% | PASS |
| mem_writes | `oltp_write_only` | 27.77ms | 64.72ms | 2.331× | 1.31% | PASS |
| mem_writes | `types_delete_insert` | 32.69ms | 57.84ms | 1.769× | 1.41% | PASS |
| mem_writes | `oltp_read_write` | 86.55ms | 144.03ms | 1.664× | 1.49% | PASS |
| file_reads | `oltp_point_select` | 100.35ms | 61.48ms | 0.613× | 0.99% | PASS |
| file_reads | `oltp_range_select` | 21.39ms | 17.10ms | 0.800× | 2.68% | PASS |
| file_reads | `oltp_sum_range` | 19.75ms | 16.49ms | 0.835× | 1.37% | PASS |
| file_reads | `oltp_order_range` | 3.95ms | 3.55ms | 0.898× | 1.92% | PASS |
| file_reads | `oltp_distinct_range` | 5.03ms | 4.71ms | 0.935× | 1.64% | PASS |
| file_reads | `oltp_index_scan` | 12.37ms | 9.11ms | 0.736× | 1.53% | PASS |
| file_reads | `select_random_points` | 27.88ms | 25.30ms | 0.907× | 2.50% | PASS |
| file_reads | `select_random_ranges` | 11.41ms | 7.82ms | 0.685× | 1.30% | PASS |
| file_reads | `covering_index_scan` | 12.54ms | 7.39ms | 0.589× | 1.99% | PASS |
| file_reads | `groupby_scan` | 34.99ms | 36.58ms | 1.046× | 2.01% | PASS |
| file_reads | `index_join` | 11.34ms | 11.45ms | 1.010× | 1.70% | PASS |
| file_reads | `index_join_scan` | 5.20ms | 5.82ms | 1.120× | 3.43% | PASS |
| file_reads | `types_table_scan` | 1.06s | 1.24s | 1.166× | 0.89% | PASS |
| file_reads | `table_scan` | 1.30s | 1.36s | 1.043× | 4.30% | PASS |
| file_reads | `oltp_read_only` | 231.97ms | 177.57ms | 0.765× | 1.01% | PASS |
| file_writes | `oltp_bulk_insert` | 254.05ms | 388.66ms | 1.530× | 1.13% | PASS |
| file_writes | `oltp_insert` | 32.02ms | 54.34ms | 1.697× | 2.14% | PASS |
| file_writes | `oltp_update_index` | 107.78ms | 174.18ms | 1.616× | 1.40% | PASS |
| file_writes | `oltp_update_non_index` | 80.90ms | 115.48ms | 1.427× | 2.43% | PASS |
| file_writes | `oltp_delete_insert` | 84.63ms | 140.33ms | 1.658× | 1.90% | PASS |
| file_writes | `oltp_write_only` | 57.43ms | 89.61ms | 1.560× | 1.86% | PASS |
| file_writes | `types_delete_insert` | 52.85ms | 75.16ms | 1.422× | 2.07% | PASS |
| file_writes | `oltp_read_write` | 117.24ms | 169.30ms | 1.444× | 1.71% | PASS |
| ac_reads | `oltp_point_select` | 53.45ms | 61.85ms | 1.157× | 1.32% | PASS |
| ac_reads | `oltp_range_select` | 16.50ms | 17.09ms | 1.036× | 2.25% | PASS |
| ac_reads | `oltp_sum_range` | 14.56ms | 16.44ms | 1.129× | 1.46% | PASS |
| ac_reads | `oltp_order_range` | 3.50ms | 3.54ms | 1.011× | 1.72% | PASS |
| ac_reads | `oltp_distinct_range` | 4.51ms | 4.70ms | 1.041× | 1.69% | PASS |
| ac_reads | `oltp_index_scan` | 7.33ms | 8.97ms | 1.224× | 1.31% | PASS |
| ac_reads | `select_random_points` | 21.37ms | 23.89ms | 1.118× | 2.33% | PASS |
| ac_reads | `select_random_ranges` | 6.46ms | 7.69ms | 1.190× | 0.88% | PASS |
| ac_reads | `covering_index_scan` | 7.57ms | 7.19ms | 0.949× | 2.00% | PASS |
| ac_reads | `groupby_scan` | 33.76ms | 37.20ms | 1.102× | 2.37% | PASS |
| ac_reads | `index_join` | 8.95ms | 11.47ms | 1.283× | 2.38% | PASS |
| ac_reads | `index_join_scan` | 4.84ms | 5.86ms | 1.210× | 3.54% | PASS |
| ac_reads | `types_table_scan` | 1.07s | 1.24s | 1.163× | 0.79% | PASS |
| ac_reads | `table_scan` | 1.24s | 1.34s | 1.081× | 1.16% | PASS |
| ac_reads | `oltp_read_only` | 158.19ms | 175.68ms | 1.111× | 0.86% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 21.68ms | 64.29ms | 2.966× | 5.48% | PASS |
| ac_writes | `oltp_insert_ac` | 23.75ms | 88.40ms | 3.722× | 7.22% | PASS |
| ac_writes | `oltp_update_index_ac` | 27.76ms | 100.04ms | 3.604× | 6.52% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 22.47ms | 77.14ms | 3.432× | 7.64% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 24.59ms | 90.87ms | 3.695× | 6.74% | PASS |
| ac_writes | `oltp_write_only_ac` | 24.96ms | 90.33ms | 3.619× | 7.17% | PASS |
| ac_writes | `types_delete_insert_ac` | 21.72ms | 80.13ms | 3.690× | 9.34% | PASS |
| ac_writes | `oltp_read_write_ac` | 30.59ms | 96.96ms | 3.169× | 4.91% | PASS |

</details>

<details>
<summary>compositepk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 35.01ms | 41.01ms | 1.171× | 1.65% | PASS |
| mem_reads | `oltp_range_select` | 20.36ms | 22.10ms | 1.085× | 2.29% | PASS |
| mem_reads | `oltp_sum_range` | 18.28ms | 21.24ms | 1.162× | 1.77% | PASS |
| mem_reads | `oltp_order_range` | 3.67ms | 4.20ms | 1.145× | 1.50% | PASS |
| mem_reads | `oltp_distinct_range` | 4.72ms | 5.33ms | 1.129× | 1.16% | PASS |
| mem_reads | `oltp_index_scan` | 4.57ms | 6.16ms | 1.347× | 2.09% | PASS |
| mem_reads | `select_random_points` | 26.44ms | 30.78ms | 1.164× | 1.92% | PASS |
| mem_reads | `select_random_ranges` | 7.78ms | 9.11ms | 1.172× | 2.04% | PASS |
| mem_reads | `covering_index_scan` | 4.19ms | 4.39ms | 1.048× | 3.07% | PASS |
| mem_reads | `groupby_scan` | 37.91ms | 42.37ms | 1.118× | 2.26% | PASS |
| mem_reads | `index_join` | 8.30ms | 10.84ms | 1.306× | 2.16% | PASS |
| mem_reads | `index_join_scan` | 4.25ms | 5.62ms | 1.325× | 3.22% | PASS |
| mem_reads | `types_table_scan` | 1.15s | 1.27s | 1.100× | 1.73% | PASS |
| mem_reads | `table_scan` | 1.32s | 1.36s | 1.028× | 4.30% | PASS |
| mem_reads | `oltp_read_only` | 161.52ms | 181.28ms | 1.122× | 2.04% | PASS |
| mem_writes | `oltp_bulk_insert` | 245.25ms | 364.31ms | 1.485× | 1.22% | PASS |
| mem_writes | `oltp_insert` | 18.96ms | 37.75ms | 1.991× | 0.75% | PASS |
| mem_writes | `oltp_update_index` | 69.01ms | 123.07ms | 1.783× | 1.41% | PASS |
| mem_writes | `oltp_update_non_index` | 51.19ms | 87.47ms | 1.709× | 1.49% | PASS |
| mem_writes | `oltp_delete_insert` | 50.39ms | 101.96ms | 2.023× | 1.41% | PASS |
| mem_writes | `oltp_write_only` | 28.28ms | 63.09ms | 2.231× | 1.64% | PASS |
| mem_writes | `types_delete_insert` | 34.31ms | 59.05ms | 1.721× | 1.33% | PASS |
| mem_writes | `oltp_read_write` | 105.26ms | 162.82ms | 1.547× | 1.43% | PASS |
| file_reads | `oltp_point_select` | 104.06ms | 64.95ms | 0.624× | 1.19% | PASS |
| file_reads | `oltp_range_select` | 27.94ms | 24.80ms | 0.888× | 2.09% | PASS |
| file_reads | `oltp_sum_range` | 25.98ms | 24.04ms | 0.926× | 1.64% | PASS |
| file_reads | `oltp_order_range` | 4.79ms | 4.61ms | 0.962× | 2.64% | PASS |
| file_reads | `oltp_distinct_range` | 5.93ms | 5.76ms | 0.972× | 1.81% | PASS |
| file_reads | `oltp_index_scan` | 11.92ms | 8.97ms | 0.752× | 1.52% | PASS |
| file_reads | `select_random_points` | 36.00ms | 34.87ms | 0.968× | 1.81% | PASS |
| file_reads | `select_random_ranges` | 15.46ms | 11.76ms | 0.760× | 1.22% | PASS |
| file_reads | `covering_index_scan` | 11.39ms | 7.10ms | 0.623× | 1.70% | PASS |
| file_reads | `groupby_scan` | 39.22ms | 43.22ms | 1.102× | 2.34% | PASS |
| file_reads | `index_join` | 12.49ms | 12.67ms | 1.015× | 2.26% | PASS |
| file_reads | `index_join_scan` | 5.31ms | 6.13ms | 1.155× | 2.62% | PASS |
| file_reads | `types_table_scan` | 1.14s | 1.26s | 1.111× | 1.46% | PASS |
| file_reads | `table_scan` | 1.37s | 1.37s | 1.000× | 2.26% | PASS |
| file_reads | `oltp_read_only` | 270.28ms | 219.24ms | 0.811× | 1.16% | PASS |
| file_writes | `oltp_bulk_insert` | 260.23ms | 388.25ms | 1.492× | 0.93% | PASS |
| file_writes | `oltp_insert` | 26.96ms | 48.50ms | 1.799× | 2.33% | PASS |
| file_writes | `oltp_update_index` | 103.52ms | 156.00ms | 1.507× | 2.09% | PASS |
| file_writes | `oltp_update_non_index` | 80.82ms | 112.23ms | 1.389× | 2.33% | PASS |
| file_writes | `oltp_delete_insert` | 82.06ms | 130.84ms | 1.594× | 1.40% | PASS |
| file_writes | `oltp_write_only` | 55.09ms | 85.84ms | 1.558× | 2.90% | PASS |
| file_writes | `types_delete_insert` | 53.33ms | 73.62ms | 1.381× | 2.85% | PASS |
| file_writes | `oltp_read_write` | 142.88ms | 189.83ms | 1.329× | 1.81% | PASS |
| ac_reads | `oltp_point_select` | 59.17ms | 66.06ms | 1.116× | 1.20% | PASS |
| ac_reads | `oltp_range_select` | 24.26ms | 25.25ms | 1.041× | 1.94% | PASS |
| ac_reads | `oltp_sum_range` | 21.77ms | 24.56ms | 1.128× | 1.58% | PASS |
| ac_reads | `oltp_order_range` | 4.33ms | 4.59ms | 1.062× | 1.71% | PASS |
| ac_reads | `oltp_distinct_range` | 5.45ms | 5.80ms | 1.065× | 1.36% | PASS |
| ac_reads | `oltp_index_scan` | 7.85ms | 9.39ms | 1.196× | 2.28% | PASS |
| ac_reads | `select_random_points` | 32.18ms | 36.85ms | 1.145× | 1.72% | PASS |
| ac_reads | `select_random_ranges` | 10.70ms | 11.83ms | 1.106× | 1.31% | PASS |
| ac_reads | `covering_index_scan` | 7.14ms | 7.14ms | 1.001× | 1.77% | PASS |
| ac_reads | `groupby_scan` | 38.67ms | 43.47ms | 1.124× | 1.86% | PASS |
| ac_reads | `index_join` | 10.34ms | 12.90ms | 1.247× | 2.07% | PASS |
| ac_reads | `index_join_scan` | 4.71ms | 6.03ms | 1.280× | 2.76% | PASS |
| ac_reads | `types_table_scan` | 1.12s | 1.26s | 1.126× | 2.03% | PASS |
| ac_reads | `table_scan` | 1.39s | 1.38s | 0.992× | 1.19% | PASS |
| ac_reads | `oltp_read_only` | 198.99ms | 219.64ms | 1.104× | 0.88% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 24.09ms | 71.31ms | 2.961× | 10.59% | PASS |
| ac_writes | `oltp_insert_ac` | 26.01ms | 88.98ms | 3.421× | 6.98% | PASS |
| ac_writes | `oltp_update_index_ac` | 29.21ms | 107.28ms | 3.673× | 9.08% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 26.36ms | 84.55ms | 3.207× | 9.57% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 26.86ms | 96.55ms | 3.595× | 11.26% | PASS |
| ac_writes | `oltp_write_only_ac` | 27.44ms | 104.00ms | 3.790× | 10.09% | PASS |
| ac_writes | `types_delete_insert_ac` | 24.06ms | 92.07ms | 3.827× | 10.82% | PASS |
| ac_writes | `oltp_read_write_ac` | 35.59ms | 106.60ms | 2.995× | 8.02% | PASS |

</details>

## Version-control latency

Wall time: 2m 13s. Samples per benchmark: 101.

| Benchmark | Median | Ceiling | Ceiling used | MAD | Result |
|---|---:|---:|---:|---:|---|
| `status_clean_many_tables` | 80.03ms | 200.00ms | 40.0% | 0.45% | PASS |
| `status_dirty_many_tables` | 83.44ms | 200.00ms | 41.7% | 0.57% | PASS |
| `diff_regular_working_one_table` | 76.25ms | 150.00ms | 50.8% | 0.53% | PASS |
| `diff_regular_working_many_tables` | 90.02ms | 200.00ms | 45.0% | 0.87% | PASS |
| `diff_stat_working_many_tables` | 88.48ms | 200.00ms | 44.2% | 0.59% | PASS |
| `diff_schema_working_many_tables` | 90.54ms | 200.00ms | 45.3% | 0.57% | PASS |
| `branch_list_many_branches` | 20.58ms | 100.00ms | 20.6% | 1.42% | PASS |
| `branch_create_delete` | 23.28ms | 100.00ms | 23.3% | 2.59% | PASS |
| `checkout_branch_clean` | 55.05ms | 200.00ms | 27.5% | 1.23% | PASS |
| `merge_data_no_conflicts` | 27.17ms | 150.00ms | 18.1% | 1.38% | PASS |
| `merge_schema_no_conflicts` | 20.68ms | 100.00ms | 20.7% | 2.72% | PASS |
| `merge_data_conflicts` | 112.35ms | 250.00ms | 44.9% | 0.48% | PASS |
| `merge_data_conflicts_with_resolve` | 112.67ms | 250.00ms | 45.1% | 0.33% | PASS |

Version-control ceiling result: **PASS**.

## Reproducing

The workload definitions live in `test/sysbench_compare*.sh` and `test/vc_perf_ceiling.sh`. The nightly workflow retains the complete raw samples and generated reports as Actions artifacts for 30 days.
