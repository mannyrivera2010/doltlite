# DoltLite Performance Report

> Nightly result: **PASS**
>
> Generated: 2026-12-24 18:20 UTC
>
> Commit: [`c741ef549a0c986248e405c3eee0625ff3b55613`](https://github.com/dolthub/doltlite/commit/c741ef549a0c986248e405c3eee0625ff3b55613)
>
> Runner: ubuntu26 20261214.36.1
>
> [GitHub Actions run](https://github.com/mannyrivera2010/doltlite/actions/runs/51627530264)

This report compares optimized DoltLite against stock SQLite on the same GitHub-hosted runner. Baseline and candidate execution order alternates on each repetition. Reported timings are medians; MAD is the median absolute deviation and describes run-to-run noise.

## SQL workload summary

| Key shape | Workloads | Samples/workload | Wall time | SQLite median total | DoltLite median total | Ratio | Median paired-ratio MAD | Result |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| int | 69 | 55 | 53m 24s | 6.33s | 7.20s | 1.136× | 2.58% | **PASS** |
| textpk | 69 | 55 | 58m 47s | 6.84s | 8.02s | 1.172× | 1.47% | **PASS** |
| blobpk | 69 | 55 | 1h 31m 59s | 9.74s | 11.88s | 1.220× | 2.10% | **PASS** |
| compositepk | 69 | 55 | 1h 12m 43s | 8.35s | 9.20s | 1.102× | 2.28% | **PASS** |

The absolute ceiling is 2.5× per ordinary workload and 2.0× for a section average. Durable autocommit writes use 10.0× and 5.0× ceilings respectively.

<details>
<summary>int workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 17.21ms | 17.85ms | 1.037× | 3.49% | PASS |
| mem_reads | `oltp_range_select` | 6.49ms | 7.04ms | 1.085× | 3.42% | PASS |
| mem_reads | `oltp_sum_range` | 6.20ms | 7.24ms | 1.168× | 2.36% | PASS |
| mem_reads | `oltp_order_range` | 1.76ms | 1.81ms | 1.026× | 2.40% | PASS |
| mem_reads | `oltp_distinct_range` | 2.18ms | 2.28ms | 1.043× | 2.23% | PASS |
| mem_reads | `oltp_index_scan` | 2.68ms | 3.23ms | 1.205× | 3.06% | PASS |
| mem_reads | `select_random_points` | 10.10ms | 9.06ms | 0.897× | 5.34% | PASS |
| mem_reads | `select_random_ranges` | 2.33ms | 2.67ms | 1.145× | 1.96% | PASS |
| mem_reads | `covering_index_scan` | 2.34ms | 2.78ms | 1.187× | 4.23% | PASS |
| mem_reads | `groupby_scan` | 19.09ms | 20.06ms | 1.051× | 1.51% | PASS |
| mem_reads | `index_join` | 3.79ms | 5.18ms | 1.367× | 4.09% | PASS |
| mem_reads | `index_join_scan` | 2.65ms | 4.01ms | 1.516× | 3.33% | PASS |
| mem_reads | `types_table_scan` | 691.66ms | 763.70ms | 1.104× | 1.49% | PASS |
| mem_reads | `table_scan` | 766.19ms | 840.95ms | 1.098× | 1.71% | PASS |
| mem_reads | `oltp_read_only` | 59.49ms | 64.27ms | 1.080× | 2.03% | PASS |
| mem_writes | `oltp_bulk_insert` | 108.17ms | 150.19ms | 1.388× | 1.91% | PASS |
| mem_writes | `oltp_insert` | 9.21ms | 17.60ms | 1.912× | 1.31% | PASS |
| mem_writes | `oltp_update_index` | 31.39ms | 69.99ms | 2.230× | 1.32% | PASS |
| mem_writes | `oltp_update_non_index` | 22.00ms | 40.34ms | 1.833× | 1.37% | PASS |
| mem_writes | `oltp_delete_insert` | 27.35ms | 53.30ms | 1.949× | 2.30% | PASS |
| mem_writes | `oltp_write_only` | 14.51ms | 33.35ms | 2.299× | 2.26% | PASS |
| mem_writes | `types_delete_insert` | 18.24ms | 29.96ms | 1.643× | 2.45% | PASS |
| mem_writes | `oltp_read_write` | 39.91ms | 66.33ms | 1.662× | 2.32% | PASS |
| file_reads | `oltp_point_select` | 69.19ms | 35.55ms | 0.514× | 1.75% | PASS |
| file_reads | `oltp_range_select` | 11.88ms | 8.83ms | 0.743× | 1.69% | PASS |
| file_reads | `oltp_sum_range` | 11.46ms | 8.95ms | 0.781× | 1.52% | PASS |
| file_reads | `oltp_order_range` | 2.31ms | 2.01ms | 0.872× | 1.73% | PASS |
| file_reads | `oltp_distinct_range` | 2.84ms | 2.51ms | 0.885× | 1.29% | PASS |
| file_reads | `oltp_index_scan` | 8.28ms | 5.18ms | 0.625× | 3.80% | PASS |
| file_reads | `select_random_points` | 14.80ms | 9.99ms | 0.675× | 2.58% | PASS |
| file_reads | `select_random_ranges` | 7.35ms | 4.26ms | 0.580× | 2.09% | PASS |
| file_reads | `covering_index_scan` | 8.05ms | 4.42ms | 0.549× | 3.97% | PASS |
| file_reads | `groupby_scan` | 19.31ms | 19.77ms | 1.024× | 2.26% | PASS |
| file_reads | `index_join` | 6.79ms | 5.85ms | 0.861× | 2.89% | PASS |
| file_reads | `index_join_scan` | 3.00ms | 3.74ms | 1.245× | 4.08% | PASS |
| file_reads | `types_table_scan` | 686.33ms | 751.22ms | 1.095× | 1.53% | PASS |
| file_reads | `table_scan` | 880.78ms | 878.47ms | 0.997× | 2.42% | PASS |
| file_reads | `oltp_read_only` | 147.18ms | 98.03ms | 0.666× | 0.85% | PASS |
| file_writes | `oltp_bulk_insert` | 146.01ms | 207.43ms | 1.421× | 3.43% | PASS |
| file_writes | `oltp_insert` | 19.79ms | 27.88ms | 1.409× | 2.96% | PASS |
| file_writes | `oltp_update_index` | 125.71ms | 138.19ms | 1.099× | 3.09% | PASS |
| file_writes | `oltp_update_non_index` | 100.89ms | 88.58ms | 0.878× | 3.48% | PASS |
| file_writes | `oltp_delete_insert` | 101.06ms | 107.22ms | 1.061× | 4.20% | PASS |
| file_writes | `oltp_write_only` | 71.31ms | 74.72ms | 1.048× | 5.14% | PASS |
| file_writes | `types_delete_insert` | 60.71ms | 55.83ms | 0.920× | 8.56% | PASS |
| file_writes | `oltp_read_write` | 99.53ms | 106.76ms | 1.073× | 7.07% | PASS |
| ac_reads | `oltp_point_select` | 32.48ms | 34.70ms | 1.068× | 2.86% | PASS |
| ac_reads | `oltp_range_select` | 8.35ms | 8.84ms | 1.059× | 3.13% | PASS |
| ac_reads | `oltp_sum_range` | 8.30ms | 9.21ms | 1.110× | 2.54% | PASS |
| ac_reads | `oltp_order_range` | 2.04ms | 2.06ms | 1.010× | 2.41% | PASS |
| ac_reads | `oltp_distinct_range` | 2.60ms | 2.60ms | 1.002× | 2.42% | PASS |
| ac_reads | `oltp_index_scan` | 4.79ms | 5.53ms | 1.154× | 2.27% | PASS |
| ac_reads | `select_random_points` | 11.73ms | 10.66ms | 0.909× | 5.45% | PASS |
| ac_reads | `select_random_ranges` | 4.08ms | 4.38ms | 1.074× | 1.91% | PASS |
| ac_reads | `covering_index_scan` | 4.56ms | 4.73ms | 1.038× | 3.94% | PASS |
| ac_reads | `groupby_scan` | 18.82ms | 19.88ms | 1.057× | 2.36% | PASS |
| ac_reads | `index_join` | 5.16ms | 6.58ms | 1.275× | 4.50% | PASS |
| ac_reads | `index_join_scan` | 2.71ms | 3.83ms | 1.411× | 4.54% | PASS |
| ac_reads | `types_table_scan` | 689.17ms | 757.84ms | 1.100× | 1.51% | PASS |
| ac_reads | `table_scan` | 814.37ms | 858.14ms | 1.054× | 3.74% | PASS |
| ac_reads | `oltp_read_only` | 86.61ms | 91.57ms | 1.057× | 2.69% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 19.50ms | 52.47ms | 2.692× | 3.73% | PASS |
| ac_writes | `oltp_insert_ac` | 21.39ms | 64.17ms | 3.000× | 3.46% | PASS |
| ac_writes | `oltp_update_index_ac` | 22.72ms | 72.99ms | 3.213× | 3.32% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 19.41ms | 57.14ms | 2.943× | 3.42% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 21.51ms | 67.51ms | 3.138× | 3.92% | PASS |
| ac_writes | `oltp_write_only_ac` | 21.55ms | 65.94ms | 3.060× | 2.39% | PASS |
| ac_writes | `types_delete_insert_ac` | 19.29ms | 65.55ms | 3.399× | 3.46% | PASS |
| ac_writes | `oltp_read_write_ac` | 23.91ms | 72.18ms | 3.019× | 5.38% | PASS |

</details>

<details>
<summary>textpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 19.94ms | 23.68ms | 1.187× | 1.41% | PASS |
| mem_reads | `oltp_range_select` | 10.43ms | 10.01ms | 0.959× | 1.74% | PASS |
| mem_reads | `oltp_sum_range` | 10.51ms | 9.81ms | 0.933× | 1.06% | PASS |
| mem_reads | `oltp_order_range` | 2.29ms | 2.29ms | 1.001× | 3.15% | PASS |
| mem_reads | `oltp_distinct_range` | 2.92ms | 2.95ms | 1.008× | 1.15% | PASS |
| mem_reads | `oltp_index_scan` | 3.30ms | 4.25ms | 1.289× | 1.72% | PASS |
| mem_reads | `select_random_points` | 13.53ms | 15.71ms | 1.161× | 3.62% | PASS |
| mem_reads | `select_random_ranges` | 2.65ms | 3.44ms | 1.298× | 3.64% | PASS |
| mem_reads | `covering_index_scan` | 3.03ms | 2.79ms | 0.922× | 1.22% | PASS |
| mem_reads | `groupby_scan` | 23.03ms | 24.28ms | 1.054× | 1.17% | PASS |
| mem_reads | `index_join` | 5.61ms | 7.02ms | 1.251× | 1.40% | PASS |
| mem_reads | `index_join_scan` | 4.03ms | 4.81ms | 1.195× | 1.73% | PASS |
| mem_reads | `types_table_scan` | 804.50ms | 889.47ms | 1.106× | 1.38% | PASS |
| mem_reads | `table_scan` | 917.64ms | 979.48ms | 1.067× | 1.78% | PASS |
| mem_reads | `oltp_read_only` | 85.17ms | 93.38ms | 1.096× | 1.35% | PASS |
| mem_writes | `oltp_bulk_insert` | 137.55ms | 211.97ms | 1.541× | 0.51% | PASS |
| mem_writes | `oltp_insert` | 14.64ms | 25.85ms | 1.766× | 0.66% | PASS |
| mem_writes | `oltp_update_index` | 51.58ms | 97.02ms | 1.881× | 0.85% | PASS |
| mem_writes | `oltp_update_non_index` | 33.98ms | 61.53ms | 1.811× | 0.85% | PASS |
| mem_writes | `oltp_delete_insert` | 36.26ms | 73.93ms | 2.039× | 1.00% | PASS |
| mem_writes | `oltp_write_only` | 20.59ms | 43.95ms | 2.134× | 0.78% | PASS |
| mem_writes | `types_delete_insert` | 22.04ms | 38.53ms | 1.749× | 0.87% | PASS |
| mem_writes | `oltp_read_write` | 58.48ms | 94.99ms | 1.624× | 0.86% | PASS |
| file_reads | `oltp_point_select` | 42.21ms | 31.77ms | 0.753× | 1.12% | PASS |
| file_reads | `oltp_range_select` | 12.82ms | 11.02ms | 0.860× | 1.01% | PASS |
| file_reads | `oltp_sum_range` | 12.67ms | 10.74ms | 0.848× | 1.38% | PASS |
| file_reads | `oltp_order_range` | 2.59ms | 2.41ms | 0.930× | 1.64% | PASS |
| file_reads | `oltp_distinct_range` | 3.21ms | 3.07ms | 0.956× | 1.70% | PASS |
| file_reads | `oltp_index_scan` | 5.61ms | 5.24ms | 0.935× | 1.76% | PASS |
| file_reads | `select_random_points` | 16.76ms | 17.52ms | 1.046× | 1.30% | PASS |
| file_reads | `select_random_ranges` | 5.05ms | 4.24ms | 0.840× | 1.47% | PASS |
| file_reads | `covering_index_scan` | 5.29ms | 3.70ms | 0.700× | 1.01% | PASS |
| file_reads | `groupby_scan` | 23.53ms | 24.67ms | 1.048× | 0.51% | PASS |
| file_reads | `index_join` | 6.89ms | 7.58ms | 1.100× | 2.06% | PASS |
| file_reads | `index_join_scan` | 4.33ms | 5.06ms | 1.168× | 3.40% | PASS |
| file_reads | `types_table_scan` | 821.77ms | 898.49ms | 1.093× | 1.25% | PASS |
| file_reads | `table_scan` | 913.83ms | 980.60ms | 1.073× | 1.66% | PASS |
| file_reads | `oltp_read_only` | 114.79ms | 101.59ms | 0.885× | 0.71% | PASS |
| file_writes | `oltp_bulk_insert` | 147.85ms | 228.35ms | 1.544× | 1.03% | PASS |
| file_writes | `oltp_insert` | 22.07ms | 32.22ms | 1.460× | 1.17% | PASS |
| file_writes | `oltp_update_index` | 68.86ms | 112.52ms | 1.634× | 1.51% | PASS |
| file_writes | `oltp_update_non_index` | 48.18ms | 73.29ms | 1.521× | 1.75% | PASS |
| file_writes | `oltp_delete_insert` | 52.36ms | 85.08ms | 1.625× | 1.38% | PASS |
| file_writes | `oltp_write_only` | 34.21ms | 54.16ms | 1.583× | 1.34% | PASS |
| file_writes | `types_delete_insert` | 32.18ms | 45.86ms | 1.425× | 2.34% | PASS |
| file_writes | `oltp_read_write` | 72.58ms | 104.75ms | 1.443× | 1.37% | PASS |
| ac_reads | `oltp_point_select` | 27.02ms | 31.15ms | 1.153× | 0.94% | PASS |
| ac_reads | `oltp_range_select` | 11.15ms | 10.71ms | 0.961× | 1.54% | PASS |
| ac_reads | `oltp_sum_range` | 11.04ms | 10.47ms | 0.948× | 2.50% | PASS |
| ac_reads | `oltp_order_range` | 2.39ms | 2.32ms | 0.971× | 1.53% | PASS |
| ac_reads | `oltp_distinct_range` | 2.97ms | 2.99ms | 1.006× | 1.13% | PASS |
| ac_reads | `oltp_index_scan` | 4.08ms | 4.92ms | 1.204× | 2.38% | PASS |
| ac_reads | `select_random_points` | 15.21ms | 17.32ms | 1.139× | 1.12% | PASS |
| ac_reads | `select_random_ranges` | 3.80ms | 4.32ms | 1.137× | 2.65% | PASS |
| ac_reads | `covering_index_scan` | 4.23ms | 3.97ms | 0.940× | 2.48% | PASS |
| ac_reads | `groupby_scan` | 23.86ms | 24.92ms | 1.045× | 0.60% | PASS |
| ac_reads | `index_join` | 6.52ms | 8.05ms | 1.235× | 2.27% | PASS |
| ac_reads | `index_join_scan` | 4.50ms | 5.10ms | 1.132× | 3.28% | PASS |
| ac_reads | `types_table_scan` | 828.51ms | 905.40ms | 1.093× | 1.74% | PASS |
| ac_reads | `table_scan` | 964.35ms | 985.74ms | 1.022× | 2.96% | PASS |
| ac_reads | `oltp_read_only` | 96.90ms | 104.02ms | 1.073× | 0.98% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 8.84ms | 30.98ms | 3.505× | 5.53% | PASS |
| ac_writes | `oltp_insert_ac` | 10.64ms | 39.45ms | 3.706× | 5.85% | PASS |
| ac_writes | `oltp_update_index_ac` | 11.49ms | 50.45ms | 4.392× | 5.46% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 9.03ms | 37.13ms | 4.114× | 3.85% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 10.14ms | 44.59ms | 4.396× | 4.03% | PASS |
| ac_writes | `oltp_write_only_ac` | 10.12ms | 43.35ms | 4.284× | 4.78% | PASS |
| ac_writes | `types_delete_insert_ac` | 8.60ms | 37.13ms | 4.318× | 7.13% | PASS |
| ac_writes | `oltp_read_write_ac` | 13.55ms | 49.21ms | 3.631× | 4.65% | PASS |

</details>

<details>
<summary>blobpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 31.10ms | 37.37ms | 1.202× | 2.36% | PASS |
| mem_reads | `oltp_range_select` | 13.95ms | 13.98ms | 1.002× | 2.63% | PASS |
| mem_reads | `oltp_sum_range` | 12.08ms | 13.72ms | 1.136× | 2.23% | PASS |
| mem_reads | `oltp_order_range` | 3.02ms | 3.22ms | 1.066× | 1.34% | PASS |
| mem_reads | `oltp_distinct_range` | 4.04ms | 4.33ms | 1.072× | 1.37% | PASS |
| mem_reads | `oltp_index_scan` | 4.54ms | 6.21ms | 1.368× | 2.23% | PASS |
| mem_reads | `select_random_points` | 18.40ms | 20.42ms | 1.110× | 3.41% | PASS |
| mem_reads | `select_random_ranges` | 4.06ms | 5.23ms | 1.288× | 2.28% | PASS |
| mem_reads | `covering_index_scan` | 4.35ms | 4.54ms | 1.043× | 2.46% | PASS |
| mem_reads | `groupby_scan` | 33.76ms | 36.53ms | 1.082× | 2.59% | PASS |
| mem_reads | `index_join` | 6.83ms | 9.33ms | 1.365× | 3.36% | PASS |
| mem_reads | `index_join_scan` | 4.42ms | 5.40ms | 1.221× | 2.94% | PASS |
| mem_reads | `types_table_scan` | 1.07s | 1.29s | 1.197× | 1.29% | PASS |
| mem_reads | `table_scan` | 1.25s | 1.36s | 1.091× | 1.70% | PASS |
| mem_reads | `oltp_read_only` | 124.82ms | 137.47ms | 1.101× | 2.75% | PASS |
| mem_writes | `oltp_bulk_insert` | 238.61ms | 359.30ms | 1.506× | 0.82% | PASS |
| mem_writes | `oltp_insert` | 19.63ms | 40.84ms | 2.080× | 1.33% | PASS |
| mem_writes | `oltp_update_index` | 68.70ms | 135.85ms | 1.977× | 2.44% | PASS |
| mem_writes | `oltp_update_non_index` | 50.40ms | 87.94ms | 1.745× | 2.19% | PASS |
| mem_writes | `oltp_delete_insert` | 49.32ms | 107.50ms | 2.180× | 1.60% | PASS |
| mem_writes | `oltp_write_only` | 28.36ms | 64.33ms | 2.268× | 2.11% | PASS |
| mem_writes | `types_delete_insert` | 33.45ms | 57.76ms | 1.727× | 1.79% | PASS |
| mem_writes | `oltp_read_write` | 92.10ms | 146.58ms | 1.592× | 2.26% | PASS |
| file_reads | `oltp_point_select` | 102.16ms | 62.56ms | 0.612× | 1.41% | PASS |
| file_reads | `oltp_range_select` | 22.65ms | 16.92ms | 0.747× | 1.75% | PASS |
| file_reads | `oltp_sum_range` | 20.56ms | 16.71ms | 0.813× | 1.94% | PASS |
| file_reads | `oltp_order_range` | 4.03ms | 3.55ms | 0.882× | 1.86% | PASS |
| file_reads | `oltp_distinct_range` | 5.07ms | 4.67ms | 0.921× | 1.45% | PASS |
| file_reads | `oltp_index_scan` | 12.36ms | 9.05ms | 0.732× | 1.83% | PASS |
| file_reads | `select_random_points` | 28.64ms | 24.60ms | 0.859× | 2.14% | PASS |
| file_reads | `select_random_ranges` | 11.50ms | 7.83ms | 0.681× | 1.35% | PASS |
| file_reads | `covering_index_scan` | 12.52ms | 7.30ms | 0.583× | 1.90% | PASS |
| file_reads | `groupby_scan` | 35.38ms | 37.58ms | 1.062× | 2.55% | PASS |
| file_reads | `index_join` | 12.21ms | 11.69ms | 0.957× | 2.89% | PASS |
| file_reads | `index_join_scan` | 5.83ms | 6.07ms | 1.042× | 3.26% | PASS |
| file_reads | `types_table_scan` | 1.20s | 1.33s | 1.101× | 0.64% | PASS |
| file_reads | `table_scan` | 1.31s | 1.37s | 1.046× | 3.05% | PASS |
| file_reads | `oltp_read_only` | 230.27ms | 175.21ms | 0.761× | 1.24% | PASS |
| file_writes | `oltp_bulk_insert` | 253.88ms | 386.57ms | 1.523× | 0.94% | PASS |
| file_writes | `oltp_insert` | 31.89ms | 53.96ms | 1.692× | 1.79% | PASS |
| file_writes | `oltp_update_index` | 107.64ms | 172.73ms | 1.605× | 2.04% | PASS |
| file_writes | `oltp_update_non_index` | 81.27ms | 114.52ms | 1.409× | 1.25% | PASS |
| file_writes | `oltp_delete_insert` | 83.37ms | 136.24ms | 1.634× | 2.16% | PASS |
| file_writes | `oltp_write_only` | 57.45ms | 89.02ms | 1.549× | 2.24% | PASS |
| file_writes | `types_delete_insert` | 52.92ms | 74.41ms | 1.406× | 1.79% | PASS |
| file_writes | `oltp_read_write` | 121.35ms | 166.14ms | 1.369× | 2.02% | PASS |
| ac_reads | `oltp_point_select` | 54.23ms | 61.49ms | 1.134× | 1.57% | PASS |
| ac_reads | `oltp_range_select` | 17.13ms | 16.66ms | 0.973× | 2.26% | PASS |
| ac_reads | `oltp_sum_range` | 15.11ms | 16.50ms | 1.092× | 1.85% | PASS |
| ac_reads | `oltp_order_range` | 3.45ms | 3.52ms | 1.019× | 1.55% | PASS |
| ac_reads | `oltp_distinct_range` | 4.47ms | 4.67ms | 1.044× | 1.46% | PASS |
| ac_reads | `oltp_index_scan` | 7.36ms | 8.85ms | 1.204× | 1.80% | PASS |
| ac_reads | `select_random_points` | 21.78ms | 23.73ms | 1.089× | 1.97% | PASS |
| ac_reads | `select_random_ranges` | 6.58ms | 7.72ms | 1.173× | 1.39% | PASS |
| ac_reads | `covering_index_scan` | 7.63ms | 7.19ms | 0.942× | 2.89% | PASS |
| ac_reads | `groupby_scan` | 34.30ms | 35.97ms | 1.049× | 2.10% | PASS |
| ac_reads | `index_join` | 9.07ms | 11.34ms | 1.251× | 3.93% | PASS |
| ac_reads | `index_join_scan` | 4.85ms | 5.90ms | 1.217× | 2.31% | PASS |
| ac_reads | `types_table_scan` | 1.05s | 1.27s | 1.215× | 0.49% | PASS |
| ac_reads | `table_scan` | 1.18s | 1.34s | 1.139× | 0.64% | PASS |
| ac_reads | `oltp_read_only` | 155.26ms | 172.87ms | 1.113× | 1.20% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 21.44ms | 64.44ms | 3.006× | 6.17% | PASS |
| ac_writes | `oltp_insert_ac` | 24.62ms | 86.06ms | 3.495× | 5.43% | PASS |
| ac_writes | `oltp_update_index_ac` | 27.51ms | 97.04ms | 3.528× | 7.82% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 23.26ms | 76.11ms | 3.273× | 6.65% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 23.13ms | 86.73ms | 3.750× | 6.57% | PASS |
| ac_writes | `oltp_write_only_ac` | 24.81ms | 86.33ms | 3.479× | 6.40% | PASS |
| ac_writes | `types_delete_insert_ac` | 21.53ms | 78.15ms | 3.630× | 7.22% | PASS |
| ac_writes | `oltp_read_write_ac` | 30.34ms | 94.36ms | 3.110× | 5.17% | PASS |

</details>

<details>
<summary>compositepk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 23.91ms | 26.45ms | 1.106× | 3.60% | PASS |
| mem_reads | `oltp_range_select` | 13.03ms | 13.34ms | 1.024× | 3.36% | PASS |
| mem_reads | `oltp_sum_range` | 12.32ms | 13.42ms | 1.089× | 2.76% | PASS |
| mem_reads | `oltp_order_range` | 2.63ms | 2.67ms | 1.015× | 2.33% | PASS |
| mem_reads | `oltp_distinct_range` | 3.26ms | 3.24ms | 0.992× | 1.70% | PASS |
| mem_reads | `oltp_index_scan` | 3.41ms | 4.23ms | 1.240× | 3.36% | PASS |
| mem_reads | `select_random_points` | 18.77ms | 21.68ms | 1.155× | 3.10% | PASS |
| mem_reads | `select_random_ranges` | 5.19ms | 5.77ms | 1.111× | 2.76% | PASS |
| mem_reads | `covering_index_scan` | 2.76ms | 2.81ms | 1.016× | 1.78% | PASS |
| mem_reads | `groupby_scan` | 25.70ms | 26.80ms | 1.043× | 1.37% | PASS |
| mem_reads | `index_join` | 5.85ms | 8.30ms | 1.418× | 3.84% | PASS |
| mem_reads | `index_join_scan` | 3.56ms | 5.22ms | 1.467× | 3.38% | PASS |
| mem_reads | `types_table_scan` | 863.52ms | 909.86ms | 1.054× | 2.28% | PASS |
| mem_reads | `table_scan` | 1.07s | 1.02s | 0.961× | 2.93% | PASS |
| mem_reads | `oltp_read_only` | 97.77ms | 102.53ms | 1.049× | 2.36% | PASS |
| mem_writes | `oltp_bulk_insert` | 174.02ms | 245.59ms | 1.411× | 0.74% | PASS |
| mem_writes | `oltp_insert` | 13.47ms | 27.86ms | 2.069× | 1.16% | PASS |
| mem_writes | `oltp_update_index` | 50.78ms | 97.40ms | 1.918× | 2.01% | PASS |
| mem_writes | `oltp_update_non_index` | 39.12ms | 69.40ms | 1.774× | 1.52% | PASS |
| mem_writes | `oltp_delete_insert` | 36.15ms | 76.76ms | 2.123× | 1.74% | PASS |
| mem_writes | `oltp_write_only` | 21.08ms | 51.80ms | 2.458× | 1.19% | PASS |
| mem_writes | `types_delete_insert` | 24.77ms | 43.46ms | 1.754× | 2.41% | PASS |
| mem_writes | `oltp_read_write` | 67.57ms | 107.20ms | 1.587× | 1.75% | PASS |
| file_reads | `oltp_point_select` | 89.62ms | 50.63ms | 0.565× | 1.75% | PASS |
| file_reads | `oltp_range_select` | 19.86ms | 15.70ms | 0.790× | 1.73% | PASS |
| file_reads | `oltp_sum_range` | 18.77ms | 15.58ms | 0.830× | 1.49% | PASS |
| file_reads | `oltp_order_range` | 3.34ms | 2.94ms | 0.881× | 1.72% | PASS |
| file_reads | `oltp_distinct_range` | 4.06ms | 3.56ms | 0.878× | 1.26% | PASS |
| file_reads | `oltp_index_scan` | 10.45ms | 6.79ms | 0.650× | 2.24% | PASS |
| file_reads | `select_random_points` | 26.59ms | 24.76ms | 0.931× | 2.19% | PASS |
| file_reads | `select_random_ranges` | 12.36ms | 8.55ms | 0.692× | 1.11% | PASS |
| file_reads | `covering_index_scan` | 10.15ms | 5.86ms | 0.577× | 3.06% | PASS |
| file_reads | `groupby_scan` | 28.28ms | 29.15ms | 1.031× | 1.25% | PASS |
| file_reads | `index_join` | 10.11ms | 9.55ms | 0.944× | 2.86% | PASS |
| file_reads | `index_join_scan` | 4.24ms | 5.20ms | 1.227× | 4.11% | PASS |
| file_reads | `types_table_scan` | 866.68ms | 933.13ms | 1.077× | 1.10% | PASS |
| file_reads | `table_scan` | 1.06s | 1.06s | 0.998× | 3.09% | PASS |
| file_reads | `oltp_read_only` | 204.56ms | 146.61ms | 0.717× | 1.33% | PASS |
| file_writes | `oltp_bulk_insert` | 228.55ms | 307.45ms | 1.345× | 2.83% | PASS |
| file_writes | `oltp_insert` | 23.71ms | 47.05ms | 1.984× | 12.85% | PASS |
| file_writes | `oltp_update_index` | 155.63ms | 170.19ms | 1.094× | 2.37% | PASS |
| file_writes | `oltp_update_non_index` | 132.92ms | 129.72ms | 0.976× | 3.35% | PASS |
| file_writes | `oltp_delete_insert` | 133.14ms | 148.19ms | 1.113× | 3.95% | PASS |
| file_writes | `oltp_write_only` | 92.43ms | 108.50ms | 1.174× | 3.65% | PASS |
| file_writes | `types_delete_insert` | 82.76ms | 88.62ms | 1.071× | 4.92% | PASS |
| file_writes | `oltp_read_write` | 149.91ms | 176.22ms | 1.176× | 3.86% | PASS |
| ac_reads | `oltp_point_select` | 48.68ms | 52.74ms | 1.083× | 1.43% | PASS |
| ac_reads | `oltp_range_select` | 17.14ms | 16.73ms | 0.976× | 2.14% | PASS |
| ac_reads | `oltp_sum_range` | 15.63ms | 16.20ms | 1.037× | 1.91% | PASS |
| ac_reads | `oltp_order_range` | 3.05ms | 3.00ms | 0.983× | 1.18% | PASS |
| ac_reads | `oltp_distinct_range` | 3.67ms | 3.60ms | 0.980× | 1.38% | PASS |
| ac_reads | `oltp_index_scan` | 6.12ms | 7.05ms | 1.152× | 1.59% | PASS |
| ac_reads | `select_random_points` | 22.53ms | 24.47ms | 1.086× | 2.78% | PASS |
| ac_reads | `select_random_ranges` | 7.63ms | 8.14ms | 1.067× | 1.14% | PASS |
| ac_reads | `covering_index_scan` | 5.64ms | 5.81ms | 1.031× | 2.24% | PASS |
| ac_reads | `groupby_scan` | 27.07ms | 27.95ms | 1.033× | 1.13% | PASS |
| ac_reads | `index_join` | 7.74ms | 9.63ms | 1.245× | 4.60% | PASS |
| ac_reads | `index_join_scan` | 3.66ms | 5.00ms | 1.364× | 2.83% | PASS |
| ac_reads | `types_table_scan` | 831.13ms | 893.12ms | 1.075× | 1.33% | PASS |
| ac_reads | `table_scan` | 1.07s | 1.03s | 0.959× | 5.61% | PASS |
| ac_reads | `oltp_read_only` | 124.49ms | 133.41ms | 1.072× | 1.56% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 21.82ms | 56.73ms | 2.600× | 3.20% | PASS |
| ac_writes | `oltp_insert_ac` | 26.40ms | 74.03ms | 2.804× | 2.44% | PASS |
| ac_writes | `oltp_update_index_ac` | 28.01ms | 84.59ms | 3.020× | 3.01% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 21.75ms | 66.09ms | 3.038× | 1.47% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 25.18ms | 75.58ms | 3.002× | 3.08% | PASS |
| ac_writes | `oltp_write_only_ac` | 25.40ms | 75.67ms | 2.980× | 2.00% | PASS |
| ac_writes | `types_delete_insert_ac` | 27.29ms | 66.28ms | 2.429× | 7.06% | PASS |
| ac_writes | `oltp_read_write_ac` | 28.12ms | 82.01ms | 2.916× | 3.13% | PASS |

</details>

## Version-control latency

Wall time: 1m 36s. Samples per benchmark: 101.

| Benchmark | Median | Ceiling | Ceiling used | MAD | Result |
|---|---:|---:|---:|---:|---|
| `status_clean_many_tables` | 54.96ms | 200.00ms | 27.5% | 0.76% | PASS |
| `status_dirty_many_tables` | 56.95ms | 200.00ms | 28.5% | 0.75% | PASS |
| `diff_regular_working_one_table` | 52.41ms | 150.00ms | 34.9% | 0.64% | PASS |
| `diff_regular_working_many_tables` | 59.57ms | 200.00ms | 29.8% | 0.96% | PASS |
| `diff_stat_working_many_tables` | 59.88ms | 200.00ms | 29.9% | 0.92% | PASS |
| `diff_schema_working_many_tables` | 60.20ms | 200.00ms | 30.1% | 0.59% | PASS |
| `branch_list_many_branches` | 14.69ms | 100.00ms | 14.7% | 2.27% | PASS |
| `branch_create_delete` | 17.14ms | 100.00ms | 17.1% | 2.91% | PASS |
| `checkout_branch_clean` | 74.18ms | 200.00ms | 37.1% | 2.79% | PASS |
| `merge_data_no_conflicts` | 25.73ms | 150.00ms | 17.2% | 2.60% | PASS |
| `merge_schema_no_conflicts` | 14.24ms | 100.00ms | 14.2% | 3.61% | PASS |
| `merge_data_conflicts` | 60.58ms | 250.00ms | 24.2% | 1.21% | PASS |
| `merge_data_conflicts_with_resolve` | 60.52ms | 250.00ms | 24.2% | 0.91% | PASS |

Version-control ceiling result: **PASS**.

## Reproducing

The workload definitions live in `test/sysbench_compare*.sh` and `test/vc_perf_ceiling.sh`. The nightly workflow retains the complete raw samples and generated reports as Actions artifacts for 30 days.
