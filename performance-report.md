# DoltLite Performance Report

> Nightly result: **PASS**
>
> Generated: 2026-12-12 04:15 UTC
>
> Commit: [`c741ef549a0c986248e405c3eee0625ff3b55613`](https://github.com/dolthub/doltlite/commit/c741ef549a0c986248e405c3eee0625ff3b55613)
>
> Runner: ubuntu26 20261129.15.1
>
> [GitHub Actions run](https://github.com/mannyrivera2010/doltlite/actions/runs/48921028538)

This report compares optimized DoltLite against stock SQLite on the same GitHub-hosted runner. Baseline and candidate execution order alternates on each repetition. Reported timings are medians; MAD is the median absolute deviation and describes run-to-run noise.

## SQL workload summary

| Key shape | Workloads | Samples/workload | Wall time | SQLite median total | DoltLite median total | Ratio | Median paired-ratio MAD | Result |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| int | 69 | 55 | 45m 36s | 6.32s | 7.54s | 1.193× | 1.35% | **PASS** |
| textpk | 69 | 55 | 1h 27m 0s | 9.39s | 9.89s | 1.054× | 1.74% | **PASS** |
| blobpk | 69 | 55 | 57m 11s | 6.73s | 7.94s | 1.180× | 1.27% | **PASS** |
| compositepk | 69 | 55 | 1h 26m 45s | 9.72s | 11.85s | 1.218× | 1.53% | **PASS** |

The absolute ceiling is 2.5× per ordinary workload and 2.0× for a section average. Durable autocommit writes use 10.0× and 5.0× ceilings respectively.

<details>
<summary>int workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 17.25ms | 18.35ms | 1.064× | 0.90% | PASS |
| mem_reads | `oltp_range_select` | 8.34ms | 8.58ms | 1.029× | 1.03% | PASS |
| mem_reads | `oltp_sum_range` | 7.73ms | 8.42ms | 1.089× | 1.03% | PASS |
| mem_reads | `oltp_order_range` | 2.05ms | 2.15ms | 1.050× | 1.57% | PASS |
| mem_reads | `oltp_distinct_range` | 2.67ms | 2.80ms | 1.050× | 0.90% | PASS |
| mem_reads | `oltp_index_scan` | 2.93ms | 3.61ms | 1.231× | 1.10% | PASS |
| mem_reads | `select_random_points` | 9.85ms | 9.15ms | 0.929× | 1.56% | PASS |
| mem_reads | `select_random_ranges` | 2.61ms | 2.67ms | 1.023× | 2.92% | PASS |
| mem_reads | `covering_index_scan` | 2.60ms | 2.81ms | 1.084× | 1.56% | PASS |
| mem_reads | `groupby_scan` | 22.32ms | 24.33ms | 1.090× | 0.46% | PASS |
| mem_reads | `index_join` | 4.47ms | 6.29ms | 1.407× | 1.21% | PASS |
| mem_reads | `index_join_scan` | 2.51ms | 3.78ms | 1.510× | 2.04% | PASS |
| mem_reads | `types_table_scan` | 782.81ms | 904.76ms | 1.156× | 0.60% | PASS |
| mem_reads | `table_scan` | 919.27ms | 984.25ms | 1.071× | 4.49% | PASS |
| mem_reads | `oltp_read_only` | 76.49ms | 82.58ms | 1.080× | 1.35% | PASS |
| mem_writes | `oltp_bulk_insert` | 105.11ms | 148.30ms | 1.411× | 0.42% | PASS |
| mem_writes | `oltp_insert` | 9.65ms | 17.72ms | 1.837× | 0.58% | PASS |
| mem_writes | `oltp_update_index` | 38.22ms | 77.80ms | 2.036× | 1.00% | PASS |
| mem_writes | `oltp_update_non_index` | 24.55ms | 41.88ms | 1.706× | 1.11% | PASS |
| mem_writes | `oltp_delete_insert` | 32.63ms | 54.22ms | 1.662× | 1.10% | PASS |
| mem_writes | `oltp_write_only` | 15.76ms | 30.69ms | 1.948× | 0.77% | PASS |
| mem_writes | `types_delete_insert` | 17.17ms | 27.37ms | 1.594× | 0.96% | PASS |
| mem_writes | `oltp_read_write` | 42.49ms | 68.49ms | 1.612× | 1.82% | PASS |
| file_reads | `oltp_point_select` | 38.20ms | 24.81ms | 0.649× | 0.73% | PASS |
| file_reads | `oltp_range_select` | 10.30ms | 9.26ms | 0.899× | 1.18% | PASS |
| file_reads | `oltp_sum_range` | 9.57ms | 8.98ms | 0.938× | 1.08% | PASS |
| file_reads | `oltp_order_range` | 2.10ms | 2.11ms | 1.002× | 1.84% | PASS |
| file_reads | `oltp_distinct_range` | 2.77ms | 2.79ms | 1.005× | 1.66% | PASS |
| file_reads | `oltp_index_scan` | 5.00ms | 4.08ms | 0.815× | 1.29% | PASS |
| file_reads | `select_random_points` | 11.33ms | 9.41ms | 0.831× | 2.74% | PASS |
| file_reads | `select_random_ranges` | 4.66ms | 3.28ms | 0.703× | 1.55% | PASS |
| file_reads | `covering_index_scan` | 4.83ms | 3.38ms | 0.700× | 1.67% | PASS |
| file_reads | `groupby_scan` | 22.82ms | 24.29ms | 1.064× | 0.71% | PASS |
| file_reads | `index_join` | 5.75ms | 6.59ms | 1.145× | 1.56% | PASS |
| file_reads | `index_join_scan` | 2.75ms | 3.80ms | 1.379× | 1.44% | PASS |
| file_reads | `types_table_scan` | 778.22ms | 907.95ms | 1.167× | 0.35% | PASS |
| file_reads | `table_scan` | 895.70ms | 981.38ms | 1.096× | 0.98% | PASS |
| file_reads | `oltp_read_only` | 104.29ms | 90.10ms | 0.864× | 1.03% | PASS |
| file_writes | `oltp_bulk_insert` | 113.28ms | 159.56ms | 1.409× | 0.82% | PASS |
| file_writes | `oltp_insert` | 12.84ms | 20.87ms | 1.625× | 1.34% | PASS |
| file_writes | `oltp_update_index` | 49.48ms | 88.89ms | 1.796× | 1.70% | PASS |
| file_writes | `oltp_update_non_index` | 35.60ms | 54.76ms | 1.538× | 1.74% | PASS |
| file_writes | `oltp_delete_insert` | 43.24ms | 68.85ms | 1.592× | 1.05% | PASS |
| file_writes | `oltp_write_only` | 26.55ms | 39.85ms | 1.501× | 1.41% | PASS |
| file_writes | `types_delete_insert` | 25.86ms | 33.08ms | 1.279× | 1.99% | PASS |
| file_writes | `oltp_read_write` | 58.77ms | 82.84ms | 1.410× | 1.56% | PASS |
| ac_reads | `oltp_point_select` | 24.20ms | 25.17ms | 1.040× | 0.91% | PASS |
| ac_reads | `oltp_range_select` | 9.27ms | 9.32ms | 1.006× | 0.78% | PASS |
| ac_reads | `oltp_sum_range` | 8.65ms | 9.19ms | 1.061× | 1.07% | PASS |
| ac_reads | `oltp_order_range` | 2.17ms | 2.23ms | 1.027× | 1.91% | PASS |
| ac_reads | `oltp_distinct_range` | 2.82ms | 2.90ms | 1.028× | 1.32% | PASS |
| ac_reads | `oltp_index_scan` | 3.87ms | 4.46ms | 1.151× | 1.34% | PASS |
| ac_reads | `select_random_points` | 11.18ms | 10.24ms | 0.916× | 1.79% | PASS |
| ac_reads | `select_random_ranges` | 3.44ms | 3.38ms | 0.982× | 2.50% | PASS |
| ac_reads | `covering_index_scan` | 3.37ms | 3.47ms | 1.028× | 2.01% | PASS |
| ac_reads | `groupby_scan` | 22.58ms | 24.21ms | 1.072× | 0.99% | PASS |
| ac_reads | `index_join` | 5.04ms | 6.43ms | 1.277× | 1.49% | PASS |
| ac_reads | `index_join_scan` | 2.71ms | 3.84ms | 1.421× | 1.76% | PASS |
| ac_reads | `types_table_scan` | 778.55ms | 909.51ms | 1.168× | 0.25% | PASS |
| ac_reads | `table_scan` | 879.43ms | 973.83ms | 1.107× | 0.52% | PASS |
| ac_reads | `oltp_read_only` | 80.39ms | 88.39ms | 1.100× | 1.46% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 8.30ms | 27.80ms | 3.351× | 5.40% | PASS |
| ac_writes | `oltp_insert_ac` | 9.31ms | 37.51ms | 4.029× | 4.64% | PASS |
| ac_writes | `oltp_update_index_ac` | 9.92ms | 45.83ms | 4.622× | 4.56% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 8.41ms | 32.91ms | 3.914× | 5.66% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 9.11ms | 42.19ms | 4.634× | 2.92% | PASS |
| ac_writes | `oltp_write_only_ac` | 9.19ms | 41.07ms | 4.471× | 3.80% | PASS |
| ac_writes | `types_delete_insert_ac` | 8.22ms | 32.83ms | 3.995× | 5.12% | PASS |
| ac_writes | `oltp_read_write_ac` | 11.37ms | 44.87ms | 3.947× | 3.63% | PASS |

</details>

<details>
<summary>textpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 23.86ms | 27.57ms | 1.156× | 1.78% | PASS |
| mem_reads | `oltp_range_select` | 12.95ms | 11.19ms | 0.864× | 3.55% | PASS |
| mem_reads | `oltp_sum_range` | 11.49ms | 11.41ms | 0.993× | 2.84% | PASS |
| mem_reads | `oltp_order_range` | 2.68ms | 2.58ms | 0.966× | 2.07% | PASS |
| mem_reads | `oltp_distinct_range` | 3.43ms | 3.35ms | 0.976× | 1.00% | PASS |
| mem_reads | `oltp_index_scan` | 3.68ms | 4.80ms | 1.305× | 1.85% | PASS |
| mem_reads | `select_random_points` | 14.93ms | 16.66ms | 1.116× | 3.29% | PASS |
| mem_reads | `select_random_ranges` | 3.59ms | 4.28ms | 1.193× | 2.15% | PASS |
| mem_reads | `covering_index_scan` | 3.80ms | 3.67ms | 0.966× | 2.06% | PASS |
| mem_reads | `groupby_scan` | 27.77ms | 27.50ms | 0.990× | 0.80% | PASS |
| mem_reads | `index_join` | 5.74ms | 7.17ms | 1.250× | 2.74% | PASS |
| mem_reads | `index_join_scan` | 4.49ms | 4.80ms | 1.071× | 4.86% | PASS |
| mem_reads | `types_table_scan` | 945.49ms | 1.01s | 1.072× | 3.48% | PASS |
| mem_reads | `table_scan` | 1.24s | 1.09s | 0.885× | 6.24% | PASS |
| mem_reads | `oltp_read_only` | 109.11ms | 107.18ms | 0.982× | 2.81% | PASS |
| mem_writes | `oltp_bulk_insert` | 178.80ms | 273.73ms | 1.531× | 1.06% | PASS |
| mem_writes | `oltp_insert` | 19.44ms | 32.82ms | 1.688× | 2.99% | PASS |
| mem_writes | `oltp_update_index` | 68.29ms | 120.97ms | 1.771× | 3.47% | PASS |
| mem_writes | `oltp_update_non_index` | 45.04ms | 76.31ms | 1.694× | 1.70% | PASS |
| mem_writes | `oltp_delete_insert` | 44.74ms | 88.37ms | 1.975× | 1.43% | PASS |
| mem_writes | `oltp_write_only` | 25.82ms | 54.06ms | 2.093× | 1.41% | PASS |
| mem_writes | `types_delete_insert` | 28.32ms | 46.94ms | 1.657× | 1.58% | PASS |
| mem_writes | `oltp_read_write` | 73.73ms | 111.20ms | 1.508× | 2.09% | PASS |
| file_reads | `oltp_point_select` | 92.66ms | 50.91ms | 0.549× | 0.67% | PASS |
| file_reads | `oltp_range_select` | 19.91ms | 13.42ms | 0.674× | 1.74% | PASS |
| file_reads | `oltp_sum_range` | 18.44ms | 13.44ms | 0.728× | 1.22% | PASS |
| file_reads | `oltp_order_range` | 3.53ms | 2.87ms | 0.813× | 1.26% | PASS |
| file_reads | `oltp_distinct_range` | 4.30ms | 3.62ms | 0.842× | 0.73% | PASS |
| file_reads | `oltp_index_scan` | 11.13ms | 7.34ms | 0.660× | 0.67% | PASS |
| file_reads | `select_random_points` | 22.40ms | 18.71ms | 0.835× | 0.98% | PASS |
| file_reads | `select_random_ranges` | 10.44ms | 6.56ms | 0.629× | 0.58% | PASS |
| file_reads | `covering_index_scan` | 12.09ms | 6.25ms | 0.516× | 0.88% | PASS |
| file_reads | `groupby_scan` | 28.68ms | 27.95ms | 0.974× | 0.67% | PASS |
| file_reads | `index_join` | 10.19ms | 9.15ms | 0.898× | 1.09% | PASS |
| file_reads | `index_join_scan` | 4.89ms | 5.07ms | 1.037× | 1.11% | PASS |
| file_reads | `types_table_scan` | 880.09ms | 980.42ms | 1.114× | 0.68% | PASS |
| file_reads | `table_scan` | 1.07s | 1.06s | 0.994× | 1.86% | PASS |
| file_reads | `oltp_read_only` | 193.52ms | 133.72ms | 0.691× | 0.89% | PASS |
| file_writes | `oltp_bulk_insert` | 239.89ms | 354.67ms | 1.478× | 3.19% | PASS |
| file_writes | `oltp_insert` | 60.80ms | 61.18ms | 1.006× | 4.06% | PASS |
| file_writes | `oltp_update_index` | 201.72ms | 208.30ms | 1.033× | 3.53% | PASS |
| file_writes | `oltp_update_non_index` | 151.79ms | 138.55ms | 0.913× | 2.14% | PASS |
| file_writes | `oltp_delete_insert` | 161.78ms | 167.73ms | 1.037× | 0.95% | PASS |
| file_writes | `oltp_write_only` | 127.80ms | 119.07ms | 0.932× | 3.09% | PASS |
| file_writes | `types_delete_insert` | 103.31ms | 89.15ms | 0.863× | 11.46% | PASS |
| file_writes | `oltp_read_write` | 170.91ms | 177.40ms | 1.038× | 5.02% | PASS |
| ac_reads | `oltp_point_select` | 44.25ms | 50.00ms | 1.130× | 0.55% | PASS |
| ac_reads | `oltp_range_select` | 14.96ms | 13.33ms | 0.891× | 1.27% | PASS |
| ac_reads | `oltp_sum_range` | 13.06ms | 13.19ms | 1.010× | 1.28% | PASS |
| ac_reads | `oltp_order_range` | 3.10ms | 2.87ms | 0.926× | 1.05% | PASS |
| ac_reads | `oltp_distinct_range` | 3.82ms | 3.62ms | 0.948× | 0.74% | PASS |
| ac_reads | `oltp_index_scan` | 6.50ms | 7.38ms | 1.136× | 0.85% | PASS |
| ac_reads | `select_random_points` | 17.83ms | 18.85ms | 1.057× | 1.16% | PASS |
| ac_reads | `select_random_ranges` | 5.77ms | 6.56ms | 1.137× | 0.76% | PASS |
| ac_reads | `covering_index_scan` | 7.34ms | 6.24ms | 0.850× | 0.83% | PASS |
| ac_reads | `groupby_scan` | 27.81ms | 27.79ms | 0.999× | 0.72% | PASS |
| ac_reads | `index_join` | 7.96ms | 9.19ms | 1.154× | 1.01% | PASS |
| ac_reads | `index_join_scan` | 4.66ms | 5.21ms | 1.118× | 1.20% | PASS |
| ac_reads | `types_table_scan` | 1.05s | 1.04s | 0.986× | 2.01% | PASS |
| ac_reads | `table_scan` | 1.38s | 1.12s | 0.812× | 1.75% | PASS |
| ac_reads | `oltp_read_only` | 136.49ms | 138.47ms | 1.014× | 1.49% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 17.68ms | 56.05ms | 3.170× | 12.45% | PASS |
| ac_writes | `oltp_insert_ac` | 22.29ms | 77.34ms | 3.470× | 24.42% | PASS |
| ac_writes | `oltp_update_index_ac` | 22.33ms | 91.99ms | 4.119× | 13.32% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 17.63ms | 68.11ms | 3.863× | 14.26% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 21.01ms | 84.16ms | 4.006× | 13.30% | PASS |
| ac_writes | `oltp_write_only_ac` | 21.77ms | 82.46ms | 3.789× | 21.46% | PASS |
| ac_writes | `types_delete_insert_ac` | 19.51ms | 78.04ms | 3.999× | 29.92% | PASS |
| ac_writes | `oltp_read_write_ac` | 27.41ms | 92.77ms | 3.384× | 21.30% | PASS |

</details>

<details>
<summary>blobpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 19.84ms | 23.44ms | 1.181× | 0.75% | PASS |
| mem_reads | `oltp_range_select` | 10.04ms | 9.78ms | 0.974× | 1.06% | PASS |
| mem_reads | `oltp_sum_range` | 10.06ms | 9.48ms | 0.942× | 1.27% | PASS |
| mem_reads | `oltp_order_range` | 2.22ms | 2.28ms | 1.025× | 1.70% | PASS |
| mem_reads | `oltp_distinct_range` | 2.92ms | 2.98ms | 1.021× | 1.08% | PASS |
| mem_reads | `oltp_index_scan` | 3.35ms | 4.58ms | 1.366× | 0.82% | PASS |
| mem_reads | `select_random_points` | 14.39ms | 16.87ms | 1.172× | 0.67% | PASS |
| mem_reads | `select_random_ranges` | 2.94ms | 3.79ms | 1.287× | 1.03% | PASS |
| mem_reads | `covering_index_scan` | 2.80ms | 3.27ms | 1.164× | 1.10% | PASS |
| mem_reads | `groupby_scan` | 23.38ms | 24.82ms | 1.061× | 0.56% | PASS |
| mem_reads | `index_join` | 5.36ms | 7.08ms | 1.321× | 1.61% | PASS |
| mem_reads | `index_join_scan` | 3.38ms | 4.79ms | 1.417× | 1.51% | PASS |
| mem_reads | `types_table_scan` | 806.57ms | 891.81ms | 1.106× | 1.22% | PASS |
| mem_reads | `table_scan` | 944.26ms | 976.48ms | 1.034× | 4.36% | PASS |
| mem_reads | `oltp_read_only` | 81.38ms | 89.69ms | 1.102× | 1.58% | PASS |
| mem_writes | `oltp_bulk_insert` | 135.97ms | 202.62ms | 1.490× | 0.60% | PASS |
| mem_writes | `oltp_insert` | 12.85ms | 25.40ms | 1.976× | 0.47% | PASS |
| mem_writes | `oltp_update_index` | 48.35ms | 95.07ms | 1.966× | 0.96% | PASS |
| mem_writes | `oltp_update_non_index` | 32.78ms | 59.33ms | 1.810× | 0.74% | PASS |
| mem_writes | `oltp_delete_insert` | 33.67ms | 71.98ms | 2.138× | 0.64% | PASS |
| mem_writes | `oltp_write_only` | 19.03ms | 42.35ms | 2.226× | 1.01% | PASS |
| mem_writes | `types_delete_insert` | 20.88ms | 36.71ms | 1.758× | 0.81% | PASS |
| mem_writes | `oltp_read_write` | 55.01ms | 91.82ms | 1.669× | 1.06% | PASS |
| file_reads | `oltp_point_select` | 41.76ms | 31.37ms | 0.751× | 0.91% | PASS |
| file_reads | `oltp_range_select` | 12.26ms | 10.65ms | 0.869× | 0.96% | PASS |
| file_reads | `oltp_sum_range` | 12.33ms | 10.39ms | 0.843× | 1.18% | PASS |
| file_reads | `oltp_order_range` | 2.48ms | 2.37ms | 0.958× | 1.85% | PASS |
| file_reads | `oltp_distinct_range` | 3.15ms | 3.05ms | 0.968× | 1.01% | PASS |
| file_reads | `oltp_index_scan` | 5.51ms | 5.27ms | 0.956× | 1.57% | PASS |
| file_reads | `select_random_points` | 16.84ms | 17.59ms | 1.044× | 0.84% | PASS |
| file_reads | `select_random_ranges` | 5.05ms | 4.31ms | 0.854× | 1.72% | PASS |
| file_reads | `covering_index_scan` | 5.02ms | 3.57ms | 0.711× | 0.80% | PASS |
| file_reads | `groupby_scan` | 23.31ms | 24.72ms | 1.060× | 0.46% | PASS |
| file_reads | `index_join` | 6.62ms | 8.15ms | 1.230× | 1.36% | PASS |
| file_reads | `index_join_scan` | 3.72ms | 5.13ms | 1.378× | 3.01% | PASS |
| file_reads | `types_table_scan` | 804.42ms | 895.87ms | 1.114× | 0.56% | PASS |
| file_reads | `table_scan` | 930.42ms | 973.33ms | 1.046× | 2.44% | PASS |
| file_reads | `oltp_read_only` | 110.18ms | 98.44ms | 0.893× | 1.26% | PASS |
| file_writes | `oltp_bulk_insert` | 146.39ms | 218.94ms | 1.496× | 0.87% | PASS |
| file_writes | `oltp_insert` | 17.92ms | 31.71ms | 1.769× | 1.66% | PASS |
| file_writes | `oltp_update_index` | 62.39ms | 107.65ms | 1.726× | 1.41% | PASS |
| file_writes | `oltp_update_non_index` | 44.91ms | 70.08ms | 1.560× | 1.05% | PASS |
| file_writes | `oltp_delete_insert` | 46.87ms | 83.61ms | 1.784× | 1.05% | PASS |
| file_writes | `oltp_write_only` | 30.87ms | 54.88ms | 1.778× | 1.78% | PASS |
| file_writes | `types_delete_insert` | 29.84ms | 44.38ms | 1.487× | 2.25% | PASS |
| file_writes | `oltp_read_write` | 68.10ms | 103.96ms | 1.527× | 2.17% | PASS |
| ac_reads | `oltp_point_select` | 27.24ms | 31.09ms | 1.141× | 1.26% | PASS |
| ac_reads | `oltp_range_select` | 11.03ms | 10.59ms | 0.960× | 1.33% | PASS |
| ac_reads | `oltp_sum_range` | 11.28ms | 10.45ms | 0.926× | 1.44% | PASS |
| ac_reads | `oltp_order_range` | 2.38ms | 2.39ms | 1.003× | 2.06% | PASS |
| ac_reads | `oltp_distinct_range` | 3.02ms | 3.07ms | 1.014× | 1.90% | PASS |
| ac_reads | `oltp_index_scan` | 4.39ms | 5.41ms | 1.231× | 1.90% | PASS |
| ac_reads | `select_random_points` | 16.05ms | 18.04ms | 1.124× | 1.11% | PASS |
| ac_reads | `select_random_ranges` | 3.84ms | 4.42ms | 1.151× | 1.80% | PASS |
| ac_reads | `covering_index_scan` | 3.68ms | 3.95ms | 1.072× | 1.91% | PASS |
| ac_reads | `groupby_scan` | 23.21ms | 24.68ms | 1.063× | 0.43% | PASS |
| ac_reads | `index_join` | 6.05ms | 8.21ms | 1.357× | 2.33% | PASS |
| ac_reads | `index_join_scan` | 3.66ms | 4.92ms | 1.344× | 2.52% | PASS |
| ac_reads | `types_table_scan` | 811.86ms | 897.38ms | 1.105× | 1.16% | PASS |
| ac_reads | `table_scan` | 907.90ms | 978.01ms | 1.077× | 2.75% | PASS |
| ac_reads | `oltp_read_only` | 94.03ms | 102.47ms | 1.090× | 1.03% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 8.53ms | 27.67ms | 3.246× | 5.47% | PASS |
| ac_writes | `oltp_insert_ac` | 9.59ms | 42.15ms | 4.394× | 3.59% | PASS |
| ac_writes | `oltp_update_index_ac` | 10.60ms | 49.04ms | 4.626× | 2.37% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 8.69ms | 35.98ms | 4.141× | 4.02% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 9.35ms | 43.06ms | 4.606× | 3.77% | PASS |
| ac_writes | `oltp_write_only_ac` | 9.61ms | 43.21ms | 4.497× | 4.41% | PASS |
| ac_writes | `types_delete_insert_ac` | 8.41ms | 37.66ms | 4.478× | 6.09% | PASS |
| ac_writes | `oltp_read_write_ac` | 12.53ms | 47.63ms | 3.800× | 3.75% | PASS |

</details>

<details>
<summary>compositepk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 33.15ms | 40.10ms | 1.210× | 1.48% | PASS |
| mem_reads | `oltp_range_select` | 19.81ms | 21.91ms | 1.106× | 2.10% | PASS |
| mem_reads | `oltp_sum_range` | 17.89ms | 20.87ms | 1.166× | 1.72% | PASS |
| mem_reads | `oltp_order_range` | 3.62ms | 3.90ms | 1.077× | 1.27% | PASS |
| mem_reads | `oltp_distinct_range` | 4.65ms | 5.02ms | 1.079× | 1.10% | PASS |
| mem_reads | `oltp_index_scan` | 4.58ms | 5.96ms | 1.301× | 2.33% | PASS |
| mem_reads | `select_random_points` | 26.47ms | 30.39ms | 1.148× | 2.23% | PASS |
| mem_reads | `select_random_ranges` | 7.61ms | 8.86ms | 1.164× | 1.47% | PASS |
| mem_reads | `covering_index_scan` | 4.15ms | 4.11ms | 0.989× | 1.33% | PASS |
| mem_reads | `groupby_scan` | 37.45ms | 41.52ms | 1.109× | 2.04% | PASS |
| mem_reads | `index_join` | 8.11ms | 10.19ms | 1.257× | 1.37% | PASS |
| mem_reads | `index_join_scan` | 4.08ms | 5.23ms | 1.284× | 1.56% | PASS |
| mem_reads | `types_table_scan` | 1.06s | 1.24s | 1.167× | 1.53% | PASS |
| mem_reads | `table_scan` | 1.37s | 1.38s | 1.008× | 0.82% | PASS |
| mem_reads | `oltp_read_only` | 161.87ms | 176.28ms | 1.089× | 1.06% | PASS |
| mem_writes | `oltp_bulk_insert` | 245.27ms | 362.76ms | 1.479× | 1.06% | PASS |
| mem_writes | `oltp_insert` | 18.88ms | 37.61ms | 1.992× | 0.73% | PASS |
| mem_writes | `oltp_update_index` | 69.15ms | 122.26ms | 1.768× | 0.86% | PASS |
| mem_writes | `oltp_update_non_index` | 51.95ms | 87.47ms | 1.684× | 1.60% | PASS |
| mem_writes | `oltp_delete_insert` | 50.77ms | 101.43ms | 1.998× | 1.22% | PASS |
| mem_writes | `oltp_write_only` | 27.52ms | 61.77ms | 2.244× | 1.35% | PASS |
| mem_writes | `types_delete_insert` | 33.33ms | 57.21ms | 1.717× | 0.99% | PASS |
| mem_writes | `oltp_read_write` | 107.04ms | 162.66ms | 1.520× | 1.55% | PASS |
| file_reads | `oltp_point_select` | 104.47ms | 64.64ms | 0.619× | 0.75% | PASS |
| file_reads | `oltp_range_select` | 27.29ms | 24.37ms | 0.893× | 2.03% | PASS |
| file_reads | `oltp_sum_range` | 25.05ms | 23.68ms | 0.945× | 1.91% | PASS |
| file_reads | `oltp_order_range` | 4.50ms | 4.25ms | 0.945× | 1.92% | PASS |
| file_reads | `oltp_distinct_range` | 5.63ms | 5.41ms | 0.962× | 1.98% | PASS |
| file_reads | `oltp_index_scan` | 11.72ms | 8.74ms | 0.745× | 1.88% | PASS |
| file_reads | `select_random_points` | 35.17ms | 34.30ms | 0.975× | 1.70% | PASS |
| file_reads | `select_random_ranges` | 15.10ms | 11.59ms | 0.768× | 1.29% | PASS |
| file_reads | `covering_index_scan` | 11.13ms | 6.94ms | 0.623× | 1.36% | PASS |
| file_reads | `groupby_scan` | 38.81ms | 43.00ms | 1.108× | 1.57% | PASS |
| file_reads | `index_join` | 12.18ms | 12.50ms | 1.026× | 1.66% | PASS |
| file_reads | `index_join_scan` | 5.08ms | 5.80ms | 1.141× | 1.87% | PASS |
| file_reads | `types_table_scan` | 1.05s | 1.23s | 1.179× | 0.82% | PASS |
| file_reads | `table_scan` | 1.18s | 1.33s | 1.134× | 0.90% | PASS |
| file_reads | `oltp_read_only` | 256.81ms | 210.58ms | 0.820× | 1.14% | PASS |
| file_writes | `oltp_bulk_insert` | 257.51ms | 379.72ms | 1.475× | 0.73% | PASS |
| file_writes | `oltp_insert` | 25.57ms | 47.39ms | 1.853× | 1.35% | PASS |
| file_writes | `oltp_update_index` | 96.07ms | 147.58ms | 1.536× | 1.48% | PASS |
| file_writes | `oltp_update_non_index` | 75.86ms | 106.98ms | 1.410× | 1.19% | PASS |
| file_writes | `oltp_delete_insert` | 76.46ms | 123.09ms | 1.610× | 1.71% | PASS |
| file_writes | `oltp_write_only` | 51.22ms | 80.62ms | 1.574× | 1.34% | PASS |
| file_writes | `types_delete_insert` | 49.39ms | 69.95ms | 1.416× | 1.33% | PASS |
| file_writes | `oltp_read_write` | 127.03ms | 179.08ms | 1.410× | 1.12% | PASS |
| ac_reads | `oltp_point_select` | 55.63ms | 64.01ms | 1.151× | 1.22% | PASS |
| ac_reads | `oltp_range_select` | 21.99ms | 24.43ms | 1.111× | 1.65% | PASS |
| ac_reads | `oltp_sum_range` | 20.45ms | 23.73ms | 1.161× | 1.43% | PASS |
| ac_reads | `oltp_order_range` | 3.95ms | 4.26ms | 1.078× | 1.47% | PASS |
| ac_reads | `oltp_distinct_range` | 5.08ms | 5.42ms | 1.066× | 1.46% | PASS |
| ac_reads | `oltp_index_scan` | 7.06ms | 8.80ms | 1.247× | 2.89% | PASS |
| ac_reads | `select_random_points` | 29.39ms | 34.43ms | 1.171× | 1.87% | PASS |
| ac_reads | `select_random_ranges` | 10.12ms | 11.64ms | 1.151× | 1.37% | PASS |
| ac_reads | `covering_index_scan` | 6.58ms | 6.97ms | 1.058× | 2.41% | PASS |
| ac_reads | `groupby_scan` | 38.41ms | 42.68ms | 1.111× | 1.71% | PASS |
| ac_reads | `index_join` | 9.77ms | 12.54ms | 1.284× | 2.48% | PASS |
| ac_reads | `index_join_scan` | 4.59ms | 5.86ms | 1.277× | 2.03% | PASS |
| ac_reads | `types_table_scan` | 1.05s | 1.23s | 1.176× | 1.38% | PASS |
| ac_reads | `table_scan` | 1.17s | 1.34s | 1.139× | 0.68% | PASS |
| ac_reads | `oltp_read_only` | 186.83ms | 210.04ms | 1.124× | 1.77% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 21.50ms | 63.88ms | 2.971× | 5.09% | PASS |
| ac_writes | `oltp_insert_ac` | 24.33ms | 85.21ms | 3.503× | 5.21% | PASS |
| ac_writes | `oltp_update_index_ac` | 27.66ms | 99.24ms | 3.588× | 4.89% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 22.79ms | 75.56ms | 3.316× | 5.42% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 23.60ms | 87.56ms | 3.711× | 7.33% | PASS |
| ac_writes | `oltp_write_only_ac` | 25.07ms | 86.40ms | 3.446× | 4.90% | PASS |
| ac_writes | `types_delete_insert_ac` | 20.99ms | 81.11ms | 3.865× | 7.43% | PASS |
| ac_writes | `oltp_read_write_ac` | 31.59ms | 95.09ms | 3.010× | 7.26% | PASS |

</details>

## Version-control latency

Wall time: 1m 39s. Samples per benchmark: 101.

| Benchmark | Median | Ceiling | Ceiling used | MAD | Result |
|---|---:|---:|---:|---:|---|
| `status_clean_many_tables` | 53.96ms | 200.00ms | 27.0% | 2.15% | PASS |
| `status_dirty_many_tables` | 56.24ms | 200.00ms | 28.1% | 1.34% | PASS |
| `diff_regular_working_one_table` | 52.06ms | 150.00ms | 34.7% | 1.62% | PASS |
| `diff_regular_working_many_tables` | 59.04ms | 200.00ms | 29.5% | 1.07% | PASS |
| `diff_stat_working_many_tables` | 59.61ms | 200.00ms | 29.8% | 0.83% | PASS |
| `diff_schema_working_many_tables` | 60.14ms | 200.00ms | 30.1% | 0.99% | PASS |
| `branch_list_many_branches` | 16.02ms | 100.00ms | 16.0% | 1.29% | PASS |
| `branch_create_delete` | 18.05ms | 100.00ms | 18.0% | 1.53% | PASS |
| `checkout_branch_clean` | 77.89ms | 200.00ms | 38.9% | 2.35% | PASS |
| `merge_data_no_conflicts` | 28.18ms | 150.00ms | 18.8% | 2.57% | PASS |
| `merge_schema_no_conflicts` | 15.60ms | 100.00ms | 15.6% | 2.22% | PASS |
| `merge_data_conflicts` | 60.69ms | 250.00ms | 24.3% | 0.89% | PASS |
| `merge_data_conflicts_with_resolve` | 60.50ms | 250.00ms | 24.2% | 0.91% | PASS |

Version-control ceiling result: **PASS**.

## Reproducing

The workload definitions live in `test/sysbench_compare*.sh` and `test/vc_perf_ceiling.sh`. The nightly workflow retains the complete raw samples and generated reports as Actions artifacts for 30 days.
