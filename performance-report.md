# DoltLite Performance Report

> Nightly result: **PASS**
>
> Generated: 2027-01-01 19:15 UTC
>
> Commit: [`c741ef549a0c986248e405c3eee0625ff3b55613`](https://github.com/dolthub/doltlite/commit/c741ef549a0c986248e405c3eee0625ff3b55613)
>
> Runner: ubuntu26 20261220.41.1
>
> [GitHub Actions run](https://github.com/mannyrivera2010/doltlite/actions/runs/53174640592)

This report compares optimized DoltLite against stock SQLite on the same GitHub-hosted runner. Baseline and candidate execution order alternates on each repetition. Reported timings are medians; MAD is the median absolute deviation and describes run-to-run noise.

## SQL workload summary

| Key shape | Workloads | Samples/workload | Wall time | SQLite median total | DoltLite median total | Ratio | Median paired-ratio MAD | Result |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| int | 69 | 55 | 1h 9m 24s | 8.55s | 10.39s | 1.216× | 1.39% | **PASS** |
| textpk | 69 | 55 | 1h 33m 13s | 10.16s | 11.99s | 1.180× | 1.95% | **PASS** |
| blobpk | 69 | 55 | 1h 32m 29s | 9.65s | 11.13s | 1.154× | 3.29% | **PASS** |
| compositepk | 69 | 55 | 1h 27m 21s | 10.23s | 11.87s | 1.160× | 1.28% | **PASS** |

The absolute ceiling is 2.5× per ordinary workload and 2.0× for a section average. Durable autocommit writes use 10.0× and 5.0× ceilings respectively.

<details>
<summary>int workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 21.59ms | 23.48ms | 1.088× | 0.94% | PASS |
| mem_reads | `oltp_range_select` | 9.37ms | 11.13ms | 1.188× | 1.27% | PASS |
| mem_reads | `oltp_sum_range` | 8.89ms | 10.70ms | 1.204× | 1.37% | PASS |
| mem_reads | `oltp_order_range` | 2.43ms | 2.69ms | 1.108× | 1.87% | PASS |
| mem_reads | `oltp_distinct_range` | 3.28ms | 3.64ms | 1.111× | 1.04% | PASS |
| mem_reads | `oltp_index_scan` | 3.51ms | 4.25ms | 1.213× | 1.49% | PASS |
| mem_reads | `select_random_points` | 10.72ms | 10.51ms | 0.981× | 1.53% | PASS |
| mem_reads | `select_random_ranges` | 2.89ms | 3.28ms | 1.134× | 1.53% | PASS |
| mem_reads | `covering_index_scan` | 3.33ms | 3.40ms | 1.022× | 2.07% | PASS |
| mem_reads | `groupby_scan` | 30.04ms | 32.50ms | 1.082× | 0.77% | PASS |
| mem_reads | `index_join` | 5.25ms | 6.94ms | 1.322× | 0.96% | PASS |
| mem_reads | `index_join_scan` | 2.83ms | 4.01ms | 1.420× | 0.88% | PASS |
| mem_reads | `types_table_scan` | 978.20ms | 1.16s | 1.188× | 0.35% | PASS |
| mem_reads | `table_scan` | 1.12s | 1.28s | 1.137× | 0.34% | PASS |
| mem_reads | `oltp_read_only` | 91.43ms | 106.39ms | 1.164× | 0.64% | PASS |
| mem_writes | `oltp_bulk_insert` | 140.28ms | 196.43ms | 1.400× | 0.53% | PASS |
| mem_writes | `oltp_insert` | 12.59ms | 22.72ms | 1.805× | 1.00% | PASS |
| mem_writes | `oltp_update_index` | 43.80ms | 89.56ms | 2.045× | 0.84% | PASS |
| mem_writes | `oltp_update_non_index` | 28.72ms | 50.57ms | 1.761× | 1.24% | PASS |
| mem_writes | `oltp_delete_insert` | 38.16ms | 65.56ms | 1.718× | 1.21% | PASS |
| mem_writes | `oltp_write_only` | 18.17ms | 37.95ms | 2.088× | 1.23% | PASS |
| mem_writes | `types_delete_insert` | 21.12ms | 34.77ms | 1.646× | 1.21% | PASS |
| mem_writes | `oltp_read_write` | 55.23ms | 90.52ms | 1.639× | 0.99% | PASS |
| file_reads | `oltp_point_select` | 49.10ms | 32.13ms | 0.655× | 0.66% | PASS |
| file_reads | `oltp_range_select` | 12.40ms | 12.15ms | 0.980× | 1.52% | PASS |
| file_reads | `oltp_sum_range` | 11.91ms | 11.76ms | 0.988× | 1.24% | PASS |
| file_reads | `oltp_order_range` | 2.83ms | 2.90ms | 1.023× | 1.97% | PASS |
| file_reads | `oltp_distinct_range` | 3.70ms | 3.82ms | 1.032× | 1.78% | PASS |
| file_reads | `oltp_index_scan` | 6.49ms | 5.38ms | 0.829× | 1.84% | PASS |
| file_reads | `select_random_points` | 13.99ms | 11.67ms | 0.834× | 1.89% | PASS |
| file_reads | `select_random_ranges` | 5.80ms | 4.25ms | 0.733× | 1.83% | PASS |
| file_reads | `covering_index_scan` | 6.33ms | 4.44ms | 0.701× | 2.12% | PASS |
| file_reads | `groupby_scan` | 30.03ms | 32.42ms | 1.080× | 0.91% | PASS |
| file_reads | `index_join` | 7.10ms | 7.88ms | 1.111× | 2.03% | PASS |
| file_reads | `index_join_scan` | 3.29ms | 4.30ms | 1.307× | 2.05% | PASS |
| file_reads | `types_table_scan` | 987.21ms | 1.18s | 1.195× | 0.36% | PASS |
| file_reads | `table_scan` | 1.12s | 1.28s | 1.143× | 0.23% | PASS |
| file_reads | `oltp_read_only` | 131.28ms | 118.17ms | 0.900× | 0.65% | PASS |
| file_writes | `oltp_bulk_insert` | 190.12ms | 255.62ms | 1.345× | 1.50% | PASS |
| file_writes | `oltp_insert` | 26.83ms | 39.60ms | 1.476× | 1.50% | PASS |
| file_writes | `oltp_update_index` | 147.32ms | 161.87ms | 1.099× | 0.70% | PASS |
| file_writes | `oltp_update_non_index` | 120.45ms | 109.78ms | 0.911× | 0.77% | PASS |
| file_writes | `oltp_delete_insert` | 129.09ms | 131.96ms | 1.022× | 1.18% | PASS |
| file_writes | `oltp_write_only` | 95.62ms | 89.56ms | 0.937× | 1.62% | PASS |
| file_writes | `types_delete_insert` | 82.07ms | 75.97ms | 0.926× | 7.96% | PASS |
| file_writes | `oltp_read_write` | 132.67ms | 141.74ms | 1.068× | 1.36% | PASS |
| ac_reads | `oltp_point_select` | 31.14ms | 32.63ms | 1.048× | 1.04% | PASS |
| ac_reads | `oltp_range_select` | 10.82ms | 12.34ms | 1.140× | 1.18% | PASS |
| ac_reads | `oltp_sum_range` | 10.44ms | 11.98ms | 1.147× | 1.39% | PASS |
| ac_reads | `oltp_order_range` | 2.65ms | 2.92ms | 1.104× | 2.37% | PASS |
| ac_reads | `oltp_distinct_range` | 3.56ms | 3.88ms | 1.089× | 2.61% | PASS |
| ac_reads | `oltp_index_scan` | 4.84ms | 5.58ms | 1.153× | 2.34% | PASS |
| ac_reads | `select_random_points` | 12.62ms | 11.94ms | 0.946× | 2.48% | PASS |
| ac_reads | `select_random_ranges` | 4.10ms | 4.34ms | 1.058× | 1.76% | PASS |
| ac_reads | `covering_index_scan` | 4.51ms | 4.58ms | 1.016× | 2.85% | PASS |
| ac_reads | `groupby_scan` | 30.59ms | 32.99ms | 1.078× | 0.77% | PASS |
| ac_reads | `index_join` | 6.24ms | 8.03ms | 1.287× | 1.60% | PASS |
| ac_reads | `index_join_scan` | 3.19ms | 4.33ms | 1.360× | 2.17% | PASS |
| ac_reads | `types_table_scan` | 990.17ms | 1.18s | 1.194× | 0.28% | PASS |
| ac_reads | `table_scan` | 1.13s | 1.29s | 1.141× | 0.23% | PASS |
| ac_reads | `oltp_read_only` | 105.03ms | 119.75ms | 1.140× | 0.61% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 27.13ms | 72.66ms | 2.678× | 3.48% | PASS |
| ac_writes | `oltp_insert_ac` | 29.12ms | 88.40ms | 3.036× | 5.95% | PASS |
| ac_writes | `oltp_update_index_ac` | 30.40ms | 101.24ms | 3.330× | 3.91% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 27.55ms | 80.59ms | 2.926× | 2.97% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 28.56ms | 91.88ms | 3.217× | 3.53% | PASS |
| ac_writes | `oltp_write_only_ac` | 28.66ms | 89.28ms | 3.115× | 3.42% | PASS |
| ac_writes | `types_delete_insert_ac` | 26.89ms | 83.83ms | 3.117× | 5.33% | PASS |
| ac_writes | `oltp_read_write_ac` | 32.48ms | 98.40ms | 3.029× | 4.14% | PASS |

</details>

<details>
<summary>textpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 30.05ms | 36.83ms | 1.226× | 1.30% | PASS |
| mem_reads | `oltp_range_select` | 14.63ms | 14.03ms | 0.959× | 1.95% | PASS |
| mem_reads | `oltp_sum_range` | 13.12ms | 14.17ms | 1.080× | 1.61% | PASS |
| mem_reads | `oltp_order_range` | 3.11ms | 3.25ms | 1.045× | 1.10% | PASS |
| mem_reads | `oltp_distinct_range` | 4.10ms | 4.39ms | 1.070× | 0.94% | PASS |
| mem_reads | `oltp_index_scan` | 4.83ms | 6.37ms | 1.317× | 1.86% | PASS |
| mem_reads | `select_random_points` | 19.81ms | 21.48ms | 1.084× | 2.00% | PASS |
| mem_reads | `select_random_ranges` | 4.11ms | 5.22ms | 1.271× | 1.48% | PASS |
| mem_reads | `covering_index_scan` | 5.41ms | 4.75ms | 0.878× | 4.74% | PASS |
| mem_reads | `groupby_scan` | 34.14ms | 37.12ms | 1.087× | 1.79% | PASS |
| mem_reads | `index_join` | 7.03ms | 9.30ms | 1.324× | 1.87% | PASS |
| mem_reads | `index_join_scan` | 4.88ms | 5.32ms | 1.090× | 1.99% | PASS |
| mem_reads | `types_table_scan` | 1.08s | 1.28s | 1.190× | 1.26% | PASS |
| mem_reads | `table_scan` | 1.23s | 1.36s | 1.108× | 1.66% | PASS |
| mem_reads | `oltp_read_only` | 122.62ms | 137.62ms | 1.122× | 1.49% | PASS |
| mem_writes | `oltp_bulk_insert` | 227.42ms | 357.33ms | 1.571× | 0.94% | PASS |
| mem_writes | `oltp_insert` | 21.17ms | 40.12ms | 1.895× | 1.29% | PASS |
| mem_writes | `oltp_update_index` | 73.31ms | 139.19ms | 1.899× | 1.95% | PASS |
| mem_writes | `oltp_update_non_index` | 49.62ms | 90.22ms | 1.818× | 1.46% | PASS |
| mem_writes | `oltp_delete_insert` | 51.23ms | 107.67ms | 2.102× | 1.96% | PASS |
| mem_writes | `oltp_write_only` | 29.61ms | 64.83ms | 2.190× | 1.58% | PASS |
| mem_writes | `types_delete_insert` | 34.25ms | 60.14ms | 1.756× | 1.50% | PASS |
| mem_writes | `oltp_read_write` | 92.28ms | 145.19ms | 1.573× | 1.87% | PASS |
| file_reads | `oltp_point_select` | 99.14ms | 61.97ms | 0.625× | 1.04% | PASS |
| file_reads | `oltp_range_select` | 22.06ms | 16.93ms | 0.768× | 1.70% | PASS |
| file_reads | `oltp_sum_range` | 20.21ms | 16.91ms | 0.837× | 1.70% | PASS |
| file_reads | `oltp_order_range` | 4.04ms | 3.56ms | 0.881× | 1.72% | PASS |
| file_reads | `oltp_distinct_range` | 5.04ms | 4.68ms | 0.928× | 1.36% | PASS |
| file_reads | `oltp_index_scan` | 11.90ms | 8.93ms | 0.750× | 2.14% | PASS |
| file_reads | `select_random_points` | 26.82ms | 24.54ms | 0.915× | 1.99% | PASS |
| file_reads | `select_random_ranges` | 11.00ms | 7.66ms | 0.696× | 0.97% | PASS |
| file_reads | `covering_index_scan` | 12.90ms | 7.32ms | 0.567× | 2.93% | PASS |
| file_reads | `groupby_scan` | 35.28ms | 36.76ms | 1.042× | 2.43% | PASS |
| file_reads | `index_join` | 12.01ms | 11.47ms | 0.955× | 3.59% | PASS |
| file_reads | `index_join_scan` | 5.95ms | 5.89ms | 0.990× | 3.91% | PASS |
| file_reads | `types_table_scan` | 1.19s | 1.31s | 1.107× | 4.91% | PASS |
| file_reads | `table_scan` | 1.43s | 1.38s | 0.964× | 4.33% | PASS |
| file_reads | `oltp_read_only` | 230.85ms | 177.37ms | 0.768× | 1.41% | PASS |
| file_writes | `oltp_bulk_insert` | 245.37ms | 392.12ms | 1.598× | 1.26% | PASS |
| file_writes | `oltp_insert` | 50.85ms | 54.86ms | 1.079× | 20.74% | PASS |
| file_writes | `oltp_update_index` | 121.31ms | 179.93ms | 1.483× | 1.92% | PASS |
| file_writes | `oltp_update_non_index` | 99.20ms | 120.56ms | 1.215× | 11.52% | PASS |
| file_writes | `oltp_delete_insert` | 93.86ms | 140.53ms | 1.497× | 2.21% | PASS |
| file_writes | `oltp_write_only` | 88.08ms | 92.24ms | 1.047× | 12.65% | PASS |
| file_writes | `types_delete_insert` | 58.12ms | 79.34ms | 1.365× | 1.82% | PASS |
| file_writes | `oltp_read_write` | 149.66ms | 172.69ms | 1.154× | 8.24% | PASS |
| ac_reads | `oltp_point_select` | 53.05ms | 62.35ms | 1.175× | 1.18% | PASS |
| ac_reads | `oltp_range_select` | 17.76ms | 17.15ms | 0.966× | 2.44% | PASS |
| ac_reads | `oltp_sum_range` | 15.69ms | 17.19ms | 1.096× | 1.98% | PASS |
| ac_reads | `oltp_order_range` | 3.53ms | 3.57ms | 1.012× | 1.29% | PASS |
| ac_reads | `oltp_distinct_range` | 4.57ms | 4.70ms | 1.030× | 1.43% | PASS |
| ac_reads | `oltp_index_scan` | 7.51ms | 9.14ms | 1.218× | 1.48% | PASS |
| ac_reads | `select_random_points` | 22.02ms | 24.90ms | 1.131× | 3.50% | PASS |
| ac_reads | `select_random_ranges` | 6.46ms | 7.78ms | 1.204× | 1.50% | PASS |
| ac_reads | `covering_index_scan` | 8.13ms | 7.29ms | 0.896× | 3.86% | PASS |
| ac_reads | `groupby_scan` | 34.24ms | 37.31ms | 1.090× | 2.41% | PASS |
| ac_reads | `index_join` | 9.13ms | 11.64ms | 1.275× | 3.64% | PASS |
| ac_reads | `index_join_scan` | 5.29ms | 6.23ms | 1.178× | 3.10% | PASS |
| ac_reads | `types_table_scan` | 1.10s | 1.29s | 1.170× | 1.99% | PASS |
| ac_reads | `table_scan` | 1.33s | 1.37s | 1.026× | 2.16% | PASS |
| ac_reads | `oltp_read_only` | 160.41ms | 175.79ms | 1.096× | 1.06% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 21.69ms | 67.60ms | 3.117× | 5.69% | PASS |
| ac_writes | `oltp_insert_ac` | 25.47ms | 81.43ms | 3.198× | 5.84% | PASS |
| ac_writes | `oltp_update_index_ac` | 28.95ms | 101.37ms | 3.501× | 7.16% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 23.35ms | 79.04ms | 3.385× | 8.40% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 25.10ms | 90.59ms | 3.609× | 5.40% | PASS |
| ac_writes | `oltp_write_only_ac` | 25.26ms | 91.53ms | 3.623× | 7.27% | PASS |
| ac_writes | `types_delete_insert_ac` | 22.61ms | 81.73ms | 3.614× | 7.22% | PASS |
| ac_writes | `oltp_read_write_ac` | 31.75ms | 97.36ms | 3.066× | 5.70% | PASS |

</details>

<details>
<summary>blobpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 27.34ms | 31.57ms | 1.155× | 1.87% | PASS |
| mem_reads | `oltp_range_select` | 12.68ms | 12.51ms | 0.987× | 3.60% | PASS |
| mem_reads | `oltp_sum_range` | 11.40ms | 12.62ms | 1.107× | 3.29% | PASS |
| mem_reads | `oltp_order_range` | 2.96ms | 3.08ms | 1.041× | 2.13% | PASS |
| mem_reads | `oltp_distinct_range` | 3.82ms | 3.90ms | 1.020× | 2.21% | PASS |
| mem_reads | `oltp_index_scan` | 4.19ms | 5.43ms | 1.295× | 2.44% | PASS |
| mem_reads | `select_random_points` | 16.10ms | 18.36ms | 1.140× | 2.73% | PASS |
| mem_reads | `select_random_ranges` | 3.96ms | 4.94ms | 1.247× | 1.60% | PASS |
| mem_reads | `covering_index_scan` | 4.17ms | 4.18ms | 1.003× | 2.85% | PASS |
| mem_reads | `groupby_scan` | 31.44ms | 32.04ms | 1.019× | 2.18% | PASS |
| mem_reads | `index_join` | 6.33ms | 8.38ms | 1.324× | 2.54% | PASS |
| mem_reads | `index_join_scan` | 4.12ms | 5.33ms | 1.293× | 4.34% | PASS |
| mem_reads | `types_table_scan` | 1.04s | 1.16s | 1.112× | 1.60% | PASS |
| mem_reads | `table_scan` | 1.19s | 1.24s | 1.045× | 1.69% | PASS |
| mem_reads | `oltp_read_only` | 110.54ms | 121.34ms | 1.098× | 2.07% | PASS |
| mem_writes | `oltp_bulk_insert` | 218.53ms | 319.69ms | 1.463× | 1.66% | PASS |
| mem_writes | `oltp_insert` | 18.25ms | 37.72ms | 2.068× | 2.92% | PASS |
| mem_writes | `oltp_update_index` | 66.06ms | 131.46ms | 1.990× | 2.35% | PASS |
| mem_writes | `oltp_update_non_index` | 47.18ms | 83.48ms | 1.769× | 2.42% | PASS |
| mem_writes | `oltp_delete_insert` | 46.19ms | 98.19ms | 2.126× | 1.94% | PASS |
| mem_writes | `oltp_write_only` | 25.62ms | 57.06ms | 2.227× | 2.41% | PASS |
| mem_writes | `types_delete_insert` | 27.99ms | 48.16ms | 1.721× | 2.40% | PASS |
| mem_writes | `oltp_read_write` | 78.67ms | 135.03ms | 1.717× | 2.47% | PASS |
| file_reads | `oltp_point_select` | 104.79ms | 57.30ms | 0.547× | 2.37% | PASS |
| file_reads | `oltp_range_select` | 22.42ms | 16.65ms | 0.743× | 7.96% | PASS |
| file_reads | `oltp_sum_range` | 20.85ms | 15.87ms | 0.761× | 5.20% | PASS |
| file_reads | `oltp_order_range` | 3.99ms | 3.41ms | 0.854× | 8.99% | PASS |
| file_reads | `oltp_distinct_range` | 4.77ms | 4.29ms | 0.899× | 7.44% | PASS |
| file_reads | `oltp_index_scan` | 12.23ms | 8.43ms | 0.689× | 4.58% | PASS |
| file_reads | `select_random_points` | 25.03ms | 21.29ms | 0.851× | 3.26% | PASS |
| file_reads | `select_random_ranges` | 12.11ms | 7.69ms | 0.635× | 3.01% | PASS |
| file_reads | `covering_index_scan` | 13.69ms | 7.37ms | 0.538× | 3.58% | PASS |
| file_reads | `groupby_scan` | 33.54ms | 34.17ms | 1.019× | 3.69% | PASS |
| file_reads | `index_join` | 11.27ms | 10.71ms | 0.950× | 4.33% | PASS |
| file_reads | `index_join_scan` | 5.30ms | 6.30ms | 1.189× | 5.79% | PASS |
| file_reads | `types_table_scan` | 1.05s | 1.16s | 1.109× | 1.39% | PASS |
| file_reads | `table_scan` | 1.25s | 1.26s | 1.011× | 2.36% | PASS |
| file_reads | `oltp_read_only` | 221.66ms | 157.69ms | 0.711× | 1.64% | PASS |
| file_writes | `oltp_bulk_insert` | 254.37ms | 374.43ms | 1.472× | 4.48% | PASS |
| file_writes | `oltp_insert` | 48.96ms | 66.89ms | 1.366× | 4.02% | PASS |
| file_writes | `oltp_update_index` | 186.22ms | 218.58ms | 1.174× | 3.33% | PASS |
| file_writes | `oltp_update_non_index` | 147.20ms | 157.94ms | 1.073× | 5.27% | PASS |
| file_writes | `oltp_delete_insert` | 147.93ms | 169.90ms | 1.149× | 5.11% | PASS |
| file_writes | `oltp_write_only` | 100.65ms | 118.27ms | 1.175× | 5.74% | PASS |
| file_writes | `types_delete_insert` | 98.62ms | 95.03ms | 0.964× | 8.82% | PASS |
| file_writes | `oltp_read_write` | 158.18ms | 179.25ms | 1.133× | 3.66% | PASS |
| ac_reads | `oltp_point_select` | 50.47ms | 56.66ms | 1.123× | 1.94% | PASS |
| ac_reads | `oltp_range_select` | 16.89ms | 16.11ms | 0.954× | 7.40% | PASS |
| ac_reads | `oltp_sum_range` | 14.40ms | 14.99ms | 1.041× | 6.69% | PASS |
| ac_reads | `oltp_order_range` | 3.41ms | 3.31ms | 0.970× | 7.90% | PASS |
| ac_reads | `oltp_distinct_range` | 4.24ms | 4.29ms | 1.012× | 5.98% | PASS |
| ac_reads | `oltp_index_scan` | 7.46ms | 8.48ms | 1.137× | 4.02% | PASS |
| ac_reads | `select_random_points` | 19.84ms | 21.39ms | 1.078× | 2.32% | PASS |
| ac_reads | `select_random_ranges` | 7.04ms | 7.99ms | 1.134× | 1.30% | PASS |
| ac_reads | `covering_index_scan` | 7.09ms | 6.75ms | 0.953× | 4.67% | PASS |
| ac_reads | `groupby_scan` | 27.87ms | 27.92ms | 1.002× | 1.57% | PASS |
| ac_reads | `index_join` | 7.80ms | 9.72ms | 1.246× | 4.48% | PASS |
| ac_reads | `index_join_scan` | 4.25ms | 5.28ms | 1.244× | 2.24% | PASS |
| ac_reads | `types_table_scan` | 990.86ms | 1.12s | 1.135× | 3.09% | PASS |
| ac_reads | `table_scan` | 1.22s | 1.28s | 1.053× | 2.19% | PASS |
| ac_reads | `oltp_read_only` | 150.00ms | 160.98ms | 1.073× | 2.33% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 21.07ms | 58.62ms | 2.782× | 6.33% | PASS |
| ac_writes | `oltp_insert_ac` | 25.31ms | 82.80ms | 3.272× | 12.29% | PASS |
| ac_writes | `oltp_update_index_ac` | 26.91ms | 92.48ms | 3.437× | 6.74% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 20.48ms | 73.87ms | 3.606× | 9.39% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 24.59ms | 91.12ms | 3.706× | 19.80% | PASS |
| ac_writes | `oltp_write_only_ac` | 24.97ms | 85.31ms | 3.416× | 11.34% | PASS |
| ac_writes | `types_delete_insert_ac` | 18.60ms | 73.29ms | 3.940× | 7.58% | PASS |
| ac_writes | `oltp_read_write_ac` | 28.72ms | 96.35ms | 3.355× | 12.47% | PASS |

</details>

<details>
<summary>compositepk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 33.61ms | 37.18ms | 1.106× | 1.67% | PASS |
| mem_reads | `oltp_range_select` | 19.60ms | 20.04ms | 1.022× | 1.84% | PASS |
| mem_reads | `oltp_sum_range` | 17.33ms | 19.51ms | 1.126× | 1.45% | PASS |
| mem_reads | `oltp_order_range` | 3.66ms | 3.81ms | 1.040× | 0.81% | PASS |
| mem_reads | `oltp_distinct_range` | 4.70ms | 4.87ms | 1.038× | 1.24% | PASS |
| mem_reads | `oltp_index_scan` | 4.67ms | 5.73ms | 1.226× | 1.64% | PASS |
| mem_reads | `select_random_points` | 26.59ms | 29.50ms | 1.109× | 1.62% | PASS |
| mem_reads | `select_random_ranges` | 7.48ms | 8.19ms | 1.095× | 1.08% | PASS |
| mem_reads | `covering_index_scan` | 4.31ms | 4.20ms | 0.976× | 2.27% | PASS |
| mem_reads | `groupby_scan` | 38.27ms | 39.65ms | 1.036× | 0.81% | PASS |
| mem_reads | `index_join` | 8.04ms | 10.17ms | 1.266× | 1.61% | PASS |
| mem_reads | `index_join_scan` | 4.26ms | 5.75ms | 1.352× | 2.77% | PASS |
| mem_reads | `types_table_scan` | 1.14s | 1.27s | 1.117× | 0.65% | PASS |
| mem_reads | `table_scan` | 1.34s | 1.37s | 1.030× | 1.59% | PASS |
| mem_reads | `oltp_read_only` | 150.03ms | 159.98ms | 1.066× | 0.79% | PASS |
| mem_writes | `oltp_bulk_insert` | 242.26ms | 350.38ms | 1.446× | 0.64% | PASS |
| mem_writes | `oltp_insert` | 19.05ms | 38.23ms | 2.007× | 0.47% | PASS |
| mem_writes | `oltp_update_index` | 69.34ms | 125.33ms | 1.808× | 1.24% | PASS |
| mem_writes | `oltp_update_non_index` | 52.85ms | 89.28ms | 1.689× | 1.10% | PASS |
| mem_writes | `oltp_delete_insert` | 50.77ms | 102.92ms | 2.027× | 1.27% | PASS |
| mem_writes | `oltp_write_only` | 27.61ms | 64.32ms | 2.330× | 1.13% | PASS |
| mem_writes | `types_delete_insert` | 33.37ms | 57.14ms | 1.712× | 0.93% | PASS |
| mem_writes | `oltp_read_write` | 99.69ms | 153.98ms | 1.545× | 1.26% | PASS |
| file_reads | `oltp_point_select` | 121.37ms | 67.03ms | 0.552× | 0.56% | PASS |
| file_reads | `oltp_range_select` | 28.97ms | 23.46ms | 0.810× | 1.87% | PASS |
| file_reads | `oltp_sum_range` | 26.34ms | 22.82ms | 0.866× | 1.37% | PASS |
| file_reads | `oltp_order_range` | 4.58ms | 4.18ms | 0.914× | 1.61% | PASS |
| file_reads | `oltp_distinct_range` | 5.60ms | 5.27ms | 0.940× | 1.31% | PASS |
| file_reads | `oltp_index_scan` | 13.48ms | 9.11ms | 0.676× | 1.17% | PASS |
| file_reads | `select_random_points` | 35.40ms | 32.57ms | 0.920× | 1.34% | PASS |
| file_reads | `select_random_ranges` | 16.29ms | 11.42ms | 0.701× | 1.51% | PASS |
| file_reads | `covering_index_scan` | 13.24ms | 7.58ms | 0.572× | 0.91% | PASS |
| file_reads | `groupby_scan` | 39.31ms | 40.88ms | 1.040× | 1.19% | PASS |
| file_reads | `index_join` | 12.87ms | 12.43ms | 0.966× | 1.57% | PASS |
| file_reads | `index_join_scan` | 5.25ms | 6.13ms | 1.167× | 2.07% | PASS |
| file_reads | `types_table_scan` | 1.13s | 1.27s | 1.118× | 0.65% | PASS |
| file_reads | `table_scan` | 1.33s | 1.37s | 1.033× | 1.50% | PASS |
| file_reads | `oltp_read_only` | 277.20ms | 205.15ms | 0.740× | 0.71% | PASS |
| file_writes | `oltp_bulk_insert` | 258.06ms | 373.24ms | 1.446× | 0.78% | PASS |
| file_writes | `oltp_insert` | 25.61ms | 48.87ms | 1.909× | 0.95% | PASS |
| file_writes | `oltp_update_index` | 101.11ms | 155.57ms | 1.539× | 1.40% | PASS |
| file_writes | `oltp_update_non_index` | 79.10ms | 111.64ms | 1.411× | 1.18% | PASS |
| file_writes | `oltp_delete_insert` | 77.84ms | 127.99ms | 1.644× | 1.13% | PASS |
| file_writes | `oltp_write_only` | 51.14ms | 85.89ms | 1.679× | 1.35% | PASS |
| file_writes | `types_delete_insert` | 50.73ms | 71.01ms | 1.400× | 1.28% | PASS |
| file_writes | `oltp_read_write` | 125.75ms | 175.71ms | 1.397× | 1.07% | PASS |
| ac_reads | `oltp_point_select` | 60.47ms | 66.92ms | 1.107× | 0.75% | PASS |
| ac_reads | `oltp_range_select` | 22.93ms | 23.36ms | 1.019× | 1.79% | PASS |
| ac_reads | `oltp_sum_range` | 20.53ms | 22.82ms | 1.111× | 1.15% | PASS |
| ac_reads | `oltp_order_range` | 4.13ms | 4.20ms | 1.017× | 1.32% | PASS |
| ac_reads | `oltp_distinct_range` | 5.12ms | 5.27ms | 1.029× | 0.71% | PASS |
| ac_reads | `oltp_index_scan` | 7.85ms | 9.14ms | 1.165× | 1.37% | PASS |
| ac_reads | `select_random_points` | 29.94ms | 32.62ms | 1.090× | 1.31% | PASS |
| ac_reads | `select_random_ranges` | 10.40ms | 11.43ms | 1.099× | 1.11% | PASS |
| ac_reads | `covering_index_scan` | 7.45ms | 7.58ms | 1.017× | 1.22% | PASS |
| ac_reads | `groupby_scan` | 38.78ms | 40.97ms | 1.056× | 0.65% | PASS |
| ac_reads | `index_join` | 10.00ms | 12.55ms | 1.255× | 1.28% | PASS |
| ac_reads | `index_join_scan` | 4.70ms | 6.15ms | 1.308× | 1.55% | PASS |
| ac_reads | `types_table_scan` | 1.13s | 1.26s | 1.115× | 0.65% | PASS |
| ac_reads | `table_scan` | 1.32s | 1.37s | 1.036× | 0.78% | PASS |
| ac_reads | `oltp_read_only` | 191.88ms | 205.76ms | 1.072× | 0.84% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 15.45ms | 52.68ms | 3.410× | 4.03% | PASS |
| ac_writes | `oltp_insert_ac` | 17.82ms | 73.82ms | 4.144× | 4.28% | PASS |
| ac_writes | `oltp_update_index_ac` | 19.65ms | 86.26ms | 4.389× | 4.18% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 16.92ms | 64.86ms | 3.833× | 4.85% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 17.68ms | 76.49ms | 4.327× | 4.89% | PASS |
| ac_writes | `oltp_write_only_ac` | 18.37ms | 75.68ms | 4.121× | 4.49% | PASS |
| ac_writes | `types_delete_insert_ac` | 14.95ms | 63.73ms | 4.262× | 5.06% | PASS |
| ac_writes | `oltp_read_write_ac` | 24.79ms | 84.27ms | 3.399× | 3.96% | PASS |

</details>

## Version-control latency

Wall time: 2m 6s. Samples per benchmark: 101.

| Benchmark | Median | Ceiling | Ceiling used | MAD | Result |
|---|---:|---:|---:|---:|---|
| `status_clean_many_tables` | 78.59ms | 200.00ms | 39.3% | 0.72% | PASS |
| `status_dirty_many_tables` | 81.43ms | 200.00ms | 40.7% | 0.42% | PASS |
| `diff_regular_working_one_table` | 74.16ms | 150.00ms | 49.4% | 0.51% | PASS |
| `diff_regular_working_many_tables` | 86.86ms | 200.00ms | 43.4% | 0.42% | PASS |
| `diff_stat_working_many_tables` | 86.79ms | 200.00ms | 43.4% | 0.46% | PASS |
| `diff_schema_working_many_tables` | 87.22ms | 200.00ms | 43.6% | 0.46% | PASS |
| `branch_list_many_branches` | 18.88ms | 100.00ms | 18.9% | 1.45% | PASS |
| `branch_create_delete` | 21.02ms | 100.00ms | 21.0% | 1.70% | PASS |
| `checkout_branch_clean` | 50.96ms | 200.00ms | 25.5% | 1.10% | PASS |
| `merge_data_no_conflicts` | 25.27ms | 150.00ms | 16.8% | 1.84% | PASS |
| `merge_schema_no_conflicts` | 17.74ms | 100.00ms | 17.7% | 1.32% | PASS |
| `merge_data_conflicts` | 110.22ms | 250.00ms | 44.1% | 0.56% | PASS |
| `merge_data_conflicts_with_resolve` | 110.64ms | 250.00ms | 44.3% | 0.38% | PASS |

Version-control ceiling result: **PASS**.

## Reproducing

The workload definitions live in `test/sysbench_compare*.sh` and `test/vc_perf_ceiling.sh`. The nightly workflow retains the complete raw samples and generated reports as Actions artifacts for 30 days.
