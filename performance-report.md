# DoltLite Performance Report

> Nightly result: **PASS**
>
> Generated: 2026-12-10 01:55 UTC
>
> Commit: [`c741ef549a0c986248e405c3eee0625ff3b55613`](https://github.com/dolthub/doltlite/commit/c741ef549a0c986248e405c3eee0625ff3b55613)
>
> Runner: ubuntu26 20261129.15.1
>
> [GitHub Actions run](https://github.com/mannyrivera2010/doltlite/actions/runs/48438423069)

This report compares optimized DoltLite against stock SQLite on the same GitHub-hosted runner. Baseline and candidate execution order alternates on each repetition. Reported timings are medians; MAD is the median absolute deviation and describes run-to-run noise.

## SQL workload summary

| Key shape | Workloads | Samples/workload | Wall time | SQLite median total | DoltLite median total | Ratio | Median paired-ratio MAD | Result |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| int | 69 | 55 | 1h 15m 0s | 9.46s | 11.84s | 1.252× | 2.86% | **PASS** |
| textpk | 69 | 55 | 1h 34m 1s | 10.95s | 10.70s | 0.977× | 1.47% | **PASS** |
| blobpk | 69 | 55 | 1h 18m 59s | 9.05s | 10.52s | 1.162× | 1.28% | **PASS** |
| compositepk | 69 | 55 | 1h 26m 43s | 9.57s | 11.81s | 1.233× | 1.50% | **PASS** |

The absolute ceiling is 2.5× per ordinary workload and 2.0× for a section average. Durable autocommit writes use 10.0× and 5.0× ceilings respectively.

<details>
<summary>int workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 28.00ms | 30.90ms | 1.104× | 3.21% | PASS |
| mem_reads | `oltp_range_select` | 11.84ms | 12.70ms | 1.072× | 4.48% | PASS |
| mem_reads | `oltp_sum_range` | 10.43ms | 12.45ms | 1.193× | 3.27% | PASS |
| mem_reads | `oltp_order_range` | 2.85ms | 3.16ms | 1.107× | 1.66% | PASS |
| mem_reads | `oltp_distinct_range` | 3.82ms | 4.27ms | 1.118× | 1.19% | PASS |
| mem_reads | `oltp_index_scan` | 4.27ms | 5.65ms | 1.324× | 3.25% | PASS |
| mem_reads | `select_random_points` | 13.27ms | 12.47ms | 0.940× | 6.64% | PASS |
| mem_reads | `select_random_ranges` | 3.38ms | 4.04ms | 1.194× | 3.74% | PASS |
| mem_reads | `covering_index_scan` | 4.21ms | 4.46ms | 1.059× | 3.88% | PASS |
| mem_reads | `groupby_scan` | 31.88ms | 35.34ms | 1.109× | 2.12% | PASS |
| mem_reads | `index_join` | 6.20ms | 8.73ms | 1.408× | 5.19% | PASS |
| mem_reads | `index_join_scan` | 3.80ms | 4.61ms | 1.212× | 8.95% | PASS |
| mem_reads | `types_table_scan` | 1.11s | 1.34s | 1.209× | 1.62% | PASS |
| mem_reads | `table_scan` | 1.27s | 1.48s | 1.165× | 1.44% | PASS |
| mem_reads | `oltp_read_only` | 120.07ms | 129.57ms | 1.079× | 1.63% | PASS |
| mem_writes | `oltp_bulk_insert` | 180.23ms | 256.76ms | 1.425× | 1.12% | PASS |
| mem_writes | `oltp_insert` | 15.56ms | 28.98ms | 1.863× | 1.75% | PASS |
| mem_writes | `oltp_update_index` | 56.26ms | 116.31ms | 2.068× | 3.43% | PASS |
| mem_writes | `oltp_update_non_index` | 37.71ms | 64.23ms | 1.703× | 4.58% | PASS |
| mem_writes | `oltp_delete_insert` | 48.61ms | 86.81ms | 1.786× | 2.73% | PASS |
| mem_writes | `oltp_write_only` | 23.79ms | 50.15ms | 2.108× | 3.70% | PASS |
| mem_writes | `types_delete_insert` | 27.55ms | 44.48ms | 1.615× | 2.86% | PASS |
| mem_writes | `oltp_read_write` | 80.87ms | 119.25ms | 1.475× | 3.16% | PASS |
| file_reads | `oltp_point_select` | 97.16ms | 54.48ms | 0.561× | 1.93% | PASS |
| file_reads | `oltp_range_select` | 19.87ms | 15.28ms | 0.769× | 2.24% | PASS |
| file_reads | `oltp_sum_range` | 18.63ms | 15.14ms | 0.813× | 2.23% | PASS |
| file_reads | `oltp_order_range` | 3.77ms | 3.49ms | 0.924× | 1.73% | PASS |
| file_reads | `oltp_distinct_range` | 4.76ms | 4.60ms | 0.965× | 2.33% | PASS |
| file_reads | `oltp_index_scan` | 11.86ms | 8.30ms | 0.700× | 1.93% | PASS |
| file_reads | `select_random_points` | 20.86ms | 14.32ms | 0.686× | 6.57% | PASS |
| file_reads | `select_random_ranges` | 10.69ms | 6.54ms | 0.612× | 1.73% | PASS |
| file_reads | `covering_index_scan` | 11.74ms | 7.17ms | 0.611× | 3.00% | PASS |
| file_reads | `groupby_scan` | 33.13ms | 36.53ms | 1.103× | 2.79% | PASS |
| file_reads | `index_join` | 10.68ms | 10.32ms | 0.966× | 3.62% | PASS |
| file_reads | `index_join_scan` | 4.66ms | 5.07ms | 1.088× | 6.38% | PASS |
| file_reads | `types_table_scan` | 1.11s | 1.37s | 1.234× | 1.07% | PASS |
| file_reads | `table_scan` | 1.26s | 1.47s | 1.174× | 2.26% | PASS |
| file_reads | `oltp_read_only` | 219.84ms | 165.11ms | 0.751× | 1.51% | PASS |
| file_writes | `oltp_bulk_insert` | 193.82ms | 276.98ms | 1.429× | 1.45% | PASS |
| file_writes | `oltp_insert` | 23.02ms | 35.56ms | 1.545× | 3.42% | PASS |
| file_writes | `oltp_update_index` | 86.46ms | 140.66ms | 1.627× | 2.88% | PASS |
| file_writes | `oltp_update_non_index` | 62.86ms | 87.92ms | 1.399× | 2.64% | PASS |
| file_writes | `oltp_delete_insert` | 73.37ms | 111.00ms | 1.513× | 3.48% | PASS |
| file_writes | `oltp_write_only` | 47.91ms | 67.99ms | 1.419× | 2.50% | PASS |
| file_writes | `types_delete_insert` | 44.56ms | 55.07ms | 1.236× | 2.86% | PASS |
| file_writes | `oltp_read_write` | 107.23ms | 135.31ms | 1.262× | 4.62% | PASS |
| ac_reads | `oltp_point_select` | 50.45ms | 54.65ms | 1.083× | 1.82% | PASS |
| ac_reads | `oltp_range_select` | 15.19ms | 15.30ms | 1.007× | 3.00% | PASS |
| ac_reads | `oltp_sum_range` | 13.84ms | 15.28ms | 1.104× | 1.97% | PASS |
| ac_reads | `oltp_order_range` | 3.29ms | 3.48ms | 1.057× | 1.91% | PASS |
| ac_reads | `oltp_distinct_range` | 4.29ms | 4.61ms | 1.073× | 2.51% | PASS |
| ac_reads | `oltp_index_scan` | 7.16ms | 8.39ms | 1.172× | 2.61% | PASS |
| ac_reads | `select_random_points` | 16.12ms | 14.12ms | 0.876× | 6.83% | PASS |
| ac_reads | `select_random_ranges` | 5.85ms | 6.56ms | 1.121× | 2.79% | PASS |
| ac_reads | `covering_index_scan` | 7.40ms | 7.18ms | 0.971× | 2.62% | PASS |
| ac_reads | `groupby_scan` | 32.61ms | 36.69ms | 1.125× | 2.66% | PASS |
| ac_reads | `index_join` | 8.38ms | 10.37ms | 1.237× | 4.92% | PASS |
| ac_reads | `index_join_scan` | 4.19ms | 5.12ms | 1.220× | 4.66% | PASS |
| ac_reads | `types_table_scan` | 1.10s | 1.37s | 1.246× | 1.88% | PASS |
| ac_reads | `table_scan` | 1.27s | 1.47s | 1.158× | 1.51% | PASS |
| ac_reads | `oltp_read_only` | 153.40ms | 166.20ms | 1.083× | 2.05% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 21.55ms | 68.18ms | 3.163× | 4.72% | PASS |
| ac_writes | `oltp_insert_ac` | 24.52ms | 87.36ms | 3.563× | 6.66% | PASS |
| ac_writes | `oltp_update_index_ac` | 26.57ms | 99.84ms | 3.758× | 7.13% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 22.88ms | 78.11ms | 3.414× | 7.95% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 25.60ms | 92.37ms | 3.608× | 7.60% | PASS |
| ac_writes | `oltp_write_only_ac` | 24.88ms | 89.73ms | 3.606× | 8.80% | PASS |
| ac_writes | `types_delete_insert_ac` | 21.73ms | 78.27ms | 3.601× | 7.54% | PASS |
| ac_writes | `oltp_read_write_ac` | 30.41ms | 97.38ms | 3.202× | 4.96% | PASS |

</details>

<details>
<summary>textpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 25.97ms | 29.25ms | 1.126× | 1.51% | PASS |
| mem_reads | `oltp_range_select` | 13.96ms | 11.66ms | 0.835× | 2.17% | PASS |
| mem_reads | `oltp_sum_range` | 11.75ms | 11.47ms | 0.976× | 2.29% | PASS |
| mem_reads | `oltp_order_range` | 2.78ms | 2.62ms | 0.945× | 1.31% | PASS |
| mem_reads | `oltp_distinct_range` | 3.51ms | 3.46ms | 0.986× | 0.99% | PASS |
| mem_reads | `oltp_index_scan` | 4.01ms | 5.16ms | 1.284× | 1.59% | PASS |
| mem_reads | `select_random_points` | 16.25ms | 17.42ms | 1.071× | 2.05% | PASS |
| mem_reads | `select_random_ranges` | 3.63ms | 4.37ms | 1.202× | 1.98% | PASS |
| mem_reads | `covering_index_scan` | 4.80ms | 4.05ms | 0.844× | 3.87% | PASS |
| mem_reads | `groupby_scan` | 28.80ms | 28.43ms | 0.987× | 0.81% | PASS |
| mem_reads | `index_join` | 6.57ms | 8.31ms | 1.264× | 3.53% | PASS |
| mem_reads | `index_join_scan` | 4.41ms | 5.10ms | 1.158× | 1.92% | PASS |
| mem_reads | `types_table_scan` | 1.13s | 1.07s | 0.947× | 0.56% | PASS |
| mem_reads | `table_scan` | 1.45s | 1.16s | 0.799× | 1.22% | PASS |
| mem_reads | `oltp_read_only` | 113.98ms | 111.23ms | 0.976× | 1.23% | PASS |
| mem_writes | `oltp_bulk_insert` | 178.17ms | 275.75ms | 1.548× | 0.64% | PASS |
| mem_writes | `oltp_insert` | 19.49ms | 33.16ms | 1.701× | 1.44% | PASS |
| mem_writes | `oltp_update_index` | 69.02ms | 122.62ms | 1.777× | 1.28% | PASS |
| mem_writes | `oltp_update_non_index` | 44.36ms | 76.73ms | 1.730× | 1.05% | PASS |
| mem_writes | `oltp_delete_insert` | 48.41ms | 93.05ms | 1.922× | 1.07% | PASS |
| mem_writes | `oltp_write_only` | 27.96ms | 56.97ms | 2.038× | 1.10% | PASS |
| mem_writes | `types_delete_insert` | 28.60ms | 48.73ms | 1.704× | 0.91% | PASS |
| mem_writes | `oltp_read_write` | 81.46ms | 117.82ms | 1.446× | 1.10% | PASS |
| file_reads | `oltp_point_select` | 94.88ms | 52.86ms | 0.557× | 0.75% | PASS |
| file_reads | `oltp_range_select` | 21.54ms | 14.03ms | 0.652× | 1.67% | PASS |
| file_reads | `oltp_sum_range` | 17.99ms | 13.46ms | 0.748× | 2.27% | PASS |
| file_reads | `oltp_order_range` | 3.57ms | 2.88ms | 0.807× | 1.31% | PASS |
| file_reads | `oltp_distinct_range` | 4.34ms | 3.71ms | 0.855× | 0.81% | PASS |
| file_reads | `oltp_index_scan` | 11.34ms | 7.61ms | 0.671× | 0.94% | PASS |
| file_reads | `select_random_points` | 24.30ms | 20.42ms | 0.840× | 1.17% | PASS |
| file_reads | `select_random_ranges` | 10.65ms | 6.64ms | 0.624× | 0.73% | PASS |
| file_reads | `covering_index_scan` | 12.73ms | 6.37ms | 0.501× | 1.47% | PASS |
| file_reads | `groupby_scan` | 29.64ms | 28.68ms | 0.968× | 0.65% | PASS |
| file_reads | `index_join` | 11.03ms | 9.88ms | 0.896× | 2.02% | PASS |
| file_reads | `index_join_scan` | 5.32ms | 5.59ms | 1.050× | 3.49% | PASS |
| file_reads | `types_table_scan` | 1.15s | 1.08s | 0.939× | 0.93% | PASS |
| file_reads | `table_scan` | 1.49s | 1.17s | 0.787× | 0.87% | PASS |
| file_reads | `oltp_read_only` | 215.70ms | 146.51ms | 0.679× | 0.58% | PASS |
| file_writes | `oltp_bulk_insert` | 246.31ms | 388.14ms | 1.576× | 9.76% | PASS |
| file_writes | `oltp_insert` | 78.57ms | 66.55ms | 0.847× | 7.04% | PASS |
| file_writes | `oltp_update_index` | 236.83ms | 232.85ms | 0.983× | 2.86% | PASS |
| file_writes | `oltp_update_non_index` | 167.45ms | 157.25ms | 0.939× | 4.57% | PASS |
| file_writes | `oltp_delete_insert` | 204.49ms | 183.26ms | 0.896× | 12.20% | PASS |
| file_writes | `oltp_write_only` | 144.52ms | 127.50ms | 0.882× | 7.33% | PASS |
| file_writes | `types_delete_insert` | 112.35ms | 102.12ms | 0.909× | 7.99% | PASS |
| file_writes | `oltp_read_write` | 205.83ms | 192.34ms | 0.934× | 9.05% | PASS |
| ac_reads | `oltp_point_select` | 47.90ms | 53.80ms | 1.123× | 1.20% | PASS |
| ac_reads | `oltp_range_select` | 17.10ms | 14.25ms | 0.833× | 1.60% | PASS |
| ac_reads | `oltp_sum_range` | 14.48ms | 14.09ms | 0.973× | 1.97% | PASS |
| ac_reads | `oltp_order_range` | 3.14ms | 2.88ms | 0.919× | 0.87% | PASS |
| ac_reads | `oltp_distinct_range` | 3.87ms | 3.72ms | 0.962× | 0.97% | PASS |
| ac_reads | `oltp_index_scan` | 6.69ms | 7.63ms | 1.140× | 1.42% | PASS |
| ac_reads | `select_random_points` | 19.36ms | 20.54ms | 1.061× | 1.20% | PASS |
| ac_reads | `select_random_ranges` | 5.94ms | 6.66ms | 1.120× | 1.36% | PASS |
| ac_reads | `covering_index_scan` | 7.86ms | 6.40ms | 0.814× | 1.59% | PASS |
| ac_reads | `groupby_scan` | 29.05ms | 28.71ms | 0.988× | 0.99% | PASS |
| ac_reads | `index_join` | 8.62ms | 9.87ms | 1.144× | 1.87% | PASS |
| ac_reads | `index_join_scan` | 4.92ms | 5.50ms | 1.119× | 3.61% | PASS |
| ac_reads | `types_table_scan` | 1.14s | 1.08s | 0.942× | 0.87% | PASS |
| ac_reads | `table_scan` | 1.47s | 1.16s | 0.792× | 0.85% | PASS |
| ac_reads | `oltp_read_only` | 145.88ms | 146.06ms | 1.001× | 0.96% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 26.64ms | 97.63ms | 3.666× | 51.84% | PASS |
| ac_writes | `oltp_insert_ac` | 23.60ms | 89.37ms | 3.787× | 23.85% | PASS |
| ac_writes | `oltp_update_index_ac` | 25.70ms | 103.24ms | 4.017× | 31.91% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 19.07ms | 70.03ms | 3.672× | 28.80% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 26.43ms | 97.02ms | 3.670× | 49.25% | PASS |
| ac_writes | `oltp_write_only_ac` | 33.20ms | 126.27ms | 3.803× | 66.95% | PASS |
| ac_writes | `types_delete_insert_ac` | 19.96ms | 108.80ms | 5.450× | 40.22% | PASS |
| ac_writes | `oltp_read_write_ac` | 34.26ms | 135.12ms | 3.944× | 47.28% | PASS |

</details>

<details>
<summary>blobpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 26.28ms | 32.78ms | 1.247× | 0.86% | PASS |
| mem_reads | `oltp_range_select` | 11.71ms | 12.50ms | 1.067× | 1.44% | PASS |
| mem_reads | `oltp_sum_range` | 11.30ms | 12.54ms | 1.109× | 1.46% | PASS |
| mem_reads | `oltp_order_range` | 2.62ms | 2.88ms | 1.099× | 1.02% | PASS |
| mem_reads | `oltp_distinct_range` | 3.42ms | 3.74ms | 1.093× | 0.83% | PASS |
| mem_reads | `oltp_index_scan` | 3.90ms | 5.44ms | 1.396× | 0.98% | PASS |
| mem_reads | `select_random_points` | 16.19ms | 20.08ms | 1.240× | 1.72% | PASS |
| mem_reads | `select_random_ranges` | 3.33ms | 4.54ms | 1.366× | 0.94% | PASS |
| mem_reads | `covering_index_scan` | 3.82ms | 4.12ms | 1.078× | 1.28% | PASS |
| mem_reads | `groupby_scan` | 29.73ms | 32.30ms | 1.086× | 0.74% | PASS |
| mem_reads | `index_join` | 6.07ms | 8.90ms | 1.466× | 1.56% | PASS |
| mem_reads | `index_join_scan` | 3.54ms | 5.11ms | 1.442× | 1.06% | PASS |
| mem_reads | `types_table_scan` | 1.05s | 1.17s | 1.109× | 0.89% | PASS |
| mem_reads | `table_scan` | 1.27s | 1.26s | 0.994× | 0.45% | PASS |
| mem_reads | `oltp_read_only` | 109.44ms | 124.56ms | 1.138× | 0.73% | PASS |
| mem_writes | `oltp_bulk_insert` | 205.07ms | 294.96ms | 1.438× | 0.75% | PASS |
| mem_writes | `oltp_insert` | 17.92ms | 34.94ms | 1.950× | 1.28% | PASS |
| mem_writes | `oltp_update_index` | 61.05ms | 123.56ms | 2.024× | 0.95% | PASS |
| mem_writes | `oltp_update_non_index` | 42.21ms | 75.67ms | 1.793× | 0.92% | PASS |
| mem_writes | `oltp_delete_insert` | 43.12ms | 93.16ms | 2.161× | 1.18% | PASS |
| mem_writes | `oltp_write_only` | 23.94ms | 55.09ms | 2.301× | 1.04% | PASS |
| mem_writes | `types_delete_insert` | 27.54ms | 48.80ms | 1.772× | 0.99% | PASS |
| mem_writes | `oltp_read_write` | 75.56ms | 125.78ms | 1.665× | 1.18% | PASS |
| file_reads | `oltp_point_select` | 56.16ms | 43.29ms | 0.771× | 1.55% | PASS |
| file_reads | `oltp_range_select` | 14.96ms | 13.79ms | 0.922× | 1.45% | PASS |
| file_reads | `oltp_sum_range` | 14.50ms | 13.70ms | 0.945× | 1.41% | PASS |
| file_reads | `oltp_order_range` | 3.03ms | 3.03ms | 1.001× | 1.22% | PASS |
| file_reads | `oltp_distinct_range` | 3.85ms | 3.91ms | 1.016× | 0.88% | PASS |
| file_reads | `oltp_index_scan` | 7.28ms | 6.69ms | 0.919× | 1.80% | PASS |
| file_reads | `select_random_points` | 19.95ms | 21.61ms | 1.083× | 2.04% | PASS |
| file_reads | `select_random_ranges` | 6.35ms | 5.63ms | 0.887× | 1.51% | PASS |
| file_reads | `covering_index_scan` | 7.11ms | 5.20ms | 0.731× | 1.61% | PASS |
| file_reads | `groupby_scan` | 30.48ms | 32.45ms | 1.065× | 0.67% | PASS |
| file_reads | `index_join` | 8.09ms | 9.64ms | 1.191× | 2.16% | PASS |
| file_reads | `index_join_scan` | 4.04ms | 5.34ms | 1.321× | 1.75% | PASS |
| file_reads | `types_table_scan` | 1.04s | 1.16s | 1.114× | 1.25% | PASS |
| file_reads | `table_scan` | 1.29s | 1.27s | 0.988× | 0.67% | PASS |
| file_reads | `oltp_read_only` | 155.18ms | 141.11ms | 0.909× | 1.01% | PASS |
| file_writes | `oltp_bulk_insert` | 219.46ms | 314.46ms | 1.433× | 0.81% | PASS |
| file_writes | `oltp_insert` | 25.13ms | 43.97ms | 1.750× | 1.84% | PASS |
| file_writes | `oltp_update_index` | 83.54ms | 146.70ms | 1.756× | 1.60% | PASS |
| file_writes | `oltp_update_non_index` | 59.95ms | 93.26ms | 1.556× | 1.27% | PASS |
| file_writes | `oltp_delete_insert` | 62.44ms | 112.17ms | 1.796× | 1.38% | PASS |
| file_writes | `oltp_write_only` | 40.09ms | 71.47ms | 1.783× | 1.67% | PASS |
| file_writes | `types_delete_insert` | 39.84ms | 60.18ms | 1.510× | 1.18% | PASS |
| file_writes | `oltp_read_write` | 91.25ms | 139.90ms | 1.533× | 1.38% | PASS |
| ac_reads | `oltp_point_select` | 35.27ms | 42.75ms | 1.212× | 1.57% | PASS |
| ac_reads | `oltp_range_select` | 12.73ms | 13.69ms | 1.076× | 1.35% | PASS |
| ac_reads | `oltp_sum_range` | 12.28ms | 13.59ms | 1.107× | 1.43% | PASS |
| ac_reads | `oltp_order_range` | 2.82ms | 3.02ms | 1.073× | 0.91% | PASS |
| ac_reads | `oltp_distinct_range` | 3.64ms | 3.90ms | 1.071× | 1.11% | PASS |
| ac_reads | `oltp_index_scan` | 5.28ms | 6.64ms | 1.259× | 1.63% | PASS |
| ac_reads | `select_random_points` | 17.65ms | 21.49ms | 1.218× | 1.43% | PASS |
| ac_reads | `select_random_ranges` | 4.44ms | 5.61ms | 1.263× | 1.46% | PASS |
| ac_reads | `covering_index_scan` | 5.23ms | 5.21ms | 0.996× | 1.62% | PASS |
| ac_reads | `groupby_scan` | 30.10ms | 32.47ms | 1.079× | 0.49% | PASS |
| ac_reads | `index_join` | 7.23ms | 9.67ms | 1.338× | 1.34% | PASS |
| ac_reads | `index_join_scan` | 3.86ms | 5.30ms | 1.375× | 1.23% | PASS |
| ac_reads | `types_table_scan` | 1.04s | 1.16s | 1.115× | 1.07% | PASS |
| ac_reads | `table_scan` | 1.27s | 1.26s | 0.996× | 1.04% | PASS |
| ac_reads | `oltp_read_only` | 122.79ms | 139.57ms | 1.137× | 1.21% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 15.32ms | 48.12ms | 3.140× | 4.85% | PASS |
| ac_writes | `oltp_insert_ac` | 17.69ms | 65.48ms | 3.702× | 6.11% | PASS |
| ac_writes | `oltp_update_index_ac` | 20.23ms | 76.59ms | 3.787× | 3.70% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 15.03ms | 57.03ms | 3.794× | 5.62% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 16.55ms | 67.64ms | 4.087× | 6.09% | PASS |
| ac_writes | `oltp_write_only_ac` | 17.42ms | 66.72ms | 3.830× | 4.07% | PASS |
| ac_writes | `types_delete_insert_ac` | 15.38ms | 60.52ms | 3.934× | 8.09% | PASS |
| ac_writes | `oltp_read_write_ac` | 21.13ms | 73.43ms | 3.475× | 7.12% | PASS |

</details>

<details>
<summary>compositepk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 33.63ms | 40.20ms | 1.195× | 1.37% | PASS |
| mem_reads | `oltp_range_select` | 19.90ms | 21.71ms | 1.091× | 1.35% | PASS |
| mem_reads | `oltp_sum_range` | 18.20ms | 20.95ms | 1.152× | 1.08% | PASS |
| mem_reads | `oltp_order_range` | 3.67ms | 3.93ms | 1.069× | 1.54% | PASS |
| mem_reads | `oltp_distinct_range` | 4.71ms | 5.11ms | 1.083× | 1.35% | PASS |
| mem_reads | `oltp_index_scan` | 4.63ms | 5.99ms | 1.293× | 1.81% | PASS |
| mem_reads | `select_random_points` | 26.95ms | 30.62ms | 1.136× | 1.50% | PASS |
| mem_reads | `select_random_ranges` | 7.69ms | 8.94ms | 1.162× | 0.98% | PASS |
| mem_reads | `covering_index_scan` | 4.17ms | 4.22ms | 1.012× | 1.97% | PASS |
| mem_reads | `groupby_scan` | 37.68ms | 41.36ms | 1.098× | 2.11% | PASS |
| mem_reads | `index_join` | 8.23ms | 10.45ms | 1.271× | 1.81% | PASS |
| mem_reads | `index_join_scan` | 4.29ms | 5.53ms | 1.290× | 2.35% | PASS |
| mem_reads | `types_table_scan` | 1.05s | 1.24s | 1.185× | 0.52% | PASS |
| mem_reads | `table_scan` | 1.18s | 1.34s | 1.131× | 0.80% | PASS |
| mem_reads | `oltp_read_only` | 154.16ms | 172.98ms | 1.122× | 0.87% | PASS |
| mem_writes | `oltp_bulk_insert` | 244.62ms | 358.80ms | 1.467× | 0.60% | PASS |
| mem_writes | `oltp_insert` | 18.77ms | 37.44ms | 1.995× | 0.73% | PASS |
| mem_writes | `oltp_update_index` | 68.08ms | 119.94ms | 1.762× | 0.77% | PASS |
| mem_writes | `oltp_update_non_index` | 51.13ms | 86.50ms | 1.692× | 0.76% | PASS |
| mem_writes | `oltp_delete_insert` | 49.80ms | 99.66ms | 2.001× | 0.89% | PASS |
| mem_writes | `oltp_write_only` | 27.15ms | 61.15ms | 2.252× | 1.02% | PASS |
| mem_writes | `types_delete_insert` | 33.29ms | 56.74ms | 1.705× | 1.16% | PASS |
| mem_writes | `oltp_read_write` | 104.62ms | 160.93ms | 1.538× | 1.22% | PASS |
| file_reads | `oltp_point_select` | 103.60ms | 64.50ms | 0.623× | 0.90% | PASS |
| file_reads | `oltp_range_select` | 27.71ms | 24.51ms | 0.884× | 1.88% | PASS |
| file_reads | `oltp_sum_range` | 26.03ms | 24.04ms | 0.924× | 1.30% | PASS |
| file_reads | `oltp_order_range` | 4.67ms | 4.31ms | 0.924× | 1.29% | PASS |
| file_reads | `oltp_distinct_range` | 5.69ms | 5.51ms | 0.968× | 1.50% | PASS |
| file_reads | `oltp_index_scan` | 12.04ms | 8.86ms | 0.735× | 1.93% | PASS |
| file_reads | `select_random_points` | 36.54ms | 34.96ms | 0.957× | 1.54% | PASS |
| file_reads | `select_random_ranges` | 15.46ms | 11.85ms | 0.766× | 1.39% | PASS |
| file_reads | `covering_index_scan` | 11.45ms | 7.02ms | 0.613× | 2.09% | PASS |
| file_reads | `groupby_scan` | 38.88ms | 42.81ms | 1.101× | 1.74% | PASS |
| file_reads | `index_join` | 12.62ms | 12.74ms | 1.009× | 2.36% | PASS |
| file_reads | `index_join_scan` | 5.27ms | 5.99ms | 1.138× | 2.04% | PASS |
| file_reads | `types_table_scan` | 1.05s | 1.23s | 1.172× | 0.62% | PASS |
| file_reads | `table_scan` | 1.19s | 1.34s | 1.124× | 0.71% | PASS |
| file_reads | `oltp_read_only` | 261.91ms | 211.47ms | 0.807× | 1.23% | PASS |
| file_writes | `oltp_bulk_insert` | 258.59ms | 382.22ms | 1.478× | 1.26% | PASS |
| file_writes | `oltp_insert` | 26.42ms | 47.56ms | 1.800× | 2.17% | PASS |
| file_writes | `oltp_update_index` | 98.64ms | 148.25ms | 1.503× | 1.06% | PASS |
| file_writes | `oltp_update_non_index` | 77.98ms | 108.12ms | 1.386× | 1.55% | PASS |
| file_writes | `oltp_delete_insert` | 78.11ms | 124.02ms | 1.588× | 1.93% | PASS |
| file_writes | `oltp_write_only` | 52.56ms | 81.36ms | 1.548× | 2.71% | PASS |
| file_writes | `types_delete_insert` | 50.53ms | 70.62ms | 1.398× | 1.82% | PASS |
| file_writes | `oltp_read_write` | 132.70ms | 180.93ms | 1.363× | 1.16% | PASS |
| ac_reads | `oltp_point_select` | 56.75ms | 64.61ms | 1.139× | 1.02% | PASS |
| ac_reads | `oltp_range_select` | 22.89ms | 24.55ms | 1.073× | 1.28% | PASS |
| ac_reads | `oltp_sum_range` | 21.03ms | 24.02ms | 1.142× | 1.16% | PASS |
| ac_reads | `oltp_order_range` | 4.10ms | 4.30ms | 1.051× | 1.79% | PASS |
| ac_reads | `oltp_distinct_range` | 5.17ms | 5.51ms | 1.065× | 1.75% | PASS |
| ac_reads | `oltp_index_scan` | 7.25ms | 8.84ms | 1.220× | 2.08% | PASS |
| ac_reads | `select_random_points` | 30.55ms | 34.85ms | 1.141× | 2.07% | PASS |
| ac_reads | `select_random_ranges` | 10.45ms | 11.89ms | 1.137× | 1.41% | PASS |
| ac_reads | `covering_index_scan` | 6.64ms | 7.03ms | 1.057× | 1.86% | PASS |
| ac_reads | `groupby_scan` | 38.17ms | 42.74ms | 1.120× | 1.62% | PASS |
| ac_reads | `index_join` | 9.90ms | 12.77ms | 1.290× | 1.82% | PASS |
| ac_reads | `index_join_scan` | 4.71ms | 6.00ms | 1.275× | 1.63% | PASS |
| ac_reads | `types_table_scan` | 1.05s | 1.23s | 1.179× | 0.51% | PASS |
| ac_reads | `table_scan` | 1.19s | 1.34s | 1.127× | 0.76% | PASS |
| ac_reads | `oltp_read_only` | 190.50ms | 211.55ms | 1.110× | 0.89% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 21.61ms | 63.75ms | 2.950× | 6.78% | PASS |
| ac_writes | `oltp_insert_ac` | 24.57ms | 84.55ms | 3.441× | 9.39% | PASS |
| ac_writes | `oltp_update_index_ac` | 26.06ms | 97.20ms | 3.730× | 6.54% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 22.29ms | 76.81ms | 3.445× | 5.90% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 23.80ms | 88.28ms | 3.710× | 7.64% | PASS |
| ac_writes | `oltp_write_only_ac` | 24.24ms | 87.28ms | 3.601× | 7.83% | PASS |
| ac_writes | `types_delete_insert_ac` | 22.61ms | 80.06ms | 3.541× | 8.77% | PASS |
| ac_writes | `oltp_read_write_ac` | 32.39ms | 95.14ms | 2.937× | 6.46% | PASS |

</details>

## Version-control latency

Wall time: 1m 29s. Samples per benchmark: 101.

| Benchmark | Median | Ceiling | Ceiling used | MAD | Result |
|---|---:|---:|---:|---:|---|
| `status_clean_many_tables` | 50.77ms | 200.00ms | 25.4% | 0.97% | PASS |
| `status_dirty_many_tables` | 52.55ms | 200.00ms | 26.3% | 0.96% | PASS |
| `diff_regular_working_one_table` | 49.31ms | 150.00ms | 32.9% | 1.73% | PASS |
| `diff_regular_working_many_tables` | 56.15ms | 200.00ms | 28.1% | 1.41% | PASS |
| `diff_stat_working_many_tables` | 56.03ms | 200.00ms | 28.0% | 1.62% | PASS |
| `diff_schema_working_many_tables` | 54.23ms | 200.00ms | 27.1% | 1.92% | PASS |
| `branch_list_many_branches` | 13.22ms | 100.00ms | 13.2% | 2.67% | PASS |
| `branch_create_delete` | 14.45ms | 100.00ms | 14.4% | 2.12% | PASS |
| `checkout_branch_clean` | 72.08ms | 200.00ms | 36.0% | 1.23% | PASS |
| `merge_data_no_conflicts` | 25.79ms | 150.00ms | 17.2% | 2.24% | PASS |
| `merge_schema_no_conflicts` | 13.66ms | 100.00ms | 13.7% | 2.28% | PASS |
| `merge_data_conflicts` | 55.71ms | 250.00ms | 22.3% | 1.49% | PASS |
| `merge_data_conflicts_with_resolve` | 56.49ms | 250.00ms | 22.6% | 1.95% | PASS |

Version-control ceiling result: **PASS**.

## Reproducing

The workload definitions live in `test/sysbench_compare*.sh` and `test/vc_perf_ceiling.sh`. The nightly workflow retains the complete raw samples and generated reports as Actions artifacts for 30 days.
