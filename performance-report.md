# DoltLite Performance Report

> Nightly result: **PASS**
>
> Generated: 2026-12-02 08:28 UTC
>
> Commit: [`c741ef549a0c986248e405c3eee0625ff3b55613`](https://github.com/dolthub/doltlite/commit/c741ef549a0c986248e405c3eee0625ff3b55613)
>
> Runner: ubuntu26 20261129.15.1
>
> [GitHub Actions run](https://github.com/mannyrivera2010/doltlite/actions/runs/46830463526)

This report compares optimized DoltLite against stock SQLite on the same GitHub-hosted runner. Baseline and candidate execution order alternates on each repetition. Reported timings are medians; MAD is the median absolute deviation and describes run-to-run noise.

## SQL workload summary

| Key shape | Workloads | Samples/workload | Wall time | SQLite median total | DoltLite median total | Ratio | Median paired-ratio MAD | Result |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| int | 69 | 55 | 1h 14m 45s | 9.35s | 11.73s | 1.255× | 1.88% | **PASS** |
| textpk | 69 | 55 | 1h 7m 46s | 7.15s | 8.19s | 1.146× | 3.34% | **PASS** |
| blobpk | 69 | 55 | 57m 13s | 6.72s | 7.95s | 1.184× | 1.41% | **PASS** |
| compositepk | 69 | 55 | 54m 41s | 6.77s | 7.98s | 1.179× | 1.21% | **PASS** |

The absolute ceiling is 2.5× per ordinary workload and 2.0× for a section average. Durable autocommit writes use 10.0× and 5.0× ceilings respectively.

<details>
<summary>int workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 26.23ms | 30.07ms | 1.146× | 2.31% | PASS |
| mem_reads | `oltp_range_select` | 11.28ms | 12.38ms | 1.098× | 2.00% | PASS |
| mem_reads | `oltp_sum_range` | 10.36ms | 12.23ms | 1.181× | 1.36% | PASS |
| mem_reads | `oltp_order_range` | 2.79ms | 3.09ms | 1.108× | 1.05% | PASS |
| mem_reads | `oltp_distinct_range` | 3.71ms | 4.17ms | 1.124× | 0.95% | PASS |
| mem_reads | `oltp_index_scan` | 4.15ms | 5.56ms | 1.340× | 1.77% | PASS |
| mem_reads | `select_random_points` | 12.08ms | 11.69ms | 0.968× | 3.65% | PASS |
| mem_reads | `select_random_ranges` | 3.29ms | 4.04ms | 1.228× | 1.33% | PASS |
| mem_reads | `covering_index_scan` | 4.28ms | 4.58ms | 1.071× | 1.36% | PASS |
| mem_reads | `groupby_scan` | 31.90ms | 36.40ms | 1.141× | 2.55% | PASS |
| mem_reads | `index_join` | 6.25ms | 8.81ms | 1.409× | 3.34% | PASS |
| mem_reads | `index_join_scan` | 3.64ms | 4.74ms | 1.302× | 2.97% | PASS |
| mem_reads | `types_table_scan` | 1.09s | 1.32s | 1.215× | 1.80% | PASS |
| mem_reads | `table_scan` | 1.24s | 1.45s | 1.176× | 2.17% | PASS |
| mem_reads | `oltp_read_only` | 113.17ms | 127.60ms | 1.127× | 1.73% | PASS |
| mem_writes | `oltp_bulk_insert` | 180.12ms | 256.52ms | 1.424× | 0.88% | PASS |
| mem_writes | `oltp_insert` | 15.43ms | 28.77ms | 1.864× | 1.26% | PASS |
| mem_writes | `oltp_update_index` | 53.87ms | 114.44ms | 2.124× | 3.54% | PASS |
| mem_writes | `oltp_update_non_index` | 37.40ms | 64.47ms | 1.724× | 2.39% | PASS |
| mem_writes | `oltp_delete_insert` | 47.13ms | 85.67ms | 1.818× | 1.72% | PASS |
| mem_writes | `oltp_write_only` | 23.14ms | 48.76ms | 2.107× | 1.88% | PASS |
| mem_writes | `types_delete_insert` | 27.03ms | 44.31ms | 1.639× | 2.25% | PASS |
| mem_writes | `oltp_read_write` | 75.95ms | 117.02ms | 1.541× | 2.45% | PASS |
| file_reads | `oltp_point_select` | 97.97ms | 55.27ms | 0.564× | 1.45% | PASS |
| file_reads | `oltp_range_select` | 19.86ms | 15.51ms | 0.781× | 1.54% | PASS |
| file_reads | `oltp_sum_range` | 18.85ms | 15.54ms | 0.824× | 1.84% | PASS |
| file_reads | `oltp_order_range` | 3.88ms | 3.50ms | 0.902× | 1.79% | PASS |
| file_reads | `oltp_distinct_range` | 4.89ms | 4.62ms | 0.945× | 1.91% | PASS |
| file_reads | `oltp_index_scan` | 12.11ms | 8.42ms | 0.696× | 1.88% | PASS |
| file_reads | `select_random_points` | 21.86ms | 15.03ms | 0.688× | 3.17% | PASS |
| file_reads | `select_random_ranges` | 10.62ms | 6.61ms | 0.622× | 1.34% | PASS |
| file_reads | `covering_index_scan` | 12.14ms | 7.24ms | 0.596× | 2.44% | PASS |
| file_reads | `groupby_scan` | 33.25ms | 36.97ms | 1.112× | 2.57% | PASS |
| file_reads | `index_join` | 11.39ms | 10.96ms | 0.963× | 4.38% | PASS |
| file_reads | `index_join_scan` | 4.82ms | 5.40ms | 1.119× | 6.37% | PASS |
| file_reads | `types_table_scan` | 1.09s | 1.36s | 1.243× | 1.83% | PASS |
| file_reads | `table_scan` | 1.28s | 1.47s | 1.151× | 0.84% | PASS |
| file_reads | `oltp_read_only` | 220.02ms | 165.58ms | 0.753× | 0.98% | PASS |
| file_writes | `oltp_bulk_insert` | 192.31ms | 276.61ms | 1.438× | 1.19% | PASS |
| file_writes | `oltp_insert` | 22.90ms | 35.56ms | 1.553× | 1.71% | PASS |
| file_writes | `oltp_update_index` | 84.82ms | 144.22ms | 1.700× | 2.34% | PASS |
| file_writes | `oltp_update_non_index` | 63.56ms | 89.90ms | 1.414× | 1.53% | PASS |
| file_writes | `oltp_delete_insert` | 73.92ms | 110.11ms | 1.490× | 2.17% | PASS |
| file_writes | `oltp_write_only` | 49.05ms | 67.93ms | 1.385× | 3.73% | PASS |
| file_writes | `types_delete_insert` | 43.12ms | 54.70ms | 1.269× | 1.58% | PASS |
| file_writes | `oltp_read_write` | 103.40ms | 136.99ms | 1.325× | 2.05% | PASS |
| ac_reads | `oltp_point_select` | 49.28ms | 54.48ms | 1.106× | 1.82% | PASS |
| ac_reads | `oltp_range_select` | 14.42ms | 15.17ms | 1.052× | 1.44% | PASS |
| ac_reads | `oltp_sum_range` | 13.22ms | 15.10ms | 1.142× | 2.52% | PASS |
| ac_reads | `oltp_order_range` | 3.22ms | 3.41ms | 1.059× | 1.88% | PASS |
| ac_reads | `oltp_distinct_range` | 4.15ms | 4.53ms | 1.091× | 1.55% | PASS |
| ac_reads | `oltp_index_scan` | 6.89ms | 8.21ms | 1.192× | 1.76% | PASS |
| ac_reads | `select_random_points` | 15.16ms | 14.37ms | 0.948× | 2.86% | PASS |
| ac_reads | `select_random_ranges` | 5.70ms | 6.48ms | 1.137× | 1.05% | PASS |
| ac_reads | `covering_index_scan` | 6.97ms | 7.02ms | 1.007× | 1.36% | PASS |
| ac_reads | `groupby_scan` | 32.23ms | 36.84ms | 1.143× | 2.37% | PASS |
| ac_reads | `index_join` | 7.96ms | 10.34ms | 1.298× | 1.85% | PASS |
| ac_reads | `index_join_scan` | 3.94ms | 5.13ms | 1.300× | 2.35% | PASS |
| ac_reads | `types_table_scan` | 1.10s | 1.36s | 1.238× | 1.43% | PASS |
| ac_reads | `table_scan` | 1.25s | 1.46s | 1.174× | 1.65% | PASS |
| ac_reads | `oltp_read_only` | 148.69ms | 164.81ms | 1.108× | 1.38% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 21.01ms | 63.90ms | 3.041× | 7.89% | PASS |
| ac_writes | `oltp_insert_ac` | 24.08ms | 80.31ms | 3.335× | 7.83% | PASS |
| ac_writes | `oltp_update_index_ac` | 27.05ms | 97.89ms | 3.619× | 6.05% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 23.13ms | 77.22ms | 3.338× | 6.44% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 24.15ms | 87.34ms | 3.617× | 6.01% | PASS |
| ac_writes | `oltp_write_only_ac` | 24.59ms | 86.42ms | 3.515× | 5.88% | PASS |
| ac_writes | `types_delete_insert_ac` | 21.41ms | 76.05ms | 3.551× | 7.02% | PASS |
| ac_writes | `oltp_read_write_ac` | 30.59ms | 94.79ms | 3.098× | 6.79% | PASS |

</details>

<details>
<summary>textpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 17.45ms | 21.64ms | 1.240× | 2.80% | PASS |
| mem_reads | `oltp_range_select` | 8.05ms | 9.03ms | 1.121× | 7.59% | PASS |
| mem_reads | `oltp_sum_range` | 8.14ms | 8.85ms | 1.087× | 9.14% | PASS |
| mem_reads | `oltp_order_range` | 1.88ms | 2.06ms | 1.096× | 4.06% | PASS |
| mem_reads | `oltp_distinct_range` | 2.57ms | 2.69ms | 1.048× | 5.22% | PASS |
| mem_reads | `oltp_index_scan` | 2.83ms | 3.76ms | 1.329× | 3.39% | PASS |
| mem_reads | `select_random_points` | 12.29ms | 14.96ms | 1.218× | 4.43% | PASS |
| mem_reads | `select_random_ranges` | 2.33ms | 3.22ms | 1.386× | 6.58% | PASS |
| mem_reads | `covering_index_scan` | 2.80ms | 2.55ms | 0.910× | 1.24% | PASS |
| mem_reads | `groupby_scan` | 21.23ms | 22.73ms | 1.070× | 1.42% | PASS |
| mem_reads | `index_join` | 5.03ms | 6.18ms | 1.230× | 2.34% | PASS |
| mem_reads | `index_join_scan` | 2.82ms | 3.77ms | 1.336× | 5.31% | PASS |
| mem_reads | `types_table_scan` | 762.31ms | 826.93ms | 1.085× | 2.41% | PASS |
| mem_reads | `table_scan` | 884.09ms | 901.40ms | 1.020× | 1.93% | PASS |
| mem_reads | `oltp_read_only` | 72.36ms | 82.23ms | 1.136× | 1.40% | PASS |
| mem_writes | `oltp_bulk_insert` | 125.59ms | 193.88ms | 1.544× | 0.56% | PASS |
| mem_writes | `oltp_insert` | 13.51ms | 23.18ms | 1.717× | 1.41% | PASS |
| mem_writes | `oltp_update_index` | 46.20ms | 86.83ms | 1.880× | 2.87% | PASS |
| mem_writes | `oltp_update_non_index` | 28.89ms | 54.87ms | 1.899× | 3.77% | PASS |
| mem_writes | `oltp_delete_insert` | 31.41ms | 65.47ms | 2.084× | 3.39% | PASS |
| mem_writes | `oltp_write_only` | 17.28ms | 39.11ms | 2.263× | 4.73% | PASS |
| mem_writes | `types_delete_insert` | 20.09ms | 35.47ms | 1.765× | 2.71% | PASS |
| mem_writes | `oltp_read_write` | 49.70ms | 84.56ms | 1.701× | 2.43% | PASS |
| file_reads | `oltp_point_select` | 38.35ms | 28.56ms | 0.745× | 1.60% | PASS |
| file_reads | `oltp_range_select` | 10.74ms | 9.83ms | 0.915× | 6.45% | PASS |
| file_reads | `oltp_sum_range` | 10.49ms | 9.70ms | 0.925× | 5.28% | PASS |
| file_reads | `oltp_order_range` | 2.19ms | 2.16ms | 0.987× | 3.34% | PASS |
| file_reads | `oltp_distinct_range` | 2.78ms | 2.79ms | 1.004× | 2.86% | PASS |
| file_reads | `oltp_index_scan` | 5.06ms | 4.57ms | 0.903× | 2.33% | PASS |
| file_reads | `select_random_points` | 14.79ms | 15.90ms | 1.075× | 3.34% | PASS |
| file_reads | `select_random_ranges` | 4.57ms | 3.88ms | 0.849× | 2.73% | PASS |
| file_reads | `covering_index_scan` | 4.99ms | 3.30ms | 0.663× | 2.14% | PASS |
| file_reads | `groupby_scan` | 21.45ms | 22.81ms | 1.063× | 1.11% | PASS |
| file_reads | `index_join` | 6.29ms | 6.78ms | 1.078× | 2.99% | PASS |
| file_reads | `index_join_scan` | 3.27ms | 4.42ms | 1.355× | 9.50% | PASS |
| file_reads | `types_table_scan` | 761.31ms | 836.75ms | 1.099× | 3.10% | PASS |
| file_reads | `table_scan` | 879.53ms | 904.27ms | 1.028× | 1.07% | PASS |
| file_reads | `oltp_read_only` | 104.07ms | 91.89ms | 0.883× | 0.85% | PASS |
| file_writes | `oltp_bulk_insert` | 183.31ms | 269.27ms | 1.469× | 3.44% | PASS |
| file_writes | `oltp_insert` | 44.49ms | 49.01ms | 1.102× | 7.49% | PASS |
| file_writes | `oltp_update_index` | 180.73ms | 170.73ms | 0.945× | 3.69% | PASS |
| file_writes | `oltp_update_non_index` | 122.68ms | 116.26ms | 0.948× | 3.75% | PASS |
| file_writes | `oltp_delete_insert` | 146.31ms | 138.92ms | 0.949× | 4.36% | PASS |
| file_writes | `oltp_write_only` | 110.35ms | 89.36ms | 0.810× | 1.89% | PASS |
| file_writes | `types_delete_insert` | 81.28ms | 69.78ms | 0.859× | 4.54% | PASS |
| file_writes | `oltp_read_write` | 141.74ms | 136.20ms | 0.961× | 2.90% | PASS |
| ac_reads | `oltp_point_select` | 24.22ms | 28.70ms | 1.185× | 1.46% | PASS |
| ac_reads | `oltp_range_select` | 9.12ms | 9.75ms | 1.068× | 7.36% | PASS |
| ac_reads | `oltp_sum_range` | 9.43ms | 9.70ms | 1.029× | 7.61% | PASS |
| ac_reads | `oltp_order_range` | 2.09ms | 2.15ms | 1.029× | 3.49% | PASS |
| ac_reads | `oltp_distinct_range` | 2.67ms | 2.78ms | 1.040× | 2.94% | PASS |
| ac_reads | `oltp_index_scan` | 3.59ms | 4.47ms | 1.244× | 3.47% | PASS |
| ac_reads | `select_random_points` | 13.29ms | 15.78ms | 1.187× | 2.83% | PASS |
| ac_reads | `select_random_ranges` | 3.20ms | 3.95ms | 1.233× | 3.36% | PASS |
| ac_reads | `covering_index_scan` | 3.60ms | 3.43ms | 0.955× | 2.91% | PASS |
| ac_reads | `groupby_scan` | 21.26ms | 22.81ms | 1.073× | 1.18% | PASS |
| ac_reads | `index_join` | 5.59ms | 6.78ms | 1.213× | 1.94% | PASS |
| ac_reads | `index_join_scan` | 3.43ms | 4.58ms | 1.337× | 6.87% | PASS |
| ac_reads | `types_table_scan` | 759.80ms | 837.50ms | 1.102× | 2.77% | PASS |
| ac_reads | `table_scan` | 880.17ms | 904.76ms | 1.028× | 2.73% | PASS |
| ac_reads | `oltp_read_only` | 83.80ms | 92.13ms | 1.099× | 1.20% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 35.76ms | 81.62ms | 2.282× | 4.83% | PASS |
| ac_writes | `oltp_insert_ac` | 39.67ms | 92.18ms | 2.323× | 6.16% | PASS |
| ac_writes | `oltp_update_index_ac` | 39.85ms | 102.95ms | 2.583× | 7.41% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 35.37ms | 90.98ms | 2.572× | 7.96% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 38.34ms | 98.56ms | 2.571× | 9.42% | PASS |
| ac_writes | `oltp_write_only_ac` | 38.45ms | 95.08ms | 2.472× | 6.71% | PASS |
| ac_writes | `types_delete_insert_ac` | 31.57ms | 91.68ms | 2.904× | 5.89% | PASS |
| ac_writes | `oltp_read_write_ac` | 41.47ms | 102.36ms | 2.468× | 5.38% | PASS |

</details>

<details>
<summary>blobpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 20.50ms | 24.27ms | 1.184× | 0.98% | PASS |
| mem_reads | `oltp_range_select` | 10.31ms | 10.01ms | 0.970× | 1.41% | PASS |
| mem_reads | `oltp_sum_range` | 10.34ms | 9.72ms | 0.940× | 1.34% | PASS |
| mem_reads | `oltp_order_range` | 2.23ms | 2.27ms | 1.022× | 1.41% | PASS |
| mem_reads | `oltp_distinct_range` | 2.86ms | 2.94ms | 1.028× | 1.21% | PASS |
| mem_reads | `oltp_index_scan` | 3.30ms | 4.38ms | 1.328× | 1.35% | PASS |
| mem_reads | `select_random_points` | 14.39ms | 16.79ms | 1.167× | 0.88% | PASS |
| mem_reads | `select_random_ranges` | 2.97ms | 3.82ms | 1.288× | 1.17% | PASS |
| mem_reads | `covering_index_scan` | 2.81ms | 3.17ms | 1.128× | 3.27% | PASS |
| mem_reads | `groupby_scan` | 23.08ms | 24.46ms | 1.060× | 0.68% | PASS |
| mem_reads | `index_join` | 5.23ms | 6.73ms | 1.289× | 1.31% | PASS |
| mem_reads | `index_join_scan` | 3.28ms | 4.75ms | 1.450× | 3.43% | PASS |
| mem_reads | `types_table_scan` | 801.17ms | 885.87ms | 1.106× | 0.86% | PASS |
| mem_reads | `table_scan` | 929.76ms | 967.37ms | 1.040× | 1.55% | PASS |
| mem_reads | `oltp_read_only` | 79.64ms | 88.16ms | 1.107× | 0.84% | PASS |
| mem_writes | `oltp_bulk_insert` | 136.10ms | 204.16ms | 1.500× | 0.36% | PASS |
| mem_writes | `oltp_insert` | 12.98ms | 25.58ms | 1.970× | 1.05% | PASS |
| mem_writes | `oltp_update_index` | 48.76ms | 96.02ms | 1.969× | 1.36% | PASS |
| mem_writes | `oltp_update_non_index` | 32.95ms | 59.74ms | 1.813× | 0.80% | PASS |
| mem_writes | `oltp_delete_insert` | 34.18ms | 73.28ms | 2.144× | 1.06% | PASS |
| mem_writes | `oltp_write_only` | 19.35ms | 43.36ms | 2.241× | 1.12% | PASS |
| mem_writes | `types_delete_insert` | 20.82ms | 36.93ms | 1.774× | 1.32% | PASS |
| mem_writes | `oltp_read_write` | 55.94ms | 94.51ms | 1.690× | 0.99% | PASS |
| file_reads | `oltp_point_select` | 41.81ms | 31.35ms | 0.750× | 1.03% | PASS |
| file_reads | `oltp_range_select` | 12.43ms | 10.75ms | 0.865× | 1.46% | PASS |
| file_reads | `oltp_sum_range` | 12.51ms | 10.50ms | 0.839× | 2.25% | PASS |
| file_reads | `oltp_order_range` | 2.48ms | 2.38ms | 0.961× | 2.26% | PASS |
| file_reads | `oltp_distinct_range` | 3.15ms | 3.07ms | 0.974× | 1.41% | PASS |
| file_reads | `oltp_index_scan` | 5.55ms | 5.26ms | 0.948× | 1.30% | PASS |
| file_reads | `select_random_points` | 16.75ms | 17.57ms | 1.049× | 1.49% | PASS |
| file_reads | `select_random_ranges` | 5.09ms | 4.42ms | 0.869× | 1.82% | PASS |
| file_reads | `covering_index_scan` | 5.05ms | 3.88ms | 0.768× | 1.54% | PASS |
| file_reads | `groupby_scan` | 23.27ms | 24.76ms | 1.064× | 0.57% | PASS |
| file_reads | `index_join` | 6.63ms | 7.72ms | 1.165× | 2.07% | PASS |
| file_reads | `index_join_scan` | 3.70ms | 5.06ms | 1.368× | 2.72% | PASS |
| file_reads | `types_table_scan` | 808.03ms | 898.71ms | 1.112× | 0.80% | PASS |
| file_reads | `table_scan` | 938.51ms | 978.86ms | 1.043× | 3.54% | PASS |
| file_reads | `oltp_read_only` | 117.96ms | 103.90ms | 0.881× | 1.19% | PASS |
| file_writes | `oltp_bulk_insert` | 147.31ms | 221.42ms | 1.503× | 0.88% | PASS |
| file_writes | `oltp_insert` | 18.29ms | 32.88ms | 1.798× | 1.38% | PASS |
| file_writes | `oltp_update_index` | 65.26ms | 113.93ms | 1.746× | 2.04% | PASS |
| file_writes | `oltp_update_non_index` | 46.43ms | 72.31ms | 1.557× | 2.28% | PASS |
| file_writes | `oltp_delete_insert` | 48.35ms | 87.22ms | 1.804× | 1.38% | PASS |
| file_writes | `oltp_write_only` | 31.56ms | 56.21ms | 1.781× | 2.13% | PASS |
| file_writes | `types_delete_insert` | 31.02ms | 46.93ms | 1.513× | 1.90% | PASS |
| file_writes | `oltp_read_write` | 68.57ms | 105.62ms | 1.540× | 1.42% | PASS |
| ac_reads | `oltp_point_select` | 27.38ms | 31.41ms | 1.147× | 0.97% | PASS |
| ac_reads | `oltp_range_select` | 11.11ms | 10.70ms | 0.963× | 1.46% | PASS |
| ac_reads | `oltp_sum_range` | 11.23ms | 10.46ms | 0.932× | 1.76% | PASS |
| ac_reads | `oltp_order_range` | 2.36ms | 2.35ms | 0.999× | 1.72% | PASS |
| ac_reads | `oltp_distinct_range` | 3.01ms | 3.04ms | 1.008× | 1.72% | PASS |
| ac_reads | `oltp_index_scan` | 4.24ms | 5.27ms | 1.244× | 2.22% | PASS |
| ac_reads | `select_random_points` | 15.50ms | 17.60ms | 1.136× | 1.22% | PASS |
| ac_reads | `select_random_ranges` | 3.81ms | 4.40ms | 1.156× | 2.12% | PASS |
| ac_reads | `covering_index_scan` | 3.61ms | 3.89ms | 1.077× | 1.63% | PASS |
| ac_reads | `groupby_scan` | 23.25ms | 24.80ms | 1.067× | 0.46% | PASS |
| ac_reads | `index_join` | 5.94ms | 7.83ms | 1.318× | 2.42% | PASS |
| ac_reads | `index_join_scan` | 3.67ms | 4.89ms | 1.331× | 3.15% | PASS |
| ac_reads | `types_table_scan` | 802.75ms | 893.76ms | 1.113× | 0.75% | PASS |
| ac_reads | `table_scan` | 897.38ms | 968.42ms | 1.079× | 1.40% | PASS |
| ac_reads | `oltp_read_only` | 90.26ms | 99.04ms | 1.097× | 0.75% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 8.70ms | 30.23ms | 3.476× | 4.66% | PASS |
| ac_writes | `oltp_insert_ac` | 9.76ms | 42.84ms | 4.390× | 3.33% | PASS |
| ac_writes | `oltp_update_index_ac` | 10.61ms | 47.76ms | 4.503× | 4.13% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 8.81ms | 37.17ms | 4.218× | 6.06% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 9.57ms | 44.59ms | 4.659× | 4.20% | PASS |
| ac_writes | `oltp_write_only_ac` | 9.66ms | 43.30ms | 4.482× | 3.78% | PASS |
| ac_writes | `types_delete_insert_ac` | 8.59ms | 38.61ms | 4.496× | 6.51% | PASS |
| ac_writes | `oltp_read_write_ac` | 12.65ms | 48.15ms | 3.805× | 3.57% | PASS |

</details>

<details>
<summary>compositepk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 20.66ms | 24.63ms | 1.192× | 1.26% | PASS |
| mem_reads | `oltp_range_select` | 13.72ms | 14.15ms | 1.032× | 1.28% | PASS |
| mem_reads | `oltp_sum_range` | 13.29ms | 13.33ms | 1.003× | 1.01% | PASS |
| mem_reads | `oltp_order_range` | 2.61ms | 2.71ms | 1.038× | 1.23% | PASS |
| mem_reads | `oltp_distinct_range` | 3.28ms | 3.37ms | 1.029× | 0.81% | PASS |
| mem_reads | `oltp_index_scan` | 3.27ms | 4.40ms | 1.346× | 1.44% | PASS |
| mem_reads | `select_random_points` | 19.95ms | 23.05ms | 1.156× | 0.81% | PASS |
| mem_reads | `select_random_ranges` | 5.24ms | 6.08ms | 1.161× | 0.98% | PASS |
| mem_reads | `covering_index_scan` | 2.61ms | 3.05ms | 1.169× | 1.46% | PASS |
| mem_reads | `groupby_scan` | 25.71ms | 27.76ms | 1.080× | 0.40% | PASS |
| mem_reads | `index_join` | 5.89ms | 7.94ms | 1.347× | 1.13% | PASS |
| mem_reads | `index_join_scan` | 2.94ms | 4.47ms | 1.522× | 1.74% | PASS |
| mem_reads | `types_table_scan` | 801.24ms | 888.90ms | 1.109× | 0.67% | PASS |
| mem_reads | `table_scan` | 908.89ms | 968.69ms | 1.066× | 1.36% | PASS |
| mem_reads | `oltp_read_only` | 96.48ms | 108.00ms | 1.119× | 0.72% | PASS |
| mem_writes | `oltp_bulk_insert` | 144.63ms | 207.04ms | 1.432× | 0.63% | PASS |
| mem_writes | `oltp_insert` | 12.16ms | 22.83ms | 1.878× | 0.77% | PASS |
| mem_writes | `oltp_update_index` | 45.71ms | 81.89ms | 1.791× | 0.80% | PASS |
| mem_writes | `oltp_update_non_index` | 32.20ms | 55.91ms | 1.736× | 0.90% | PASS |
| mem_writes | `oltp_delete_insert` | 32.78ms | 64.02ms | 1.953× | 1.38% | PASS |
| mem_writes | `oltp_write_only` | 18.05ms | 38.86ms | 2.153× | 0.73% | PASS |
| mem_writes | `types_delete_insert` | 20.54ms | 35.22ms | 1.715× | 0.94% | PASS |
| mem_writes | `oltp_read_write` | 64.39ms | 99.22ms | 1.541× | 0.59% | PASS |
| file_reads | `oltp_point_select` | 43.05ms | 32.47ms | 0.754× | 0.73% | PASS |
| file_reads | `oltp_range_select` | 15.84ms | 14.98ms | 0.946× | 0.94% | PASS |
| file_reads | `oltp_sum_range` | 15.39ms | 14.24ms | 0.925× | 1.11% | PASS |
| file_reads | `oltp_order_range` | 2.85ms | 2.82ms | 0.986× | 1.89% | PASS |
| file_reads | `oltp_distinct_range` | 3.52ms | 3.48ms | 0.989× | 1.24% | PASS |
| file_reads | `oltp_index_scan` | 5.50ms | 5.21ms | 0.947× | 1.75% | PASS |
| file_reads | `select_random_points` | 22.19ms | 23.96ms | 1.080× | 0.70% | PASS |
| file_reads | `select_random_ranges` | 7.40ms | 6.77ms | 0.914× | 0.99% | PASS |
| file_reads | `covering_index_scan` | 4.82ms | 3.64ms | 0.756× | 1.35% | PASS |
| file_reads | `groupby_scan` | 25.91ms | 27.83ms | 1.074× | 0.58% | PASS |
| file_reads | `index_join` | 7.12ms | 8.23ms | 1.156× | 1.04% | PASS |
| file_reads | `index_join_scan` | 3.11ms | 4.56ms | 1.466× | 3.05% | PASS |
| file_reads | `types_table_scan` | 802.24ms | 890.74ms | 1.110× | 0.52% | PASS |
| file_reads | `table_scan` | 899.67ms | 965.58ms | 1.073× | 0.84% | PASS |
| file_reads | `oltp_read_only` | 124.25ms | 117.01ms | 0.942× | 0.76% | PASS |
| file_writes | `oltp_bulk_insert` | 152.51ms | 218.68ms | 1.434× | 0.71% | PASS |
| file_writes | `oltp_insert` | 15.15ms | 28.45ms | 1.877× | 1.37% | PASS |
| file_writes | `oltp_update_index` | 60.42ms | 97.85ms | 1.619× | 1.05% | PASS |
| file_writes | `oltp_update_non_index` | 44.18ms | 68.15ms | 1.543× | 1.21% | PASS |
| file_writes | `oltp_delete_insert` | 45.66ms | 77.66ms | 1.701× | 1.94% | PASS |
| file_writes | `oltp_write_only` | 27.36ms | 47.80ms | 1.747× | 2.72% | PASS |
| file_writes | `types_delete_insert` | 28.06ms | 41.20ms | 1.468× | 1.96% | PASS |
| file_writes | `oltp_read_write` | 74.98ms | 109.04ms | 1.454× | 1.07% | PASS |
| ac_reads | `oltp_point_select` | 28.00ms | 32.13ms | 1.147× | 0.70% | PASS |
| ac_reads | `oltp_range_select` | 14.46ms | 14.95ms | 1.034× | 1.06% | PASS |
| ac_reads | `oltp_sum_range` | 14.49ms | 14.37ms | 0.992× | 1.76% | PASS |
| ac_reads | `oltp_order_range` | 2.77ms | 2.83ms | 1.022× | 1.71% | PASS |
| ac_reads | `oltp_distinct_range` | 3.45ms | 3.52ms | 1.021× | 1.48% | PASS |
| ac_reads | `oltp_index_scan` | 4.17ms | 5.30ms | 1.270× | 1.52% | PASS |
| ac_reads | `select_random_points` | 20.53ms | 23.75ms | 1.157× | 0.71% | PASS |
| ac_reads | `select_random_ranges` | 5.99ms | 6.84ms | 1.142× | 1.09% | PASS |
| ac_reads | `covering_index_scan` | 3.36ms | 3.69ms | 1.099× | 1.35% | PASS |
| ac_reads | `groupby_scan` | 25.74ms | 27.80ms | 1.080× | 0.44% | PASS |
| ac_reads | `index_join` | 6.50ms | 8.58ms | 1.320× | 1.21% | PASS |
| ac_reads | `index_join_scan` | 3.21ms | 4.65ms | 1.450× | 2.12% | PASS |
| ac_reads | `types_table_scan` | 807.11ms | 895.35ms | 1.109× | 0.62% | PASS |
| ac_reads | `table_scan` | 912.89ms | 973.12ms | 1.066× | 2.27% | PASS |
| ac_reads | `oltp_read_only` | 108.20ms | 118.89ms | 1.099× | 1.44% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 8.62ms | 29.61ms | 3.434× | 5.24% | PASS |
| ac_writes | `oltp_insert_ac` | 9.71ms | 41.72ms | 4.295× | 5.41% | PASS |
| ac_writes | `oltp_update_index_ac` | 10.48ms | 49.20ms | 4.693× | 3.33% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 9.02ms | 36.13ms | 4.006× | 6.11% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 9.53ms | 43.47ms | 4.562× | 6.45% | PASS |
| ac_writes | `oltp_write_only_ac` | 9.69ms | 43.66ms | 4.506× | 5.72% | PASS |
| ac_writes | `types_delete_insert_ac` | 8.58ms | 37.23ms | 4.337× | 6.64% | PASS |
| ac_writes | `oltp_read_write_ac` | 13.20ms | 48.40ms | 3.666× | 3.62% | PASS |

</details>

## Version-control latency

Wall time: 1m 35s. Samples per benchmark: 101.

| Benchmark | Median | Ceiling | Ceiling used | MAD | Result |
|---|---:|---:|---:|---:|---|
| `status_clean_many_tables` | 54.54ms | 200.00ms | 27.3% | 0.91% | PASS |
| `status_dirty_many_tables` | 56.42ms | 200.00ms | 28.2% | 0.86% | PASS |
| `diff_regular_working_one_table` | 51.46ms | 150.00ms | 34.3% | 1.16% | PASS |
| `diff_regular_working_many_tables` | 60.26ms | 200.00ms | 30.1% | 1.02% | PASS |
| `diff_stat_working_many_tables` | 58.19ms | 200.00ms | 29.1% | 1.22% | PASS |
| `diff_schema_working_many_tables` | 58.17ms | 200.00ms | 29.1% | 1.07% | PASS |
| `branch_list_many_branches` | 14.52ms | 100.00ms | 14.5% | 2.46% | PASS |
| `branch_create_delete` | 16.88ms | 100.00ms | 16.9% | 4.82% | PASS |
| `checkout_branch_clean` | 81.10ms | 200.00ms | 40.5% | 7.38% | PASS |
| `merge_data_no_conflicts` | 28.39ms | 150.00ms | 18.9% | 9.29% | PASS |
| `merge_schema_no_conflicts` | 14.86ms | 100.00ms | 14.9% | 2.51% | PASS |
| `merge_data_conflicts` | 58.06ms | 250.00ms | 23.2% | 1.37% | PASS |
| `merge_data_conflicts_with_resolve` | 57.89ms | 250.00ms | 23.2% | 1.27% | PASS |

Version-control ceiling result: **PASS**.

## Reproducing

The workload definitions live in `test/sysbench_compare*.sh` and `test/vc_perf_ceiling.sh`. The nightly workflow retains the complete raw samples and generated reports as Actions artifacts for 30 days.
