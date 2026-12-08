# DoltLite Performance Report

> Nightly result: **PASS**
>
> Generated: 2026-12-08 23:06 UTC
>
> Commit: [`c741ef549a0c986248e405c3eee0625ff3b55613`](https://github.com/dolthub/doltlite/commit/c741ef549a0c986248e405c3eee0625ff3b55613)
>
> Runner: ubuntu26 20261129.15.1
>
> [GitHub Actions run](https://github.com/mannyrivera2010/doltlite/actions/runs/48166000711)

This report compares optimized DoltLite against stock SQLite on the same GitHub-hosted runner. Baseline and candidate execution order alternates on each repetition. Reported timings are medians; MAD is the median absolute deviation and describes run-to-run noise.

## SQL workload summary

| Key shape | Workloads | Samples/workload | Wall time | SQLite median total | DoltLite median total | Ratio | Median paired-ratio MAD | Result |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| int | 69 | 55 | 1h 13m 0s | 8.41s | 9.88s | 1.175× | 1.95% | **PASS** |
| textpk | 69 | 55 | 1h 7m 42s | 6.80s | 7.53s | 1.107× | 1.79% | **PASS** |
| blobpk | 69 | 55 | 1h 32m 18s | 9.99s | 11.85s | 1.187× | 1.61% | **PASS** |
| compositepk | 69 | 55 | 1h 0m 47s | 6.62s | 7.45s | 1.125× | 2.24% | **PASS** |

The absolute ceiling is 2.5× per ordinary workload and 2.0× for a section average. Durable autocommit writes use 10.0× and 5.0× ceilings respectively.

<details>
<summary>int workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 22.40ms | 22.14ms | 0.989× | 2.74% | PASS |
| mem_reads | `oltp_range_select` | 9.71ms | 9.81ms | 1.010× | 4.34% | PASS |
| mem_reads | `oltp_sum_range` | 8.76ms | 9.26ms | 1.057× | 1.54% | PASS |
| mem_reads | `oltp_order_range` | 2.28ms | 2.34ms | 1.029× | 1.53% | PASS |
| mem_reads | `oltp_distinct_range` | 3.02ms | 3.13ms | 1.034× | 0.98% | PASS |
| mem_reads | `oltp_index_scan` | 3.36ms | 3.90ms | 1.163× | 1.88% | PASS |
| mem_reads | `select_random_points` | 10.53ms | 9.04ms | 0.858× | 4.14% | PASS |
| mem_reads | `select_random_ranges` | 2.99ms | 3.21ms | 1.075× | 1.61% | PASS |
| mem_reads | `covering_index_scan` | 3.35ms | 3.46ms | 1.034× | 2.13% | PASS |
| mem_reads | `groupby_scan` | 26.60ms | 26.71ms | 1.004× | 0.72% | PASS |
| mem_reads | `index_join` | 4.93ms | 6.45ms | 1.307× | 2.49% | PASS |
| mem_reads | `index_join_scan` | 3.15ms | 3.97ms | 1.262× | 2.57% | PASS |
| mem_reads | `types_table_scan` | 945.84ms | 1.03s | 1.087× | 1.72% | PASS |
| mem_reads | `table_scan` | 1.02s | 1.10s | 1.079× | 3.21% | PASS |
| mem_reads | `oltp_read_only` | 89.23ms | 91.63ms | 1.027× | 2.92% | PASS |
| mem_writes | `oltp_bulk_insert` | 140.77ms | 192.15ms | 1.365× | 1.02% | PASS |
| mem_writes | `oltp_insert` | 12.28ms | 22.17ms | 1.806× | 0.65% | PASS |
| mem_writes | `oltp_update_index` | 45.32ms | 89.92ms | 1.984× | 2.60% | PASS |
| mem_writes | `oltp_update_non_index` | 32.53ms | 50.39ms | 1.549× | 1.77% | PASS |
| mem_writes | `oltp_delete_insert` | 39.92ms | 66.82ms | 1.674× | 2.31% | PASS |
| mem_writes | `oltp_write_only` | 19.58ms | 38.09ms | 1.946× | 1.55% | PASS |
| mem_writes | `types_delete_insert` | 22.41ms | 33.13ms | 1.478× | 4.00% | PASS |
| mem_writes | `oltp_read_write` | 59.33ms | 85.58ms | 1.442× | 3.67% | PASS |
| file_reads | `oltp_point_select` | 89.76ms | 44.67ms | 0.498× | 1.12% | PASS |
| file_reads | `oltp_range_select` | 16.66ms | 12.10ms | 0.726× | 1.73% | PASS |
| file_reads | `oltp_sum_range` | 15.63ms | 11.62ms | 0.743× | 1.67% | PASS |
| file_reads | `oltp_order_range` | 3.10ms | 2.63ms | 0.851× | 1.69% | PASS |
| file_reads | `oltp_distinct_range` | 3.81ms | 3.39ms | 0.889× | 0.95% | PASS |
| file_reads | `oltp_index_scan` | 10.60ms | 6.70ms | 0.632× | 0.70% | PASS |
| file_reads | `select_random_points` | 18.61ms | 11.79ms | 0.634× | 3.39% | PASS |
| file_reads | `select_random_ranges` | 9.86ms | 5.53ms | 0.561× | 0.61% | PASS |
| file_reads | `covering_index_scan` | 10.75ms | 5.91ms | 0.549× | 1.11% | PASS |
| file_reads | `groupby_scan` | 27.12ms | 27.02ms | 0.996× | 0.85% | PASS |
| file_reads | `index_join` | 9.15ms | 8.19ms | 0.894× | 1.88% | PASS |
| file_reads | `index_join_scan` | 4.01ms | 4.36ms | 1.087× | 4.69% | PASS |
| file_reads | `types_table_scan` | 917.31ms | 1.03s | 1.122× | 2.16% | PASS |
| file_reads | `table_scan` | 1.04s | 1.10s | 1.060× | 3.69% | PASS |
| file_reads | `oltp_read_only` | 188.37ms | 125.43ms | 0.666× | 1.71% | PASS |
| file_writes | `oltp_bulk_insert` | 201.08ms | 256.39ms | 1.275× | 9.61% | PASS |
| file_writes | `oltp_insert` | 28.82ms | 38.21ms | 1.326× | 37.64% | PASS |
| file_writes | `oltp_update_index` | 140.60ms | 148.41ms | 1.056× | 12.08% | PASS |
| file_writes | `oltp_update_non_index` | 110.55ms | 106.49ms | 0.963× | 7.57% | PASS |
| file_writes | `oltp_delete_insert` | 116.59ms | 123.45ms | 1.059× | 15.25% | PASS |
| file_writes | `oltp_write_only` | 94.39ms | 78.76ms | 0.834× | 13.40% | PASS |
| file_writes | `types_delete_insert` | 73.05ms | 66.80ms | 0.914× | 14.07% | PASS |
| file_writes | `oltp_read_write` | 135.19ms | 133.03ms | 0.984× | 13.30% | PASS |
| ac_reads | `oltp_point_select` | 42.37ms | 45.05ms | 1.063× | 1.68% | PASS |
| ac_reads | `oltp_range_select` | 11.40ms | 11.73ms | 1.029× | 1.95% | PASS |
| ac_reads | `oltp_sum_range` | 10.56ms | 11.55ms | 1.094× | 1.38% | PASS |
| ac_reads | `oltp_order_range` | 2.65ms | 2.62ms | 0.992× | 1.14% | PASS |
| ac_reads | `oltp_distinct_range` | 3.34ms | 3.40ms | 1.018× | 0.73% | PASS |
| ac_reads | `oltp_index_scan` | 5.91ms | 6.70ms | 1.134× | 0.95% | PASS |
| ac_reads | `select_random_points` | 13.46ms | 11.82ms | 0.878× | 2.97% | PASS |
| ac_reads | `select_random_ranges` | 5.18ms | 5.54ms | 1.069× | 0.95% | PASS |
| ac_reads | `covering_index_scan` | 6.04ms | 5.97ms | 0.988× | 1.03% | PASS |
| ac_reads | `groupby_scan` | 26.87ms | 27.12ms | 1.009× | 0.90% | PASS |
| ac_reads | `index_join` | 6.71ms | 8.51ms | 1.269× | 1.47% | PASS |
| ac_reads | `index_join_scan` | 3.41ms | 4.47ms | 1.310× | 1.96% | PASS |
| ac_reads | `types_table_scan` | 962.12ms | 1.04s | 1.083× | 0.66% | PASS |
| ac_reads | `table_scan` | 1.12s | 1.13s | 1.009× | 0.69% | PASS |
| ac_reads | `oltp_read_only` | 126.67ms | 129.26ms | 1.020× | 0.72% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 33.83ms | 88.39ms | 2.613× | 56.14% | PASS |
| ac_writes | `oltp_insert_ac` | 25.98ms | 114.74ms | 4.416× | 43.50% | PASS |
| ac_writes | `oltp_update_index_ac` | 30.20ms | 147.08ms | 4.870× | 53.50% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 25.23ms | 139.15ms | 5.515× | 44.31% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 30.79ms | 126.07ms | 4.095× | 41.66% | PASS |
| ac_writes | `oltp_write_only_ac` | 36.18ms | 163.22ms | 4.511× | 68.14% | PASS |
| ac_writes | `types_delete_insert_ac` | 26.90ms | 129.52ms | 4.815× | 54.04% | PASS |
| ac_writes | `oltp_read_write_ac` | 58.84ms | 270.96ms | 4.605× | 69.31% | PASS |

</details>

<details>
<summary>textpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 16.70ms | 19.94ms | 1.194× | 2.19% | PASS |
| mem_reads | `oltp_range_select` | 7.38ms | 7.88ms | 1.067× | 4.40% | PASS |
| mem_reads | `oltp_sum_range` | 7.29ms | 8.06ms | 1.106× | 5.53% | PASS |
| mem_reads | `oltp_order_range` | 1.76ms | 1.87ms | 1.065× | 2.88% | PASS |
| mem_reads | `oltp_distinct_range` | 2.29ms | 2.36ms | 1.031× | 1.67% | PASS |
| mem_reads | `oltp_index_scan` | 2.45ms | 3.42ms | 1.396× | 1.79% | PASS |
| mem_reads | `select_random_points` | 10.45ms | 12.14ms | 1.162× | 4.72% | PASS |
| mem_reads | `select_random_ranges` | 2.47ms | 3.08ms | 1.244× | 2.49% | PASS |
| mem_reads | `covering_index_scan` | 2.38ms | 2.44ms | 1.022× | 0.95% | PASS |
| mem_reads | `groupby_scan` | 20.05ms | 19.84ms | 0.990× | 1.55% | PASS |
| mem_reads | `index_join` | 4.11ms | 5.07ms | 1.232× | 1.14% | PASS |
| mem_reads | `index_join_scan` | 2.33ms | 4.01ms | 1.724× | 2.71% | PASS |
| mem_reads | `types_table_scan` | 673.67ms | 722.71ms | 1.073× | 0.83% | PASS |
| mem_reads | `table_scan` | 777.90ms | 815.13ms | 1.048× | 1.02% | PASS |
| mem_reads | `oltp_read_only` | 64.89ms | 70.33ms | 1.084× | 2.08% | PASS |
| mem_writes | `oltp_bulk_insert` | 131.12ms | 201.29ms | 1.535× | 0.80% | PASS |
| mem_writes | `oltp_insert` | 12.42ms | 24.70ms | 1.988× | 0.65% | PASS |
| mem_writes | `oltp_update_index` | 41.77ms | 86.18ms | 2.063× | 0.90% | PASS |
| mem_writes | `oltp_update_non_index` | 30.22ms | 57.50ms | 1.903× | 0.99% | PASS |
| mem_writes | `oltp_delete_insert` | 30.07ms | 67.01ms | 2.229× | 0.66% | PASS |
| mem_writes | `oltp_write_only` | 17.64ms | 42.48ms | 2.408× | 0.98% | PASS |
| mem_writes | `types_delete_insert` | 20.42ms | 36.46ms | 1.785× | 1.60% | PASS |
| mem_writes | `oltp_read_write` | 47.32ms | 81.30ms | 1.718× | 1.27% | PASS |
| file_reads | `oltp_point_select` | 68.87ms | 38.19ms | 0.554× | 0.91% | PASS |
| file_reads | `oltp_range_select` | 14.09ms | 9.92ms | 0.704× | 1.51% | PASS |
| file_reads | `oltp_sum_range` | 13.84ms | 10.10ms | 0.730× | 1.09% | PASS |
| file_reads | `oltp_order_range` | 2.74ms | 2.13ms | 0.780× | 1.17% | PASS |
| file_reads | `oltp_distinct_range` | 3.24ms | 2.61ms | 0.806× | 0.81% | PASS |
| file_reads | `oltp_index_scan` | 8.46ms | 5.53ms | 0.654× | 1.05% | PASS |
| file_reads | `select_random_points` | 17.33ms | 14.37ms | 0.829× | 1.10% | PASS |
| file_reads | `select_random_ranges` | 8.04ms | 5.01ms | 0.624× | 0.76% | PASS |
| file_reads | `covering_index_scan` | 9.00ms | 4.50ms | 0.499× | 1.25% | PASS |
| file_reads | `groupby_scan` | 21.88ms | 20.18ms | 0.922× | 0.69% | PASS |
| file_reads | `index_join` | 8.03ms | 6.33ms | 0.788× | 1.37% | PASS |
| file_reads | `index_join_scan` | 4.03ms | 4.16ms | 1.032× | 1.30% | PASS |
| file_reads | `types_table_scan` | 675.75ms | 723.49ms | 1.071× | 0.74% | PASS |
| file_reads | `table_scan` | 779.01ms | 805.25ms | 1.034× | 0.94% | PASS |
| file_reads | `oltp_read_only` | 136.93ms | 94.76ms | 0.692× | 0.89% | PASS |
| file_writes | `oltp_bulk_insert` | 189.57ms | 282.80ms | 1.492× | 3.04% | PASS |
| file_writes | `oltp_insert` | 46.24ms | 48.60ms | 1.051× | 11.51% | PASS |
| file_writes | `oltp_update_index` | 186.48ms | 179.65ms | 0.963× | 3.17% | PASS |
| file_writes | `oltp_update_non_index` | 131.19ms | 125.38ms | 0.956× | 4.27% | PASS |
| file_writes | `oltp_delete_insert` | 152.15ms | 147.38ms | 0.969× | 4.60% | PASS |
| file_writes | `oltp_write_only` | 118.70ms | 98.90ms | 0.833× | 3.10% | PASS |
| file_writes | `types_delete_insert` | 90.57ms | 79.26ms | 0.875× | 8.37% | PASS |
| file_writes | `oltp_read_write` | 147.37ms | 136.34ms | 0.925× | 3.08% | PASS |
| ac_reads | `oltp_point_select` | 33.97ms | 37.99ms | 1.119× | 0.84% | PASS |
| ac_reads | `oltp_range_select` | 10.25ms | 9.87ms | 0.963× | 2.50% | PASS |
| ac_reads | `oltp_sum_range` | 10.14ms | 10.15ms | 1.001× | 3.10% | PASS |
| ac_reads | `oltp_order_range` | 2.31ms | 2.13ms | 0.923× | 1.78% | PASS |
| ac_reads | `oltp_distinct_range` | 2.87ms | 2.65ms | 0.925× | 2.78% | PASS |
| ac_reads | `oltp_index_scan` | 5.67ms | 6.30ms | 1.112× | 3.07% | PASS |
| ac_reads | `select_random_points` | 18.17ms | 17.09ms | 0.941× | 8.33% | PASS |
| ac_reads | `select_random_ranges` | 5.04ms | 5.40ms | 1.070× | 3.02% | PASS |
| ac_reads | `covering_index_scan` | 6.13ms | 5.07ms | 0.828× | 3.16% | PASS |
| ac_reads | `groupby_scan` | 21.43ms | 20.20ms | 0.943× | 1.09% | PASS |
| ac_reads | `index_join` | 5.73ms | 6.45ms | 1.125× | 2.15% | PASS |
| ac_reads | `index_join_scan` | 3.76ms | 4.28ms | 1.138× | 1.54% | PASS |
| ac_reads | `types_table_scan` | 737.27ms | 789.02ms | 1.070× | 1.19% | PASS |
| ac_reads | `table_scan` | 864.28ms | 860.57ms | 0.996× | 2.84% | PASS |
| ac_reads | `oltp_read_only` | 103.65ms | 103.91ms | 1.003× | 2.20% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 24.55ms | 50.34ms | 2.051× | 5.02% | PASS |
| ac_writes | `oltp_insert_ac` | 27.82ms | 62.59ms | 2.250× | 4.37% | PASS |
| ac_writes | `oltp_update_index_ac` | 29.38ms | 77.23ms | 2.628× | 6.25% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 24.55ms | 59.72ms | 2.433× | 7.21% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 26.82ms | 65.83ms | 2.455× | 4.26% | PASS |
| ac_writes | `oltp_write_only_ac` | 26.85ms | 64.25ms | 2.392× | 6.19% | PASS |
| ac_writes | `types_delete_insert_ac` | 18.28ms | 57.11ms | 3.125× | 6.11% | PASS |
| ac_writes | `oltp_read_write_ac` | 29.52ms | 71.58ms | 2.425× | 7.96% | PASS |

</details>

<details>
<summary>blobpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 30.53ms | 37.70ms | 1.235× | 1.50% | PASS |
| mem_reads | `oltp_range_select` | 13.88ms | 14.41ms | 1.038× | 1.61% | PASS |
| mem_reads | `oltp_sum_range` | 11.87ms | 13.86ms | 1.168× | 1.24% | PASS |
| mem_reads | `oltp_order_range` | 3.04ms | 3.23ms | 1.060× | 1.40% | PASS |
| mem_reads | `oltp_distinct_range` | 4.02ms | 4.34ms | 1.080× | 1.14% | PASS |
| mem_reads | `oltp_index_scan` | 4.55ms | 6.26ms | 1.374× | 1.51% | PASS |
| mem_reads | `select_random_points` | 18.09ms | 20.31ms | 1.122× | 1.81% | PASS |
| mem_reads | `select_random_ranges` | 4.07ms | 5.24ms | 1.287× | 1.10% | PASS |
| mem_reads | `covering_index_scan` | 4.39ms | 4.66ms | 1.062× | 1.80% | PASS |
| mem_reads | `groupby_scan` | 33.15ms | 36.71ms | 1.107× | 1.98% | PASS |
| mem_reads | `index_join` | 6.80ms | 9.47ms | 1.392× | 2.09% | PASS |
| mem_reads | `index_join_scan` | 4.18ms | 5.37ms | 1.285× | 1.96% | PASS |
| mem_reads | `types_table_scan` | 1.11s | 1.26s | 1.140× | 0.95% | PASS |
| mem_reads | `table_scan` | 1.32s | 1.37s | 1.039× | 1.67% | PASS |
| mem_reads | `oltp_read_only` | 127.10ms | 140.53ms | 1.106× | 1.87% | PASS |
| mem_writes | `oltp_bulk_insert` | 238.45ms | 360.04ms | 1.510× | 0.90% | PASS |
| mem_writes | `oltp_insert` | 19.78ms | 41.11ms | 2.078× | 1.39% | PASS |
| mem_writes | `oltp_update_index` | 70.61ms | 139.11ms | 1.970× | 1.72% | PASS |
| mem_writes | `oltp_update_non_index` | 49.19ms | 88.46ms | 1.798× | 1.14% | PASS |
| mem_writes | `oltp_delete_insert` | 49.69ms | 108.60ms | 2.185× | 1.35% | PASS |
| mem_writes | `oltp_write_only` | 28.41ms | 65.81ms | 2.317× | 1.65% | PASS |
| mem_writes | `types_delete_insert` | 32.87ms | 58.29ms | 1.773× | 1.26% | PASS |
| mem_writes | `oltp_read_write` | 88.83ms | 145.74ms | 1.641× | 1.69% | PASS |
| file_reads | `oltp_point_select` | 100.72ms | 61.68ms | 0.612× | 1.30% | PASS |
| file_reads | `oltp_range_select` | 21.57ms | 17.02ms | 0.789× | 1.43% | PASS |
| file_reads | `oltp_sum_range` | 19.57ms | 16.51ms | 0.844× | 1.62% | PASS |
| file_reads | `oltp_order_range` | 3.96ms | 3.53ms | 0.891× | 1.82% | PASS |
| file_reads | `oltp_distinct_range` | 4.99ms | 4.64ms | 0.929× | 1.26% | PASS |
| file_reads | `oltp_index_scan` | 12.02ms | 8.84ms | 0.736× | 1.53% | PASS |
| file_reads | `select_random_points` | 26.34ms | 23.73ms | 0.901× | 1.79% | PASS |
| file_reads | `select_random_ranges` | 11.14ms | 7.72ms | 0.693× | 1.24% | PASS |
| file_reads | `covering_index_scan` | 11.98ms | 7.17ms | 0.598× | 1.63% | PASS |
| file_reads | `groupby_scan` | 34.27ms | 35.92ms | 1.048× | 2.09% | PASS |
| file_reads | `index_join` | 11.27ms | 11.29ms | 1.002× | 2.05% | PASS |
| file_reads | `index_join_scan` | 5.21ms | 5.82ms | 1.118× | 2.21% | PASS |
| file_reads | `types_table_scan` | 1.11s | 1.26s | 1.136× | 1.30% | PASS |
| file_reads | `table_scan` | 1.35s | 1.37s | 1.012× | 1.72% | PASS |
| file_reads | `oltp_read_only` | 230.96ms | 177.54ms | 0.769× | 1.07% | PASS |
| file_writes | `oltp_bulk_insert` | 253.89ms | 386.62ms | 1.523× | 0.95% | PASS |
| file_writes | `oltp_insert` | 32.02ms | 53.87ms | 1.683× | 1.75% | PASS |
| file_writes | `oltp_update_index` | 105.41ms | 172.53ms | 1.637× | 1.11% | PASS |
| file_writes | `oltp_update_non_index` | 79.96ms | 114.32ms | 1.430× | 2.06% | PASS |
| file_writes | `oltp_delete_insert` | 83.75ms | 137.50ms | 1.642× | 1.39% | PASS |
| file_writes | `oltp_write_only` | 57.51ms | 89.65ms | 1.559× | 1.94% | PASS |
| file_writes | `types_delete_insert` | 53.09ms | 75.75ms | 1.427× | 1.83% | PASS |
| file_writes | `oltp_read_write` | 120.70ms | 171.67ms | 1.422× | 1.58% | PASS |
| ac_reads | `oltp_point_select` | 53.77ms | 62.17ms | 1.156× | 1.28% | PASS |
| ac_reads | `oltp_range_select` | 16.45ms | 17.08ms | 1.039× | 1.40% | PASS |
| ac_reads | `oltp_sum_range` | 14.69ms | 16.52ms | 1.125× | 1.61% | PASS |
| ac_reads | `oltp_order_range` | 3.47ms | 3.53ms | 1.018× | 1.21% | PASS |
| ac_reads | `oltp_distinct_range` | 4.44ms | 4.65ms | 1.048× | 1.45% | PASS |
| ac_reads | `oltp_index_scan` | 7.35ms | 8.82ms | 1.201× | 1.06% | PASS |
| ac_reads | `select_random_points` | 21.55ms | 24.31ms | 1.128× | 2.00% | PASS |
| ac_reads | `select_random_ranges` | 6.62ms | 7.70ms | 1.163× | 1.09% | PASS |
| ac_reads | `covering_index_scan` | 7.58ms | 7.15ms | 0.944× | 1.16% | PASS |
| ac_reads | `groupby_scan` | 33.68ms | 37.14ms | 1.102× | 2.30% | PASS |
| ac_reads | `index_join` | 8.95ms | 11.33ms | 1.267× | 1.80% | PASS |
| ac_reads | `index_join_scan` | 4.70ms | 5.91ms | 1.259× | 2.10% | PASS |
| ac_reads | `types_table_scan` | 1.11s | 1.26s | 1.142× | 0.94% | PASS |
| ac_reads | `table_scan` | 1.33s | 1.36s | 1.025× | 1.54% | PASS |
| ac_reads | `oltp_read_only` | 161.07ms | 178.09ms | 1.106× | 1.56% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 21.31ms | 65.50ms | 3.074× | 6.59% | PASS |
| ac_writes | `oltp_insert_ac` | 25.41ms | 91.15ms | 3.587× | 9.65% | PASS |
| ac_writes | `oltp_update_index_ac` | 27.86ms | 101.08ms | 3.627× | 6.99% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 22.35ms | 77.76ms | 3.479× | 6.61% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 25.54ms | 92.42ms | 3.619× | 7.71% | PASS |
| ac_writes | `oltp_write_only_ac` | 24.43ms | 89.29ms | 3.655× | 6.34% | PASS |
| ac_writes | `types_delete_insert_ac` | 21.50ms | 82.34ms | 3.831× | 11.36% | PASS |
| ac_writes | `oltp_read_write_ac` | 30.56ms | 97.71ms | 3.197× | 5.31% | PASS |

</details>

<details>
<summary>compositepk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 20.43ms | 23.14ms | 1.133× | 2.19% | PASS |
| mem_reads | `oltp_range_select` | 10.79ms | 11.18ms | 1.035× | 2.53% | PASS |
| mem_reads | `oltp_sum_range` | 10.13ms | 11.04ms | 1.090× | 2.66% | PASS |
| mem_reads | `oltp_order_range` | 2.19ms | 2.19ms | 0.998× | 2.15% | PASS |
| mem_reads | `oltp_distinct_range` | 2.75ms | 2.67ms | 0.973× | 1.68% | PASS |
| mem_reads | `oltp_index_scan` | 2.91ms | 3.69ms | 1.267× | 2.52% | PASS |
| mem_reads | `select_random_points` | 16.72ms | 19.11ms | 1.143× | 2.65% | PASS |
| mem_reads | `select_random_ranges` | 4.56ms | 5.12ms | 1.121× | 1.89% | PASS |
| mem_reads | `covering_index_scan` | 2.31ms | 2.42ms | 1.048× | 1.86% | PASS |
| mem_reads | `groupby_scan` | 22.42ms | 22.11ms | 0.986× | 1.33% | PASS |
| mem_reads | `index_join` | 4.75ms | 5.91ms | 1.246× | 2.04% | PASS |
| mem_reads | `index_join_scan` | 2.81ms | 4.25ms | 1.512× | 2.44% | PASS |
| mem_reads | `types_table_scan` | 675.10ms | 726.95ms | 1.077× | 1.14% | PASS |
| mem_reads | `table_scan` | 802.64ms | 814.13ms | 1.014× | 2.29% | PASS |
| mem_reads | `oltp_read_only` | 81.42ms | 86.26ms | 1.060× | 2.24% | PASS |
| mem_writes | `oltp_bulk_insert` | 139.01ms | 198.76ms | 1.430× | 1.19% | PASS |
| mem_writes | `oltp_insert` | 10.72ms | 22.40ms | 2.089× | 1.31% | PASS |
| mem_writes | `oltp_update_index` | 41.00ms | 78.78ms | 1.921× | 3.15% | PASS |
| mem_writes | `oltp_update_non_index` | 31.75ms | 56.53ms | 1.781× | 2.14% | PASS |
| mem_writes | `oltp_delete_insert` | 29.57ms | 62.03ms | 2.098× | 2.05% | PASS |
| mem_writes | `oltp_write_only` | 16.61ms | 40.55ms | 2.441× | 2.25% | PASS |
| mem_writes | `types_delete_insert` | 20.32ms | 35.27ms | 1.736× | 1.87% | PASS |
| mem_writes | `oltp_read_write` | 53.26ms | 85.39ms | 1.603× | 1.51% | PASS |
| file_reads | `oltp_point_select` | 70.50ms | 39.76ms | 0.564× | 1.60% | PASS |
| file_reads | `oltp_range_select` | 16.29ms | 13.11ms | 0.805× | 2.15% | PASS |
| file_reads | `oltp_sum_range` | 15.39ms | 12.76ms | 0.829× | 0.99% | PASS |
| file_reads | `oltp_order_range` | 2.78ms | 2.42ms | 0.870× | 1.19% | PASS |
| file_reads | `oltp_distinct_range` | 3.33ms | 2.91ms | 0.873× | 0.89% | PASS |
| file_reads | `oltp_index_scan` | 8.40ms | 5.77ms | 0.687× | 2.27% | PASS |
| file_reads | `select_random_points` | 21.26ms | 19.45ms | 0.915× | 1.74% | PASS |
| file_reads | `select_random_ranges` | 9.82ms | 7.06ms | 0.719× | 1.56% | PASS |
| file_reads | `covering_index_scan` | 8.25ms | 4.88ms | 0.591× | 1.86% | PASS |
| file_reads | `groupby_scan` | 23.74ms | 23.31ms | 0.982× | 2.27% | PASS |
| file_reads | `index_join` | 8.19ms | 8.16ms | 0.997× | 3.83% | PASS |
| file_reads | `index_join_scan` | 3.51ms | 4.26ms | 1.213× | 4.92% | PASS |
| file_reads | `types_table_scan` | 686.29ms | 732.83ms | 1.068× | 1.00% | PASS |
| file_reads | `table_scan` | 789.71ms | 812.05ms | 1.028× | 1.26% | PASS |
| file_reads | `oltp_read_only` | 153.91ms | 110.66ms | 0.719× | 1.21% | PASS |
| file_writes | `oltp_bulk_insert` | 188.76ms | 257.06ms | 1.362× | 2.54% | PASS |
| file_writes | `oltp_insert` | 19.33ms | 37.70ms | 1.950× | 0.89% | PASS |
| file_writes | `oltp_update_index` | 140.19ms | 148.38ms | 1.058× | 2.27% | PASS |
| file_writes | `oltp_update_non_index` | 119.84ms | 108.15ms | 0.902× | 2.30% | PASS |
| file_writes | `oltp_delete_insert` | 119.93ms | 118.52ms | 0.988× | 3.42% | PASS |
| file_writes | `oltp_write_only` | 84.03ms | 93.72ms | 1.115× | 4.68% | PASS |
| file_writes | `types_delete_insert` | 75.62ms | 75.41ms | 0.997× | 2.96% | PASS |
| file_writes | `oltp_read_write` | 119.84ms | 144.34ms | 1.204× | 2.45% | PASS |
| ac_reads | `oltp_point_select` | 36.86ms | 40.43ms | 1.097× | 1.78% | PASS |
| ac_reads | `oltp_range_select` | 13.21ms | 13.36ms | 1.011× | 2.02% | PASS |
| ac_reads | `oltp_sum_range` | 12.15ms | 12.82ms | 1.055× | 1.96% | PASS |
| ac_reads | `oltp_order_range` | 2.47ms | 2.45ms | 0.993× | 1.57% | PASS |
| ac_reads | `oltp_distinct_range` | 3.05ms | 2.94ms | 0.962× | 1.48% | PASS |
| ac_reads | `oltp_index_scan` | 5.03ms | 5.97ms | 1.188× | 2.09% | PASS |
| ac_reads | `select_random_points` | 18.86ms | 20.65ms | 1.095× | 3.06% | PASS |
| ac_reads | `select_random_ranges` | 6.42ms | 7.05ms | 1.097× | 1.21% | PASS |
| ac_reads | `covering_index_scan` | 4.51ms | 4.79ms | 1.060× | 2.64% | PASS |
| ac_reads | `groupby_scan` | 23.95ms | 23.80ms | 0.994× | 2.48% | PASS |
| ac_reads | `index_join` | 6.34ms | 7.99ms | 1.259× | 3.82% | PASS |
| ac_reads | `index_join_scan` | 3.12ms | 4.24ms | 1.357× | 4.77% | PASS |
| ac_reads | `types_table_scan` | 683.59ms | 730.16ms | 1.068× | 1.17% | PASS |
| ac_reads | `table_scan` | 800.79ms | 818.20ms | 1.022× | 2.91% | PASS |
| ac_reads | `oltp_read_only` | 109.67ms | 115.00ms | 1.049× | 2.98% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 21.39ms | 52.52ms | 2.456× | 4.94% | PASS |
| ac_writes | `oltp_insert_ac` | 25.22ms | 70.28ms | 2.787× | 4.54% | PASS |
| ac_writes | `oltp_update_index_ac` | 26.74ms | 76.73ms | 2.870× | 5.83% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 20.81ms | 61.08ms | 2.936× | 5.01% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 24.25ms | 70.20ms | 2.894× | 5.68% | PASS |
| ac_writes | `oltp_write_only_ac` | 24.24ms | 67.94ms | 2.802× | 3.80% | PASS |
| ac_writes | `types_delete_insert_ac` | 24.93ms | 58.30ms | 2.339× | 5.73% | PASS |
| ac_writes | `oltp_read_write_ac` | 26.76ms | 76.00ms | 2.840× | 4.61% | PASS |

</details>

## Version-control latency

Wall time: 1m 49s. Samples per benchmark: 101.

| Benchmark | Median | Ceiling | Ceiling used | MAD | Result |
|---|---:|---:|---:|---:|---|
| `status_clean_many_tables` | 61.11ms | 200.00ms | 30.6% | 0.31% | PASS |
| `status_dirty_many_tables` | 63.34ms | 200.00ms | 31.7% | 0.27% | PASS |
| `diff_regular_working_one_table` | 57.43ms | 150.00ms | 38.3% | 0.27% | PASS |
| `diff_regular_working_many_tables` | 67.39ms | 200.00ms | 33.7% | 0.23% | PASS |
| `diff_stat_working_many_tables` | 67.42ms | 200.00ms | 33.7% | 0.19% | PASS |
| `diff_schema_working_many_tables` | 67.74ms | 200.00ms | 33.9% | 0.22% | PASS |
| `branch_list_many_branches` | 15.27ms | 100.00ms | 15.3% | 0.65% | PASS |
| `branch_create_delete` | 22.10ms | 100.00ms | 22.1% | 5.05% | PASS |
| `checkout_branch_clean` | 86.70ms | 200.00ms | 43.4% | 8.54% | PASS |
| `merge_data_no_conflicts` | 28.55ms | 150.00ms | 19.0% | 4.51% | PASS |
| `merge_schema_no_conflicts` | 14.91ms | 100.00ms | 14.9% | 1.14% | PASS |
| `merge_data_conflicts` | 93.65ms | 250.00ms | 37.5% | 0.22% | PASS |
| `merge_data_conflicts_with_resolve` | 93.83ms | 250.00ms | 37.5% | 0.20% | PASS |

Version-control ceiling result: **PASS**.

## Reproducing

The workload definitions live in `test/sysbench_compare*.sh` and `test/vc_perf_ceiling.sh`. The nightly workflow retains the complete raw samples and generated reports as Actions artifacts for 30 days.
