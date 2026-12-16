# DoltLite Performance Report

> Nightly result: **PASS**
>
> Generated: 2026-12-16 06:03 UTC
>
> Commit: [`c741ef549a0c986248e405c3eee0625ff3b55613`](https://github.com/dolthub/doltlite/commit/c741ef549a0c986248e405c3eee0625ff3b55613)
>
> Runner: ubuntu26 20261129.15.1
>
> [GitHub Actions run](https://github.com/mannyrivera2010/doltlite/actions/runs/49718671557)

This report compares optimized DoltLite against stock SQLite on the same GitHub-hosted runner. Baseline and candidate execution order alternates on each repetition. Reported timings are medians; MAD is the median absolute deviation and describes run-to-run noise.

## SQL workload summary

| Key shape | Workloads | Samples/workload | Wall time | SQLite median total | DoltLite median total | Ratio | Median paired-ratio MAD | Result |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| int | 69 | 55 | 1h 11m 26s | 8.69s | 11.41s | 1.313× | 1.69% | **PASS** |
| textpk | 69 | 55 | 1h 30m 7s | 9.68s | 11.20s | 1.156× | 1.47% | **PASS** |
| blobpk | 69 | 55 | 1h 18m 13s | 8.80s | 10.39s | 1.180× | 1.37% | **PASS** |
| compositepk | 69 | 55 | 1h 18m 18s | 8.53s | 9.81s | 1.150× | 1.60% | **PASS** |

The absolute ceiling is 2.5× per ordinary workload and 2.0× for a section average. Durable autocommit writes use 10.0× and 5.0× ceilings respectively.

<details>
<summary>int workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 24.05ms | 28.84ms | 1.199× | 2.30% | PASS |
| mem_reads | `oltp_range_select` | 10.55ms | 12.24ms | 1.160× | 1.69% | PASS |
| mem_reads | `oltp_sum_range` | 9.67ms | 12.00ms | 1.240× | 1.63% | PASS |
| mem_reads | `oltp_order_range` | 2.69ms | 3.03ms | 1.126× | 1.18% | PASS |
| mem_reads | `oltp_distinct_range` | 3.66ms | 4.16ms | 1.138× | 0.80% | PASS |
| mem_reads | `oltp_index_scan` | 3.85ms | 5.10ms | 1.325× | 2.47% | PASS |
| mem_reads | `select_random_points` | 10.52ms | 10.89ms | 1.036× | 3.15% | PASS |
| mem_reads | `select_random_ranges` | 2.94ms | 3.87ms | 1.315× | 2.44% | PASS |
| mem_reads | `covering_index_scan` | 4.12ms | 4.05ms | 0.981× | 1.27% | PASS |
| mem_reads | `groupby_scan` | 31.39ms | 35.96ms | 1.146× | 2.17% | PASS |
| mem_reads | `index_join` | 6.01ms | 7.77ms | 1.294× | 1.56% | PASS |
| mem_reads | `index_join_scan` | 3.40ms | 4.42ms | 1.298× | 2.19% | PASS |
| mem_reads | `types_table_scan` | 1.03s | 1.31s | 1.272× | 0.39% | PASS |
| mem_reads | `table_scan` | 1.14s | 1.43s | 1.253× | 0.58% | PASS |
| mem_reads | `oltp_read_only` | 105.46ms | 123.76ms | 1.173× | 0.84% | PASS |
| mem_writes | `oltp_bulk_insert` | 176.34ms | 248.12ms | 1.407× | 1.36% | PASS |
| mem_writes | `oltp_insert` | 15.06ms | 27.78ms | 1.844× | 0.68% | PASS |
| mem_writes | `oltp_update_index` | 49.77ms | 104.02ms | 2.090× | 1.20% | PASS |
| mem_writes | `oltp_update_non_index` | 33.91ms | 60.51ms | 1.784× | 1.57% | PASS |
| mem_writes | `oltp_delete_insert` | 43.72ms | 79.46ms | 1.818× | 1.25% | PASS |
| mem_writes | `oltp_write_only` | 21.40ms | 46.08ms | 2.153× | 1.36% | PASS |
| mem_writes | `types_delete_insert` | 25.47ms | 41.95ms | 1.647× | 2.14% | PASS |
| mem_writes | `oltp_read_write` | 69.66ms | 110.42ms | 1.585× | 2.57% | PASS |
| file_reads | `oltp_point_select` | 92.47ms | 51.98ms | 0.562× | 0.78% | PASS |
| file_reads | `oltp_range_select` | 17.98ms | 14.72ms | 0.819× | 2.79% | PASS |
| file_reads | `oltp_sum_range` | 17.36ms | 14.62ms | 0.842× | 2.48% | PASS |
| file_reads | `oltp_order_range` | 3.64ms | 3.39ms | 0.932× | 2.15% | PASS |
| file_reads | `oltp_distinct_range` | 4.62ms | 4.51ms | 0.975× | 1.46% | PASS |
| file_reads | `oltp_index_scan` | 11.03ms | 7.87ms | 0.713× | 1.88% | PASS |
| file_reads | `select_random_points` | 18.54ms | 13.49ms | 0.728× | 2.82% | PASS |
| file_reads | `select_random_ranges` | 10.04ms | 6.29ms | 0.627× | 1.79% | PASS |
| file_reads | `covering_index_scan` | 11.34ms | 6.65ms | 0.587× | 2.19% | PASS |
| file_reads | `groupby_scan` | 32.51ms | 36.50ms | 1.123× | 1.80% | PASS |
| file_reads | `index_join` | 10.05ms | 9.69ms | 0.964× | 2.50% | PASS |
| file_reads | `index_join_scan` | 4.41ms | 4.84ms | 1.099× | 1.73% | PASS |
| file_reads | `types_table_scan` | 1.03s | 1.34s | 1.297× | 0.45% | PASS |
| file_reads | `table_scan` | 1.14s | 1.43s | 1.248× | 0.47% | PASS |
| file_reads | `oltp_read_only` | 206.23ms | 158.58ms | 0.769× | 0.73% | PASS |
| file_writes | `oltp_bulk_insert` | 188.29ms | 267.96ms | 1.423× | 1.21% | PASS |
| file_writes | `oltp_insert` | 21.85ms | 34.21ms | 1.566× | 1.89% | PASS |
| file_writes | `oltp_update_index` | 77.53ms | 130.04ms | 1.677× | 1.48% | PASS |
| file_writes | `oltp_update_non_index` | 57.99ms | 83.39ms | 1.438× | 1.92% | PASS |
| file_writes | `oltp_delete_insert` | 67.82ms | 103.28ms | 1.523× | 1.58% | PASS |
| file_writes | `oltp_write_only` | 44.59ms | 63.67ms | 1.428× | 1.32% | PASS |
| file_writes | `types_delete_insert` | 40.66ms | 51.59ms | 1.269× | 2.08% | PASS |
| file_writes | `oltp_read_write` | 92.83ms | 127.01ms | 1.368× | 1.70% | PASS |
| ac_reads | `oltp_point_select` | 46.04ms | 52.01ms | 1.130× | 1.24% | PASS |
| ac_reads | `oltp_range_select` | 13.15ms | 14.74ms | 1.121× | 1.26% | PASS |
| ac_reads | `oltp_sum_range` | 12.27ms | 14.52ms | 1.184× | 1.58% | PASS |
| ac_reads | `oltp_order_range` | 3.09ms | 3.38ms | 1.095× | 1.74% | PASS |
| ac_reads | `oltp_distinct_range` | 4.06ms | 4.48ms | 1.104× | 0.93% | PASS |
| ac_reads | `oltp_index_scan` | 6.29ms | 7.76ms | 1.234× | 1.12% | PASS |
| ac_reads | `select_random_points` | 13.41ms | 13.48ms | 1.005× | 1.90% | PASS |
| ac_reads | `select_random_ranges` | 5.34ms | 6.29ms | 1.179× | 0.94% | PASS |
| ac_reads | `covering_index_scan` | 6.47ms | 6.64ms | 1.026× | 1.28% | PASS |
| ac_reads | `groupby_scan` | 32.08ms | 36.56ms | 1.140× | 2.25% | PASS |
| ac_reads | `index_join` | 7.46ms | 9.65ms | 1.293× | 1.58% | PASS |
| ac_reads | `index_join_scan` | 3.84ms | 4.85ms | 1.265× | 1.88% | PASS |
| ac_reads | `types_table_scan` | 1.03s | 1.34s | 1.298× | 0.56% | PASS |
| ac_reads | `table_scan` | 1.14s | 1.43s | 1.247× | 0.45% | PASS |
| ac_reads | `oltp_read_only` | 138.60ms | 158.46ms | 1.143× | 0.83% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 20.78ms | 63.41ms | 3.051× | 6.30% | PASS |
| ac_writes | `oltp_insert_ac` | 22.46ms | 78.25ms | 3.483× | 3.96% | PASS |
| ac_writes | `oltp_update_index_ac` | 24.55ms | 91.60ms | 3.731× | 5.21% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 20.73ms | 70.03ms | 3.378× | 3.10% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 23.03ms | 83.17ms | 3.611× | 7.15% | PASS |
| ac_writes | `oltp_write_only_ac` | 23.62ms | 81.76ms | 3.461× | 4.78% | PASS |
| ac_writes | `types_delete_insert_ac` | 19.97ms | 70.88ms | 3.550× | 4.21% | PASS |
| ac_writes | `oltp_read_write_ac` | 27.38ms | 89.69ms | 3.276× | 5.15% | PASS |

</details>

<details>
<summary>textpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 25.69ms | 30.05ms | 1.170× | 1.34% | PASS |
| mem_reads | `oltp_range_select` | 11.57ms | 12.41ms | 1.073× | 1.88% | PASS |
| mem_reads | `oltp_sum_range` | 11.61ms | 12.04ms | 1.037× | 1.55% | PASS |
| mem_reads | `oltp_order_range` | 2.76ms | 2.94ms | 1.067× | 1.17% | PASS |
| mem_reads | `oltp_distinct_range` | 3.56ms | 3.87ms | 1.089× | 2.37% | PASS |
| mem_reads | `oltp_index_scan` | 3.99ms | 5.08ms | 1.273× | 1.26% | PASS |
| mem_reads | `select_random_points` | 16.08ms | 18.68ms | 1.162× | 1.34% | PASS |
| mem_reads | `select_random_ranges` | 3.27ms | 4.42ms | 1.354× | 1.65% | PASS |
| mem_reads | `covering_index_scan` | 3.80ms | 3.71ms | 0.977× | 1.24% | PASS |
| mem_reads | `groupby_scan` | 32.58ms | 33.35ms | 1.024× | 1.25% | PASS |
| mem_reads | `index_join` | 6.59ms | 8.25ms | 1.251× | 1.26% | PASS |
| mem_reads | `index_join_scan` | 4.14ms | 5.02ms | 1.213× | 2.75% | PASS |
| mem_reads | `types_table_scan` | 1.05s | 1.19s | 1.129× | 0.71% | PASS |
| mem_reads | `table_scan` | 1.21s | 1.27s | 1.050× | 0.56% | PASS |
| mem_reads | `oltp_read_only` | 104.71ms | 118.06ms | 1.128× | 0.85% | PASS |
| mem_writes | `oltp_bulk_insert` | 180.88ms | 279.29ms | 1.544× | 0.46% | PASS |
| mem_writes | `oltp_insert` | 18.52ms | 33.31ms | 1.799× | 1.42% | PASS |
| mem_writes | `oltp_update_index` | 61.38ms | 117.60ms | 1.916× | 1.19% | PASS |
| mem_writes | `oltp_update_non_index` | 41.37ms | 75.76ms | 1.831× | 1.05% | PASS |
| mem_writes | `oltp_delete_insert` | 43.28ms | 90.34ms | 2.087× | 0.92% | PASS |
| mem_writes | `oltp_write_only` | 24.22ms | 54.32ms | 2.242× | 1.13% | PASS |
| mem_writes | `types_delete_insert` | 27.07ms | 48.44ms | 1.789× | 0.79% | PASS |
| mem_writes | `oltp_read_write` | 70.15ms | 117.34ms | 1.673× | 1.15% | PASS |
| file_reads | `oltp_point_select` | 55.32ms | 39.94ms | 0.722× | 0.93% | PASS |
| file_reads | `oltp_range_select` | 15.13ms | 13.79ms | 0.912× | 1.37% | PASS |
| file_reads | `oltp_sum_range` | 14.99ms | 13.30ms | 0.887× | 1.63% | PASS |
| file_reads | `oltp_order_range` | 3.24ms | 3.14ms | 0.969× | 1.77% | PASS |
| file_reads | `oltp_distinct_range` | 4.06ms | 4.10ms | 1.009× | 2.13% | PASS |
| file_reads | `oltp_index_scan` | 7.21ms | 6.46ms | 0.896× | 2.18% | PASS |
| file_reads | `select_random_points` | 20.08ms | 20.48ms | 1.020× | 1.39% | PASS |
| file_reads | `select_random_ranges` | 6.52ms | 5.60ms | 0.860× | 1.91% | PASS |
| file_reads | `covering_index_scan` | 7.16ms | 4.99ms | 0.697× | 2.11% | PASS |
| file_reads | `groupby_scan` | 32.95ms | 33.84ms | 1.027× | 0.90% | PASS |
| file_reads | `index_join` | 8.49ms | 9.43ms | 1.110× | 2.64% | PASS |
| file_reads | `index_join_scan` | 4.79ms | 5.48ms | 1.144× | 2.41% | PASS |
| file_reads | `types_table_scan` | 1.04s | 1.18s | 1.131× | 0.37% | PASS |
| file_reads | `table_scan` | 1.22s | 1.28s | 1.056× | 0.40% | PASS |
| file_reads | `oltp_read_only` | 148.36ms | 132.82ms | 0.895× | 0.83% | PASS |
| file_writes | `oltp_bulk_insert` | 254.47ms | 372.22ms | 1.463× | 2.89% | PASS |
| file_writes | `oltp_insert` | 80.58ms | 62.96ms | 0.781× | 1.70% | PASS |
| file_writes | `oltp_update_index` | 222.30ms | 224.98ms | 1.012× | 2.16% | PASS |
| file_writes | `oltp_update_non_index` | 167.61ms | 152.82ms | 0.912× | 1.47% | PASS |
| file_writes | `oltp_delete_insert` | 181.96ms | 179.21ms | 0.985× | 1.09% | PASS |
| file_writes | `oltp_write_only` | 141.07ms | 120.65ms | 0.855× | 1.07% | PASS |
| file_writes | `types_delete_insert` | 102.82ms | 99.81ms | 0.971× | 1.85% | PASS |
| file_writes | `oltp_read_write` | 188.06ms | 184.67ms | 0.982× | 1.92% | PASS |
| ac_reads | `oltp_point_select` | 35.59ms | 40.15ms | 1.128× | 1.37% | PASS |
| ac_reads | `oltp_range_select` | 13.75ms | 13.84ms | 1.007× | 1.10% | PASS |
| ac_reads | `oltp_sum_range` | 13.33ms | 13.27ms | 0.996× | 1.30% | PASS |
| ac_reads | `oltp_order_range` | 3.06ms | 3.12ms | 1.020× | 1.67% | PASS |
| ac_reads | `oltp_distinct_range` | 3.90ms | 4.06ms | 1.041× | 1.64% | PASS |
| ac_reads | `oltp_index_scan` | 5.58ms | 6.61ms | 1.184× | 1.86% | PASS |
| ac_reads | `select_random_points` | 18.82ms | 20.84ms | 1.107× | 1.71% | PASS |
| ac_reads | `select_random_ranges` | 4.75ms | 5.67ms | 1.193× | 2.13% | PASS |
| ac_reads | `covering_index_scan` | 5.63ms | 5.04ms | 0.894× | 2.39% | PASS |
| ac_reads | `groupby_scan` | 33.48ms | 33.85ms | 1.011× | 0.85% | PASS |
| ac_reads | `index_join` | 8.07ms | 9.57ms | 1.186× | 2.58% | PASS |
| ac_reads | `index_join_scan` | 4.72ms | 5.52ms | 1.169× | 1.60% | PASS |
| ac_reads | `types_table_scan` | 1.04s | 1.18s | 1.134× | 0.44% | PASS |
| ac_reads | `table_scan` | 1.20s | 1.27s | 1.057× | 0.37% | PASS |
| ac_reads | `oltp_read_only` | 120.02ms | 132.31ms | 1.102× | 1.00% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 32.53ms | 78.69ms | 2.419× | 4.38% | PASS |
| ac_writes | `oltp_insert_ac` | 37.29ms | 90.38ms | 2.424× | 6.19% | PASS |
| ac_writes | `oltp_update_index_ac` | 37.99ms | 109.61ms | 2.885× | 8.31% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 32.32ms | 87.05ms | 2.693× | 4.28% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 35.56ms | 96.50ms | 2.714× | 4.03% | PASS |
| ac_writes | `oltp_write_only_ac` | 36.01ms | 99.55ms | 2.765× | 6.69% | PASS |
| ac_writes | `types_delete_insert_ac` | 28.34ms | 90.95ms | 3.210× | 5.14% | PASS |
| ac_writes | `oltp_read_write_ac` | 39.38ms | 104.99ms | 2.666× | 6.16% | PASS |

</details>

<details>
<summary>blobpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 25.66ms | 32.31ms | 1.259× | 1.60% | PASS |
| mem_reads | `oltp_range_select` | 11.35ms | 12.38ms | 1.091× | 1.34% | PASS |
| mem_reads | `oltp_sum_range` | 10.99ms | 12.30ms | 1.119× | 1.45% | PASS |
| mem_reads | `oltp_order_range` | 2.57ms | 2.83ms | 1.099× | 0.92% | PASS |
| mem_reads | `oltp_distinct_range` | 3.38ms | 3.69ms | 1.091× | 0.77% | PASS |
| mem_reads | `oltp_index_scan` | 3.87ms | 5.42ms | 1.401× | 1.06% | PASS |
| mem_reads | `select_random_points` | 15.80ms | 19.62ms | 1.242× | 1.49% | PASS |
| mem_reads | `select_random_ranges` | 3.31ms | 4.54ms | 1.374× | 0.97% | PASS |
| mem_reads | `covering_index_scan` | 3.76ms | 4.08ms | 1.085× | 1.72% | PASS |
| mem_reads | `groupby_scan` | 29.52ms | 31.99ms | 1.084× | 0.48% | PASS |
| mem_reads | `index_join` | 5.93ms | 8.62ms | 1.454× | 1.44% | PASS |
| mem_reads | `index_join_scan` | 3.44ms | 5.01ms | 1.455× | 1.38% | PASS |
| mem_reads | `types_table_scan` | 1.00s | 1.15s | 1.145× | 1.71% | PASS |
| mem_reads | `table_scan` | 1.24s | 1.25s | 1.010× | 1.07% | PASS |
| mem_reads | `oltp_read_only` | 106.27ms | 122.22ms | 1.150× | 1.23% | PASS |
| mem_writes | `oltp_bulk_insert` | 205.41ms | 294.05ms | 1.432× | 0.71% | PASS |
| mem_writes | `oltp_insert` | 17.37ms | 34.28ms | 1.973× | 0.72% | PASS |
| mem_writes | `oltp_update_index` | 59.49ms | 120.54ms | 2.026× | 1.46% | PASS |
| mem_writes | `oltp_update_non_index` | 41.32ms | 74.56ms | 1.804× | 0.89% | PASS |
| mem_writes | `oltp_delete_insert` | 41.97ms | 90.98ms | 2.168× | 1.12% | PASS |
| mem_writes | `oltp_write_only` | 23.20ms | 54.05ms | 2.330× | 1.22% | PASS |
| mem_writes | `types_delete_insert` | 27.13ms | 48.20ms | 1.776× | 1.13% | PASS |
| mem_writes | `oltp_read_write` | 72.28ms | 121.96ms | 1.687× | 2.03% | PASS |
| file_reads | `oltp_point_select` | 55.25ms | 42.87ms | 0.776× | 1.15% | PASS |
| file_reads | `oltp_range_select` | 14.71ms | 13.53ms | 0.920× | 1.31% | PASS |
| file_reads | `oltp_sum_range` | 14.37ms | 13.55ms | 0.942× | 1.10% | PASS |
| file_reads | `oltp_order_range` | 3.00ms | 2.99ms | 0.997× | 1.32% | PASS |
| file_reads | `oltp_distinct_range` | 3.83ms | 3.89ms | 1.017× | 1.25% | PASS |
| file_reads | `oltp_index_scan` | 7.33ms | 6.72ms | 0.916× | 1.63% | PASS |
| file_reads | `select_random_points` | 20.23ms | 21.74ms | 1.075× | 1.35% | PASS |
| file_reads | `select_random_ranges` | 6.29ms | 5.66ms | 0.900× | 1.22% | PASS |
| file_reads | `covering_index_scan` | 6.94ms | 5.23ms | 0.754× | 2.16% | PASS |
| file_reads | `groupby_scan` | 30.15ms | 32.26ms | 1.070× | 0.68% | PASS |
| file_reads | `index_join` | 8.14ms | 9.71ms | 1.192× | 1.77% | PASS |
| file_reads | `index_join_scan` | 3.98ms | 5.26ms | 1.323× | 1.90% | PASS |
| file_reads | `types_table_scan` | 1.01s | 1.15s | 1.135× | 1.04% | PASS |
| file_reads | `table_scan` | 1.23s | 1.24s | 1.011× | 1.25% | PASS |
| file_reads | `oltp_read_only` | 151.01ms | 137.41ms | 0.910× | 0.95% | PASS |
| file_writes | `oltp_bulk_insert` | 219.33ms | 313.57ms | 1.430× | 0.87% | PASS |
| file_writes | `oltp_insert` | 24.80ms | 43.62ms | 1.759× | 1.37% | PASS |
| file_writes | `oltp_update_index` | 81.19ms | 142.58ms | 1.756× | 1.09% | PASS |
| file_writes | `oltp_update_non_index` | 58.75ms | 91.11ms | 1.551× | 1.18% | PASS |
| file_writes | `oltp_delete_insert` | 61.37ms | 110.35ms | 1.798× | 1.68% | PASS |
| file_writes | `oltp_write_only` | 39.20ms | 70.29ms | 1.793× | 1.63% | PASS |
| file_writes | `types_delete_insert` | 38.88ms | 59.75ms | 1.537× | 1.79% | PASS |
| file_writes | `oltp_read_write` | 90.61ms | 139.17ms | 1.536× | 1.80% | PASS |
| ac_reads | `oltp_point_select` | 35.45ms | 42.87ms | 1.209× | 1.33% | PASS |
| ac_reads | `oltp_range_select` | 12.56ms | 13.51ms | 1.075× | 1.69% | PASS |
| ac_reads | `oltp_sum_range` | 12.15ms | 13.49ms | 1.110× | 1.49% | PASS |
| ac_reads | `oltp_order_range` | 2.77ms | 2.99ms | 1.079× | 1.66% | PASS |
| ac_reads | `oltp_distinct_range` | 3.58ms | 3.86ms | 1.079× | 0.99% | PASS |
| ac_reads | `oltp_index_scan` | 5.23ms | 6.64ms | 1.270× | 1.53% | PASS |
| ac_reads | `select_random_points` | 17.41ms | 21.10ms | 1.212× | 1.87% | PASS |
| ac_reads | `select_random_ranges` | 4.42ms | 5.63ms | 1.274× | 1.37% | PASS |
| ac_reads | `covering_index_scan` | 5.16ms | 5.21ms | 1.010× | 1.55% | PASS |
| ac_reads | `groupby_scan` | 29.90ms | 32.31ms | 1.081× | 0.95% | PASS |
| ac_reads | `index_join` | 7.10ms | 9.54ms | 1.344× | 1.91% | PASS |
| ac_reads | `index_join_scan` | 3.80ms | 5.19ms | 1.364× | 1.40% | PASS |
| ac_reads | `types_table_scan` | 1.02s | 1.15s | 1.135× | 1.13% | PASS |
| ac_reads | `table_scan` | 1.23s | 1.25s | 1.009× | 1.12% | PASS |
| ac_reads | `oltp_read_only` | 120.67ms | 138.30ms | 1.146× | 1.02% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 17.93ms | 49.88ms | 2.782× | 6.52% | PASS |
| ac_writes | `oltp_insert_ac` | 19.88ms | 67.51ms | 3.396× | 6.88% | PASS |
| ac_writes | `oltp_update_index_ac` | 21.02ms | 75.21ms | 3.578× | 6.01% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 17.24ms | 58.68ms | 3.404× | 6.31% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 18.75ms | 68.33ms | 3.644× | 7.01% | PASS |
| ac_writes | `oltp_write_only_ac` | 19.50ms | 69.05ms | 3.540× | 6.52% | PASS |
| ac_writes | `types_delete_insert_ac` | 16.85ms | 61.50ms | 3.649× | 5.89% | PASS |
| ac_writes | `oltp_read_write_ac` | 22.78ms | 72.93ms | 3.201× | 4.71% | PASS |

</details>

<details>
<summary>compositepk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 27.09ms | 29.47ms | 1.088× | 1.64% | PASS |
| mem_reads | `oltp_range_select` | 16.18ms | 15.75ms | 0.973× | 2.06% | PASS |
| mem_reads | `oltp_sum_range` | 14.24ms | 15.31ms | 1.075× | 2.16% | PASS |
| mem_reads | `oltp_order_range` | 2.98ms | 3.00ms | 1.009× | 1.09% | PASS |
| mem_reads | `oltp_distinct_range` | 3.75ms | 3.78ms | 1.010× | 1.33% | PASS |
| mem_reads | `oltp_index_scan` | 3.78ms | 4.59ms | 1.215× | 2.37% | PASS |
| mem_reads | `select_random_points` | 21.62ms | 23.09ms | 1.068× | 2.27% | PASS |
| mem_reads | `select_random_ranges` | 6.04ms | 6.47ms | 1.071× | 1.52% | PASS |
| mem_reads | `covering_index_scan` | 3.34ms | 3.26ms | 0.975× | 2.68% | PASS |
| mem_reads | `groupby_scan` | 30.21ms | 30.99ms | 1.026× | 1.17% | PASS |
| mem_reads | `index_join` | 6.48ms | 8.03ms | 1.240× | 2.16% | PASS |
| mem_reads | `index_join_scan` | 3.51ms | 4.58ms | 1.307× | 2.32% | PASS |
| mem_reads | `types_table_scan` | 879.27ms | 981.06ms | 1.116× | 0.68% | PASS |
| mem_reads | `table_scan` | 1.04s | 1.06s | 1.029× | 1.08% | PASS |
| mem_reads | `oltp_read_only` | 119.09ms | 124.17ms | 1.043× | 1.60% | PASS |
| mem_writes | `oltp_bulk_insert` | 187.39ms | 265.16ms | 1.415× | 0.73% | PASS |
| mem_writes | `oltp_insert` | 14.81ms | 28.68ms | 1.936× | 1.00% | PASS |
| mem_writes | `oltp_update_index` | 55.34ms | 95.27ms | 1.722× | 1.36% | PASS |
| mem_writes | `oltp_update_non_index` | 42.45ms | 68.36ms | 1.610× | 1.32% | PASS |
| mem_writes | `oltp_delete_insert` | 40.60ms | 78.25ms | 1.927× | 1.33% | PASS |
| mem_writes | `oltp_write_only` | 22.49ms | 49.01ms | 2.179× | 1.71% | PASS |
| mem_writes | `types_delete_insert` | 26.67ms | 43.34ms | 1.625× | 1.83% | PASS |
| mem_writes | `oltp_read_write` | 79.84ms | 117.06ms | 1.466× | 1.84% | PASS |
| file_reads | `oltp_point_select` | 95.23ms | 52.23ms | 0.549× | 1.17% | PASS |
| file_reads | `oltp_range_select` | 23.64ms | 18.20ms | 0.770× | 1.79% | PASS |
| file_reads | `oltp_sum_range` | 21.52ms | 17.70ms | 0.823× | 1.29% | PASS |
| file_reads | `oltp_order_range` | 3.77ms | 3.28ms | 0.870× | 1.30% | PASS |
| file_reads | `oltp_distinct_range` | 4.54ms | 4.11ms | 0.905× | 0.86% | PASS |
| file_reads | `oltp_index_scan` | 10.88ms | 7.29ms | 0.670× | 0.91% | PASS |
| file_reads | `select_random_points` | 28.79ms | 25.65ms | 0.891× | 1.70% | PASS |
| file_reads | `select_random_ranges` | 13.12ms | 8.91ms | 0.679× | 0.99% | PASS |
| file_reads | `covering_index_scan` | 10.65ms | 6.02ms | 0.565× | 1.06% | PASS |
| file_reads | `groupby_scan` | 31.08ms | 32.07ms | 1.032× | 0.81% | PASS |
| file_reads | `index_join` | 10.47ms | 9.99ms | 0.953× | 1.07% | PASS |
| file_reads | `index_join_scan` | 4.32ms | 4.98ms | 1.151× | 2.39% | PASS |
| file_reads | `types_table_scan` | 883.14ms | 989.23ms | 1.120× | 0.62% | PASS |
| file_reads | `table_scan` | 1.04s | 1.07s | 1.023× | 1.43% | PASS |
| file_reads | `oltp_read_only` | 219.62ms | 158.35ms | 0.721× | 1.20% | PASS |
| file_writes | `oltp_bulk_insert` | 238.61ms | 336.26ms | 1.409× | 5.40% | PASS |
| file_writes | `oltp_insert` | 33.66ms | 51.17ms | 1.520× | 7.19% | PASS |
| file_writes | `oltp_update_index` | 167.04ms | 173.72ms | 1.040× | 3.75% | PASS |
| file_writes | `oltp_update_non_index` | 138.78ms | 129.13ms | 0.930× | 3.14% | PASS |
| file_writes | `oltp_delete_insert` | 135.12ms | 145.18ms | 1.074× | 2.82% | PASS |
| file_writes | `oltp_write_only` | 98.65ms | 104.73ms | 1.062× | 3.69% | PASS |
| file_writes | `types_delete_insert` | 88.32ms | 83.21ms | 0.942× | 4.21% | PASS |
| file_writes | `oltp_read_write` | 157.44ms | 173.85ms | 1.104× | 4.06% | PASS |
| ac_reads | `oltp_point_select` | 47.82ms | 52.51ms | 1.098× | 1.07% | PASS |
| ac_reads | `oltp_range_select` | 18.69ms | 18.18ms | 0.972× | 1.36% | PASS |
| ac_reads | `oltp_sum_range` | 16.88ms | 17.74ms | 1.051× | 1.99% | PASS |
| ac_reads | `oltp_order_range` | 3.37ms | 3.30ms | 0.981× | 0.83% | PASS |
| ac_reads | `oltp_distinct_range` | 4.13ms | 4.12ms | 0.997× | 0.92% | PASS |
| ac_reads | `oltp_index_scan` | 6.40ms | 7.31ms | 1.141× | 1.14% | PASS |
| ac_reads | `select_random_points` | 24.01ms | 25.69ms | 1.070× | 2.00% | PASS |
| ac_reads | `select_random_ranges` | 8.44ms | 8.90ms | 1.055× | 1.06% | PASS |
| ac_reads | `covering_index_scan` | 6.01ms | 6.06ms | 1.009× | 0.97% | PASS |
| ac_reads | `groupby_scan` | 30.62ms | 32.02ms | 1.046× | 0.68% | PASS |
| ac_reads | `index_join` | 8.19ms | 10.03ms | 1.224× | 1.62% | PASS |
| ac_reads | `index_join_scan` | 3.85ms | 5.02ms | 1.304× | 2.22% | PASS |
| ac_reads | `types_table_scan` | 882.63ms | 987.90ms | 1.119× | 0.97% | PASS |
| ac_reads | `table_scan` | 1.03s | 1.07s | 1.033× | 1.17% | PASS |
| ac_reads | `oltp_read_only` | 150.08ms | 158.55ms | 1.056× | 1.02% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 18.64ms | 73.41ms | 3.939× | 30.28% | PASS |
| ac_writes | `oltp_insert_ac` | 21.99ms | 78.22ms | 3.558× | 26.59% | PASS |
| ac_writes | `oltp_update_index_ac` | 23.65ms | 87.48ms | 3.700× | 18.28% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 20.62ms | 77.03ms | 3.735× | 27.22% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 28.74ms | 175.81ms | 6.118× | 64.50% | PASS |
| ac_writes | `oltp_write_only_ac` | 20.90ms | 83.49ms | 3.995× | 30.03% | PASS |
| ac_writes | `types_delete_insert_ac` | 19.54ms | 74.56ms | 3.815× | 18.81% | PASS |
| ac_writes | `oltp_read_write_ac` | 26.61ms | 90.28ms | 3.393× | 28.24% | PASS |

</details>

## Version-control latency

Wall time: 1m 55s. Samples per benchmark: 101.

| Benchmark | Median | Ceiling | Ceiling used | MAD | Result |
|---|---:|---:|---:|---:|---|
| `status_clean_many_tables` | 62.06ms | 200.00ms | 31.0% | 0.35% | PASS |
| `status_dirty_many_tables` | 64.42ms | 200.00ms | 32.2% | 0.34% | PASS |
| `diff_regular_working_one_table` | 58.34ms | 150.00ms | 38.9% | 0.39% | PASS |
| `diff_regular_working_many_tables` | 67.99ms | 200.00ms | 34.0% | 0.34% | PASS |
| `diff_stat_working_many_tables` | 68.03ms | 200.00ms | 34.0% | 0.46% | PASS |
| `diff_schema_working_many_tables` | 68.28ms | 200.00ms | 34.1% | 0.33% | PASS |
| `branch_list_many_branches` | 16.23ms | 100.00ms | 16.2% | 2.16% | PASS |
| `branch_create_delete` | 23.88ms | 100.00ms | 23.9% | 7.05% | PASS |
| `checkout_branch_clean` | 97.51ms | 200.00ms | 48.8% | 12.97% | PASS |
| `merge_data_no_conflicts` | 29.77ms | 150.00ms | 19.8% | 3.40% | PASS |
| `merge_schema_no_conflicts` | 16.92ms | 100.00ms | 16.9% | 9.51% | PASS |
| `merge_data_conflicts` | 94.67ms | 250.00ms | 37.9% | 0.28% | PASS |
| `merge_data_conflicts_with_resolve` | 94.88ms | 250.00ms | 38.0% | 0.45% | PASS |

Version-control ceiling result: **PASS**.

## Reproducing

The workload definitions live in `test/sysbench_compare*.sh` and `test/vc_perf_ceiling.sh`. The nightly workflow retains the complete raw samples and generated reports as Actions artifacts for 30 days.
