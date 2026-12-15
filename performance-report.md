# DoltLite Performance Report

> Nightly result: **PASS**
>
> Generated: 2026-12-15 08:33 UTC
>
> Commit: [`c741ef549a0c986248e405c3eee0625ff3b55613`](https://github.com/dolthub/doltlite/commit/c741ef549a0c986248e405c3eee0625ff3b55613)
>
> Runner: ubuntu26 20261129.15.1
>
> [GitHub Actions run](https://github.com/mannyrivera2010/doltlite/actions/runs/49483530111)

This report compares optimized DoltLite against stock SQLite on the same GitHub-hosted runner. Baseline and candidate execution order alternates on each repetition. Reported timings are medians; MAD is the median absolute deviation and describes run-to-run noise.

## SQL workload summary

| Key shape | Workloads | Samples/workload | Wall time | SQLite median total | DoltLite median total | Ratio | Median paired-ratio MAD | Result |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| int | 69 | 55 | 44m 36s | 6.16s | 7.42s | 1.205× | 1.53% | **PASS** |
| textpk | 69 | 55 | 1h 33m 30s | 10.46s | 11.85s | 1.133× | 2.15% | **PASS** |
| blobpk | 69 | 55 | 1h 29m 0s | 9.20s | 11.52s | 1.253× | 1.48% | **PASS** |
| compositepk | 69 | 55 | 1h 6m 3s | 7.48s | 8.02s | 1.072× | 2.40% | **PASS** |

The absolute ceiling is 2.5× per ordinary workload and 2.0× for a section average. Durable autocommit writes use 10.0× and 5.0× ceilings respectively.

<details>
<summary>int workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 15.82ms | 17.20ms | 1.087× | 2.32% | PASS |
| mem_reads | `oltp_range_select` | 7.07ms | 8.13ms | 1.149× | 5.42% | PASS |
| mem_reads | `oltp_sum_range` | 6.68ms | 7.87ms | 1.178× | 4.78% | PASS |
| mem_reads | `oltp_order_range` | 1.85ms | 2.02ms | 1.093× | 1.53% | PASS |
| mem_reads | `oltp_distinct_range` | 2.53ms | 2.70ms | 1.066× | 1.53% | PASS |
| mem_reads | `oltp_index_scan` | 2.67ms | 3.24ms | 1.216× | 2.40% | PASS |
| mem_reads | `select_random_points` | 8.36ms | 8.20ms | 0.981× | 4.99% | PASS |
| mem_reads | `select_random_ranges` | 2.18ms | 2.42ms | 1.110× | 4.94% | PASS |
| mem_reads | `covering_index_scan` | 2.56ms | 2.55ms | 0.998× | 0.75% | PASS |
| mem_reads | `groupby_scan` | 22.34ms | 24.14ms | 1.080× | 0.49% | PASS |
| mem_reads | `index_join` | 4.19ms | 5.62ms | 1.342× | 2.00% | PASS |
| mem_reads | `index_join_scan` | 2.22ms | 3.18ms | 1.431× | 4.45% | PASS |
| mem_reads | `types_table_scan` | 768.45ms | 894.04ms | 1.163× | 0.31% | PASS |
| mem_reads | `table_scan` | 874.74ms | 969.07ms | 1.108× | 0.37% | PASS |
| mem_reads | `oltp_read_only` | 68.63ms | 77.66ms | 1.132× | 0.46% | PASS |
| mem_writes | `oltp_bulk_insert` | 104.37ms | 143.70ms | 1.377× | 0.51% | PASS |
| mem_writes | `oltp_insert` | 9.50ms | 16.77ms | 1.764× | 0.64% | PASS |
| mem_writes | `oltp_update_index` | 33.02ms | 68.70ms | 2.080× | 1.51% | PASS |
| mem_writes | `oltp_update_non_index` | 21.36ms | 37.90ms | 1.774× | 1.82% | PASS |
| mem_writes | `oltp_delete_insert` | 29.46ms | 49.46ms | 1.679× | 1.42% | PASS |
| mem_writes | `oltp_write_only` | 14.06ms | 28.80ms | 2.048× | 1.71% | PASS |
| mem_writes | `types_delete_insert` | 16.73ms | 26.46ms | 1.581× | 1.18% | PASS |
| mem_writes | `oltp_read_write` | 43.18ms | 69.01ms | 1.598× | 0.74% | PASS |
| file_reads | `oltp_point_select` | 37.35ms | 24.32ms | 0.651× | 0.77% | PASS |
| file_reads | `oltp_range_select` | 9.80ms | 9.02ms | 0.920× | 2.47% | PASS |
| file_reads | `oltp_sum_range` | 9.38ms | 8.84ms | 0.943× | 1.57% | PASS |
| file_reads | `oltp_order_range` | 2.20ms | 2.12ms | 0.966× | 1.13% | PASS |
| file_reads | `oltp_distinct_range` | 2.76ms | 2.79ms | 1.008× | 1.56% | PASS |
| file_reads | `oltp_index_scan` | 4.97ms | 4.08ms | 0.821× | 2.12% | PASS |
| file_reads | `select_random_points` | 11.15ms | 9.26ms | 0.831× | 3.23% | PASS |
| file_reads | `select_random_ranges` | 4.49ms | 3.17ms | 0.706× | 1.93% | PASS |
| file_reads | `covering_index_scan` | 4.74ms | 3.25ms | 0.686× | 0.79% | PASS |
| file_reads | `groupby_scan` | 22.70ms | 24.15ms | 1.064× | 1.00% | PASS |
| file_reads | `index_join` | 5.42ms | 6.12ms | 1.129× | 0.86% | PASS |
| file_reads | `index_join_scan` | 2.64ms | 3.71ms | 1.408× | 3.42% | PASS |
| file_reads | `types_table_scan` | 769.48ms | 899.52ms | 1.169× | 0.20% | PASS |
| file_reads | `table_scan` | 873.52ms | 969.07ms | 1.109× | 0.35% | PASS |
| file_reads | `oltp_read_only` | 97.73ms | 87.53ms | 0.896× | 0.79% | PASS |
| file_writes | `oltp_bulk_insert` | 111.59ms | 155.42ms | 1.393× | 1.08% | PASS |
| file_writes | `oltp_insert` | 12.52ms | 19.76ms | 1.578× | 1.72% | PASS |
| file_writes | `oltp_update_index` | 45.66ms | 83.32ms | 1.825× | 1.98% | PASS |
| file_writes | `oltp_update_non_index` | 32.22ms | 50.95ms | 1.582× | 1.48% | PASS |
| file_writes | `oltp_delete_insert` | 40.16ms | 64.12ms | 1.596× | 1.31% | PASS |
| file_writes | `oltp_write_only` | 25.04ms | 38.34ms | 1.531× | 1.58% | PASS |
| file_writes | `types_delete_insert` | 24.24ms | 31.64ms | 1.305× | 1.33% | PASS |
| file_writes | `oltp_read_write` | 56.48ms | 80.43ms | 1.424× | 0.91% | PASS |
| ac_reads | `oltp_point_select` | 23.67ms | 24.71ms | 1.044× | 0.94% | PASS |
| ac_reads | `oltp_range_select` | 8.77ms | 9.15ms | 1.043× | 1.09% | PASS |
| ac_reads | `oltp_sum_range` | 8.37ms | 9.07ms | 1.083× | 1.29% | PASS |
| ac_reads | `oltp_order_range` | 2.11ms | 2.18ms | 1.033× | 1.56% | PASS |
| ac_reads | `oltp_distinct_range` | 2.77ms | 2.85ms | 1.030× | 0.76% | PASS |
| ac_reads | `oltp_index_scan` | 3.77ms | 4.29ms | 1.137× | 1.55% | PASS |
| ac_reads | `select_random_points` | 10.81ms | 9.96ms | 0.921× | 1.88% | PASS |
| ac_reads | `select_random_ranges` | 3.36ms | 3.29ms | 0.981× | 2.49% | PASS |
| ac_reads | `covering_index_scan` | 3.33ms | 3.33ms | 1.001× | 1.12% | PASS |
| ac_reads | `groupby_scan` | 22.52ms | 24.02ms | 1.066× | 0.57% | PASS |
| ac_reads | `index_join` | 4.96ms | 6.25ms | 1.261× | 0.97% | PASS |
| ac_reads | `index_join_scan` | 2.67ms | 3.79ms | 1.418× | 1.62% | PASS |
| ac_reads | `types_table_scan` | 769.54ms | 899.54ms | 1.169× | 0.19% | PASS |
| ac_reads | `table_scan` | 873.30ms | 968.16ms | 1.109× | 0.40% | PASS |
| ac_reads | `oltp_read_only` | 78.06ms | 87.56ms | 1.122× | 0.84% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 8.29ms | 29.54ms | 3.563× | 6.20% | PASS |
| ac_writes | `oltp_insert_ac` | 9.33ms | 39.49ms | 4.233× | 3.66% | PASS |
| ac_writes | `oltp_update_index_ac` | 10.02ms | 47.24ms | 4.714× | 3.05% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 8.43ms | 34.78ms | 4.127× | 4.02% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 9.16ms | 42.05ms | 4.591× | 3.52% | PASS |
| ac_writes | `oltp_write_only_ac` | 9.29ms | 41.27ms | 4.441× | 3.36% | PASS |
| ac_writes | `types_delete_insert_ac` | 8.25ms | 34.39ms | 4.168× | 5.48% | PASS |
| ac_writes | `oltp_read_write_ac` | 11.62ms | 44.91ms | 3.865× | 3.84% | PASS |

</details>

<details>
<summary>textpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 30.84ms | 37.52ms | 1.216× | 2.23% | PASS |
| mem_reads | `oltp_range_select` | 14.54ms | 14.58ms | 1.003× | 2.11% | PASS |
| mem_reads | `oltp_sum_range` | 12.44ms | 14.16ms | 1.138× | 3.53% | PASS |
| mem_reads | `oltp_order_range` | 3.12ms | 3.25ms | 1.044× | 1.39% | PASS |
| mem_reads | `oltp_distinct_range` | 4.12ms | 4.36ms | 1.058× | 0.95% | PASS |
| mem_reads | `oltp_index_scan` | 4.75ms | 6.42ms | 1.353× | 2.65% | PASS |
| mem_reads | `select_random_points` | 18.24ms | 20.95ms | 1.149× | 2.69% | PASS |
| mem_reads | `select_random_ranges` | 4.00ms | 5.21ms | 1.303× | 1.66% | PASS |
| mem_reads | `covering_index_scan` | 4.56ms | 4.55ms | 0.997× | 2.98% | PASS |
| mem_reads | `groupby_scan` | 33.70ms | 36.79ms | 1.092× | 2.92% | PASS |
| mem_reads | `index_join` | 7.20ms | 9.66ms | 1.342× | 3.12% | PASS |
| mem_reads | `index_join_scan` | 4.81ms | 5.55ms | 1.156× | 4.01% | PASS |
| mem_reads | `types_table_scan` | 1.26s | 1.29s | 1.025× | 0.89% | PASS |
| mem_reads | `table_scan` | 1.54s | 1.39s | 0.905× | 1.59% | PASS |
| mem_reads | `oltp_read_only` | 126.34ms | 140.42ms | 1.112× | 1.79% | PASS |
| mem_writes | `oltp_bulk_insert` | 233.40ms | 360.57ms | 1.545× | 0.79% | PASS |
| mem_writes | `oltp_insert` | 21.60ms | 40.72ms | 1.886× | 0.91% | PASS |
| mem_writes | `oltp_update_index` | 73.46ms | 140.20ms | 1.908× | 2.24% | PASS |
| mem_writes | `oltp_update_non_index` | 50.24ms | 91.85ms | 1.828× | 1.93% | PASS |
| mem_writes | `oltp_delete_insert` | 52.11ms | 108.94ms | 2.090× | 1.33% | PASS |
| mem_writes | `oltp_write_only` | 29.90ms | 65.79ms | 2.200× | 1.49% | PASS |
| mem_writes | `types_delete_insert` | 33.92ms | 59.14ms | 1.743× | 0.94% | PASS |
| mem_writes | `oltp_read_write` | 90.66ms | 145.42ms | 1.604× | 1.89% | PASS |
| file_reads | `oltp_point_select` | 101.02ms | 62.86ms | 0.622× | 1.18% | PASS |
| file_reads | `oltp_range_select` | 22.97ms | 17.61ms | 0.767× | 2.84% | PASS |
| file_reads | `oltp_sum_range` | 20.67ms | 17.18ms | 0.831× | 2.22% | PASS |
| file_reads | `oltp_order_range` | 3.98ms | 3.57ms | 0.897× | 1.40% | PASS |
| file_reads | `oltp_distinct_range` | 5.00ms | 4.69ms | 0.938× | 1.18% | PASS |
| file_reads | `oltp_index_scan` | 11.76ms | 9.04ms | 0.769× | 2.03% | PASS |
| file_reads | `select_random_points` | 26.54ms | 23.88ms | 0.900× | 2.16% | PASS |
| file_reads | `select_random_ranges` | 11.01ms | 7.71ms | 0.700× | 1.08% | PASS |
| file_reads | `covering_index_scan` | 11.96ms | 7.25ms | 0.606× | 2.61% | PASS |
| file_reads | `groupby_scan` | 34.86ms | 37.22ms | 1.067× | 2.68% | PASS |
| file_reads | `index_join` | 11.05ms | 11.47ms | 1.038× | 2.77% | PASS |
| file_reads | `index_join_scan` | 5.81ms | 5.95ms | 1.024× | 3.81% | PASS |
| file_reads | `types_table_scan` | 1.08s | 1.24s | 1.144× | 1.38% | PASS |
| file_reads | `table_scan` | 1.34s | 1.35s | 1.010× | 2.42% | PASS |
| file_reads | `oltp_read_only` | 238.79ms | 180.86ms | 0.757× | 1.27% | PASS |
| file_writes | `oltp_bulk_insert` | 250.75ms | 399.00ms | 1.591× | 0.96% | PASS |
| file_writes | `oltp_insert` | 55.48ms | 56.33ms | 1.015× | 21.28% | PASS |
| file_writes | `oltp_update_index` | 116.14ms | 178.63ms | 1.538× | 1.82% | PASS |
| file_writes | `oltp_update_non_index` | 94.80ms | 118.96ms | 1.255× | 8.50% | PASS |
| file_writes | `oltp_delete_insert` | 90.67ms | 138.88ms | 1.532× | 1.68% | PASS |
| file_writes | `oltp_write_only` | 94.44ms | 90.33ms | 0.957× | 7.98% | PASS |
| file_writes | `types_delete_insert` | 56.38ms | 77.62ms | 1.377× | 1.09% | PASS |
| file_writes | `oltp_read_write` | 141.27ms | 169.92ms | 1.203× | 4.15% | PASS |
| ac_reads | `oltp_point_select` | 53.32ms | 62.06ms | 1.164× | 1.21% | PASS |
| ac_reads | `oltp_range_select` | 17.99ms | 17.55ms | 0.976× | 1.63% | PASS |
| ac_reads | `oltp_sum_range` | 15.40ms | 17.14ms | 1.113× | 1.79% | PASS |
| ac_reads | `oltp_order_range` | 3.51ms | 3.56ms | 1.015× | 1.51% | PASS |
| ac_reads | `oltp_distinct_range` | 4.48ms | 4.67ms | 1.041× | 1.09% | PASS |
| ac_reads | `oltp_index_scan` | 7.24ms | 9.01ms | 1.244× | 2.45% | PASS |
| ac_reads | `select_random_points` | 21.48ms | 24.11ms | 1.122× | 1.63% | PASS |
| ac_reads | `select_random_ranges` | 6.41ms | 7.69ms | 1.200× | 1.59% | PASS |
| ac_reads | `covering_index_scan` | 7.96ms | 7.26ms | 0.911× | 2.83% | PASS |
| ac_reads | `groupby_scan` | 34.11ms | 36.30ms | 1.064× | 2.15% | PASS |
| ac_reads | `index_join` | 9.08ms | 11.52ms | 1.268× | 4.59% | PASS |
| ac_reads | `index_join_scan` | 5.30ms | 5.96ms | 1.124× | 3.62% | PASS |
| ac_reads | `types_table_scan` | 1.09s | 1.24s | 1.138× | 1.40% | PASS |
| ac_reads | `table_scan` | 1.34s | 1.35s | 1.006× | 2.58% | PASS |
| ac_reads | `oltp_read_only` | 162.65ms | 176.58ms | 1.086× | 1.22% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 21.09ms | 63.50ms | 3.012× | 5.60% | PASS |
| ac_writes | `oltp_insert_ac` | 24.51ms | 79.07ms | 3.226× | 5.17% | PASS |
| ac_writes | `oltp_update_index_ac` | 25.70ms | 95.39ms | 3.712× | 3.70% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 21.36ms | 75.11ms | 3.516× | 5.20% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 24.06ms | 86.42ms | 3.592× | 6.72% | PASS |
| ac_writes | `oltp_write_only_ac` | 25.01ms | 86.85ms | 3.472× | 5.26% | PASS |
| ac_writes | `types_delete_insert_ac` | 21.51ms | 80.05ms | 3.722× | 9.88% | PASS |
| ac_writes | `oltp_read_write_ac` | 30.87ms | 95.87ms | 3.106× | 5.51% | PASS |

</details>

<details>
<summary>blobpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 29.05ms | 36.56ms | 1.258× | 1.34% | PASS |
| mem_reads | `oltp_range_select` | 12.80ms | 14.23ms | 1.112× | 1.34% | PASS |
| mem_reads | `oltp_sum_range` | 11.04ms | 13.61ms | 1.233× | 1.64% | PASS |
| mem_reads | `oltp_order_range` | 2.89ms | 3.16ms | 1.091× | 1.29% | PASS |
| mem_reads | `oltp_distinct_range` | 3.88ms | 4.27ms | 1.103× | 1.23% | PASS |
| mem_reads | `oltp_index_scan` | 4.26ms | 5.94ms | 1.394× | 1.29% | PASS |
| mem_reads | `select_random_points` | 16.77ms | 19.93ms | 1.188× | 1.44% | PASS |
| mem_reads | `select_random_ranges` | 3.71ms | 5.09ms | 1.373× | 2.10% | PASS |
| mem_reads | `covering_index_scan` | 4.27ms | 4.37ms | 1.023× | 1.48% | PASS |
| mem_reads | `groupby_scan` | 32.41ms | 35.33ms | 1.090× | 2.80% | PASS |
| mem_reads | `index_join` | 6.68ms | 8.80ms | 1.318× | 1.34% | PASS |
| mem_reads | `index_join_scan` | 3.96ms | 5.29ms | 1.336× | 3.02% | PASS |
| mem_reads | `types_table_scan` | 1.04s | 1.23s | 1.175× | 0.49% | PASS |
| mem_reads | `table_scan` | 1.15s | 1.32s | 1.146× | 0.38% | PASS |
| mem_reads | `oltp_read_only` | 116.61ms | 135.99ms | 1.166× | 0.78% | PASS |
| mem_writes | `oltp_bulk_insert` | 233.75ms | 350.87ms | 1.501× | 0.62% | PASS |
| mem_writes | `oltp_insert` | 19.27ms | 39.89ms | 2.071× | 0.67% | PASS |
| mem_writes | `oltp_update_index` | 65.45ms | 130.56ms | 1.995× | 1.16% | PASS |
| mem_writes | `oltp_update_non_index` | 47.24ms | 85.73ms | 1.815× | 1.17% | PASS |
| mem_writes | `oltp_delete_insert` | 46.77ms | 103.53ms | 2.214× | 0.80% | PASS |
| mem_writes | `oltp_write_only` | 27.01ms | 63.07ms | 2.335× | 0.89% | PASS |
| mem_writes | `types_delete_insert` | 31.00ms | 55.63ms | 1.795× | 1.21% | PASS |
| mem_writes | `oltp_read_write` | 81.09ms | 139.98ms | 1.726× | 0.94% | PASS |
| file_reads | `oltp_point_select` | 97.64ms | 60.65ms | 0.621× | 0.91% | PASS |
| file_reads | `oltp_range_select` | 20.75ms | 16.95ms | 0.817× | 3.01% | PASS |
| file_reads | `oltp_sum_range` | 18.69ms | 16.41ms | 0.878× | 2.39% | PASS |
| file_reads | `oltp_order_range` | 3.98ms | 3.58ms | 0.899× | 2.16% | PASS |
| file_reads | `oltp_distinct_range` | 4.93ms | 4.62ms | 0.938× | 1.42% | PASS |
| file_reads | `oltp_index_scan` | 11.79ms | 8.75ms | 0.742× | 2.15% | PASS |
| file_reads | `select_random_points` | 25.25ms | 23.56ms | 0.933× | 2.68% | PASS |
| file_reads | `select_random_ranges` | 10.90ms | 7.62ms | 0.700× | 1.99% | PASS |
| file_reads | `covering_index_scan` | 11.91ms | 7.05ms | 0.592× | 2.20% | PASS |
| file_reads | `groupby_scan` | 34.11ms | 37.11ms | 1.088× | 2.24% | PASS |
| file_reads | `index_join` | 11.03ms | 11.11ms | 1.007× | 2.13% | PASS |
| file_reads | `index_join_scan` | 5.05ms | 5.81ms | 1.150× | 2.67% | PASS |
| file_reads | `types_table_scan` | 1.05s | 1.23s | 1.171× | 0.87% | PASS |
| file_reads | `table_scan` | 1.17s | 1.32s | 1.133× | 0.85% | PASS |
| file_reads | `oltp_read_only` | 223.21ms | 172.78ms | 0.774× | 1.22% | PASS |
| file_writes | `oltp_bulk_insert` | 248.94ms | 377.62ms | 1.517× | 1.17% | PASS |
| file_writes | `oltp_insert` | 31.32ms | 53.13ms | 1.696× | 2.36% | PASS |
| file_writes | `oltp_update_index` | 101.63ms | 167.63ms | 1.649× | 1.30% | PASS |
| file_writes | `oltp_update_non_index` | 77.76ms | 112.19ms | 1.443× | 1.69% | PASS |
| file_writes | `oltp_delete_insert` | 79.05ms | 133.46ms | 1.688× | 1.60% | PASS |
| file_writes | `oltp_write_only` | 55.68ms | 88.14ms | 1.583× | 1.63% | PASS |
| file_writes | `types_delete_insert` | 50.92ms | 73.01ms | 1.434× | 1.33% | PASS |
| file_writes | `oltp_read_write` | 112.74ms | 164.53ms | 1.459× | 1.00% | PASS |
| ac_reads | `oltp_point_select` | 51.58ms | 60.77ms | 1.178× | 1.00% | PASS |
| ac_reads | `oltp_range_select` | 16.01ms | 16.94ms | 1.058× | 1.68% | PASS |
| ac_reads | `oltp_sum_range` | 14.33ms | 16.52ms | 1.153× | 1.43% | PASS |
| ac_reads | `oltp_order_range` | 3.37ms | 3.50ms | 1.037× | 1.81% | PASS |
| ac_reads | `oltp_distinct_range` | 4.49ms | 4.67ms | 1.039× | 1.67% | PASS |
| ac_reads | `oltp_index_scan` | 6.98ms | 8.72ms | 1.248× | 1.21% | PASS |
| ac_reads | `select_random_points` | 20.21ms | 23.64ms | 1.170× | 1.74% | PASS |
| ac_reads | `select_random_ranges` | 6.31ms | 7.57ms | 1.200× | 1.08% | PASS |
| ac_reads | `covering_index_scan` | 7.03ms | 7.04ms | 1.001× | 1.55% | PASS |
| ac_reads | `groupby_scan` | 33.37ms | 37.14ms | 1.113× | 2.43% | PASS |
| ac_reads | `index_join` | 8.55ms | 11.11ms | 1.299× | 2.46% | PASS |
| ac_reads | `index_join_scan` | 4.55ms | 5.86ms | 1.287× | 2.80% | PASS |
| ac_reads | `types_table_scan` | 1.05s | 1.22s | 1.170× | 0.38% | PASS |
| ac_reads | `table_scan` | 1.17s | 1.32s | 1.133× | 0.49% | PASS |
| ac_reads | `oltp_read_only` | 150.40ms | 172.35ms | 1.146× | 0.93% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 22.46ms | 64.91ms | 2.890× | 5.44% | PASS |
| ac_writes | `oltp_insert_ac` | 24.95ms | 86.60ms | 3.471× | 5.91% | PASS |
| ac_writes | `oltp_update_index_ac` | 27.26ms | 99.47ms | 3.648× | 5.62% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 22.59ms | 77.42ms | 3.427× | 6.30% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 23.36ms | 89.56ms | 3.833× | 5.45% | PASS |
| ac_writes | `oltp_write_only_ac` | 25.30ms | 90.52ms | 3.578× | 6.89% | PASS |
| ac_writes | `types_delete_insert_ac` | 21.91ms | 82.85ms | 3.782× | 6.81% | PASS |
| ac_writes | `oltp_read_write_ac` | 30.80ms | 96.22ms | 3.124× | 5.62% | PASS |

</details>

<details>
<summary>compositepk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 23.32ms | 25.85ms | 1.109× | 1.31% | PASS |
| mem_reads | `oltp_range_select` | 12.59ms | 13.30ms | 1.056× | 2.40% | PASS |
| mem_reads | `oltp_sum_range` | 11.44ms | 12.27ms | 1.072× | 1.39% | PASS |
| mem_reads | `oltp_order_range` | 2.42ms | 2.55ms | 1.051× | 1.36% | PASS |
| mem_reads | `oltp_distinct_range` | 2.93ms | 3.11ms | 1.062× | 1.59% | PASS |
| mem_reads | `oltp_index_scan` | 3.10ms | 4.12ms | 1.329× | 3.75% | PASS |
| mem_reads | `select_random_points` | 18.00ms | 20.38ms | 1.133× | 3.17% | PASS |
| mem_reads | `select_random_ranges` | 4.83ms | 5.34ms | 1.107× | 1.65% | PASS |
| mem_reads | `covering_index_scan` | 2.44ms | 3.05ms | 1.251× | 4.74% | PASS |
| mem_reads | `groupby_scan` | 23.29ms | 23.82ms | 1.023× | 1.30% | PASS |
| mem_reads | `index_join` | 5.15ms | 7.43ms | 1.441× | 4.14% | PASS |
| mem_reads | `index_join_scan` | 3.12ms | 4.64ms | 1.489× | 3.52% | PASS |
| mem_reads | `types_table_scan` | 744.62ms | 777.94ms | 1.045× | 3.27% | PASS |
| mem_reads | `table_scan` | 982.47ms | 880.55ms | 0.896× | 4.77% | PASS |
| mem_reads | `oltp_read_only` | 90.39ms | 96.38ms | 1.066× | 1.89% | PASS |
| mem_writes | `oltp_bulk_insert` | 141.37ms | 206.10ms | 1.458× | 1.40% | PASS |
| mem_writes | `oltp_insert` | 11.00ms | 23.45ms | 2.131× | 1.43% | PASS |
| mem_writes | `oltp_update_index` | 44.46ms | 87.39ms | 1.965× | 3.48% | PASS |
| mem_writes | `oltp_update_non_index` | 36.56ms | 65.07ms | 1.780× | 1.71% | PASS |
| mem_writes | `oltp_delete_insert` | 33.44ms | 72.00ms | 2.153× | 2.93% | PASS |
| mem_writes | `oltp_write_only` | 19.34ms | 46.74ms | 2.416× | 3.65% | PASS |
| mem_writes | `types_delete_insert` | 22.45ms | 40.24ms | 1.792× | 3.07% | PASS |
| mem_writes | `oltp_read_write` | 66.44ms | 101.05ms | 1.521× | 3.34% | PASS |
| file_reads | `oltp_point_select` | 76.29ms | 43.77ms | 0.574× | 1.78% | PASS |
| file_reads | `oltp_range_select` | 18.35ms | 14.96ms | 0.816× | 2.60% | PASS |
| file_reads | `oltp_sum_range` | 16.78ms | 13.73ms | 0.818× | 0.96% | PASS |
| file_reads | `oltp_order_range` | 3.01ms | 2.71ms | 0.900× | 1.59% | PASS |
| file_reads | `oltp_distinct_range` | 3.51ms | 3.22ms | 0.917× | 1.23% | PASS |
| file_reads | `oltp_index_scan` | 8.96ms | 6.28ms | 0.700× | 2.41% | PASS |
| file_reads | `select_random_points` | 23.45ms | 21.62ms | 0.922× | 2.74% | PASS |
| file_reads | `select_random_ranges` | 10.07ms | 7.12ms | 0.707× | 2.13% | PASS |
| file_reads | `covering_index_scan` | 8.56ms | 5.09ms | 0.594× | 2.40% | PASS |
| file_reads | `groupby_scan` | 23.71ms | 24.20ms | 1.021× | 1.15% | PASS |
| file_reads | `index_join` | 8.73ms | 8.88ms | 1.017× | 3.98% | PASS |
| file_reads | `index_join_scan` | 3.74ms | 4.76ms | 1.275× | 6.01% | PASS |
| file_reads | `types_table_scan` | 732.04ms | 770.51ms | 1.053× | 2.84% | PASS |
| file_reads | `table_scan` | 893.17ms | 863.05ms | 0.966× | 5.65% | PASS |
| file_reads | `oltp_read_only` | 164.79ms | 121.94ms | 0.740× | 1.50% | PASS |
| file_writes | `oltp_bulk_insert` | 198.37ms | 273.10ms | 1.377× | 1.50% | PASS |
| file_writes | `oltp_insert` | 27.96ms | 46.49ms | 1.663× | 2.34% | PASS |
| file_writes | `oltp_update_index` | 157.08ms | 165.23ms | 1.052× | 2.57% | PASS |
| file_writes | `oltp_update_non_index` | 132.39ms | 120.71ms | 0.912× | 1.47% | PASS |
| file_writes | `oltp_delete_insert` | 128.07ms | 134.50ms | 1.050× | 1.98% | PASS |
| file_writes | `oltp_write_only` | 96.39ms | 101.35ms | 1.052× | 2.02% | PASS |
| file_writes | `types_delete_insert` | 85.38ms | 79.77ms | 0.934× | 5.04% | PASS |
| file_writes | `oltp_read_write` | 132.12ms | 145.11ms | 1.098× | 1.96% | PASS |
| ac_reads | `oltp_point_select` | 36.47ms | 41.59ms | 1.140× | 1.94% | PASS |
| ac_reads | `oltp_range_select` | 13.91ms | 14.70ms | 1.056× | 3.06% | PASS |
| ac_reads | `oltp_sum_range` | 13.44ms | 14.06ms | 1.046× | 2.08% | PASS |
| ac_reads | `oltp_order_range` | 2.71ms | 2.74ms | 1.012× | 1.20% | PASS |
| ac_reads | `oltp_distinct_range` | 3.29ms | 3.25ms | 0.989× | 1.29% | PASS |
| ac_reads | `oltp_index_scan` | 5.59ms | 6.50ms | 1.162× | 1.04% | PASS |
| ac_reads | `select_random_points` | 21.16ms | 23.23ms | 1.097× | 2.16% | PASS |
| ac_reads | `select_random_ranges` | 6.99ms | 7.55ms | 1.080× | 1.14% | PASS |
| ac_reads | `covering_index_scan` | 5.20ms | 5.43ms | 1.045× | 2.24% | PASS |
| ac_reads | `groupby_scan` | 24.45ms | 25.20ms | 1.031× | 1.18% | PASS |
| ac_reads | `index_join` | 7.39ms | 9.68ms | 1.311× | 3.80% | PASS |
| ac_reads | `index_join_scan` | 3.39ms | 4.87ms | 1.436× | 5.91% | PASS |
| ac_reads | `types_table_scan` | 775.39ms | 789.41ms | 1.018× | 3.72% | PASS |
| ac_reads | `table_scan` | 998.77ms | 886.82ms | 0.888× | 2.88% | PASS |
| ac_reads | `oltp_read_only` | 119.76ms | 125.62ms | 1.049× | 2.11% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 21.33ms | 57.65ms | 2.703× | 5.55% | PASS |
| ac_writes | `oltp_insert_ac` | 23.29ms | 71.30ms | 3.061× | 5.19% | PASS |
| ac_writes | `oltp_update_index_ac` | 24.33ms | 79.56ms | 3.270× | 5.83% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 20.66ms | 61.36ms | 2.970× | 2.43% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 22.80ms | 73.73ms | 3.234× | 4.44% | PASS |
| ac_writes | `oltp_write_only_ac` | 22.99ms | 71.64ms | 3.116× | 3.38% | PASS |
| ac_writes | `types_delete_insert_ac` | 20.96ms | 64.69ms | 3.086× | 6.13% | PASS |
| ac_writes | `oltp_read_write_ac` | 26.56ms | 77.89ms | 2.932× | 5.45% | PASS |

</details>

## Version-control latency

Wall time: 2m 7s. Samples per benchmark: 101.

| Benchmark | Median | Ceiling | Ceiling used | MAD | Result |
|---|---:|---:|---:|---:|---|
| `status_clean_many_tables` | 78.92ms | 200.00ms | 39.5% | 0.56% | PASS |
| `status_dirty_many_tables` | 81.89ms | 200.00ms | 40.9% | 0.45% | PASS |
| `diff_regular_working_one_table` | 75.18ms | 150.00ms | 50.1% | 0.55% | PASS |
| `diff_regular_working_many_tables` | 87.86ms | 200.00ms | 43.9% | 0.57% | PASS |
| `diff_stat_working_many_tables` | 88.47ms | 200.00ms | 44.2% | 0.44% | PASS |
| `diff_schema_working_many_tables` | 88.72ms | 200.00ms | 44.4% | 0.45% | PASS |
| `branch_list_many_branches` | 19.52ms | 100.00ms | 19.5% | 1.59% | PASS |
| `branch_create_delete` | 21.12ms | 100.00ms | 21.1% | 1.96% | PASS |
| `checkout_branch_clean` | 51.53ms | 200.00ms | 25.8% | 1.08% | PASS |
| `merge_data_no_conflicts` | 25.25ms | 150.00ms | 16.8% | 1.18% | PASS |
| `merge_schema_no_conflicts` | 18.40ms | 100.00ms | 18.4% | 1.27% | PASS |
| `merge_data_conflicts` | 110.85ms | 250.00ms | 44.3% | 0.36% | PASS |
| `merge_data_conflicts_with_resolve` | 110.84ms | 250.00ms | 44.3% | 0.38% | PASS |

Version-control ceiling result: **PASS**.

## Reproducing

The workload definitions live in `test/sysbench_compare*.sh` and `test/vc_perf_ceiling.sh`. The nightly workflow retains the complete raw samples and generated reports as Actions artifacts for 30 days.
