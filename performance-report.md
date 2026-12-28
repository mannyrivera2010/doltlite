# DoltLite Performance Report

> Nightly result: **PASS**
>
> Generated: 2026-12-28 21:47 UTC
>
> Commit: [`c741ef549a0c986248e405c3eee0625ff3b55613`](https://github.com/dolthub/doltlite/commit/c741ef549a0c986248e405c3eee0625ff3b55613)
>
> Runner: ubuntu26 20261214.36.1
>
> [GitHub Actions run](https://github.com/mannyrivera2010/doltlite/actions/runs/52376967643)

This report compares optimized DoltLite against stock SQLite on the same GitHub-hosted runner. Baseline and candidate execution order alternates on each repetition. Reported timings are medians; MAD is the median absolute deviation and describes run-to-run noise.

## SQL workload summary

| Key shape | Workloads | Samples/workload | Wall time | SQLite median total | DoltLite median total | Ratio | Median paired-ratio MAD | Result |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| int | 69 | 55 | 1h 8m 0s | 7.74s | 9.13s | 1.179× | 1.44% | **PASS** |
| textpk | 69 | 55 | 1h 21m 28s | 9.47s | 10.84s | 1.145× | 1.15% | **PASS** |
| blobpk | 69 | 55 | 1h 25m 19s | 9.05s | 10.00s | 1.105× | 2.03% | **PASS** |
| compositepk | 69 | 55 | 1h 27m 42s | 9.79s | 12.10s | 1.236× | 1.71% | **PASS** |

The absolute ceiling is 2.5× per ordinary workload and 2.0× for a section average. Durable autocommit writes use 10.0× and 5.0× ceilings respectively.

<details>
<summary>int workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 20.24ms | 21.34ms | 1.054× | 2.33% | PASS |
| mem_reads | `oltp_range_select` | 8.81ms | 9.39ms | 1.066× | 2.96% | PASS |
| mem_reads | `oltp_sum_range` | 7.86ms | 9.25ms | 1.176× | 2.23% | PASS |
| mem_reads | `oltp_order_range` | 2.27ms | 2.34ms | 1.032× | 1.20% | PASS |
| mem_reads | `oltp_distinct_range` | 2.98ms | 3.09ms | 1.034× | 1.31% | PASS |
| mem_reads | `oltp_index_scan` | 3.27ms | 3.83ms | 1.171× | 1.89% | PASS |
| mem_reads | `select_random_points` | 9.97ms | 9.04ms | 0.907× | 2.65% | PASS |
| mem_reads | `select_random_ranges` | 2.83ms | 3.15ms | 1.116× | 1.89% | PASS |
| mem_reads | `covering_index_scan` | 3.32ms | 3.15ms | 0.950× | 1.70% | PASS |
| mem_reads | `groupby_scan` | 25.59ms | 26.49ms | 1.035× | 1.30% | PASS |
| mem_reads | `index_join` | 4.78ms | 6.18ms | 1.294× | 2.45% | PASS |
| mem_reads | `index_join_scan` | 3.00ms | 3.85ms | 1.284× | 2.79% | PASS |
| mem_reads | `types_table_scan` | 865.72ms | 997.03ms | 1.152× | 1.08% | PASS |
| mem_reads | `table_scan` | 956.41ms | 1.08s | 1.131× | 0.56% | PASS |
| mem_reads | `oltp_read_only` | 81.15ms | 89.63ms | 1.105× | 1.01% | PASS |
| mem_writes | `oltp_bulk_insert` | 141.23ms | 191.25ms | 1.354× | 0.97% | PASS |
| mem_writes | `oltp_insert` | 12.10ms | 21.99ms | 1.817× | 0.56% | PASS |
| mem_writes | `oltp_update_index` | 41.33ms | 83.73ms | 2.026× | 1.41% | PASS |
| mem_writes | `oltp_update_non_index` | 28.56ms | 47.71ms | 1.671× | 1.16% | PASS |
| mem_writes | `oltp_delete_insert` | 35.93ms | 63.11ms | 1.757× | 1.14% | PASS |
| mem_writes | `oltp_write_only` | 17.82ms | 37.09ms | 2.082× | 1.35% | PASS |
| mem_writes | `types_delete_insert` | 20.28ms | 32.66ms | 1.611× | 1.60% | PASS |
| mem_writes | `oltp_read_write` | 52.07ms | 82.74ms | 1.589× | 1.33% | PASS |
| file_reads | `oltp_point_select` | 88.58ms | 44.06ms | 0.497× | 0.75% | PASS |
| file_reads | `oltp_range_select` | 16.14ms | 11.78ms | 0.730× | 1.44% | PASS |
| file_reads | `oltp_sum_range` | 14.82ms | 11.56ms | 0.780× | 1.38% | PASS |
| file_reads | `oltp_order_range` | 3.01ms | 2.59ms | 0.860× | 1.19% | PASS |
| file_reads | `oltp_distinct_range` | 3.78ms | 3.37ms | 0.892× | 1.72% | PASS |
| file_reads | `oltp_index_scan` | 10.42ms | 6.63ms | 0.636× | 1.14% | PASS |
| file_reads | `select_random_points` | 17.41ms | 11.55ms | 0.664× | 1.58% | PASS |
| file_reads | `select_random_ranges` | 9.82ms | 5.54ms | 0.565× | 0.73% | PASS |
| file_reads | `covering_index_scan` | 10.67ms | 5.88ms | 0.551× | 1.52% | PASS |
| file_reads | `groupby_scan` | 26.06ms | 26.79ms | 1.028× | 0.77% | PASS |
| file_reads | `index_join` | 8.64ms | 7.89ms | 0.913× | 1.36% | PASS |
| file_reads | `index_join_scan` | 3.66ms | 4.13ms | 1.129× | 1.69% | PASS |
| file_reads | `types_table_scan` | 855.45ms | 994.56ms | 1.163× | 0.58% | PASS |
| file_reads | `table_scan` | 959.22ms | 1.07s | 1.121× | 1.03% | PASS |
| file_reads | `oltp_read_only` | 179.88ms | 122.59ms | 0.682× | 0.80% | PASS |
| file_writes | `oltp_bulk_insert` | 194.26ms | 249.98ms | 1.287× | 8.11% | PASS |
| file_writes | `oltp_insert` | 27.79ms | 37.77ms | 1.359× | 6.11% | PASS |
| file_writes | `oltp_update_index` | 141.38ms | 154.69ms | 1.094× | 2.31% | PASS |
| file_writes | `oltp_update_non_index` | 116.94ms | 105.94ms | 0.906× | 5.09% | PASS |
| file_writes | `oltp_delete_insert` | 123.16ms | 126.04ms | 1.023× | 14.49% | PASS |
| file_writes | `oltp_write_only` | 88.84ms | 86.59ms | 0.975× | 12.22% | PASS |
| file_writes | `types_delete_insert` | 76.67ms | 70.58ms | 0.921× | 19.22% | PASS |
| file_writes | `oltp_read_write` | 133.57ms | 133.52ms | 1.000× | 11.17% | PASS |
| ac_reads | `oltp_point_select` | 41.47ms | 44.22ms | 1.066× | 0.63% | PASS |
| ac_reads | `oltp_range_select` | 11.49ms | 11.77ms | 1.025× | 0.91% | PASS |
| ac_reads | `oltp_sum_range` | 10.39ms | 11.58ms | 1.114× | 0.83% | PASS |
| ac_reads | `oltp_order_range` | 2.64ms | 2.60ms | 0.985× | 1.37% | PASS |
| ac_reads | `oltp_distinct_range` | 3.36ms | 3.37ms | 1.003× | 0.65% | PASS |
| ac_reads | `oltp_index_scan` | 5.92ms | 6.64ms | 1.123× | 0.75% | PASS |
| ac_reads | `select_random_points` | 13.05ms | 11.59ms | 0.888× | 1.86% | PASS |
| ac_reads | `select_random_ranges` | 5.12ms | 5.52ms | 1.079× | 0.63% | PASS |
| ac_reads | `covering_index_scan` | 5.95ms | 5.88ms | 0.989× | 0.86% | PASS |
| ac_reads | `groupby_scan` | 25.91ms | 26.88ms | 1.038× | 0.74% | PASS |
| ac_reads | `index_join` | 6.46ms | 7.93ms | 1.227× | 1.62% | PASS |
| ac_reads | `index_join_scan` | 3.27ms | 4.14ms | 1.266× | 2.17% | PASS |
| ac_reads | `types_table_scan` | 865.38ms | 998.29ms | 1.154× | 1.14% | PASS |
| ac_reads | `table_scan` | 996.72ms | 1.08s | 1.087× | 1.30% | PASS |
| ac_reads | `oltp_read_only` | 114.95ms | 122.38ms | 1.065× | 1.91% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 17.65ms | 54.86ms | 3.108× | 16.60% | PASS |
| ac_writes | `oltp_insert_ac` | 19.87ms | 74.87ms | 3.768× | 12.94% | PASS |
| ac_writes | `oltp_update_index_ac` | 22.97ms | 96.66ms | 4.208× | 28.72% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 21.71ms | 94.06ms | 4.333× | 28.64% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 20.42ms | 78.45ms | 3.842× | 24.01% | PASS |
| ac_writes | `oltp_write_only_ac` | 22.67ms | 91.73ms | 4.047× | 46.42% | PASS |
| ac_writes | `types_delete_insert_ac` | 20.61ms | 71.07ms | 3.449× | 28.95% | PASS |
| ac_writes | `oltp_read_write_ac` | 25.34ms | 89.74ms | 3.542× | 15.90% | PASS |

</details>

<details>
<summary>textpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 26.08ms | 32.88ms | 1.261× | 1.22% | PASS |
| mem_reads | `oltp_range_select` | 11.96ms | 12.74ms | 1.065× | 1.24% | PASS |
| mem_reads | `oltp_sum_range` | 11.41ms | 12.67ms | 1.111× | 1.15% | PASS |
| mem_reads | `oltp_order_range` | 2.67ms | 2.92ms | 1.095× | 1.05% | PASS |
| mem_reads | `oltp_distinct_range` | 3.47ms | 3.78ms | 1.090× | 0.78% | PASS |
| mem_reads | `oltp_index_scan` | 3.97ms | 5.52ms | 1.390× | 1.02% | PASS |
| mem_reads | `select_random_points` | 16.34ms | 20.53ms | 1.257× | 0.96% | PASS |
| mem_reads | `select_random_ranges` | 3.36ms | 4.57ms | 1.360× | 0.80% | PASS |
| mem_reads | `covering_index_scan` | 4.29ms | 4.16ms | 0.969× | 1.52% | PASS |
| mem_reads | `groupby_scan` | 30.28ms | 32.75ms | 1.082× | 0.60% | PASS |
| mem_reads | `index_join` | 6.35ms | 8.90ms | 1.402× | 0.96% | PASS |
| mem_reads | `index_join_scan` | 3.92ms | 5.16ms | 1.317× | 1.18% | PASS |
| mem_reads | `types_table_scan` | 1.08s | 1.20s | 1.115× | 0.53% | PASS |
| mem_reads | `table_scan` | 1.33s | 1.30s | 0.978× | 1.15% | PASS |
| mem_reads | `oltp_read_only` | 110.90ms | 126.72ms | 1.143× | 0.65% | PASS |
| mem_writes | `oltp_bulk_insert` | 201.01ms | 299.91ms | 1.492× | 0.83% | PASS |
| mem_writes | `oltp_insert` | 19.64ms | 34.86ms | 1.775× | 0.85% | PASS |
| mem_writes | `oltp_update_index` | 65.20ms | 126.67ms | 1.943× | 0.90% | PASS |
| mem_writes | `oltp_update_non_index` | 43.15ms | 77.76ms | 1.802× | 0.93% | PASS |
| mem_writes | `oltp_delete_insert` | 45.42ms | 93.85ms | 2.066× | 0.71% | PASS |
| mem_writes | `oltp_write_only` | 25.35ms | 55.48ms | 2.188× | 1.01% | PASS |
| mem_writes | `types_delete_insert` | 27.99ms | 49.80ms | 1.779× | 0.97% | PASS |
| mem_writes | `oltp_read_write` | 77.79ms | 126.68ms | 1.628× | 0.84% | PASS |
| file_reads | `oltp_point_select` | 56.08ms | 43.55ms | 0.777× | 1.35% | PASS |
| file_reads | `oltp_range_select` | 15.30ms | 13.99ms | 0.914× | 1.12% | PASS |
| file_reads | `oltp_sum_range` | 14.80ms | 14.00ms | 0.946× | 1.30% | PASS |
| file_reads | `oltp_order_range` | 3.08ms | 3.08ms | 1.001× | 0.85% | PASS |
| file_reads | `oltp_distinct_range` | 3.90ms | 3.96ms | 1.013× | 1.13% | PASS |
| file_reads | `oltp_index_scan` | 7.34ms | 6.77ms | 0.922× | 1.40% | PASS |
| file_reads | `select_random_points` | 20.32ms | 22.36ms | 1.101× | 1.13% | PASS |
| file_reads | `select_random_ranges` | 6.37ms | 5.56ms | 0.872× | 1.39% | PASS |
| file_reads | `covering_index_scan` | 7.70ms | 5.22ms | 0.677× | 1.41% | PASS |
| file_reads | `groupby_scan` | 30.83ms | 32.98ms | 1.070× | 0.42% | PASS |
| file_reads | `index_join` | 8.69ms | 9.75ms | 1.122× | 1.52% | PASS |
| file_reads | `index_join_scan` | 4.46ms | 5.44ms | 1.218× | 2.36% | PASS |
| file_reads | `types_table_scan` | 1.08s | 1.21s | 1.124× | 0.68% | PASS |
| file_reads | `table_scan` | 1.33s | 1.31s | 0.981× | 0.69% | PASS |
| file_reads | `oltp_read_only` | 156.22ms | 143.70ms | 0.920× | 0.80% | PASS |
| file_writes | `oltp_bulk_insert` | 217.38ms | 322.80ms | 1.485× | 0.57% | PASS |
| file_writes | `oltp_insert` | 42.73ms | 44.34ms | 1.038× | 30.47% | PASS |
| file_writes | `oltp_update_index` | 91.97ms | 151.23ms | 1.644× | 1.44% | PASS |
| file_writes | `oltp_update_non_index` | 81.65ms | 96.68ms | 1.184× | 14.84% | PASS |
| file_writes | `oltp_delete_insert` | 69.58ms | 114.64ms | 1.648× | 1.04% | PASS |
| file_writes | `oltp_write_only` | 72.27ms | 72.95ms | 1.009× | 16.12% | PASS |
| file_writes | `types_delete_insert` | 41.99ms | 62.58ms | 1.490× | 1.85% | PASS |
| file_writes | `oltp_read_write` | 124.11ms | 143.49ms | 1.156× | 7.47% | PASS |
| ac_reads | `oltp_point_select` | 35.66ms | 43.62ms | 1.223× | 1.59% | PASS |
| ac_reads | `oltp_range_select` | 13.15ms | 14.04ms | 1.068× | 1.48% | PASS |
| ac_reads | `oltp_sum_range` | 12.71ms | 14.04ms | 1.105× | 1.60% | PASS |
| ac_reads | `oltp_order_range` | 2.90ms | 3.10ms | 1.069× | 0.86% | PASS |
| ac_reads | `oltp_distinct_range` | 3.69ms | 3.96ms | 1.073× | 0.86% | PASS |
| ac_reads | `oltp_index_scan` | 5.41ms | 6.76ms | 1.251× | 1.06% | PASS |
| ac_reads | `select_random_points` | 18.16ms | 22.47ms | 1.237× | 1.21% | PASS |
| ac_reads | `select_random_ranges` | 4.50ms | 5.59ms | 1.242× | 1.39% | PASS |
| ac_reads | `covering_index_scan` | 5.81ms | 5.24ms | 0.902× | 1.25% | PASS |
| ac_reads | `groupby_scan` | 30.59ms | 33.01ms | 1.079× | 0.73% | PASS |
| ac_reads | `index_join` | 7.70ms | 9.69ms | 1.258× | 1.51% | PASS |
| ac_reads | `index_join_scan` | 4.35ms | 5.44ms | 1.253× | 1.60% | PASS |
| ac_reads | `types_table_scan` | 1.08s | 1.21s | 1.121× | 0.67% | PASS |
| ac_reads | `table_scan` | 1.33s | 1.30s | 0.984× | 0.40% | PASS |
| ac_reads | `oltp_read_only` | 125.97ms | 143.79ms | 1.141× | 0.88% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 16.71ms | 50.74ms | 3.036× | 4.51% | PASS |
| ac_writes | `oltp_insert_ac` | 19.67ms | 63.46ms | 3.226× | 6.37% | PASS |
| ac_writes | `oltp_update_index_ac` | 22.52ms | 80.66ms | 3.581× | 6.38% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 17.07ms | 60.98ms | 3.572× | 6.10% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 19.11ms | 72.03ms | 3.769× | 4.77% | PASS |
| ac_writes | `oltp_write_only_ac` | 19.96ms | 71.44ms | 3.579× | 7.13% | PASS |
| ac_writes | `types_delete_insert_ac` | 16.99ms | 63.08ms | 3.714× | 7.92% | PASS |
| ac_writes | `oltp_read_write_ac` | 23.44ms | 76.06ms | 3.245× | 5.58% | PASS |

</details>

<details>
<summary>blobpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 24.80ms | 27.66ms | 1.116× | 2.10% | PASS |
| mem_reads | `oltp_range_select` | 12.43ms | 11.14ms | 0.896× | 2.33% | PASS |
| mem_reads | `oltp_sum_range` | 10.21ms | 10.56ms | 1.034× | 3.37% | PASS |
| mem_reads | `oltp_order_range` | 2.55ms | 2.57ms | 1.007× | 2.12% | PASS |
| mem_reads | `oltp_distinct_range` | 3.29ms | 3.34ms | 1.018× | 0.84% | PASS |
| mem_reads | `oltp_index_scan` | 3.67ms | 4.79ms | 1.304× | 2.44% | PASS |
| mem_reads | `select_random_points` | 14.95ms | 15.79ms | 1.056× | 3.06% | PASS |
| mem_reads | `select_random_ranges` | 3.53ms | 4.25ms | 1.204× | 1.95% | PASS |
| mem_reads | `covering_index_scan` | 3.53ms | 3.61ms | 1.022× | 2.13% | PASS |
| mem_reads | `groupby_scan` | 27.48ms | 27.32ms | 0.994× | 1.26% | PASS |
| mem_reads | `index_join` | 5.65ms | 7.83ms | 1.387× | 2.26% | PASS |
| mem_reads | `index_join_scan` | 4.00ms | 4.89ms | 1.221× | 3.06% | PASS |
| mem_reads | `types_table_scan` | 1.01s | 1.03s | 1.021× | 3.24% | PASS |
| mem_reads | `table_scan` | 1.26s | 1.12s | 0.892× | 2.37% | PASS |
| mem_reads | `oltp_read_only` | 99.69ms | 103.82ms | 1.041× | 2.94% | PASS |
| mem_writes | `oltp_bulk_insert` | 179.41ms | 270.81ms | 1.509× | 0.68% | PASS |
| mem_writes | `oltp_insert` | 16.14ms | 32.55ms | 2.017× | 1.56% | PASS |
| mem_writes | `oltp_update_index` | 55.47ms | 107.40ms | 1.936× | 1.41% | PASS |
| mem_writes | `oltp_update_non_index` | 39.87ms | 68.94ms | 1.729× | 1.41% | PASS |
| mem_writes | `oltp_delete_insert` | 40.68ms | 86.05ms | 2.115× | 1.70% | PASS |
| mem_writes | `oltp_write_only` | 24.43ms | 53.94ms | 2.208× | 2.90% | PASS |
| mem_writes | `types_delete_insert` | 26.48ms | 44.76ms | 1.690× | 2.00% | PASS |
| mem_writes | `oltp_read_write` | 65.98ms | 107.15ms | 1.624× | 2.17% | PASS |
| file_reads | `oltp_point_select` | 92.91ms | 50.56ms | 0.544× | 0.72% | PASS |
| file_reads | `oltp_range_select` | 19.17ms | 13.28ms | 0.693× | 1.64% | PASS |
| file_reads | `oltp_sum_range` | 17.27ms | 12.94ms | 0.750× | 1.03% | PASS |
| file_reads | `oltp_order_range` | 3.35ms | 2.84ms | 0.849× | 0.90% | PASS |
| file_reads | `oltp_distinct_range` | 4.14ms | 3.62ms | 0.874× | 1.08% | PASS |
| file_reads | `oltp_index_scan` | 11.09ms | 7.33ms | 0.661× | 1.04% | PASS |
| file_reads | `select_random_points` | 21.82ms | 18.54ms | 0.850× | 1.33% | PASS |
| file_reads | `select_random_ranges` | 10.40ms | 6.55ms | 0.630× | 0.59% | PASS |
| file_reads | `covering_index_scan` | 11.41ms | 6.16ms | 0.539× | 0.55% | PASS |
| file_reads | `groupby_scan` | 28.14ms | 27.60ms | 0.981× | 0.93% | PASS |
| file_reads | `index_join` | 9.79ms | 9.14ms | 0.934× | 1.12% | PASS |
| file_reads | `index_join_scan` | 4.51ms | 5.11ms | 1.134× | 2.49% | PASS |
| file_reads | `types_table_scan` | 871.68ms | 980.50ms | 1.125× | 0.70% | PASS |
| file_reads | `table_scan` | 999.49ms | 1.05s | 1.050× | 0.81% | PASS |
| file_reads | `oltp_read_only` | 191.50ms | 133.49ms | 0.697× | 0.82% | PASS |
| file_writes | `oltp_bulk_insert` | 240.06ms | 348.73ms | 1.453× | 5.33% | PASS |
| file_writes | `oltp_insert` | 50.09ms | 61.80ms | 1.234× | 21.55% | PASS |
| file_writes | `oltp_update_index` | 181.35ms | 208.45ms | 1.149× | 8.59% | PASS |
| file_writes | `oltp_update_non_index` | 140.40ms | 138.72ms | 0.988× | 4.92% | PASS |
| file_writes | `oltp_delete_insert` | 146.74ms | 160.06ms | 1.091× | 4.18% | PASS |
| file_writes | `oltp_write_only` | 110.15ms | 111.02ms | 1.008× | 11.81% | PASS |
| file_writes | `types_delete_insert` | 89.95ms | 89.16ms | 0.991× | 10.73% | PASS |
| file_writes | `oltp_read_write` | 152.46ms | 174.69ms | 1.146× | 8.86% | PASS |
| ac_reads | `oltp_point_select` | 44.82ms | 50.12ms | 1.118× | 0.86% | PASS |
| ac_reads | `oltp_range_select` | 14.20ms | 13.24ms | 0.933× | 1.45% | PASS |
| ac_reads | `oltp_sum_range` | 12.55ms | 12.96ms | 1.033× | 1.15% | PASS |
| ac_reads | `oltp_order_range` | 2.93ms | 2.84ms | 0.969× | 0.98% | PASS |
| ac_reads | `oltp_distinct_range` | 3.67ms | 3.62ms | 0.986× | 1.19% | PASS |
| ac_reads | `oltp_index_scan` | 6.40ms | 7.33ms | 1.145× | 1.04% | PASS |
| ac_reads | `select_random_points` | 16.86ms | 18.24ms | 1.082× | 1.80% | PASS |
| ac_reads | `select_random_ranges` | 5.86ms | 6.57ms | 1.121× | 0.72% | PASS |
| ac_reads | `covering_index_scan` | 6.78ms | 6.21ms | 0.916× | 1.07% | PASS |
| ac_reads | `groupby_scan` | 27.99ms | 27.77ms | 0.992× | 0.62% | PASS |
| ac_reads | `index_join` | 7.71ms | 9.39ms | 1.218× | 2.69% | PASS |
| ac_reads | `index_join_scan` | 4.19ms | 5.18ms | 1.237× | 2.56% | PASS |
| ac_reads | `types_table_scan` | 970.55ms | 1.03s | 1.056× | 2.27% | PASS |
| ac_reads | `table_scan` | 1.24s | 1.11s | 0.896× | 2.03% | PASS |
| ac_reads | `oltp_read_only` | 133.34ms | 137.81ms | 1.034× | 1.35% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 25.60ms | 87.27ms | 3.409× | 34.98% | PASS |
| ac_writes | `oltp_insert_ac` | 27.32ms | 99.59ms | 3.645× | 39.08% | PASS |
| ac_writes | `oltp_update_index_ac` | 31.04ms | 107.35ms | 3.459× | 22.77% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 28.42ms | 88.28ms | 3.106× | 38.87% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 27.52ms | 104.04ms | 3.780× | 39.68% | PASS |
| ac_writes | `oltp_write_only_ac` | 28.68ms | 116.97ms | 4.079× | 28.69% | PASS |
| ac_writes | `types_delete_insert_ac` | 22.55ms | 97.09ms | 4.306× | 35.07% | PASS |
| ac_writes | `oltp_read_write_ac` | 29.55ms | 97.72ms | 3.307× | 12.21% | PASS |

</details>

<details>
<summary>compositepk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 33.67ms | 40.60ms | 1.206× | 1.38% | PASS |
| mem_reads | `oltp_range_select` | 20.31ms | 21.42ms | 1.055× | 1.84% | PASS |
| mem_reads | `oltp_sum_range` | 18.34ms | 21.27ms | 1.160× | 1.93% | PASS |
| mem_reads | `oltp_order_range` | 3.73ms | 3.96ms | 1.061× | 1.15% | PASS |
| mem_reads | `oltp_distinct_range` | 4.72ms | 5.05ms | 1.070× | 1.16% | PASS |
| mem_reads | `oltp_index_scan` | 4.61ms | 6.06ms | 1.316× | 1.54% | PASS |
| mem_reads | `select_random_points` | 26.62ms | 31.07ms | 1.167× | 2.14% | PASS |
| mem_reads | `select_random_ranges` | 7.88ms | 9.08ms | 1.152× | 1.43% | PASS |
| mem_reads | `covering_index_scan` | 4.18ms | 4.27ms | 1.021× | 1.77% | PASS |
| mem_reads | `groupby_scan` | 37.79ms | 40.67ms | 1.076× | 2.01% | PASS |
| mem_reads | `index_join` | 8.19ms | 10.66ms | 1.303× | 1.91% | PASS |
| mem_reads | `index_join_scan` | 4.15ms | 5.58ms | 1.346× | 2.47% | PASS |
| mem_reads | `types_table_scan` | 1.05s | 1.30s | 1.242× | 0.99% | PASS |
| mem_reads | `table_scan` | 1.28s | 1.36s | 1.067× | 3.40% | PASS |
| mem_reads | `oltp_read_only` | 155.19ms | 172.37ms | 1.111× | 1.02% | PASS |
| mem_writes | `oltp_bulk_insert` | 245.45ms | 360.92ms | 1.470× | 0.91% | PASS |
| mem_writes | `oltp_insert` | 18.84ms | 37.59ms | 1.995× | 0.83% | PASS |
| mem_writes | `oltp_update_index` | 67.58ms | 121.22ms | 1.794× | 1.32% | PASS |
| mem_writes | `oltp_update_non_index` | 51.74ms | 88.27ms | 1.706× | 1.36% | PASS |
| mem_writes | `oltp_delete_insert` | 49.93ms | 101.02ms | 2.023× | 1.30% | PASS |
| mem_writes | `oltp_write_only` | 27.12ms | 61.42ms | 2.265× | 0.97% | PASS |
| mem_writes | `types_delete_insert` | 32.92ms | 56.84ms | 1.726× | 1.78% | PASS |
| mem_writes | `oltp_read_write` | 102.22ms | 160.51ms | 1.570× | 1.16% | PASS |
| file_reads | `oltp_point_select` | 103.23ms | 64.46ms | 0.624× | 0.94% | PASS |
| file_reads | `oltp_range_select` | 27.78ms | 24.18ms | 0.870× | 2.21% | PASS |
| file_reads | `oltp_sum_range` | 25.48ms | 23.98ms | 0.941× | 1.27% | PASS |
| file_reads | `oltp_order_range` | 4.68ms | 4.34ms | 0.927× | 1.81% | PASS |
| file_reads | `oltp_distinct_range` | 5.68ms | 5.45ms | 0.959× | 1.20% | PASS |
| file_reads | `oltp_index_scan` | 11.92ms | 8.93ms | 0.750× | 1.71% | PASS |
| file_reads | `select_random_points` | 35.81ms | 34.95ms | 0.976× | 1.95% | PASS |
| file_reads | `select_random_ranges` | 15.32ms | 11.77ms | 0.768× | 1.66% | PASS |
| file_reads | `covering_index_scan` | 11.36ms | 7.09ms | 0.624× | 2.05% | PASS |
| file_reads | `groupby_scan` | 39.14ms | 42.63ms | 1.089× | 1.94% | PASS |
| file_reads | `index_join` | 12.52ms | 12.87ms | 1.028× | 1.77% | PASS |
| file_reads | `index_join_scan` | 5.22ms | 6.08ms | 1.163× | 1.92% | PASS |
| file_reads | `types_table_scan` | 1.08s | 1.30s | 1.212× | 1.86% | PASS |
| file_reads | `table_scan` | 1.20s | 1.36s | 1.127× | 1.56% | PASS |
| file_reads | `oltp_read_only` | 261.03ms | 210.41ms | 0.806× | 0.97% | PASS |
| file_writes | `oltp_bulk_insert` | 258.96ms | 385.33ms | 1.488× | 1.04% | PASS |
| file_writes | `oltp_insert` | 26.19ms | 48.17ms | 1.839× | 2.02% | PASS |
| file_writes | `oltp_update_index` | 99.94ms | 151.45ms | 1.516× | 2.55% | PASS |
| file_writes | `oltp_update_non_index` | 78.28ms | 109.26ms | 1.396× | 1.81% | PASS |
| file_writes | `oltp_delete_insert` | 78.43ms | 124.98ms | 1.594× | 1.44% | PASS |
| file_writes | `oltp_write_only` | 51.79ms | 81.81ms | 1.580× | 1.24% | PASS |
| file_writes | `types_delete_insert` | 50.92ms | 71.67ms | 1.407× | 1.69% | PASS |
| file_writes | `oltp_read_write` | 129.98ms | 181.15ms | 1.394× | 0.98% | PASS |
| ac_reads | `oltp_point_select` | 56.28ms | 64.80ms | 1.151× | 1.30% | PASS |
| ac_reads | `oltp_range_select` | 22.69ms | 24.06ms | 1.060× | 1.78% | PASS |
| ac_reads | `oltp_sum_range` | 20.80ms | 24.02ms | 1.155× | 1.69% | PASS |
| ac_reads | `oltp_order_range` | 4.14ms | 4.32ms | 1.043× | 1.33% | PASS |
| ac_reads | `oltp_distinct_range` | 5.20ms | 5.48ms | 1.054× | 1.30% | PASS |
| ac_reads | `oltp_index_scan` | 7.36ms | 8.96ms | 1.217× | 1.96% | PASS |
| ac_reads | `select_random_points` | 29.96ms | 34.67ms | 1.157× | 1.20% | PASS |
| ac_reads | `select_random_ranges` | 10.36ms | 11.77ms | 1.137× | 1.53% | PASS |
| ac_reads | `covering_index_scan` | 6.72ms | 7.08ms | 1.053× | 1.87% | PASS |
| ac_reads | `groupby_scan` | 38.60ms | 42.66ms | 1.105× | 1.64% | PASS |
| ac_reads | `index_join` | 9.93ms | 12.86ms | 1.295× | 1.84% | PASS |
| ac_reads | `index_join_scan` | 4.65ms | 6.01ms | 1.291× | 1.94% | PASS |
| ac_reads | `types_table_scan` | 1.06s | 1.30s | 1.224× | 1.03% | PASS |
| ac_reads | `table_scan` | 1.25s | 1.36s | 1.088× | 3.61% | PASS |
| ac_reads | `oltp_read_only` | 191.70ms | 210.33ms | 1.097× | 1.52% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 22.80ms | 66.22ms | 2.905× | 6.42% | PASS |
| ac_writes | `oltp_insert_ac` | 24.51ms | 85.11ms | 3.472× | 7.04% | PASS |
| ac_writes | `oltp_update_index_ac` | 27.30ms | 98.52ms | 3.608× | 7.73% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 22.67ms | 78.26ms | 3.452× | 9.33% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 25.15ms | 89.71ms | 3.567× | 6.34% | PASS |
| ac_writes | `oltp_write_only_ac` | 25.58ms | 88.14ms | 3.446× | 6.87% | PASS |
| ac_writes | `types_delete_insert_ac` | 22.49ms | 78.00ms | 3.468× | 10.99% | PASS |
| ac_writes | `oltp_read_write_ac` | 32.35ms | 98.08ms | 3.032× | 6.35% | PASS |

</details>

## Version-control latency

Wall time: 1m 36s. Samples per benchmark: 101.

| Benchmark | Median | Ceiling | Ceiling used | MAD | Result |
|---|---:|---:|---:|---:|---|
| `status_clean_many_tables` | 55.73ms | 200.00ms | 27.9% | 1.15% | PASS |
| `status_dirty_many_tables` | 56.92ms | 200.00ms | 28.5% | 2.39% | PASS |
| `diff_regular_working_one_table` | 52.45ms | 150.00ms | 35.0% | 1.70% | PASS |
| `diff_regular_working_many_tables` | 60.74ms | 200.00ms | 30.4% | 1.15% | PASS |
| `diff_stat_working_many_tables` | 59.48ms | 200.00ms | 29.7% | 1.15% | PASS |
| `diff_schema_working_many_tables` | 58.86ms | 200.00ms | 29.4% | 1.12% | PASS |
| `branch_list_many_branches` | 14.79ms | 100.00ms | 14.8% | 3.02% | PASS |
| `branch_create_delete` | 16.54ms | 100.00ms | 16.5% | 3.79% | PASS |
| `checkout_branch_clean` | 73.12ms | 200.00ms | 36.6% | 3.13% | PASS |
| `merge_data_no_conflicts` | 24.98ms | 150.00ms | 16.7% | 2.67% | PASS |
| `merge_schema_no_conflicts` | 13.90ms | 100.00ms | 13.9% | 1.93% | PASS |
| `merge_data_conflicts` | 61.42ms | 250.00ms | 24.6% | 1.39% | PASS |
| `merge_data_conflicts_with_resolve` | 61.13ms | 250.00ms | 24.5% | 1.23% | PASS |

Version-control ceiling result: **PASS**.

## Reproducing

The workload definitions live in `test/sysbench_compare*.sh` and `test/vc_perf_ceiling.sh`. The nightly workflow retains the complete raw samples and generated reports as Actions artifacts for 30 days.
