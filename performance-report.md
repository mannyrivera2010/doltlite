# DoltLite Performance Report

> Nightly result: **PASS**
>
> Generated: 2026-11-29 19:46 UTC
>
> Commit: [`c741ef549a0c986248e405c3eee0625ff3b55613`](https://github.com/dolthub/doltlite/commit/c741ef549a0c986248e405c3eee0625ff3b55613)
>
> Runner: ubuntu26 20261122.9.1
>
> [GitHub Actions run](https://github.com/mannyrivera2010/doltlite/actions/runs/46293415310)

This report compares optimized DoltLite against stock SQLite on the same GitHub-hosted runner. Baseline and candidate execution order alternates on each repetition. Reported timings are medians; MAD is the median absolute deviation and describes run-to-run noise.

## SQL workload summary

| Key shape | Workloads | Samples/workload | Wall time | SQLite median total | DoltLite median total | Ratio | Median paired-ratio MAD | Result |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| int | 69 | 55 | 1h 13m 8s | 8.95s | 11.54s | 1.290× | 1.65% | **PASS** |
| textpk | 69 | 55 | 1h 35m 48s | 10.86s | 12.08s | 1.112× | 2.18% | **PASS** |
| blobpk | 69 | 55 | 1h 27m 20s | 9.64s | 10.42s | 1.080× | 1.74% | **PASS** |
| compositepk | 69 | 55 | 1h 19m 26s | 8.67s | 9.99s | 1.152× | 1.45% | **PASS** |

The absolute ceiling is 2.5× per ordinary workload and 2.0× for a section average. Durable autocommit writes use 10.0× and 5.0× ceilings respectively.

<details>
<summary>int workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 25.63ms | 29.49ms | 1.151× | 1.89% | PASS |
| mem_reads | `oltp_range_select` | 11.16ms | 12.47ms | 1.118× | 1.31% | PASS |
| mem_reads | `oltp_sum_range` | 10.32ms | 12.22ms | 1.184× | 1.57% | PASS |
| mem_reads | `oltp_order_range` | 2.77ms | 3.08ms | 1.112× | 0.96% | PASS |
| mem_reads | `oltp_distinct_range` | 3.74ms | 4.20ms | 1.125× | 0.74% | PASS |
| mem_reads | `oltp_index_scan` | 4.10ms | 5.35ms | 1.303× | 1.76% | PASS |
| mem_reads | `select_random_points` | 11.08ms | 11.20ms | 1.011× | 6.48% | PASS |
| mem_reads | `select_random_ranges` | 3.01ms | 3.92ms | 1.301× | 3.04% | PASS |
| mem_reads | `covering_index_scan` | 4.16ms | 4.11ms | 0.987× | 1.49% | PASS |
| mem_reads | `groupby_scan` | 31.18ms | 35.75ms | 1.147× | 2.07% | PASS |
| mem_reads | `index_join` | 6.01ms | 7.82ms | 1.300× | 1.78% | PASS |
| mem_reads | `index_join_scan` | 3.38ms | 4.42ms | 1.309× | 3.00% | PASS |
| mem_reads | `types_table_scan` | 1.03s | 1.31s | 1.264× | 0.35% | PASS |
| mem_reads | `table_scan` | 1.14s | 1.43s | 1.256× | 0.50% | PASS |
| mem_reads | `oltp_read_only` | 106.03ms | 124.53ms | 1.175× | 1.28% | PASS |
| mem_writes | `oltp_bulk_insert` | 180.57ms | 252.69ms | 1.399× | 1.05% | PASS |
| mem_writes | `oltp_insert` | 15.27ms | 28.22ms | 1.848× | 0.89% | PASS |
| mem_writes | `oltp_update_index` | 51.56ms | 106.50ms | 2.065× | 1.69% | PASS |
| mem_writes | `oltp_update_non_index` | 36.47ms | 62.76ms | 1.721× | 1.21% | PASS |
| mem_writes | `oltp_delete_insert` | 45.34ms | 81.28ms | 1.793× | 0.91% | PASS |
| mem_writes | `oltp_write_only` | 22.81ms | 47.72ms | 2.092× | 1.29% | PASS |
| mem_writes | `types_delete_insert` | 26.25ms | 42.92ms | 1.635× | 1.22% | PASS |
| mem_writes | `oltp_read_write` | 70.27ms | 111.96ms | 1.593× | 1.86% | PASS |
| file_reads | `oltp_point_select` | 94.49ms | 52.86ms | 0.559× | 1.21% | PASS |
| file_reads | `oltp_range_select` | 18.48ms | 15.03ms | 0.813× | 2.72% | PASS |
| file_reads | `oltp_sum_range` | 17.66ms | 14.76ms | 0.836× | 2.11% | PASS |
| file_reads | `oltp_order_range` | 3.59ms | 3.40ms | 0.945× | 2.17% | PASS |
| file_reads | `oltp_distinct_range` | 4.62ms | 4.51ms | 0.977× | 1.32% | PASS |
| file_reads | `oltp_index_scan` | 11.17ms | 7.94ms | 0.711× | 1.15% | PASS |
| file_reads | `select_random_points` | 19.09ms | 13.67ms | 0.716× | 2.95% | PASS |
| file_reads | `select_random_ranges` | 10.13ms | 6.41ms | 0.633× | 1.58% | PASS |
| file_reads | `covering_index_scan` | 11.40ms | 6.84ms | 0.600× | 2.01% | PASS |
| file_reads | `groupby_scan` | 32.45ms | 34.88ms | 1.075× | 2.06% | PASS |
| file_reads | `index_join` | 10.06ms | 9.82ms | 0.976× | 1.46% | PASS |
| file_reads | `index_join_scan` | 4.48ms | 4.87ms | 1.085× | 2.02% | PASS |
| file_reads | `types_table_scan` | 1.04s | 1.34s | 1.285× | 0.58% | PASS |
| file_reads | `table_scan` | 1.19s | 1.44s | 1.218× | 1.38% | PASS |
| file_reads | `oltp_read_only` | 212.41ms | 161.14ms | 0.759× | 0.70% | PASS |
| file_writes | `oltp_bulk_insert` | 193.11ms | 273.70ms | 1.417× | 1.03% | PASS |
| file_writes | `oltp_insert` | 22.21ms | 34.81ms | 1.567× | 1.61% | PASS |
| file_writes | `oltp_update_index` | 80.31ms | 134.34ms | 1.673× | 1.73% | PASS |
| file_writes | `oltp_update_non_index` | 59.81ms | 85.68ms | 1.433× | 1.62% | PASS |
| file_writes | `oltp_delete_insert` | 70.68ms | 107.19ms | 1.517× | 1.94% | PASS |
| file_writes | `oltp_write_only` | 46.44ms | 65.71ms | 1.415× | 1.70% | PASS |
| file_writes | `types_delete_insert` | 42.55ms | 53.54ms | 1.258× | 1.40% | PASS |
| file_writes | `oltp_read_write` | 97.58ms | 129.75ms | 1.330× | 2.72% | PASS |
| ac_reads | `oltp_point_select` | 47.53ms | 52.90ms | 1.113× | 1.63% | PASS |
| ac_reads | `oltp_range_select` | 14.44ms | 15.08ms | 1.044× | 1.33% | PASS |
| ac_reads | `oltp_sum_range` | 13.28ms | 14.88ms | 1.121× | 1.27% | PASS |
| ac_reads | `oltp_order_range` | 3.26ms | 3.42ms | 1.047× | 1.96% | PASS |
| ac_reads | `oltp_distinct_range` | 4.23ms | 4.56ms | 1.080× | 1.65% | PASS |
| ac_reads | `oltp_index_scan` | 6.89ms | 8.06ms | 1.170× | 1.61% | PASS |
| ac_reads | `select_random_points` | 15.32ms | 13.87ms | 0.905× | 2.46% | PASS |
| ac_reads | `select_random_ranges` | 5.72ms | 6.44ms | 1.125× | 1.42% | PASS |
| ac_reads | `covering_index_scan` | 7.14ms | 6.94ms | 0.973× | 1.75% | PASS |
| ac_reads | `groupby_scan` | 32.31ms | 36.60ms | 1.133× | 2.76% | PASS |
| ac_reads | `index_join` | 8.11ms | 10.02ms | 1.236× | 1.82% | PASS |
| ac_reads | `index_join_scan` | 4.04ms | 4.89ms | 1.212× | 1.93% | PASS |
| ac_reads | `types_table_scan` | 1.07s | 1.35s | 1.258× | 0.71% | PASS |
| ac_reads | `table_scan` | 1.24s | 1.46s | 1.172× | 0.86% | PASS |
| ac_reads | `oltp_read_only` | 147.48ms | 163.18ms | 1.106× | 1.36% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 21.36ms | 64.55ms | 3.023× | 8.27% | PASS |
| ac_writes | `oltp_insert_ac` | 23.99ms | 82.42ms | 3.436× | 8.21% | PASS |
| ac_writes | `oltp_update_index_ac` | 24.76ms | 95.59ms | 3.861× | 6.68% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 21.25ms | 74.11ms | 3.487× | 8.91% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 22.94ms | 85.93ms | 3.745× | 5.67% | PASS |
| ac_writes | `oltp_write_only_ac` | 23.77ms | 86.02ms | 3.618× | 5.86% | PASS |
| ac_writes | `types_delete_insert_ac` | 20.09ms | 75.52ms | 3.760× | 7.14% | PASS |
| ac_writes | `oltp_read_write_ac` | 28.98ms | 92.52ms | 3.192× | 7.05% | PASS |

</details>

<details>
<summary>textpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 31.19ms | 38.78ms | 1.244× | 1.36% | PASS |
| mem_reads | `oltp_range_select` | 15.33ms | 15.05ms | 0.981× | 2.18% | PASS |
| mem_reads | `oltp_sum_range` | 13.07ms | 14.75ms | 1.128× | 2.21% | PASS |
| mem_reads | `oltp_order_range` | 3.21ms | 3.29ms | 1.026× | 1.36% | PASS |
| mem_reads | `oltp_distinct_range` | 4.14ms | 4.38ms | 1.056× | 1.12% | PASS |
| mem_reads | `oltp_index_scan` | 4.72ms | 6.53ms | 1.384× | 2.46% | PASS |
| mem_reads | `select_random_points` | 18.79ms | 21.84ms | 1.163× | 2.18% | PASS |
| mem_reads | `select_random_ranges` | 4.13ms | 5.35ms | 1.295× | 1.39% | PASS |
| mem_reads | `covering_index_scan` | 5.19ms | 4.94ms | 0.952× | 3.51% | PASS |
| mem_reads | `groupby_scan` | 34.26ms | 37.37ms | 1.091× | 2.54% | PASS |
| mem_reads | `index_join` | 7.31ms | 9.99ms | 1.367× | 3.40% | PASS |
| mem_reads | `index_join_scan` | 4.68ms | 5.67ms | 1.211× | 4.01% | PASS |
| mem_reads | `types_table_scan` | 1.18s | 1.27s | 1.080× | 5.04% | PASS |
| mem_reads | `table_scan` | 1.41s | 1.38s | 0.984× | 6.19% | PASS |
| mem_reads | `oltp_read_only` | 125.10ms | 140.14ms | 1.120× | 1.89% | PASS |
| mem_writes | `oltp_bulk_insert` | 233.17ms | 367.46ms | 1.576× | 1.23% | PASS |
| mem_writes | `oltp_insert` | 23.19ms | 41.83ms | 1.804× | 1.43% | PASS |
| mem_writes | `oltp_update_index` | 77.64ms | 147.03ms | 1.894× | 2.51% | PASS |
| mem_writes | `oltp_update_non_index` | 50.99ms | 93.66ms | 1.837× | 0.97% | PASS |
| mem_writes | `oltp_delete_insert` | 54.12ms | 112.64ms | 2.081× | 1.81% | PASS |
| mem_writes | `oltp_write_only` | 30.46ms | 66.80ms | 2.193× | 1.74% | PASS |
| mem_writes | `types_delete_insert` | 33.83ms | 60.31ms | 1.783× | 1.33% | PASS |
| mem_writes | `oltp_read_write` | 93.70ms | 148.95ms | 1.590× | 2.24% | PASS |
| file_reads | `oltp_point_select` | 101.80ms | 63.84ms | 0.627× | 1.09% | PASS |
| file_reads | `oltp_range_select` | 23.07ms | 17.60ms | 0.763× | 1.50% | PASS |
| file_reads | `oltp_sum_range` | 20.58ms | 17.02ms | 0.827× | 1.68% | PASS |
| file_reads | `oltp_order_range` | 3.99ms | 3.55ms | 0.889× | 1.98% | PASS |
| file_reads | `oltp_distinct_range` | 5.02ms | 4.65ms | 0.927× | 1.05% | PASS |
| file_reads | `oltp_index_scan` | 11.83ms | 8.98ms | 0.759× | 0.99% | PASS |
| file_reads | `select_random_points` | 26.35ms | 24.04ms | 0.913× | 2.81% | PASS |
| file_reads | `select_random_ranges` | 11.01ms | 7.72ms | 0.701× | 1.85% | PASS |
| file_reads | `covering_index_scan` | 12.26ms | 7.25ms | 0.592× | 2.06% | PASS |
| file_reads | `groupby_scan` | 34.84ms | 37.64ms | 1.080× | 2.11% | PASS |
| file_reads | `index_join` | 11.95ms | 11.49ms | 0.962× | 3.40% | PASS |
| file_reads | `index_join_scan` | 5.64ms | 5.96ms | 1.056× | 2.89% | PASS |
| file_reads | `types_table_scan` | 1.21s | 1.28s | 1.053× | 2.32% | PASS |
| file_reads | `table_scan` | 1.47s | 1.39s | 0.944× | 2.56% | PASS |
| file_reads | `oltp_read_only` | 238.41ms | 180.39ms | 0.757× | 1.18% | PASS |
| file_writes | `oltp_bulk_insert` | 250.58ms | 400.89ms | 1.600× | 1.12% | PASS |
| file_writes | `oltp_insert` | 62.83ms | 55.84ms | 0.889× | 18.85% | PASS |
| file_writes | `oltp_update_index` | 126.18ms | 185.79ms | 1.472× | 2.81% | PASS |
| file_writes | `oltp_update_non_index` | 112.89ms | 123.63ms | 1.095× | 11.44% | PASS |
| file_writes | `oltp_delete_insert` | 99.64ms | 146.40ms | 1.469× | 2.30% | PASS |
| file_writes | `oltp_write_only` | 84.11ms | 94.69ms | 1.126× | 13.58% | PASS |
| file_writes | `types_delete_insert` | 59.48ms | 80.98ms | 1.361× | 1.32% | PASS |
| file_writes | `oltp_read_write` | 163.88ms | 179.19ms | 1.093× | 5.39% | PASS |
| ac_reads | `oltp_point_select` | 55.40ms | 64.37ms | 1.162× | 1.89% | PASS |
| ac_reads | `oltp_range_select` | 19.11ms | 18.15ms | 0.950× | 2.39% | PASS |
| ac_reads | `oltp_sum_range` | 16.19ms | 17.41ms | 1.075× | 1.92% | PASS |
| ac_reads | `oltp_order_range` | 3.63ms | 3.58ms | 0.984× | 1.68% | PASS |
| ac_reads | `oltp_distinct_range` | 4.60ms | 4.70ms | 1.021× | 1.16% | PASS |
| ac_reads | `oltp_index_scan` | 7.52ms | 9.11ms | 1.212× | 1.74% | PASS |
| ac_reads | `select_random_points` | 21.95ms | 24.88ms | 1.133× | 2.01% | PASS |
| ac_reads | `select_random_ranges` | 6.58ms | 7.83ms | 1.190× | 1.71% | PASS |
| ac_reads | `covering_index_scan` | 8.49ms | 7.31ms | 0.861× | 2.45% | PASS |
| ac_reads | `groupby_scan` | 34.48ms | 37.43ms | 1.085× | 2.12% | PASS |
| ac_reads | `index_join` | 9.50ms | 11.60ms | 1.221× | 2.23% | PASS |
| ac_reads | `index_join_scan` | 5.14ms | 5.93ms | 1.155× | 3.59% | PASS |
| ac_reads | `types_table_scan` | 1.19s | 1.27s | 1.068× | 1.93% | PASS |
| ac_reads | `table_scan` | 1.50s | 1.39s | 0.928× | 1.27% | PASS |
| ac_reads | `oltp_read_only` | 167.16ms | 180.40ms | 1.079× | 1.70% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 22.07ms | 65.83ms | 2.983× | 5.91% | PASS |
| ac_writes | `oltp_insert_ac` | 26.10ms | 80.55ms | 3.086× | 7.88% | PASS |
| ac_writes | `oltp_update_index_ac` | 28.32ms | 99.53ms | 3.514× | 5.85% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 22.71ms | 78.57ms | 3.460× | 7.21% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 24.77ms | 91.81ms | 3.707× | 5.68% | PASS |
| ac_writes | `oltp_write_only_ac` | 26.28ms | 92.57ms | 3.522× | 6.08% | PASS |
| ac_writes | `types_delete_insert_ac` | 22.00ms | 83.98ms | 3.818× | 8.66% | PASS |
| ac_writes | `oltp_read_write_ac` | 31.61ms | 96.36ms | 3.049× | 5.98% | PASS |

</details>

<details>
<summary>blobpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 25.71ms | 28.70ms | 1.116× | 2.43% | PASS |
| mem_reads | `oltp_range_select` | 12.58ms | 11.45ms | 0.910× | 4.39% | PASS |
| mem_reads | `oltp_sum_range` | 10.56ms | 11.26ms | 1.066× | 4.90% | PASS |
| mem_reads | `oltp_order_range` | 2.57ms | 2.59ms | 1.009× | 1.58% | PASS |
| mem_reads | `oltp_distinct_range` | 3.34ms | 3.36ms | 1.008× | 1.50% | PASS |
| mem_reads | `oltp_index_scan` | 3.75ms | 5.03ms | 1.343× | 2.55% | PASS |
| mem_reads | `select_random_points` | 15.58ms | 17.21ms | 1.104× | 3.89% | PASS |
| mem_reads | `select_random_ranges` | 3.74ms | 4.39ms | 1.175× | 1.66% | PASS |
| mem_reads | `covering_index_scan` | 3.91ms | 4.01ms | 1.025× | 4.06% | PASS |
| mem_reads | `groupby_scan` | 27.75ms | 27.87ms | 1.004× | 1.21% | PASS |
| mem_reads | `index_join` | 5.70ms | 8.06ms | 1.413× | 3.83% | PASS |
| mem_reads | `index_join_scan` | 3.73ms | 4.89ms | 1.311× | 3.91% | PASS |
| mem_reads | `types_table_scan` | 1.03s | 1.05s | 1.018× | 1.56% | PASS |
| mem_reads | `table_scan` | 1.30s | 1.14s | 0.873× | 1.12% | PASS |
| mem_reads | `oltp_read_only` | 104.35ms | 106.31ms | 1.019× | 1.31% | PASS |
| mem_writes | `oltp_bulk_insert` | 180.07ms | 268.77ms | 1.493× | 0.98% | PASS |
| mem_writes | `oltp_insert` | 16.16ms | 32.66ms | 2.020× | 1.98% | PASS |
| mem_writes | `oltp_update_index` | 61.21ms | 117.25ms | 1.916× | 1.90% | PASS |
| mem_writes | `oltp_update_non_index` | 42.45ms | 72.85ms | 1.716× | 1.74% | PASS |
| mem_writes | `oltp_delete_insert` | 43.98ms | 91.44ms | 2.079× | 2.85% | PASS |
| mem_writes | `oltp_write_only` | 24.07ms | 53.95ms | 2.242× | 1.90% | PASS |
| mem_writes | `types_delete_insert` | 26.21ms | 45.36ms | 1.731× | 2.60% | PASS |
| mem_writes | `oltp_read_write` | 74.11ms | 114.65ms | 1.547× | 2.21% | PASS |
| file_reads | `oltp_point_select` | 94.36ms | 51.42ms | 0.545× | 0.87% | PASS |
| file_reads | `oltp_range_select` | 19.47ms | 13.45ms | 0.691× | 1.56% | PASS |
| file_reads | `oltp_sum_range` | 17.77ms | 13.27ms | 0.747× | 1.39% | PASS |
| file_reads | `oltp_order_range` | 3.36ms | 2.85ms | 0.846× | 1.00% | PASS |
| file_reads | `oltp_distinct_range` | 4.16ms | 3.62ms | 0.869× | 0.78% | PASS |
| file_reads | `oltp_index_scan` | 11.09ms | 7.34ms | 0.663× | 0.91% | PASS |
| file_reads | `select_random_points` | 23.05ms | 19.24ms | 0.834× | 2.58% | PASS |
| file_reads | `select_random_ranges` | 10.55ms | 6.56ms | 0.621× | 0.73% | PASS |
| file_reads | `covering_index_scan` | 11.70ms | 6.23ms | 0.533× | 0.67% | PASS |
| file_reads | `groupby_scan` | 28.22ms | 27.98ms | 0.992× | 0.81% | PASS |
| file_reads | `index_join` | 10.00ms | 9.28ms | 0.928× | 1.48% | PASS |
| file_reads | `index_join_scan` | 4.58ms | 5.17ms | 1.129× | 2.28% | PASS |
| file_reads | `types_table_scan` | 982.22ms | 1.02s | 1.041× | 4.07% | PASS |
| file_reads | `table_scan` | 1.25s | 1.12s | 0.899× | 1.74% | PASS |
| file_reads | `oltp_read_only` | 202.91ms | 140.04ms | 0.690× | 0.98% | PASS |
| file_writes | `oltp_bulk_insert` | 236.14ms | 348.43ms | 1.476× | 6.78% | PASS |
| file_writes | `oltp_insert` | 48.94ms | 57.42ms | 1.173× | 6.59% | PASS |
| file_writes | `oltp_update_index` | 186.61ms | 216.79ms | 1.162× | 6.40% | PASS |
| file_writes | `oltp_update_non_index` | 141.65ms | 142.38ms | 1.005× | 6.19% | PASS |
| file_writes | `oltp_delete_insert` | 149.96ms | 168.21ms | 1.122× | 13.33% | PASS |
| file_writes | `oltp_write_only` | 124.08ms | 126.87ms | 1.022× | 22.31% | PASS |
| file_writes | `types_delete_insert` | 97.18ms | 98.57ms | 1.014× | 10.56% | PASS |
| file_writes | `oltp_read_write` | 165.62ms | 172.56ms | 1.042× | 13.44% | PASS |
| ac_reads | `oltp_point_select` | 46.68ms | 51.87ms | 1.111× | 0.94% | PASS |
| ac_reads | `oltp_range_select` | 14.63ms | 13.58ms | 0.928× | 1.64% | PASS |
| ac_reads | `oltp_sum_range` | 13.29ms | 13.40ms | 1.008× | 1.64% | PASS |
| ac_reads | `oltp_order_range` | 2.97ms | 2.85ms | 0.961× | 0.94% | PASS |
| ac_reads | `oltp_distinct_range` | 3.72ms | 3.63ms | 0.977× | 0.80% | PASS |
| ac_reads | `oltp_index_scan` | 6.48ms | 7.43ms | 1.146× | 1.02% | PASS |
| ac_reads | `select_random_points` | 18.05ms | 19.25ms | 1.066× | 1.44% | PASS |
| ac_reads | `select_random_ranges` | 5.83ms | 6.54ms | 1.121× | 0.78% | PASS |
| ac_reads | `covering_index_scan` | 6.84ms | 6.23ms | 0.910× | 1.12% | PASS |
| ac_reads | `groupby_scan` | 27.34ms | 27.81ms | 1.017× | 0.73% | PASS |
| ac_reads | `index_join` | 7.58ms | 9.21ms | 1.215× | 1.58% | PASS |
| ac_reads | `index_join_scan` | 4.20ms | 5.23ms | 1.246× | 2.34% | PASS |
| ac_reads | `types_table_scan` | 1.01s | 1.04s | 1.030× | 1.74% | PASS |
| ac_reads | `table_scan` | 1.24s | 1.12s | 0.906× | 1.25% | PASS |
| ac_reads | `oltp_read_only` | 133.73ms | 138.57ms | 1.036× | 1.04% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 23.41ms | 72.55ms | 3.099× | 32.63% | PASS |
| ac_writes | `oltp_insert_ac` | 33.95ms | 120.67ms | 3.554× | 46.84% | PASS |
| ac_writes | `oltp_update_index_ac` | 39.55ms | 146.20ms | 3.697× | 38.24% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 35.75ms | 120.16ms | 3.361× | 56.66% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 30.67ms | 114.50ms | 3.734× | 34.52% | PASS |
| ac_writes | `oltp_write_only_ac` | 34.81ms | 130.78ms | 3.757× | 63.23% | PASS |
| ac_writes | `types_delete_insert_ac` | 27.24ms | 124.05ms | 4.554× | 54.59% | PASS |
| ac_writes | `oltp_read_write_ac` | 36.09ms | 123.48ms | 3.421× | 32.54% | PASS |

</details>

<details>
<summary>compositepk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 26.08ms | 29.22ms | 1.120× | 2.22% | PASS |
| mem_reads | `oltp_range_select` | 15.69ms | 15.92ms | 1.014× | 1.43% | PASS |
| mem_reads | `oltp_sum_range` | 13.95ms | 15.21ms | 1.090× | 2.52% | PASS |
| mem_reads | `oltp_order_range` | 2.88ms | 2.98ms | 1.035× | 1.22% | PASS |
| mem_reads | `oltp_distinct_range` | 3.72ms | 3.78ms | 1.016× | 1.10% | PASS |
| mem_reads | `oltp_index_scan` | 3.72ms | 4.58ms | 1.231× | 1.79% | PASS |
| mem_reads | `select_random_points` | 21.24ms | 23.26ms | 1.095× | 2.22% | PASS |
| mem_reads | `select_random_ranges` | 6.07ms | 6.51ms | 1.073× | 1.20% | PASS |
| mem_reads | `covering_index_scan` | 3.33ms | 3.46ms | 1.040× | 2.85% | PASS |
| mem_reads | `groupby_scan` | 30.39ms | 31.16ms | 1.026× | 0.90% | PASS |
| mem_reads | `index_join` | 6.34ms | 8.10ms | 1.276× | 1.63% | PASS |
| mem_reads | `index_join_scan` | 3.52ms | 4.64ms | 1.318× | 3.11% | PASS |
| mem_reads | `types_table_scan` | 889.99ms | 993.50ms | 1.116× | 1.66% | PASS |
| mem_reads | `table_scan` | 1.15s | 1.09s | 0.949× | 5.69% | PASS |
| mem_reads | `oltp_read_only` | 120.26ms | 125.63ms | 1.045× | 1.66% | PASS |
| mem_writes | `oltp_bulk_insert` | 188.19ms | 268.48ms | 1.427× | 0.87% | PASS |
| mem_writes | `oltp_insert` | 14.87ms | 28.91ms | 1.944× | 0.95% | PASS |
| mem_writes | `oltp_update_index` | 57.15ms | 99.83ms | 1.747× | 2.06% | PASS |
| mem_writes | `oltp_update_non_index` | 43.92ms | 70.56ms | 1.607× | 1.58% | PASS |
| mem_writes | `oltp_delete_insert` | 41.53ms | 79.83ms | 1.922× | 1.12% | PASS |
| mem_writes | `oltp_write_only` | 22.84ms | 49.41ms | 2.163× | 1.91% | PASS |
| mem_writes | `types_delete_insert` | 27.18ms | 43.70ms | 1.607× | 1.65% | PASS |
| mem_writes | `oltp_read_write` | 79.20ms | 118.18ms | 1.492× | 2.09% | PASS |
| file_reads | `oltp_point_select` | 95.04ms | 52.50ms | 0.552× | 0.82% | PASS |
| file_reads | `oltp_range_select` | 23.22ms | 18.45ms | 0.794× | 1.41% | PASS |
| file_reads | `oltp_sum_range` | 21.00ms | 17.64ms | 0.840× | 0.78% | PASS |
| file_reads | `oltp_order_range` | 3.74ms | 3.31ms | 0.886× | 1.02% | PASS |
| file_reads | `oltp_distinct_range` | 4.56ms | 4.13ms | 0.905× | 1.21% | PASS |
| file_reads | `oltp_index_scan` | 10.95ms | 7.32ms | 0.669× | 0.96% | PASS |
| file_reads | `select_random_points` | 28.26ms | 25.58ms | 0.905× | 0.71% | PASS |
| file_reads | `select_random_ranges` | 13.10ms | 8.97ms | 0.685× | 1.06% | PASS |
| file_reads | `covering_index_scan` | 10.65ms | 6.04ms | 0.567× | 0.82% | PASS |
| file_reads | `groupby_scan` | 31.03ms | 31.94ms | 1.029× | 0.68% | PASS |
| file_reads | `index_join` | 10.40ms | 9.92ms | 0.954× | 0.90% | PASS |
| file_reads | `index_join_scan` | 4.22ms | 4.96ms | 1.175× | 1.45% | PASS |
| file_reads | `types_table_scan` | 882.59ms | 988.34ms | 1.120× | 1.40% | PASS |
| file_reads | `table_scan` | 1.08s | 1.08s | 0.998× | 5.49% | PASS |
| file_reads | `oltp_read_only` | 220.78ms | 160.42ms | 0.727× | 1.36% | PASS |
| file_writes | `oltp_bulk_insert` | 248.72ms | 338.08ms | 1.359× | 9.95% | PASS |
| file_writes | `oltp_insert` | 28.89ms | 46.79ms | 1.619× | 13.12% | PASS |
| file_writes | `oltp_update_index` | 158.72ms | 169.21ms | 1.066× | 4.49% | PASS |
| file_writes | `oltp_update_non_index` | 135.18ms | 125.11ms | 0.926× | 4.70% | PASS |
| file_writes | `oltp_delete_insert` | 130.48ms | 138.69ms | 1.063× | 6.26% | PASS |
| file_writes | `oltp_write_only` | 95.12ms | 103.07ms | 1.084× | 4.43% | PASS |
| file_writes | `types_delete_insert` | 80.13ms | 81.80ms | 1.021× | 6.99% | PASS |
| file_writes | `oltp_read_write` | 155.00ms | 178.19ms | 1.150× | 7.54% | PASS |
| ac_reads | `oltp_point_select` | 47.85ms | 52.82ms | 1.104× | 1.07% | PASS |
| ac_reads | `oltp_range_select` | 18.57ms | 18.52ms | 0.997× | 1.65% | PASS |
| ac_reads | `oltp_sum_range` | 16.67ms | 17.88ms | 1.073× | 1.23% | PASS |
| ac_reads | `oltp_order_range` | 3.35ms | 3.32ms | 0.990× | 0.99% | PASS |
| ac_reads | `oltp_distinct_range` | 4.14ms | 4.14ms | 0.998× | 0.92% | PASS |
| ac_reads | `oltp_index_scan` | 6.44ms | 7.45ms | 1.156× | 1.36% | PASS |
| ac_reads | `select_random_points` | 24.53ms | 26.35ms | 1.074× | 1.82% | PASS |
| ac_reads | `select_random_ranges` | 8.38ms | 9.00ms | 1.074× | 1.01% | PASS |
| ac_reads | `covering_index_scan` | 6.00ms | 6.05ms | 1.008× | 1.08% | PASS |
| ac_reads | `groupby_scan` | 30.44ms | 31.93ms | 1.049× | 0.80% | PASS |
| ac_reads | `index_join` | 8.04ms | 9.95ms | 1.238× | 0.95% | PASS |
| ac_reads | `index_join_scan` | 3.78ms | 4.95ms | 1.311× | 1.02% | PASS |
| ac_reads | `types_table_scan` | 874.64ms | 985.82ms | 1.127× | 1.08% | PASS |
| ac_reads | `table_scan` | 992.18ms | 1.05s | 1.062× | 0.84% | PASS |
| ac_reads | `oltp_read_only` | 146.53ms | 158.33ms | 1.081× | 1.31% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 27.43ms | 79.63ms | 2.903× | 43.85% | PASS |
| ac_writes | `oltp_insert_ac` | 26.42ms | 111.79ms | 4.232× | 28.73% | PASS |
| ac_writes | `oltp_update_index_ac` | 34.24ms | 127.54ms | 3.724× | 33.61% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 22.86ms | 89.86ms | 3.932× | 21.13% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 29.42ms | 101.98ms | 3.466× | 33.94% | PASS |
| ac_writes | `oltp_write_only_ac` | 28.01ms | 98.34ms | 3.511× | 29.60% | PASS |
| ac_writes | `types_delete_insert_ac` | 33.08ms | 159.39ms | 4.819× | 69.94% | PASS |
| ac_writes | `oltp_read_write_ac` | 31.33ms | 111.73ms | 3.566× | 22.20% | PASS |

</details>

## Version-control latency

Wall time: 2m 4s. Samples per benchmark: 101.

| Benchmark | Median | Ceiling | Ceiling used | MAD | Result |
|---|---:|---:|---:|---:|---|
| `status_clean_many_tables` | 77.85ms | 200.00ms | 38.9% | 0.36% | PASS |
| `status_dirty_many_tables` | 80.95ms | 200.00ms | 40.5% | 0.33% | PASS |
| `diff_regular_working_one_table` | 73.86ms | 150.00ms | 49.2% | 0.35% | PASS |
| `diff_regular_working_many_tables` | 86.31ms | 200.00ms | 43.2% | 0.34% | PASS |
| `diff_stat_working_many_tables` | 86.19ms | 200.00ms | 43.1% | 0.37% | PASS |
| `diff_schema_working_many_tables` | 86.77ms | 200.00ms | 43.4% | 0.45% | PASS |
| `branch_list_many_branches` | 18.39ms | 100.00ms | 18.4% | 0.77% | PASS |
| `branch_create_delete` | 20.33ms | 100.00ms | 20.3% | 1.24% | PASS |
| `checkout_branch_clean` | 50.11ms | 200.00ms | 25.1% | 0.62% | PASS |
| `merge_data_no_conflicts` | 24.52ms | 150.00ms | 16.4% | 1.16% | PASS |
| `merge_schema_no_conflicts` | 17.95ms | 100.00ms | 17.9% | 1.10% | PASS |
| `merge_data_conflicts` | 109.28ms | 250.00ms | 43.7% | 0.27% | PASS |
| `merge_data_conflicts_with_resolve` | 109.31ms | 250.00ms | 43.7% | 0.35% | PASS |

Version-control ceiling result: **PASS**.

## Reproducing

The workload definitions live in `test/sysbench_compare*.sh` and `test/vc_perf_ceiling.sh`. The nightly workflow retains the complete raw samples and generated reports as Actions artifacts for 30 days.
