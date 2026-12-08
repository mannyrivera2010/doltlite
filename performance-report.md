# DoltLite Performance Report

> Nightly result: **PASS**
>
> Generated: 2026-12-08 00:45 UTC
>
> Commit: [`c741ef549a0c986248e405c3eee0625ff3b55613`](https://github.com/dolthub/doltlite/commit/c741ef549a0c986248e405c3eee0625ff3b55613)
>
> Runner: ubuntu26 20261129.15.1
>
> [GitHub Actions run](https://github.com/mannyrivera2010/doltlite/actions/runs/47941764329)

This report compares optimized DoltLite against stock SQLite on the same GitHub-hosted runner. Baseline and candidate execution order alternates on each repetition. Reported timings are medians; MAD is the median absolute deviation and describes run-to-run noise.

## SQL workload summary

| Key shape | Workloads | Samples/workload | Wall time | SQLite median total | DoltLite median total | Ratio | Median paired-ratio MAD | Result |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| int | 69 | 55 | 1h 1m 29s | 7.80s | 9.73s | 1.248× | 1.18% | **PASS** |
| textpk | 69 | 55 | 1h 31m 32s | 9.48s | 10.02s | 1.057× | 1.92% | **PASS** |
| blobpk | 69 | 55 | 1h 31m 21s | 10.08s | 11.70s | 1.160× | 1.15% | **PASS** |
| compositepk | 69 | 55 | 1h 15m 32s | 8.36s | 9.57s | 1.145× | 1.26% | **PASS** |

The absolute ceiling is 2.5× per ordinary workload and 2.0× for a section average. Durable autocommit writes use 10.0× and 5.0× ceilings respectively.

<details>
<summary>int workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 22.13ms | 24.98ms | 1.129× | 1.68% | PASS |
| mem_reads | `oltp_range_select` | 9.33ms | 10.94ms | 1.173× | 1.00% | PASS |
| mem_reads | `oltp_sum_range` | 9.02ms | 10.86ms | 1.203× | 1.08% | PASS |
| mem_reads | `oltp_order_range` | 2.37ms | 2.64ms | 1.116× | 1.06% | PASS |
| mem_reads | `oltp_distinct_range` | 3.14ms | 3.50ms | 1.116× | 0.82% | PASS |
| mem_reads | `oltp_index_scan` | 3.51ms | 4.61ms | 1.312× | 1.93% | PASS |
| mem_reads | `select_random_points` | 10.14ms | 10.41ms | 1.027× | 1.03% | PASS |
| mem_reads | `select_random_ranges` | 2.84ms | 3.38ms | 1.193× | 0.94% | PASS |
| mem_reads | `covering_index_scan` | 3.52ms | 3.65ms | 1.039× | 1.47% | PASS |
| mem_reads | `groupby_scan` | 27.88ms | 31.29ms | 1.122× | 0.57% | PASS |
| mem_reads | `index_join` | 5.11ms | 7.23ms | 1.414× | 1.21% | PASS |
| mem_reads | `index_join_scan` | 2.73ms | 4.11ms | 1.505× | 0.89% | PASS |
| mem_reads | `types_table_scan` | 940.29ms | 1.15s | 1.222× | 0.78% | PASS |
| mem_reads | `table_scan` | 1.07s | 1.24s | 1.158× | 1.38% | PASS |
| mem_reads | `oltp_read_only` | 91.51ms | 105.95ms | 1.158× | 0.79% | PASS |
| mem_writes | `oltp_bulk_insert` | 155.57ms | 208.75ms | 1.342× | 0.70% | PASS |
| mem_writes | `oltp_insert` | 13.29ms | 23.51ms | 1.769× | 0.90% | PASS |
| mem_writes | `oltp_update_index` | 45.14ms | 92.92ms | 2.058× | 1.23% | PASS |
| mem_writes | `oltp_update_non_index` | 30.27ms | 51.57ms | 1.704× | 1.04% | PASS |
| mem_writes | `oltp_delete_insert` | 39.18ms | 67.27ms | 1.717× | 0.75% | PASS |
| mem_writes | `oltp_write_only` | 18.73ms | 38.81ms | 2.072× | 1.11% | PASS |
| mem_writes | `types_delete_insert` | 21.71ms | 34.69ms | 1.598× | 1.18% | PASS |
| mem_writes | `oltp_read_write` | 58.51ms | 93.82ms | 1.603× | 1.26% | PASS |
| file_reads | `oltp_point_select` | 50.39ms | 34.80ms | 0.691× | 0.83% | PASS |
| file_reads | `oltp_range_select` | 12.13ms | 12.04ms | 0.993× | 1.69% | PASS |
| file_reads | `oltp_sum_range` | 11.60ms | 11.93ms | 1.029× | 1.76% | PASS |
| file_reads | `oltp_order_range` | 2.71ms | 2.78ms | 1.029× | 1.20% | PASS |
| file_reads | `oltp_distinct_range` | 3.51ms | 3.67ms | 1.044× | 1.19% | PASS |
| file_reads | `oltp_index_scan` | 6.42ms | 5.84ms | 0.910× | 1.41% | PASS |
| file_reads | `select_random_points` | 13.40ms | 11.73ms | 0.875× | 2.20% | PASS |
| file_reads | `select_random_ranges` | 5.71ms | 4.49ms | 0.785× | 1.44% | PASS |
| file_reads | `covering_index_scan` | 6.52ms | 4.93ms | 0.756× | 1.00% | PASS |
| file_reads | `groupby_scan` | 28.27ms | 31.46ms | 1.113× | 0.73% | PASS |
| file_reads | `index_join` | 6.98ms | 8.26ms | 1.184× | 1.09% | PASS |
| file_reads | `index_join_scan` | 3.21ms | 4.33ms | 1.350× | 1.15% | PASS |
| file_reads | `types_table_scan` | 951.77ms | 1.16s | 1.214× | 1.08% | PASS |
| file_reads | `table_scan` | 1.08s | 1.24s | 1.151× | 1.53% | PASS |
| file_reads | `oltp_read_only` | 134.38ms | 122.02ms | 0.908× | 0.91% | PASS |
| file_writes | `oltp_bulk_insert` | 166.36ms | 222.53ms | 1.338× | 0.69% | PASS |
| file_writes | `oltp_insert` | 17.35ms | 27.75ms | 1.599× | 1.16% | PASS |
| file_writes | `oltp_update_index` | 60.29ms | 109.91ms | 1.823× | 1.48% | PASS |
| file_writes | `oltp_update_non_index` | 43.13ms | 66.98ms | 1.553× | 1.30% | PASS |
| file_writes | `oltp_delete_insert` | 51.67ms | 84.63ms | 1.638× | 1.15% | PASS |
| file_writes | `oltp_write_only` | 31.17ms | 49.70ms | 1.594× | 1.77% | PASS |
| file_writes | `types_delete_insert` | 30.50ms | 41.04ms | 1.345× | 1.11% | PASS |
| file_writes | `oltp_read_write` | 71.42ms | 105.12ms | 1.472× | 1.67% | PASS |
| ac_reads | `oltp_point_select` | 31.48ms | 35.01ms | 1.112× | 1.43% | PASS |
| ac_reads | `oltp_range_select` | 10.33ms | 12.06ms | 1.168× | 1.01% | PASS |
| ac_reads | `oltp_sum_range` | 10.06ms | 12.02ms | 1.195× | 1.02% | PASS |
| ac_reads | `oltp_order_range` | 2.53ms | 2.80ms | 1.104× | 1.59% | PASS |
| ac_reads | `oltp_distinct_range` | 3.33ms | 3.66ms | 1.100× | 1.45% | PASS |
| ac_reads | `oltp_index_scan` | 4.66ms | 5.81ms | 1.245× | 1.67% | PASS |
| ac_reads | `select_random_points` | 11.80ms | 11.77ms | 0.998× | 1.51% | PASS |
| ac_reads | `select_random_ranges` | 3.94ms | 4.47ms | 1.136× | 1.26% | PASS |
| ac_reads | `covering_index_scan` | 4.65ms | 4.91ms | 1.057× | 1.04% | PASS |
| ac_reads | `groupby_scan` | 28.05ms | 31.44ms | 1.121× | 0.56% | PASS |
| ac_reads | `index_join` | 6.02ms | 8.30ms | 1.378× | 1.08% | PASS |
| ac_reads | `index_join_scan` | 3.01ms | 4.32ms | 1.434× | 0.76% | PASS |
| ac_reads | `types_table_scan` | 952.42ms | 1.16s | 1.214× | 0.72% | PASS |
| ac_reads | `table_scan` | 1.12s | 1.26s | 1.129× | 0.88% | PASS |
| ac_reads | `oltp_read_only` | 106.66ms | 122.43ms | 1.148× | 1.26% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 14.24ms | 45.01ms | 3.160× | 5.65% | PASS |
| ac_writes | `oltp_insert_ac` | 16.18ms | 57.50ms | 3.552× | 6.19% | PASS |
| ac_writes | `oltp_update_index_ac` | 17.62ms | 69.44ms | 3.941× | 3.86% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 14.82ms | 52.90ms | 3.569× | 6.65% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 16.69ms | 63.59ms | 3.809× | 5.41% | PASS |
| ac_writes | `oltp_write_only_ac` | 16.45ms | 61.62ms | 3.745× | 5.52% | PASS |
| ac_writes | `types_delete_insert_ac` | 14.64ms | 54.20ms | 3.702× | 8.08% | PASS |
| ac_writes | `oltp_read_write_ac` | 19.93ms | 67.31ms | 3.378× | 6.03% | PASS |

</details>

<details>
<summary>textpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 24.89ms | 27.57ms | 1.108× | 2.81% | PASS |
| mem_reads | `oltp_range_select` | 12.70ms | 10.90ms | 0.859× | 4.96% | PASS |
| mem_reads | `oltp_sum_range` | 10.92ms | 10.91ms | 0.999× | 4.69% | PASS |
| mem_reads | `oltp_order_range` | 2.74ms | 2.59ms | 0.945× | 1.76% | PASS |
| mem_reads | `oltp_distinct_range` | 3.47ms | 3.35ms | 0.966× | 1.19% | PASS |
| mem_reads | `oltp_index_scan` | 3.74ms | 4.91ms | 1.312× | 1.85% | PASS |
| mem_reads | `select_random_points` | 15.27ms | 16.59ms | 1.087× | 3.47% | PASS |
| mem_reads | `select_random_ranges` | 3.54ms | 4.23ms | 1.196× | 1.97% | PASS |
| mem_reads | `covering_index_scan` | 3.77ms | 3.67ms | 0.974× | 4.57% | PASS |
| mem_reads | `groupby_scan` | 28.18ms | 27.48ms | 0.975× | 1.37% | PASS |
| mem_reads | `index_join` | 5.75ms | 7.64ms | 1.329× | 3.58% | PASS |
| mem_reads | `index_join_scan` | 4.27ms | 4.97ms | 1.163× | 5.33% | PASS |
| mem_reads | `types_table_scan` | 1.09s | 1.03s | 0.946× | 4.51% | PASS |
| mem_reads | `table_scan` | 1.19s | 1.09s | 0.912× | 5.68% | PASS |
| mem_reads | `oltp_read_only` | 106.45ms | 104.29ms | 0.980× | 1.92% | PASS |
| mem_writes | `oltp_bulk_insert` | 177.48ms | 270.86ms | 1.526× | 0.91% | PASS |
| mem_writes | `oltp_insert` | 18.56ms | 32.37ms | 1.744× | 2.20% | PASS |
| mem_writes | `oltp_update_index` | 64.74ms | 118.74ms | 1.834× | 2.65% | PASS |
| mem_writes | `oltp_update_non_index` | 42.20ms | 73.89ms | 1.751× | 1.44% | PASS |
| mem_writes | `oltp_delete_insert` | 45.86ms | 90.58ms | 1.975× | 2.47% | PASS |
| mem_writes | `oltp_write_only` | 25.68ms | 54.00ms | 2.103× | 2.13% | PASS |
| mem_writes | `types_delete_insert` | 27.21ms | 46.03ms | 1.692× | 1.80% | PASS |
| mem_writes | `oltp_read_write` | 70.42ms | 109.03ms | 1.548× | 3.12% | PASS |
| file_reads | `oltp_point_select` | 92.13ms | 50.19ms | 0.545× | 0.49% | PASS |
| file_reads | `oltp_range_select` | 19.79ms | 13.28ms | 0.671× | 1.67% | PASS |
| file_reads | `oltp_sum_range` | 18.13ms | 13.26ms | 0.731× | 0.87% | PASS |
| file_reads | `oltp_order_range` | 3.50ms | 2.84ms | 0.812× | 1.02% | PASS |
| file_reads | `oltp_distinct_range` | 4.31ms | 3.62ms | 0.838× | 0.99% | PASS |
| file_reads | `oltp_index_scan` | 11.17ms | 7.34ms | 0.658× | 0.95% | PASS |
| file_reads | `select_random_points` | 22.66ms | 18.84ms | 0.831× | 1.15% | PASS |
| file_reads | `select_random_ranges` | 10.47ms | 6.55ms | 0.626× | 0.72% | PASS |
| file_reads | `covering_index_scan` | 12.14ms | 6.28ms | 0.517× | 0.90% | PASS |
| file_reads | `groupby_scan` | 28.83ms | 27.98ms | 0.970× | 0.94% | PASS |
| file_reads | `index_join` | 10.26ms | 9.16ms | 0.893× | 1.29% | PASS |
| file_reads | `index_join_scan` | 4.98ms | 5.13ms | 1.030× | 1.42% | PASS |
| file_reads | `types_table_scan` | 928.88ms | 991.35ms | 1.067× | 1.91% | PASS |
| file_reads | `table_scan` | 1.24s | 1.08s | 0.876× | 1.96% | PASS |
| file_reads | `oltp_read_only` | 200.71ms | 136.12ms | 0.678× | 0.89% | PASS |
| file_writes | `oltp_bulk_insert` | 259.69ms | 357.62ms | 1.377× | 9.19% | PASS |
| file_writes | `oltp_insert` | 70.34ms | 68.08ms | 0.968× | 31.25% | PASS |
| file_writes | `oltp_update_index` | 212.45ms | 209.52ms | 0.986× | 6.72% | PASS |
| file_writes | `oltp_update_non_index` | 214.66ms | 153.53ms | 0.715× | 21.35% | PASS |
| file_writes | `oltp_delete_insert` | 197.17ms | 168.19ms | 0.853× | 13.17% | PASS |
| file_writes | `oltp_write_only` | 130.94ms | 121.73ms | 0.930× | 10.31% | PASS |
| file_writes | `types_delete_insert` | 110.14ms | 98.09ms | 0.891× | 15.04% | PASS |
| file_writes | `oltp_read_write` | 218.49ms | 183.58ms | 0.840× | 17.86% | PASS |
| ac_reads | `oltp_point_select` | 44.71ms | 50.06ms | 1.120× | 0.52% | PASS |
| ac_reads | `oltp_range_select` | 15.06ms | 13.31ms | 0.883× | 1.08% | PASS |
| ac_reads | `oltp_sum_range` | 13.20ms | 13.15ms | 0.996× | 0.91% | PASS |
| ac_reads | `oltp_order_range` | 3.10ms | 2.85ms | 0.918× | 0.84% | PASS |
| ac_reads | `oltp_distinct_range` | 3.83ms | 3.62ms | 0.943× | 0.88% | PASS |
| ac_reads | `oltp_index_scan` | 6.50ms | 7.37ms | 1.134× | 0.71% | PASS |
| ac_reads | `select_random_points` | 17.84ms | 18.96ms | 1.063× | 1.55% | PASS |
| ac_reads | `select_random_ranges` | 5.80ms | 6.55ms | 1.129× | 1.12% | PASS |
| ac_reads | `covering_index_scan` | 7.37ms | 6.25ms | 0.848× | 0.96% | PASS |
| ac_reads | `groupby_scan` | 28.05ms | 27.76ms | 0.990× | 0.63% | PASS |
| ac_reads | `index_join` | 7.98ms | 9.20ms | 1.153× | 0.86% | PASS |
| ac_reads | `index_join_scan` | 4.55ms | 5.09ms | 1.120× | 1.50% | PASS |
| ac_reads | `types_table_scan` | 919.94ms | 990.48ms | 1.077× | 2.90% | PASS |
| ac_reads | `table_scan` | 1.04s | 1.06s | 1.012× | 1.95% | PASS |
| ac_reads | `oltp_read_only` | 127.23ms | 134.08ms | 1.054× | 1.48% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 35.97ms | 96.18ms | 2.674× | 76.16% | PASS |
| ac_writes | `oltp_insert_ac` | 39.34ms | 157.59ms | 4.006× | 58.74% | PASS |
| ac_writes | `oltp_update_index_ac` | 26.14ms | 113.91ms | 4.357× | 47.29% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 17.96ms | 67.45ms | 3.755× | 16.66% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 20.55ms | 84.57ms | 4.114× | 16.75% | PASS |
| ac_writes | `oltp_write_only_ac` | 21.63ms | 90.26ms | 4.173× | 29.68% | PASS |
| ac_writes | `types_delete_insert_ac` | 18.79ms | 68.72ms | 3.657× | 23.27% | PASS |
| ac_writes | `oltp_read_write_ac` | 51.84ms | 119.45ms | 2.304× | 56.24% | PASS |

</details>

<details>
<summary>blobpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 30.40ms | 34.85ms | 1.146× | 1.33% | PASS |
| mem_reads | `oltp_range_select` | 14.46ms | 13.80ms | 0.954× | 1.57% | PASS |
| mem_reads | `oltp_sum_range` | 12.16ms | 13.30ms | 1.093× | 1.62% | PASS |
| mem_reads | `oltp_order_range` | 3.09ms | 3.19ms | 1.034× | 1.73% | PASS |
| mem_reads | `oltp_distinct_range` | 4.10ms | 4.21ms | 1.028× | 0.85% | PASS |
| mem_reads | `oltp_index_scan` | 4.56ms | 5.89ms | 1.292× | 1.73% | PASS |
| mem_reads | `select_random_points` | 17.53ms | 19.62ms | 1.119× | 1.03% | PASS |
| mem_reads | `select_random_ranges` | 4.22ms | 5.32ms | 1.259× | 1.24% | PASS |
| mem_reads | `covering_index_scan` | 4.57ms | 4.65ms | 1.018× | 1.54% | PASS |
| mem_reads | `groupby_scan` | 34.31ms | 34.83ms | 1.015× | 0.91% | PASS |
| mem_reads | `index_join` | 6.96ms | 9.33ms | 1.341× | 2.97% | PASS |
| mem_reads | `index_join_scan` | 4.40ms | 5.53ms | 1.256× | 1.40% | PASS |
| mem_reads | `types_table_scan` | 1.12s | 1.25s | 1.121× | 0.47% | PASS |
| mem_reads | `table_scan` | 1.52s | 1.43s | 0.939× | 4.53% | PASS |
| mem_reads | `oltp_read_only` | 122.75ms | 130.30ms | 1.062× | 1.83% | PASS |
| mem_writes | `oltp_bulk_insert` | 236.34ms | 343.94ms | 1.455× | 0.63% | PASS |
| mem_writes | `oltp_insert` | 20.12ms | 41.72ms | 2.074× | 0.70% | PASS |
| mem_writes | `oltp_update_index` | 69.89ms | 139.24ms | 1.992× | 0.68% | PASS |
| mem_writes | `oltp_update_non_index` | 49.35ms | 89.59ms | 1.815× | 0.65% | PASS |
| mem_writes | `oltp_delete_insert` | 49.24ms | 108.35ms | 2.200× | 0.89% | PASS |
| mem_writes | `oltp_write_only` | 28.39ms | 67.80ms | 2.388× | 0.67% | PASS |
| mem_writes | `types_delete_insert` | 32.17ms | 57.24ms | 1.779× | 0.90% | PASS |
| mem_writes | `oltp_read_write` | 82.38ms | 138.79ms | 1.685× | 1.28% | PASS |
| file_reads | `oltp_point_select` | 117.37ms | 63.61ms | 0.542× | 0.72% | PASS |
| file_reads | `oltp_range_select` | 23.19ms | 16.65ms | 0.718× | 0.96% | PASS |
| file_reads | `oltp_sum_range` | 21.59ms | 16.46ms | 0.762× | 2.24% | PASS |
| file_reads | `oltp_order_range` | 4.14ms | 3.56ms | 0.859× | 1.24% | PASS |
| file_reads | `oltp_distinct_range` | 5.15ms | 4.57ms | 0.887× | 0.98% | PASS |
| file_reads | `oltp_index_scan` | 13.82ms | 9.13ms | 0.660× | 0.95% | PASS |
| file_reads | `select_random_points` | 27.22ms | 22.97ms | 0.844× | 1.41% | PASS |
| file_reads | `select_random_ranges` | 13.14ms | 8.26ms | 0.629× | 0.74% | PASS |
| file_reads | `covering_index_scan` | 14.34ms | 7.76ms | 0.541× | 0.81% | PASS |
| file_reads | `groupby_scan` | 35.35ms | 35.33ms | 0.999× | 0.63% | PASS |
| file_reads | `index_join` | 12.50ms | 11.62ms | 0.930× | 2.13% | PASS |
| file_reads | `index_join_scan` | 5.59ms | 6.17ms | 1.104× | 1.35% | PASS |
| file_reads | `types_table_scan` | 1.12s | 1.25s | 1.124× | 0.62% | PASS |
| file_reads | `table_scan` | 1.29s | 1.35s | 1.052× | 0.73% | PASS |
| file_reads | `oltp_read_only` | 245.88ms | 171.56ms | 0.698× | 0.87% | PASS |
| file_writes | `oltp_bulk_insert` | 253.30ms | 371.73ms | 1.468× | 0.78% | PASS |
| file_writes | `oltp_insert` | 31.15ms | 54.57ms | 1.752× | 1.04% | PASS |
| file_writes | `oltp_update_index` | 108.48ms | 179.46ms | 1.654× | 1.09% | PASS |
| file_writes | `oltp_update_non_index` | 79.74ms | 117.00ms | 1.467× | 1.15% | PASS |
| file_writes | `oltp_delete_insert` | 82.27ms | 140.40ms | 1.707× | 1.23% | PASS |
| file_writes | `oltp_write_only` | 56.14ms | 93.33ms | 1.662× | 1.26% | PASS |
| file_writes | `types_delete_insert` | 52.59ms | 75.59ms | 1.437× | 1.20% | PASS |
| file_writes | `oltp_read_write` | 111.48ms | 163.51ms | 1.467× | 1.16% | PASS |
| ac_reads | `oltp_point_select` | 56.74ms | 63.91ms | 1.127× | 0.70% | PASS |
| ac_reads | `oltp_range_select` | 17.22ms | 16.73ms | 0.972× | 0.89% | PASS |
| ac_reads | `oltp_sum_range` | 15.39ms | 16.42ms | 1.067× | 1.02% | PASS |
| ac_reads | `oltp_order_range` | 3.62ms | 3.57ms | 0.988× | 1.64% | PASS |
| ac_reads | `oltp_distinct_range` | 4.54ms | 4.57ms | 1.008× | 1.19% | PASS |
| ac_reads | `oltp_index_scan` | 7.60ms | 9.06ms | 1.192× | 0.98% | PASS |
| ac_reads | `select_random_points` | 20.89ms | 22.91ms | 1.097× | 1.53% | PASS |
| ac_reads | `select_random_ranges` | 7.03ms | 8.28ms | 1.179× | 0.72% | PASS |
| ac_reads | `covering_index_scan` | 8.18ms | 7.74ms | 0.947× | 1.14% | PASS |
| ac_reads | `groupby_scan` | 34.69ms | 35.30ms | 1.018× | 0.91% | PASS |
| ac_reads | `index_join` | 9.07ms | 11.35ms | 1.251× | 0.81% | PASS |
| ac_reads | `index_join_scan` | 5.02ms | 6.21ms | 1.236× | 1.46% | PASS |
| ac_reads | `types_table_scan` | 1.12s | 1.26s | 1.126× | 0.54% | PASS |
| ac_reads | `table_scan` | 1.29s | 1.35s | 1.052× | 0.59% | PASS |
| ac_reads | `oltp_read_only` | 162.47ms | 172.62ms | 1.062× | 1.19% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 15.67ms | 52.96ms | 3.379× | 4.88% | PASS |
| ac_writes | `oltp_insert_ac` | 18.37ms | 74.95ms | 4.080× | 4.33% | PASS |
| ac_writes | `oltp_update_index_ac` | 19.78ms | 86.33ms | 4.364× | 3.11% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 15.86ms | 63.88ms | 4.028× | 3.83% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 17.19ms | 75.70ms | 4.404× | 2.60% | PASS |
| ac_writes | `oltp_write_only_ac` | 17.79ms | 75.06ms | 4.220× | 3.59% | PASS |
| ac_writes | `types_delete_insert_ac` | 15.16ms | 65.80ms | 4.339× | 5.69% | PASS |
| ac_writes | `oltp_read_write_ac` | 24.18ms | 83.53ms | 3.455× | 4.89% | PASS |

</details>

<details>
<summary>compositepk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 25.59ms | 28.50ms | 1.114× | 0.78% | PASS |
| mem_reads | `oltp_range_select` | 15.20ms | 17.68ms | 1.163× | 2.05% | PASS |
| mem_reads | `oltp_sum_range` | 13.37ms | 15.12ms | 1.131× | 0.73% | PASS |
| mem_reads | `oltp_order_range` | 2.87ms | 3.14ms | 1.093× | 1.44% | PASS |
| mem_reads | `oltp_distinct_range` | 3.69ms | 4.01ms | 1.090× | 1.05% | PASS |
| mem_reads | `oltp_index_scan` | 3.68ms | 4.58ms | 1.246× | 2.05% | PASS |
| mem_reads | `select_random_points` | 20.22ms | 22.99ms | 1.137× | 1.04% | PASS |
| mem_reads | `select_random_ranges` | 5.80ms | 6.28ms | 1.084× | 0.79% | PASS |
| mem_reads | `covering_index_scan` | 3.33ms | 3.20ms | 0.962× | 1.17% | PASS |
| mem_reads | `groupby_scan` | 30.26ms | 30.87ms | 1.020× | 0.88% | PASS |
| mem_reads | `index_join` | 6.38ms | 8.10ms | 1.271× | 3.88% | PASS |
| mem_reads | `index_join_scan` | 3.29ms | 4.63ms | 1.407× | 1.71% | PASS |
| mem_reads | `types_table_scan` | 886.78ms | 985.54ms | 1.111× | 1.98% | PASS |
| mem_reads | `table_scan` | 1.01s | 1.06s | 1.055× | 1.17% | PASS |
| mem_reads | `oltp_read_only` | 113.76ms | 129.26ms | 1.136× | 1.26% | PASS |
| mem_writes | `oltp_bulk_insert` | 187.79ms | 263.94ms | 1.405× | 0.92% | PASS |
| mem_writes | `oltp_insert` | 14.73ms | 28.46ms | 1.932× | 0.50% | PASS |
| mem_writes | `oltp_update_index` | 55.12ms | 96.55ms | 1.752× | 1.67% | PASS |
| mem_writes | `oltp_update_non_index` | 42.11ms | 68.43ms | 1.625× | 2.38% | PASS |
| mem_writes | `oltp_delete_insert` | 40.18ms | 77.77ms | 1.935× | 0.95% | PASS |
| mem_writes | `oltp_write_only` | 22.36ms | 48.75ms | 2.181× | 1.35% | PASS |
| mem_writes | `types_delete_insert` | 25.68ms | 42.57ms | 1.657× | 1.60% | PASS |
| mem_writes | `oltp_read_write` | 74.70ms | 117.22ms | 1.569× | 0.82% | PASS |
| file_reads | `oltp_point_select` | 94.23ms | 52.09ms | 0.553× | 0.65% | PASS |
| file_reads | `oltp_range_select` | 22.88ms | 20.11ms | 0.879× | 2.33% | PASS |
| file_reads | `oltp_sum_range` | 21.02ms | 17.68ms | 0.841× | 1.27% | PASS |
| file_reads | `oltp_order_range` | 3.71ms | 3.48ms | 0.938× | 1.32% | PASS |
| file_reads | `oltp_distinct_range` | 4.51ms | 4.36ms | 0.967× | 0.94% | PASS |
| file_reads | `oltp_index_scan` | 10.86ms | 7.27ms | 0.670× | 1.21% | PASS |
| file_reads | `select_random_points` | 28.14ms | 25.47ms | 0.905× | 0.93% | PASS |
| file_reads | `select_random_ranges` | 12.99ms | 8.90ms | 0.685× | 1.00% | PASS |
| file_reads | `covering_index_scan` | 10.53ms | 6.00ms | 0.569× | 1.14% | PASS |
| file_reads | `groupby_scan` | 31.01ms | 31.77ms | 1.024× | 0.74% | PASS |
| file_reads | `index_join` | 10.22ms | 9.78ms | 0.957× | 1.23% | PASS |
| file_reads | `index_join_scan` | 4.13ms | 4.85ms | 1.176× | 1.03% | PASS |
| file_reads | `types_table_scan` | 881.75ms | 986.48ms | 1.119× | 1.04% | PASS |
| file_reads | `table_scan` | 1.03s | 1.06s | 1.035× | 2.22% | PASS |
| file_reads | `oltp_read_only` | 218.56ms | 165.46ms | 0.757× | 1.28% | PASS |
| file_writes | `oltp_bulk_insert` | 237.81ms | 319.02ms | 1.341× | 3.64% | PASS |
| file_writes | `oltp_insert` | 21.47ms | 45.73ms | 2.130× | 11.60% | PASS |
| file_writes | `oltp_update_index` | 154.87ms | 165.12ms | 1.066× | 2.41% | PASS |
| file_writes | `oltp_update_non_index` | 135.62ms | 122.51ms | 0.903× | 2.70% | PASS |
| file_writes | `oltp_delete_insert` | 130.62ms | 135.96ms | 1.041× | 3.42% | PASS |
| file_writes | `oltp_write_only` | 90.46ms | 100.97ms | 1.116× | 2.58% | PASS |
| file_writes | `types_delete_insert` | 79.97ms | 82.11ms | 1.027× | 3.60% | PASS |
| file_writes | `oltp_read_write` | 140.36ms | 170.69ms | 1.216× | 1.72% | PASS |
| ac_reads | `oltp_point_select` | 46.81ms | 51.97ms | 1.110× | 0.81% | PASS |
| ac_reads | `oltp_range_select` | 17.91ms | 20.10ms | 1.123× | 1.21% | PASS |
| ac_reads | `oltp_sum_range` | 16.10ms | 17.62ms | 1.094× | 0.77% | PASS |
| ac_reads | `oltp_order_range` | 3.30ms | 3.47ms | 1.052× | 0.96% | PASS |
| ac_reads | `oltp_distinct_range` | 4.10ms | 4.36ms | 1.064× | 1.05% | PASS |
| ac_reads | `oltp_index_scan` | 6.30ms | 7.28ms | 1.155× | 0.61% | PASS |
| ac_reads | `select_random_points` | 23.84ms | 25.56ms | 1.072× | 1.69% | PASS |
| ac_reads | `select_random_ranges` | 8.36ms | 8.90ms | 1.065× | 0.79% | PASS |
| ac_reads | `covering_index_scan` | 5.97ms | 6.02ms | 1.009× | 0.94% | PASS |
| ac_reads | `groupby_scan` | 30.80ms | 31.97ms | 1.038× | 1.25% | PASS |
| ac_reads | `index_join` | 8.07ms | 9.89ms | 1.226× | 1.51% | PASS |
| ac_reads | `index_join_scan` | 3.79ms | 4.89ms | 1.292× | 1.29% | PASS |
| ac_reads | `types_table_scan` | 880.42ms | 985.88ms | 1.120× | 0.79% | PASS |
| ac_reads | `table_scan` | 1.00s | 1.06s | 1.052× | 0.93% | PASS |
| ac_reads | `oltp_read_only` | 145.75ms | 163.37ms | 1.121× | 0.73% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 20.76ms | 50.90ms | 2.452× | 10.52% | PASS |
| ac_writes | `oltp_insert_ac` | 23.36ms | 72.27ms | 3.093× | 7.34% | PASS |
| ac_writes | `oltp_update_index_ac` | 25.02ms | 80.12ms | 3.202× | 6.50% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 19.30ms | 63.81ms | 3.307× | 10.67% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 22.39ms | 74.02ms | 3.306× | 5.72% | PASS |
| ac_writes | `oltp_write_only_ac` | 22.59ms | 74.69ms | 3.307× | 9.04% | PASS |
| ac_writes | `types_delete_insert_ac` | 23.97ms | 63.61ms | 2.653× | 13.74% | PASS |
| ac_writes | `oltp_read_write_ac` | 26.15ms | 80.03ms | 3.060× | 6.05% | PASS |

</details>

## Version-control latency

Wall time: 1m 52s. Samples per benchmark: 101.

| Benchmark | Median | Ceiling | Ceiling used | MAD | Result |
|---|---:|---:|---:|---:|---|
| `status_clean_many_tables` | 61.30ms | 200.00ms | 30.7% | 0.36% | PASS |
| `status_dirty_many_tables` | 63.43ms | 200.00ms | 31.7% | 0.32% | PASS |
| `diff_regular_working_one_table` | 57.80ms | 150.00ms | 38.5% | 0.41% | PASS |
| `diff_regular_working_many_tables` | 67.46ms | 200.00ms | 33.7% | 0.30% | PASS |
| `diff_stat_working_many_tables` | 67.54ms | 200.00ms | 33.8% | 0.32% | PASS |
| `diff_schema_working_many_tables` | 67.92ms | 200.00ms | 34.0% | 0.29% | PASS |
| `branch_list_many_branches` | 15.64ms | 100.00ms | 15.6% | 0.93% | PASS |
| `branch_create_delete` | 22.98ms | 100.00ms | 23.0% | 5.33% | PASS |
| `checkout_branch_clean` | 86.18ms | 200.00ms | 43.1% | 6.44% | PASS |
| `merge_data_no_conflicts` | 30.02ms | 150.00ms | 20.0% | 4.42% | PASS |
| `merge_schema_no_conflicts` | 15.25ms | 100.00ms | 15.3% | 1.89% | PASS |
| `merge_data_conflicts` | 93.84ms | 250.00ms | 37.5% | 0.30% | PASS |
| `merge_data_conflicts_with_resolve` | 94.03ms | 250.00ms | 37.6% | 0.26% | PASS |

Version-control ceiling result: **PASS**.

## Reproducing

The workload definitions live in `test/sysbench_compare*.sh` and `test/vc_perf_ceiling.sh`. The nightly workflow retains the complete raw samples and generated reports as Actions artifacts for 30 days.
