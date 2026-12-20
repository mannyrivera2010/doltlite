# DoltLite Performance Report

> Nightly result: **PASS**
>
> Generated: 2026-12-20 16:57 UTC
>
> Commit: [`c741ef549a0c986248e405c3eee0625ff3b55613`](https://github.com/dolthub/doltlite/commit/c741ef549a0c986248e405c3eee0625ff3b55613)
>
> Runner: ubuntu26 20261214.36.1
>
> [GitHub Actions run](https://github.com/mannyrivera2010/doltlite/actions/runs/50643403800)

This report compares optimized DoltLite against stock SQLite on the same GitHub-hosted runner. Baseline and candidate execution order alternates on each repetition. Reported timings are medians; MAD is the median absolute deviation and describes run-to-run noise.

## SQL workload summary

| Key shape | Workloads | Samples/workload | Wall time | SQLite median total | DoltLite median total | Ratio | Median paired-ratio MAD | Result |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| int | 69 | 55 | 44m 9s | 6.14s | 7.36s | 1.198× | 1.23% | **PASS** |
| textpk | 69 | 55 | 1h 29m 14s | 9.70s | 11.03s | 1.136× | 1.02% | **PASS** |
| blobpk | 69 | 55 | 1h 29m 39s | 9.15s | 11.64s | 1.272× | 1.57% | **PASS** |
| compositepk | 69 | 55 | 1h 27m 18s | 9.66s | 12.01s | 1.244× | 1.65% | **PASS** |

The absolute ceiling is 2.5× per ordinary workload and 2.0× for a section average. Durable autocommit writes use 10.0× and 5.0× ceilings respectively.

<details>
<summary>int workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 14.67ms | 16.31ms | 1.112× | 1.63% | PASS |
| mem_reads | `oltp_range_select` | 6.13ms | 7.75ms | 1.264× | 3.37% | PASS |
| mem_reads | `oltp_sum_range` | 5.86ms | 7.45ms | 1.270× | 2.21% | PASS |
| mem_reads | `oltp_order_range` | 1.70ms | 1.94ms | 1.142× | 0.57% | PASS |
| mem_reads | `oltp_distinct_range` | 2.35ms | 2.63ms | 1.117× | 0.62% | PASS |
| mem_reads | `oltp_index_scan` | 2.44ms | 3.08ms | 1.263× | 2.88% | PASS |
| mem_reads | `select_random_points` | 7.46ms | 7.35ms | 0.985× | 2.39% | PASS |
| mem_reads | `select_random_ranges` | 1.97ms | 2.32ms | 1.176× | 4.60% | PASS |
| mem_reads | `covering_index_scan` | 2.55ms | 2.55ms | 1.002× | 0.51% | PASS |
| mem_reads | `groupby_scan` | 21.86ms | 23.98ms | 1.097× | 1.13% | PASS |
| mem_reads | `index_join` | 3.90ms | 5.36ms | 1.373× | 0.90% | PASS |
| mem_reads | `index_join_scan` | 2.04ms | 2.78ms | 1.359× | 0.97% | PASS |
| mem_reads | `types_table_scan` | 769.49ms | 878.11ms | 1.141× | 0.16% | PASS |
| mem_reads | `table_scan` | 877.28ms | 967.45ms | 1.103× | 0.48% | PASS |
| mem_reads | `oltp_read_only` | 66.23ms | 77.02ms | 1.163× | 0.25% | PASS |
| mem_writes | `oltp_bulk_insert` | 103.71ms | 142.76ms | 1.377× | 0.35% | PASS |
| mem_writes | `oltp_insert` | 9.36ms | 16.62ms | 1.775× | 0.45% | PASS |
| mem_writes | `oltp_update_index` | 31.59ms | 65.67ms | 2.079× | 0.40% | PASS |
| mem_writes | `oltp_update_non_index` | 19.48ms | 36.02ms | 1.849× | 0.45% | PASS |
| mem_writes | `oltp_delete_insert` | 27.80ms | 47.59ms | 1.711× | 0.53% | PASS |
| mem_writes | `oltp_write_only` | 12.70ms | 27.63ms | 2.176× | 0.41% | PASS |
| mem_writes | `types_delete_insert` | 15.03ms | 26.14ms | 1.739× | 1.87% | PASS |
| mem_writes | `oltp_read_write` | 40.58ms | 65.95ms | 1.625× | 0.46% | PASS |
| file_reads | `oltp_point_select` | 35.98ms | 23.25ms | 0.646× | 1.16% | PASS |
| file_reads | `oltp_range_select` | 8.63ms | 8.60ms | 0.996× | 3.70% | PASS |
| file_reads | `oltp_sum_range` | 8.25ms | 8.39ms | 1.017× | 2.60% | PASS |
| file_reads | `oltp_order_range` | 2.00ms | 2.06ms | 1.029× | 1.45% | PASS |
| file_reads | `oltp_distinct_range` | 2.60ms | 2.71ms | 1.040× | 0.92% | PASS |
| file_reads | `oltp_index_scan` | 4.71ms | 3.86ms | 0.819× | 2.09% | PASS |
| file_reads | `select_random_points` | 10.27ms | 8.69ms | 0.847× | 5.35% | PASS |
| file_reads | `select_random_ranges` | 4.12ms | 3.00ms | 0.728× | 2.21% | PASS |
| file_reads | `covering_index_scan` | 4.74ms | 3.25ms | 0.687× | 0.55% | PASS |
| file_reads | `groupby_scan` | 22.62ms | 24.04ms | 1.063× | 1.24% | PASS |
| file_reads | `index_join` | 5.62ms | 6.29ms | 1.120× | 1.13% | PASS |
| file_reads | `index_join_scan` | 2.58ms | 3.68ms | 1.426× | 2.27% | PASS |
| file_reads | `types_table_scan` | 771.72ms | 889.88ms | 1.153× | 0.21% | PASS |
| file_reads | `table_scan` | 875.64ms | 968.46ms | 1.106× | 0.39% | PASS |
| file_reads | `oltp_read_only` | 99.18ms | 87.79ms | 0.885× | 0.77% | PASS |
| file_writes | `oltp_bulk_insert` | 111.42ms | 156.35ms | 1.403× | 0.58% | PASS |
| file_writes | `oltp_insert` | 12.61ms | 20.10ms | 1.595× | 1.03% | PASS |
| file_writes | `oltp_update_index` | 46.30ms | 84.18ms | 1.818× | 1.23% | PASS |
| file_writes | `oltp_update_non_index` | 32.49ms | 51.06ms | 1.572× | 1.31% | PASS |
| file_writes | `oltp_delete_insert` | 40.18ms | 64.11ms | 1.596× | 1.26% | PASS |
| file_writes | `oltp_write_only` | 25.11ms | 38.17ms | 1.520× | 1.83% | PASS |
| file_writes | `types_delete_insert` | 23.83ms | 30.83ms | 1.294× | 1.71% | PASS |
| file_writes | `oltp_read_write` | 54.55ms | 77.53ms | 1.421× | 1.11% | PASS |
| ac_reads | `oltp_point_select` | 22.95ms | 24.25ms | 1.057× | 1.06% | PASS |
| ac_reads | `oltp_range_select` | 8.13ms | 9.08ms | 1.117× | 2.67% | PASS |
| ac_reads | `oltp_sum_range` | 7.98ms | 8.92ms | 1.118× | 1.61% | PASS |
| ac_reads | `oltp_order_range` | 2.05ms | 2.14ms | 1.044× | 1.36% | PASS |
| ac_reads | `oltp_distinct_range` | 2.72ms | 2.82ms | 1.036× | 0.84% | PASS |
| ac_reads | `oltp_index_scan` | 3.61ms | 4.18ms | 1.158× | 2.50% | PASS |
| ac_reads | `select_random_points` | 10.30ms | 9.66ms | 0.938× | 2.25% | PASS |
| ac_reads | `select_random_ranges` | 3.23ms | 3.23ms | 0.998× | 2.14% | PASS |
| ac_reads | `covering_index_scan` | 3.33ms | 3.35ms | 1.008× | 1.14% | PASS |
| ac_reads | `groupby_scan` | 22.66ms | 23.87ms | 1.053× | 0.78% | PASS |
| ac_reads | `index_join` | 4.93ms | 6.25ms | 1.267× | 0.93% | PASS |
| ac_reads | `index_join_scan` | 2.54ms | 3.71ms | 1.459× | 2.59% | PASS |
| ac_reads | `types_table_scan` | 771.10ms | 889.90ms | 1.154× | 0.17% | PASS |
| ac_reads | `table_scan` | 876.48ms | 968.94ms | 1.105× | 0.42% | PASS |
| ac_reads | `oltp_read_only` | 76.22ms | 86.94ms | 1.141× | 0.68% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 8.46ms | 29.97ms | 3.544× | 5.62% | PASS |
| ac_writes | `oltp_insert_ac` | 9.44ms | 39.67ms | 4.201× | 3.40% | PASS |
| ac_writes | `oltp_update_index_ac` | 10.12ms | 47.60ms | 4.702× | 3.20% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 8.69ms | 34.71ms | 3.993× | 5.86% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 9.32ms | 42.04ms | 4.512× | 4.71% | PASS |
| ac_writes | `oltp_write_only_ac` | 9.48ms | 40.60ms | 4.283× | 5.46% | PASS |
| ac_writes | `types_delete_insert_ac` | 8.40ms | 35.42ms | 4.217× | 6.04% | PASS |
| ac_writes | `oltp_read_write_ac` | 11.51ms | 46.19ms | 4.013× | 5.34% | PASS |

</details>

<details>
<summary>textpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 25.99ms | 30.35ms | 1.167× | 0.68% | PASS |
| mem_reads | `oltp_range_select` | 12.08ms | 12.48ms | 1.033× | 1.02% | PASS |
| mem_reads | `oltp_sum_range` | 11.71ms | 11.97ms | 1.022× | 1.00% | PASS |
| mem_reads | `oltp_order_range` | 2.75ms | 2.92ms | 1.060× | 0.73% | PASS |
| mem_reads | `oltp_distinct_range` | 3.59ms | 3.83ms | 1.067× | 0.48% | PASS |
| mem_reads | `oltp_index_scan` | 4.02ms | 5.24ms | 1.301× | 0.93% | PASS |
| mem_reads | `select_random_points` | 16.61ms | 19.22ms | 1.157× | 0.89% | PASS |
| mem_reads | `select_random_ranges` | 3.35ms | 4.51ms | 1.347× | 0.82% | PASS |
| mem_reads | `covering_index_scan` | 3.74ms | 3.80ms | 1.018× | 1.58% | PASS |
| mem_reads | `groupby_scan` | 32.55ms | 32.75ms | 1.006× | 0.45% | PASS |
| mem_reads | `index_join` | 6.46ms | 8.37ms | 1.296× | 1.83% | PASS |
| mem_reads | `index_join_scan` | 4.19ms | 5.03ms | 1.201× | 0.76% | PASS |
| mem_reads | `types_table_scan` | 1.03s | 1.15s | 1.112× | 0.63% | PASS |
| mem_reads | `table_scan` | 1.22s | 1.26s | 1.028× | 1.12% | PASS |
| mem_reads | `oltp_read_only` | 104.28ms | 116.47ms | 1.117× | 0.75% | PASS |
| mem_writes | `oltp_bulk_insert` | 176.25ms | 274.28ms | 1.556× | 0.41% | PASS |
| mem_writes | `oltp_insert` | 18.21ms | 33.43ms | 1.835× | 0.86% | PASS |
| mem_writes | `oltp_update_index` | 62.25ms | 123.04ms | 1.976× | 0.62% | PASS |
| mem_writes | `oltp_update_non_index` | 41.32ms | 76.30ms | 1.847× | 0.70% | PASS |
| mem_writes | `oltp_delete_insert` | 43.06ms | 90.86ms | 2.110× | 0.91% | PASS |
| mem_writes | `oltp_write_only` | 23.92ms | 53.55ms | 2.239× | 0.86% | PASS |
| mem_writes | `types_delete_insert` | 26.76ms | 48.04ms | 1.795× | 0.89% | PASS |
| mem_writes | `oltp_read_write` | 71.73ms | 119.02ms | 1.659× | 1.30% | PASS |
| file_reads | `oltp_point_select` | 54.13ms | 39.38ms | 0.728× | 0.88% | PASS |
| file_reads | `oltp_range_select` | 15.38ms | 13.56ms | 0.882× | 0.82% | PASS |
| file_reads | `oltp_sum_range` | 14.99ms | 13.06ms | 0.871× | 1.08% | PASS |
| file_reads | `oltp_order_range` | 3.17ms | 3.06ms | 0.964× | 1.08% | PASS |
| file_reads | `oltp_distinct_range` | 4.03ms | 4.00ms | 0.992× | 0.94% | PASS |
| file_reads | `oltp_index_scan` | 7.21ms | 6.45ms | 0.895× | 1.87% | PASS |
| file_reads | `select_random_points` | 19.79ms | 20.31ms | 1.026× | 1.06% | PASS |
| file_reads | `select_random_ranges` | 6.45ms | 5.51ms | 0.855× | 1.22% | PASS |
| file_reads | `covering_index_scan` | 7.43ms | 5.02ms | 0.675× | 2.22% | PASS |
| file_reads | `groupby_scan` | 32.89ms | 32.91ms | 1.001× | 0.71% | PASS |
| file_reads | `index_join` | 8.58ms | 9.45ms | 1.101× | 2.37% | PASS |
| file_reads | `index_join_scan` | 4.80ms | 5.49ms | 1.142× | 1.47% | PASS |
| file_reads | `types_table_scan` | 1.04s | 1.16s | 1.117× | 0.79% | PASS |
| file_reads | `table_scan` | 1.27s | 1.27s | 1.006× | 2.86% | PASS |
| file_reads | `oltp_read_only` | 150.06ms | 131.59ms | 0.877× | 0.67% | PASS |
| file_writes | `oltp_bulk_insert` | 248.01ms | 364.36ms | 1.469× | 2.94% | PASS |
| file_writes | `oltp_insert` | 80.32ms | 62.47ms | 0.778× | 5.67% | PASS |
| file_writes | `oltp_update_index` | 222.55ms | 223.84ms | 1.006× | 1.88% | PASS |
| file_writes | `oltp_update_non_index` | 167.65ms | 152.72ms | 0.911× | 3.93% | PASS |
| file_writes | `oltp_delete_insert` | 181.54ms | 178.86ms | 0.985× | 3.33% | PASS |
| file_writes | `oltp_write_only` | 141.34ms | 120.02ms | 0.849× | 1.42% | PASS |
| file_writes | `types_delete_insert` | 102.15ms | 100.39ms | 0.983× | 6.97% | PASS |
| file_writes | `oltp_read_write` | 189.58ms | 183.41ms | 0.967× | 3.31% | PASS |
| ac_reads | `oltp_point_select` | 35.48ms | 39.61ms | 1.116× | 0.83% | PASS |
| ac_reads | `oltp_range_select` | 13.72ms | 13.62ms | 0.993× | 0.99% | PASS |
| ac_reads | `oltp_sum_range` | 13.27ms | 13.09ms | 0.987× | 0.74% | PASS |
| ac_reads | `oltp_order_range` | 3.01ms | 3.07ms | 1.018× | 0.89% | PASS |
| ac_reads | `oltp_distinct_range` | 3.87ms | 4.00ms | 1.034× | 0.83% | PASS |
| ac_reads | `oltp_index_scan` | 5.59ms | 6.51ms | 1.165× | 1.41% | PASS |
| ac_reads | `select_random_points` | 18.50ms | 20.48ms | 1.107× | 0.75% | PASS |
| ac_reads | `select_random_ranges` | 4.64ms | 5.53ms | 1.193× | 0.76% | PASS |
| ac_reads | `covering_index_scan` | 5.73ms | 5.03ms | 0.878× | 1.34% | PASS |
| ac_reads | `groupby_scan` | 33.04ms | 32.95ms | 0.997× | 0.32% | PASS |
| ac_reads | `index_join` | 8.12ms | 9.61ms | 1.183× | 1.06% | PASS |
| ac_reads | `index_join_scan` | 4.70ms | 5.46ms | 1.162× | 1.02% | PASS |
| ac_reads | `types_table_scan` | 1.03s | 1.15s | 1.122× | 0.31% | PASS |
| ac_reads | `table_scan` | 1.22s | 1.26s | 1.037× | 1.31% | PASS |
| ac_reads | `oltp_read_only` | 120.27ms | 130.92ms | 1.088× | 1.14% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 31.60ms | 75.93ms | 2.403× | 4.71% | PASS |
| ac_writes | `oltp_insert_ac` | 36.53ms | 87.89ms | 2.406× | 6.91% | PASS |
| ac_writes | `oltp_update_index_ac` | 37.36ms | 102.54ms | 2.744× | 3.33% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 31.39ms | 84.84ms | 2.702× | 5.41% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 35.03ms | 96.55ms | 2.756× | 6.40% | PASS |
| ac_writes | `oltp_write_only_ac` | 35.13ms | 93.61ms | 2.664× | 5.70% | PASS |
| ac_writes | `types_delete_insert_ac` | 27.83ms | 88.28ms | 3.172× | 5.72% | PASS |
| ac_writes | `oltp_read_write_ac` | 39.18ms | 101.40ms | 2.588× | 6.26% | PASS |

</details>

<details>
<summary>blobpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 28.47ms | 37.02ms | 1.300× | 1.04% | PASS |
| mem_reads | `oltp_range_select` | 11.95ms | 13.82ms | 1.157× | 1.62% | PASS |
| mem_reads | `oltp_sum_range` | 10.61ms | 13.58ms | 1.281× | 1.15% | PASS |
| mem_reads | `oltp_order_range` | 2.75ms | 3.14ms | 1.143× | 0.86% | PASS |
| mem_reads | `oltp_distinct_range` | 3.73ms | 4.26ms | 1.143× | 1.13% | PASS |
| mem_reads | `oltp_index_scan` | 4.14ms | 5.88ms | 1.421× | 1.10% | PASS |
| mem_reads | `select_random_points` | 16.15ms | 20.27ms | 1.255× | 1.64% | PASS |
| mem_reads | `select_random_ranges` | 3.47ms | 5.12ms | 1.476× | 1.45% | PASS |
| mem_reads | `covering_index_scan` | 4.29ms | 4.29ms | 0.999× | 1.23% | PASS |
| mem_reads | `groupby_scan` | 31.96ms | 35.44ms | 1.109× | 2.14% | PASS |
| mem_reads | `index_join` | 6.67ms | 8.67ms | 1.301× | 0.88% | PASS |
| mem_reads | `index_join_scan` | 3.56ms | 5.18ms | 1.454× | 3.03% | PASS |
| mem_reads | `types_table_scan` | 1.04s | 1.27s | 1.218× | 0.44% | PASS |
| mem_reads | `table_scan` | 1.15s | 1.34s | 1.162× | 0.56% | PASS |
| mem_reads | `oltp_read_only` | 115.88ms | 135.50ms | 1.169× | 0.92% | PASS |
| mem_writes | `oltp_bulk_insert` | 238.74ms | 356.15ms | 1.492× | 0.91% | PASS |
| mem_writes | `oltp_insert` | 19.40ms | 40.05ms | 2.064× | 0.56% | PASS |
| mem_writes | `oltp_update_index` | 65.49ms | 131.26ms | 2.004× | 0.73% | PASS |
| mem_writes | `oltp_update_non_index` | 46.70ms | 85.67ms | 1.835× | 0.90% | PASS |
| mem_writes | `oltp_delete_insert` | 46.83ms | 103.98ms | 2.220× | 0.86% | PASS |
| mem_writes | `oltp_write_only` | 26.62ms | 62.91ms | 2.364× | 0.97% | PASS |
| mem_writes | `types_delete_insert` | 31.25ms | 55.59ms | 1.779× | 1.00% | PASS |
| mem_writes | `oltp_read_write` | 80.24ms | 139.79ms | 1.742× | 1.00% | PASS |
| file_reads | `oltp_point_select` | 98.08ms | 61.37ms | 0.626× | 1.17% | PASS |
| file_reads | `oltp_range_select` | 20.41ms | 16.62ms | 0.815× | 2.93% | PASS |
| file_reads | `oltp_sum_range` | 18.99ms | 16.42ms | 0.865× | 2.55% | PASS |
| file_reads | `oltp_order_range` | 3.78ms | 3.54ms | 0.936× | 3.77% | PASS |
| file_reads | `oltp_distinct_range` | 4.92ms | 4.66ms | 0.947× | 2.10% | PASS |
| file_reads | `oltp_index_scan` | 11.54ms | 8.86ms | 0.768× | 2.66% | PASS |
| file_reads | `select_random_points` | 25.70ms | 23.85ms | 0.928× | 2.39% | PASS |
| file_reads | `select_random_ranges` | 10.70ms | 7.69ms | 0.718× | 2.07% | PASS |
| file_reads | `covering_index_scan` | 12.02ms | 7.08ms | 0.589× | 3.36% | PASS |
| file_reads | `groupby_scan` | 33.89ms | 36.05ms | 1.064× | 2.52% | PASS |
| file_reads | `index_join` | 10.80ms | 11.04ms | 1.022× | 3.46% | PASS |
| file_reads | `index_join_scan` | 5.05ms | 5.88ms | 1.164× | 2.08% | PASS |
| file_reads | `types_table_scan` | 1.05s | 1.27s | 1.212× | 0.61% | PASS |
| file_reads | `table_scan` | 1.16s | 1.34s | 1.149× | 0.56% | PASS |
| file_reads | `oltp_read_only` | 217.85ms | 172.32ms | 0.791× | 1.01% | PASS |
| file_writes | `oltp_bulk_insert` | 253.21ms | 383.60ms | 1.515× | 1.01% | PASS |
| file_writes | `oltp_insert` | 31.21ms | 53.23ms | 1.706× | 1.57% | PASS |
| file_writes | `oltp_update_index` | 101.16ms | 168.06ms | 1.661× | 1.22% | PASS |
| file_writes | `oltp_update_non_index` | 77.46ms | 112.08ms | 1.447× | 1.34% | PASS |
| file_writes | `oltp_delete_insert` | 78.82ms | 133.37ms | 1.692× | 1.17% | PASS |
| file_writes | `oltp_write_only` | 54.85ms | 87.67ms | 1.598× | 1.50% | PASS |
| file_writes | `types_delete_insert` | 53.05ms | 76.00ms | 1.433× | 2.10% | PASS |
| file_writes | `oltp_read_write` | 114.40ms | 165.11ms | 1.443× | 1.67% | PASS |
| ac_reads | `oltp_point_select` | 53.58ms | 62.13ms | 1.160× | 1.13% | PASS |
| ac_reads | `oltp_range_select` | 15.83ms | 16.42ms | 1.037× | 1.26% | PASS |
| ac_reads | `oltp_sum_range` | 14.04ms | 16.44ms | 1.170× | 2.01% | PASS |
| ac_reads | `oltp_order_range` | 3.32ms | 3.48ms | 1.050× | 1.86% | PASS |
| ac_reads | `oltp_distinct_range` | 4.28ms | 4.59ms | 1.073× | 0.91% | PASS |
| ac_reads | `oltp_index_scan` | 6.92ms | 8.86ms | 1.279× | 1.63% | PASS |
| ac_reads | `select_random_points` | 20.19ms | 23.81ms | 1.179× | 2.00% | PASS |
| ac_reads | `select_random_ranges` | 6.30ms | 7.64ms | 1.213× | 1.64% | PASS |
| ac_reads | `covering_index_scan` | 6.99ms | 7.09ms | 1.013× | 2.94% | PASS |
| ac_reads | `groupby_scan` | 33.15ms | 37.01ms | 1.117× | 2.20% | PASS |
| ac_reads | `index_join` | 8.36ms | 11.04ms | 1.321× | 2.34% | PASS |
| ac_reads | `index_join_scan` | 4.58ms | 6.04ms | 1.318× | 2.87% | PASS |
| ac_reads | `types_table_scan` | 1.04s | 1.27s | 1.213× | 0.69% | PASS |
| ac_reads | `table_scan` | 1.16s | 1.33s | 1.150× | 0.33% | PASS |
| ac_reads | `oltp_read_only` | 150.42ms | 171.59ms | 1.141× | 0.94% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 20.20ms | 60.48ms | 2.994× | 4.08% | PASS |
| ac_writes | `oltp_insert_ac` | 22.27ms | 80.39ms | 3.609× | 3.83% | PASS |
| ac_writes | `oltp_update_index_ac` | 24.73ms | 92.33ms | 3.734× | 4.33% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 21.64ms | 72.91ms | 3.369× | 6.13% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 22.61ms | 83.38ms | 3.688× | 6.47% | PASS |
| ac_writes | `oltp_write_only_ac` | 22.54ms | 82.64ms | 3.667× | 4.43% | PASS |
| ac_writes | `types_delete_insert_ac` | 20.61ms | 73.38ms | 3.561× | 6.65% | PASS |
| ac_writes | `oltp_read_write_ac` | 27.91ms | 90.99ms | 3.260× | 4.56% | PASS |

</details>

<details>
<summary>compositepk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 33.41ms | 40.19ms | 1.203× | 1.27% | PASS |
| mem_reads | `oltp_range_select` | 19.91ms | 21.47ms | 1.078× | 2.72% | PASS |
| mem_reads | `oltp_sum_range` | 18.00ms | 21.17ms | 1.176× | 1.78% | PASS |
| mem_reads | `oltp_order_range` | 3.69ms | 3.94ms | 1.066× | 1.27% | PASS |
| mem_reads | `oltp_distinct_range` | 4.73ms | 5.09ms | 1.076× | 1.03% | PASS |
| mem_reads | `oltp_index_scan` | 4.62ms | 6.19ms | 1.341× | 1.72% | PASS |
| mem_reads | `select_random_points` | 26.58ms | 31.21ms | 1.174× | 2.86% | PASS |
| mem_reads | `select_random_ranges` | 7.68ms | 8.94ms | 1.163× | 1.44% | PASS |
| mem_reads | `covering_index_scan` | 4.16ms | 4.33ms | 1.041× | 2.36% | PASS |
| mem_reads | `groupby_scan` | 37.87ms | 40.71ms | 1.075× | 1.91% | PASS |
| mem_reads | `index_join` | 8.15ms | 10.80ms | 1.325× | 2.31% | PASS |
| mem_reads | `index_join_scan` | 4.12ms | 5.54ms | 1.344× | 3.15% | PASS |
| mem_reads | `types_table_scan` | 1.05s | 1.30s | 1.237× | 0.83% | PASS |
| mem_reads | `table_scan` | 1.21s | 1.36s | 1.125× | 1.90% | PASS |
| mem_reads | `oltp_read_only` | 154.09ms | 173.79ms | 1.128× | 1.77% | PASS |
| mem_writes | `oltp_bulk_insert` | 245.00ms | 361.95ms | 1.477× | 1.02% | PASS |
| mem_writes | `oltp_insert` | 18.91ms | 37.67ms | 1.992× | 0.95% | PASS |
| mem_writes | `oltp_update_index` | 68.21ms | 121.89ms | 1.787× | 1.06% | PASS |
| mem_writes | `oltp_update_non_index` | 51.26ms | 87.16ms | 1.700× | 1.54% | PASS |
| mem_writes | `oltp_delete_insert` | 49.86ms | 100.90ms | 2.024× | 1.23% | PASS |
| mem_writes | `oltp_write_only` | 27.11ms | 61.36ms | 2.263× | 1.17% | PASS |
| mem_writes | `types_delete_insert` | 33.27ms | 56.92ms | 1.711× | 1.40% | PASS |
| mem_writes | `oltp_read_write` | 104.03ms | 160.43ms | 1.542× | 1.65% | PASS |
| file_reads | `oltp_point_select` | 103.45ms | 64.86ms | 0.627× | 1.16% | PASS |
| file_reads | `oltp_range_select` | 27.13ms | 24.32ms | 0.896× | 1.89% | PASS |
| file_reads | `oltp_sum_range` | 25.54ms | 24.08ms | 0.943× | 1.51% | PASS |
| file_reads | `oltp_order_range` | 4.54ms | 4.30ms | 0.949× | 1.64% | PASS |
| file_reads | `oltp_distinct_range` | 5.65ms | 5.46ms | 0.965× | 1.61% | PASS |
| file_reads | `oltp_index_scan` | 11.73ms | 8.84ms | 0.754× | 1.22% | PASS |
| file_reads | `select_random_points` | 35.98ms | 35.16ms | 0.977× | 1.85% | PASS |
| file_reads | `select_random_ranges` | 15.33ms | 11.71ms | 0.764× | 1.46% | PASS |
| file_reads | `covering_index_scan` | 11.14ms | 7.01ms | 0.629× | 1.46% | PASS |
| file_reads | `groupby_scan` | 38.97ms | 42.25ms | 1.084× | 1.72% | PASS |
| file_reads | `index_join` | 12.24ms | 12.79ms | 1.044× | 2.21% | PASS |
| file_reads | `index_join_scan` | 5.17ms | 5.90ms | 1.142× | 2.60% | PASS |
| file_reads | `types_table_scan` | 1.07s | 1.30s | 1.219× | 1.10% | PASS |
| file_reads | `table_scan` | 1.22s | 1.35s | 1.109× | 2.27% | PASS |
| file_reads | `oltp_read_only` | 258.52ms | 211.12ms | 0.817× | 0.89% | PASS |
| file_writes | `oltp_bulk_insert` | 258.33ms | 384.62ms | 1.489× | 0.73% | PASS |
| file_writes | `oltp_insert` | 25.91ms | 47.73ms | 1.842× | 1.71% | PASS |
| file_writes | `oltp_update_index` | 97.82ms | 150.56ms | 1.539× | 1.34% | PASS |
| file_writes | `oltp_update_non_index` | 77.93ms | 108.70ms | 1.395× | 1.60% | PASS |
| file_writes | `oltp_delete_insert` | 78.09ms | 125.59ms | 1.608× | 1.58% | PASS |
| file_writes | `oltp_write_only` | 51.21ms | 81.90ms | 1.599× | 1.77% | PASS |
| file_writes | `types_delete_insert` | 50.41ms | 71.45ms | 1.418× | 1.62% | PASS |
| file_writes | `oltp_read_write` | 130.53ms | 180.94ms | 1.386× | 1.59% | PASS |
| ac_reads | `oltp_point_select` | 56.27ms | 64.40ms | 1.144× | 1.21% | PASS |
| ac_reads | `oltp_range_select` | 22.53ms | 24.19ms | 1.073× | 1.82% | PASS |
| ac_reads | `oltp_sum_range` | 20.72ms | 23.97ms | 1.157× | 1.33% | PASS |
| ac_reads | `oltp_order_range` | 4.11ms | 4.30ms | 1.048× | 1.65% | PASS |
| ac_reads | `oltp_distinct_range` | 5.14ms | 5.45ms | 1.059× | 1.19% | PASS |
| ac_reads | `oltp_index_scan` | 7.18ms | 8.92ms | 1.243× | 1.72% | PASS |
| ac_reads | `select_random_points` | 30.10ms | 35.05ms | 1.164× | 1.81% | PASS |
| ac_reads | `select_random_ranges` | 10.33ms | 11.69ms | 1.132× | 1.36% | PASS |
| ac_reads | `covering_index_scan` | 6.78ms | 7.06ms | 1.041× | 2.06% | PASS |
| ac_reads | `groupby_scan` | 38.41ms | 42.67ms | 1.111× | 1.36% | PASS |
| ac_reads | `index_join` | 9.93ms | 12.72ms | 1.281× | 1.68% | PASS |
| ac_reads | `index_join_scan` | 4.70ms | 6.07ms | 1.292× | 3.20% | PASS |
| ac_reads | `types_table_scan` | 1.06s | 1.30s | 1.225× | 0.97% | PASS |
| ac_reads | `table_scan` | 1.21s | 1.35s | 1.114× | 1.88% | PASS |
| ac_reads | `oltp_read_only` | 190.54ms | 211.37ms | 1.109× | 1.40% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 20.52ms | 58.61ms | 2.856× | 6.10% | PASS |
| ac_writes | `oltp_insert_ac` | 21.60ms | 78.93ms | 3.653× | 4.84% | PASS |
| ac_writes | `oltp_update_index_ac` | 24.05ms | 92.09ms | 3.828× | 7.42% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 21.32ms | 70.79ms | 3.320× | 5.56% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 21.21ms | 80.75ms | 3.807× | 5.28% | PASS |
| ac_writes | `oltp_write_only_ac` | 22.00ms | 79.44ms | 3.612× | 2.68% | PASS |
| ac_writes | `types_delete_insert_ac` | 19.82ms | 73.31ms | 3.699× | 5.27% | PASS |
| ac_writes | `oltp_read_write_ac` | 29.48ms | 90.05ms | 3.055× | 4.38% | PASS |

</details>

## Version-control latency

Wall time: 1m 17s. Samples per benchmark: 101.

| Benchmark | Median | Ceiling | Ceiling used | MAD | Result |
|---|---:|---:|---:|---:|---|
| `status_clean_many_tables` | 45.58ms | 200.00ms | 22.8% | 0.88% | PASS |
| `status_dirty_many_tables` | 47.74ms | 200.00ms | 23.9% | 0.60% | PASS |
| `diff_regular_working_one_table` | 43.05ms | 150.00ms | 28.7% | 0.57% | PASS |
| `diff_regular_working_many_tables` | 51.05ms | 200.00ms | 25.5% | 0.46% | PASS |
| `diff_stat_working_many_tables` | 50.91ms | 200.00ms | 25.5% | 0.52% | PASS |
| `diff_schema_working_many_tables` | 51.23ms | 200.00ms | 25.6% | 0.65% | PASS |
| `branch_list_many_branches` | 12.37ms | 100.00ms | 12.4% | 0.69% | PASS |
| `branch_create_delete` | 13.48ms | 100.00ms | 13.5% | 0.65% | PASS |
| `checkout_branch_clean` | 31.54ms | 200.00ms | 15.8% | 0.63% | PASS |
| `merge_data_no_conflicts` | 15.96ms | 150.00ms | 10.6% | 0.60% | PASS |
| `merge_schema_no_conflicts` | 11.86ms | 100.00ms | 11.9% | 0.76% | PASS |
| `merge_data_conflicts` | 56.33ms | 250.00ms | 22.5% | 0.37% | PASS |
| `merge_data_conflicts_with_resolve` | 56.31ms | 250.00ms | 22.5% | 0.34% | PASS |

Version-control ceiling result: **PASS**.

## Reproducing

The workload definitions live in `test/sysbench_compare*.sh` and `test/vc_perf_ceiling.sh`. The nightly workflow retains the complete raw samples and generated reports as Actions artifacts for 30 days.
