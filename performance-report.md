# DoltLite Performance Report

> Nightly result: **PASS**
>
> Generated: 2026-12-19 16:42 UTC
>
> Commit: [`c741ef549a0c986248e405c3eee0625ff3b55613`](https://github.com/dolthub/doltlite/commit/c741ef549a0c986248e405c3eee0625ff3b55613)
>
> Runner: ubuntu26 20261214.36.1
>
> [GitHub Actions run](https://github.com/mannyrivera2010/doltlite/actions/runs/50502804568)

This report compares optimized DoltLite against stock SQLite on the same GitHub-hosted runner. Baseline and candidate execution order alternates on each repetition. Reported timings are medians; MAD is the median absolute deviation and describes run-to-run noise.

## SQL workload summary

| Key shape | Workloads | Samples/workload | Wall time | SQLite median total | DoltLite median total | Ratio | Median paired-ratio MAD | Result |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| int | 69 | 55 | 1h 13m 40s | 9.23s | 11.95s | 1.295× | 1.59% | **PASS** |
| textpk | 69 | 55 | 1h 29m 10s | 9.16s | 9.87s | 1.078× | 1.60% | **PASS** |
| blobpk | 69 | 55 | 1h 31m 52s | 10.25s | 11.97s | 1.168× | 1.89% | **PASS** |
| compositepk | 69 | 55 | 1h 21m 18s | 9.33s | 10.99s | 1.177× | 0.97% | **PASS** |

The absolute ceiling is 2.5× per ordinary workload and 2.0× for a section average. Durable autocommit writes use 10.0× and 5.0× ceilings respectively.

<details>
<summary>int workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 25.82ms | 29.44ms | 1.140× | 1.87% | PASS |
| mem_reads | `oltp_range_select` | 11.93ms | 12.44ms | 1.042× | 1.51% | PASS |
| mem_reads | `oltp_sum_range` | 10.34ms | 12.18ms | 1.178× | 1.59% | PASS |
| mem_reads | `oltp_order_range` | 2.81ms | 3.10ms | 1.103× | 1.21% | PASS |
| mem_reads | `oltp_distinct_range` | 3.79ms | 4.22ms | 1.113× | 1.00% | PASS |
| mem_reads | `oltp_index_scan` | 4.13ms | 5.41ms | 1.308× | 2.19% | PASS |
| mem_reads | `select_random_points` | 12.41ms | 11.35ms | 0.914× | 2.65% | PASS |
| mem_reads | `select_random_ranges` | 3.24ms | 3.98ms | 1.230× | 2.53% | PASS |
| mem_reads | `covering_index_scan` | 4.19ms | 4.38ms | 1.046× | 2.08% | PASS |
| mem_reads | `groupby_scan` | 31.78ms | 34.86ms | 1.097× | 2.20% | PASS |
| mem_reads | `index_join` | 6.24ms | 8.42ms | 1.350× | 2.95% | PASS |
| mem_reads | `index_join_scan` | 3.73ms | 4.67ms | 1.252× | 2.81% | PASS |
| mem_reads | `types_table_scan` | 1.08s | 1.42s | 1.314× | 0.85% | PASS |
| mem_reads | `table_scan` | 1.24s | 1.49s | 1.205× | 0.77% | PASS |
| mem_reads | `oltp_read_only` | 116.31ms | 126.80ms | 1.090× | 1.61% | PASS |
| mem_writes | `oltp_bulk_insert` | 176.33ms | 250.41ms | 1.420× | 1.06% | PASS |
| mem_writes | `oltp_insert` | 15.14ms | 28.22ms | 1.864× | 0.81% | PASS |
| mem_writes | `oltp_update_index` | 52.89ms | 111.20ms | 2.102× | 2.26% | PASS |
| mem_writes | `oltp_update_non_index` | 36.99ms | 63.24ms | 1.709× | 1.54% | PASS |
| mem_writes | `oltp_delete_insert` | 46.75ms | 83.39ms | 1.784× | 1.63% | PASS |
| mem_writes | `oltp_write_only` | 23.05ms | 48.12ms | 2.088× | 1.78% | PASS |
| mem_writes | `types_delete_insert` | 26.65ms | 43.49ms | 1.632× | 2.14% | PASS |
| mem_writes | `oltp_read_write` | 76.62ms | 114.32ms | 1.492× | 1.55% | PASS |
| file_reads | `oltp_point_select` | 93.94ms | 52.92ms | 0.563× | 0.96% | PASS |
| file_reads | `oltp_range_select` | 19.18ms | 14.99ms | 0.781× | 1.46% | PASS |
| file_reads | `oltp_sum_range` | 17.77ms | 14.77ms | 0.831× | 1.13% | PASS |
| file_reads | `oltp_order_range` | 3.66ms | 3.42ms | 0.934× | 1.57% | PASS |
| file_reads | `oltp_distinct_range` | 4.65ms | 4.50ms | 0.969× | 1.74% | PASS |
| file_reads | `oltp_index_scan` | 11.42ms | 8.03ms | 0.704× | 1.26% | PASS |
| file_reads | `select_random_points` | 20.17ms | 13.91ms | 0.690× | 3.54% | PASS |
| file_reads | `select_random_ranges` | 10.30ms | 6.41ms | 0.622× | 1.00% | PASS |
| file_reads | `covering_index_scan` | 11.70ms | 6.88ms | 0.588× | 1.19% | PASS |
| file_reads | `groupby_scan` | 32.79ms | 35.70ms | 1.088× | 2.47% | PASS |
| file_reads | `index_join` | 10.38ms | 9.99ms | 0.963× | 1.66% | PASS |
| file_reads | `index_join_scan` | 4.59ms | 5.02ms | 1.094× | 3.69% | PASS |
| file_reads | `types_table_scan` | 1.07s | 1.41s | 1.315× | 1.08% | PASS |
| file_reads | `table_scan` | 1.23s | 1.48s | 1.205× | 0.92% | PASS |
| file_reads | `oltp_read_only` | 214.43ms | 161.74ms | 0.754× | 0.71% | PASS |
| file_writes | `oltp_bulk_insert` | 189.19ms | 271.57ms | 1.435× | 1.10% | PASS |
| file_writes | `oltp_insert` | 22.89ms | 35.05ms | 1.531× | 2.11% | PASS |
| file_writes | `oltp_update_index` | 84.61ms | 141.79ms | 1.676× | 1.85% | PASS |
| file_writes | `oltp_update_non_index` | 62.53ms | 87.88ms | 1.405× | 1.61% | PASS |
| file_writes | `oltp_delete_insert` | 73.30ms | 108.62ms | 1.482× | 1.57% | PASS |
| file_writes | `oltp_write_only` | 47.23ms | 65.40ms | 1.385× | 1.37% | PASS |
| file_writes | `types_delete_insert` | 43.09ms | 53.27ms | 1.236× | 1.43% | PASS |
| file_writes | `oltp_read_write` | 102.68ms | 131.94ms | 1.285× | 1.36% | PASS |
| ac_reads | `oltp_point_select` | 48.55ms | 52.93ms | 1.090× | 1.26% | PASS |
| ac_reads | `oltp_range_select` | 14.48ms | 15.11ms | 1.043× | 1.42% | PASS |
| ac_reads | `oltp_sum_range` | 13.00ms | 14.77ms | 1.136× | 1.57% | PASS |
| ac_reads | `oltp_order_range` | 3.16ms | 3.39ms | 1.072× | 1.26% | PASS |
| ac_reads | `oltp_distinct_range` | 4.12ms | 4.50ms | 1.093× | 1.29% | PASS |
| ac_reads | `oltp_index_scan` | 6.79ms | 8.05ms | 1.186× | 1.59% | PASS |
| ac_reads | `select_random_points` | 15.31ms | 13.88ms | 0.907× | 1.97% | PASS |
| ac_reads | `select_random_ranges` | 5.60ms | 6.37ms | 1.138× | 1.07% | PASS |
| ac_reads | `covering_index_scan` | 6.93ms | 6.92ms | 0.998× | 1.68% | PASS |
| ac_reads | `groupby_scan` | 32.37ms | 36.46ms | 1.126× | 2.20% | PASS |
| ac_reads | `index_join` | 8.01ms | 10.19ms | 1.272× | 2.53% | PASS |
| ac_reads | `index_join_scan` | 4.17ms | 5.10ms | 1.224× | 3.84% | PASS |
| ac_reads | `types_table_scan` | 1.09s | 1.42s | 1.302× | 0.76% | PASS |
| ac_reads | `table_scan` | 1.24s | 1.49s | 1.197× | 0.78% | PASS |
| ac_reads | `oltp_read_only` | 147.57ms | 161.94ms | 1.097× | 1.05% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 20.62ms | 64.80ms | 3.143× | 7.98% | PASS |
| ac_writes | `oltp_insert_ac` | 23.64ms | 82.56ms | 3.492× | 5.10% | PASS |
| ac_writes | `oltp_update_index_ac` | 26.74ms | 100.04ms | 3.741× | 7.23% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 22.36ms | 75.84ms | 3.392× | 5.87% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 24.62ms | 89.03ms | 3.616× | 7.44% | PASS |
| ac_writes | `oltp_write_only_ac` | 23.55ms | 84.20ms | 3.575× | 5.35% | PASS |
| ac_writes | `types_delete_insert_ac` | 20.33ms | 73.84ms | 3.632× | 7.23% | PASS |
| ac_writes | `oltp_read_write_ac` | 29.34ms | 90.86ms | 3.097× | 3.57% | PASS |

</details>

<details>
<summary>textpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 23.95ms | 27.39ms | 1.144× | 1.63% | PASS |
| mem_reads | `oltp_range_select` | 11.86ms | 10.91ms | 0.920× | 1.63% | PASS |
| mem_reads | `oltp_sum_range` | 10.16ms | 10.63ms | 1.046× | 1.59% | PASS |
| mem_reads | `oltp_order_range` | 2.73ms | 2.57ms | 0.942× | 1.65% | PASS |
| mem_reads | `oltp_distinct_range` | 3.49ms | 3.33ms | 0.955× | 1.02% | PASS |
| mem_reads | `oltp_index_scan` | 3.69ms | 4.80ms | 1.301× | 1.95% | PASS |
| mem_reads | `select_random_points` | 14.69ms | 16.17ms | 1.101× | 2.29% | PASS |
| mem_reads | `select_random_ranges` | 3.47ms | 4.23ms | 1.219× | 0.99% | PASS |
| mem_reads | `covering_index_scan` | 3.76ms | 3.62ms | 0.963× | 1.84% | PASS |
| mem_reads | `groupby_scan` | 27.46ms | 27.33ms | 0.995× | 1.11% | PASS |
| mem_reads | `index_join` | 5.61ms | 7.21ms | 1.286× | 2.13% | PASS |
| mem_reads | `index_join_scan` | 4.09ms | 4.64ms | 1.135× | 2.65% | PASS |
| mem_reads | `types_table_scan` | 912.04ms | 990.34ms | 1.086× | 1.54% | PASS |
| mem_reads | `table_scan` | 1.21s | 1.09s | 0.898× | 8.30% | PASS |
| mem_reads | `oltp_read_only` | 105.20ms | 104.13ms | 0.990× | 4.19% | PASS |
| mem_writes | `oltp_bulk_insert` | 177.95ms | 271.03ms | 1.523× | 0.74% | PASS |
| mem_writes | `oltp_insert` | 17.80ms | 32.17ms | 1.808× | 1.45% | PASS |
| mem_writes | `oltp_update_index` | 61.72ms | 114.23ms | 1.851× | 2.61% | PASS |
| mem_writes | `oltp_update_non_index` | 42.94ms | 74.84ms | 1.743× | 1.50% | PASS |
| mem_writes | `oltp_delete_insert` | 47.16ms | 91.97ms | 1.950× | 1.39% | PASS |
| mem_writes | `oltp_write_only` | 27.67ms | 56.72ms | 2.050× | 1.54% | PASS |
| mem_writes | `types_delete_insert` | 28.86ms | 48.51ms | 1.681× | 1.29% | PASS |
| mem_writes | `oltp_read_write` | 81.77ms | 118.33ms | 1.447× | 1.87% | PASS |
| file_reads | `oltp_point_select` | 95.11ms | 52.42ms | 0.551× | 0.92% | PASS |
| file_reads | `oltp_range_select` | 21.59ms | 13.86ms | 0.642× | 1.83% | PASS |
| file_reads | `oltp_sum_range` | 19.34ms | 13.82ms | 0.715× | 1.16% | PASS |
| file_reads | `oltp_order_range` | 3.70ms | 2.87ms | 0.776× | 1.32% | PASS |
| file_reads | `oltp_distinct_range` | 4.50ms | 3.64ms | 0.809× | 0.78% | PASS |
| file_reads | `oltp_index_scan` | 11.30ms | 7.56ms | 0.669× | 0.87% | PASS |
| file_reads | `select_random_points` | 23.65ms | 19.73ms | 0.834× | 1.47% | PASS |
| file_reads | `select_random_ranges` | 10.43ms | 6.58ms | 0.631× | 0.72% | PASS |
| file_reads | `covering_index_scan` | 12.04ms | 6.26ms | 0.520× | 0.72% | PASS |
| file_reads | `groupby_scan` | 28.62ms | 27.78ms | 0.970× | 0.77% | PASS |
| file_reads | `index_join` | 10.44ms | 9.24ms | 0.885× | 1.60% | PASS |
| file_reads | `index_join_scan` | 4.92ms | 5.11ms | 1.038× | 1.50% | PASS |
| file_reads | `types_table_scan` | 958.05ms | 1.01s | 1.056× | 2.38% | PASS |
| file_reads | `table_scan` | 1.15s | 1.09s | 0.942× | 3.59% | PASS |
| file_reads | `oltp_read_only` | 206.77ms | 137.59ms | 0.665× | 1.50% | PASS |
| file_writes | `oltp_bulk_insert` | 241.82ms | 368.38ms | 1.523× | 4.84% | PASS |
| file_writes | `oltp_insert` | 76.49ms | 65.42ms | 0.855× | 4.78% | PASS |
| file_writes | `oltp_update_index` | 228.16ms | 225.46ms | 0.988× | 3.39% | PASS |
| file_writes | `oltp_update_non_index` | 162.36ms | 151.96ms | 0.936× | 4.80% | PASS |
| file_writes | `oltp_delete_insert` | 183.85ms | 173.15ms | 0.942× | 3.59% | PASS |
| file_writes | `oltp_write_only` | 136.10ms | 121.74ms | 0.895× | 3.62% | PASS |
| file_writes | `types_delete_insert` | 108.48ms | 107.58ms | 0.992× | 9.84% | PASS |
| file_writes | `oltp_read_write` | 182.97ms | 180.60ms | 0.987× | 4.82% | PASS |
| ac_reads | `oltp_point_select` | 44.87ms | 50.64ms | 1.129× | 1.06% | PASS |
| ac_reads | `oltp_range_select` | 15.47ms | 13.44ms | 0.868× | 2.07% | PASS |
| ac_reads | `oltp_sum_range` | 13.93ms | 13.49ms | 0.969× | 1.92% | PASS |
| ac_reads | `oltp_order_range` | 3.21ms | 2.86ms | 0.891× | 1.07% | PASS |
| ac_reads | `oltp_distinct_range` | 3.95ms | 3.62ms | 0.918× | 0.74% | PASS |
| ac_reads | `oltp_index_scan` | 6.43ms | 7.39ms | 1.149× | 0.74% | PASS |
| ac_reads | `select_random_points` | 17.83ms | 19.14ms | 1.074× | 1.56% | PASS |
| ac_reads | `select_random_ranges` | 5.82ms | 6.60ms | 1.133× | 1.07% | PASS |
| ac_reads | `covering_index_scan` | 7.50ms | 6.30ms | 0.840× | 1.47% | PASS |
| ac_reads | `groupby_scan` | 27.99ms | 27.82ms | 0.994× | 0.77% | PASS |
| ac_reads | `index_join` | 8.01ms | 9.22ms | 1.151× | 0.84% | PASS |
| ac_reads | `index_join_scan` | 4.55ms | 5.10ms | 1.119× | 1.23% | PASS |
| ac_reads | `types_table_scan` | 902.16ms | 988.88ms | 1.096× | 1.03% | PASS |
| ac_reads | `table_scan` | 1.09s | 1.07s | 0.981× | 1.69% | PASS |
| ac_reads | `oltp_read_only` | 131.16ms | 134.82ms | 1.028× | 1.14% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 18.07ms | 58.32ms | 3.228× | 18.53% | PASS |
| ac_writes | `oltp_insert_ac` | 20.81ms | 71.14ms | 3.418× | 15.35% | PASS |
| ac_writes | `oltp_update_index_ac` | 23.08ms | 88.02ms | 3.813× | 20.10% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 19.63ms | 73.18ms | 3.728× | 29.14% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 21.67ms | 83.84ms | 3.868× | 31.91% | PASS |
| ac_writes | `oltp_write_only_ac` | 19.41ms | 75.24ms | 3.877× | 10.94% | PASS |
| ac_writes | `types_delete_insert_ac` | 16.72ms | 69.32ms | 4.145× | 13.75% | PASS |
| ac_writes | `oltp_read_write_ac` | 25.12ms | 81.45ms | 3.242× | 13.15% | PASS |

</details>

<details>
<summary>blobpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 30.21ms | 37.17ms | 1.230× | 1.70% | PASS |
| mem_reads | `oltp_range_select` | 13.72ms | 14.27ms | 1.040× | 2.60% | PASS |
| mem_reads | `oltp_sum_range` | 11.95ms | 14.09ms | 1.179× | 2.29% | PASS |
| mem_reads | `oltp_order_range` | 3.00ms | 3.25ms | 1.082× | 1.30% | PASS |
| mem_reads | `oltp_distinct_range` | 4.02ms | 4.33ms | 1.076× | 1.66% | PASS |
| mem_reads | `oltp_index_scan` | 4.47ms | 6.18ms | 1.383× | 1.81% | PASS |
| mem_reads | `select_random_points` | 18.06ms | 20.74ms | 1.148× | 2.40% | PASS |
| mem_reads | `select_random_ranges` | 4.12ms | 5.30ms | 1.285× | 1.93% | PASS |
| mem_reads | `covering_index_scan` | 4.48ms | 4.80ms | 1.073× | 1.88% | PASS |
| mem_reads | `groupby_scan` | 33.81ms | 35.78ms | 1.058× | 1.57% | PASS |
| mem_reads | `index_join` | 7.06ms | 10.03ms | 1.421× | 3.25% | PASS |
| mem_reads | `index_join_scan` | 4.29ms | 5.56ms | 1.296× | 3.66% | PASS |
| mem_reads | `types_table_scan` | 1.21s | 1.32s | 1.093× | 1.32% | PASS |
| mem_reads | `table_scan` | 1.43s | 1.41s | 0.981× | 0.89% | PASS |
| mem_reads | `oltp_read_only` | 125.85ms | 139.86ms | 1.111× | 2.08% | PASS |
| mem_writes | `oltp_bulk_insert` | 235.09ms | 353.84ms | 1.505× | 0.90% | PASS |
| mem_writes | `oltp_insert` | 19.34ms | 40.37ms | 2.087× | 0.97% | PASS |
| mem_writes | `oltp_update_index` | 67.48ms | 133.87ms | 1.984× | 1.87% | PASS |
| mem_writes | `oltp_update_non_index` | 48.48ms | 87.29ms | 1.801× | 1.61% | PASS |
| mem_writes | `oltp_delete_insert` | 48.65ms | 106.62ms | 2.192× | 1.43% | PASS |
| mem_writes | `oltp_write_only` | 28.45ms | 65.52ms | 2.304× | 2.24% | PASS |
| mem_writes | `types_delete_insert` | 32.46ms | 57.40ms | 1.768× | 1.73% | PASS |
| mem_writes | `oltp_read_write` | 84.83ms | 141.89ms | 1.673× | 1.82% | PASS |
| file_reads | `oltp_point_select` | 98.83ms | 61.16ms | 0.619× | 0.67% | PASS |
| file_reads | `oltp_range_select` | 21.74ms | 17.03ms | 0.783× | 2.61% | PASS |
| file_reads | `oltp_sum_range` | 19.49ms | 16.84ms | 0.864× | 2.04% | PASS |
| file_reads | `oltp_order_range` | 4.01ms | 3.59ms | 0.897× | 1.89% | PASS |
| file_reads | `oltp_distinct_range` | 5.08ms | 4.71ms | 0.928× | 2.47% | PASS |
| file_reads | `oltp_index_scan` | 11.91ms | 8.80ms | 0.739× | 1.30% | PASS |
| file_reads | `select_random_points` | 26.27ms | 23.75ms | 0.904× | 2.12% | PASS |
| file_reads | `select_random_ranges` | 11.20ms | 7.70ms | 0.688× | 1.10% | PASS |
| file_reads | `covering_index_scan` | 12.27ms | 7.20ms | 0.587× | 1.64% | PASS |
| file_reads | `groupby_scan` | 35.33ms | 36.17ms | 1.024× | 1.39% | PASS |
| file_reads | `index_join` | 11.38ms | 11.39ms | 1.000× | 2.54% | PASS |
| file_reads | `index_join_scan` | 5.22ms | 5.84ms | 1.120× | 2.54% | PASS |
| file_reads | `types_table_scan` | 1.10s | 1.29s | 1.179× | 1.89% | PASS |
| file_reads | `table_scan` | 1.28s | 1.36s | 1.060× | 1.98% | PASS |
| file_reads | `oltp_read_only` | 229.56ms | 176.00ms | 0.767× | 1.40% | PASS |
| file_writes | `oltp_bulk_insert` | 249.04ms | 381.17ms | 1.531× | 0.81% | PASS |
| file_writes | `oltp_insert` | 32.42ms | 53.72ms | 1.657× | 1.80% | PASS |
| file_writes | `oltp_update_index` | 106.49ms | 171.02ms | 1.606× | 1.77% | PASS |
| file_writes | `oltp_update_non_index` | 80.81ms | 113.44ms | 1.404× | 1.42% | PASS |
| file_writes | `oltp_delete_insert` | 83.05ms | 135.26ms | 1.629× | 1.87% | PASS |
| file_writes | `oltp_write_only` | 56.80ms | 87.66ms | 1.543× | 1.76% | PASS |
| file_writes | `types_delete_insert` | 53.14ms | 73.89ms | 1.391× | 2.37% | PASS |
| file_writes | `oltp_read_write` | 119.91ms | 167.15ms | 1.394× | 1.81% | PASS |
| ac_reads | `oltp_point_select` | 52.73ms | 61.57ms | 1.168× | 2.01% | PASS |
| ac_reads | `oltp_range_select` | 17.43ms | 17.01ms | 0.976× | 3.26% | PASS |
| ac_reads | `oltp_sum_range` | 15.04ms | 16.70ms | 1.110× | 2.66% | PASS |
| ac_reads | `oltp_order_range` | 3.58ms | 3.62ms | 1.013× | 2.00% | PASS |
| ac_reads | `oltp_distinct_range` | 4.67ms | 4.70ms | 1.007× | 2.30% | PASS |
| ac_reads | `oltp_index_scan` | 7.28ms | 8.94ms | 1.227× | 1.56% | PASS |
| ac_reads | `select_random_points` | 21.30ms | 24.00ms | 1.127× | 2.79% | PASS |
| ac_reads | `select_random_ranges` | 6.59ms | 7.71ms | 1.171× | 1.38% | PASS |
| ac_reads | `covering_index_scan` | 7.83ms | 7.30ms | 0.932× | 3.18% | PASS |
| ac_reads | `groupby_scan` | 34.22ms | 37.19ms | 1.087× | 2.44% | PASS |
| ac_reads | `index_join` | 8.97ms | 11.43ms | 1.275× | 1.74% | PASS |
| ac_reads | `index_join_scan` | 4.72ms | 5.88ms | 1.247× | 2.68% | PASS |
| ac_reads | `types_table_scan` | 1.15s | 1.30s | 1.133× | 2.11% | PASS |
| ac_reads | `table_scan` | 1.43s | 1.38s | 0.966× | 1.61% | PASS |
| ac_reads | `oltp_read_only` | 167.32ms | 180.09ms | 1.076× | 1.25% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 21.75ms | 63.95ms | 2.940× | 7.28% | PASS |
| ac_writes | `oltp_insert_ac` | 23.14ms | 84.48ms | 3.651× | 7.05% | PASS |
| ac_writes | `oltp_update_index_ac` | 27.10ms | 99.78ms | 3.682× | 6.11% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 21.67ms | 75.50ms | 3.484× | 6.33% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 22.26ms | 86.72ms | 3.895× | 3.45% | PASS |
| ac_writes | `oltp_write_only_ac` | 23.15ms | 84.30ms | 3.642× | 4.08% | PASS |
| ac_writes | `types_delete_insert_ac` | 20.54ms | 76.91ms | 3.744× | 6.21% | PASS |
| ac_writes | `oltp_read_write_ac` | 29.79ms | 93.84ms | 3.150× | 6.44% | PASS |

</details>

<details>
<summary>compositepk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 27.22ms | 31.72ms | 1.165× | 0.74% | PASS |
| mem_reads | `oltp_range_select` | 15.98ms | 18.28ms | 1.144× | 0.74% | PASS |
| mem_reads | `oltp_sum_range` | 15.37ms | 17.57ms | 1.143× | 0.62% | PASS |
| mem_reads | `oltp_order_range` | 3.19ms | 3.49ms | 1.096× | 0.71% | PASS |
| mem_reads | `oltp_distinct_range` | 4.08ms | 4.43ms | 1.088× | 0.61% | PASS |
| mem_reads | `oltp_index_scan` | 3.97ms | 5.19ms | 1.308× | 1.20% | PASS |
| mem_reads | `select_random_points` | 23.84ms | 28.00ms | 1.174× | 1.00% | PASS |
| mem_reads | `select_random_ranges` | 6.28ms | 7.33ms | 1.168× | 0.80% | PASS |
| mem_reads | `covering_index_scan` | 3.31ms | 3.51ms | 1.063× | 1.61% | PASS |
| mem_reads | `groupby_scan` | 34.41ms | 36.75ms | 1.068× | 0.49% | PASS |
| mem_reads | `index_join` | 7.04ms | 9.19ms | 1.304× | 1.06% | PASS |
| mem_reads | `index_join_scan` | 3.38ms | 4.87ms | 1.439× | 1.74% | PASS |
| mem_reads | `types_table_scan` | 1.00s | 1.15s | 1.147× | 0.24% | PASS |
| mem_reads | `table_scan` | 1.15s | 1.24s | 1.081× | 0.34% | PASS |
| mem_reads | `oltp_read_only` | 125.99ms | 142.52ms | 1.131× | 0.42% | PASS |
| mem_writes | `oltp_bulk_insert` | 190.04ms | 273.05ms | 1.437× | 0.49% | PASS |
| mem_writes | `oltp_insert` | 15.64ms | 29.61ms | 1.893× | 0.51% | PASS |
| mem_writes | `oltp_update_index` | 56.28ms | 103.11ms | 1.832× | 0.69% | PASS |
| mem_writes | `oltp_update_non_index` | 40.16ms | 70.66ms | 1.759× | 1.01% | PASS |
| mem_writes | `oltp_delete_insert` | 40.85ms | 82.35ms | 2.016× | 0.67% | PASS |
| mem_writes | `oltp_write_only` | 22.20ms | 50.58ms | 2.279× | 0.60% | PASS |
| mem_writes | `types_delete_insert` | 26.13ms | 46.00ms | 1.760× | 0.74% | PASS |
| mem_writes | `oltp_read_write` | 81.22ms | 127.67ms | 1.572× | 0.67% | PASS |
| file_reads | `oltp_point_select` | 56.22ms | 41.19ms | 0.733× | 0.48% | PASS |
| file_reads | `oltp_range_select` | 19.50ms | 19.39ms | 0.994× | 0.81% | PASS |
| file_reads | `oltp_sum_range` | 18.36ms | 18.59ms | 1.013× | 1.24% | PASS |
| file_reads | `oltp_order_range` | 3.53ms | 3.61ms | 1.023× | 0.98% | PASS |
| file_reads | `oltp_distinct_range` | 4.44ms | 4.58ms | 1.032× | 1.19% | PASS |
| file_reads | `oltp_index_scan` | 7.03ms | 6.30ms | 0.896× | 1.12% | PASS |
| file_reads | `select_random_points` | 27.17ms | 29.19ms | 1.074× | 0.71% | PASS |
| file_reads | `select_random_ranges` | 9.43ms | 8.36ms | 0.887× | 0.86% | PASS |
| file_reads | `covering_index_scan` | 6.31ms | 4.66ms | 0.739× | 1.71% | PASS |
| file_reads | `groupby_scan` | 34.80ms | 36.84ms | 1.059× | 0.60% | PASS |
| file_reads | `index_join` | 8.85ms | 10.16ms | 1.148× | 1.88% | PASS |
| file_reads | `index_join_scan` | 3.91ms | 5.27ms | 1.347× | 1.31% | PASS |
| file_reads | `types_table_scan` | 1.01s | 1.16s | 1.145× | 0.30% | PASS |
| file_reads | `table_scan` | 1.26s | 1.27s | 1.009× | 2.76% | PASS |
| file_reads | `oltp_read_only` | 172.93ms | 158.28ms | 0.915× | 0.79% | PASS |
| file_writes | `oltp_bulk_insert` | 240.38ms | 342.32ms | 1.424× | 2.68% | PASS |
| file_writes | `oltp_insert` | 30.22ms | 47.59ms | 1.575× | 18.04% | PASS |
| file_writes | `oltp_update_index` | 163.05ms | 180.27ms | 1.106× | 1.37% | PASS |
| file_writes | `oltp_update_non_index` | 130.61ms | 120.12ms | 0.920× | 1.08% | PASS |
| file_writes | `oltp_delete_insert` | 136.92ms | 149.31ms | 1.090× | 5.03% | PASS |
| file_writes | `oltp_write_only` | 91.30ms | 104.06ms | 1.140× | 4.47% | PASS |
| file_writes | `types_delete_insert` | 90.28ms | 84.99ms | 0.941× | 6.70% | PASS |
| file_writes | `oltp_read_write` | 155.23ms | 179.93ms | 1.159× | 3.22% | PASS |
| ac_reads | `oltp_point_select` | 36.76ms | 41.19ms | 1.120× | 0.92% | PASS |
| ac_reads | `oltp_range_select` | 17.80ms | 19.49ms | 1.095× | 0.62% | PASS |
| ac_reads | `oltp_sum_range` | 17.00ms | 18.74ms | 1.102× | 0.66% | PASS |
| ac_reads | `oltp_order_range` | 3.43ms | 3.66ms | 1.067× | 0.97% | PASS |
| ac_reads | `oltp_distinct_range` | 4.34ms | 4.60ms | 1.060× | 0.84% | PASS |
| ac_reads | `oltp_index_scan` | 5.35ms | 6.44ms | 1.203× | 1.29% | PASS |
| ac_reads | `select_random_points` | 25.72ms | 29.53ms | 1.148× | 0.70% | PASS |
| ac_reads | `select_random_ranges` | 7.55ms | 8.40ms | 1.112× | 0.59% | PASS |
| ac_reads | `covering_index_scan` | 4.49ms | 4.75ms | 1.058× | 1.02% | PASS |
| ac_reads | `groupby_scan` | 35.12ms | 36.92ms | 1.051× | 0.39% | PASS |
| ac_reads | `index_join` | 8.02ms | 10.37ms | 1.293× | 1.04% | PASS |
| ac_reads | `index_join_scan` | 3.77ms | 5.26ms | 1.396× | 1.37% | PASS |
| ac_reads | `types_table_scan` | 1.02s | 1.16s | 1.142× | 0.85% | PASS |
| ac_reads | `table_scan` | 1.18s | 1.26s | 1.067× | 0.86% | PASS |
| ac_reads | `oltp_read_only` | 140.05ms | 156.12ms | 1.115× | 0.93% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 28.91ms | 76.57ms | 2.648× | 4.09% | PASS |
| ac_writes | `oltp_insert_ac` | 30.89ms | 94.85ms | 3.071× | 4.05% | PASS |
| ac_writes | `oltp_update_index_ac` | 32.25ms | 103.50ms | 3.209× | 4.68% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 28.40ms | 83.54ms | 2.942× | 5.78% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 29.70ms | 95.47ms | 3.215× | 4.55% | PASS |
| ac_writes | `oltp_write_only_ac` | 29.99ms | 94.59ms | 3.154× | 4.46% | PASS |
| ac_writes | `types_delete_insert_ac` | 28.09ms | 90.81ms | 3.232× | 4.31% | PASS |
| ac_writes | `oltp_read_write_ac` | 35.75ms | 104.93ms | 2.935× | 4.13% | PASS |

</details>

## Version-control latency

Wall time: 1m 20s. Samples per benchmark: 101.

| Benchmark | Median | Ceiling | Ceiling used | MAD | Result |
|---|---:|---:|---:|---:|---|
| `status_clean_many_tables` | 46.86ms | 200.00ms | 23.4% | 0.69% | PASS |
| `status_dirty_many_tables` | 49.14ms | 200.00ms | 24.6% | 0.52% | PASS |
| `diff_regular_working_one_table` | 44.59ms | 150.00ms | 29.7% | 1.42% | PASS |
| `diff_regular_working_many_tables` | 53.42ms | 200.00ms | 26.7% | 0.74% | PASS |
| `diff_stat_working_many_tables` | 52.55ms | 200.00ms | 26.3% | 0.61% | PASS |
| `diff_schema_working_many_tables` | 53.07ms | 200.00ms | 26.5% | 0.80% | PASS |
| `branch_list_many_branches` | 12.62ms | 100.00ms | 12.6% | 2.36% | PASS |
| `branch_create_delete` | 13.68ms | 100.00ms | 13.7% | 1.58% | PASS |
| `checkout_branch_clean` | 32.42ms | 200.00ms | 16.2% | 1.09% | PASS |
| `merge_data_no_conflicts` | 16.14ms | 150.00ms | 10.8% | 1.34% | PASS |
| `merge_schema_no_conflicts` | 12.13ms | 100.00ms | 12.1% | 1.82% | PASS |
| `merge_data_conflicts` | 56.85ms | 250.00ms | 22.7% | 0.63% | PASS |
| `merge_data_conflicts_with_resolve` | 57.14ms | 250.00ms | 22.9% | 0.83% | PASS |

Version-control ceiling result: **PASS**.

## Reproducing

The workload definitions live in `test/sysbench_compare*.sh` and `test/vc_perf_ceiling.sh`. The nightly workflow retains the complete raw samples and generated reports as Actions artifacts for 30 days.
