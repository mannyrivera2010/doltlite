# DoltLite Performance Report

> Nightly result: **PASS**
>
> Generated: 2026-12-22 18:41 UTC
>
> Commit: [`c741ef549a0c986248e405c3eee0625ff3b55613`](https://github.com/dolthub/doltlite/commit/c741ef549a0c986248e405c3eee0625ff3b55613)
>
> Runner: ubuntu26 20261214.36.1
>
> [GitHub Actions run](https://github.com/mannyrivera2010/doltlite/actions/runs/51118250917)

This report compares optimized DoltLite against stock SQLite on the same GitHub-hosted runner. Baseline and candidate execution order alternates on each repetition. Reported timings are medians; MAD is the median absolute deviation and describes run-to-run noise.

## SQL workload summary

| Key shape | Workloads | Samples/workload | Wall time | SQLite median total | DoltLite median total | Ratio | Median paired-ratio MAD | Result |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| int | 69 | 55 | 1h 15m 56s | 9.51s | 12.10s | 1.273× | 2.22% | **PASS** |
| textpk | 69 | 55 | 1h 31m 37s | 10.53s | 11.43s | 1.085× | 1.39% | **PASS** |
| blobpk | 69 | 55 | 1h 8m 36s | 7.39s | 7.98s | 1.079× | 3.06% | **PASS** |
| compositepk | 69 | 55 | 1h 23m 17s | 9.33s | 10.24s | 1.098× | 1.67% | **PASS** |

The absolute ceiling is 2.5× per ordinary workload and 2.0× for a section average. Durable autocommit writes use 10.0× and 5.0× ceilings respectively.

<details>
<summary>int workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 27.01ms | 30.46ms | 1.127× | 2.44% | PASS |
| mem_reads | `oltp_range_select` | 11.76ms | 12.64ms | 1.075× | 1.88% | PASS |
| mem_reads | `oltp_sum_range` | 10.52ms | 12.60ms | 1.198× | 2.09% | PASS |
| mem_reads | `oltp_order_range` | 2.82ms | 3.12ms | 1.109× | 1.31% | PASS |
| mem_reads | `oltp_distinct_range` | 3.80ms | 4.23ms | 1.114× | 1.11% | PASS |
| mem_reads | `oltp_index_scan` | 4.20ms | 5.69ms | 1.353× | 2.00% | PASS |
| mem_reads | `select_random_points` | 12.73ms | 12.01ms | 0.943× | 2.85% | PASS |
| mem_reads | `select_random_ranges` | 3.34ms | 4.08ms | 1.222× | 2.35% | PASS |
| mem_reads | `covering_index_scan` | 4.26ms | 4.62ms | 1.084× | 2.31% | PASS |
| mem_reads | `groupby_scan` | 31.95ms | 36.38ms | 1.139× | 1.74% | PASS |
| mem_reads | `index_join` | 6.18ms | 8.91ms | 1.442× | 2.78% | PASS |
| mem_reads | `index_join_scan` | 3.54ms | 4.87ms | 1.374× | 1.74% | PASS |
| mem_reads | `types_table_scan` | 1.11s | 1.43s | 1.293× | 0.60% | PASS |
| mem_reads | `table_scan` | 1.28s | 1.50s | 1.173× | 0.64% | PASS |
| mem_reads | `oltp_read_only` | 117.33ms | 129.71ms | 1.106× | 1.81% | PASS |
| mem_writes | `oltp_bulk_insert` | 180.70ms | 260.13ms | 1.440× | 1.10% | PASS |
| mem_writes | `oltp_insert` | 15.69ms | 29.23ms | 1.864× | 1.22% | PASS |
| mem_writes | `oltp_update_index` | 56.18ms | 118.26ms | 2.105× | 1.60% | PASS |
| mem_writes | `oltp_update_non_index` | 38.79ms | 66.24ms | 1.707× | 2.42% | PASS |
| mem_writes | `oltp_delete_insert` | 50.18ms | 88.43ms | 1.762× | 1.85% | PASS |
| mem_writes | `oltp_write_only` | 24.38ms | 50.46ms | 2.070× | 2.61% | PASS |
| mem_writes | `types_delete_insert` | 27.54ms | 45.36ms | 1.647× | 1.39% | PASS |
| mem_writes | `oltp_read_write` | 80.72ms | 119.63ms | 1.482× | 2.75% | PASS |
| file_reads | `oltp_point_select` | 96.46ms | 54.48ms | 0.565× | 1.66% | PASS |
| file_reads | `oltp_range_select` | 19.62ms | 15.36ms | 0.783× | 2.64% | PASS |
| file_reads | `oltp_sum_range` | 18.38ms | 15.45ms | 0.840× | 2.28% | PASS |
| file_reads | `oltp_order_range` | 3.82ms | 3.55ms | 0.929× | 2.86% | PASS |
| file_reads | `oltp_distinct_range` | 4.78ms | 4.61ms | 0.964× | 1.50% | PASS |
| file_reads | `oltp_index_scan` | 11.68ms | 8.27ms | 0.708× | 1.41% | PASS |
| file_reads | `select_random_points` | 20.51ms | 14.41ms | 0.703× | 3.67% | PASS |
| file_reads | `select_random_ranges` | 10.46ms | 6.49ms | 0.620× | 1.28% | PASS |
| file_reads | `covering_index_scan` | 11.74ms | 7.02ms | 0.598× | 1.32% | PASS |
| file_reads | `groupby_scan` | 33.15ms | 36.08ms | 1.089× | 2.22% | PASS |
| file_reads | `index_join` | 10.45ms | 10.51ms | 1.006× | 2.35% | PASS |
| file_reads | `index_join_scan` | 4.52ms | 5.31ms | 1.174× | 3.48% | PASS |
| file_reads | `types_table_scan` | 1.12s | 1.43s | 1.277× | 0.39% | PASS |
| file_reads | `table_scan` | 1.28s | 1.49s | 1.169× | 0.70% | PASS |
| file_reads | `oltp_read_only` | 218.72ms | 165.60ms | 0.757× | 1.36% | PASS |
| file_writes | `oltp_bulk_insert` | 193.90ms | 277.94ms | 1.433× | 1.50% | PASS |
| file_writes | `oltp_insert` | 22.75ms | 35.54ms | 1.563× | 1.89% | PASS |
| file_writes | `oltp_update_index` | 84.18ms | 141.89ms | 1.686× | 2.35% | PASS |
| file_writes | `oltp_update_non_index` | 63.09ms | 88.89ms | 1.409× | 2.63% | PASS |
| file_writes | `oltp_delete_insert` | 73.54ms | 110.99ms | 1.509× | 1.75% | PASS |
| file_writes | `oltp_write_only` | 48.28ms | 68.25ms | 1.414× | 2.35% | PASS |
| file_writes | `types_delete_insert` | 43.82ms | 55.61ms | 1.269× | 1.74% | PASS |
| file_writes | `oltp_read_write` | 106.56ms | 136.48ms | 1.281× | 2.48% | PASS |
| ac_reads | `oltp_point_select` | 50.55ms | 54.84ms | 1.085× | 1.79% | PASS |
| ac_reads | `oltp_range_select` | 15.53ms | 15.66ms | 1.008× | 3.85% | PASS |
| ac_reads | `oltp_sum_range` | 13.81ms | 15.54ms | 1.125× | 2.77% | PASS |
| ac_reads | `oltp_order_range` | 3.37ms | 3.54ms | 1.053× | 2.79% | PASS |
| ac_reads | `oltp_distinct_range` | 4.38ms | 4.65ms | 1.061× | 2.99% | PASS |
| ac_reads | `oltp_index_scan` | 7.03ms | 8.29ms | 1.179× | 1.66% | PASS |
| ac_reads | `select_random_points` | 15.82ms | 14.59ms | 0.923× | 4.15% | PASS |
| ac_reads | `select_random_ranges` | 5.95ms | 6.50ms | 1.093× | 2.00% | PASS |
| ac_reads | `covering_index_scan` | 7.31ms | 7.13ms | 0.975× | 2.18% | PASS |
| ac_reads | `groupby_scan` | 32.87ms | 36.86ms | 1.121× | 2.34% | PASS |
| ac_reads | `index_join` | 8.17ms | 10.71ms | 1.311× | 3.09% | PASS |
| ac_reads | `index_join_scan` | 4.14ms | 5.34ms | 1.291× | 3.40% | PASS |
| ac_reads | `types_table_scan` | 1.12s | 1.43s | 1.282× | 0.76% | PASS |
| ac_reads | `table_scan` | 1.28s | 1.50s | 1.172× | 0.64% | PASS |
| ac_reads | `oltp_read_only` | 151.55ms | 165.52ms | 1.092× | 1.24% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 20.79ms | 63.56ms | 3.057× | 5.45% | PASS |
| ac_writes | `oltp_insert_ac` | 23.60ms | 81.69ms | 3.461× | 4.48% | PASS |
| ac_writes | `oltp_update_index_ac` | 26.82ms | 97.40ms | 3.632× | 5.43% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 21.79ms | 73.35ms | 3.367× | 4.48% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 23.30ms | 87.20ms | 3.742× | 5.25% | PASS |
| ac_writes | `oltp_write_only_ac` | 24.84ms | 85.47ms | 3.440× | 5.32% | PASS |
| ac_writes | `types_delete_insert_ac` | 20.61ms | 76.59ms | 3.717× | 7.21% | PASS |
| ac_writes | `oltp_read_write_ac` | 29.13ms | 92.70ms | 3.182× | 4.21% | PASS |

</details>

<details>
<summary>textpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 26.97ms | 31.39ms | 1.164× | 0.92% | PASS |
| mem_reads | `oltp_range_select` | 12.37ms | 12.67ms | 1.025× | 1.33% | PASS |
| mem_reads | `oltp_sum_range` | 11.95ms | 12.17ms | 1.018× | 1.09% | PASS |
| mem_reads | `oltp_order_range` | 2.77ms | 2.94ms | 1.061× | 1.47% | PASS |
| mem_reads | `oltp_distinct_range` | 3.63ms | 3.89ms | 1.071× | 1.19% | PASS |
| mem_reads | `oltp_index_scan` | 4.09ms | 5.43ms | 1.326× | 1.39% | PASS |
| mem_reads | `select_random_points` | 16.96ms | 19.51ms | 1.150× | 1.19% | PASS |
| mem_reads | `select_random_ranges` | 3.40ms | 4.55ms | 1.340× | 0.87% | PASS |
| mem_reads | `covering_index_scan` | 3.78ms | 3.93ms | 1.039× | 1.82% | PASS |
| mem_reads | `groupby_scan` | 32.88ms | 33.03ms | 1.005× | 0.54% | PASS |
| mem_reads | `index_join` | 6.54ms | 8.84ms | 1.352× | 1.47% | PASS |
| mem_reads | `index_join_scan` | 4.35ms | 5.30ms | 1.220× | 1.22% | PASS |
| mem_reads | `types_table_scan` | 1.23s | 1.23s | 1.004× | 1.12% | PASS |
| mem_reads | `table_scan` | 1.45s | 1.34s | 0.922× | 1.11% | PASS |
| mem_reads | `oltp_read_only` | 114.26ms | 124.69ms | 1.091× | 1.34% | PASS |
| mem_writes | `oltp_bulk_insert` | 180.84ms | 283.55ms | 1.568× | 0.51% | PASS |
| mem_writes | `oltp_insert` | 18.66ms | 34.12ms | 1.829× | 1.18% | PASS |
| mem_writes | `oltp_update_index` | 63.61ms | 125.91ms | 1.979× | 1.34% | PASS |
| mem_writes | `oltp_update_non_index` | 44.00ms | 79.90ms | 1.816× | 1.41% | PASS |
| mem_writes | `oltp_delete_insert` | 45.64ms | 97.61ms | 2.139× | 1.32% | PASS |
| mem_writes | `oltp_write_only` | 25.86ms | 58.69ms | 2.269× | 0.76% | PASS |
| mem_writes | `types_delete_insert` | 28.72ms | 51.63ms | 1.798× | 1.02% | PASS |
| mem_writes | `oltp_read_write` | 78.62ms | 126.84ms | 1.613× | 2.11% | PASS |
| file_reads | `oltp_point_select` | 56.64ms | 40.95ms | 0.723× | 1.26% | PASS |
| file_reads | `oltp_range_select` | 15.98ms | 13.83ms | 0.866× | 1.40% | PASS |
| file_reads | `oltp_sum_range` | 15.62ms | 13.30ms | 0.852× | 1.82% | PASS |
| file_reads | `oltp_order_range` | 3.26ms | 3.13ms | 0.958× | 1.51% | PASS |
| file_reads | `oltp_distinct_range` | 4.17ms | 4.11ms | 0.986× | 1.45% | PASS |
| file_reads | `oltp_index_scan` | 7.74ms | 6.69ms | 0.864× | 1.18% | PASS |
| file_reads | `select_random_points` | 21.22ms | 21.05ms | 0.992× | 1.23% | PASS |
| file_reads | `select_random_ranges` | 6.75ms | 5.68ms | 0.841× | 1.26% | PASS |
| file_reads | `covering_index_scan` | 7.85ms | 5.17ms | 0.659× | 1.79% | PASS |
| file_reads | `groupby_scan` | 34.19ms | 33.83ms | 0.990× | 0.67% | PASS |
| file_reads | `index_join` | 9.18ms | 9.81ms | 1.069× | 0.96% | PASS |
| file_reads | `index_join_scan` | 4.97ms | 5.62ms | 1.130× | 1.19% | PASS |
| file_reads | `types_table_scan` | 1.13s | 1.21s | 1.067× | 2.31% | PASS |
| file_reads | `table_scan` | 1.37s | 1.32s | 0.969× | 2.95% | PASS |
| file_reads | `oltp_read_only` | 154.44ms | 135.27ms | 0.876× | 1.45% | PASS |
| file_writes | `oltp_bulk_insert` | 240.53ms | 369.02ms | 1.534× | 2.55% | PASS |
| file_writes | `oltp_insert` | 80.88ms | 60.03ms | 0.742× | 3.38% | PASS |
| file_writes | `oltp_update_index` | 221.68ms | 224.61ms | 1.013× | 2.30% | PASS |
| file_writes | `oltp_update_non_index` | 160.69ms | 150.09ms | 0.934× | 3.12% | PASS |
| file_writes | `oltp_delete_insert` | 180.00ms | 169.66ms | 0.943× | 2.20% | PASS |
| file_writes | `oltp_write_only` | 146.06ms | 118.95ms | 0.814× | 2.95% | PASS |
| file_writes | `types_delete_insert` | 100.72ms | 99.11ms | 0.984× | 5.75% | PASS |
| file_writes | `oltp_read_write` | 198.72ms | 188.68ms | 0.949× | 3.52% | PASS |
| ac_reads | `oltp_point_select` | 36.45ms | 40.80ms | 1.120× | 1.14% | PASS |
| ac_reads | `oltp_range_select` | 14.03ms | 13.90ms | 0.990× | 0.98% | PASS |
| ac_reads | `oltp_sum_range` | 13.65ms | 13.39ms | 0.981× | 1.14% | PASS |
| ac_reads | `oltp_order_range` | 3.08ms | 3.14ms | 1.018× | 1.70% | PASS |
| ac_reads | `oltp_distinct_range` | 3.95ms | 4.08ms | 1.033× | 1.33% | PASS |
| ac_reads | `oltp_index_scan` | 5.73ms | 6.62ms | 1.156× | 0.93% | PASS |
| ac_reads | `select_random_points` | 19.03ms | 21.01ms | 1.104× | 0.88% | PASS |
| ac_reads | `select_random_ranges` | 4.73ms | 5.62ms | 1.188× | 1.34% | PASS |
| ac_reads | `covering_index_scan` | 5.84ms | 5.17ms | 0.885× | 1.62% | PASS |
| ac_reads | `groupby_scan` | 33.69ms | 33.54ms | 0.996× | 0.75% | PASS |
| ac_reads | `index_join` | 8.30ms | 9.83ms | 1.184× | 1.26% | PASS |
| ac_reads | `index_join_scan` | 4.76ms | 5.61ms | 1.177× | 1.39% | PASS |
| ac_reads | `types_table_scan` | 1.10s | 1.18s | 1.076× | 1.78% | PASS |
| ac_reads | `table_scan` | 1.32s | 1.31s | 0.987× | 2.54% | PASS |
| ac_reads | `oltp_read_only` | 125.97ms | 135.35ms | 1.074× | 0.81% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 29.29ms | 76.68ms | 2.618× | 4.30% | PASS |
| ac_writes | `oltp_insert_ac` | 33.65ms | 89.58ms | 2.662× | 4.91% | PASS |
| ac_writes | `oltp_update_index_ac` | 34.80ms | 103.60ms | 2.977× | 4.72% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 29.19ms | 85.51ms | 2.930× | 4.28% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 32.28ms | 97.22ms | 3.012× | 3.82% | PASS |
| ac_writes | `oltp_write_only_ac` | 31.63ms | 95.87ms | 3.031× | 3.45% | PASS |
| ac_writes | `types_delete_insert_ac` | 28.43ms | 87.65ms | 3.083× | 7.12% | PASS |
| ac_writes | `oltp_read_write_ac` | 35.55ms | 104.18ms | 2.930× | 5.66% | PASS |

</details>

<details>
<summary>blobpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 20.26ms | 23.07ms | 1.139× | 3.21% | PASS |
| mem_reads | `oltp_range_select` | 9.76ms | 9.29ms | 0.951× | 2.68% | PASS |
| mem_reads | `oltp_sum_range` | 9.70ms | 9.20ms | 0.949× | 3.27% | PASS |
| mem_reads | `oltp_order_range` | 2.17ms | 2.12ms | 0.979× | 1.60% | PASS |
| mem_reads | `oltp_distinct_range` | 2.69ms | 2.61ms | 0.972× | 2.05% | PASS |
| mem_reads | `oltp_index_scan` | 3.07ms | 4.46ms | 1.453× | 2.92% | PASS |
| mem_reads | `select_random_points` | 13.07ms | 14.17ms | 1.084× | 2.68% | PASS |
| mem_reads | `select_random_ranges` | 2.96ms | 3.45ms | 1.165× | 2.70% | PASS |
| mem_reads | `covering_index_scan` | 2.49ms | 3.26ms | 1.309× | 5.21% | PASS |
| mem_reads | `groupby_scan` | 22.23ms | 21.59ms | 0.971× | 2.60% | PASS |
| mem_reads | `index_join` | 4.79ms | 7.54ms | 1.576× | 7.48% | PASS |
| mem_reads | `index_join_scan` | 3.58ms | 4.96ms | 1.386× | 3.35% | PASS |
| mem_reads | `types_table_scan` | 717.63ms | 756.25ms | 1.054× | 2.96% | PASS |
| mem_reads | `table_scan` | 937.35ms | 880.17ms | 0.939× | 5.38% | PASS |
| mem_reads | `oltp_read_only` | 75.46ms | 76.50ms | 1.014× | 3.90% | PASS |
| mem_writes | `oltp_bulk_insert` | 140.54ms | 209.62ms | 1.492× | 1.48% | PASS |
| mem_writes | `oltp_insert` | 11.93ms | 26.57ms | 2.227× | 2.11% | PASS |
| mem_writes | `oltp_update_index` | 46.23ms | 98.26ms | 2.126× | 4.20% | PASS |
| mem_writes | `oltp_update_non_index` | 34.60ms | 64.55ms | 1.866× | 2.23% | PASS |
| mem_writes | `oltp_delete_insert` | 33.83ms | 77.59ms | 2.293× | 3.81% | PASS |
| mem_writes | `oltp_write_only` | 19.84ms | 48.67ms | 2.454× | 3.84% | PASS |
| mem_writes | `types_delete_insert` | 22.05ms | 40.55ms | 1.839× | 1.49% | PASS |
| mem_writes | `oltp_read_write` | 51.42ms | 86.26ms | 1.677× | 4.27% | PASS |
| file_reads | `oltp_point_select` | 72.13ms | 40.17ms | 0.557× | 1.89% | PASS |
| file_reads | `oltp_range_select` | 14.60ms | 10.45ms | 0.715× | 3.18% | PASS |
| file_reads | `oltp_sum_range` | 14.27ms | 10.52ms | 0.737× | 2.62% | PASS |
| file_reads | `oltp_order_range` | 2.66ms | 2.27ms | 0.851× | 0.99% | PASS |
| file_reads | `oltp_distinct_range` | 3.14ms | 2.68ms | 0.854× | 1.57% | PASS |
| file_reads | `oltp_index_scan` | 8.77ms | 6.12ms | 0.698× | 1.74% | PASS |
| file_reads | `select_random_points` | 18.37ms | 14.96ms | 0.814× | 2.26% | PASS |
| file_reads | `select_random_ranges` | 8.21ms | 5.21ms | 0.635× | 1.11% | PASS |
| file_reads | `covering_index_scan` | 8.72ms | 4.84ms | 0.555× | 1.80% | PASS |
| file_reads | `groupby_scan` | 21.40ms | 20.85ms | 0.974× | 1.53% | PASS |
| file_reads | `index_join` | 8.04ms | 7.73ms | 0.961× | 2.77% | PASS |
| file_reads | `index_join_scan` | 4.30ms | 5.08ms | 1.182× | 5.57% | PASS |
| file_reads | `types_table_scan` | 868.60ms | 834.99ms | 0.961× | 1.21% | PASS |
| file_reads | `table_scan` | 1.06s | 917.82ms | 0.864× | 1.82% | PASS |
| file_reads | `oltp_read_only` | 152.02ms | 101.30ms | 0.666× | 2.76% | PASS |
| file_writes | `oltp_bulk_insert` | 189.86ms | 279.21ms | 1.471× | 5.15% | PASS |
| file_writes | `oltp_insert` | 34.64ms | 56.27ms | 1.624× | 7.12% | PASS |
| file_writes | `oltp_update_index` | 164.36ms | 180.17ms | 1.096× | 5.83% | PASS |
| file_writes | `oltp_update_non_index` | 121.71ms | 128.11ms | 1.053× | 4.70% | PASS |
| file_writes | `oltp_delete_insert` | 131.68ms | 141.03ms | 1.071× | 4.03% | PASS |
| file_writes | `oltp_write_only` | 100.53ms | 101.95ms | 1.014× | 4.19% | PASS |
| file_writes | `types_delete_insert` | 87.89ms | 82.09ms | 0.934× | 6.98% | PASS |
| file_writes | `oltp_read_write` | 136.12ms | 147.98ms | 1.087× | 5.55% | PASS |
| ac_reads | `oltp_point_select` | 38.38ms | 41.48ms | 1.081× | 2.18% | PASS |
| ac_reads | `oltp_range_select` | 11.01ms | 10.45ms | 0.949× | 2.85% | PASS |
| ac_reads | `oltp_sum_range` | 11.50ms | 10.73ms | 0.933× | 4.63% | PASS |
| ac_reads | `oltp_order_range` | 2.40ms | 2.27ms | 0.948× | 2.70% | PASS |
| ac_reads | `oltp_distinct_range` | 2.93ms | 2.73ms | 0.932× | 1.67% | PASS |
| ac_reads | `oltp_index_scan` | 5.52ms | 6.22ms | 1.125× | 1.95% | PASS |
| ac_reads | `select_random_points` | 15.90ms | 15.15ms | 0.953× | 5.78% | PASS |
| ac_reads | `select_random_ranges` | 5.04ms | 5.29ms | 1.049× | 2.17% | PASS |
| ac_reads | `covering_index_scan` | 5.70ms | 5.05ms | 0.886× | 3.86% | PASS |
| ac_reads | `groupby_scan` | 21.56ms | 20.90ms | 0.969× | 2.18% | PASS |
| ac_reads | `index_join` | 6.43ms | 7.72ms | 1.199× | 4.36% | PASS |
| ac_reads | `index_join_scan` | 3.67ms | 4.60ms | 1.256× | 3.06% | PASS |
| ac_reads | `types_table_scan` | 742.33ms | 785.15ms | 1.058× | 2.55% | PASS |
| ac_reads | `table_scan` | 820.35ms | 854.81ms | 1.042× | 3.46% | PASS |
| ac_reads | `oltp_read_only` | 105.19ms | 105.61ms | 1.004× | 2.36% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 19.74ms | 52.63ms | 2.667× | 4.86% | PASS |
| ac_writes | `oltp_insert_ac` | 23.09ms | 67.21ms | 2.911× | 3.31% | PASS |
| ac_writes | `oltp_update_index_ac` | 24.68ms | 74.64ms | 3.025× | 4.05% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 19.30ms | 58.49ms | 3.031× | 4.48% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 21.90ms | 71.60ms | 3.270× | 5.91% | PASS |
| ac_writes | `oltp_write_only_ac` | 21.78ms | 68.14ms | 3.129× | 3.35% | PASS |
| ac_writes | `types_delete_insert_ac` | 19.60ms | 63.47ms | 3.238× | 8.50% | PASS |
| ac_writes | `oltp_read_write_ac` | 25.00ms | 74.14ms | 2.966× | 4.52% | PASS |

</details>

<details>
<summary>compositepk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 27.13ms | 29.38ms | 1.083× | 2.85% | PASS |
| mem_reads | `oltp_range_select` | 15.71ms | 15.70ms | 0.999× | 3.23% | PASS |
| mem_reads | `oltp_sum_range` | 13.54ms | 15.20ms | 1.123× | 1.31% | PASS |
| mem_reads | `oltp_order_range` | 2.94ms | 3.00ms | 1.021× | 1.08% | PASS |
| mem_reads | `oltp_distinct_range` | 3.76ms | 3.79ms | 1.010× | 0.96% | PASS |
| mem_reads | `oltp_index_scan` | 3.79ms | 4.81ms | 1.267× | 1.86% | PASS |
| mem_reads | `select_random_points` | 21.97ms | 24.05ms | 1.095× | 1.86% | PASS |
| mem_reads | `select_random_ranges` | 6.00ms | 6.48ms | 1.080× | 1.59% | PASS |
| mem_reads | `covering_index_scan` | 3.33ms | 3.19ms | 0.960× | 2.69% | PASS |
| mem_reads | `groupby_scan` | 29.87ms | 30.88ms | 1.034× | 1.27% | PASS |
| mem_reads | `index_join` | 6.39ms | 7.92ms | 1.239× | 1.71% | PASS |
| mem_reads | `index_join_scan` | 3.46ms | 4.76ms | 1.375× | 3.52% | PASS |
| mem_reads | `types_table_scan` | 895.25ms | 994.41ms | 1.111× | 1.91% | PASS |
| mem_reads | `table_scan` | 1.23s | 1.11s | 0.904× | 2.02% | PASS |
| mem_reads | `oltp_read_only` | 118.12ms | 124.23ms | 1.052× | 1.79% | PASS |
| mem_writes | `oltp_bulk_insert` | 188.26ms | 266.64ms | 1.416× | 0.93% | PASS |
| mem_writes | `oltp_insert` | 14.83ms | 28.91ms | 1.950× | 1.22% | PASS |
| mem_writes | `oltp_update_index` | 56.45ms | 99.57ms | 1.764× | 1.91% | PASS |
| mem_writes | `oltp_update_non_index` | 42.55ms | 69.65ms | 1.637× | 2.05% | PASS |
| mem_writes | `oltp_delete_insert` | 40.92ms | 79.39ms | 1.940× | 1.40% | PASS |
| mem_writes | `oltp_write_only` | 23.04ms | 50.23ms | 2.180× | 2.28% | PASS |
| mem_writes | `types_delete_insert` | 27.03ms | 44.85ms | 1.659× | 2.14% | PASS |
| mem_writes | `oltp_read_write` | 85.28ms | 122.36ms | 1.435× | 1.87% | PASS |
| file_reads | `oltp_point_select` | 96.75ms | 53.05ms | 0.548× | 1.50% | PASS |
| file_reads | `oltp_range_select` | 24.25ms | 18.29ms | 0.754× | 1.56% | PASS |
| file_reads | `oltp_sum_range` | 21.82ms | 17.95ms | 0.823× | 1.33% | PASS |
| file_reads | `oltp_order_range` | 3.86ms | 3.30ms | 0.855× | 1.01% | PASS |
| file_reads | `oltp_distinct_range` | 4.63ms | 4.11ms | 0.887× | 0.98% | PASS |
| file_reads | `oltp_index_scan` | 11.07ms | 7.33ms | 0.662× | 1.36% | PASS |
| file_reads | `select_random_points` | 29.03ms | 26.16ms | 0.901× | 1.67% | PASS |
| file_reads | `select_random_ranges` | 13.28ms | 8.95ms | 0.674× | 0.75% | PASS |
| file_reads | `covering_index_scan` | 10.84ms | 6.09ms | 0.562× | 1.51% | PASS |
| file_reads | `groupby_scan` | 31.16ms | 31.98ms | 1.026× | 0.94% | PASS |
| file_reads | `index_join` | 10.79ms | 10.22ms | 0.947× | 1.80% | PASS |
| file_reads | `index_join_scan` | 4.42ms | 5.11ms | 1.156× | 1.65% | PASS |
| file_reads | `types_table_scan` | 1.02s | 1.03s | 1.009× | 1.04% | PASS |
| file_reads | `table_scan` | 1.29s | 1.12s | 0.867× | 0.68% | PASS |
| file_reads | `oltp_read_only` | 226.14ms | 162.18ms | 0.717× | 0.81% | PASS |
| file_writes | `oltp_bulk_insert` | 254.73ms | 347.49ms | 1.364× | 11.25% | PASS |
| file_writes | `oltp_insert` | 42.12ms | 57.37ms | 1.362× | 27.81% | PASS |
| file_writes | `oltp_update_index` | 213.02ms | 183.19ms | 0.860× | 17.90% | PASS |
| file_writes | `oltp_update_non_index` | 140.73ms | 129.84ms | 0.923× | 3.07% | PASS |
| file_writes | `oltp_delete_insert` | 138.36ms | 150.53ms | 1.088× | 2.70% | PASS |
| file_writes | `oltp_write_only` | 106.82ms | 107.69ms | 1.008× | 12.49% | PASS |
| file_writes | `types_delete_insert` | 90.28ms | 85.23ms | 0.944× | 5.53% | PASS |
| file_writes | `oltp_read_write` | 166.62ms | 181.52ms | 1.089× | 8.58% | PASS |
| ac_reads | `oltp_point_select` | 48.91ms | 53.34ms | 1.091× | 1.02% | PASS |
| ac_reads | `oltp_range_select` | 18.95ms | 18.35ms | 0.968× | 1.64% | PASS |
| ac_reads | `oltp_sum_range` | 16.88ms | 18.01ms | 1.067× | 1.63% | PASS |
| ac_reads | `oltp_order_range` | 3.39ms | 3.29ms | 0.971× | 0.89% | PASS |
| ac_reads | `oltp_distinct_range` | 4.11ms | 4.08ms | 0.992× | 1.00% | PASS |
| ac_reads | `oltp_index_scan` | 6.38ms | 7.32ms | 1.147× | 0.95% | PASS |
| ac_reads | `select_random_points` | 24.34ms | 26.03ms | 1.069× | 1.63% | PASS |
| ac_reads | `select_random_ranges` | 8.47ms | 8.93ms | 1.054× | 0.83% | PASS |
| ac_reads | `covering_index_scan` | 6.02ms | 6.04ms | 1.003× | 1.36% | PASS |
| ac_reads | `groupby_scan` | 30.51ms | 31.86ms | 1.044× | 0.88% | PASS |
| ac_reads | `index_join` | 8.06ms | 10.02ms | 1.243× | 1.05% | PASS |
| ac_reads | `index_join_scan` | 3.94ms | 5.12ms | 1.300× | 1.73% | PASS |
| ac_reads | `types_table_scan` | 883.86ms | 987.94ms | 1.118× | 1.49% | PASS |
| ac_reads | `table_scan` | 1.05s | 1.07s | 1.018× | 2.75% | PASS |
| ac_reads | `oltp_read_only` | 150.29ms | 159.30ms | 1.060× | 1.24% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 19.70ms | 70.55ms | 3.582× | 42.21% | PASS |
| ac_writes | `oltp_insert_ac` | 24.82ms | 90.38ms | 3.641× | 15.49% | PASS |
| ac_writes | `oltp_update_index_ac` | 29.44ms | 119.84ms | 4.071× | 42.91% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 41.12ms | 156.10ms | 3.796× | 70.17% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 42.35ms | 140.91ms | 3.327× | 60.91% | PASS |
| ac_writes | `oltp_write_only_ac` | 30.71ms | 132.13ms | 4.302× | 70.36% | PASS |
| ac_writes | `types_delete_insert_ac` | 21.99ms | 84.95ms | 3.862× | 37.27% | PASS |
| ac_writes | `oltp_read_write_ac` | 40.75ms | 146.47ms | 3.594× | 41.51% | PASS |

</details>

## Version-control latency

Wall time: 1m 32s. Samples per benchmark: 101.

| Benchmark | Median | Ceiling | Ceiling used | MAD | Result |
|---|---:|---:|---:|---:|---|
| `status_clean_many_tables` | 52.79ms | 200.00ms | 26.4% | 1.20% | PASS |
| `status_dirty_many_tables` | 54.37ms | 200.00ms | 27.2% | 0.72% | PASS |
| `diff_regular_working_one_table` | 50.43ms | 150.00ms | 33.6% | 1.07% | PASS |
| `diff_regular_working_many_tables` | 57.43ms | 200.00ms | 28.7% | 1.22% | PASS |
| `diff_stat_working_many_tables` | 58.57ms | 200.00ms | 29.3% | 1.89% | PASS |
| `diff_schema_working_many_tables` | 58.63ms | 200.00ms | 29.3% | 0.88% | PASS |
| `branch_list_many_branches` | 13.75ms | 100.00ms | 13.8% | 1.35% | PASS |
| `branch_create_delete` | 15.21ms | 100.00ms | 15.2% | 1.43% | PASS |
| `checkout_branch_clean` | 72.76ms | 200.00ms | 36.4% | 2.96% | PASS |
| `merge_data_no_conflicts` | 25.50ms | 150.00ms | 17.0% | 1.91% | PASS |
| `merge_schema_no_conflicts` | 13.47ms | 100.00ms | 13.5% | 1.53% | PASS |
| `merge_data_conflicts` | 56.99ms | 250.00ms | 22.8% | 1.29% | PASS |
| `merge_data_conflicts_with_resolve` | 57.32ms | 250.00ms | 22.9% | 1.13% | PASS |

Version-control ceiling result: **PASS**.

## Reproducing

The workload definitions live in `test/sysbench_compare*.sh` and `test/vc_perf_ceiling.sh`. The nightly workflow retains the complete raw samples and generated reports as Actions artifacts for 30 days.
