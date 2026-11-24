# DoltLite Performance Report

> Nightly result: **PASS**
>
> Generated: 2026-11-24 21:52 UTC
>
> Commit: [`c741ef549a0c986248e405c3eee0625ff3b55613`](https://github.com/dolthub/doltlite/commit/c741ef549a0c986248e405c3eee0625ff3b55613)
>
> Runner: ubuntu26 20261116.202.1
>
> [GitHub Actions run](https://github.com/mannyrivera2010/doltlite/actions/runs/45479160160)

This report compares optimized DoltLite against stock SQLite on the same GitHub-hosted runner. Baseline and candidate execution order alternates on each repetition. Reported timings are medians; MAD is the median absolute deviation and describes run-to-run noise.

## SQL workload summary

| Key shape | Workloads | Samples/workload | Wall time | SQLite median total | DoltLite median total | Ratio | Median paired-ratio MAD | Result |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| int | 69 | 55 | 1h 12m 50s | 9.07s | 11.61s | 1.280× | 1.55% | **PASS** |
| textpk | 69 | 55 | 1h 26m 35s | 9.19s | 10.68s | 1.162× | 2.17% | **PASS** |
| blobpk | 69 | 55 | 1h 31m 50s | 9.75s | 11.80s | 1.209× | 1.77% | **PASS** |
| compositepk | 69 | 55 | 57m 3s | 7.63s | 8.28s | 1.086× | 1.84% | **PASS** |

The absolute ceiling is 2.5× per ordinary workload and 2.0× for a section average. Durable autocommit writes use 10.0× and 5.0× ceilings respectively.

<details>
<summary>int workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 24.66ms | 29.27ms | 1.187× | 1.60% | PASS |
| mem_reads | `oltp_range_select` | 11.05ms | 12.42ms | 1.124× | 1.55% | PASS |
| mem_reads | `oltp_sum_range` | 9.86ms | 12.21ms | 1.238× | 1.05% | PASS |
| mem_reads | `oltp_order_range` | 2.76ms | 3.11ms | 1.126× | 1.09% | PASS |
| mem_reads | `oltp_distinct_range` | 3.70ms | 4.20ms | 1.136× | 1.22% | PASS |
| mem_reads | `oltp_index_scan` | 3.83ms | 5.12ms | 1.336× | 1.76% | PASS |
| mem_reads | `select_random_points` | 10.42ms | 11.24ms | 1.079× | 3.17% | PASS |
| mem_reads | `select_random_ranges` | 3.15ms | 4.00ms | 1.270× | 2.28% | PASS |
| mem_reads | `covering_index_scan` | 4.10ms | 4.16ms | 1.014× | 1.99% | PASS |
| mem_reads | `groupby_scan` | 31.27ms | 36.00ms | 1.151× | 2.22% | PASS |
| mem_reads | `index_join` | 6.00ms | 8.32ms | 1.387× | 2.66% | PASS |
| mem_reads | `index_join_scan` | 3.41ms | 4.69ms | 1.376× | 1.39% | PASS |
| mem_reads | `types_table_scan` | 1.03s | 1.31s | 1.265× | 0.58% | PASS |
| mem_reads | `table_scan` | 1.26s | 1.47s | 1.162× | 1.03% | PASS |
| mem_reads | `oltp_read_only` | 116.40ms | 130.05ms | 1.117× | 0.75% | PASS |
| mem_writes | `oltp_bulk_insert` | 176.61ms | 252.19ms | 1.428× | 1.33% | PASS |
| mem_writes | `oltp_insert` | 15.06ms | 27.93ms | 1.855× | 0.96% | PASS |
| mem_writes | `oltp_update_index` | 49.08ms | 104.87ms | 2.137× | 0.90% | PASS |
| mem_writes | `oltp_update_non_index` | 33.37ms | 60.74ms | 1.820× | 1.20% | PASS |
| mem_writes | `oltp_delete_insert` | 43.33ms | 80.20ms | 1.851× | 0.83% | PASS |
| mem_writes | `oltp_write_only` | 21.60ms | 46.75ms | 2.165× | 1.32% | PASS |
| mem_writes | `types_delete_insert` | 24.46ms | 42.07ms | 1.720× | 1.55% | PASS |
| mem_writes | `oltp_read_write` | 68.40ms | 111.74ms | 1.634× | 2.21% | PASS |
| file_reads | `oltp_point_select` | 92.44ms | 52.57ms | 0.569× | 0.94% | PASS |
| file_reads | `oltp_range_select` | 18.19ms | 14.86ms | 0.817× | 1.02% | PASS |
| file_reads | `oltp_sum_range` | 17.28ms | 14.74ms | 0.853× | 1.10% | PASS |
| file_reads | `oltp_order_range` | 3.68ms | 3.45ms | 0.939× | 1.74% | PASS |
| file_reads | `oltp_distinct_range` | 4.75ms | 4.57ms | 0.964× | 1.75% | PASS |
| file_reads | `oltp_index_scan` | 11.32ms | 7.91ms | 0.698× | 1.61% | PASS |
| file_reads | `select_random_points` | 18.60ms | 13.78ms | 0.741× | 1.99% | PASS |
| file_reads | `select_random_ranges` | 10.17ms | 6.39ms | 0.629× | 0.91% | PASS |
| file_reads | `covering_index_scan` | 11.38ms | 6.77ms | 0.595× | 2.00% | PASS |
| file_reads | `groupby_scan` | 32.50ms | 35.59ms | 1.095× | 2.65% | PASS |
| file_reads | `index_join` | 10.21ms | 10.05ms | 0.985× | 1.53% | PASS |
| file_reads | `index_join_scan` | 4.41ms | 5.07ms | 1.151× | 1.42% | PASS |
| file_reads | `types_table_scan` | 1.03s | 1.33s | 1.289× | 0.51% | PASS |
| file_reads | `table_scan` | 1.15s | 1.43s | 1.247× | 0.60% | PASS |
| file_reads | `oltp_read_only` | 205.67ms | 159.17ms | 0.774× | 0.72% | PASS |
| file_writes | `oltp_bulk_insert` | 188.28ms | 268.11ms | 1.424× | 0.99% | PASS |
| file_writes | `oltp_insert` | 21.82ms | 34.36ms | 1.575× | 1.69% | PASS |
| file_writes | `oltp_update_index` | 76.86ms | 131.02ms | 1.705× | 1.17% | PASS |
| file_writes | `oltp_update_non_index` | 57.99ms | 85.04ms | 1.466× | 2.27% | PASS |
| file_writes | `oltp_delete_insert` | 68.02ms | 104.28ms | 1.533× | 1.43% | PASS |
| file_writes | `oltp_write_only` | 45.41ms | 64.82ms | 1.427× | 2.39% | PASS |
| file_writes | `types_delete_insert` | 40.90ms | 52.70ms | 1.289× | 2.04% | PASS |
| file_writes | `oltp_read_write` | 97.05ms | 131.59ms | 1.356× | 2.45% | PASS |
| ac_reads | `oltp_point_select` | 46.80ms | 52.85ms | 1.129× | 1.11% | PASS |
| ac_reads | `oltp_range_select` | 13.99ms | 14.99ms | 1.072× | 1.37% | PASS |
| ac_reads | `oltp_sum_range` | 12.79ms | 14.88ms | 1.163× | 1.11% | PASS |
| ac_reads | `oltp_order_range` | 3.21ms | 3.44ms | 1.070× | 1.81% | PASS |
| ac_reads | `oltp_distinct_range` | 4.25ms | 4.59ms | 1.080× | 1.69% | PASS |
| ac_reads | `oltp_index_scan` | 6.83ms | 8.17ms | 1.196× | 1.01% | PASS |
| ac_reads | `select_random_points` | 15.29ms | 14.49ms | 0.948× | 2.16% | PASS |
| ac_reads | `select_random_ranges` | 5.65ms | 6.46ms | 1.142× | 1.00% | PASS |
| ac_reads | `covering_index_scan` | 6.95ms | 6.95ms | 1.000× | 1.76% | PASS |
| ac_reads | `groupby_scan` | 32.25ms | 36.37ms | 1.128× | 2.77% | PASS |
| ac_reads | `index_join` | 7.96ms | 10.47ms | 1.316× | 1.71% | PASS |
| ac_reads | `index_join_scan` | 4.02ms | 5.24ms | 1.305× | 2.28% | PASS |
| ac_reads | `types_table_scan` | 1.11s | 1.37s | 1.231× | 0.52% | PASS |
| ac_reads | `table_scan` | 1.27s | 1.47s | 1.161× | 0.89% | PASS |
| ac_reads | `oltp_read_only` | 148.79ms | 164.44ms | 1.105× | 1.19% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 22.07ms | 65.57ms | 2.970× | 7.85% | PASS |
| ac_writes | `oltp_insert_ac` | 24.24ms | 84.67ms | 3.493× | 7.33% | PASS |
| ac_writes | `oltp_update_index_ac` | 27.00ms | 99.40ms | 3.682× | 7.77% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 22.86ms | 77.33ms | 3.383× | 8.59% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 23.93ms | 90.09ms | 3.765× | 7.81% | PASS |
| ac_writes | `oltp_write_only_ac` | 25.70ms | 90.29ms | 3.513× | 8.12% | PASS |
| ac_writes | `types_delete_insert_ac` | 22.05ms | 78.66ms | 3.568× | 8.48% | PASS |
| ac_writes | `oltp_read_write_ac` | 29.89ms | 97.62ms | 3.266× | 6.11% | PASS |

</details>

<details>
<summary>textpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 27.20ms | 31.56ms | 1.161× | 1.64% | PASS |
| mem_reads | `oltp_range_select` | 12.52ms | 12.89ms | 1.030× | 1.44% | PASS |
| mem_reads | `oltp_sum_range` | 11.99ms | 12.23ms | 1.020× | 1.12% | PASS |
| mem_reads | `oltp_order_range` | 2.80ms | 2.98ms | 1.061× | 2.22% | PASS |
| mem_reads | `oltp_distinct_range` | 3.72ms | 3.97ms | 1.067× | 1.48% | PASS |
| mem_reads | `oltp_index_scan` | 4.14ms | 5.40ms | 1.303× | 1.75% | PASS |
| mem_reads | `select_random_points` | 16.70ms | 19.46ms | 1.165× | 2.19% | PASS |
| mem_reads | `select_random_ranges` | 3.39ms | 4.43ms | 1.305× | 3.02% | PASS |
| mem_reads | `covering_index_scan` | 3.81ms | 3.88ms | 1.018× | 2.74% | PASS |
| mem_reads | `groupby_scan` | 33.25ms | 33.76ms | 1.015× | 1.15% | PASS |
| mem_reads | `index_join` | 6.62ms | 8.42ms | 1.273× | 2.35% | PASS |
| mem_reads | `index_join_scan` | 4.34ms | 5.15ms | 1.188× | 1.81% | PASS |
| mem_reads | `types_table_scan` | 1.02s | 1.16s | 1.135× | 1.49% | PASS |
| mem_reads | `table_scan` | 1.21s | 1.26s | 1.047× | 1.80% | PASS |
| mem_reads | `oltp_read_only` | 107.51ms | 120.48ms | 1.121× | 1.48% | PASS |
| mem_writes | `oltp_bulk_insert` | 179.98ms | 278.18ms | 1.546× | 1.28% | PASS |
| mem_writes | `oltp_insert` | 18.35ms | 33.83ms | 1.844× | 2.36% | PASS |
| mem_writes | `oltp_update_index` | 64.25ms | 127.16ms | 1.979× | 1.33% | PASS |
| mem_writes | `oltp_update_non_index` | 42.56ms | 78.52ms | 1.845× | 1.45% | PASS |
| mem_writes | `oltp_delete_insert` | 44.07ms | 93.48ms | 2.121× | 1.28% | PASS |
| mem_writes | `oltp_write_only` | 24.87ms | 55.76ms | 2.242× | 1.25% | PASS |
| mem_writes | `types_delete_insert` | 26.97ms | 48.46ms | 1.797× | 1.74% | PASS |
| mem_writes | `oltp_read_write` | 70.60ms | 118.37ms | 1.677× | 1.84% | PASS |
| file_reads | `oltp_point_select` | 54.02ms | 39.13ms | 0.724× | 1.81% | PASS |
| file_reads | `oltp_range_select` | 15.33ms | 13.61ms | 0.888× | 2.11% | PASS |
| file_reads | `oltp_sum_range` | 15.12ms | 13.08ms | 0.865× | 2.17% | PASS |
| file_reads | `oltp_order_range` | 3.16ms | 3.08ms | 0.976× | 2.68% | PASS |
| file_reads | `oltp_distinct_range` | 3.99ms | 4.02ms | 1.009× | 2.95% | PASS |
| file_reads | `oltp_index_scan` | 7.38ms | 6.53ms | 0.885× | 2.44% | PASS |
| file_reads | `select_random_points` | 20.37ms | 20.58ms | 1.010× | 1.83% | PASS |
| file_reads | `select_random_ranges` | 6.76ms | 5.68ms | 0.840× | 0.87% | PASS |
| file_reads | `covering_index_scan` | 7.79ms | 5.10ms | 0.655× | 1.34% | PASS |
| file_reads | `groupby_scan` | 33.03ms | 32.77ms | 0.992× | 1.33% | PASS |
| file_reads | `index_join` | 8.72ms | 9.58ms | 1.099× | 3.36% | PASS |
| file_reads | `index_join_scan` | 4.87ms | 5.53ms | 1.135× | 2.19% | PASS |
| file_reads | `types_table_scan` | 1.01s | 1.14s | 1.133× | 0.75% | PASS |
| file_reads | `table_scan` | 1.17s | 1.23s | 1.047× | 1.53% | PASS |
| file_reads | `oltp_read_only` | 142.96ms | 126.46ms | 0.885× | 1.26% | PASS |
| file_writes | `oltp_bulk_insert` | 230.31ms | 347.52ms | 1.509× | 3.32% | PASS |
| file_writes | `oltp_insert` | 61.14ms | 58.38ms | 0.955× | 3.38% | PASS |
| file_writes | `oltp_update_index` | 201.59ms | 214.81ms | 1.066× | 2.82% | PASS |
| file_writes | `oltp_update_non_index` | 147.56ms | 139.25ms | 0.944× | 6.15% | PASS |
| file_writes | `oltp_delete_insert` | 158.64ms | 165.47ms | 1.043× | 3.54% | PASS |
| file_writes | `oltp_write_only` | 117.90ms | 115.35ms | 0.978× | 3.57% | PASS |
| file_writes | `types_delete_insert` | 98.47ms | 85.28ms | 0.866× | 8.97% | PASS |
| file_writes | `oltp_read_write` | 161.16ms | 178.12ms | 1.105× | 2.56% | PASS |
| ac_reads | `oltp_point_select` | 34.34ms | 38.17ms | 1.112× | 1.48% | PASS |
| ac_reads | `oltp_range_select` | 13.37ms | 13.29ms | 0.994× | 1.53% | PASS |
| ac_reads | `oltp_sum_range` | 12.90ms | 12.65ms | 0.981× | 2.65% | PASS |
| ac_reads | `oltp_order_range` | 2.90ms | 2.98ms | 1.027× | 2.32% | PASS |
| ac_reads | `oltp_distinct_range` | 3.52ms | 3.67ms | 1.045× | 4.16% | PASS |
| ac_reads | `oltp_index_scan` | 5.27ms | 6.18ms | 1.174× | 3.04% | PASS |
| ac_reads | `select_random_points` | 17.67ms | 19.78ms | 1.119× | 2.15% | PASS |
| ac_reads | `select_random_ranges` | 4.53ms | 5.39ms | 1.189× | 1.93% | PASS |
| ac_reads | `covering_index_scan` | 5.60ms | 4.82ms | 0.861× | 3.06% | PASS |
| ac_reads | `groupby_scan` | 29.88ms | 29.91ms | 1.001× | 3.40% | PASS |
| ac_reads | `index_join` | 7.40ms | 8.69ms | 1.175× | 5.14% | PASS |
| ac_reads | `index_join_scan` | 4.59ms | 5.35ms | 1.165× | 2.09% | PASS |
| ac_reads | `types_table_scan` | 982.66ms | 1.12s | 1.138× | 0.94% | PASS |
| ac_reads | `table_scan` | 1.12s | 1.17s | 1.045× | 1.25% | PASS |
| ac_reads | `oltp_read_only` | 108.42ms | 120.20ms | 1.109× | 2.10% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 24.69ms | 64.86ms | 2.627× | 6.07% | PASS |
| ac_writes | `oltp_insert_ac` | 27.32ms | 75.55ms | 2.765× | 3.97% | PASS |
| ac_writes | `oltp_update_index_ac` | 28.42ms | 90.58ms | 3.188× | 4.31% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 25.22ms | 73.99ms | 2.934× | 3.09% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 27.25ms | 85.73ms | 3.147× | 4.18% | PASS |
| ac_writes | `oltp_write_only_ac` | 27.25ms | 83.76ms | 3.074× | 4.56% | PASS |
| ac_writes | `types_delete_insert_ac` | 25.15ms | 76.53ms | 3.043× | 9.12% | PASS |
| ac_writes | `oltp_read_write_ac` | 30.68ms | 89.31ms | 2.911× | 3.26% | PASS |

</details>

<details>
<summary>blobpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 31.23ms | 37.69ms | 1.207× | 1.81% | PASS |
| mem_reads | `oltp_range_select` | 14.24ms | 14.37ms | 1.008× | 1.92% | PASS |
| mem_reads | `oltp_sum_range` | 12.07ms | 13.87ms | 1.149× | 1.55% | PASS |
| mem_reads | `oltp_order_range` | 3.00ms | 3.23ms | 1.075× | 1.23% | PASS |
| mem_reads | `oltp_distinct_range` | 3.99ms | 4.30ms | 1.077× | 1.17% | PASS |
| mem_reads | `oltp_index_scan` | 4.51ms | 6.12ms | 1.357× | 2.05% | PASS |
| mem_reads | `select_random_points` | 18.45ms | 20.40ms | 1.106× | 3.32% | PASS |
| mem_reads | `select_random_ranges` | 4.06ms | 5.26ms | 1.295× | 1.77% | PASS |
| mem_reads | `covering_index_scan` | 4.33ms | 4.47ms | 1.031× | 2.80% | PASS |
| mem_reads | `groupby_scan` | 33.17ms | 35.37ms | 1.066× | 2.45% | PASS |
| mem_reads | `index_join` | 6.83ms | 9.53ms | 1.394× | 3.92% | PASS |
| mem_reads | `index_join_scan` | 4.39ms | 5.47ms | 1.247× | 3.21% | PASS |
| mem_reads | `types_table_scan` | 1.12s | 1.28s | 1.136× | 0.94% | PASS |
| mem_reads | `table_scan` | 1.34s | 1.37s | 1.023× | 0.96% | PASS |
| mem_reads | `oltp_read_only` | 126.93ms | 140.70ms | 1.108× | 1.24% | PASS |
| mem_writes | `oltp_bulk_insert` | 237.82ms | 361.50ms | 1.520× | 1.07% | PASS |
| mem_writes | `oltp_insert` | 20.10ms | 41.22ms | 2.051× | 1.64% | PASS |
| mem_writes | `oltp_update_index` | 71.81ms | 138.17ms | 1.924× | 3.19% | PASS |
| mem_writes | `oltp_update_non_index` | 50.64ms | 88.90ms | 1.756× | 1.63% | PASS |
| mem_writes | `oltp_delete_insert` | 50.77ms | 108.77ms | 2.142× | 2.15% | PASS |
| mem_writes | `oltp_write_only` | 28.89ms | 65.58ms | 2.270× | 2.23% | PASS |
| mem_writes | `types_delete_insert` | 33.40ms | 58.42ms | 1.749× | 1.85% | PASS |
| mem_writes | `oltp_read_write` | 90.56ms | 145.66ms | 1.608× | 2.47% | PASS |
| file_reads | `oltp_point_select` | 101.83ms | 62.32ms | 0.612× | 1.48% | PASS |
| file_reads | `oltp_range_select` | 21.97ms | 17.00ms | 0.774× | 1.77% | PASS |
| file_reads | `oltp_sum_range` | 19.94ms | 16.58ms | 0.831× | 1.10% | PASS |
| file_reads | `oltp_order_range` | 3.96ms | 3.56ms | 0.899× | 1.00% | PASS |
| file_reads | `oltp_distinct_range` | 4.99ms | 4.65ms | 0.931× | 1.59% | PASS |
| file_reads | `oltp_index_scan` | 12.13ms | 8.91ms | 0.735× | 1.59% | PASS |
| file_reads | `select_random_points` | 27.17ms | 23.95ms | 0.882× | 2.63% | PASS |
| file_reads | `select_random_ranges` | 11.32ms | 7.75ms | 0.684× | 1.40% | PASS |
| file_reads | `covering_index_scan` | 12.27ms | 7.26ms | 0.592× | 3.35% | PASS |
| file_reads | `groupby_scan` | 34.67ms | 37.23ms | 1.074× | 2.50% | PASS |
| file_reads | `index_join` | 11.15ms | 11.41ms | 1.024× | 3.74% | PASS |
| file_reads | `index_join_scan` | 5.40ms | 5.90ms | 1.092× | 2.40% | PASS |
| file_reads | `types_table_scan` | 1.06s | 1.25s | 1.180× | 1.13% | PASS |
| file_reads | `table_scan` | 1.25s | 1.35s | 1.081× | 2.30% | PASS |
| file_reads | `oltp_read_only` | 229.62ms | 176.61ms | 0.769× | 0.98% | PASS |
| file_writes | `oltp_bulk_insert` | 253.44ms | 385.38ms | 1.521× | 1.04% | PASS |
| file_writes | `oltp_insert` | 31.86ms | 53.75ms | 1.687× | 2.14% | PASS |
| file_writes | `oltp_update_index` | 106.78ms | 170.87ms | 1.600× | 1.51% | PASS |
| file_writes | `oltp_update_non_index` | 81.93ms | 114.55ms | 1.398× | 1.36% | PASS |
| file_writes | `oltp_delete_insert` | 83.52ms | 137.21ms | 1.643× | 1.36% | PASS |
| file_writes | `oltp_write_only` | 57.45ms | 89.40ms | 1.556× | 1.53% | PASS |
| file_writes | `types_delete_insert` | 53.69ms | 74.80ms | 1.393× | 1.33% | PASS |
| file_writes | `oltp_read_write` | 121.90ms | 169.16ms | 1.388× | 1.66% | PASS |
| ac_reads | `oltp_point_select` | 53.79ms | 62.00ms | 1.153× | 1.14% | PASS |
| ac_reads | `oltp_range_select` | 17.20ms | 16.99ms | 0.987× | 1.88% | PASS |
| ac_reads | `oltp_sum_range` | 15.33ms | 16.67ms | 1.087× | 2.03% | PASS |
| ac_reads | `oltp_order_range` | 3.47ms | 3.57ms | 1.030× | 1.64% | PASS |
| ac_reads | `oltp_distinct_range` | 4.45ms | 4.65ms | 1.046× | 1.45% | PASS |
| ac_reads | `oltp_index_scan` | 7.28ms | 8.91ms | 1.224× | 1.73% | PASS |
| ac_reads | `select_random_points` | 21.36ms | 23.62ms | 1.106× | 1.71% | PASS |
| ac_reads | `select_random_ranges` | 6.54ms | 7.74ms | 1.183× | 1.67% | PASS |
| ac_reads | `covering_index_scan` | 7.51ms | 7.21ms | 0.959× | 3.73% | PASS |
| ac_reads | `groupby_scan` | 33.79ms | 37.32ms | 1.105× | 1.76% | PASS |
| ac_reads | `index_join` | 8.77ms | 11.32ms | 1.291× | 3.44% | PASS |
| ac_reads | `index_join_scan` | 4.83ms | 5.87ms | 1.213× | 2.37% | PASS |
| ac_reads | `types_table_scan` | 1.07s | 1.25s | 1.170× | 1.40% | PASS |
| ac_reads | `table_scan` | 1.23s | 1.35s | 1.091× | 1.93% | PASS |
| ac_reads | `oltp_read_only` | 158.58ms | 175.44ms | 1.106× | 1.34% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 21.85ms | 64.42ms | 2.948× | 4.91% | PASS |
| ac_writes | `oltp_insert_ac` | 23.88ms | 85.92ms | 3.598× | 6.11% | PASS |
| ac_writes | `oltp_update_index_ac` | 26.25ms | 98.17ms | 3.740× | 4.61% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 21.83ms | 75.86ms | 3.475× | 4.50% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 23.90ms | 90.35ms | 3.781× | 6.76% | PASS |
| ac_writes | `oltp_write_only_ac` | 24.35ms | 87.84ms | 3.607× | 4.45% | PASS |
| ac_writes | `types_delete_insert_ac` | 21.55ms | 77.95ms | 3.617× | 8.61% | PASS |
| ac_writes | `oltp_read_write_ac` | 30.01ms | 97.63ms | 3.253× | 7.26% | PASS |

</details>

<details>
<summary>compositepk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 21.91ms | 26.04ms | 1.188× | 1.25% | PASS |
| mem_reads | `oltp_range_select` | 15.14ms | 15.07ms | 0.995× | 2.71% | PASS |
| mem_reads | `oltp_sum_range` | 14.65ms | 13.87ms | 0.946× | 2.54% | PASS |
| mem_reads | `oltp_order_range` | 2.85ms | 2.81ms | 0.985× | 3.52% | PASS |
| mem_reads | `oltp_distinct_range` | 3.51ms | 3.54ms | 1.008× | 2.15% | PASS |
| mem_reads | `oltp_index_scan` | 3.34ms | 4.67ms | 1.399× | 2.24% | PASS |
| mem_reads | `select_random_points` | 20.31ms | 23.35ms | 1.150× | 1.32% | PASS |
| mem_reads | `select_random_ranges` | 5.51ms | 6.34ms | 1.152× | 1.73% | PASS |
| mem_reads | `covering_index_scan` | 2.60ms | 3.14ms | 1.206× | 2.52% | PASS |
| mem_reads | `groupby_scan` | 27.36ms | 28.03ms | 1.024× | 4.04% | PASS |
| mem_reads | `index_join` | 5.96ms | 8.42ms | 1.413× | 1.57% | PASS |
| mem_reads | `index_join_scan` | 3.10ms | 4.74ms | 1.529× | 4.54% | PASS |
| mem_reads | `types_table_scan` | 799.95ms | 893.75ms | 1.117× | 1.41% | PASS |
| mem_reads | `table_scan` | 1.11s | 989.48ms | 0.891× | 10.63% | PASS |
| mem_reads | `oltp_read_only` | 111.25ms | 119.21ms | 1.072× | 2.00% | PASS |
| mem_writes | `oltp_bulk_insert` | 144.39ms | 209.79ms | 1.453× | 0.63% | PASS |
| mem_writes | `oltp_insert` | 12.22ms | 23.78ms | 1.946× | 0.44% | PASS |
| mem_writes | `oltp_update_index` | 50.17ms | 95.18ms | 1.897× | 3.65% | PASS |
| mem_writes | `oltp_update_non_index` | 35.81ms | 63.78ms | 1.781× | 3.47% | PASS |
| mem_writes | `oltp_delete_insert` | 36.05ms | 72.93ms | 2.023× | 2.40% | PASS |
| mem_writes | `oltp_write_only` | 19.79ms | 43.72ms | 2.210× | 3.02% | PASS |
| mem_writes | `types_delete_insert` | 22.40ms | 39.26ms | 1.753× | 3.74% | PASS |
| mem_writes | `oltp_read_write` | 76.64ms | 112.94ms | 1.474× | 2.37% | PASS |
| file_reads | `oltp_point_select` | 45.84ms | 34.57ms | 0.754× | 1.27% | PASS |
| file_reads | `oltp_range_select` | 17.49ms | 15.47ms | 0.885× | 1.20% | PASS |
| file_reads | `oltp_sum_range` | 17.04ms | 14.64ms | 0.859× | 0.98% | PASS |
| file_reads | `oltp_order_range` | 2.96ms | 2.89ms | 0.976× | 2.10% | PASS |
| file_reads | `oltp_distinct_range` | 3.65ms | 3.56ms | 0.977× | 1.69% | PASS |
| file_reads | `oltp_index_scan` | 5.76ms | 5.60ms | 0.973× | 1.51% | PASS |
| file_reads | `select_random_points` | 23.18ms | 25.05ms | 1.081× | 0.98% | PASS |
| file_reads | `select_random_ranges` | 7.62ms | 6.99ms | 0.917× | 1.05% | PASS |
| file_reads | `covering_index_scan` | 4.91ms | 3.92ms | 0.798× | 0.94% | PASS |
| file_reads | `groupby_scan` | 26.06ms | 27.91ms | 1.071× | 0.40% | PASS |
| file_reads | `index_join` | 7.25ms | 9.14ms | 1.261× | 1.39% | PASS |
| file_reads | `index_join_scan` | 3.41ms | 4.87ms | 1.429× | 2.06% | PASS |
| file_reads | `types_table_scan` | 992.38ms | 932.10ms | 0.939× | 3.00% | PASS |
| file_reads | `table_scan` | 1.23s | 1.02s | 0.825× | 5.65% | PASS |
| file_reads | `oltp_read_only` | 138.56ms | 126.83ms | 0.915× | 0.70% | PASS |
| file_writes | `oltp_bulk_insert` | 153.56ms | 224.14ms | 1.460× | 0.94% | PASS |
| file_writes | `oltp_insert` | 15.84ms | 29.92ms | 1.888× | 1.33% | PASS |
| file_writes | `oltp_update_index` | 63.88ms | 103.82ms | 1.625× | 1.84% | PASS |
| file_writes | `oltp_update_non_index` | 47.88ms | 71.97ms | 1.503× | 2.02% | PASS |
| file_writes | `oltp_delete_insert` | 48.37ms | 81.94ms | 1.694× | 1.58% | PASS |
| file_writes | `oltp_write_only` | 30.83ms | 52.89ms | 1.715× | 1.40% | PASS |
| file_writes | `types_delete_insert` | 30.64ms | 45.78ms | 1.494× | 1.69% | PASS |
| file_writes | `oltp_read_write` | 86.02ms | 118.74ms | 1.380× | 1.34% | PASS |
| ac_reads | `oltp_point_select` | 29.80ms | 34.01ms | 1.141× | 0.92% | PASS |
| ac_reads | `oltp_range_select` | 15.92ms | 15.41ms | 0.968× | 1.22% | PASS |
| ac_reads | `oltp_sum_range` | 15.34ms | 14.56ms | 0.950× | 1.09% | PASS |
| ac_reads | `oltp_order_range` | 2.79ms | 2.87ms | 1.026× | 1.99% | PASS |
| ac_reads | `oltp_distinct_range` | 3.51ms | 3.56ms | 1.013× | 1.59% | PASS |
| ac_reads | `oltp_index_scan` | 4.39ms | 5.55ms | 1.266× | 2.68% | PASS |
| ac_reads | `select_random_points` | 21.78ms | 25.24ms | 1.159× | 1.22% | PASS |
| ac_reads | `select_random_ranges` | 6.10ms | 6.94ms | 1.138× | 1.06% | PASS |
| ac_reads | `covering_index_scan` | 3.50ms | 3.88ms | 1.109× | 1.52% | PASS |
| ac_reads | `groupby_scan` | 25.75ms | 27.82ms | 1.080× | 0.43% | PASS |
| ac_reads | `index_join` | 6.59ms | 8.90ms | 1.350× | 1.78% | PASS |
| ac_reads | `index_join_scan` | 3.29ms | 4.79ms | 1.456× | 2.50% | PASS |
| ac_reads | `types_table_scan` | 805.54ms | 904.02ms | 1.122× | 2.33% | PASS |
| ac_reads | `table_scan` | 930.03ms | 994.43ms | 1.069× | 2.58% | PASS |
| ac_reads | `oltp_read_only` | 118.54ms | 124.84ms | 1.053× | 0.90% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 8.90ms | 31.37ms | 3.525× | 4.31% | PASS |
| ac_writes | `oltp_insert_ac` | 10.18ms | 43.69ms | 4.290× | 5.91% | PASS |
| ac_writes | `oltp_update_index_ac` | 10.98ms | 50.78ms | 4.624× | 6.46% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 9.14ms | 37.45ms | 4.099× | 5.39% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 10.03ms | 45.91ms | 4.576× | 4.88% | PASS |
| ac_writes | `oltp_write_only_ac` | 10.28ms | 45.28ms | 4.405× | 5.98% | PASS |
| ac_writes | `types_delete_insert_ac` | 8.68ms | 38.28ms | 4.411× | 7.42% | PASS |
| ac_writes | `oltp_read_write_ac` | 13.61ms | 50.08ms | 3.679× | 4.01% | PASS |

</details>

## Version-control latency

Wall time: 2m 10s. Samples per benchmark: 101.

| Benchmark | Median | Ceiling | Ceiling used | MAD | Result |
|---|---:|---:|---:|---:|---|
| `status_clean_many_tables` | 79.76ms | 200.00ms | 39.9% | 0.49% | PASS |
| `status_dirty_many_tables` | 82.53ms | 200.00ms | 41.3% | 0.69% | PASS |
| `diff_regular_working_one_table` | 75.71ms | 150.00ms | 50.5% | 0.45% | PASS |
| `diff_regular_working_many_tables` | 88.90ms | 200.00ms | 44.4% | 0.44% | PASS |
| `diff_stat_working_many_tables` | 89.02ms | 200.00ms | 44.5% | 0.52% | PASS |
| `diff_schema_working_many_tables` | 89.03ms | 200.00ms | 44.5% | 0.48% | PASS |
| `branch_list_many_branches` | 20.41ms | 100.00ms | 20.4% | 1.84% | PASS |
| `branch_create_delete` | 22.31ms | 100.00ms | 22.3% | 1.69% | PASS |
| `checkout_branch_clean` | 52.32ms | 200.00ms | 26.2% | 0.76% | PASS |
| `merge_data_no_conflicts` | 26.33ms | 150.00ms | 17.6% | 1.48% | PASS |
| `merge_schema_no_conflicts` | 19.24ms | 100.00ms | 19.2% | 1.98% | PASS |
| `merge_data_conflicts` | 111.26ms | 250.00ms | 44.5% | 0.38% | PASS |
| `merge_data_conflicts_with_resolve` | 111.44ms | 250.00ms | 44.6% | 0.30% | PASS |

Version-control ceiling result: **PASS**.

## Reproducing

The workload definitions live in `test/sysbench_compare*.sh` and `test/vc_perf_ceiling.sh`. The nightly workflow retains the complete raw samples and generated reports as Actions artifacts for 30 days.
