# DoltLite Performance Report

> Nightly result: **PASS**
>
> Generated: 2026-12-05 19:43 UTC
>
> Commit: [`c741ef549a0c986248e405c3eee0625ff3b55613`](https://github.com/dolthub/doltlite/commit/c741ef549a0c986248e405c3eee0625ff3b55613)
>
> Runner: ubuntu26 20261129.15.1
>
> [GitHub Actions run](https://github.com/mannyrivera2010/doltlite/actions/runs/47553064762)

This report compares optimized DoltLite against stock SQLite on the same GitHub-hosted runner. Baseline and candidate execution order alternates on each repetition. Reported timings are medians; MAD is the median absolute deviation and describes run-to-run noise.

## SQL workload summary

| Key shape | Workloads | Samples/workload | Wall time | SQLite median total | DoltLite median total | Ratio | Median paired-ratio MAD | Result |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| int | 69 | 55 | 1h 12m 48s | 8.77s | 11.47s | 1.308× | 1.56% | **PASS** |
| textpk | 69 | 55 | 1h 6m 32s | 6.64s | 7.36s | 1.108× | 1.31% | **PASS** |
| blobpk | 69 | 55 | 1h 20m 12s | 9.24s | 10.68s | 1.155× | 1.47% | **PASS** |
| compositepk | 69 | 55 | 55m 33s | 6.92s | 8.07s | 1.167× | 1.30% | **PASS** |

The absolute ceiling is 2.5× per ordinary workload and 2.0× for a section average. Durable autocommit writes use 10.0× and 5.0× ceilings respectively.

<details>
<summary>int workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 26.37ms | 29.94ms | 1.136× | 2.09% | PASS |
| mem_reads | `oltp_range_select` | 11.67ms | 12.35ms | 1.059× | 2.13% | PASS |
| mem_reads | `oltp_sum_range` | 10.34ms | 12.24ms | 1.184× | 1.36% | PASS |
| mem_reads | `oltp_order_range` | 2.81ms | 3.08ms | 1.100× | 0.80% | PASS |
| mem_reads | `oltp_distinct_range` | 3.75ms | 4.21ms | 1.121× | 0.86% | PASS |
| mem_reads | `oltp_index_scan` | 4.15ms | 5.45ms | 1.315× | 1.56% | PASS |
| mem_reads | `select_random_points` | 12.26ms | 11.39ms | 0.929× | 4.04% | PASS |
| mem_reads | `select_random_ranges` | 3.30ms | 4.03ms | 1.220× | 1.22% | PASS |
| mem_reads | `covering_index_scan` | 4.18ms | 4.37ms | 1.045× | 1.37% | PASS |
| mem_reads | `groupby_scan` | 31.70ms | 36.10ms | 1.139× | 2.37% | PASS |
| mem_reads | `index_join` | 6.12ms | 8.20ms | 1.341× | 2.11% | PASS |
| mem_reads | `index_join_scan` | 3.44ms | 4.36ms | 1.270× | 1.82% | PASS |
| mem_reads | `types_table_scan` | 1.04s | 1.31s | 1.263× | 0.68% | PASS |
| mem_reads | `table_scan` | 1.15s | 1.43s | 1.250× | 0.60% | PASS |
| mem_reads | `oltp_read_only` | 106.68ms | 124.70ms | 1.169× | 1.00% | PASS |
| mem_writes | `oltp_bulk_insert` | 180.81ms | 252.70ms | 1.398× | 0.88% | PASS |
| mem_writes | `oltp_insert` | 15.29ms | 28.20ms | 1.844× | 0.91% | PASS |
| mem_writes | `oltp_update_index` | 50.83ms | 106.44ms | 2.094× | 1.78% | PASS |
| mem_writes | `oltp_update_non_index` | 34.55ms | 61.46ms | 1.779× | 1.61% | PASS |
| mem_writes | `oltp_delete_insert` | 44.74ms | 80.73ms | 1.804× | 1.20% | PASS |
| mem_writes | `oltp_write_only` | 21.82ms | 46.86ms | 2.147× | 1.61% | PASS |
| mem_writes | `types_delete_insert` | 25.76ms | 42.64ms | 1.655× | 1.28% | PASS |
| mem_writes | `oltp_read_write` | 69.20ms | 111.15ms | 1.606× | 2.17% | PASS |
| file_reads | `oltp_point_select` | 93.48ms | 52.61ms | 0.563× | 0.81% | PASS |
| file_reads | `oltp_range_select` | 18.12ms | 14.85ms | 0.819× | 1.64% | PASS |
| file_reads | `oltp_sum_range` | 17.09ms | 14.78ms | 0.865× | 1.24% | PASS |
| file_reads | `oltp_order_range` | 3.55ms | 3.40ms | 0.959× | 1.68% | PASS |
| file_reads | `oltp_distinct_range` | 4.51ms | 4.53ms | 1.004× | 0.93% | PASS |
| file_reads | `oltp_index_scan` | 11.05ms | 7.93ms | 0.718× | 1.38% | PASS |
| file_reads | `select_random_points` | 18.03ms | 13.76ms | 0.763× | 2.27% | PASS |
| file_reads | `select_random_ranges` | 10.10ms | 6.41ms | 0.634× | 1.10% | PASS |
| file_reads | `covering_index_scan` | 11.19ms | 6.81ms | 0.609× | 1.10% | PASS |
| file_reads | `groupby_scan` | 32.48ms | 36.53ms | 1.125× | 2.49% | PASS |
| file_reads | `index_join` | 10.04ms | 9.83ms | 0.979× | 1.51% | PASS |
| file_reads | `index_join_scan` | 4.38ms | 4.88ms | 1.114× | 2.09% | PASS |
| file_reads | `types_table_scan` | 1.04s | 1.34s | 1.290× | 0.60% | PASS |
| file_reads | `table_scan` | 1.15s | 1.43s | 1.242× | 0.64% | PASS |
| file_reads | `oltp_read_only` | 208.30ms | 160.26ms | 0.769× | 0.93% | PASS |
| file_writes | `oltp_bulk_insert` | 192.92ms | 272.45ms | 1.412× | 1.19% | PASS |
| file_writes | `oltp_insert` | 22.01ms | 34.83ms | 1.583× | 2.06% | PASS |
| file_writes | `oltp_update_index` | 79.41ms | 134.62ms | 1.695× | 2.03% | PASS |
| file_writes | `oltp_update_non_index` | 60.54ms | 86.05ms | 1.421× | 1.88% | PASS |
| file_writes | `oltp_delete_insert` | 70.11ms | 107.25ms | 1.530× | 1.58% | PASS |
| file_writes | `oltp_write_only` | 45.21ms | 65.40ms | 1.447× | 1.94% | PASS |
| file_writes | `types_delete_insert` | 41.63ms | 52.97ms | 1.272× | 1.88% | PASS |
| file_writes | `oltp_read_write` | 96.30ms | 130.78ms | 1.358× | 2.09% | PASS |
| ac_reads | `oltp_point_select` | 48.43ms | 53.35ms | 1.102× | 1.34% | PASS |
| ac_reads | `oltp_range_select` | 13.99ms | 14.95ms | 1.068× | 1.76% | PASS |
| ac_reads | `oltp_sum_range` | 12.58ms | 14.91ms | 1.185× | 1.97% | PASS |
| ac_reads | `oltp_order_range` | 3.03ms | 3.39ms | 1.119× | 1.55% | PASS |
| ac_reads | `oltp_distinct_range` | 4.03ms | 4.50ms | 1.117× | 1.32% | PASS |
| ac_reads | `oltp_index_scan` | 6.39ms | 8.01ms | 1.253× | 1.36% | PASS |
| ac_reads | `select_random_points` | 13.72ms | 13.96ms | 1.018× | 2.84% | PASS |
| ac_reads | `select_random_ranges` | 5.42ms | 6.43ms | 1.187× | 1.56% | PASS |
| ac_reads | `covering_index_scan` | 6.54ms | 6.86ms | 1.048× | 2.31% | PASS |
| ac_reads | `groupby_scan` | 31.85ms | 36.56ms | 1.148× | 1.38% | PASS |
| ac_reads | `index_join` | 7.47ms | 9.89ms | 1.323× | 1.54% | PASS |
| ac_reads | `index_join_scan` | 3.86ms | 4.94ms | 1.280× | 1.43% | PASS |
| ac_reads | `types_table_scan` | 1.04s | 1.34s | 1.286× | 0.71% | PASS |
| ac_reads | `table_scan` | 1.15s | 1.43s | 1.240× | 0.79% | PASS |
| ac_reads | `oltp_read_only` | 141.43ms | 160.54ms | 1.135× | 1.25% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 20.69ms | 62.58ms | 3.024× | 6.02% | PASS |
| ac_writes | `oltp_insert_ac` | 23.04ms | 79.72ms | 3.461× | 6.91% | PASS |
| ac_writes | `oltp_update_index_ac` | 24.79ms | 94.54ms | 3.813× | 5.28% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 21.38ms | 73.64ms | 3.444× | 7.61% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 22.86ms | 83.55ms | 3.654× | 6.55% | PASS |
| ac_writes | `oltp_write_only_ac` | 23.50ms | 84.02ms | 3.575× | 6.10% | PASS |
| ac_writes | `types_delete_insert_ac` | 20.26ms | 73.57ms | 3.632× | 9.44% | PASS |
| ac_writes | `oltp_read_write_ac` | 27.92ms | 90.02ms | 3.224× | 5.64% | PASS |

</details>

<details>
<summary>textpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 16.54ms | 20.04ms | 1.212× | 1.90% | PASS |
| mem_reads | `oltp_range_select` | 7.43ms | 7.91ms | 1.064× | 4.00% | PASS |
| mem_reads | `oltp_sum_range` | 7.21ms | 7.99ms | 1.108× | 4.05% | PASS |
| mem_reads | `oltp_order_range` | 1.75ms | 1.87ms | 1.067× | 2.85% | PASS |
| mem_reads | `oltp_distinct_range` | 2.27ms | 2.35ms | 1.035× | 2.17% | PASS |
| mem_reads | `oltp_index_scan` | 2.46ms | 3.40ms | 1.385× | 1.95% | PASS |
| mem_reads | `select_random_points` | 10.35ms | 12.53ms | 1.210× | 3.04% | PASS |
| mem_reads | `select_random_ranges` | 2.26ms | 3.13ms | 1.386× | 2.34% | PASS |
| mem_reads | `covering_index_scan` | 2.38ms | 2.46ms | 1.032× | 0.91% | PASS |
| mem_reads | `groupby_scan` | 19.11ms | 19.91ms | 1.042× | 2.17% | PASS |
| mem_reads | `index_join` | 4.13ms | 5.07ms | 1.228× | 1.21% | PASS |
| mem_reads | `index_join_scan` | 2.34ms | 3.96ms | 1.690× | 2.33% | PASS |
| mem_reads | `types_table_scan` | 676.30ms | 719.25ms | 1.064× | 0.69% | PASS |
| mem_reads | `table_scan` | 778.82ms | 803.67ms | 1.032× | 0.55% | PASS |
| mem_reads | `oltp_read_only` | 64.13ms | 69.56ms | 1.085× | 1.41% | PASS |
| mem_writes | `oltp_bulk_insert` | 131.50ms | 200.78ms | 1.527× | 0.58% | PASS |
| mem_writes | `oltp_insert` | 12.45ms | 24.77ms | 1.989× | 0.57% | PASS |
| mem_writes | `oltp_update_index` | 41.99ms | 87.47ms | 2.083× | 0.90% | PASS |
| mem_writes | `oltp_update_non_index` | 30.69ms | 58.31ms | 1.900× | 1.72% | PASS |
| mem_writes | `oltp_delete_insert` | 30.28ms | 67.36ms | 2.224× | 1.16% | PASS |
| mem_writes | `oltp_write_only` | 17.72ms | 42.74ms | 2.412× | 0.86% | PASS |
| mem_writes | `types_delete_insert` | 20.40ms | 36.28ms | 1.778× | 1.47% | PASS |
| mem_writes | `oltp_read_write` | 47.22ms | 80.85ms | 1.712× | 1.13% | PASS |
| file_reads | `oltp_point_select` | 69.72ms | 38.52ms | 0.553× | 0.60% | PASS |
| file_reads | `oltp_range_select` | 14.04ms | 9.86ms | 0.702× | 1.20% | PASS |
| file_reads | `oltp_sum_range` | 13.99ms | 10.07ms | 0.720× | 1.15% | PASS |
| file_reads | `oltp_order_range` | 2.73ms | 2.12ms | 0.776× | 0.69% | PASS |
| file_reads | `oltp_distinct_range` | 3.24ms | 2.60ms | 0.803× | 0.89% | PASS |
| file_reads | `oltp_index_scan` | 8.57ms | 5.55ms | 0.648× | 0.88% | PASS |
| file_reads | `select_random_points` | 17.44ms | 14.57ms | 0.836× | 1.47% | PASS |
| file_reads | `select_random_ranges` | 8.13ms | 5.08ms | 0.625× | 0.68% | PASS |
| file_reads | `covering_index_scan` | 9.17ms | 4.55ms | 0.497× | 1.08% | PASS |
| file_reads | `groupby_scan` | 20.85ms | 20.32ms | 0.975× | 0.71% | PASS |
| file_reads | `index_join` | 8.10ms | 6.37ms | 0.787× | 1.91% | PASS |
| file_reads | `index_join_scan` | 4.09ms | 4.23ms | 1.033× | 1.16% | PASS |
| file_reads | `types_table_scan` | 677.27ms | 719.09ms | 1.062× | 0.60% | PASS |
| file_reads | `table_scan` | 783.00ms | 801.91ms | 1.024× | 0.69% | PASS |
| file_reads | `oltp_read_only` | 137.56ms | 94.68ms | 0.688× | 0.78% | PASS |
| file_writes | `oltp_bulk_insert` | 189.65ms | 279.08ms | 1.472× | 1.19% | PASS |
| file_writes | `oltp_insert` | 49.37ms | 49.12ms | 0.995× | 8.14% | PASS |
| file_writes | `oltp_update_index` | 187.94ms | 179.75ms | 0.956× | 2.31% | PASS |
| file_writes | `oltp_update_non_index` | 130.76ms | 123.89ms | 0.947× | 2.70% | PASS |
| file_writes | `oltp_delete_insert` | 151.77ms | 146.91ms | 0.968× | 3.77% | PASS |
| file_writes | `oltp_write_only` | 117.88ms | 99.17ms | 0.841× | 3.65% | PASS |
| file_writes | `types_delete_insert` | 86.66ms | 78.49ms | 0.906× | 8.68% | PASS |
| file_writes | `oltp_read_write` | 148.17ms | 137.57ms | 0.928× | 4.75% | PASS |
| ac_reads | `oltp_point_select` | 34.33ms | 38.45ms | 1.120× | 0.90% | PASS |
| ac_reads | `oltp_range_select` | 10.11ms | 9.85ms | 0.975× | 1.14% | PASS |
| ac_reads | `oltp_sum_range` | 9.93ms | 9.98ms | 1.005× | 1.31% | PASS |
| ac_reads | `oltp_order_range` | 2.27ms | 2.12ms | 0.934× | 1.26% | PASS |
| ac_reads | `oltp_distinct_range` | 2.78ms | 2.59ms | 0.933× | 1.22% | PASS |
| ac_reads | `oltp_index_scan` | 4.68ms | 5.56ms | 1.187× | 1.55% | PASS |
| ac_reads | `select_random_points` | 13.46ms | 14.48ms | 1.075× | 1.06% | PASS |
| ac_reads | `select_random_ranges` | 4.44ms | 5.04ms | 1.135× | 1.00% | PASS |
| ac_reads | `covering_index_scan` | 4.67ms | 4.56ms | 0.976× | 1.78% | PASS |
| ac_reads | `groupby_scan` | 20.05ms | 20.21ms | 1.008× | 0.57% | PASS |
| ac_reads | `index_join` | 5.71ms | 6.38ms | 1.117× | 1.47% | PASS |
| ac_reads | `index_join_scan` | 3.72ms | 4.25ms | 1.140× | 1.69% | PASS |
| ac_reads | `types_table_scan` | 676.56ms | 722.36ms | 1.068× | 0.65% | PASS |
| ac_reads | `table_scan` | 784.21ms | 804.95ms | 1.026× | 0.74% | PASS |
| ac_reads | `oltp_read_only` | 88.81ms | 95.24ms | 1.072× | 0.57% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 24.43ms | 49.53ms | 2.027× | 7.13% | PASS |
| ac_writes | `oltp_insert_ac` | 27.48ms | 59.92ms | 2.180× | 6.26% | PASS |
| ac_writes | `oltp_update_index_ac` | 28.39ms | 71.08ms | 2.504× | 4.88% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 24.55ms | 58.58ms | 2.386× | 7.50% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 26.63ms | 67.12ms | 2.521× | 8.18% | PASS |
| ac_writes | `oltp_write_only_ac` | 26.71ms | 65.31ms | 2.445× | 5.96% | PASS |
| ac_writes | `types_delete_insert_ac` | 18.35ms | 57.48ms | 3.132× | 4.31% | PASS |
| ac_writes | `oltp_read_write_ac` | 29.68ms | 68.12ms | 2.295× | 2.30% | PASS |

</details>

<details>
<summary>blobpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 26.28ms | 32.59ms | 1.240× | 1.18% | PASS |
| mem_reads | `oltp_range_select` | 11.73ms | 12.58ms | 1.073× | 1.58% | PASS |
| mem_reads | `oltp_sum_range` | 11.56ms | 12.64ms | 1.094× | 1.84% | PASS |
| mem_reads | `oltp_order_range` | 2.61ms | 2.87ms | 1.099× | 1.13% | PASS |
| mem_reads | `oltp_distinct_range` | 3.45ms | 3.76ms | 1.091× | 0.96% | PASS |
| mem_reads | `oltp_index_scan` | 4.04ms | 5.58ms | 1.380× | 1.68% | PASS |
| mem_reads | `select_random_points` | 17.24ms | 20.87ms | 1.211× | 1.36% | PASS |
| mem_reads | `select_random_ranges` | 3.40ms | 4.64ms | 1.367× | 1.47% | PASS |
| mem_reads | `covering_index_scan` | 3.92ms | 4.20ms | 1.070× | 1.79% | PASS |
| mem_reads | `groupby_scan` | 29.97ms | 32.28ms | 1.077× | 0.56% | PASS |
| mem_reads | `index_join` | 6.09ms | 8.99ms | 1.476× | 1.37% | PASS |
| mem_reads | `index_join_scan` | 3.59ms | 5.30ms | 1.476× | 2.11% | PASS |
| mem_reads | `types_table_scan` | 1.07s | 1.18s | 1.107× | 0.79% | PASS |
| mem_reads | `table_scan` | 1.31s | 1.29s | 0.985× | 0.51% | PASS |
| mem_reads | `oltp_read_only` | 114.05ms | 128.05ms | 1.123× | 0.98% | PASS |
| mem_writes | `oltp_bulk_insert` | 205.99ms | 297.00ms | 1.442× | 0.65% | PASS |
| mem_writes | `oltp_insert` | 18.30ms | 35.28ms | 1.928× | 1.30% | PASS |
| mem_writes | `oltp_update_index` | 64.57ms | 128.03ms | 1.983× | 1.68% | PASS |
| mem_writes | `oltp_update_non_index` | 42.30ms | 76.16ms | 1.801× | 1.03% | PASS |
| mem_writes | `oltp_delete_insert` | 43.50ms | 93.81ms | 2.157× | 0.92% | PASS |
| mem_writes | `oltp_write_only` | 23.63ms | 55.11ms | 2.332× | 0.83% | PASS |
| mem_writes | `types_delete_insert` | 27.55ms | 48.77ms | 1.770× | 0.94% | PASS |
| mem_writes | `oltp_read_write` | 75.80ms | 126.45ms | 1.668× | 1.13% | PASS |
| file_reads | `oltp_point_select` | 55.89ms | 43.16ms | 0.772× | 0.90% | PASS |
| file_reads | `oltp_range_select` | 15.07ms | 13.73ms | 0.911× | 1.64% | PASS |
| file_reads | `oltp_sum_range` | 14.53ms | 13.75ms | 0.946× | 1.95% | PASS |
| file_reads | `oltp_order_range` | 3.06ms | 3.04ms | 0.994× | 1.61% | PASS |
| file_reads | `oltp_distinct_range` | 3.84ms | 3.91ms | 1.020× | 1.05% | PASS |
| file_reads | `oltp_index_scan` | 7.25ms | 6.70ms | 0.924× | 1.57% | PASS |
| file_reads | `select_random_points` | 20.39ms | 21.90ms | 1.074× | 1.51% | PASS |
| file_reads | `select_random_ranges` | 6.42ms | 5.69ms | 0.886× | 1.40% | PASS |
| file_reads | `covering_index_scan` | 7.13ms | 5.24ms | 0.734× | 0.93% | PASS |
| file_reads | `groupby_scan` | 30.49ms | 32.57ms | 1.068× | 0.56% | PASS |
| file_reads | `index_join` | 8.23ms | 9.76ms | 1.186× | 1.97% | PASS |
| file_reads | `index_join_scan` | 4.09ms | 5.37ms | 1.314× | 1.89% | PASS |
| file_reads | `types_table_scan` | 1.06s | 1.17s | 1.105× | 0.56% | PASS |
| file_reads | `table_scan` | 1.29s | 1.28s | 0.987× | 0.48% | PASS |
| file_reads | `oltp_read_only` | 154.68ms | 140.50ms | 0.908× | 1.07% | PASS |
| file_writes | `oltp_bulk_insert` | 220.22ms | 314.86ms | 1.430× | 1.14% | PASS |
| file_writes | `oltp_insert` | 25.22ms | 43.89ms | 1.740× | 2.03% | PASS |
| file_writes | `oltp_update_index` | 84.77ms | 146.66ms | 1.730× | 1.34% | PASS |
| file_writes | `oltp_update_non_index` | 60.16ms | 93.00ms | 1.546× | 1.26% | PASS |
| file_writes | `oltp_delete_insert` | 64.19ms | 112.38ms | 1.751× | 1.49% | PASS |
| file_writes | `oltp_write_only` | 40.79ms | 72.57ms | 1.779× | 1.89% | PASS |
| file_writes | `types_delete_insert` | 42.27ms | 62.79ms | 1.486× | 1.50% | PASS |
| file_writes | `oltp_read_write` | 99.69ms | 149.19ms | 1.497× | 1.13% | PASS |
| ac_reads | `oltp_point_select` | 36.99ms | 44.06ms | 1.191× | 0.90% | PASS |
| ac_reads | `oltp_range_select` | 13.63ms | 14.07ms | 1.033× | 1.62% | PASS |
| ac_reads | `oltp_sum_range` | 12.50ms | 13.68ms | 1.094× | 1.50% | PASS |
| ac_reads | `oltp_order_range` | 2.87ms | 3.06ms | 1.065× | 2.26% | PASS |
| ac_reads | `oltp_distinct_range` | 3.68ms | 3.95ms | 1.073× | 1.73% | PASS |
| ac_reads | `oltp_index_scan` | 5.42ms | 6.83ms | 1.259× | 2.08% | PASS |
| ac_reads | `select_random_points` | 18.08ms | 22.03ms | 1.218× | 1.82% | PASS |
| ac_reads | `select_random_ranges` | 4.50ms | 5.73ms | 1.274× | 1.45% | PASS |
| ac_reads | `covering_index_scan` | 5.39ms | 5.35ms | 0.993× | 1.92% | PASS |
| ac_reads | `groupby_scan` | 30.49ms | 32.68ms | 1.072× | 0.79% | PASS |
| ac_reads | `index_join` | 7.53ms | 10.18ms | 1.352× | 1.56% | PASS |
| ac_reads | `index_join_scan` | 3.98ms | 5.57ms | 1.399× | 2.16% | PASS |
| ac_reads | `types_table_scan` | 1.07s | 1.18s | 1.101× | 0.52% | PASS |
| ac_reads | `table_scan` | 1.31s | 1.29s | 0.985× | 0.45% | PASS |
| ac_reads | `oltp_read_only` | 129.04ms | 144.28ms | 1.118× | 0.67% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 16.25ms | 49.35ms | 3.036× | 6.37% | PASS |
| ac_writes | `oltp_insert_ac` | 18.95ms | 68.81ms | 3.631× | 9.29% | PASS |
| ac_writes | `oltp_update_index_ac` | 20.78ms | 88.07ms | 4.237× | 12.71% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 17.02ms | 66.22ms | 3.891× | 12.00% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 17.58ms | 68.00ms | 3.867× | 7.86% | PASS |
| ac_writes | `oltp_write_only_ac` | 18.81ms | 67.40ms | 3.583× | 4.82% | PASS |
| ac_writes | `types_delete_insert_ac` | 15.75ms | 59.69ms | 3.789× | 8.24% | PASS |
| ac_writes | `oltp_read_write_ac` | 22.50ms | 73.22ms | 3.253× | 4.46% | PASS |

</details>

<details>
<summary>compositepk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 21.21ms | 25.23ms | 1.189× | 0.84% | PASS |
| mem_reads | `oltp_range_select` | 14.02ms | 14.28ms | 1.019× | 0.79% | PASS |
| mem_reads | `oltp_sum_range` | 13.53ms | 13.41ms | 0.991× | 0.80% | PASS |
| mem_reads | `oltp_order_range` | 2.67ms | 2.76ms | 1.033× | 1.65% | PASS |
| mem_reads | `oltp_distinct_range` | 3.34ms | 3.43ms | 1.027× | 0.68% | PASS |
| mem_reads | `oltp_index_scan` | 3.31ms | 4.51ms | 1.362× | 1.45% | PASS |
| mem_reads | `select_random_points` | 19.97ms | 23.09ms | 1.156× | 0.68% | PASS |
| mem_reads | `select_random_ranges` | 5.26ms | 6.12ms | 1.163× | 1.03% | PASS |
| mem_reads | `covering_index_scan` | 2.61ms | 3.05ms | 1.169× | 1.46% | PASS |
| mem_reads | `groupby_scan` | 25.72ms | 27.76ms | 1.079× | 0.48% | PASS |
| mem_reads | `index_join` | 5.93ms | 8.19ms | 1.381× | 0.98% | PASS |
| mem_reads | `index_join_scan` | 3.01ms | 4.66ms | 1.545× | 1.62% | PASS |
| mem_reads | `types_table_scan` | 807.58ms | 897.05ms | 1.111× | 2.60% | PASS |
| mem_reads | `table_scan` | 933.90ms | 977.42ms | 1.047× | 4.18% | PASS |
| mem_reads | `oltp_read_only` | 99.51ms | 108.72ms | 1.093× | 0.93% | PASS |
| mem_writes | `oltp_bulk_insert` | 145.51ms | 209.45ms | 1.439× | 0.40% | PASS |
| mem_writes | `oltp_insert` | 12.21ms | 22.98ms | 1.882× | 0.61% | PASS |
| mem_writes | `oltp_update_index` | 46.23ms | 82.57ms | 1.786× | 0.87% | PASS |
| mem_writes | `oltp_update_non_index` | 32.55ms | 56.60ms | 1.739× | 1.13% | PASS |
| mem_writes | `oltp_delete_insert` | 33.31ms | 65.34ms | 1.961× | 0.92% | PASS |
| mem_writes | `oltp_write_only` | 18.52ms | 40.25ms | 2.173× | 0.97% | PASS |
| mem_writes | `types_delete_insert` | 21.10ms | 36.31ms | 1.721× | 0.89% | PASS |
| mem_writes | `oltp_read_write` | 67.71ms | 103.28ms | 1.525× | 1.40% | PASS |
| file_reads | `oltp_point_select` | 43.95ms | 33.31ms | 0.758× | 0.88% | PASS |
| file_reads | `oltp_range_select` | 16.13ms | 15.07ms | 0.935× | 0.72% | PASS |
| file_reads | `oltp_sum_range` | 15.61ms | 14.30ms | 0.916× | 0.83% | PASS |
| file_reads | `oltp_order_range` | 2.91ms | 2.84ms | 0.977× | 1.33% | PASS |
| file_reads | `oltp_distinct_range` | 3.55ms | 3.51ms | 0.990× | 1.87% | PASS |
| file_reads | `oltp_index_scan` | 5.54ms | 5.37ms | 0.968× | 1.39% | PASS |
| file_reads | `select_random_points` | 22.31ms | 24.20ms | 1.084× | 1.00% | PASS |
| file_reads | `select_random_ranges` | 7.49ms | 6.90ms | 0.921× | 1.03% | PASS |
| file_reads | `covering_index_scan` | 4.80ms | 3.69ms | 0.769× | 1.30% | PASS |
| file_reads | `groupby_scan` | 25.88ms | 27.86ms | 1.076× | 0.40% | PASS |
| file_reads | `index_join` | 7.17ms | 8.68ms | 1.210× | 1.30% | PASS |
| file_reads | `index_join_scan` | 3.34ms | 4.78ms | 1.432× | 2.41% | PASS |
| file_reads | `types_table_scan` | 812.93ms | 904.61ms | 1.113× | 2.05% | PASS |
| file_reads | `table_scan` | 948.09ms | 975.65ms | 1.029× | 4.46% | PASS |
| file_reads | `oltp_read_only` | 131.91ms | 121.20ms | 0.919× | 2.13% | PASS |
| file_writes | `oltp_bulk_insert` | 153.89ms | 222.44ms | 1.445× | 0.74% | PASS |
| file_writes | `oltp_insert` | 15.40ms | 29.07ms | 1.888× | 1.38% | PASS |
| file_writes | `oltp_update_index` | 61.41ms | 100.12ms | 1.630× | 1.78% | PASS |
| file_writes | `oltp_update_non_index` | 45.98ms | 70.61ms | 1.536× | 1.64% | PASS |
| file_writes | `oltp_delete_insert` | 47.26ms | 80.95ms | 1.713× | 1.29% | PASS |
| file_writes | `oltp_write_only` | 30.05ms | 51.99ms | 1.730× | 1.32% | PASS |
| file_writes | `types_delete_insert` | 29.45ms | 44.17ms | 1.500× | 1.54% | PASS |
| file_writes | `oltp_read_write` | 79.41ms | 114.28ms | 1.439× | 1.64% | PASS |
| ac_reads | `oltp_point_select` | 28.94ms | 33.34ms | 1.152× | 0.78% | PASS |
| ac_reads | `oltp_range_select` | 15.19ms | 15.25ms | 1.004× | 1.08% | PASS |
| ac_reads | `oltp_sum_range` | 14.65ms | 14.39ms | 0.982× | 1.20% | PASS |
| ac_reads | `oltp_order_range` | 2.81ms | 2.86ms | 1.019× | 1.63% | PASS |
| ac_reads | `oltp_distinct_range` | 3.50ms | 3.56ms | 1.017× | 1.74% | PASS |
| ac_reads | `oltp_index_scan` | 4.23ms | 5.46ms | 1.292× | 1.71% | PASS |
| ac_reads | `select_random_points` | 20.96ms | 24.30ms | 1.159× | 1.14% | PASS |
| ac_reads | `select_random_ranges` | 6.05ms | 6.89ms | 1.140× | 1.16% | PASS |
| ac_reads | `covering_index_scan` | 3.40ms | 3.79ms | 1.113× | 1.20% | PASS |
| ac_reads | `groupby_scan` | 25.84ms | 27.89ms | 1.079× | 0.52% | PASS |
| ac_reads | `index_join` | 6.46ms | 8.53ms | 1.319× | 1.33% | PASS |
| ac_reads | `index_join_scan` | 3.24ms | 4.71ms | 1.454× | 1.95% | PASS |
| ac_reads | `types_table_scan` | 805.95ms | 894.91ms | 1.110× | 0.74% | PASS |
| ac_reads | `table_scan` | 930.19ms | 968.98ms | 1.042× | 1.38% | PASS |
| ac_reads | `oltp_read_only` | 109.15ms | 119.29ms | 1.093× | 1.02% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 8.75ms | 29.51ms | 3.371× | 5.94% | PASS |
| ac_writes | `oltp_insert_ac` | 10.02ms | 42.53ms | 4.246× | 4.40% | PASS |
| ac_writes | `oltp_update_index_ac` | 12.14ms | 51.84ms | 4.270× | 6.88% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 9.06ms | 36.72ms | 4.052× | 6.24% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 9.84ms | 44.70ms | 4.544× | 5.75% | PASS |
| ac_writes | `oltp_write_only_ac` | 9.90ms | 44.65ms | 4.508× | 3.95% | PASS |
| ac_writes | `types_delete_insert_ac` | 8.64ms | 37.41ms | 4.329× | 5.10% | PASS |
| ac_writes | `oltp_read_write_ac` | 13.40ms | 49.54ms | 3.698× | 3.33% | PASS |

</details>

## Version-control latency

Wall time: 1m 35s. Samples per benchmark: 101.

| Benchmark | Median | Ceiling | Ceiling used | MAD | Result |
|---|---:|---:|---:|---:|---|
| `status_clean_many_tables` | 55.17ms | 200.00ms | 27.6% | 1.85% | PASS |
| `status_dirty_many_tables` | 57.52ms | 200.00ms | 28.8% | 1.17% | PASS |
| `diff_regular_working_one_table` | 52.61ms | 150.00ms | 35.1% | 0.69% | PASS |
| `diff_regular_working_many_tables` | 59.16ms | 200.00ms | 29.6% | 1.10% | PASS |
| `diff_stat_working_many_tables` | 58.93ms | 200.00ms | 29.5% | 1.39% | PASS |
| `diff_schema_working_many_tables` | 60.06ms | 200.00ms | 30.0% | 0.92% | PASS |
| `branch_list_many_branches` | 15.30ms | 100.00ms | 15.3% | 2.38% | PASS |
| `branch_create_delete` | 16.96ms | 100.00ms | 17.0% | 2.12% | PASS |
| `checkout_branch_clean` | 71.99ms | 200.00ms | 36.0% | 2.21% | PASS |
| `merge_data_no_conflicts` | 24.80ms | 150.00ms | 16.5% | 2.26% | PASS |
| `merge_schema_no_conflicts` | 14.23ms | 100.00ms | 14.2% | 2.25% | PASS |
| `merge_data_conflicts` | 60.46ms | 250.00ms | 24.2% | 1.05% | PASS |
| `merge_data_conflicts_with_resolve` | 61.14ms | 250.00ms | 24.5% | 1.27% | PASS |

Version-control ceiling result: **PASS**.

## Reproducing

The workload definitions live in `test/sysbench_compare*.sh` and `test/vc_perf_ceiling.sh`. The nightly workflow retains the complete raw samples and generated reports as Actions artifacts for 30 days.
