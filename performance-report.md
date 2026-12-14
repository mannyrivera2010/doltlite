# DoltLite Performance Report

> Nightly result: **PASS**
>
> Generated: 2026-12-14 02:44 UTC
>
> Commit: [`c741ef549a0c986248e405c3eee0625ff3b55613`](https://github.com/dolthub/doltlite/commit/c741ef549a0c986248e405c3eee0625ff3b55613)
>
> Runner: ubuntu26 20261129.15.1
>
> [GitHub Actions run](https://github.com/mannyrivera2010/doltlite/actions/runs/49190595327)

This report compares optimized DoltLite against stock SQLite on the same GitHub-hosted runner. Baseline and candidate execution order alternates on each repetition. Reported timings are medians; MAD is the median absolute deviation and describes run-to-run noise.

## SQL workload summary

| Key shape | Workloads | Samples/workload | Wall time | SQLite median total | DoltLite median total | Ratio | Median paired-ratio MAD | Result |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| int | 69 | 55 | 44m 53s | 6.21s | 7.48s | 1.206× | 1.36% | **PASS** |
| textpk | 69 | 55 | 1h 11m 0s | 7.57s | 7.98s | 1.054× | 2.79% | **PASS** |
| blobpk | 69 | 55 | 54m 54s | 6.58s | 7.76s | 1.180× | 2.15% | **PASS** |
| compositepk | 69 | 55 | 1h 25m 0s | 9.37s | 11.70s | 1.249× | 1.38% | **PASS** |

The absolute ceiling is 2.5× per ordinary workload and 2.0× for a section average. Durable autocommit writes use 10.0× and 5.0× ceilings respectively.

<details>
<summary>int workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 16.35ms | 17.69ms | 1.082× | 1.68% | PASS |
| mem_reads | `oltp_range_select` | 7.96ms | 8.40ms | 1.055× | 1.46% | PASS |
| mem_reads | `oltp_sum_range` | 7.21ms | 8.16ms | 1.132× | 1.71% | PASS |
| mem_reads | `oltp_order_range` | 1.97ms | 2.08ms | 1.053× | 1.74% | PASS |
| mem_reads | `oltp_distinct_range` | 2.62ms | 2.76ms | 1.054× | 1.28% | PASS |
| mem_reads | `oltp_index_scan` | 2.74ms | 3.41ms | 1.244× | 2.22% | PASS |
| mem_reads | `select_random_points` | 9.49ms | 8.84ms | 0.931× | 1.82% | PASS |
| mem_reads | `select_random_ranges` | 2.44ms | 2.52ms | 1.033× | 2.75% | PASS |
| mem_reads | `covering_index_scan` | 2.56ms | 2.60ms | 1.014× | 1.17% | PASS |
| mem_reads | `groupby_scan` | 22.33ms | 24.21ms | 1.084× | 0.62% | PASS |
| mem_reads | `index_join` | 4.28ms | 5.63ms | 1.318× | 1.27% | PASS |
| mem_reads | `index_join_scan` | 2.33ms | 3.55ms | 1.519× | 4.08% | PASS |
| mem_reads | `types_table_scan` | 775.35ms | 904.72ms | 1.167× | 0.18% | PASS |
| mem_reads | `table_scan` | 889.14ms | 978.85ms | 1.101× | 0.68% | PASS |
| mem_reads | `oltp_read_only` | 70.39ms | 79.08ms | 1.123× | 0.48% | PASS |
| mem_writes | `oltp_bulk_insert` | 105.73ms | 146.95ms | 1.390× | 0.43% | PASS |
| mem_writes | `oltp_insert` | 9.66ms | 17.20ms | 1.780× | 0.68% | PASS |
| mem_writes | `oltp_update_index` | 35.77ms | 72.83ms | 2.036× | 1.01% | PASS |
| mem_writes | `oltp_update_non_index` | 23.34ms | 40.30ms | 1.727× | 1.27% | PASS |
| mem_writes | `oltp_delete_insert` | 31.63ms | 52.56ms | 1.662× | 0.74% | PASS |
| mem_writes | `oltp_write_only` | 15.85ms | 30.96ms | 1.953× | 0.82% | PASS |
| mem_writes | `types_delete_insert` | 17.32ms | 27.48ms | 1.587× | 1.07% | PASS |
| mem_writes | `oltp_read_write` | 45.66ms | 71.98ms | 1.576× | 0.64% | PASS |
| file_reads | `oltp_point_select` | 38.73ms | 25.12ms | 0.649× | 0.95% | PASS |
| file_reads | `oltp_range_select` | 10.37ms | 9.30ms | 0.896× | 1.04% | PASS |
| file_reads | `oltp_sum_range` | 9.82ms | 9.17ms | 0.933× | 1.04% | PASS |
| file_reads | `oltp_order_range` | 2.29ms | 2.22ms | 0.970× | 2.03% | PASS |
| file_reads | `oltp_distinct_range` | 2.90ms | 2.89ms | 0.993× | 1.20% | PASS |
| file_reads | `oltp_index_scan` | 5.17ms | 4.31ms | 0.835× | 1.19% | PASS |
| file_reads | `select_random_points` | 12.27ms | 10.08ms | 0.822× | 1.31% | PASS |
| file_reads | `select_random_ranges` | 4.75ms | 3.33ms | 0.702× | 1.79% | PASS |
| file_reads | `covering_index_scan` | 4.83ms | 3.40ms | 0.703× | 1.20% | PASS |
| file_reads | `groupby_scan` | 22.91ms | 24.16ms | 1.054× | 0.56% | PASS |
| file_reads | `index_join` | 5.71ms | 6.32ms | 1.107× | 1.04% | PASS |
| file_reads | `index_join_scan` | 2.75ms | 3.76ms | 1.368× | 1.87% | PASS |
| file_reads | `types_table_scan` | 771.37ms | 902.23ms | 1.170× | 0.21% | PASS |
| file_reads | `table_scan` | 877.50ms | 980.77ms | 1.118× | 0.50% | PASS |
| file_reads | `oltp_read_only` | 101.06ms | 88.90ms | 0.880× | 0.77% | PASS |
| file_writes | `oltp_bulk_insert` | 112.04ms | 157.02ms | 1.401× | 0.49% | PASS |
| file_writes | `oltp_insert` | 12.69ms | 20.44ms | 1.611× | 1.28% | PASS |
| file_writes | `oltp_update_index` | 47.06ms | 85.31ms | 1.813× | 2.13% | PASS |
| file_writes | `oltp_update_non_index` | 32.15ms | 50.64ms | 1.575× | 1.47% | PASS |
| file_writes | `oltp_delete_insert` | 39.58ms | 63.08ms | 1.594× | 1.82% | PASS |
| file_writes | `oltp_write_only` | 24.91ms | 38.28ms | 1.537× | 1.50% | PASS |
| file_writes | `types_delete_insert` | 24.21ms | 31.28ms | 1.292× | 1.36% | PASS |
| file_writes | `oltp_read_write` | 54.67ms | 77.78ms | 1.423× | 1.67% | PASS |
| ac_reads | `oltp_point_select` | 22.95ms | 24.17ms | 1.054× | 1.15% | PASS |
| ac_reads | `oltp_range_select` | 7.66ms | 8.83ms | 1.153× | 3.03% | PASS |
| ac_reads | `oltp_sum_range` | 7.21ms | 8.64ms | 1.199× | 3.77% | PASS |
| ac_reads | `oltp_order_range` | 1.92ms | 2.09ms | 1.090× | 2.72% | PASS |
| ac_reads | `oltp_distinct_range` | 2.58ms | 2.76ms | 1.072× | 1.98% | PASS |
| ac_reads | `oltp_index_scan` | 3.44ms | 3.99ms | 1.160× | 2.39% | PASS |
| ac_reads | `select_random_points` | 9.08ms | 9.03ms | 0.995× | 4.87% | PASS |
| ac_reads | `select_random_ranges` | 2.91ms | 3.05ms | 1.049× | 5.76% | PASS |
| ac_reads | `covering_index_scan` | 3.27ms | 3.23ms | 0.987× | 0.65% | PASS |
| ac_reads | `groupby_scan` | 22.24ms | 24.29ms | 1.092× | 1.48% | PASS |
| ac_reads | `index_join` | 4.82ms | 6.15ms | 1.276× | 1.52% | PASS |
| ac_reads | `index_join_scan` | 2.51ms | 3.65ms | 1.455× | 2.63% | PASS |
| ac_reads | `types_table_scan` | 770.18ms | 901.56ms | 1.171× | 0.19% | PASS |
| ac_reads | `table_scan` | 873.77ms | 974.25ms | 1.115× | 0.48% | PASS |
| ac_reads | `oltp_read_only` | 76.24ms | 87.06ms | 1.142× | 0.62% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 8.14ms | 28.58ms | 3.509× | 5.60% | PASS |
| ac_writes | `oltp_insert_ac` | 9.13ms | 38.29ms | 4.192× | 5.03% | PASS |
| ac_writes | `oltp_update_index_ac` | 9.67ms | 45.52ms | 4.708× | 3.73% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 8.24ms | 32.06ms | 3.891× | 4.60% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 9.36ms | 41.70ms | 4.455× | 5.41% | PASS |
| ac_writes | `oltp_write_only_ac` | 9.22ms | 40.98ms | 4.447× | 5.34% | PASS |
| ac_writes | `types_delete_insert_ac` | 8.12ms | 34.27ms | 4.221× | 5.03% | PASS |
| ac_writes | `oltp_read_write_ac` | 11.63ms | 45.58ms | 3.920× | 2.27% | PASS |

</details>

<details>
<summary>textpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 20.96ms | 23.31ms | 1.112× | 2.65% | PASS |
| mem_reads | `oltp_range_select` | 9.71ms | 8.82ms | 0.909× | 4.65% | PASS |
| mem_reads | `oltp_sum_range` | 9.45ms | 8.95ms | 0.947× | 4.08% | PASS |
| mem_reads | `oltp_order_range` | 2.20ms | 2.10ms | 0.956× | 3.28% | PASS |
| mem_reads | `oltp_distinct_range` | 2.70ms | 2.52ms | 0.932× | 2.56% | PASS |
| mem_reads | `oltp_index_scan` | 3.45ms | 4.51ms | 1.307× | 3.80% | PASS |
| mem_reads | `select_random_points` | 14.76ms | 15.55ms | 1.054× | 4.64% | PASS |
| mem_reads | `select_random_ranges` | 3.00ms | 3.53ms | 1.176× | 2.75% | PASS |
| mem_reads | `covering_index_scan` | 2.89ms | 3.19ms | 1.105× | 11.74% | PASS |
| mem_reads | `groupby_scan` | 21.05ms | 20.95ms | 0.996× | 2.02% | PASS |
| mem_reads | `index_join` | 4.50ms | 5.53ms | 1.228× | 4.44% | PASS |
| mem_reads | `index_join_scan` | 3.33ms | 4.32ms | 1.297× | 14.28% | PASS |
| mem_reads | `types_table_scan` | 733.97ms | 763.48ms | 1.040× | 4.84% | PASS |
| mem_reads | `table_scan` | 923.78ms | 890.41ms | 0.964× | 9.37% | PASS |
| mem_reads | `oltp_read_only` | 77.65ms | 76.85ms | 0.990× | 3.16% | PASS |
| mem_writes | `oltp_bulk_insert` | 137.02ms | 211.08ms | 1.541× | 1.37% | PASS |
| mem_writes | `oltp_insert` | 13.03ms | 26.12ms | 2.004× | 1.66% | PASS |
| mem_writes | `oltp_update_index` | 45.65ms | 94.17ms | 2.063× | 2.46% | PASS |
| mem_writes | `oltp_update_non_index` | 33.23ms | 61.81ms | 1.860× | 1.74% | PASS |
| mem_writes | `oltp_delete_insert` | 32.84ms | 72.41ms | 2.205× | 1.72% | PASS |
| mem_writes | `oltp_write_only` | 19.00ms | 45.53ms | 2.397× | 2.41% | PASS |
| mem_writes | `types_delete_insert` | 21.57ms | 38.22ms | 1.772× | 2.79% | PASS |
| mem_writes | `oltp_read_write` | 60.01ms | 92.80ms | 1.546× | 3.27% | PASS |
| file_reads | `oltp_point_select` | 72.56ms | 41.52ms | 0.572× | 1.71% | PASS |
| file_reads | `oltp_range_select` | 14.87ms | 10.38ms | 0.698× | 2.60% | PASS |
| file_reads | `oltp_sum_range` | 14.80ms | 10.48ms | 0.708× | 2.09% | PASS |
| file_reads | `oltp_order_range` | 2.83ms | 2.31ms | 0.815× | 1.66% | PASS |
| file_reads | `oltp_distinct_range` | 3.31ms | 2.70ms | 0.816× | 1.37% | PASS |
| file_reads | `oltp_index_scan` | 8.80ms | 6.13ms | 0.697× | 1.98% | PASS |
| file_reads | `select_random_points` | 18.73ms | 15.59ms | 0.833× | 2.61% | PASS |
| file_reads | `select_random_ranges` | 8.57ms | 5.44ms | 0.635× | 1.87% | PASS |
| file_reads | `covering_index_scan` | 10.13ms | 5.36ms | 0.529× | 1.16% | PASS |
| file_reads | `groupby_scan` | 23.15ms | 21.78ms | 0.941× | 1.31% | PASS |
| file_reads | `index_join` | 8.45ms | 7.68ms | 0.909× | 3.23% | PASS |
| file_reads | `index_join_scan` | 4.26ms | 4.50ms | 1.056× | 1.56% | PASS |
| file_reads | `types_table_scan` | 879.43ms | 816.19ms | 0.928× | 2.24% | PASS |
| file_reads | `table_scan` | 972.86ms | 888.72ms | 0.914× | 7.36% | PASS |
| file_reads | `oltp_read_only` | 148.37ms | 99.46ms | 0.670× | 2.21% | PASS |
| file_writes | `oltp_bulk_insert` | 191.87ms | 288.82ms | 1.505× | 3.54% | PASS |
| file_writes | `oltp_insert` | 49.83ms | 52.87ms | 1.061× | 9.01% | PASS |
| file_writes | `oltp_update_index` | 198.30ms | 197.54ms | 0.996× | 2.64% | PASS |
| file_writes | `oltp_update_non_index` | 131.67ms | 129.28ms | 0.982× | 1.99% | PASS |
| file_writes | `oltp_delete_insert` | 160.89ms | 154.94ms | 0.963× | 4.21% | PASS |
| file_writes | `oltp_write_only` | 120.48ms | 99.60ms | 0.827× | 1.97% | PASS |
| file_writes | `types_delete_insert` | 90.62ms | 79.36ms | 0.876× | 5.84% | PASS |
| file_writes | `oltp_read_write` | 151.85ms | 142.90ms | 0.941× | 5.20% | PASS |
| ac_reads | `oltp_point_select` | 35.84ms | 40.24ms | 1.123× | 2.17% | PASS |
| ac_reads | `oltp_range_select` | 10.87ms | 10.19ms | 0.937× | 4.64% | PASS |
| ac_reads | `oltp_sum_range` | 10.54ms | 10.52ms | 0.998× | 2.60% | PASS |
| ac_reads | `oltp_order_range` | 2.50ms | 2.29ms | 0.916× | 2.33% | PASS |
| ac_reads | `oltp_distinct_range` | 3.01ms | 2.76ms | 0.917× | 2.35% | PASS |
| ac_reads | `oltp_index_scan` | 5.07ms | 5.98ms | 1.180× | 3.10% | PASS |
| ac_reads | `select_random_points` | 14.29ms | 15.02ms | 1.051× | 2.96% | PASS |
| ac_reads | `select_random_ranges` | 4.56ms | 5.16ms | 1.130× | 2.42% | PASS |
| ac_reads | `covering_index_scan` | 4.86ms | 4.59ms | 0.944× | 4.66% | PASS |
| ac_reads | `groupby_scan` | 21.07ms | 20.94ms | 0.994× | 1.69% | PASS |
| ac_reads | `index_join` | 7.05ms | 8.15ms | 1.155× | 6.58% | PASS |
| ac_reads | `index_join_scan` | 3.86ms | 4.37ms | 1.131× | 3.92% | PASS |
| ac_reads | `types_table_scan` | 722.32ms | 772.70ms | 1.070× | 1.88% | PASS |
| ac_reads | `table_scan` | 922.78ms | 875.62ms | 0.949× | 6.74% | PASS |
| ac_reads | `oltp_read_only` | 101.50ms | 104.19ms | 1.027× | 2.43% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 25.96ms | 53.48ms | 2.060× | 6.89% | PASS |
| ac_writes | `oltp_insert_ac` | 29.07ms | 64.97ms | 2.235× | 6.70% | PASS |
| ac_writes | `oltp_update_index_ac` | 29.94ms | 77.72ms | 2.596× | 9.04% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 25.48ms | 61.29ms | 2.405× | 8.31% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 28.06ms | 71.78ms | 2.558× | 9.07% | PASS |
| ac_writes | `oltp_write_only_ac` | 27.68ms | 69.57ms | 2.514× | 7.77% | PASS |
| ac_writes | `types_delete_insert_ac` | 19.46ms | 61.61ms | 3.167× | 4.48% | PASS |
| ac_writes | `oltp_read_write_ac` | 31.26ms | 73.72ms | 2.358× | 6.00% | PASS |

</details>

<details>
<summary>blobpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 18.03ms | 22.29ms | 1.236× | 3.17% | PASS |
| mem_reads | `oltp_range_select` | 8.50ms | 9.33ms | 1.098× | 8.53% | PASS |
| mem_reads | `oltp_sum_range` | 8.41ms | 9.02ms | 1.072× | 8.38% | PASS |
| mem_reads | `oltp_order_range` | 1.85ms | 2.10ms | 1.140× | 2.92% | PASS |
| mem_reads | `oltp_distinct_range` | 2.46ms | 2.75ms | 1.118× | 2.33% | PASS |
| mem_reads | `oltp_index_scan` | 2.76ms | 3.61ms | 1.305× | 3.21% | PASS |
| mem_reads | `select_random_points` | 11.74ms | 14.71ms | 1.254× | 3.51% | PASS |
| mem_reads | `select_random_ranges` | 2.19ms | 3.26ms | 1.487× | 2.26% | PASS |
| mem_reads | `covering_index_scan` | 2.76ms | 2.67ms | 0.970× | 0.91% | PASS |
| mem_reads | `groupby_scan` | 22.38ms | 24.06ms | 1.075× | 0.52% | PASS |
| mem_reads | `index_join` | 4.67ms | 6.13ms | 1.312× | 1.21% | PASS |
| mem_reads | `index_join_scan` | 2.51ms | 3.48ms | 1.387× | 1.99% | PASS |
| mem_reads | `types_table_scan` | 801.41ms | 882.55ms | 1.101× | 0.53% | PASS |
| mem_reads | `table_scan` | 925.22ms | 962.49ms | 1.040× | 1.07% | PASS |
| mem_reads | `oltp_read_only` | 75.29ms | 85.56ms | 1.136× | 1.63% | PASS |
| mem_writes | `oltp_bulk_insert` | 134.37ms | 199.08ms | 1.482× | 0.44% | PASS |
| mem_writes | `oltp_insert` | 12.58ms | 24.11ms | 1.916× | 0.95% | PASS |
| mem_writes | `oltp_update_index` | 44.09ms | 86.73ms | 1.967× | 1.93% | PASS |
| mem_writes | `oltp_update_non_index` | 29.23ms | 54.47ms | 1.863× | 1.99% | PASS |
| mem_writes | `oltp_delete_insert` | 28.92ms | 63.67ms | 2.201× | 0.66% | PASS |
| mem_writes | `oltp_write_only` | 15.87ms | 39.01ms | 2.458× | 1.79% | PASS |
| mem_writes | `types_delete_insert` | 18.69ms | 34.95ms | 1.870× | 2.15% | PASS |
| mem_writes | `oltp_read_write` | 48.64ms | 84.70ms | 1.742× | 0.73% | PASS |
| file_reads | `oltp_point_select` | 39.60ms | 29.45ms | 0.744× | 1.31% | PASS |
| file_reads | `oltp_range_select` | 10.35ms | 9.89ms | 0.956× | 4.53% | PASS |
| file_reads | `oltp_sum_range` | 9.77ms | 9.58ms | 0.980× | 3.09% | PASS |
| file_reads | `oltp_order_range` | 2.20ms | 2.21ms | 1.007× | 2.52% | PASS |
| file_reads | `oltp_distinct_range` | 2.93ms | 2.92ms | 0.998× | 2.39% | PASS |
| file_reads | `oltp_index_scan` | 5.36ms | 4.73ms | 0.882× | 1.32% | PASS |
| file_reads | `select_random_points` | 14.59ms | 15.58ms | 1.068× | 3.45% | PASS |
| file_reads | `select_random_ranges` | 4.53ms | 3.97ms | 0.877× | 2.52% | PASS |
| file_reads | `covering_index_scan` | 4.97ms | 3.39ms | 0.683× | 0.71% | PASS |
| file_reads | `groupby_scan` | 22.69ms | 24.23ms | 1.068× | 0.40% | PASS |
| file_reads | `index_join` | 6.01ms | 6.84ms | 1.137× | 2.15% | PASS |
| file_reads | `index_join_scan` | 2.83ms | 3.68ms | 1.301× | 2.64% | PASS |
| file_reads | `types_table_scan` | 800.18ms | 888.33ms | 1.110× | 0.64% | PASS |
| file_reads | `table_scan` | 926.38ms | 965.61ms | 1.042× | 1.05% | PASS |
| file_reads | `oltp_read_only` | 105.03ms | 95.84ms | 0.913× | 1.09% | PASS |
| file_writes | `oltp_bulk_insert` | 143.19ms | 213.16ms | 1.489× | 0.74% | PASS |
| file_writes | `oltp_insert` | 17.20ms | 30.22ms | 1.757× | 1.94% | PASS |
| file_writes | `oltp_update_index` | 58.67ms | 100.82ms | 1.719× | 2.50% | PASS |
| file_writes | `oltp_update_non_index` | 42.07ms | 65.71ms | 1.562× | 2.77% | PASS |
| file_writes | `oltp_delete_insert` | 44.20ms | 79.04ms | 1.788× | 2.30% | PASS |
| file_writes | `oltp_write_only` | 28.29ms | 50.30ms | 1.778× | 2.34% | PASS |
| file_writes | `types_delete_insert` | 28.97ms | 41.92ms | 1.447× | 2.19% | PASS |
| file_writes | `oltp_read_write` | 64.48ms | 99.53ms | 1.544× | 1.12% | PASS |
| ac_reads | `oltp_point_select` | 26.31ms | 30.21ms | 1.148× | 0.81% | PASS |
| ac_reads | `oltp_range_select` | 10.27ms | 10.24ms | 0.997× | 2.23% | PASS |
| ac_reads | `oltp_sum_range` | 10.01ms | 9.93ms | 0.993× | 4.09% | PASS |
| ac_reads | `oltp_order_range` | 2.25ms | 2.25ms | 1.001× | 2.86% | PASS |
| ac_reads | `oltp_distinct_range` | 2.77ms | 2.90ms | 1.047× | 2.14% | PASS |
| ac_reads | `oltp_index_scan` | 3.69ms | 4.58ms | 1.241× | 2.14% | PASS |
| ac_reads | `select_random_points` | 12.93ms | 14.82ms | 1.146× | 3.48% | PASS |
| ac_reads | `select_random_ranges` | 3.21ms | 4.02ms | 1.254× | 3.18% | PASS |
| ac_reads | `covering_index_scan` | 3.48ms | 3.40ms | 0.977× | 1.05% | PASS |
| ac_reads | `groupby_scan` | 22.52ms | 24.21ms | 1.075× | 0.54% | PASS |
| ac_reads | `index_join` | 5.37ms | 6.92ms | 1.289× | 1.18% | PASS |
| ac_reads | `index_join_scan` | 3.15ms | 4.46ms | 1.416× | 5.35% | PASS |
| ac_reads | `types_table_scan` | 801.39ms | 888.56ms | 1.109× | 0.46% | PASS |
| ac_reads | `table_scan` | 896.51ms | 964.60ms | 1.076× | 1.42% | PASS |
| ac_reads | `oltp_read_only` | 86.30ms | 96.54ms | 1.119× | 1.13% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 8.44ms | 28.34ms | 3.360× | 5.52% | PASS |
| ac_writes | `oltp_insert_ac` | 11.33ms | 47.56ms | 4.198× | 9.82% | PASS |
| ac_writes | `oltp_update_index_ac` | 10.90ms | 48.71ms | 4.467× | 4.46% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 8.49ms | 34.33ms | 4.043× | 4.07% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 9.07ms | 42.33ms | 4.667× | 3.99% | PASS |
| ac_writes | `oltp_write_only_ac` | 9.26ms | 42.44ms | 4.582× | 2.65% | PASS |
| ac_writes | `types_delete_insert_ac` | 8.26ms | 35.99ms | 4.358× | 6.77% | PASS |
| ac_writes | `oltp_read_write_ac` | 12.11ms | 45.54ms | 3.760× | 5.14% | PASS |

</details>

<details>
<summary>compositepk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 31.78ms | 39.43ms | 1.241× | 1.54% | PASS |
| mem_reads | `oltp_range_select` | 18.98ms | 21.56ms | 1.136× | 1.42% | PASS |
| mem_reads | `oltp_sum_range` | 17.31ms | 20.86ms | 1.205× | 1.26% | PASS |
| mem_reads | `oltp_order_range` | 3.50ms | 3.89ms | 1.110× | 0.98% | PASS |
| mem_reads | `oltp_distinct_range` | 4.55ms | 4.99ms | 1.098× | 1.41% | PASS |
| mem_reads | `oltp_index_scan` | 4.33ms | 5.87ms | 1.355× | 1.93% | PASS |
| mem_reads | `select_random_points` | 25.48ms | 30.42ms | 1.194× | 1.48% | PASS |
| mem_reads | `select_random_ranges` | 7.36ms | 8.82ms | 1.198× | 1.44% | PASS |
| mem_reads | `covering_index_scan` | 4.12ms | 4.11ms | 1.000× | 2.23% | PASS |
| mem_reads | `groupby_scan` | 37.26ms | 41.45ms | 1.112× | 2.31% | PASS |
| mem_reads | `index_join` | 8.06ms | 10.39ms | 1.290× | 1.60% | PASS |
| mem_reads | `index_join_scan` | 3.97ms | 5.49ms | 1.382× | 3.06% | PASS |
| mem_reads | `types_table_scan` | 1.04s | 1.23s | 1.186× | 0.30% | PASS |
| mem_reads | `table_scan` | 1.16s | 1.33s | 1.148× | 0.39% | PASS |
| mem_reads | `oltp_read_only` | 148.55ms | 170.41ms | 1.147× | 0.90% | PASS |
| mem_writes | `oltp_bulk_insert` | 239.10ms | 353.97ms | 1.480× | 1.17% | PASS |
| mem_writes | `oltp_insert` | 18.46ms | 36.86ms | 1.997× | 0.68% | PASS |
| mem_writes | `oltp_update_index` | 65.42ms | 117.81ms | 1.801× | 0.95% | PASS |
| mem_writes | `oltp_update_non_index` | 48.84ms | 84.72ms | 1.735× | 0.98% | PASS |
| mem_writes | `oltp_delete_insert` | 47.87ms | 97.91ms | 2.046× | 0.96% | PASS |
| mem_writes | `oltp_write_only` | 26.08ms | 60.12ms | 2.305× | 0.89% | PASS |
| mem_writes | `types_delete_insert` | 32.24ms | 55.40ms | 1.719× | 1.24% | PASS |
| mem_writes | `oltp_read_write` | 99.84ms | 157.81ms | 1.581× | 0.82% | PASS |
| file_reads | `oltp_point_select` | 100.26ms | 63.51ms | 0.633× | 1.07% | PASS |
| file_reads | `oltp_range_select` | 25.83ms | 24.31ms | 0.941× | 1.21% | PASS |
| file_reads | `oltp_sum_range` | 24.56ms | 23.65ms | 0.963× | 1.37% | PASS |
| file_reads | `oltp_order_range` | 4.36ms | 4.24ms | 0.974× | 1.38% | PASS |
| file_reads | `oltp_distinct_range` | 5.45ms | 5.34ms | 0.981× | 1.68% | PASS |
| file_reads | `oltp_index_scan` | 11.33ms | 8.60ms | 0.759× | 1.44% | PASS |
| file_reads | `select_random_points` | 34.09ms | 34.14ms | 1.002× | 1.26% | PASS |
| file_reads | `select_random_ranges` | 14.59ms | 11.52ms | 0.789× | 1.56% | PASS |
| file_reads | `covering_index_scan` | 10.95ms | 6.74ms | 0.616× | 1.15% | PASS |
| file_reads | `groupby_scan` | 38.23ms | 42.62ms | 1.115× | 1.66% | PASS |
| file_reads | `index_join` | 12.01ms | 12.34ms | 1.028× | 1.44% | PASS |
| file_reads | `index_join_scan` | 5.05ms | 5.92ms | 1.173× | 2.19% | PASS |
| file_reads | `types_table_scan` | 1.05s | 1.23s | 1.179× | 0.37% | PASS |
| file_reads | `table_scan` | 1.17s | 1.33s | 1.144× | 0.50% | PASS |
| file_reads | `oltp_read_only` | 249.69ms | 207.79ms | 0.832× | 0.60% | PASS |
| file_writes | `oltp_bulk_insert` | 252.37ms | 375.16ms | 1.487× | 0.96% | PASS |
| file_writes | `oltp_insert` | 25.22ms | 46.83ms | 1.857× | 0.94% | PASS |
| file_writes | `oltp_update_index` | 94.17ms | 145.91ms | 1.549× | 1.01% | PASS |
| file_writes | `oltp_update_non_index` | 74.78ms | 106.75ms | 1.427× | 1.18% | PASS |
| file_writes | `oltp_delete_insert` | 74.88ms | 122.67ms | 1.638× | 1.10% | PASS |
| file_writes | `oltp_write_only` | 49.99ms | 79.73ms | 1.595× | 1.00% | PASS |
| file_writes | `types_delete_insert` | 48.03ms | 68.78ms | 1.432× | 1.78% | PASS |
| file_writes | `oltp_read_write` | 123.81ms | 177.40ms | 1.433× | 1.18% | PASS |
| ac_reads | `oltp_point_select` | 53.60ms | 63.60ms | 1.186× | 1.19% | PASS |
| ac_reads | `oltp_range_select` | 21.47ms | 24.34ms | 1.134× | 2.13% | PASS |
| ac_reads | `oltp_sum_range` | 20.46ms | 23.78ms | 1.162× | 1.58% | PASS |
| ac_reads | `oltp_order_range` | 3.88ms | 4.24ms | 1.093× | 1.92% | PASS |
| ac_reads | `oltp_distinct_range` | 4.95ms | 5.37ms | 1.085× | 1.38% | PASS |
| ac_reads | `oltp_index_scan` | 6.66ms | 8.50ms | 1.277× | 2.01% | PASS |
| ac_reads | `select_random_points` | 28.36ms | 34.05ms | 1.201× | 1.78% | PASS |
| ac_reads | `select_random_ranges` | 9.80ms | 11.52ms | 1.175× | 1.49% | PASS |
| ac_reads | `covering_index_scan` | 6.39ms | 6.73ms | 1.054× | 1.12% | PASS |
| ac_reads | `groupby_scan` | 37.67ms | 42.70ms | 1.133× | 1.75% | PASS |
| ac_reads | `index_join` | 9.55ms | 12.31ms | 1.289× | 1.68% | PASS |
| ac_reads | `index_join_scan` | 4.49ms | 5.95ms | 1.325× | 1.56% | PASS |
| ac_reads | `types_table_scan` | 1.04s | 1.23s | 1.180× | 0.55% | PASS |
| ac_reads | `table_scan` | 1.16s | 1.33s | 1.145× | 0.47% | PASS |
| ac_reads | `oltp_read_only` | 181.31ms | 207.49ms | 1.144× | 0.82% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 21.03ms | 62.63ms | 2.978× | 5.76% | PASS |
| ac_writes | `oltp_insert_ac` | 23.86ms | 83.23ms | 3.488× | 4.08% | PASS |
| ac_writes | `oltp_update_index_ac` | 25.59ms | 94.30ms | 3.686× | 4.44% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 21.80ms | 74.59ms | 3.421× | 5.39% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 23.06ms | 84.14ms | 3.649× | 5.18% | PASS |
| ac_writes | `oltp_write_only_ac` | 23.18ms | 84.38ms | 3.641× | 4.41% | PASS |
| ac_writes | `types_delete_insert_ac` | 21.25ms | 74.14ms | 3.488× | 6.12% | PASS |
| ac_writes | `oltp_read_write_ac` | 28.90ms | 90.70ms | 3.138× | 3.80% | PASS |

</details>

## Version-control latency

Wall time: 1m 53s. Samples per benchmark: 101.

| Benchmark | Median | Ceiling | Ceiling used | MAD | Result |
|---|---:|---:|---:|---:|---|
| `status_clean_many_tables` | 62.71ms | 200.00ms | 31.4% | 0.75% | PASS |
| `status_dirty_many_tables` | 64.79ms | 200.00ms | 32.4% | 0.46% | PASS |
| `diff_regular_working_one_table` | 58.61ms | 150.00ms | 39.1% | 0.34% | PASS |
| `diff_regular_working_many_tables` | 68.46ms | 200.00ms | 34.2% | 0.58% | PASS |
| `diff_stat_working_many_tables` | 68.54ms | 200.00ms | 34.3% | 0.82% | PASS |
| `diff_schema_working_many_tables` | 68.25ms | 200.00ms | 34.1% | 0.47% | PASS |
| `branch_list_many_branches` | 15.77ms | 100.00ms | 15.8% | 1.24% | PASS |
| `branch_create_delete` | 24.02ms | 100.00ms | 24.0% | 7.35% | PASS |
| `checkout_branch_clean` | 89.33ms | 200.00ms | 44.7% | 8.84% | PASS |
| `merge_data_no_conflicts` | 29.41ms | 150.00ms | 19.6% | 5.71% | PASS |
| `merge_schema_no_conflicts` | 15.62ms | 100.00ms | 15.6% | 3.90% | PASS |
| `merge_data_conflicts` | 94.13ms | 250.00ms | 37.7% | 0.32% | PASS |
| `merge_data_conflicts_with_resolve` | 94.48ms | 250.00ms | 37.8% | 0.35% | PASS |

Version-control ceiling result: **PASS**.

## Reproducing

The workload definitions live in `test/sysbench_compare*.sh` and `test/vc_perf_ceiling.sh`. The nightly workflow retains the complete raw samples and generated reports as Actions artifacts for 30 days.
