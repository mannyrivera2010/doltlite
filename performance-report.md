# DoltLite Performance Report

> Nightly result: **PASS**
>
> Generated: 2026-12-13 02:53 UTC
>
> Commit: [`c741ef549a0c986248e405c3eee0625ff3b55613`](https://github.com/dolthub/doltlite/commit/c741ef549a0c986248e405c3eee0625ff3b55613)
>
> Runner: ubuntu26 20261129.15.1
>
> [GitHub Actions run](https://github.com/mannyrivera2010/doltlite/actions/runs/49051002274)

This report compares optimized DoltLite against stock SQLite on the same GitHub-hosted runner. Baseline and candidate execution order alternates on each repetition. Reported timings are medians; MAD is the median absolute deviation and describes run-to-run noise.

## SQL workload summary

| Key shape | Workloads | Samples/workload | Wall time | SQLite median total | DoltLite median total | Ratio | Median paired-ratio MAD | Result |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| int | 69 | 55 | 1h 14m 5s | 9.25s | 11.74s | 1.270× | 1.69% | **PASS** |
| textpk | 69 | 55 | 58m 48s | 6.81s | 8.01s | 1.176× | 1.85% | **PASS** |
| blobpk | 69 | 55 | 1h 25m 20s | 8.45s | 9.86s | 1.167× | 1.55% | **PASS** |
| compositepk | 69 | 55 | 55m 5s | 6.82s | 8.01s | 1.175× | 1.04% | **PASS** |

The absolute ceiling is 2.5× per ordinary workload and 2.0× for a section average. Durable autocommit writes use 10.0× and 5.0× ceilings respectively.

<details>
<summary>int workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 26.75ms | 29.75ms | 1.112× | 1.94% | PASS |
| mem_reads | `oltp_range_select` | 11.44ms | 12.54ms | 1.096× | 1.79% | PASS |
| mem_reads | `oltp_sum_range` | 10.38ms | 12.23ms | 1.179× | 1.72% | PASS |
| mem_reads | `oltp_order_range` | 2.78ms | 3.10ms | 1.114× | 1.13% | PASS |
| mem_reads | `oltp_distinct_range` | 3.76ms | 4.19ms | 1.114× | 0.73% | PASS |
| mem_reads | `oltp_index_scan` | 4.11ms | 5.36ms | 1.303× | 1.97% | PASS |
| mem_reads | `select_random_points` | 12.12ms | 11.16ms | 0.921× | 1.91% | PASS |
| mem_reads | `select_random_ranges` | 3.29ms | 4.02ms | 1.221× | 1.56% | PASS |
| mem_reads | `covering_index_scan` | 4.17ms | 4.40ms | 1.054× | 2.08% | PASS |
| mem_reads | `groupby_scan` | 31.60ms | 34.98ms | 1.107× | 2.43% | PASS |
| mem_reads | `index_join` | 6.11ms | 8.17ms | 1.337× | 1.94% | PASS |
| mem_reads | `index_join_scan` | 3.59ms | 4.48ms | 1.250× | 2.69% | PASS |
| mem_reads | `types_table_scan` | 1.09s | 1.34s | 1.230× | 1.74% | PASS |
| mem_reads | `table_scan` | 1.26s | 1.49s | 1.179× | 0.87% | PASS |
| mem_reads | `oltp_read_only` | 117.50ms | 129.86ms | 1.105× | 1.07% | PASS |
| mem_writes | `oltp_bulk_insert` | 180.60ms | 255.25ms | 1.413× | 1.01% | PASS |
| mem_writes | `oltp_insert` | 15.44ms | 28.55ms | 1.849× | 0.87% | PASS |
| mem_writes | `oltp_update_index` | 53.38ms | 109.92ms | 2.059× | 1.45% | PASS |
| mem_writes | `oltp_update_non_index` | 36.82ms | 62.84ms | 1.707× | 1.41% | PASS |
| mem_writes | `oltp_delete_insert` | 47.24ms | 83.17ms | 1.761× | 0.93% | PASS |
| mem_writes | `oltp_write_only` | 23.43ms | 48.61ms | 2.075× | 1.27% | PASS |
| mem_writes | `types_delete_insert` | 28.44ms | 45.41ms | 1.597× | 1.19% | PASS |
| mem_writes | `oltp_read_write` | 82.52ms | 121.59ms | 1.473× | 1.14% | PASS |
| file_reads | `oltp_point_select` | 96.65ms | 54.34ms | 0.562× | 0.98% | PASS |
| file_reads | `oltp_range_select` | 19.33ms | 15.22ms | 0.787× | 1.42% | PASS |
| file_reads | `oltp_sum_range` | 17.78ms | 14.73ms | 0.829× | 1.34% | PASS |
| file_reads | `oltp_order_range` | 3.65ms | 3.42ms | 0.936× | 1.49% | PASS |
| file_reads | `oltp_distinct_range` | 4.68ms | 4.52ms | 0.965× | 1.86% | PASS |
| file_reads | `oltp_index_scan` | 11.40ms | 8.03ms | 0.705× | 1.40% | PASS |
| file_reads | `select_random_points` | 19.73ms | 13.76ms | 0.698× | 2.06% | PASS |
| file_reads | `select_random_ranges` | 10.18ms | 6.38ms | 0.627× | 1.18% | PASS |
| file_reads | `covering_index_scan` | 11.27ms | 6.94ms | 0.616× | 1.11% | PASS |
| file_reads | `groupby_scan` | 32.72ms | 35.64ms | 1.089× | 2.70% | PASS |
| file_reads | `index_join` | 10.18ms | 9.94ms | 0.976× | 1.62% | PASS |
| file_reads | `index_join_scan` | 4.62ms | 5.00ms | 1.081× | 2.46% | PASS |
| file_reads | `types_table_scan` | 1.09s | 1.37s | 1.258× | 1.26% | PASS |
| file_reads | `table_scan` | 1.26s | 1.48s | 1.173× | 0.66% | PASS |
| file_reads | `oltp_read_only` | 218.69ms | 164.75ms | 0.753× | 1.03% | PASS |
| file_writes | `oltp_bulk_insert` | 194.23ms | 276.15ms | 1.422× | 1.38% | PASS |
| file_writes | `oltp_insert` | 22.92ms | 35.26ms | 1.538× | 2.03% | PASS |
| file_writes | `oltp_update_index` | 82.56ms | 139.95ms | 1.695× | 1.82% | PASS |
| file_writes | `oltp_update_non_index` | 63.01ms | 88.70ms | 1.408× | 1.44% | PASS |
| file_writes | `oltp_delete_insert` | 71.39ms | 108.92ms | 1.526× | 1.69% | PASS |
| file_writes | `oltp_write_only` | 48.26ms | 67.00ms | 1.388× | 1.86% | PASS |
| file_writes | `types_delete_insert` | 43.55ms | 54.59ms | 1.254× | 1.87% | PASS |
| file_writes | `oltp_read_write` | 103.20ms | 135.09ms | 1.309× | 2.10% | PASS |
| ac_reads | `oltp_point_select` | 49.29ms | 53.45ms | 1.085× | 1.37% | PASS |
| ac_reads | `oltp_range_select` | 14.32ms | 15.26ms | 1.065× | 1.68% | PASS |
| ac_reads | `oltp_sum_range` | 13.20ms | 15.06ms | 1.141× | 1.95% | PASS |
| ac_reads | `oltp_order_range` | 3.38ms | 3.52ms | 1.041× | 1.77% | PASS |
| ac_reads | `oltp_distinct_range` | 4.38ms | 4.64ms | 1.060× | 2.41% | PASS |
| ac_reads | `oltp_index_scan` | 6.82ms | 8.10ms | 1.187× | 1.34% | PASS |
| ac_reads | `select_random_points` | 15.23ms | 13.89ms | 0.912× | 2.53% | PASS |
| ac_reads | `select_random_ranges` | 5.78ms | 6.45ms | 1.115× | 1.32% | PASS |
| ac_reads | `covering_index_scan` | 7.40ms | 7.01ms | 0.947× | 1.71% | PASS |
| ac_reads | `groupby_scan` | 32.93ms | 36.96ms | 1.122× | 2.53% | PASS |
| ac_reads | `index_join` | 7.94ms | 10.04ms | 1.265× | 1.94% | PASS |
| ac_reads | `index_join_scan` | 3.99ms | 4.88ms | 1.223× | 1.27% | PASS |
| ac_reads | `types_table_scan` | 1.05s | 1.36s | 1.286× | 0.69% | PASS |
| ac_reads | `table_scan` | 1.20s | 1.46s | 1.212× | 0.93% | PASS |
| ac_reads | `oltp_read_only` | 146.15ms | 161.90ms | 1.108× | 0.88% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 19.72ms | 63.13ms | 3.201× | 6.67% | PASS |
| ac_writes | `oltp_insert_ac` | 23.35ms | 79.99ms | 3.425× | 7.06% | PASS |
| ac_writes | `oltp_update_index_ac` | 24.64ms | 94.38ms | 3.830× | 4.15% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 20.42ms | 72.05ms | 3.528× | 4.33% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 22.85ms | 84.34ms | 3.690× | 8.84% | PASS |
| ac_writes | `oltp_write_only_ac` | 22.35ms | 82.87ms | 3.708× | 4.07% | PASS |
| ac_writes | `types_delete_insert_ac` | 20.73ms | 72.52ms | 3.499× | 6.88% | PASS |
| ac_writes | `oltp_read_write_ac` | 27.09ms | 89.41ms | 3.301× | 3.97% | PASS |

</details>

<details>
<summary>textpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 20.07ms | 23.59ms | 1.176× | 1.20% | PASS |
| mem_reads | `oltp_range_select` | 10.63ms | 9.98ms | 0.939× | 1.45% | PASS |
| mem_reads | `oltp_sum_range` | 10.09ms | 9.50ms | 0.942× | 2.62% | PASS |
| mem_reads | `oltp_order_range` | 2.12ms | 2.21ms | 1.043× | 4.31% | PASS |
| mem_reads | `oltp_distinct_range` | 2.73ms | 2.89ms | 1.059× | 3.29% | PASS |
| mem_reads | `oltp_index_scan` | 3.28ms | 4.22ms | 1.286× | 2.42% | PASS |
| mem_reads | `select_random_points` | 14.27ms | 16.27ms | 1.140× | 2.26% | PASS |
| mem_reads | `select_random_ranges` | 2.76ms | 3.48ms | 1.259× | 4.56% | PASS |
| mem_reads | `covering_index_scan` | 3.03ms | 2.96ms | 0.978× | 2.55% | PASS |
| mem_reads | `groupby_scan` | 23.47ms | 24.58ms | 1.047× | 0.63% | PASS |
| mem_reads | `index_join` | 5.61ms | 7.05ms | 1.258× | 1.27% | PASS |
| mem_reads | `index_join_scan` | 4.04ms | 4.79ms | 1.184× | 2.35% | PASS |
| mem_reads | `types_table_scan` | 817.17ms | 893.07ms | 1.093× | 1.16% | PASS |
| mem_reads | `table_scan` | 950.04ms | 974.07ms | 1.025× | 1.65% | PASS |
| mem_reads | `oltp_read_only` | 85.00ms | 92.72ms | 1.091× | 1.48% | PASS |
| mem_writes | `oltp_bulk_insert` | 137.13ms | 211.82ms | 1.545× | 0.49% | PASS |
| mem_writes | `oltp_insert` | 14.61ms | 25.50ms | 1.746× | 1.12% | PASS |
| mem_writes | `oltp_update_index` | 51.34ms | 95.14ms | 1.853× | 1.48% | PASS |
| mem_writes | `oltp_update_non_index` | 33.53ms | 60.09ms | 1.792× | 1.06% | PASS |
| mem_writes | `oltp_delete_insert` | 36.17ms | 73.48ms | 2.032× | 0.67% | PASS |
| mem_writes | `oltp_write_only` | 20.78ms | 44.51ms | 2.142× | 0.89% | PASS |
| mem_writes | `types_delete_insert` | 22.07ms | 38.26ms | 1.733× | 1.53% | PASS |
| mem_writes | `oltp_read_write` | 59.14ms | 95.83ms | 1.620× | 2.39% | PASS |
| file_reads | `oltp_point_select` | 42.11ms | 31.57ms | 0.750× | 1.07% | PASS |
| file_reads | `oltp_range_select` | 12.81ms | 10.79ms | 0.842× | 2.00% | PASS |
| file_reads | `oltp_sum_range` | 12.76ms | 10.65ms | 0.835× | 1.76% | PASS |
| file_reads | `oltp_order_range` | 2.58ms | 2.42ms | 0.938× | 2.76% | PASS |
| file_reads | `oltp_distinct_range` | 3.23ms | 3.09ms | 0.957× | 1.30% | PASS |
| file_reads | `oltp_index_scan` | 5.67ms | 5.33ms | 0.941× | 1.35% | PASS |
| file_reads | `select_random_points` | 17.37ms | 18.32ms | 1.055× | 1.33% | PASS |
| file_reads | `select_random_ranges` | 5.17ms | 4.41ms | 0.854× | 2.03% | PASS |
| file_reads | `covering_index_scan` | 5.35ms | 4.01ms | 0.750× | 2.33% | PASS |
| file_reads | `groupby_scan` | 23.84ms | 24.98ms | 1.048× | 0.92% | PASS |
| file_reads | `index_join` | 7.00ms | 8.34ms | 1.193× | 2.81% | PASS |
| file_reads | `index_join_scan` | 4.43ms | 5.16ms | 1.164× | 3.17% | PASS |
| file_reads | `types_table_scan` | 812.79ms | 904.74ms | 1.113× | 1.43% | PASS |
| file_reads | `table_scan` | 915.89ms | 976.34ms | 1.066× | 2.89% | PASS |
| file_reads | `oltp_read_only` | 118.20ms | 103.78ms | 0.878× | 1.52% | PASS |
| file_writes | `oltp_bulk_insert` | 146.73ms | 225.38ms | 1.536× | 0.88% | PASS |
| file_writes | `oltp_insert` | 22.22ms | 32.76ms | 1.474× | 1.33% | PASS |
| file_writes | `oltp_update_index` | 71.04ms | 114.57ms | 1.613× | 1.57% | PASS |
| file_writes | `oltp_update_non_index` | 48.92ms | 74.21ms | 1.517× | 2.10% | PASS |
| file_writes | `oltp_delete_insert` | 52.99ms | 87.71ms | 1.655× | 1.43% | PASS |
| file_writes | `oltp_write_only` | 35.34ms | 56.78ms | 1.606× | 1.91% | PASS |
| file_writes | `types_delete_insert` | 32.83ms | 48.34ms | 1.473× | 2.27% | PASS |
| file_writes | `oltp_read_write` | 75.51ms | 109.00ms | 1.443× | 1.24% | PASS |
| ac_reads | `oltp_point_select` | 27.20ms | 31.33ms | 1.152× | 0.99% | PASS |
| ac_reads | `oltp_range_select` | 10.91ms | 10.44ms | 0.957× | 1.91% | PASS |
| ac_reads | `oltp_sum_range` | 11.02ms | 10.40ms | 0.945× | 2.16% | PASS |
| ac_reads | `oltp_order_range` | 2.46ms | 2.38ms | 0.969× | 1.45% | PASS |
| ac_reads | `oltp_distinct_range` | 3.07ms | 3.04ms | 0.993× | 1.26% | PASS |
| ac_reads | `oltp_index_scan` | 4.00ms | 4.84ms | 1.212× | 1.85% | PASS |
| ac_reads | `select_random_points` | 14.35ms | 16.63ms | 1.159× | 2.25% | PASS |
| ac_reads | `select_random_ranges` | 3.50ms | 4.13ms | 1.181× | 3.43% | PASS |
| ac_reads | `covering_index_scan` | 3.82ms | 3.56ms | 0.930× | 1.36% | PASS |
| ac_reads | `groupby_scan` | 23.40ms | 24.69ms | 1.055× | 0.71% | PASS |
| ac_reads | `index_join` | 6.23ms | 7.53ms | 1.208× | 2.30% | PASS |
| ac_reads | `index_join_scan` | 4.39ms | 4.84ms | 1.104× | 3.33% | PASS |
| ac_reads | `types_table_scan` | 810.39ms | 901.49ms | 1.112× | 1.56% | PASS |
| ac_reads | `table_scan` | 911.40ms | 979.53ms | 1.075× | 2.13% | PASS |
| ac_reads | `oltp_read_only` | 92.79ms | 101.23ms | 1.091× | 1.14% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 8.57ms | 29.32ms | 3.420× | 6.09% | PASS |
| ac_writes | `oltp_insert_ac` | 10.35ms | 39.42ms | 3.807× | 4.00% | PASS |
| ac_writes | `oltp_update_index_ac` | 11.24ms | 50.16ms | 4.462× | 4.83% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 8.71ms | 36.90ms | 4.236× | 3.62% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 9.97ms | 44.33ms | 4.445× | 4.19% | PASS |
| ac_writes | `oltp_write_only_ac` | 10.13ms | 43.74ms | 4.319× | 3.49% | PASS |
| ac_writes | `types_delete_insert_ac` | 8.43ms | 36.17ms | 4.291× | 4.90% | PASS |
| ac_writes | `oltp_read_write_ac` | 13.58ms | 48.94ms | 3.604× | 3.61% | PASS |

</details>

<details>
<summary>blobpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 23.52ms | 27.39ms | 1.165× | 1.44% | PASS |
| mem_reads | `oltp_range_select` | 10.99ms | 10.81ms | 0.984× | 2.79% | PASS |
| mem_reads | `oltp_sum_range` | 9.53ms | 10.48ms | 1.100× | 1.63% | PASS |
| mem_reads | `oltp_order_range` | 2.45ms | 2.52ms | 1.030× | 1.60% | PASS |
| mem_reads | `oltp_distinct_range` | 3.24ms | 3.31ms | 1.022× | 1.31% | PASS |
| mem_reads | `oltp_index_scan` | 3.56ms | 4.57ms | 1.285× | 1.23% | PASS |
| mem_reads | `select_random_points` | 13.70ms | 15.71ms | 1.146× | 1.55% | PASS |
| mem_reads | `select_random_ranges` | 3.27ms | 4.16ms | 1.271× | 2.13% | PASS |
| mem_reads | `covering_index_scan` | 3.49ms | 3.42ms | 0.980× | 2.06% | PASS |
| mem_reads | `groupby_scan` | 26.88ms | 27.27ms | 1.015× | 0.87% | PASS |
| mem_reads | `index_join` | 5.49ms | 7.00ms | 1.276× | 1.22% | PASS |
| mem_reads | `index_join_scan` | 3.63ms | 4.69ms | 1.290× | 1.26% | PASS |
| mem_reads | `types_table_scan` | 864.90ms | 970.79ms | 1.122× | 0.66% | PASS |
| mem_reads | `table_scan` | 994.93ms | 1.05s | 1.059× | 0.55% | PASS |
| mem_reads | `oltp_read_only` | 91.82ms | 100.71ms | 1.097× | 0.86% | PASS |
| mem_writes | `oltp_bulk_insert` | 179.76ms | 263.46ms | 1.466× | 0.74% | PASS |
| mem_writes | `oltp_insert` | 15.41ms | 31.36ms | 2.035× | 0.72% | PASS |
| mem_writes | `oltp_update_index` | 54.16ms | 106.39ms | 1.964× | 0.68% | PASS |
| mem_writes | `oltp_update_non_index` | 39.08ms | 69.32ms | 1.774× | 1.30% | PASS |
| mem_writes | `oltp_delete_insert` | 39.28ms | 83.93ms | 2.137× | 1.00% | PASS |
| mem_writes | `oltp_write_only` | 22.84ms | 52.09ms | 2.281× | 1.39% | PASS |
| mem_writes | `types_delete_insert` | 25.45ms | 43.84ms | 1.723× | 1.24% | PASS |
| mem_writes | `oltp_read_write` | 64.04ms | 107.01ms | 1.671× | 1.83% | PASS |
| file_reads | `oltp_point_select` | 91.21ms | 50.12ms | 0.550× | 0.60% | PASS |
| file_reads | `oltp_range_select` | 18.76ms | 13.35ms | 0.712× | 0.85% | PASS |
| file_reads | `oltp_sum_range` | 17.31ms | 12.99ms | 0.750× | 0.83% | PASS |
| file_reads | `oltp_order_range` | 3.36ms | 2.84ms | 0.846× | 0.92% | PASS |
| file_reads | `oltp_distinct_range` | 4.14ms | 3.62ms | 0.875× | 0.96% | PASS |
| file_reads | `oltp_index_scan` | 10.93ms | 7.28ms | 0.666× | 0.77% | PASS |
| file_reads | `select_random_points` | 21.43ms | 18.30ms | 0.854× | 1.25% | PASS |
| file_reads | `select_random_ranges` | 10.34ms | 6.54ms | 0.632× | 0.70% | PASS |
| file_reads | `covering_index_scan` | 11.38ms | 6.15ms | 0.541× | 0.87% | PASS |
| file_reads | `groupby_scan` | 28.07ms | 27.67ms | 0.986× | 1.01% | PASS |
| file_reads | `index_join` | 9.89ms | 9.19ms | 0.929× | 0.90% | PASS |
| file_reads | `index_join_scan` | 4.59ms | 5.06ms | 1.102× | 1.55% | PASS |
| file_reads | `types_table_scan` | 889.09ms | 987.81ms | 1.111× | 1.48% | PASS |
| file_reads | `table_scan` | 1.06s | 1.07s | 1.009× | 1.67% | PASS |
| file_reads | `oltp_read_only` | 197.30ms | 135.50ms | 0.687× | 1.25% | PASS |
| file_writes | `oltp_bulk_insert` | 241.51ms | 360.21ms | 1.491× | 6.41% | PASS |
| file_writes | `oltp_insert` | 51.58ms | 62.10ms | 1.204× | 6.13% | PASS |
| file_writes | `oltp_update_index` | 190.41ms | 206.61ms | 1.085× | 3.72% | PASS |
| file_writes | `oltp_update_non_index` | 146.96ms | 141.00ms | 0.959× | 3.71% | PASS |
| file_writes | `oltp_delete_insert` | 154.93ms | 165.26ms | 1.067× | 2.89% | PASS |
| file_writes | `oltp_write_only` | 118.47ms | 123.78ms | 1.045× | 6.43% | PASS |
| file_writes | `types_delete_insert` | 96.08ms | 93.25ms | 0.971× | 7.93% | PASS |
| file_writes | `oltp_read_write` | 172.72ms | 187.79ms | 1.087× | 8.33% | PASS |
| ac_reads | `oltp_point_select` | 45.53ms | 51.47ms | 1.131× | 1.76% | PASS |
| ac_reads | `oltp_range_select` | 15.45ms | 13.80ms | 0.894× | 4.39% | PASS |
| ac_reads | `oltp_sum_range` | 13.74ms | 13.51ms | 0.983× | 5.58% | PASS |
| ac_reads | `oltp_order_range` | 3.02ms | 2.88ms | 0.956× | 6.05% | PASS |
| ac_reads | `oltp_distinct_range` | 3.84ms | 3.68ms | 0.957× | 4.77% | PASS |
| ac_reads | `oltp_index_scan` | 7.19ms | 7.75ms | 1.078× | 8.81% | PASS |
| ac_reads | `select_random_points` | 18.87ms | 20.10ms | 1.065× | 6.90% | PASS |
| ac_reads | `select_random_ranges` | 6.09ms | 6.71ms | 1.101× | 3.89% | PASS |
| ac_reads | `covering_index_scan` | 7.53ms | 6.33ms | 0.841× | 5.98% | PASS |
| ac_reads | `groupby_scan` | 27.49ms | 27.75ms | 1.009× | 1.07% | PASS |
| ac_reads | `index_join` | 7.56ms | 9.13ms | 1.207× | 1.66% | PASS |
| ac_reads | `index_join_scan` | 4.16ms | 5.06ms | 1.216× | 1.87% | PASS |
| ac_reads | `types_table_scan` | 869.89ms | 977.04ms | 1.123× | 0.70% | PASS |
| ac_reads | `table_scan` | 1.01s | 1.05s | 1.044× | 0.91% | PASS |
| ac_reads | `oltp_read_only` | 124.24ms | 133.69ms | 1.076× | 0.83% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 22.28ms | 69.27ms | 3.108× | 27.35% | PASS |
| ac_writes | `oltp_insert_ac` | 27.88ms | 98.17ms | 3.521× | 30.97% | PASS |
| ac_writes | `oltp_update_index_ac` | 27.48ms | 105.00ms | 3.820× | 16.30% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 25.02ms | 114.44ms | 4.574× | 35.96% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 25.41ms | 98.83ms | 3.889× | 18.11% | PASS |
| ac_writes | `oltp_write_only_ac` | 37.46ms | 110.52ms | 2.950× | 47.74% | PASS |
| ac_writes | `types_delete_insert_ac` | 23.44ms | 95.68ms | 4.082× | 40.38% | PASS |
| ac_writes | `oltp_read_write_ac` | 42.88ms | 132.72ms | 3.096× | 47.84% | PASS |

</details>

<details>
<summary>compositepk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 21.39ms | 25.49ms | 1.191× | 0.72% | PASS |
| mem_reads | `oltp_range_select` | 13.91ms | 14.27ms | 1.026× | 0.59% | PASS |
| mem_reads | `oltp_sum_range` | 13.51ms | 13.39ms | 0.992× | 1.08% | PASS |
| mem_reads | `oltp_order_range` | 2.63ms | 2.72ms | 1.033× | 1.28% | PASS |
| mem_reads | `oltp_distinct_range` | 3.29ms | 3.40ms | 1.032× | 0.82% | PASS |
| mem_reads | `oltp_index_scan` | 3.23ms | 4.45ms | 1.375× | 1.27% | PASS |
| mem_reads | `select_random_points` | 19.68ms | 22.86ms | 1.162× | 0.94% | PASS |
| mem_reads | `select_random_ranges` | 5.19ms | 6.04ms | 1.164× | 0.96% | PASS |
| mem_reads | `covering_index_scan` | 2.58ms | 3.08ms | 1.196× | 1.58% | PASS |
| mem_reads | `groupby_scan` | 25.66ms | 27.67ms | 1.078× | 0.25% | PASS |
| mem_reads | `index_join` | 5.90ms | 8.39ms | 1.423× | 1.00% | PASS |
| mem_reads | `index_join_scan` | 2.98ms | 4.59ms | 1.543× | 1.40% | PASS |
| mem_reads | `types_table_scan` | 802.88ms | 889.24ms | 1.108× | 0.83% | PASS |
| mem_reads | `table_scan` | 909.16ms | 971.53ms | 1.069× | 1.08% | PASS |
| mem_reads | `oltp_read_only` | 97.99ms | 108.49ms | 1.107× | 0.78% | PASS |
| mem_writes | `oltp_bulk_insert` | 145.30ms | 207.76ms | 1.430× | 0.50% | PASS |
| mem_writes | `oltp_insert` | 12.21ms | 23.06ms | 1.889× | 0.69% | PASS |
| mem_writes | `oltp_update_index` | 46.23ms | 82.97ms | 1.795× | 0.73% | PASS |
| mem_writes | `oltp_update_non_index` | 32.85ms | 57.51ms | 1.750× | 0.86% | PASS |
| mem_writes | `oltp_delete_insert` | 33.68ms | 67.01ms | 1.990× | 0.95% | PASS |
| mem_writes | `oltp_write_only` | 18.60ms | 40.72ms | 2.189× | 0.75% | PASS |
| mem_writes | `types_delete_insert` | 21.09ms | 36.15ms | 1.714× | 0.68% | PASS |
| mem_writes | `oltp_read_write` | 65.64ms | 100.82ms | 1.536× | 0.81% | PASS |
| file_reads | `oltp_point_select` | 43.68ms | 33.06ms | 0.757× | 1.03% | PASS |
| file_reads | `oltp_range_select` | 16.30ms | 15.19ms | 0.931× | 1.05% | PASS |
| file_reads | `oltp_sum_range` | 15.63ms | 14.35ms | 0.918× | 0.83% | PASS |
| file_reads | `oltp_order_range` | 2.90ms | 2.83ms | 0.977× | 1.76% | PASS |
| file_reads | `oltp_distinct_range` | 3.58ms | 3.52ms | 0.985× | 1.63% | PASS |
| file_reads | `oltp_index_scan` | 5.52ms | 5.37ms | 0.973× | 1.22% | PASS |
| file_reads | `select_random_points` | 21.95ms | 23.73ms | 1.081× | 0.73% | PASS |
| file_reads | `select_random_ranges` | 7.47ms | 6.89ms | 0.922× | 0.94% | PASS |
| file_reads | `covering_index_scan` | 4.85ms | 3.81ms | 0.787× | 1.33% | PASS |
| file_reads | `groupby_scan` | 25.85ms | 27.81ms | 1.076× | 0.38% | PASS |
| file_reads | `index_join` | 7.16ms | 8.69ms | 1.215× | 1.32% | PASS |
| file_reads | `index_join_scan` | 3.27ms | 4.67ms | 1.425× | 1.05% | PASS |
| file_reads | `types_table_scan` | 801.48ms | 889.58ms | 1.110× | 0.53% | PASS |
| file_reads | `table_scan` | 927.59ms | 968.47ms | 1.044× | 2.42% | PASS |
| file_reads | `oltp_read_only` | 126.33ms | 118.30ms | 0.936× | 0.91% | PASS |
| file_writes | `oltp_bulk_insert` | 152.97ms | 219.21ms | 1.433× | 0.69% | PASS |
| file_writes | `oltp_insert` | 15.44ms | 28.89ms | 1.871× | 1.40% | PASS |
| file_writes | `oltp_update_index` | 59.54ms | 96.25ms | 1.617× | 1.75% | PASS |
| file_writes | `oltp_update_non_index` | 43.62ms | 66.50ms | 1.524× | 1.71% | PASS |
| file_writes | `oltp_delete_insert` | 45.04ms | 77.18ms | 1.714× | 1.04% | PASS |
| file_writes | `oltp_write_only` | 29.21ms | 50.94ms | 1.744× | 1.28% | PASS |
| file_writes | `types_delete_insert` | 29.01ms | 44.16ms | 1.522× | 1.54% | PASS |
| file_writes | `oltp_read_write` | 76.24ms | 111.20ms | 1.459× | 1.01% | PASS |
| ac_reads | `oltp_point_select` | 28.90ms | 33.28ms | 1.152× | 0.86% | PASS |
| ac_reads | `oltp_range_select` | 14.89ms | 15.11ms | 1.015× | 0.81% | PASS |
| ac_reads | `oltp_sum_range` | 14.31ms | 14.30ms | 0.999× | 1.03% | PASS |
| ac_reads | `oltp_order_range` | 2.77ms | 2.84ms | 1.025× | 1.60% | PASS |
| ac_reads | `oltp_distinct_range` | 3.46ms | 3.52ms | 1.016× | 1.02% | PASS |
| ac_reads | `oltp_index_scan` | 4.13ms | 5.25ms | 1.271× | 1.59% | PASS |
| ac_reads | `select_random_points` | 20.69ms | 24.05ms | 1.162× | 0.51% | PASS |
| ac_reads | `select_random_ranges` | 5.99ms | 6.84ms | 1.141× | 1.40% | PASS |
| ac_reads | `covering_index_scan` | 3.40ms | 3.78ms | 1.110× | 1.32% | PASS |
| ac_reads | `groupby_scan` | 25.68ms | 27.82ms | 1.083× | 0.58% | PASS |
| ac_reads | `index_join` | 6.47ms | 8.62ms | 1.332× | 0.96% | PASS |
| ac_reads | `index_join_scan` | 3.20ms | 4.63ms | 1.448× | 4.14% | PASS |
| ac_reads | `types_table_scan` | 809.75ms | 894.87ms | 1.105× | 0.62% | PASS |
| ac_reads | `table_scan` | 908.80ms | 968.56ms | 1.066× | 2.22% | PASS |
| ac_reads | `oltp_read_only` | 112.72ms | 120.16ms | 1.066× | 1.28% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 9.22ms | 30.31ms | 3.288× | 4.42% | PASS |
| ac_writes | `oltp_insert_ac` | 10.76ms | 44.25ms | 4.113× | 8.37% | PASS |
| ac_writes | `oltp_update_index_ac` | 11.09ms | 50.74ms | 4.575× | 7.01% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 8.99ms | 35.72ms | 3.974× | 4.83% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 9.75ms | 44.77ms | 4.592× | 3.94% | PASS |
| ac_writes | `oltp_write_only_ac` | 10.51ms | 46.21ms | 4.395× | 5.80% | PASS |
| ac_writes | `types_delete_insert_ac` | 8.57ms | 36.84ms | 4.300× | 5.58% | PASS |
| ac_writes | `oltp_read_write_ac` | 13.27ms | 48.57ms | 3.659× | 3.76% | PASS |

</details>

## Version-control latency

Wall time: 2m 11s. Samples per benchmark: 101.

| Benchmark | Median | Ceiling | Ceiling used | MAD | Result |
|---|---:|---:|---:|---:|---|
| `status_clean_many_tables` | 70.16ms | 200.00ms | 35.1% | 1.22% | PASS |
| `status_dirty_many_tables` | 71.32ms | 200.00ms | 35.7% | 1.15% | PASS |
| `diff_regular_working_one_table` | 63.75ms | 150.00ms | 42.5% | 2.08% | PASS |
| `diff_regular_working_many_tables` | 74.28ms | 200.00ms | 37.1% | 1.95% | PASS |
| `diff_stat_working_many_tables` | 74.93ms | 200.00ms | 37.5% | 1.19% | PASS |
| `diff_schema_working_many_tables` | 75.38ms | 200.00ms | 37.7% | 1.51% | PASS |
| `branch_list_many_branches` | 18.33ms | 100.00ms | 18.3% | 1.82% | PASS |
| `branch_create_delete` | 24.66ms | 100.00ms | 24.7% | 4.83% | PASS |
| `checkout_branch_clean` | 103.85ms | 200.00ms | 51.9% | 13.27% | PASS |
| `merge_data_no_conflicts` | 32.03ms | 150.00ms | 21.4% | 5.68% | PASS |
| `merge_schema_no_conflicts` | 16.94ms | 100.00ms | 16.9% | 5.70% | PASS |
| `merge_data_conflicts` | 99.17ms | 250.00ms | 39.7% | 1.51% | PASS |
| `merge_data_conflicts_with_resolve` | 98.75ms | 250.00ms | 39.5% | 1.60% | PASS |

Version-control ceiling result: **PASS**.

## Reproducing

The workload definitions live in `test/sysbench_compare*.sh` and `test/vc_perf_ceiling.sh`. The nightly workflow retains the complete raw samples and generated reports as Actions artifacts for 30 days.
