# DoltLite Performance Report

> Nightly result: **PASS**
>
> Generated: 2026-12-16 21:15 UTC
>
> Commit: [`c741ef549a0c986248e405c3eee0625ff3b55613`](https://github.com/dolthub/doltlite/commit/c741ef549a0c986248e405c3eee0625ff3b55613)
>
> Runner: ubuntu26 20261129.15.1
>
> [GitHub Actions run](https://github.com/mannyrivera2010/doltlite/actions/runs/49886214550)

This report compares optimized DoltLite against stock SQLite on the same GitHub-hosted runner. Baseline and candidate execution order alternates on each repetition. Reported timings are medians; MAD is the median absolute deviation and describes run-to-run noise.

## SQL workload summary

| Key shape | Workloads | Samples/workload | Wall time | SQLite median total | DoltLite median total | Ratio | Median paired-ratio MAD | Result |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| int | 69 | 55 | 45m 3s | 6.21s | 7.49s | 1.206× | 1.25% | **PASS** |
| textpk | 69 | 55 | 1h 36m 29s | 10.96s | 10.83s | 0.988× | 2.54% | **PASS** |
| blobpk | 69 | 55 | 1h 22m 17s | 8.71s | 10.28s | 1.180× | 2.10% | **PASS** |
| compositepk | 69 | 55 | 1h 25m 42s | 10.56s | 11.60s | 1.099× | 1.05% | **PASS** |

The absolute ceiling is 2.5× per ordinary workload and 2.0× for a section average. Durable autocommit writes use 10.0× and 5.0× ceilings respectively.

<details>
<summary>int workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 16.98ms | 18.14ms | 1.068× | 0.88% | PASS |
| mem_reads | `oltp_range_select` | 8.21ms | 8.50ms | 1.036× | 1.31% | PASS |
| mem_reads | `oltp_sum_range` | 7.69ms | 8.37ms | 1.088× | 0.88% | PASS |
| mem_reads | `oltp_order_range` | 2.04ms | 2.13ms | 1.045× | 1.25% | PASS |
| mem_reads | `oltp_distinct_range` | 2.68ms | 2.81ms | 1.047× | 0.95% | PASS |
| mem_reads | `oltp_index_scan` | 2.94ms | 3.60ms | 1.225× | 1.46% | PASS |
| mem_reads | `select_random_points` | 9.77ms | 9.09ms | 0.931× | 1.14% | PASS |
| mem_reads | `select_random_ranges` | 2.60ms | 2.67ms | 1.025× | 2.68% | PASS |
| mem_reads | `covering_index_scan` | 2.58ms | 2.66ms | 1.032× | 0.95% | PASS |
| mem_reads | `groupby_scan` | 22.24ms | 24.20ms | 1.088× | 0.46% | PASS |
| mem_reads | `index_join` | 4.43ms | 5.87ms | 1.326× | 0.73% | PASS |
| mem_reads | `index_join_scan` | 2.47ms | 3.71ms | 1.500× | 2.20% | PASS |
| mem_reads | `types_table_scan` | 773.58ms | 902.16ms | 1.166× | 0.24% | PASS |
| mem_reads | `table_scan` | 880.82ms | 977.51ms | 1.110× | 0.67% | PASS |
| mem_reads | `oltp_read_only` | 71.00ms | 79.18ms | 1.115× | 1.29% | PASS |
| mem_writes | `oltp_bulk_insert` | 104.97ms | 146.78ms | 1.398× | 0.45% | PASS |
| mem_writes | `oltp_insert` | 9.64ms | 17.28ms | 1.793× | 0.69% | PASS |
| mem_writes | `oltp_update_index` | 37.08ms | 75.57ms | 2.038× | 1.30% | PASS |
| mem_writes | `oltp_update_non_index` | 23.21ms | 40.11ms | 1.728× | 1.19% | PASS |
| mem_writes | `oltp_delete_insert` | 32.23ms | 53.44ms | 1.658× | 0.79% | PASS |
| mem_writes | `oltp_write_only` | 15.88ms | 30.81ms | 1.941× | 0.77% | PASS |
| mem_writes | `types_delete_insert` | 17.63ms | 27.65ms | 1.569× | 1.07% | PASS |
| mem_writes | `oltp_read_write` | 47.29ms | 74.01ms | 1.565× | 1.19% | PASS |
| file_reads | `oltp_point_select` | 39.20ms | 25.41ms | 0.648× | 0.80% | PASS |
| file_reads | `oltp_range_select` | 10.54ms | 9.38ms | 0.889× | 1.21% | PASS |
| file_reads | `oltp_sum_range` | 10.07ms | 9.28ms | 0.921× | 1.13% | PASS |
| file_reads | `oltp_order_range` | 2.31ms | 2.23ms | 0.963× | 1.54% | PASS |
| file_reads | `oltp_distinct_range` | 2.95ms | 2.90ms | 0.983× | 1.49% | PASS |
| file_reads | `oltp_index_scan` | 5.25ms | 4.47ms | 0.851× | 1.41% | PASS |
| file_reads | `select_random_points` | 12.32ms | 10.26ms | 0.832× | 1.57% | PASS |
| file_reads | `select_random_ranges` | 4.68ms | 3.28ms | 0.701× | 1.69% | PASS |
| file_reads | `covering_index_scan` | 4.81ms | 3.37ms | 0.700× | 1.04% | PASS |
| file_reads | `groupby_scan` | 22.75ms | 24.20ms | 1.064× | 0.63% | PASS |
| file_reads | `index_join` | 5.71ms | 6.39ms | 1.120× | 1.23% | PASS |
| file_reads | `index_join_scan` | 2.79ms | 3.88ms | 1.389× | 1.76% | PASS |
| file_reads | `types_table_scan` | 771.96ms | 901.69ms | 1.168× | 0.15% | PASS |
| file_reads | `table_scan` | 877.45ms | 975.80ms | 1.112× | 0.59% | PASS |
| file_reads | `oltp_read_only` | 99.53ms | 88.31ms | 0.887× | 0.52% | PASS |
| file_writes | `oltp_bulk_insert` | 112.01ms | 156.68ms | 1.399× | 0.64% | PASS |
| file_writes | `oltp_insert` | 12.66ms | 20.36ms | 1.608× | 1.64% | PASS |
| file_writes | `oltp_update_index` | 46.72ms | 85.20ms | 1.823× | 1.28% | PASS |
| file_writes | `oltp_update_non_index` | 32.86ms | 51.69ms | 1.573× | 1.06% | PASS |
| file_writes | `oltp_delete_insert` | 41.22ms | 65.13ms | 1.580× | 1.35% | PASS |
| file_writes | `oltp_write_only` | 25.35ms | 38.40ms | 1.515× | 1.66% | PASS |
| file_writes | `types_delete_insert` | 24.55ms | 31.83ms | 1.297× | 1.66% | PASS |
| file_writes | `oltp_read_write` | 55.99ms | 79.49ms | 1.420× | 0.98% | PASS |
| ac_reads | `oltp_point_select` | 23.42ms | 24.66ms | 1.053× | 0.78% | PASS |
| ac_reads | `oltp_range_select` | 8.75ms | 9.17ms | 1.047× | 1.31% | PASS |
| ac_reads | `oltp_sum_range` | 7.76ms | 8.86ms | 1.141× | 3.19% | PASS |
| ac_reads | `oltp_order_range` | 2.03ms | 2.12ms | 1.043× | 3.10% | PASS |
| ac_reads | `oltp_distinct_range` | 2.63ms | 2.77ms | 1.055× | 1.77% | PASS |
| ac_reads | `oltp_index_scan` | 3.36ms | 3.94ms | 1.174× | 2.36% | PASS |
| ac_reads | `select_random_points` | 9.18ms | 8.83ms | 0.962× | 3.34% | PASS |
| ac_reads | `select_random_ranges` | 2.60ms | 2.99ms | 1.149× | 2.83% | PASS |
| ac_reads | `covering_index_scan` | 3.29ms | 3.25ms | 0.988× | 0.59% | PASS |
| ac_reads | `groupby_scan` | 21.97ms | 24.18ms | 1.101× | 1.56% | PASS |
| ac_reads | `index_join` | 4.39ms | 5.72ms | 1.303× | 0.63% | PASS |
| ac_reads | `index_join_scan` | 2.21ms | 2.91ms | 1.321× | 1.69% | PASS |
| ac_reads | `types_table_scan` | 771.21ms | 901.81ms | 1.169× | 0.30% | PASS |
| ac_reads | `table_scan` | 875.53ms | 975.33ms | 1.114× | 0.60% | PASS |
| ac_reads | `oltp_read_only` | 78.01ms | 87.57ms | 1.123× | 1.02% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 8.29ms | 29.16ms | 3.516× | 5.37% | PASS |
| ac_writes | `oltp_insert_ac` | 9.39ms | 39.56ms | 4.211× | 3.96% | PASS |
| ac_writes | `oltp_update_index_ac` | 10.19ms | 47.42ms | 4.655× | 3.44% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 8.45ms | 35.18ms | 4.165× | 6.16% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 9.32ms | 40.38ms | 4.334× | 4.71% | PASS |
| ac_writes | `oltp_write_only_ac` | 9.31ms | 41.56ms | 4.462× | 4.06% | PASS |
| ac_writes | `types_delete_insert_ac` | 8.18ms | 34.66ms | 4.239× | 4.64% | PASS |
| ac_writes | `oltp_read_write_ac` | 11.56ms | 43.24ms | 3.741× | 4.40% | PASS |

</details>

<details>
<summary>textpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 25.26ms | 28.38ms | 1.123× | 2.61% | PASS |
| mem_reads | `oltp_range_select` | 13.39ms | 11.50ms | 0.859× | 4.20% | PASS |
| mem_reads | `oltp_sum_range` | 11.50ms | 11.34ms | 0.986× | 2.90% | PASS |
| mem_reads | `oltp_order_range` | 2.76ms | 2.64ms | 0.956× | 1.71% | PASS |
| mem_reads | `oltp_distinct_range` | 3.50ms | 3.39ms | 0.969× | 1.20% | PASS |
| mem_reads | `oltp_index_scan` | 3.87ms | 5.07ms | 1.309× | 2.91% | PASS |
| mem_reads | `select_random_points` | 15.94ms | 17.22ms | 1.080× | 2.56% | PASS |
| mem_reads | `select_random_ranges` | 3.49ms | 4.29ms | 1.231× | 1.60% | PASS |
| mem_reads | `covering_index_scan` | 4.37ms | 3.93ms | 0.900× | 9.30% | PASS |
| mem_reads | `groupby_scan` | 28.26ms | 27.82ms | 0.985× | 1.00% | PASS |
| mem_reads | `index_join` | 6.66ms | 8.25ms | 1.239× | 7.14% | PASS |
| mem_reads | `index_join_scan` | 4.86ms | 5.12ms | 1.053× | 7.80% | PASS |
| mem_reads | `types_table_scan` | 1.14s | 1.07s | 0.933× | 2.58% | PASS |
| mem_reads | `table_scan` | 1.44s | 1.15s | 0.794× | 2.44% | PASS |
| mem_reads | `oltp_read_only` | 107.99ms | 108.36ms | 1.003× | 3.04% | PASS |
| mem_writes | `oltp_bulk_insert` | 178.11ms | 278.55ms | 1.564× | 0.85% | PASS |
| mem_writes | `oltp_insert` | 18.99ms | 33.00ms | 1.737× | 2.54% | PASS |
| mem_writes | `oltp_update_index` | 70.78ms | 124.43ms | 1.758× | 2.78% | PASS |
| mem_writes | `oltp_update_non_index` | 44.39ms | 77.09ms | 1.737× | 1.72% | PASS |
| mem_writes | `oltp_delete_insert` | 46.96ms | 92.08ms | 1.961× | 2.57% | PASS |
| mem_writes | `oltp_write_only` | 27.40ms | 56.40ms | 2.058× | 2.36% | PASS |
| mem_writes | `types_delete_insert` | 28.16ms | 47.92ms | 1.702× | 1.56% | PASS |
| mem_writes | `oltp_read_write` | 76.57ms | 114.10ms | 1.490× | 2.76% | PASS |
| file_reads | `oltp_point_select` | 94.40ms | 52.02ms | 0.551× | 0.76% | PASS |
| file_reads | `oltp_range_select` | 21.47ms | 13.79ms | 0.642× | 1.55% | PASS |
| file_reads | `oltp_sum_range` | 19.14ms | 13.77ms | 0.720× | 2.32% | PASS |
| file_reads | `oltp_order_range` | 3.53ms | 2.86ms | 0.810× | 1.36% | PASS |
| file_reads | `oltp_distinct_range` | 4.32ms | 3.64ms | 0.842× | 1.16% | PASS |
| file_reads | `oltp_index_scan` | 11.22ms | 7.52ms | 0.670× | 0.92% | PASS |
| file_reads | `select_random_points` | 24.00ms | 19.93ms | 0.830× | 1.88% | PASS |
| file_reads | `select_random_ranges` | 10.67ms | 6.67ms | 0.625× | 1.15% | PASS |
| file_reads | `covering_index_scan` | 12.33ms | 6.33ms | 0.513× | 1.44% | PASS |
| file_reads | `groupby_scan` | 29.39ms | 28.21ms | 0.960× | 1.59% | PASS |
| file_reads | `index_join` | 10.74ms | 9.55ms | 0.889× | 2.09% | PASS |
| file_reads | `index_join_scan` | 5.16ms | 5.36ms | 1.037× | 2.77% | PASS |
| file_reads | `types_table_scan` | 1.13s | 1.06s | 0.937× | 2.61% | PASS |
| file_reads | `table_scan` | 1.38s | 1.14s | 0.822× | 4.31% | PASS |
| file_reads | `oltp_read_only` | 207.15ms | 139.76ms | 0.675× | 1.42% | PASS |
| file_writes | `oltp_bulk_insert` | 280.26ms | 384.62ms | 1.372× | 20.79% | PASS |
| file_writes | `oltp_insert` | 103.01ms | 74.64ms | 0.725× | 27.83% | PASS |
| file_writes | `oltp_update_index` | 246.43ms | 221.01ms | 0.897× | 9.00% | PASS |
| file_writes | `oltp_update_non_index` | 228.74ms | 154.84ms | 0.677× | 26.86% | PASS |
| file_writes | `oltp_delete_insert` | 206.75ms | 178.12ms | 0.862× | 17.09% | PASS |
| file_writes | `oltp_write_only` | 165.84ms | 126.78ms | 0.764× | 15.33% | PASS |
| file_writes | `types_delete_insert` | 115.42ms | 113.97ms | 0.987× | 15.83% | PASS |
| file_writes | `oltp_read_write` | 204.28ms | 186.46ms | 0.913× | 12.05% | PASS |
| ac_reads | `oltp_point_select` | 45.34ms | 50.98ms | 1.124× | 1.75% | PASS |
| ac_reads | `oltp_range_select` | 16.20ms | 13.81ms | 0.853× | 2.25% | PASS |
| ac_reads | `oltp_sum_range` | 14.12ms | 13.75ms | 0.974× | 2.48% | PASS |
| ac_reads | `oltp_order_range` | 3.10ms | 2.88ms | 0.927× | 1.17% | PASS |
| ac_reads | `oltp_distinct_range` | 3.84ms | 3.64ms | 0.947× | 1.13% | PASS |
| ac_reads | `oltp_index_scan` | 6.54ms | 7.46ms | 1.140× | 0.98% | PASS |
| ac_reads | `select_random_points` | 17.82ms | 19.03ms | 1.068× | 2.15% | PASS |
| ac_reads | `select_random_ranges` | 5.83ms | 6.59ms | 1.130× | 1.22% | PASS |
| ac_reads | `covering_index_scan` | 7.39ms | 6.28ms | 0.850× | 0.73% | PASS |
| ac_reads | `groupby_scan` | 28.23ms | 28.04ms | 0.993× | 1.03% | PASS |
| ac_reads | `index_join` | 8.16ms | 9.56ms | 1.172× | 2.30% | PASS |
| ac_reads | `index_join_scan` | 4.61ms | 5.19ms | 1.127× | 1.58% | PASS |
| ac_reads | `types_table_scan` | 1.11s | 1.05s | 0.946× | 3.40% | PASS |
| ac_reads | `table_scan` | 1.40s | 1.13s | 0.808× | 3.49% | PASS |
| ac_reads | `oltp_read_only` | 147.34ms | 146.22ms | 0.992× | 1.36% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 50.12ms | 94.43ms | 1.884× | 54.50% | PASS |
| ac_writes | `oltp_insert_ac` | 37.06ms | 109.41ms | 2.952× | 56.22% | PASS |
| ac_writes | `oltp_update_index_ac` | 30.66ms | 161.91ms | 5.280× | 32.06% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 33.17ms | 111.83ms | 3.371× | 73.06% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 38.48ms | 158.59ms | 4.121× | 62.69% | PASS |
| ac_writes | `oltp_write_only_ac` | 53.74ms | 183.88ms | 3.421× | 52.70% | PASS |
| ac_writes | `types_delete_insert_ac` | 39.30ms | 143.88ms | 3.661× | 65.12% | PASS |
| ac_writes | `oltp_read_write_ac` | 38.43ms | 159.99ms | 4.164× | 52.36% | PASS |

</details>

<details>
<summary>blobpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 23.42ms | 27.31ms | 1.166× | 2.81% | PASS |
| mem_reads | `oltp_range_select` | 11.01ms | 11.70ms | 1.063× | 2.09% | PASS |
| mem_reads | `oltp_sum_range` | 10.79ms | 10.98ms | 1.018× | 2.97% | PASS |
| mem_reads | `oltp_order_range` | 2.60ms | 2.79ms | 1.073× | 2.54% | PASS |
| mem_reads | `oltp_distinct_range` | 3.48ms | 3.71ms | 1.066× | 3.25% | PASS |
| mem_reads | `oltp_index_scan` | 3.86ms | 5.00ms | 1.297× | 2.47% | PASS |
| mem_reads | `select_random_points` | 15.69ms | 17.95ms | 1.145× | 1.86% | PASS |
| mem_reads | `select_random_ranges` | 3.19ms | 4.23ms | 1.325× | 2.96% | PASS |
| mem_reads | `covering_index_scan` | 3.26ms | 3.56ms | 1.093× | 3.55% | PASS |
| mem_reads | `groupby_scan` | 30.25ms | 30.29ms | 1.001× | 2.15% | PASS |
| mem_reads | `index_join` | 5.77ms | 7.76ms | 1.345× | 3.28% | PASS |
| mem_reads | `index_join_scan` | 3.62ms | 4.99ms | 1.380× | 2.62% | PASS |
| mem_reads | `types_table_scan` | 950.99ms | 1.08s | 1.139× | 1.66% | PASS |
| mem_reads | `table_scan` | 1.08s | 1.15s | 1.066× | 1.20% | PASS |
| mem_reads | `oltp_read_only` | 92.70ms | 104.88ms | 1.131× | 1.62% | PASS |
| mem_writes | `oltp_bulk_insert` | 163.13ms | 242.14ms | 1.484× | 1.35% | PASS |
| mem_writes | `oltp_insert` | 15.05ms | 29.81ms | 1.981× | 3.00% | PASS |
| mem_writes | `oltp_update_index` | 54.30ms | 107.86ms | 1.987× | 2.30% | PASS |
| mem_writes | `oltp_update_non_index` | 37.64ms | 68.73ms | 1.826× | 1.93% | PASS |
| mem_writes | `oltp_delete_insert` | 38.30ms | 82.27ms | 2.148× | 1.76% | PASS |
| mem_writes | `oltp_write_only` | 21.88ms | 49.97ms | 2.283× | 1.92% | PASS |
| mem_writes | `types_delete_insert` | 25.22ms | 45.30ms | 1.796× | 1.63% | PASS |
| mem_writes | `oltp_read_write` | 65.31ms | 111.44ms | 1.706× | 1.66% | PASS |
| file_reads | `oltp_point_select` | 51.59ms | 37.00ms | 0.717× | 1.98% | PASS |
| file_reads | `oltp_range_select` | 14.49ms | 13.09ms | 0.903× | 2.10% | PASS |
| file_reads | `oltp_sum_range` | 14.46ms | 12.51ms | 0.865× | 2.04% | PASS |
| file_reads | `oltp_order_range` | 3.05ms | 3.00ms | 0.983× | 1.71% | PASS |
| file_reads | `oltp_distinct_range` | 3.92ms | 3.91ms | 0.998× | 1.91% | PASS |
| file_reads | `oltp_index_scan` | 7.10ms | 6.28ms | 0.885× | 1.71% | PASS |
| file_reads | `select_random_points` | 19.71ms | 19.64ms | 0.996× | 1.88% | PASS |
| file_reads | `select_random_ranges` | 6.26ms | 5.34ms | 0.853× | 2.10% | PASS |
| file_reads | `covering_index_scan` | 6.57ms | 4.82ms | 0.734× | 2.70% | PASS |
| file_reads | `groupby_scan` | 31.55ms | 31.72ms | 1.005× | 1.93% | PASS |
| file_reads | `index_join` | 7.86ms | 9.19ms | 1.170× | 2.55% | PASS |
| file_reads | `index_join_scan` | 4.09ms | 5.24ms | 1.281× | 1.89% | PASS |
| file_reads | `types_table_scan` | 962.64ms | 1.09s | 1.136× | 1.10% | PASS |
| file_reads | `table_scan` | 1.11s | 1.19s | 1.068× | 1.11% | PASS |
| file_reads | `oltp_read_only` | 135.10ms | 121.84ms | 0.902× | 1.16% | PASS |
| file_writes | `oltp_bulk_insert` | 232.39ms | 333.14ms | 1.434× | 3.71% | PASS |
| file_writes | `oltp_insert` | 51.36ms | 60.05ms | 1.169× | 2.56% | PASS |
| file_writes | `oltp_update_index` | 180.79ms | 201.94ms | 1.117× | 1.64% | PASS |
| file_writes | `oltp_update_non_index` | 139.41ms | 136.37ms | 0.978× | 1.83% | PASS |
| file_writes | `oltp_delete_insert` | 148.96ms | 163.91ms | 1.100× | 2.17% | PASS |
| file_writes | `oltp_write_only` | 110.34ms | 115.46ms | 1.046× | 1.30% | PASS |
| file_writes | `types_delete_insert` | 93.58ms | 92.44ms | 0.988× | 4.68% | PASS |
| file_writes | `oltp_read_write` | 152.22ms | 174.01ms | 1.143× | 1.49% | PASS |
| ac_reads | `oltp_point_select` | 33.43ms | 36.84ms | 1.102× | 2.01% | PASS |
| ac_reads | `oltp_range_select` | 12.53ms | 13.02ms | 1.038× | 1.61% | PASS |
| ac_reads | `oltp_sum_range` | 12.63ms | 12.50ms | 0.990× | 2.52% | PASS |
| ac_reads | `oltp_order_range` | 2.89ms | 2.99ms | 1.036× | 2.53% | PASS |
| ac_reads | `oltp_distinct_range` | 3.67ms | 3.88ms | 1.057× | 3.52% | PASS |
| ac_reads | `oltp_index_scan` | 5.29ms | 6.18ms | 1.167× | 2.53% | PASS |
| ac_reads | `select_random_points` | 17.72ms | 19.65ms | 1.109× | 1.78% | PASS |
| ac_reads | `select_random_ranges` | 4.54ms | 5.38ms | 1.183× | 1.63% | PASS |
| ac_reads | `covering_index_scan` | 5.03ms | 4.92ms | 0.978× | 2.32% | PASS |
| ac_reads | `groupby_scan` | 31.38ms | 31.49ms | 1.004× | 1.90% | PASS |
| ac_reads | `index_join` | 6.97ms | 8.83ms | 1.267× | 3.44% | PASS |
| ac_reads | `index_join_scan` | 3.84ms | 5.12ms | 1.332× | 3.87% | PASS |
| ac_reads | `types_table_scan` | 955.39ms | 1.09s | 1.136× | 0.85% | PASS |
| ac_reads | `table_scan` | 1.12s | 1.19s | 1.063× | 0.85% | PASS |
| ac_reads | `oltp_read_only` | 114.21ms | 125.46ms | 1.099× | 1.19% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 26.92ms | 70.46ms | 2.617× | 5.01% | PASS |
| ac_writes | `oltp_insert_ac` | 28.67ms | 87.21ms | 3.042× | 4.90% | PASS |
| ac_writes | `oltp_update_index_ac` | 29.91ms | 93.60ms | 3.129× | 6.30% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 26.92ms | 79.13ms | 2.940× | 5.09% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 28.03ms | 87.48ms | 3.121× | 4.43% | PASS |
| ac_writes | `oltp_write_only_ac` | 28.57ms | 88.79ms | 3.108× | 4.00% | PASS |
| ac_writes | `types_delete_insert_ac` | 26.93ms | 80.37ms | 2.984× | 7.89% | PASS |
| ac_writes | `oltp_read_write_ac` | 32.20ms | 94.35ms | 2.930× | 5.95% | PASS |

</details>

<details>
<summary>compositepk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 29.52ms | 34.02ms | 1.152× | 1.09% | PASS |
| mem_reads | `oltp_range_select` | 16.92ms | 19.33ms | 1.142× | 1.93% | PASS |
| mem_reads | `oltp_sum_range` | 16.41ms | 18.39ms | 1.121× | 0.84% | PASS |
| mem_reads | `oltp_order_range` | 3.34ms | 3.65ms | 1.092× | 0.74% | PASS |
| mem_reads | `oltp_distinct_range` | 4.27ms | 4.62ms | 1.083× | 1.23% | PASS |
| mem_reads | `oltp_index_scan` | 4.20ms | 5.65ms | 1.346× | 0.97% | PASS |
| mem_reads | `select_random_points` | 25.80ms | 29.93ms | 1.160× | 1.10% | PASS |
| mem_reads | `select_random_ranges` | 6.62ms | 7.68ms | 1.159× | 1.19% | PASS |
| mem_reads | `covering_index_scan` | 3.44ms | 3.99ms | 1.158× | 1.13% | PASS |
| mem_reads | `groupby_scan` | 36.44ms | 38.40ms | 1.054× | 0.32% | PASS |
| mem_reads | `index_join` | 7.38ms | 10.40ms | 1.409× | 0.97% | PASS |
| mem_reads | `index_join_scan` | 3.64ms | 5.27ms | 1.448× | 1.78% | PASS |
| mem_reads | `types_table_scan` | 1.17s | 1.23s | 1.047× | 0.61% | PASS |
| mem_reads | `table_scan` | 1.42s | 1.34s | 0.945× | 0.33% | PASS |
| mem_reads | `oltp_read_only` | 137.07ms | 151.62ms | 1.106× | 0.48% | PASS |
| mem_writes | `oltp_bulk_insert` | 196.71ms | 284.95ms | 1.449× | 0.53% | PASS |
| mem_writes | `oltp_insert` | 16.31ms | 31.17ms | 1.911× | 0.71% | PASS |
| mem_writes | `oltp_update_index` | 60.96ms | 114.39ms | 1.876× | 0.80% | PASS |
| mem_writes | `oltp_update_non_index` | 43.46ms | 76.25ms | 1.754× | 1.22% | PASS |
| mem_writes | `oltp_delete_insert` | 43.52ms | 88.83ms | 2.041× | 0.96% | PASS |
| mem_writes | `oltp_write_only` | 23.39ms | 53.69ms | 2.296× | 0.64% | PASS |
| mem_writes | `types_delete_insert` | 27.52ms | 48.45ms | 1.761× | 1.08% | PASS |
| mem_writes | `oltp_read_write` | 91.17ms | 136.08ms | 1.493× | 2.13% | PASS |
| file_reads | `oltp_point_select` | 59.60ms | 43.28ms | 0.726× | 0.74% | PASS |
| file_reads | `oltp_range_select` | 20.98ms | 20.40ms | 0.972× | 0.97% | PASS |
| file_reads | `oltp_sum_range` | 20.93ms | 19.69ms | 0.941× | 1.14% | PASS |
| file_reads | `oltp_order_range` | 3.82ms | 3.82ms | 1.000× | 1.12% | PASS |
| file_reads | `oltp_distinct_range` | 4.78ms | 4.84ms | 1.012× | 0.86% | PASS |
| file_reads | `oltp_index_scan` | 7.71ms | 6.82ms | 0.886× | 1.22% | PASS |
| file_reads | `select_random_points` | 30.60ms | 32.01ms | 1.046× | 1.05% | PASS |
| file_reads | `select_random_ranges` | 10.10ms | 8.82ms | 0.874× | 0.96% | PASS |
| file_reads | `covering_index_scan` | 6.83ms | 5.07ms | 0.743× | 0.95% | PASS |
| file_reads | `groupby_scan` | 37.04ms | 38.44ms | 1.038× | 0.31% | PASS |
| file_reads | `index_join` | 9.54ms | 11.17ms | 1.171× | 0.99% | PASS |
| file_reads | `index_join_scan` | 4.11ms | 5.57ms | 1.356× | 1.41% | PASS |
| file_reads | `types_table_scan` | 1.18s | 1.23s | 1.041× | 0.62% | PASS |
| file_reads | `table_scan` | 1.42s | 1.34s | 0.946× | 0.35% | PASS |
| file_reads | `oltp_read_only` | 180.76ms | 164.60ms | 0.911× | 0.55% | PASS |
| file_writes | `oltp_bulk_insert` | 243.88ms | 350.69ms | 1.438× | 2.76% | PASS |
| file_writes | `oltp_insert` | 30.30ms | 48.94ms | 1.615× | 1.36% | PASS |
| file_writes | `oltp_update_index` | 162.20ms | 189.04ms | 1.165× | 2.53% | PASS |
| file_writes | `oltp_update_non_index` | 130.65ms | 129.40ms | 0.990× | 3.81% | PASS |
| file_writes | `oltp_delete_insert` | 131.18ms | 150.20ms | 1.145× | 3.84% | PASS |
| file_writes | `oltp_write_only` | 91.37ms | 99.77ms | 1.092× | 3.07% | PASS |
| file_writes | `types_delete_insert` | 90.30ms | 84.90ms | 0.940× | 4.03% | PASS |
| file_writes | `oltp_read_write` | 161.37ms | 185.36ms | 1.149× | 3.46% | PASS |
| ac_reads | `oltp_point_select` | 38.21ms | 42.75ms | 1.119× | 0.90% | PASS |
| ac_reads | `oltp_range_select` | 18.57ms | 20.34ms | 1.095× | 0.60% | PASS |
| ac_reads | `oltp_sum_range` | 17.81ms | 19.47ms | 1.093× | 0.73% | PASS |
| ac_reads | `oltp_order_range` | 3.54ms | 3.79ms | 1.068× | 1.04% | PASS |
| ac_reads | `oltp_distinct_range` | 4.45ms | 4.77ms | 1.072× | 1.34% | PASS |
| ac_reads | `oltp_index_scan` | 5.53ms | 6.66ms | 1.206× | 1.24% | PASS |
| ac_reads | `select_random_points` | 27.18ms | 31.06ms | 1.143× | 0.92% | PASS |
| ac_reads | `select_random_ranges` | 7.77ms | 8.64ms | 1.113× | 0.93% | PASS |
| ac_reads | `covering_index_scan` | 4.66ms | 4.97ms | 1.067× | 1.03% | PASS |
| ac_reads | `groupby_scan` | 36.29ms | 38.05ms | 1.049× | 0.70% | PASS |
| ac_reads | `index_join` | 8.31ms | 10.93ms | 1.316× | 0.80% | PASS |
| ac_reads | `index_join_scan` | 3.89ms | 5.43ms | 1.396× | 1.54% | PASS |
| ac_reads | `types_table_scan` | 1.14s | 1.21s | 1.067× | 1.59% | PASS |
| ac_reads | `table_scan` | 1.40s | 1.33s | 0.947× | 0.52% | PASS |
| ac_reads | `oltp_read_only` | 148.73ms | 163.18ms | 1.097× | 0.97% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 30.62ms | 80.74ms | 2.637× | 4.69% | PASS |
| ac_writes | `oltp_insert_ac` | 33.12ms | 98.21ms | 2.965× | 3.40% | PASS |
| ac_writes | `oltp_update_index_ac` | 34.17ms | 106.69ms | 3.122× | 3.20% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 30.72ms | 89.77ms | 2.922× | 4.07% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 32.76ms | 100.78ms | 3.076× | 3.76% | PASS |
| ac_writes | `oltp_write_only_ac` | 32.74ms | 101.47ms | 3.099× | 3.47% | PASS |
| ac_writes | `types_delete_insert_ac` | 30.04ms | 96.67ms | 3.218× | 4.66% | PASS |
| ac_writes | `oltp_read_write_ac` | 37.45ms | 110.29ms | 2.945× | 4.12% | PASS |

</details>

## Version-control latency

Wall time: 1m 46s. Samples per benchmark: 101.

| Benchmark | Median | Ceiling | Ceiling used | MAD | Result |
|---|---:|---:|---:|---:|---|
| `status_clean_many_tables` | 58.80ms | 200.00ms | 29.4% | 0.87% | PASS |
| `status_dirty_many_tables` | 61.34ms | 200.00ms | 30.7% | 0.91% | PASS |
| `diff_regular_working_one_table` | 55.26ms | 150.00ms | 36.8% | 0.92% | PASS |
| `diff_regular_working_many_tables` | 65.85ms | 200.00ms | 32.9% | 0.85% | PASS |
| `diff_stat_working_many_tables` | 65.95ms | 200.00ms | 33.0% | 0.79% | PASS |
| `diff_schema_working_many_tables` | 66.38ms | 200.00ms | 33.2% | 0.80% | PASS |
| `branch_list_many_branches` | 15.75ms | 100.00ms | 15.8% | 1.49% | PASS |
| `branch_create_delete` | 24.59ms | 100.00ms | 24.6% | 1.11% | PASS |
| `checkout_branch_clean` | 86.00ms | 200.00ms | 43.0% | 0.48% | PASS |
| `merge_data_no_conflicts` | 30.96ms | 150.00ms | 20.6% | 1.21% | PASS |
| `merge_schema_no_conflicts` | 16.26ms | 100.00ms | 16.3% | 1.18% | PASS |
| `merge_data_conflicts` | 70.82ms | 250.00ms | 28.3% | 0.70% | PASS |
| `merge_data_conflicts_with_resolve` | 70.68ms | 250.00ms | 28.3% | 0.72% | PASS |

Version-control ceiling result: **PASS**.

## Reproducing

The workload definitions live in `test/sysbench_compare*.sh` and `test/vc_perf_ceiling.sh`. The nightly workflow retains the complete raw samples and generated reports as Actions artifacts for 30 days.
