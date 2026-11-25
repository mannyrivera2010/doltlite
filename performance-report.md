# DoltLite Performance Report

> Nightly result: **PASS**
>
> Generated: 2026-11-25 21:07 UTC
>
> Commit: [`c741ef549a0c986248e405c3eee0625ff3b55613`](https://github.com/dolthub/doltlite/commit/c741ef549a0c986248e405c3eee0625ff3b55613)
>
> Runner: ubuntu26 20261116.202.1
>
> [GitHub Actions run](https://github.com/mannyrivera2010/doltlite/actions/runs/45685953451)

This report compares optimized DoltLite against stock SQLite on the same GitHub-hosted runner. Baseline and candidate execution order alternates on each repetition. Reported timings are medians; MAD is the median absolute deviation and describes run-to-run noise.

## SQL workload summary

| Key shape | Workloads | Samples/workload | Wall time | SQLite median total | DoltLite median total | Ratio | Median paired-ratio MAD | Result |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| int | 69 | 55 | 1h 10m 52s | 8.76s | 10.57s | 1.207× | 1.14% | **PASS** |
| textpk | 69 | 55 | 1h 32m 48s | 9.84s | 11.73s | 1.192× | 1.79% | **PASS** |
| blobpk | 69 | 55 | 55m 46s | 6.60s | 7.79s | 1.180× | 1.39% | **PASS** |
| compositepk | 69 | 55 | 1h 27m 15s | 9.73s | 11.89s | 1.222× | 1.59% | **PASS** |

The absolute ceiling is 2.5× per ordinary workload and 2.0× for a section average. Durable autocommit writes use 10.0× and 5.0× ceilings respectively.

<details>
<summary>int workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 22.13ms | 24.02ms | 1.085× | 0.84% | PASS |
| mem_reads | `oltp_range_select` | 9.68ms | 11.36ms | 1.174× | 1.29% | PASS |
| mem_reads | `oltp_sum_range` | 9.13ms | 10.88ms | 1.192× | 0.91% | PASS |
| mem_reads | `oltp_order_range` | 2.50ms | 2.78ms | 1.110× | 1.14% | PASS |
| mem_reads | `oltp_distinct_range` | 3.36ms | 3.74ms | 1.114× | 1.68% | PASS |
| mem_reads | `oltp_index_scan` | 3.63ms | 4.36ms | 1.203× | 0.98% | PASS |
| mem_reads | `select_random_points` | 11.08ms | 10.78ms | 0.972× | 1.41% | PASS |
| mem_reads | `select_random_ranges` | 3.00ms | 3.39ms | 1.129× | 1.34% | PASS |
| mem_reads | `covering_index_scan` | 3.39ms | 3.46ms | 1.021× | 1.58% | PASS |
| mem_reads | `groupby_scan` | 30.84ms | 33.34ms | 1.081× | 0.53% | PASS |
| mem_reads | `index_join` | 5.41ms | 7.25ms | 1.339× | 0.97% | PASS |
| mem_reads | `index_join_scan` | 2.94ms | 4.14ms | 1.410× | 1.13% | PASS |
| mem_reads | `types_table_scan` | 1.00s | 1.19s | 1.187× | 0.23% | PASS |
| mem_reads | `table_scan` | 1.14s | 1.28s | 1.127× | 0.32% | PASS |
| mem_reads | `oltp_read_only` | 93.25ms | 108.03ms | 1.159× | 0.71% | PASS |
| mem_writes | `oltp_bulk_insert` | 142.58ms | 200.11ms | 1.404× | 0.53% | PASS |
| mem_writes | `oltp_insert` | 12.95ms | 23.36ms | 1.804× | 0.80% | PASS |
| mem_writes | `oltp_update_index` | 45.26ms | 92.88ms | 2.052× | 1.22% | PASS |
| mem_writes | `oltp_update_non_index` | 29.26ms | 51.65ms | 1.765× | 0.91% | PASS |
| mem_writes | `oltp_delete_insert` | 39.61ms | 67.97ms | 1.716× | 0.88% | PASS |
| mem_writes | `oltp_write_only` | 18.92ms | 39.37ms | 2.081× | 1.04% | PASS |
| mem_writes | `types_delete_insert` | 21.82ms | 35.57ms | 1.630× | 0.87% | PASS |
| mem_writes | `oltp_read_write` | 57.16ms | 93.54ms | 1.636× | 0.99% | PASS |
| file_reads | `oltp_point_select` | 51.13ms | 33.02ms | 0.646× | 0.81% | PASS |
| file_reads | `oltp_range_select` | 12.97ms | 12.54ms | 0.967× | 1.12% | PASS |
| file_reads | `oltp_sum_range` | 12.56ms | 12.12ms | 0.965× | 1.26% | PASS |
| file_reads | `oltp_order_range` | 2.91ms | 2.97ms | 1.019× | 1.31% | PASS |
| file_reads | `oltp_distinct_range` | 3.80ms | 3.93ms | 1.035× | 1.06% | PASS |
| file_reads | `oltp_index_scan` | 6.95ms | 5.77ms | 0.831× | 1.82% | PASS |
| file_reads | `select_random_points` | 14.82ms | 12.17ms | 0.821× | 0.94% | PASS |
| file_reads | `select_random_ranges` | 6.16ms | 4.41ms | 0.717× | 1.80% | PASS |
| file_reads | `covering_index_scan` | 6.55ms | 4.66ms | 0.711× | 1.51% | PASS |
| file_reads | `groupby_scan` | 31.11ms | 33.38ms | 1.073× | 0.80% | PASS |
| file_reads | `index_join` | 7.29ms | 8.28ms | 1.135× | 1.39% | PASS |
| file_reads | `index_join_scan` | 3.39ms | 4.43ms | 1.306× | 1.63% | PASS |
| file_reads | `types_table_scan` | 1.00s | 1.20s | 1.195× | 0.26% | PASS |
| file_reads | `table_scan` | 1.14s | 1.29s | 1.130× | 0.34% | PASS |
| file_reads | `oltp_read_only` | 134.87ms | 121.13ms | 0.898× | 0.66% | PASS |
| file_writes | `oltp_bulk_insert` | 194.18ms | 260.36ms | 1.341× | 1.36% | PASS |
| file_writes | `oltp_insert` | 27.72ms | 40.51ms | 1.461× | 2.79% | PASS |
| file_writes | `oltp_update_index` | 150.15ms | 166.46ms | 1.109× | 1.41% | PASS |
| file_writes | `oltp_update_non_index` | 121.43ms | 111.50ms | 0.918× | 1.43% | PASS |
| file_writes | `oltp_delete_insert` | 130.53ms | 133.62ms | 1.024× | 1.32% | PASS |
| file_writes | `oltp_write_only` | 96.65ms | 90.36ms | 0.935× | 1.17% | PASS |
| file_writes | `types_delete_insert` | 83.90ms | 70.91ms | 0.845× | 2.05% | PASS |
| file_writes | `oltp_read_write` | 135.84ms | 144.54ms | 1.064× | 1.37% | PASS |
| ac_reads | `oltp_point_select` | 31.96ms | 33.28ms | 1.041× | 0.92% | PASS |
| ac_reads | `oltp_range_select` | 11.09ms | 12.62ms | 1.137× | 1.03% | PASS |
| ac_reads | `oltp_sum_range` | 10.69ms | 12.20ms | 1.141× | 0.68% | PASS |
| ac_reads | `oltp_order_range` | 2.73ms | 2.99ms | 1.093× | 1.37% | PASS |
| ac_reads | `oltp_distinct_range` | 3.60ms | 3.95ms | 1.097× | 1.01% | PASS |
| ac_reads | `oltp_index_scan` | 5.02ms | 5.78ms | 1.151× | 1.54% | PASS |
| ac_reads | `select_random_points` | 13.07ms | 12.22ms | 0.935× | 0.74% | PASS |
| ac_reads | `select_random_ranges` | 4.21ms | 4.44ms | 1.054× | 1.47% | PASS |
| ac_reads | `covering_index_scan` | 4.64ms | 4.81ms | 1.035× | 1.09% | PASS |
| ac_reads | `groupby_scan` | 31.24ms | 33.57ms | 1.075× | 0.69% | PASS |
| ac_reads | `index_join` | 6.34ms | 8.32ms | 1.311× | 1.47% | PASS |
| ac_reads | `index_join_scan` | 3.24ms | 4.43ms | 1.367× | 1.44% | PASS |
| ac_reads | `types_table_scan` | 1.01s | 1.20s | 1.192× | 0.33% | PASS |
| ac_reads | `table_scan` | 1.18s | 1.31s | 1.105× | 0.98% | PASS |
| ac_reads | `oltp_read_only` | 108.88ms | 122.48ms | 1.125× | 0.82% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 28.59ms | 76.57ms | 2.678× | 6.03% | PASS |
| ac_writes | `oltp_insert_ac` | 30.72ms | 91.06ms | 2.964× | 5.69% | PASS |
| ac_writes | `oltp_update_index_ac` | 31.67ms | 103.31ms | 3.262× | 5.72% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 29.07ms | 84.02ms | 2.891× | 3.91% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 30.20ms | 94.34ms | 3.124× | 3.23% | PASS |
| ac_writes | `oltp_write_only_ac` | 30.54ms | 93.81ms | 3.072× | 5.24% | PASS |
| ac_writes | `types_delete_insert_ac` | 28.36ms | 86.58ms | 3.052× | 6.03% | PASS |
| ac_writes | `oltp_read_write_ac` | 34.87ms | 103.19ms | 2.960× | 4.26% | PASS |

</details>

<details>
<summary>textpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 30.41ms | 37.73ms | 1.240× | 2.28% | PASS |
| mem_reads | `oltp_range_select` | 14.80ms | 14.82ms | 1.001× | 2.51% | PASS |
| mem_reads | `oltp_sum_range` | 12.81ms | 14.37ms | 1.122× | 2.05% | PASS |
| mem_reads | `oltp_order_range` | 3.19ms | 3.25ms | 1.020× | 1.14% | PASS |
| mem_reads | `oltp_distinct_range` | 4.17ms | 4.37ms | 1.049× | 1.10% | PASS |
| mem_reads | `oltp_index_scan` | 4.68ms | 6.47ms | 1.381× | 1.13% | PASS |
| mem_reads | `select_random_points` | 18.59ms | 21.44ms | 1.153× | 2.39% | PASS |
| mem_reads | `select_random_ranges` | 4.10ms | 5.34ms | 1.303× | 1.64% | PASS |
| mem_reads | `covering_index_scan` | 5.13ms | 4.83ms | 0.942× | 2.62% | PASS |
| mem_reads | `groupby_scan` | 34.18ms | 37.05ms | 1.084× | 2.37% | PASS |
| mem_reads | `index_join` | 7.35ms | 10.04ms | 1.366× | 2.56% | PASS |
| mem_reads | `index_join_scan` | 4.59ms | 5.39ms | 1.174× | 3.29% | PASS |
| mem_reads | `types_table_scan` | 1.09s | 1.25s | 1.146× | 0.82% | PASS |
| mem_reads | `table_scan` | 1.29s | 1.36s | 1.054× | 1.15% | PASS |
| mem_reads | `oltp_read_only` | 124.95ms | 138.88ms | 1.111× | 1.00% | PASS |
| mem_writes | `oltp_bulk_insert` | 232.16ms | 360.81ms | 1.554× | 1.14% | PASS |
| mem_writes | `oltp_insert` | 21.57ms | 40.65ms | 1.885× | 0.87% | PASS |
| mem_writes | `oltp_update_index` | 72.36ms | 140.01ms | 1.935× | 1.48% | PASS |
| mem_writes | `oltp_update_non_index` | 49.04ms | 91.17ms | 1.859× | 1.27% | PASS |
| mem_writes | `oltp_delete_insert` | 51.07ms | 108.44ms | 2.123× | 1.22% | PASS |
| mem_writes | `oltp_write_only` | 29.39ms | 65.23ms | 2.220× | 1.03% | PASS |
| mem_writes | `types_delete_insert` | 33.36ms | 58.91ms | 1.766× | 1.31% | PASS |
| mem_writes | `oltp_read_write` | 88.84ms | 145.19ms | 1.634× | 1.64% | PASS |
| file_reads | `oltp_point_select` | 99.84ms | 61.58ms | 0.617× | 1.13% | PASS |
| file_reads | `oltp_range_select` | 21.96ms | 17.07ms | 0.777× | 2.59% | PASS |
| file_reads | `oltp_sum_range` | 19.95ms | 16.69ms | 0.836× | 1.68% | PASS |
| file_reads | `oltp_order_range` | 3.98ms | 3.54ms | 0.889× | 2.38% | PASS |
| file_reads | `oltp_distinct_range` | 5.01ms | 4.66ms | 0.929× | 1.49% | PASS |
| file_reads | `oltp_index_scan` | 11.85ms | 8.89ms | 0.750× | 1.38% | PASS |
| file_reads | `select_random_points` | 26.02ms | 23.76ms | 0.913× | 1.91% | PASS |
| file_reads | `select_random_ranges` | 10.96ms | 7.71ms | 0.704× | 1.03% | PASS |
| file_reads | `covering_index_scan` | 12.10ms | 7.21ms | 0.596× | 2.57% | PASS |
| file_reads | `groupby_scan` | 34.61ms | 36.33ms | 1.050× | 2.23% | PASS |
| file_reads | `index_join` | 11.38ms | 11.35ms | 0.997× | 1.96% | PASS |
| file_reads | `index_join_scan` | 5.58ms | 5.85ms | 1.049× | 2.77% | PASS |
| file_reads | `types_table_scan` | 1.08s | 1.24s | 1.157× | 1.01% | PASS |
| file_reads | `table_scan` | 1.27s | 1.35s | 1.068× | 0.99% | PASS |
| file_reads | `oltp_read_only` | 227.45ms | 175.28ms | 0.771× | 0.96% | PASS |
| file_writes | `oltp_bulk_insert` | 249.24ms | 390.94ms | 1.569× | 0.82% | PASS |
| file_writes | `oltp_insert` | 48.07ms | 53.88ms | 1.121× | 20.36% | PASS |
| file_writes | `oltp_update_index` | 115.08ms | 174.72ms | 1.518× | 1.15% | PASS |
| file_writes | `oltp_update_non_index` | 99.63ms | 118.09ms | 1.185× | 7.66% | PASS |
| file_writes | `oltp_delete_insert` | 89.70ms | 138.18ms | 1.540× | 1.62% | PASS |
| file_writes | `oltp_write_only` | 96.19ms | 89.71ms | 0.933× | 8.28% | PASS |
| file_writes | `types_delete_insert` | 55.47ms | 77.36ms | 1.395× | 1.19% | PASS |
| file_writes | `oltp_read_write` | 142.44ms | 168.41ms | 1.182× | 3.62% | PASS |
| ac_reads | `oltp_point_select` | 53.15ms | 61.71ms | 1.161× | 1.05% | PASS |
| ac_reads | `oltp_range_select` | 17.78ms | 17.05ms | 0.959× | 2.07% | PASS |
| ac_reads | `oltp_sum_range` | 15.62ms | 16.74ms | 1.072× | 1.79% | PASS |
| ac_reads | `oltp_order_range` | 3.54ms | 3.53ms | 0.998× | 2.01% | PASS |
| ac_reads | `oltp_distinct_range` | 4.50ms | 4.65ms | 1.032× | 1.30% | PASS |
| ac_reads | `oltp_index_scan` | 7.38ms | 8.95ms | 1.213× | 1.43% | PASS |
| ac_reads | `select_random_points` | 21.48ms | 23.87ms | 1.111× | 2.09% | PASS |
| ac_reads | `select_random_ranges` | 6.49ms | 7.71ms | 1.187× | 1.22% | PASS |
| ac_reads | `covering_index_scan` | 8.25ms | 7.24ms | 0.878× | 2.63% | PASS |
| ac_reads | `groupby_scan` | 34.17ms | 37.16ms | 1.088× | 2.45% | PASS |
| ac_reads | `index_join` | 9.22ms | 11.36ms | 1.233× | 3.00% | PASS |
| ac_reads | `index_join_scan` | 5.36ms | 5.90ms | 1.100× | 2.55% | PASS |
| ac_reads | `types_table_scan` | 1.08s | 1.24s | 1.150× | 0.87% | PASS |
| ac_reads | `table_scan` | 1.27s | 1.35s | 1.067× | 1.24% | PASS |
| ac_reads | `oltp_read_only` | 159.99ms | 175.37ms | 1.096× | 1.39% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 20.18ms | 61.39ms | 3.041× | 4.55% | PASS |
| ac_writes | `oltp_insert_ac` | 23.68ms | 76.73ms | 3.240× | 4.71% | PASS |
| ac_writes | `oltp_update_index_ac` | 26.73ms | 94.26ms | 3.526× | 4.42% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 21.59ms | 72.75ms | 3.370× | 6.19% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 23.91ms | 84.36ms | 3.529× | 6.08% | PASS |
| ac_writes | `oltp_write_only_ac` | 23.39ms | 82.80ms | 3.540× | 6.22% | PASS |
| ac_writes | `types_delete_insert_ac` | 20.69ms | 73.89ms | 3.572× | 10.07% | PASS |
| ac_writes | `oltp_read_write_ac` | 29.66ms | 92.27ms | 3.111× | 4.59% | PASS |

</details>

<details>
<summary>blobpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 19.34ms | 22.77ms | 1.177× | 1.53% | PASS |
| mem_reads | `oltp_range_select` | 9.59ms | 9.45ms | 0.984× | 2.72% | PASS |
| mem_reads | `oltp_sum_range` | 9.72ms | 9.23ms | 0.950× | 2.43% | PASS |
| mem_reads | `oltp_order_range` | 2.16ms | 2.20ms | 1.019× | 1.84% | PASS |
| mem_reads | `oltp_distinct_range` | 2.83ms | 2.90ms | 1.022× | 1.35% | PASS |
| mem_reads | `oltp_index_scan` | 3.22ms | 4.16ms | 1.294× | 2.04% | PASS |
| mem_reads | `select_random_points` | 12.67ms | 15.25ms | 1.203× | 2.81% | PASS |
| mem_reads | `select_random_ranges` | 2.66ms | 3.44ms | 1.296× | 4.54% | PASS |
| mem_reads | `covering_index_scan` | 2.77ms | 2.80ms | 1.011× | 1.62% | PASS |
| mem_reads | `groupby_scan` | 22.92ms | 24.29ms | 1.060× | 0.46% | PASS |
| mem_reads | `index_join` | 5.29ms | 6.80ms | 1.286× | 0.75% | PASS |
| mem_reads | `index_join_scan` | 3.24ms | 4.65ms | 1.433× | 2.93% | PASS |
| mem_reads | `types_table_scan` | 799.98ms | 880.98ms | 1.101× | 0.57% | PASS |
| mem_reads | `table_scan` | 885.35ms | 959.66ms | 1.084× | 0.76% | PASS |
| mem_reads | `oltp_read_only` | 77.74ms | 86.75ms | 1.116× | 1.00% | PASS |
| mem_writes | `oltp_bulk_insert` | 134.88ms | 201.25ms | 1.492× | 0.34% | PASS |
| mem_writes | `oltp_insert` | 12.73ms | 24.49ms | 1.924× | 0.46% | PASS |
| mem_writes | `oltp_update_index` | 46.10ms | 87.65ms | 1.901× | 0.76% | PASS |
| mem_writes | `oltp_update_non_index` | 30.45ms | 55.17ms | 1.812× | 1.08% | PASS |
| mem_writes | `oltp_delete_insert` | 30.24ms | 66.02ms | 2.183× | 1.76% | PASS |
| mem_writes | `oltp_write_only` | 18.21ms | 40.43ms | 2.221× | 1.17% | PASS |
| mem_writes | `types_delete_insert` | 20.24ms | 35.55ms | 1.756× | 0.67% | PASS |
| mem_writes | `oltp_read_write` | 52.12ms | 87.97ms | 1.688× | 0.96% | PASS |
| file_reads | `oltp_point_select` | 40.58ms | 30.03ms | 0.740× | 0.73% | PASS |
| file_reads | `oltp_range_select` | 11.30ms | 10.12ms | 0.896× | 2.43% | PASS |
| file_reads | `oltp_sum_range` | 11.35ms | 9.91ms | 0.873× | 1.84% | PASS |
| file_reads | `oltp_order_range` | 2.34ms | 2.26ms | 0.967× | 2.27% | PASS |
| file_reads | `oltp_distinct_range` | 3.00ms | 2.94ms | 0.980× | 1.25% | PASS |
| file_reads | `oltp_index_scan` | 5.37ms | 4.81ms | 0.895× | 1.84% | PASS |
| file_reads | `select_random_points` | 16.18ms | 16.49ms | 1.019× | 2.62% | PASS |
| file_reads | `select_random_ranges` | 4.98ms | 4.14ms | 0.831× | 1.52% | PASS |
| file_reads | `covering_index_scan` | 5.00ms | 3.62ms | 0.724× | 1.58% | PASS |
| file_reads | `groupby_scan` | 22.87ms | 24.32ms | 1.064× | 0.59% | PASS |
| file_reads | `index_join` | 6.49ms | 7.23ms | 1.114× | 1.74% | PASS |
| file_reads | `index_join_scan` | 3.54ms | 4.83ms | 1.364× | 4.71% | PASS |
| file_reads | `types_table_scan` | 799.66ms | 888.10ms | 1.111× | 0.59% | PASS |
| file_reads | `table_scan` | 927.43ms | 964.03ms | 1.039× | 0.67% | PASS |
| file_reads | `oltp_read_only` | 108.11ms | 96.79ms | 0.895× | 0.77% | PASS |
| file_writes | `oltp_bulk_insert` | 144.28ms | 215.53ms | 1.494× | 0.73% | PASS |
| file_writes | `oltp_insert` | 17.58ms | 30.93ms | 1.759× | 0.85% | PASS |
| file_writes | `oltp_update_index` | 61.05ms | 104.07ms | 1.705× | 1.39% | PASS |
| file_writes | `oltp_update_non_index` | 43.47ms | 67.35ms | 1.549× | 1.31% | PASS |
| file_writes | `oltp_delete_insert` | 46.06ms | 81.36ms | 1.766× | 1.04% | PASS |
| file_writes | `oltp_write_only` | 29.57ms | 51.89ms | 1.755× | 1.22% | PASS |
| file_writes | `types_delete_insert` | 29.53ms | 43.16ms | 1.461× | 1.25% | PASS |
| file_writes | `oltp_read_write` | 65.83ms | 100.19ms | 1.522× | 1.80% | PASS |
| ac_reads | `oltp_point_select` | 26.13ms | 29.90ms | 1.144× | 0.89% | PASS |
| ac_reads | `oltp_range_select` | 10.26ms | 10.22ms | 0.996× | 1.88% | PASS |
| ac_reads | `oltp_sum_range` | 10.36ms | 9.96ms | 0.962× | 1.67% | PASS |
| ac_reads | `oltp_order_range` | 2.29ms | 2.26ms | 0.991× | 1.24% | PASS |
| ac_reads | `oltp_distinct_range` | 2.92ms | 2.94ms | 1.009× | 1.32% | PASS |
| ac_reads | `oltp_index_scan` | 3.96ms | 4.76ms | 1.201× | 1.26% | PASS |
| ac_reads | `select_random_points` | 14.57ms | 16.50ms | 1.133× | 1.75% | PASS |
| ac_reads | `select_random_ranges` | 3.54ms | 4.13ms | 1.167× | 1.70% | PASS |
| ac_reads | `covering_index_scan` | 3.53ms | 3.55ms | 1.007× | 1.11% | PASS |
| ac_reads | `groupby_scan` | 22.79ms | 24.35ms | 1.069× | 0.54% | PASS |
| ac_reads | `index_join` | 5.85ms | 7.23ms | 1.236× | 1.25% | PASS |
| ac_reads | `index_join_scan` | 3.53ms | 4.68ms | 1.325× | 3.24% | PASS |
| ac_reads | `types_table_scan` | 794.12ms | 887.88ms | 1.118× | 0.42% | PASS |
| ac_reads | `table_scan` | 924.91ms | 961.99ms | 1.040× | 2.16% | PASS |
| ac_reads | `oltp_read_only` | 88.18ms | 97.05ms | 1.101× | 0.90% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 8.63ms | 28.01ms | 3.246× | 4.37% | PASS |
| ac_writes | `oltp_insert_ac` | 9.62ms | 41.30ms | 4.294× | 4.17% | PASS |
| ac_writes | `oltp_update_index_ac` | 10.48ms | 48.84ms | 4.659× | 2.56% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 8.77ms | 35.10ms | 4.003× | 5.40% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 9.41ms | 43.57ms | 4.631× | 3.31% | PASS |
| ac_writes | `oltp_write_only_ac` | 9.58ms | 43.06ms | 4.497× | 3.65% | PASS |
| ac_writes | `types_delete_insert_ac` | 8.46ms | 37.59ms | 4.441× | 7.37% | PASS |
| ac_writes | `oltp_read_write_ac` | 12.39ms | 47.55ms | 3.838× | 3.76% | PASS |

</details>

<details>
<summary>compositepk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 33.52ms | 41.31ms | 1.232× | 1.97% | PASS |
| mem_reads | `oltp_range_select` | 19.39ms | 21.76ms | 1.122× | 1.63% | PASS |
| mem_reads | `oltp_sum_range` | 17.75ms | 21.12ms | 1.190× | 0.88% | PASS |
| mem_reads | `oltp_order_range` | 3.65ms | 3.95ms | 1.080× | 1.12% | PASS |
| mem_reads | `oltp_distinct_range` | 4.69ms | 5.08ms | 1.083× | 0.89% | PASS |
| mem_reads | `oltp_index_scan` | 4.61ms | 6.14ms | 1.331× | 1.89% | PASS |
| mem_reads | `select_random_points` | 26.26ms | 30.84ms | 1.174× | 1.42% | PASS |
| mem_reads | `select_random_ranges` | 7.71ms | 9.09ms | 1.179× | 1.19% | PASS |
| mem_reads | `covering_index_scan` | 4.16ms | 4.38ms | 1.052× | 2.01% | PASS |
| mem_reads | `groupby_scan` | 37.66ms | 41.83ms | 1.111× | 1.68% | PASS |
| mem_reads | `index_join` | 8.12ms | 10.72ms | 1.320× | 1.92% | PASS |
| mem_reads | `index_join_scan` | 4.06ms | 5.43ms | 1.339× | 2.42% | PASS |
| mem_reads | `types_table_scan` | 1.05s | 1.24s | 1.180× | 0.69% | PASS |
| mem_reads | `table_scan` | 1.23s | 1.35s | 1.101× | 1.55% | PASS |
| mem_reads | `oltp_read_only` | 154.47ms | 175.24ms | 1.134× | 1.29% | PASS |
| mem_writes | `oltp_bulk_insert` | 244.49ms | 361.88ms | 1.480× | 0.89% | PASS |
| mem_writes | `oltp_insert` | 18.84ms | 37.60ms | 1.996× | 0.69% | PASS |
| mem_writes | `oltp_update_index` | 67.08ms | 120.94ms | 1.803× | 1.34% | PASS |
| mem_writes | `oltp_update_non_index` | 50.92ms | 87.86ms | 1.725× | 1.19% | PASS |
| mem_writes | `oltp_delete_insert` | 49.30ms | 100.13ms | 2.031× | 1.26% | PASS |
| mem_writes | `oltp_write_only` | 26.98ms | 61.56ms | 2.281× | 1.62% | PASS |
| mem_writes | `types_delete_insert` | 32.60ms | 56.99ms | 1.748× | 1.64% | PASS |
| mem_writes | `oltp_read_write` | 102.63ms | 161.58ms | 1.574× | 1.37% | PASS |
| file_reads | `oltp_point_select` | 103.36ms | 64.79ms | 0.627× | 1.23% | PASS |
| file_reads | `oltp_range_select` | 27.05ms | 24.63ms | 0.911× | 1.56% | PASS |
| file_reads | `oltp_sum_range` | 25.41ms | 23.97ms | 0.943× | 1.68% | PASS |
| file_reads | `oltp_order_range` | 4.56ms | 4.29ms | 0.940× | 1.60% | PASS |
| file_reads | `oltp_distinct_range` | 5.65ms | 5.49ms | 0.972× | 1.32% | PASS |
| file_reads | `oltp_index_scan` | 12.03ms | 8.87ms | 0.738× | 1.35% | PASS |
| file_reads | `select_random_points` | 35.44ms | 34.76ms | 0.981× | 1.86% | PASS |
| file_reads | `select_random_ranges` | 15.34ms | 11.75ms | 0.766× | 1.26% | PASS |
| file_reads | `covering_index_scan` | 11.56ms | 7.07ms | 0.611× | 1.43% | PASS |
| file_reads | `groupby_scan` | 38.68ms | 42.75ms | 1.105× | 1.69% | PASS |
| file_reads | `index_join` | 12.51ms | 12.81ms | 1.024× | 1.18% | PASS |
| file_reads | `index_join_scan` | 5.11ms | 5.95ms | 1.164× | 1.69% | PASS |
| file_reads | `types_table_scan` | 1.08s | 1.25s | 1.158× | 2.05% | PASS |
| file_reads | `table_scan` | 1.25s | 1.36s | 1.085× | 2.52% | PASS |
| file_reads | `oltp_read_only` | 261.62ms | 213.00ms | 0.814× | 1.40% | PASS |
| file_writes | `oltp_bulk_insert` | 258.67ms | 382.58ms | 1.479× | 1.05% | PASS |
| file_writes | `oltp_insert` | 26.28ms | 48.01ms | 1.827× | 1.70% | PASS |
| file_writes | `oltp_update_index` | 97.69ms | 149.71ms | 1.532× | 1.40% | PASS |
| file_writes | `oltp_update_non_index` | 80.77ms | 112.17ms | 1.389× | 2.00% | PASS |
| file_writes | `oltp_delete_insert` | 81.32ms | 129.75ms | 1.596× | 1.71% | PASS |
| file_writes | `oltp_write_only` | 54.16ms | 84.33ms | 1.557× | 1.75% | PASS |
| file_writes | `types_delete_insert` | 52.25ms | 73.43ms | 1.405× | 1.55% | PASS |
| file_writes | `oltp_read_write` | 135.95ms | 185.39ms | 1.364× | 2.45% | PASS |
| ac_reads | `oltp_point_select` | 56.65ms | 65.10ms | 1.149× | 1.48% | PASS |
| ac_reads | `oltp_range_select` | 22.22ms | 24.62ms | 1.108× | 1.15% | PASS |
| ac_reads | `oltp_sum_range` | 20.59ms | 24.07ms | 1.169× | 1.70% | PASS |
| ac_reads | `oltp_order_range` | 4.04ms | 4.28ms | 1.061× | 1.05% | PASS |
| ac_reads | `oltp_distinct_range` | 5.10ms | 5.48ms | 1.074× | 1.13% | PASS |
| ac_reads | `oltp_index_scan` | 7.22ms | 8.93ms | 1.236× | 1.59% | PASS |
| ac_reads | `select_random_points` | 29.78ms | 34.91ms | 1.172× | 1.58% | PASS |
| ac_reads | `select_random_ranges` | 10.36ms | 11.84ms | 1.143× | 1.85% | PASS |
| ac_reads | `covering_index_scan` | 6.71ms | 7.04ms | 1.049× | 1.40% | PASS |
| ac_reads | `groupby_scan` | 38.14ms | 43.00ms | 1.127× | 1.14% | PASS |
| ac_reads | `index_join` | 9.91ms | 12.93ms | 1.304× | 2.02% | PASS |
| ac_reads | `index_join_scan` | 4.55ms | 5.97ms | 1.312× | 2.03% | PASS |
| ac_reads | `types_table_scan` | 1.05s | 1.24s | 1.177× | 0.68% | PASS |
| ac_reads | `table_scan` | 1.21s | 1.35s | 1.117× | 1.64% | PASS |
| ac_reads | `oltp_read_only` | 188.49ms | 212.00ms | 1.125× | 1.29% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 21.87ms | 61.85ms | 2.828× | 5.95% | PASS |
| ac_writes | `oltp_insert_ac` | 24.05ms | 85.40ms | 3.551× | 7.70% | PASS |
| ac_writes | `oltp_update_index_ac` | 25.44ms | 94.11ms | 3.700× | 4.17% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 21.81ms | 72.84ms | 3.340× | 5.67% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 23.06ms | 84.51ms | 3.665× | 4.00% | PASS |
| ac_writes | `oltp_write_only_ac` | 23.85ms | 84.37ms | 3.538× | 5.74% | PASS |
| ac_writes | `types_delete_insert_ac` | 21.54ms | 76.56ms | 3.554× | 8.94% | PASS |
| ac_writes | `oltp_read_write_ac` | 31.19ms | 93.45ms | 2.996× | 4.38% | PASS |

</details>

## Version-control latency

Wall time: 2m 30s. Samples per benchmark: 101.

| Benchmark | Median | Ceiling | Ceiling used | MAD | Result |
|---|---:|---:|---:|---:|---|
| `status_clean_many_tables` | 90.63ms | 200.00ms | 45.3% | 1.23% | PASS |
| `status_dirty_many_tables` | 93.95ms | 200.00ms | 47.0% | 1.24% | PASS |
| `diff_regular_working_one_table` | 85.49ms | 150.00ms | 57.0% | 1.21% | PASS |
| `diff_regular_working_many_tables` | 98.39ms | 200.00ms | 49.2% | 1.14% | PASS |
| `diff_stat_working_many_tables` | 97.77ms | 200.00ms | 48.9% | 1.10% | PASS |
| `diff_schema_working_many_tables` | 99.46ms | 200.00ms | 49.7% | 0.72% | PASS |
| `branch_list_many_branches` | 23.23ms | 100.00ms | 23.2% | 3.27% | PASS |
| `branch_create_delete` | 25.55ms | 100.00ms | 25.6% | 3.29% | PASS |
| `checkout_branch_clean` | 60.94ms | 200.00ms | 30.5% | 1.56% | PASS |
| `merge_data_no_conflicts` | 30.71ms | 150.00ms | 20.5% | 2.22% | PASS |
| `merge_schema_no_conflicts` | 22.84ms | 100.00ms | 22.8% | 3.34% | PASS |
| `merge_data_conflicts` | 122.43ms | 250.00ms | 49.0% | 0.59% | PASS |
| `merge_data_conflicts_with_resolve` | 122.10ms | 250.00ms | 48.8% | 0.84% | PASS |

Version-control ceiling result: **PASS**.

## Reproducing

The workload definitions live in `test/sysbench_compare*.sh` and `test/vc_perf_ceiling.sh`. The nightly workflow retains the complete raw samples and generated reports as Actions artifacts for 30 days.
