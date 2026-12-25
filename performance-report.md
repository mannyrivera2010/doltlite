# DoltLite Performance Report

> Nightly result: **FAIL**
>
> Generated: 2026-12-25 18:17 UTC
>
> Commit: [`c741ef549a0c986248e405c3eee0625ff3b55613`](https://github.com/dolthub/doltlite/commit/c741ef549a0c986248e405c3eee0625ff3b55613)
>
> Runner: ubuntu26 20261214.36.1
>
> [GitHub Actions run](https://github.com/mannyrivera2010/doltlite/actions/runs/51816750054)

This report compares optimized DoltLite against stock SQLite on the same GitHub-hosted runner. Baseline and candidate execution order alternates on each repetition. Reported timings are medians; MAD is the median absolute deviation and describes run-to-run noise.

## SQL workload summary

| Key shape | Workloads | Samples/workload | Wall time | SQLite median total | DoltLite median total | Ratio | Median paired-ratio MAD | Result |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| int | 69 | 55 | 53m 46s | 6.65s | 7.90s | 1.187× | 3.07% | **PASS** |
| textpk | 69 | 55 | 1h 27m 47s | 9.66s | 9.97s | 1.032× | 2.11% | **PASS** |
| blobpk | 69 | 55 | 1h 7m 22s | 6.75s | 7.65s | 1.134× | 2.85% | **FAIL** |
| compositepk | 69 | 55 | 1h 21m 26s | 9.59s | 10.15s | 1.058× | 1.96% | **PASS** |

The absolute ceiling is 2.5× per ordinary workload and 2.0× for a section average. Durable autocommit writes use 10.0× and 5.0× ceilings respectively.

<details>
<summary>int workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 17.15ms | 18.18ms | 1.060× | 2.34% | PASS |
| mem_reads | `oltp_range_select` | 8.00ms | 8.58ms | 1.072× | 3.41% | PASS |
| mem_reads | `oltp_sum_range` | 7.23ms | 8.04ms | 1.112× | 2.24% | PASS |
| mem_reads | `oltp_order_range` | 1.96ms | 2.05ms | 1.044× | 3.88% | PASS |
| mem_reads | `oltp_distinct_range` | 2.64ms | 2.75ms | 1.042× | 2.29% | PASS |
| mem_reads | `oltp_index_scan` | 2.92ms | 3.56ms | 1.219× | 2.62% | PASS |
| mem_reads | `select_random_points` | 9.75ms | 9.19ms | 0.942× | 3.50% | PASS |
| mem_reads | `select_random_ranges` | 2.50ms | 2.58ms | 1.031× | 2.73% | PASS |
| mem_reads | `covering_index_scan` | 2.44ms | 2.56ms | 1.046× | 1.51% | PASS |
| mem_reads | `groupby_scan` | 21.36ms | 23.32ms | 1.092× | 1.32% | PASS |
| mem_reads | `index_join` | 4.28ms | 5.67ms | 1.326× | 2.07% | PASS |
| mem_reads | `index_join_scan` | 2.40ms | 3.71ms | 1.543× | 3.28% | PASS |
| mem_reads | `types_table_scan` | 755.89ms | 868.13ms | 1.148× | 2.05% | PASS |
| mem_reads | `table_scan` | 864.94ms | 958.02ms | 1.108× | 1.81% | PASS |
| mem_reads | `oltp_read_only` | 69.85ms | 77.18ms | 1.105× | 1.86% | PASS |
| mem_writes | `oltp_bulk_insert` | 101.81ms | 144.83ms | 1.423× | 1.55% | PASS |
| mem_writes | `oltp_insert` | 9.53ms | 17.66ms | 1.854× | 1.92% | PASS |
| mem_writes | `oltp_update_index` | 36.03ms | 74.45ms | 2.066× | 1.41% | PASS |
| mem_writes | `oltp_update_non_index` | 23.66ms | 40.24ms | 1.701× | 3.20% | PASS |
| mem_writes | `oltp_delete_insert` | 31.84ms | 54.20ms | 1.702× | 2.14% | PASS |
| mem_writes | `oltp_write_only` | 15.69ms | 30.32ms | 1.932× | 2.70% | PASS |
| mem_writes | `types_delete_insert` | 17.37ms | 26.96ms | 1.552× | 2.93% | PASS |
| mem_writes | `oltp_read_write` | 43.80ms | 70.17ms | 1.602× | 2.18% | PASS |
| file_reads | `oltp_point_select` | 37.13ms | 24.15ms | 0.650× | 1.73% | PASS |
| file_reads | `oltp_range_select` | 10.47ms | 9.08ms | 0.867× | 2.50% | PASS |
| file_reads | `oltp_sum_range` | 9.83ms | 9.06ms | 0.921× | 3.24% | PASS |
| file_reads | `oltp_order_range` | 2.18ms | 2.16ms | 0.993× | 3.78% | PASS |
| file_reads | `oltp_distinct_range` | 2.86ms | 2.83ms | 0.992× | 2.31% | PASS |
| file_reads | `oltp_index_scan` | 5.20ms | 4.43ms | 0.851× | 3.32% | PASS |
| file_reads | `select_random_points` | 12.60ms | 10.27ms | 0.815× | 2.32% | PASS |
| file_reads | `select_random_ranges` | 4.86ms | 3.38ms | 0.696× | 3.32% | PASS |
| file_reads | `covering_index_scan` | 4.81ms | 3.66ms | 0.761× | 4.54% | PASS |
| file_reads | `groupby_scan` | 22.10ms | 23.59ms | 1.067× | 2.62% | PASS |
| file_reads | `index_join` | 5.86ms | 6.66ms | 1.137× | 3.68% | PASS |
| file_reads | `index_join_scan` | 2.84ms | 3.83ms | 1.348× | 4.38% | PASS |
| file_reads | `types_table_scan` | 757.66ms | 878.43ms | 1.159× | 2.10% | PASS |
| file_reads | `table_scan` | 875.65ms | 960.28ms | 1.097× | 2.27% | PASS |
| file_reads | `oltp_read_only` | 101.00ms | 87.45ms | 0.866× | 2.57% | PASS |
| file_writes | `oltp_bulk_insert` | 139.84ms | 195.82ms | 1.400× | 3.58% | PASS |
| file_writes | `oltp_insert` | 19.86ms | 28.55ms | 1.438× | 1.18% | PASS |
| file_writes | `oltp_update_index` | 120.98ms | 128.67ms | 1.064× | 3.07% | PASS |
| file_writes | `oltp_update_non_index` | 91.92ms | 79.21ms | 0.862× | 3.80% | PASS |
| file_writes | `oltp_delete_insert` | 100.85ms | 108.35ms | 1.074× | 3.23% | PASS |
| file_writes | `oltp_write_only` | 71.67ms | 68.96ms | 0.962× | 5.86% | PASS |
| file_writes | `types_delete_insert` | 60.49ms | 49.93ms | 0.825× | 2.40% | PASS |
| file_writes | `oltp_read_write` | 101.72ms | 108.97ms | 1.071× | 4.71% | PASS |
| ac_reads | `oltp_point_select` | 23.87ms | 24.87ms | 1.042× | 2.72% | PASS |
| ac_reads | `oltp_range_select` | 9.51ms | 9.58ms | 1.008× | 3.57% | PASS |
| ac_reads | `oltp_sum_range` | 9.24ms | 9.86ms | 1.068× | 1.85% | PASS |
| ac_reads | `oltp_order_range` | 2.20ms | 2.34ms | 1.063× | 2.64% | PASS |
| ac_reads | `oltp_distinct_range` | 2.82ms | 2.93ms | 1.041× | 3.61% | PASS |
| ac_reads | `oltp_index_scan` | 3.78ms | 4.31ms | 1.140× | 4.82% | PASS |
| ac_reads | `select_random_points` | 10.85ms | 10.16ms | 0.936× | 3.57% | PASS |
| ac_reads | `select_random_ranges` | 3.35ms | 3.34ms | 0.995× | 5.10% | PASS |
| ac_reads | `covering_index_scan` | 3.42ms | 3.58ms | 1.046× | 4.95% | PASS |
| ac_reads | `groupby_scan` | 21.51ms | 23.04ms | 1.071× | 1.72% | PASS |
| ac_reads | `index_join` | 5.03ms | 6.32ms | 1.258× | 3.07% | PASS |
| ac_reads | `index_join_scan` | 2.71ms | 3.86ms | 1.424× | 7.14% | PASS |
| ac_reads | `types_table_scan` | 766.91ms | 885.40ms | 1.154× | 2.23% | PASS |
| ac_reads | `table_scan` | 884.13ms | 980.28ms | 1.109× | 1.65% | PASS |
| ac_reads | `oltp_read_only` | 81.57ms | 88.47ms | 1.085× | 3.14% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 24.32ms | 62.17ms | 2.556× | 4.34% | PASS |
| ac_writes | `oltp_insert_ac` | 26.06ms | 71.22ms | 2.733× | 3.31% | PASS |
| ac_writes | `oltp_update_index_ac` | 27.00ms | 80.04ms | 2.964× | 3.49% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 24.56ms | 67.91ms | 2.764× | 4.68% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 25.68ms | 75.50ms | 2.940× | 4.36% | PASS |
| ac_writes | `oltp_write_only_ac` | 26.04ms | 74.83ms | 2.873× | 4.06% | PASS |
| ac_writes | `types_delete_insert_ac` | 24.28ms | 76.57ms | 3.153× | 3.66% | PASS |
| ac_writes | `oltp_read_write_ac` | 28.53ms | 81.37ms | 2.852× | 3.08% | PASS |

</details>

<details>
<summary>textpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 24.50ms | 27.58ms | 1.126× | 2.54% | PASS |
| mem_reads | `oltp_range_select` | 12.45ms | 10.98ms | 0.882× | 2.38% | PASS |
| mem_reads | `oltp_sum_range` | 10.76ms | 10.88ms | 1.012× | 3.10% | PASS |
| mem_reads | `oltp_order_range` | 2.67ms | 2.57ms | 0.965× | 1.77% | PASS |
| mem_reads | `oltp_distinct_range` | 3.40ms | 3.35ms | 0.987× | 1.22% | PASS |
| mem_reads | `oltp_index_scan` | 3.71ms | 4.76ms | 1.284× | 2.42% | PASS |
| mem_reads | `select_random_points` | 14.72ms | 16.15ms | 1.097× | 2.11% | PASS |
| mem_reads | `select_random_ranges` | 3.49ms | 4.21ms | 1.207× | 1.82% | PASS |
| mem_reads | `covering_index_scan` | 3.76ms | 3.62ms | 0.963× | 4.15% | PASS |
| mem_reads | `groupby_scan` | 28.04ms | 27.59ms | 0.984× | 1.14% | PASS |
| mem_reads | `index_join` | 5.70ms | 7.58ms | 1.329× | 2.78% | PASS |
| mem_reads | `index_join_scan` | 4.18ms | 4.70ms | 1.123× | 2.87% | PASS |
| mem_reads | `types_table_scan` | 979.93ms | 1.01s | 1.031× | 3.89% | PASS |
| mem_reads | `table_scan` | 1.41s | 1.13s | 0.805× | 2.41% | PASS |
| mem_reads | `oltp_read_only` | 100.88ms | 103.63ms | 1.027× | 2.19% | PASS |
| mem_writes | `oltp_bulk_insert` | 180.24ms | 269.02ms | 1.493× | 0.76% | PASS |
| mem_writes | `oltp_insert` | 17.87ms | 32.07ms | 1.795× | 1.49% | PASS |
| mem_writes | `oltp_update_index` | 60.78ms | 114.58ms | 1.885× | 2.30% | PASS |
| mem_writes | `oltp_update_non_index` | 42.03ms | 73.22ms | 1.742× | 2.47% | PASS |
| mem_writes | `oltp_delete_insert` | 43.78ms | 87.88ms | 2.007× | 1.42% | PASS |
| mem_writes | `oltp_write_only` | 25.37ms | 54.02ms | 2.129× | 2.11% | PASS |
| mem_writes | `types_delete_insert` | 28.00ms | 46.99ms | 1.678× | 1.71% | PASS |
| mem_writes | `oltp_read_write` | 73.97ms | 110.98ms | 1.500× | 2.62% | PASS |
| file_reads | `oltp_point_select` | 92.82ms | 50.60ms | 0.545× | 1.33% | PASS |
| file_reads | `oltp_range_select` | 20.34ms | 13.49ms | 0.663× | 2.02% | PASS |
| file_reads | `oltp_sum_range` | 18.16ms | 13.32ms | 0.733× | 1.16% | PASS |
| file_reads | `oltp_order_range` | 3.50ms | 2.84ms | 0.813× | 1.17% | PASS |
| file_reads | `oltp_distinct_range` | 4.31ms | 3.62ms | 0.840× | 0.79% | PASS |
| file_reads | `oltp_index_scan` | 11.08ms | 7.38ms | 0.666× | 0.84% | PASS |
| file_reads | `select_random_points` | 22.42ms | 18.86ms | 0.841× | 1.60% | PASS |
| file_reads | `select_random_ranges` | 10.48ms | 6.58ms | 0.628× | 0.68% | PASS |
| file_reads | `covering_index_scan` | 12.16ms | 6.25ms | 0.514× | 0.76% | PASS |
| file_reads | `groupby_scan` | 28.93ms | 27.97ms | 0.967× | 1.09% | PASS |
| file_reads | `index_join` | 10.60ms | 9.45ms | 0.891× | 1.66% | PASS |
| file_reads | `index_join_scan` | 5.16ms | 5.39ms | 1.044× | 2.66% | PASS |
| file_reads | `types_table_scan` | 975.15ms | 1.01s | 1.041× | 2.29% | PASS |
| file_reads | `table_scan` | 1.27s | 1.10s | 0.873× | 3.08% | PASS |
| file_reads | `oltp_read_only` | 201.91ms | 137.00ms | 0.679× | 1.66% | PASS |
| file_writes | `oltp_bulk_insert` | 243.76ms | 363.11ms | 1.490× | 3.64% | PASS |
| file_writes | `oltp_insert` | 74.49ms | 64.30ms | 0.863× | 3.22% | PASS |
| file_writes | `oltp_update_index` | 221.26ms | 218.08ms | 0.986× | 3.24% | PASS |
| file_writes | `oltp_update_non_index` | 160.36ms | 149.76ms | 0.934× | 2.24% | PASS |
| file_writes | `oltp_delete_insert` | 182.33ms | 173.06ms | 0.949× | 2.20% | PASS |
| file_writes | `oltp_write_only` | 135.57ms | 122.08ms | 0.900× | 3.26% | PASS |
| file_writes | `types_delete_insert` | 108.23ms | 99.59ms | 0.920× | 4.22% | PASS |
| file_writes | `oltp_read_write` | 185.31ms | 179.35ms | 0.968× | 2.44% | PASS |
| ac_reads | `oltp_point_select` | 45.20ms | 50.71ms | 1.122× | 1.11% | PASS |
| ac_reads | `oltp_range_select` | 15.26ms | 13.43ms | 0.880× | 2.50% | PASS |
| ac_reads | `oltp_sum_range` | 13.38ms | 13.34ms | 0.997× | 1.15% | PASS |
| ac_reads | `oltp_order_range` | 3.09ms | 2.84ms | 0.919× | 1.03% | PASS |
| ac_reads | `oltp_distinct_range` | 3.83ms | 3.63ms | 0.950× | 1.13% | PASS |
| ac_reads | `oltp_index_scan` | 6.49ms | 7.35ms | 1.134× | 0.99% | PASS |
| ac_reads | `select_random_points` | 17.89ms | 18.90ms | 1.057× | 1.59% | PASS |
| ac_reads | `select_random_ranges` | 5.77ms | 6.58ms | 1.140× | 0.58% | PASS |
| ac_reads | `covering_index_scan` | 7.37ms | 6.25ms | 0.849× | 1.22% | PASS |
| ac_reads | `groupby_scan` | 28.28ms | 27.91ms | 0.987× | 0.91% | PASS |
| ac_reads | `index_join` | 8.03ms | 9.22ms | 1.149× | 0.98% | PASS |
| ac_reads | `index_join_scan` | 4.56ms | 5.13ms | 1.127× | 1.00% | PASS |
| ac_reads | `types_table_scan` | 926.41ms | 997.25ms | 1.076× | 1.11% | PASS |
| ac_reads | `table_scan` | 1.19s | 1.08s | 0.909× | 2.10% | PASS |
| ac_reads | `oltp_read_only` | 129.88ms | 136.00ms | 1.047× | 1.32% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 19.14ms | 63.50ms | 3.317× | 15.54% | PASS |
| ac_writes | `oltp_insert_ac` | 23.94ms | 80.94ms | 3.381× | 18.05% | PASS |
| ac_writes | `oltp_update_index_ac` | 25.34ms | 89.09ms | 3.515× | 17.83% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 20.24ms | 73.67ms | 3.641× | 20.86% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 23.39ms | 84.26ms | 3.602× | 23.14% | PASS |
| ac_writes | `oltp_write_only_ac` | 22.10ms | 82.58ms | 3.737× | 14.15% | PASS |
| ac_writes | `types_delete_insert_ac` | 18.42ms | 72.72ms | 3.947× | 10.37% | PASS |
| ac_writes | `oltp_read_write_ac` | 26.78ms | 87.58ms | 3.270× | 12.15% | PASS |

</details>

<details>
<summary>blobpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 20.25ms | 22.38ms | 1.105× | 3.01% | PASS |
| mem_reads | `oltp_range_select` | 8.78ms | 8.61ms | 0.981× | 3.01% | PASS |
| mem_reads | `oltp_sum_range` | 8.48ms | 8.48ms | 1.000× | 2.50% | PASS |
| mem_reads | `oltp_order_range` | 1.92ms | 1.95ms | 1.011× | 2.70% | PASS |
| mem_reads | `oltp_distinct_range` | 2.41ms | 2.38ms | 0.990× | 2.02% | PASS |
| mem_reads | `oltp_index_scan` | 2.76ms | 3.66ms | 1.326× | 3.75% | PASS |
| mem_reads | `select_random_points` | 11.62ms | 13.03ms | 1.121× | 5.00% | PASS |
| mem_reads | `select_random_ranges` | 2.70ms | 3.26ms | 1.210× | 4.11% | PASS |
| mem_reads | `covering_index_scan` | 2.35ms | 2.70ms | 1.147× | 2.89% | PASS |
| mem_reads | `groupby_scan` | 20.23ms | 20.13ms | 0.995× | 1.48% | PASS |
| mem_reads | `index_join` | 4.28ms | 5.74ms | 1.342× | 5.00% | PASS |
| mem_reads | `index_join_scan` | 3.22ms | 4.38ms | 1.362× | 5.57% | PASS |
| mem_reads | `types_table_scan` | 687.39ms | 735.28ms | 1.070× | 0.96% | PASS |
| mem_reads | `table_scan` | 793.70ms | 834.12ms | 1.051× | 1.80% | PASS |
| mem_reads | `oltp_read_only` | 66.94ms | 71.37ms | 1.066× | 3.07% | PASS |
| mem_writes | `oltp_bulk_insert` | 134.65ms | 202.16ms | 1.501× | 1.28% | PASS |
| mem_writes | `oltp_insert` | 11.55ms | 25.34ms | 2.194× | 1.31% | PASS |
| mem_writes | `oltp_update_index` | 41.47ms | 88.54ms | 2.135× | 1.74% | PASS |
| mem_writes | `oltp_update_non_index` | 32.59ms | 60.64ms | 1.861× | 2.52% | PASS |
| mem_writes | `oltp_delete_insert` | 30.96ms | 71.94ms | 2.323× | 2.10% | PASS |
| mem_writes | `oltp_write_only` | 18.57ms | 46.02ms | 2.478× | 1.77% | PASS |
| mem_writes | `types_delete_insert` | 21.79ms | 39.83ms | 1.828× | 2.47% | PASS |
| mem_writes | `oltp_read_write` | 50.16ms | 86.91ms | 1.733× | 2.51% | PASS |
| file_reads | `oltp_point_select` | 73.81ms | 41.13ms | 0.557× | 1.39% | PASS |
| file_reads | `oltp_range_select` | 14.32ms | 10.25ms | 0.716× | 2.63% | PASS |
| file_reads | `oltp_sum_range` | 14.18ms | 10.38ms | 0.732× | 2.05% | PASS |
| file_reads | `oltp_order_range` | 2.65ms | 2.27ms | 0.855× | 1.30% | PASS |
| file_reads | `oltp_distinct_range` | 3.34ms | 2.87ms | 0.859× | 1.29% | PASS |
| file_reads | `oltp_index_scan` | 9.37ms | 6.48ms | 0.692× | 1.22% | PASS |
| file_reads | `select_random_points` | 18.17ms | 15.07ms | 0.829× | 2.31% | PASS |
| file_reads | `select_random_ranges` | 8.38ms | 5.40ms | 0.644× | 1.62% | PASS |
| file_reads | `covering_index_scan` | 9.10ms | 5.20ms | 0.571× | 2.43% | PASS |
| file_reads | `groupby_scan` | 21.57ms | 21.11ms | 0.979× | 1.30% | PASS |
| file_reads | `index_join` | 8.25ms | 7.50ms | 0.909× | 3.43% | PASS |
| file_reads | `index_join_scan` | 3.86ms | 4.39ms | 1.138× | 3.09% | PASS |
| file_reads | `types_table_scan` | 708.34ms | 744.96ms | 1.052× | 2.69% | PASS |
| file_reads | `table_scan` | 870.45ms | 867.32ms | 0.996× | 4.73% | PASS |
| file_reads | `oltp_read_only` | 152.57ms | 104.08ms | 0.682× | 2.86% | PASS |
| file_writes | `oltp_bulk_insert` | 189.71ms | 286.17ms | 1.508× | 5.82% | PASS |
| file_writes | `oltp_insert` | 31.54ms | 49.89ms | 1.582× | 5.80% | PASS |
| file_writes | `oltp_update_index` | 168.19ms | 185.64ms | 1.104× | 2.85% | PASS |
| file_writes | `oltp_update_non_index` | 130.63ms | 128.50ms | 0.984× | 4.58% | PASS |
| file_writes | `oltp_delete_insert` | 134.58ms | 145.33ms | 1.080× | 4.58% | PASS |
| file_writes | `oltp_write_only` | 100.17ms | 103.33ms | 1.032× | 4.39% | PASS |
| file_writes | `types_delete_insert` | 89.75ms | 80.53ms | 0.897× | 6.47% | PASS |
| file_writes | `oltp_read_write` | 130.51ms | 138.75ms | 1.063× | 3.26% | PASS |
| ac_reads | `oltp_point_select` | 36.92ms | 40.14ms | 1.087× | 1.59% | PASS |
| ac_reads | `oltp_range_select` | 10.70ms | 10.21ms | 0.954× | 3.85% | PASS |
| ac_reads | `oltp_sum_range` | 10.81ms | 10.51ms | 0.973× | 3.68% | PASS |
| ac_reads | `oltp_order_range` | 2.40ms | 2.33ms | 0.968× | 2.01% | PASS |
| ac_reads | `oltp_distinct_range` | 2.95ms | 2.81ms | 0.953× | 1.94% | PASS |
| ac_reads | `oltp_index_scan` | 5.56ms | 6.29ms | 1.131× | 1.73% | PASS |
| ac_reads | `select_random_points` | 14.77ms | 15.19ms | 1.029× | 3.84% | PASS |
| ac_reads | `select_random_ranges` | 4.92ms | 5.41ms | 1.098× | 1.68% | PASS |
| ac_reads | `covering_index_scan` | 4.80ms | 4.83ms | 1.007× | 4.45% | PASS |
| ac_reads | `groupby_scan` | 20.64ms | 20.42ms | 0.989× | 2.17% | PASS |
| ac_reads | `index_join` | 5.81ms | 7.03ms | 1.210× | 3.06% | PASS |
| ac_reads | `index_join_scan` | 3.47ms | 4.37ms | 1.259× | 3.83% | PASS |
| ac_reads | `types_table_scan` | 686.50ms | 740.29ms | 1.078× | 2.06% | PASS |
| ac_reads | `table_scan` | 781.49ms | 817.72ms | 1.046× | 1.37% | PASS |
| ac_reads | `oltp_read_only` | 91.59ms | 96.15ms | 1.050× | 2.45% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 21.73ms | 52.75ms | 2.428× | 4.82% | PASS |
| ac_writes | `oltp_insert_ac` | 25.89ms | 70.72ms | 2.732× | 6.55% | PASS |
| ac_writes | `oltp_update_index_ac` | 27.64ms | 79.81ms | 2.887× | 5.22% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 21.29ms | 61.10ms | 2.870× | 5.83% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 24.68ms | 70.61ms | 2.861× | 7.80% | PASS |
| ac_writes | `oltp_write_only_ac` | 24.79ms | 70.34ms | 2.837× | 6.26% | PASS |
| ac_writes | `types_delete_insert_ac` | 19.26ms | 61.41ms | 3.189× | 7.30% | PASS |
| ac_writes | `oltp_read_write_ac` | 26.86ms | 73.42ms | 2.733× | 4.21% | PASS |

</details>

<details>
<summary>compositepk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 29.97ms | 32.46ms | 1.083× | 1.31% | PASS |
| mem_reads | `oltp_range_select` | 17.87ms | 16.69ms | 0.934× | 1.44% | PASS |
| mem_reads | `oltp_sum_range` | 15.24ms | 16.13ms | 1.059× | 0.95% | PASS |
| mem_reads | `oltp_order_range` | 3.10ms | 3.07ms | 0.991× | 0.91% | PASS |
| mem_reads | `oltp_distinct_range` | 3.92ms | 3.88ms | 0.990× | 0.90% | PASS |
| mem_reads | `oltp_index_scan` | 4.03ms | 4.94ms | 1.227× | 2.94% | PASS |
| mem_reads | `select_random_points` | 23.21ms | 24.41ms | 1.052× | 2.36% | PASS |
| mem_reads | `select_random_ranges` | 6.32ms | 6.73ms | 1.065× | 1.48% | PASS |
| mem_reads | `covering_index_scan` | 3.44ms | 3.61ms | 1.048× | 3.21% | PASS |
| mem_reads | `groupby_scan` | 30.68ms | 31.15ms | 1.015× | 0.84% | PASS |
| mem_reads | `index_join` | 6.58ms | 8.60ms | 1.306× | 2.25% | PASS |
| mem_reads | `index_join_scan` | 3.73ms | 4.87ms | 1.307× | 2.18% | PASS |
| mem_reads | `types_table_scan` | 985.82ms | 1.02s | 1.039× | 2.32% | PASS |
| mem_reads | `table_scan` | 1.23s | 1.12s | 0.908× | 1.44% | PASS |
| mem_reads | `oltp_read_only` | 127.24ms | 128.54ms | 1.010× | 1.93% | PASS |
| mem_writes | `oltp_bulk_insert` | 188.79ms | 270.55ms | 1.433× | 0.98% | PASS |
| mem_writes | `oltp_insert` | 15.14ms | 29.36ms | 1.939× | 1.25% | PASS |
| mem_writes | `oltp_update_index` | 57.12ms | 99.18ms | 1.736× | 2.80% | PASS |
| mem_writes | `oltp_update_non_index` | 42.93ms | 69.03ms | 1.608× | 1.96% | PASS |
| mem_writes | `oltp_delete_insert` | 42.95ms | 81.30ms | 1.893× | 1.89% | PASS |
| mem_writes | `oltp_write_only` | 24.42ms | 52.62ms | 2.155× | 2.27% | PASS |
| mem_writes | `types_delete_insert` | 28.64ms | 46.14ms | 1.611× | 0.91% | PASS |
| mem_writes | `oltp_read_write` | 88.70ms | 125.40ms | 1.414× | 2.04% | PASS |
| file_reads | `oltp_point_select` | 96.56ms | 53.17ms | 0.551× | 0.88% | PASS |
| file_reads | `oltp_range_select` | 24.58ms | 18.44ms | 0.750× | 1.61% | PASS |
| file_reads | `oltp_sum_range` | 22.45ms | 18.16ms | 0.809× | 1.39% | PASS |
| file_reads | `oltp_order_range` | 3.83ms | 3.30ms | 0.861× | 0.97% | PASS |
| file_reads | `oltp_distinct_range` | 4.68ms | 4.14ms | 0.884× | 1.27% | PASS |
| file_reads | `oltp_index_scan` | 11.40ms | 7.49ms | 0.657× | 1.99% | PASS |
| file_reads | `select_random_points` | 31.92ms | 27.55ms | 0.863× | 3.08% | PASS |
| file_reads | `select_random_ranges` | 13.39ms | 9.04ms | 0.675× | 1.37% | PASS |
| file_reads | `covering_index_scan` | 10.99ms | 6.12ms | 0.557× | 1.29% | PASS |
| file_reads | `groupby_scan` | 31.58ms | 32.26ms | 1.022× | 0.79% | PASS |
| file_reads | `index_join` | 10.81ms | 10.25ms | 0.948× | 2.82% | PASS |
| file_reads | `index_join_scan` | 4.46ms | 5.21ms | 1.166× | 5.31% | PASS |
| file_reads | `types_table_scan` | 989.07ms | 1.03s | 1.038× | 1.68% | PASS |
| file_reads | `table_scan` | 1.26s | 1.13s | 0.891× | 1.49% | PASS |
| file_reads | `oltp_read_only` | 226.27ms | 162.52ms | 0.718× | 1.44% | PASS |
| file_writes | `oltp_bulk_insert` | 245.97ms | 337.57ms | 1.372× | 7.00% | PASS |
| file_writes | `oltp_insert` | 29.33ms | 50.06ms | 1.707× | 19.88% | PASS |
| file_writes | `oltp_update_index` | 161.23ms | 173.97ms | 1.079× | 5.69% | PASS |
| file_writes | `oltp_update_non_index` | 136.13ms | 128.68ms | 0.945× | 4.58% | PASS |
| file_writes | `oltp_delete_insert` | 137.17ms | 144.16ms | 1.051× | 16.88% | PASS |
| file_writes | `oltp_write_only` | 98.30ms | 108.29ms | 1.102× | 7.79% | PASS |
| file_writes | `types_delete_insert` | 86.22ms | 87.19ms | 1.011× | 8.75% | PASS |
| file_writes | `oltp_read_write` | 156.42ms | 177.46ms | 1.134× | 2.99% | PASS |
| ac_reads | `oltp_point_select` | 49.60ms | 53.48ms | 1.078× | 1.76% | PASS |
| ac_reads | `oltp_range_select` | 19.85ms | 18.56ms | 0.935× | 1.96% | PASS |
| ac_reads | `oltp_sum_range` | 17.44ms | 18.04ms | 1.034× | 1.96% | PASS |
| ac_reads | `oltp_order_range` | 3.39ms | 3.30ms | 0.974× | 0.89% | PASS |
| ac_reads | `oltp_distinct_range` | 4.21ms | 4.13ms | 0.982× | 1.34% | PASS |
| ac_reads | `oltp_index_scan` | 6.68ms | 7.41ms | 1.109× | 1.92% | PASS |
| ac_reads | `select_random_points` | 26.31ms | 26.96ms | 1.025× | 2.91% | PASS |
| ac_reads | `select_random_ranges` | 8.57ms | 8.95ms | 1.044× | 1.00% | PASS |
| ac_reads | `covering_index_scan` | 6.16ms | 6.08ms | 0.987× | 1.66% | PASS |
| ac_reads | `groupby_scan` | 30.84ms | 32.00ms | 1.038× | 0.70% | PASS |
| ac_reads | `index_join` | 8.22ms | 10.13ms | 1.233× | 2.46% | PASS |
| ac_reads | `index_join_scan` | 3.88ms | 5.08ms | 1.310× | 3.91% | PASS |
| ac_reads | `types_table_scan` | 986.35ms | 1.03s | 1.047× | 1.51% | PASS |
| ac_reads | `table_scan` | 1.27s | 1.12s | 0.881× | 0.69% | PASS |
| ac_reads | `oltp_read_only` | 158.75ms | 162.53ms | 1.024× | 1.42% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 21.54ms | 78.45ms | 3.642× | 22.98% | PASS |
| ac_writes | `oltp_insert_ac` | 26.18ms | 99.97ms | 3.818× | 25.06% | PASS |
| ac_writes | `oltp_update_index_ac` | 28.75ms | 105.16ms | 3.658× | 26.35% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 25.05ms | 84.61ms | 3.377× | 20.95% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 26.34ms | 89.39ms | 3.394× | 15.71% | PASS |
| ac_writes | `oltp_write_only_ac` | 25.21ms | 88.36ms | 3.506× | 15.83% | PASS |
| ac_writes | `types_delete_insert_ac` | 25.21ms | 74.27ms | 2.946× | 23.15% | PASS |
| ac_writes | `oltp_read_write_ac` | 28.97ms | 99.35ms | 3.429× | 17.42% | PASS |

</details>

## Version-control latency

Wall time: 1m 29s. Samples per benchmark: 101.

| Benchmark | Median | Ceiling | Ceiling used | MAD | Result |
|---|---:|---:|---:|---:|---|
| `status_clean_many_tables` | 50.89ms | 200.00ms | 25.4% | 1.81% | PASS |
| `status_dirty_many_tables` | 51.74ms | 200.00ms | 25.9% | 0.74% | PASS |
| `diff_regular_working_one_table` | 48.99ms | 150.00ms | 32.7% | 2.02% | PASS |
| `diff_regular_working_many_tables` | 55.19ms | 200.00ms | 27.6% | 1.88% | PASS |
| `diff_stat_working_many_tables` | 54.36ms | 200.00ms | 27.2% | 1.53% | PASS |
| `diff_schema_working_many_tables` | 55.04ms | 200.00ms | 27.5% | 1.80% | PASS |
| `branch_list_many_branches` | 13.31ms | 100.00ms | 13.3% | 1.99% | PASS |
| `branch_create_delete` | 15.35ms | 100.00ms | 15.3% | 3.49% | PASS |
| `checkout_branch_clean` | 83.16ms | 200.00ms | 41.6% | 12.39% | PASS |
| `merge_data_no_conflicts` | 26.04ms | 150.00ms | 17.4% | 3.12% | PASS |
| `merge_schema_no_conflicts` | 13.05ms | 100.00ms | 13.0% | 2.51% | PASS |
| `merge_data_conflicts` | 54.86ms | 250.00ms | 21.9% | 2.34% | PASS |
| `merge_data_conflicts_with_resolve` | 53.62ms | 250.00ms | 21.4% | 1.12% | PASS |

Version-control ceiling result: **PASS**.

## Reproducing

The workload definitions live in `test/sysbench_compare*.sh` and `test/vc_perf_ceiling.sh`. The nightly workflow retains the complete raw samples and generated reports as Actions artifacts for 30 days.
