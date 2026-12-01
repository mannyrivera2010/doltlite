# DoltLite Performance Report

> Nightly result: **PASS**
>
> Generated: 2026-12-01 00:26 UTC
>
> Commit: [`c741ef549a0c986248e405c3eee0625ff3b55613`](https://github.com/dolthub/doltlite/commit/c741ef549a0c986248e405c3eee0625ff3b55613)
>
> Runner: ubuntu26 20261122.9.1
>
> [GitHub Actions run](https://github.com/mannyrivera2010/doltlite/actions/runs/46530988827)

This report compares optimized DoltLite against stock SQLite on the same GitHub-hosted runner. Baseline and candidate execution order alternates on each repetition. Reported timings are medians; MAD is the median absolute deviation and describes run-to-run noise.

## SQL workload summary

| Key shape | Workloads | Samples/workload | Wall time | SQLite median total | DoltLite median total | Ratio | Median paired-ratio MAD | Result |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| int | 69 | 55 | 54m 36s | 6.50s | 7.29s | 1.121× | 2.41% | **PASS** |
| textpk | 69 | 55 | 1h 33m 39s | 10.81s | 11.67s | 1.080× | 1.06% | **PASS** |
| blobpk | 69 | 55 | 1h 31m 10s | 10.29s | 11.55s | 1.123× | 1.26% | **PASS** |
| compositepk | 69 | 55 | 1h 16m 28s | 8.44s | 9.59s | 1.136× | 1.29% | **PASS** |

The absolute ceiling is 2.5× per ordinary workload and 2.0× for a section average. Durable autocommit writes use 10.0× and 5.0× ceilings respectively.

<details>
<summary>int workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 19.14ms | 19.12ms | 0.999× | 1.48% | PASS |
| mem_reads | `oltp_range_select` | 6.76ms | 7.20ms | 1.065× | 2.99% | PASS |
| mem_reads | `oltp_sum_range` | 6.43ms | 7.43ms | 1.156× | 2.12% | PASS |
| mem_reads | `oltp_order_range` | 1.79ms | 1.84ms | 1.027× | 1.81% | PASS |
| mem_reads | `oltp_distinct_range` | 2.31ms | 2.37ms | 1.025× | 1.09% | PASS |
| mem_reads | `oltp_index_scan` | 2.89ms | 3.64ms | 1.262× | 3.46% | PASS |
| mem_reads | `select_random_points` | 11.41ms | 9.96ms | 0.873× | 2.42% | PASS |
| mem_reads | `select_random_ranges` | 2.39ms | 2.68ms | 1.121× | 1.79% | PASS |
| mem_reads | `covering_index_scan` | 2.37ms | 2.80ms | 1.184× | 2.81% | PASS |
| mem_reads | `groupby_scan` | 19.13ms | 20.15ms | 1.053× | 1.14% | PASS |
| mem_reads | `index_join` | 3.65ms | 4.47ms | 1.227× | 2.06% | PASS |
| mem_reads | `index_join_scan` | 2.41ms | 3.48ms | 1.444× | 5.95% | PASS |
| mem_reads | `types_table_scan` | 685.22ms | 757.13ms | 1.105× | 1.51% | PASS |
| mem_reads | `table_scan` | 854.09ms | 866.56ms | 1.015× | 4.51% | PASS |
| mem_reads | `oltp_read_only` | 70.28ms | 72.50ms | 1.032× | 2.56% | PASS |
| mem_writes | `oltp_bulk_insert` | 110.82ms | 157.32ms | 1.420× | 1.53% | PASS |
| mem_writes | `oltp_insert` | 9.67ms | 18.76ms | 1.941× | 1.99% | PASS |
| mem_writes | `oltp_update_index` | 32.38ms | 71.05ms | 2.194× | 1.76% | PASS |
| mem_writes | `oltp_update_non_index` | 22.07ms | 40.90ms | 1.853× | 2.23% | PASS |
| mem_writes | `oltp_delete_insert` | 27.51ms | 52.07ms | 1.893× | 2.91% | PASS |
| mem_writes | `oltp_write_only` | 14.13ms | 32.30ms | 2.286× | 3.40% | PASS |
| mem_writes | `types_delete_insert` | 17.07ms | 27.86ms | 1.632× | 3.18% | PASS |
| mem_writes | `oltp_read_write` | 37.01ms | 63.51ms | 1.716× | 1.37% | PASS |
| file_reads | `oltp_point_select` | 70.26ms | 35.87ms | 0.511× | 1.45% | PASS |
| file_reads | `oltp_range_select` | 12.34ms | 9.16ms | 0.743× | 1.52% | PASS |
| file_reads | `oltp_sum_range` | 11.90ms | 9.26ms | 0.778× | 1.99% | PASS |
| file_reads | `oltp_order_range` | 2.37ms | 2.05ms | 0.864× | 1.26% | PASS |
| file_reads | `oltp_distinct_range` | 2.90ms | 2.57ms | 0.887× | 1.43% | PASS |
| file_reads | `oltp_index_scan` | 8.67ms | 5.68ms | 0.655× | 1.70% | PASS |
| file_reads | `select_random_points` | 16.08ms | 10.82ms | 0.673× | 2.52% | PASS |
| file_reads | `select_random_ranges` | 7.72ms | 4.36ms | 0.566× | 1.56% | PASS |
| file_reads | `covering_index_scan` | 8.47ms | 4.37ms | 0.516× | 1.13% | PASS |
| file_reads | `groupby_scan` | 19.50ms | 20.00ms | 1.026× | 1.41% | PASS |
| file_reads | `index_join` | 7.12ms | 5.86ms | 0.823× | 1.34% | PASS |
| file_reads | `index_join_scan` | 3.03ms | 3.77ms | 1.243× | 2.99% | PASS |
| file_reads | `types_table_scan` | 700.91ms | 770.19ms | 1.099× | 0.82% | PASS |
| file_reads | `table_scan` | 784.60ms | 834.04ms | 1.063× | 1.72% | PASS |
| file_reads | `oltp_read_only` | 133.72ms | 89.72ms | 0.671× | 2.41% | PASS |
| file_writes | `oltp_bulk_insert` | 146.51ms | 204.52ms | 1.396× | 3.32% | PASS |
| file_writes | `oltp_insert` | 19.81ms | 28.04ms | 1.415× | 1.00% | PASS |
| file_writes | `oltp_update_index` | 121.68ms | 128.48ms | 1.056× | 2.42% | PASS |
| file_writes | `oltp_update_non_index` | 100.91ms | 88.83ms | 0.880× | 1.71% | PASS |
| file_writes | `oltp_delete_insert` | 106.26ms | 108.12ms | 1.018× | 3.00% | PASS |
| file_writes | `oltp_write_only` | 71.41ms | 74.01ms | 1.036× | 4.24% | PASS |
| file_writes | `types_delete_insert` | 60.93ms | 53.37ms | 0.876× | 4.26% | PASS |
| file_writes | `oltp_read_write` | 101.63ms | 108.54ms | 1.068× | 6.34% | PASS |
| ac_reads | `oltp_point_select` | 33.51ms | 35.70ms | 1.065× | 1.99% | PASS |
| ac_reads | `oltp_range_select` | 8.37ms | 8.97ms | 1.071× | 4.10% | PASS |
| ac_reads | `oltp_sum_range` | 8.47ms | 9.41ms | 1.111× | 3.88% | PASS |
| ac_reads | `oltp_order_range` | 2.06ms | 2.05ms | 0.999× | 2.17% | PASS |
| ac_reads | `oltp_distinct_range` | 2.51ms | 2.48ms | 0.989× | 2.37% | PASS |
| ac_reads | `oltp_index_scan` | 5.21ms | 5.74ms | 1.100× | 1.74% | PASS |
| ac_reads | `select_random_points` | 12.80ms | 11.31ms | 0.883× | 4.16% | PASS |
| ac_reads | `select_random_ranges` | 4.35ms | 4.61ms | 1.059× | 1.83% | PASS |
| ac_reads | `covering_index_scan` | 5.05ms | 5.16ms | 1.022× | 2.74% | PASS |
| ac_reads | `groupby_scan` | 20.45ms | 21.32ms | 1.043× | 2.42% | PASS |
| ac_reads | `index_join` | 6.14ms | 8.08ms | 1.317× | 8.51% | PASS |
| ac_reads | `index_join_scan` | 3.13ms | 4.46ms | 1.426× | 12.17% | PASS |
| ac_reads | `types_table_scan` | 736.90ms | 798.31ms | 1.083× | 1.01% | PASS |
| ac_reads | `table_scan` | 904.72ms | 888.99ms | 0.983× | 1.37% | PASS |
| ac_reads | `oltp_read_only` | 94.38ms | 97.00ms | 1.028× | 2.53% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 20.11ms | 54.14ms | 2.692× | 4.68% | PASS |
| ac_writes | `oltp_insert_ac` | 21.93ms | 66.15ms | 3.017× | 4.28% | PASS |
| ac_writes | `oltp_update_index_ac` | 23.36ms | 77.59ms | 3.321× | 5.98% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 20.30ms | 60.15ms | 2.963× | 4.88% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 21.45ms | 68.83ms | 3.209× | 3.42% | PASS |
| ac_writes | `oltp_write_only_ac` | 21.73ms | 68.12ms | 3.136× | 3.17% | PASS |
| ac_writes | `types_delete_insert_ac` | 19.78ms | 68.59ms | 3.468× | 5.71% | PASS |
| ac_writes | `oltp_read_write_ac` | 24.85ms | 76.77ms | 3.089× | 4.94% | PASS |

</details>

<details>
<summary>textpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 27.34ms | 31.66ms | 1.158× | 1.16% | PASS |
| mem_reads | `oltp_range_select` | 12.70ms | 12.91ms | 1.017× | 1.00% | PASS |
| mem_reads | `oltp_sum_range` | 12.40ms | 12.38ms | 0.999× | 1.06% | PASS |
| mem_reads | `oltp_order_range` | 2.85ms | 3.01ms | 1.057× | 1.08% | PASS |
| mem_reads | `oltp_distinct_range` | 3.71ms | 3.97ms | 1.068× | 1.45% | PASS |
| mem_reads | `oltp_index_scan` | 4.20ms | 5.56ms | 1.325× | 1.19% | PASS |
| mem_reads | `select_random_points` | 17.50ms | 19.98ms | 1.142× | 1.21% | PASS |
| mem_reads | `select_random_ranges` | 3.49ms | 4.69ms | 1.344× | 0.94% | PASS |
| mem_reads | `covering_index_scan` | 3.94ms | 4.08ms | 1.034× | 1.44% | PASS |
| mem_reads | `groupby_scan` | 33.77ms | 33.88ms | 1.003× | 0.67% | PASS |
| mem_reads | `index_join` | 6.69ms | 9.04ms | 1.351× | 1.29% | PASS |
| mem_reads | `index_join_scan` | 4.39ms | 5.31ms | 1.210× | 1.09% | PASS |
| mem_reads | `types_table_scan` | 1.14s | 1.22s | 1.070× | 1.16% | PASS |
| mem_reads | `table_scan` | 1.42s | 1.33s | 0.938× | 1.27% | PASS |
| mem_reads | `oltp_read_only` | 114.34ms | 124.37ms | 1.088× | 0.84% | PASS |
| mem_writes | `oltp_bulk_insert` | 181.94ms | 285.11ms | 1.567× | 0.44% | PASS |
| mem_writes | `oltp_insert` | 18.96ms | 34.80ms | 1.836× | 0.68% | PASS |
| mem_writes | `oltp_update_index` | 65.75ms | 130.25ms | 1.981× | 0.72% | PASS |
| mem_writes | `oltp_update_non_index` | 43.44ms | 80.32ms | 1.849× | 1.01% | PASS |
| mem_writes | `oltp_delete_insert` | 45.59ms | 96.88ms | 2.125× | 1.15% | PASS |
| mem_writes | `oltp_write_only` | 25.59ms | 58.15ms | 2.272× | 1.11% | PASS |
| mem_writes | `types_delete_insert` | 28.23ms | 51.27ms | 1.816× | 1.00% | PASS |
| mem_writes | `oltp_read_write` | 78.02ms | 126.12ms | 1.617× | 0.98% | PASS |
| file_reads | `oltp_point_select` | 57.43ms | 41.16ms | 0.717× | 0.80% | PASS |
| file_reads | `oltp_range_select` | 16.38ms | 14.05ms | 0.858× | 0.74% | PASS |
| file_reads | `oltp_sum_range` | 15.98ms | 13.52ms | 0.846× | 1.21% | PASS |
| file_reads | `oltp_order_range` | 3.34ms | 3.17ms | 0.950× | 1.16% | PASS |
| file_reads | `oltp_distinct_range` | 4.23ms | 4.13ms | 0.977× | 0.86% | PASS |
| file_reads | `oltp_index_scan` | 7.79ms | 6.73ms | 0.864× | 0.76% | PASS |
| file_reads | `select_random_points` | 21.34ms | 21.28ms | 0.997× | 0.74% | PASS |
| file_reads | `select_random_ranges` | 6.82ms | 5.73ms | 0.840× | 1.12% | PASS |
| file_reads | `covering_index_scan` | 8.03ms | 5.22ms | 0.650× | 0.90% | PASS |
| file_reads | `groupby_scan` | 34.50ms | 34.13ms | 0.989× | 0.42% | PASS |
| file_reads | `index_join` | 9.39ms | 9.98ms | 1.063× | 1.05% | PASS |
| file_reads | `index_join_scan` | 5.00ms | 5.67ms | 1.135× | 0.99% | PASS |
| file_reads | `types_table_scan` | 1.12s | 1.22s | 1.088× | 1.16% | PASS |
| file_reads | `table_scan` | 1.40s | 1.33s | 0.950× | 1.44% | PASS |
| file_reads | `oltp_read_only` | 159.00ms | 138.10ms | 0.869× | 0.97% | PASS |
| file_writes | `oltp_bulk_insert` | 254.30ms | 376.68ms | 1.481× | 2.67% | PASS |
| file_writes | `oltp_insert` | 80.45ms | 64.50ms | 0.802× | 0.95% | PASS |
| file_writes | `oltp_update_index` | 227.38ms | 233.90ms | 1.029× | 1.80% | PASS |
| file_writes | `oltp_update_non_index` | 170.71ms | 157.69ms | 0.924× | 0.68% | PASS |
| file_writes | `oltp_delete_insert` | 185.63ms | 186.04ms | 1.002× | 0.96% | PASS |
| file_writes | `oltp_write_only` | 143.77ms | 123.95ms | 0.862× | 1.06% | PASS |
| file_writes | `types_delete_insert` | 104.01ms | 102.98ms | 0.990× | 8.03% | PASS |
| file_writes | `oltp_read_write` | 197.97ms | 192.45ms | 0.972× | 1.11% | PASS |
| ac_reads | `oltp_point_select` | 36.89ms | 41.26ms | 1.119× | 0.94% | PASS |
| ac_reads | `oltp_range_select` | 14.27ms | 14.17ms | 0.993× | 0.91% | PASS |
| ac_reads | `oltp_sum_range` | 14.01ms | 13.55ms | 0.967× | 1.10% | PASS |
| ac_reads | `oltp_order_range` | 3.12ms | 3.18ms | 1.019× | 1.12% | PASS |
| ac_reads | `oltp_distinct_range` | 3.99ms | 4.15ms | 1.039× | 1.00% | PASS |
| ac_reads | `oltp_index_scan` | 5.84ms | 6.76ms | 1.158× | 0.96% | PASS |
| ac_reads | `select_random_points` | 19.50ms | 21.48ms | 1.102× | 0.94% | PASS |
| ac_reads | `select_random_ranges` | 4.84ms | 5.73ms | 1.185× | 0.88% | PASS |
| ac_reads | `covering_index_scan` | 5.98ms | 5.23ms | 0.875× | 0.92% | PASS |
| ac_reads | `groupby_scan` | 34.32ms | 34.19ms | 0.996× | 0.61% | PASS |
| ac_reads | `index_join` | 8.46ms | 10.02ms | 1.184× | 0.86% | PASS |
| ac_reads | `index_join_scan` | 4.90ms | 5.73ms | 1.171× | 1.07% | PASS |
| ac_reads | `types_table_scan` | 1.20s | 1.24s | 1.037× | 1.42% | PASS |
| ac_reads | `table_scan` | 1.50s | 1.37s | 0.915× | 0.70% | PASS |
| ac_reads | `oltp_read_only` | 135.38ms | 142.47ms | 1.052× | 1.14% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 32.63ms | 80.27ms | 2.460× | 6.35% | PASS |
| ac_writes | `oltp_insert_ac` | 37.61ms | 91.78ms | 2.440× | 6.05% | PASS |
| ac_writes | `oltp_update_index_ac` | 39.05ms | 106.89ms | 2.737× | 5.41% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 32.64ms | 88.94ms | 2.725× | 7.95% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 36.78ms | 99.21ms | 2.697× | 4.54% | PASS |
| ac_writes | `oltp_write_only_ac` | 37.62ms | 102.61ms | 2.727× | 6.38% | PASS |
| ac_writes | `types_delete_insert_ac` | 29.37ms | 93.29ms | 3.176× | 6.20% | PASS |
| ac_writes | `oltp_read_write_ac` | 41.19ms | 106.46ms | 2.585× | 4.81% | PASS |

</details>

<details>
<summary>blobpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 26.92ms | 31.24ms | 1.160× | 1.06% | PASS |
| mem_reads | `oltp_range_select` | 12.03ms | 12.76ms | 1.061× | 0.59% | PASS |
| mem_reads | `oltp_sum_range` | 11.84ms | 12.17ms | 1.027× | 0.82% | PASS |
| mem_reads | `oltp_order_range` | 2.77ms | 2.97ms | 1.073× | 0.93% | PASS |
| mem_reads | `oltp_distinct_range` | 3.66ms | 3.94ms | 1.077× | 0.63% | PASS |
| mem_reads | `oltp_index_scan` | 4.16ms | 5.48ms | 1.316× | 1.09% | PASS |
| mem_reads | `select_random_points` | 17.51ms | 19.86ms | 1.134× | 1.32% | PASS |
| mem_reads | `select_random_ranges` | 3.42ms | 4.69ms | 1.369× | 0.92% | PASS |
| mem_reads | `covering_index_scan` | 3.62ms | 4.13ms | 1.140× | 1.28% | PASS |
| mem_reads | `groupby_scan` | 33.57ms | 33.93ms | 1.011× | 0.54% | PASS |
| mem_reads | `index_join` | 6.38ms | 9.17ms | 1.439× | 1.14% | PASS |
| mem_reads | `index_join_scan` | 3.83ms | 5.31ms | 1.387× | 1.08% | PASS |
| mem_reads | `types_table_scan` | 1.16s | 1.23s | 1.058× | 2.52% | PASS |
| mem_reads | `table_scan` | 1.35s | 1.32s | 0.978× | 3.60% | PASS |
| mem_reads | `oltp_read_only` | 113.76ms | 123.86ms | 1.089× | 1.14% | PASS |
| mem_writes | `oltp_bulk_insert` | 187.33ms | 280.56ms | 1.498× | 0.37% | PASS |
| mem_writes | `oltp_insert` | 16.93ms | 34.40ms | 2.032× | 0.58% | PASS |
| mem_writes | `oltp_update_index` | 60.38ms | 126.07ms | 2.088× | 1.56% | PASS |
| mem_writes | `oltp_update_non_index` | 41.99ms | 77.05ms | 1.835× | 0.88% | PASS |
| mem_writes | `oltp_delete_insert` | 42.42ms | 94.41ms | 2.226× | 0.75% | PASS |
| mem_writes | `oltp_write_only` | 23.89ms | 57.61ms | 2.411× | 1.13% | PASS |
| mem_writes | `types_delete_insert` | 27.25ms | 49.45ms | 1.815× | 0.85% | PASS |
| mem_writes | `oltp_read_write` | 71.72ms | 122.20ms | 1.704× | 0.83% | PASS |
| file_reads | `oltp_point_select` | 56.96ms | 40.91ms | 0.718× | 1.12% | PASS |
| file_reads | `oltp_range_select` | 16.08ms | 14.02ms | 0.872× | 2.95% | PASS |
| file_reads | `oltp_sum_range` | 15.54ms | 13.36ms | 0.860× | 2.04% | PASS |
| file_reads | `oltp_order_range` | 3.25ms | 3.15ms | 0.972× | 1.08% | PASS |
| file_reads | `oltp_distinct_range` | 4.15ms | 4.13ms | 0.995× | 1.52% | PASS |
| file_reads | `oltp_index_scan` | 7.67ms | 6.64ms | 0.867× | 0.71% | PASS |
| file_reads | `select_random_points` | 20.91ms | 20.85ms | 0.997× | 0.86% | PASS |
| file_reads | `select_random_ranges` | 6.68ms | 5.66ms | 0.848× | 1.26% | PASS |
| file_reads | `covering_index_scan` | 7.41ms | 5.18ms | 0.699× | 1.35% | PASS |
| file_reads | `groupby_scan` | 34.10ms | 34.04ms | 0.998× | 0.52% | PASS |
| file_reads | `index_join` | 8.85ms | 10.12ms | 1.144× | 1.52% | PASS |
| file_reads | `index_join_scan` | 4.38ms | 5.58ms | 1.276× | 1.58% | PASS |
| file_reads | `types_table_scan` | 1.12s | 1.22s | 1.092× | 2.13% | PASS |
| file_reads | `table_scan` | 1.39s | 1.34s | 0.961× | 1.65% | PASS |
| file_reads | `oltp_read_only` | 156.30ms | 136.92ms | 0.876× | 1.04% | PASS |
| file_writes | `oltp_bulk_insert` | 253.67ms | 365.32ms | 1.440× | 1.14% | PASS |
| file_writes | `oltp_insert` | 47.21ms | 66.98ms | 1.419× | 3.67% | PASS |
| file_writes | `oltp_update_index` | 202.43ms | 225.10ms | 1.112× | 1.98% | PASS |
| file_writes | `oltp_update_non_index` | 157.24ms | 151.10ms | 0.961× | 1.53% | PASS |
| file_writes | `oltp_delete_insert` | 166.07ms | 178.52ms | 1.075× | 1.17% | PASS |
| file_writes | `oltp_write_only` | 121.33ms | 126.88ms | 1.046× | 0.96% | PASS |
| file_writes | `types_delete_insert` | 104.58ms | 104.63ms | 1.000× | 3.28% | PASS |
| file_writes | `oltp_read_write` | 174.35ms | 196.82ms | 1.129× | 2.07% | PASS |
| ac_reads | `oltp_point_select` | 36.28ms | 40.65ms | 1.121× | 1.26% | PASS |
| ac_reads | `oltp_range_select` | 13.40ms | 13.91ms | 1.038× | 1.06% | PASS |
| ac_reads | `oltp_sum_range` | 13.31ms | 13.29ms | 0.999× | 1.76% | PASS |
| ac_reads | `oltp_order_range` | 3.04ms | 3.16ms | 1.041× | 1.32% | PASS |
| ac_reads | `oltp_distinct_range` | 3.93ms | 4.12ms | 1.049× | 1.19% | PASS |
| ac_reads | `oltp_index_scan` | 5.66ms | 6.62ms | 1.170× | 1.00% | PASS |
| ac_reads | `select_random_points` | 18.85ms | 20.96ms | 1.112× | 1.98% | PASS |
| ac_reads | `select_random_ranges` | 4.69ms | 5.68ms | 1.211× | 1.44% | PASS |
| ac_reads | `covering_index_scan` | 5.29ms | 5.17ms | 0.977× | 1.29% | PASS |
| ac_reads | `groupby_scan` | 33.72ms | 34.04ms | 1.010× | 0.66% | PASS |
| ac_reads | `index_join` | 7.75ms | 9.93ms | 1.281× | 1.40% | PASS |
| ac_reads | `index_join_scan` | 4.21ms | 5.51ms | 1.308× | 0.98% | PASS |
| ac_reads | `types_table_scan` | 1.12s | 1.22s | 1.086× | 1.63% | PASS |
| ac_reads | `table_scan` | 1.33s | 1.32s | 0.988× | 2.54% | PASS |
| ac_reads | `oltp_read_only` | 126.08ms | 136.66ms | 1.084× | 0.88% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 30.95ms | 83.46ms | 2.697× | 6.19% | PASS |
| ac_writes | `oltp_insert_ac` | 33.16ms | 103.06ms | 3.108× | 7.28% | PASS |
| ac_writes | `oltp_update_index_ac` | 33.53ms | 108.00ms | 3.221× | 4.37% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 30.14ms | 88.01ms | 2.920× | 7.53% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 31.92ms | 102.54ms | 3.212× | 4.56% | PASS |
| ac_writes | `oltp_write_only_ac` | 31.76ms | 100.42ms | 3.162× | 5.77% | PASS |
| ac_writes | `types_delete_insert_ac` | 29.53ms | 93.21ms | 3.157× | 7.82% | PASS |
| ac_writes | `oltp_read_write_ac` | 36.03ms | 106.44ms | 2.954× | 4.41% | PASS |

</details>

<details>
<summary>compositepk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 27.29ms | 29.80ms | 1.092× | 1.83% | PASS |
| mem_reads | `oltp_range_select` | 16.40ms | 16.09ms | 0.981× | 1.54% | PASS |
| mem_reads | `oltp_sum_range` | 14.33ms | 15.40ms | 1.075× | 1.74% | PASS |
| mem_reads | `oltp_order_range` | 2.98ms | 3.03ms | 1.016× | 1.13% | PASS |
| mem_reads | `oltp_distinct_range` | 3.78ms | 3.82ms | 1.011× | 0.84% | PASS |
| mem_reads | `oltp_index_scan` | 3.76ms | 4.69ms | 1.249× | 2.36% | PASS |
| mem_reads | `select_random_points` | 21.19ms | 23.41ms | 1.105× | 1.80% | PASS |
| mem_reads | `select_random_ranges` | 5.96ms | 6.48ms | 1.088× | 1.16% | PASS |
| mem_reads | `covering_index_scan` | 3.33ms | 3.29ms | 0.989× | 2.50% | PASS |
| mem_reads | `groupby_scan` | 30.23ms | 30.90ms | 1.022× | 0.67% | PASS |
| mem_reads | `index_join` | 6.40ms | 8.09ms | 1.264× | 2.05% | PASS |
| mem_reads | `index_join_scan` | 3.42ms | 4.58ms | 1.342× | 2.32% | PASS |
| mem_reads | `types_table_scan` | 882.09ms | 987.06ms | 1.119× | 0.87% | PASS |
| mem_reads | `table_scan` | 1.04s | 1.07s | 1.031× | 3.36% | PASS |
| mem_reads | `oltp_read_only` | 118.61ms | 125.14ms | 1.055× | 2.42% | PASS |
| mem_writes | `oltp_bulk_insert` | 188.39ms | 267.45ms | 1.420× | 0.86% | PASS |
| mem_writes | `oltp_insert` | 14.85ms | 28.81ms | 1.941× | 0.64% | PASS |
| mem_writes | `oltp_update_index` | 54.88ms | 94.98ms | 1.731× | 1.46% | PASS |
| mem_writes | `oltp_update_non_index` | 42.91ms | 69.39ms | 1.617× | 1.28% | PASS |
| mem_writes | `oltp_delete_insert` | 41.03ms | 79.38ms | 1.935× | 1.13% | PASS |
| mem_writes | `oltp_write_only` | 22.66ms | 49.73ms | 2.194× | 1.60% | PASS |
| mem_writes | `types_delete_insert` | 26.09ms | 43.14ms | 1.654× | 1.70% | PASS |
| mem_writes | `oltp_read_write` | 78.15ms | 117.27ms | 1.501× | 1.51% | PASS |
| file_reads | `oltp_point_select` | 94.98ms | 52.67ms | 0.554× | 0.92% | PASS |
| file_reads | `oltp_range_select` | 23.51ms | 18.39ms | 0.782× | 1.65% | PASS |
| file_reads | `oltp_sum_range` | 21.35ms | 17.81ms | 0.834× | 0.83% | PASS |
| file_reads | `oltp_order_range` | 3.78ms | 3.31ms | 0.875× | 0.83% | PASS |
| file_reads | `oltp_distinct_range` | 4.59ms | 4.13ms | 0.900× | 1.29% | PASS |
| file_reads | `oltp_index_scan` | 10.98ms | 7.32ms | 0.667× | 0.69% | PASS |
| file_reads | `select_random_points` | 28.40ms | 25.81ms | 0.909× | 1.41% | PASS |
| file_reads | `select_random_ranges` | 13.09ms | 9.05ms | 0.691× | 0.86% | PASS |
| file_reads | `covering_index_scan` | 10.70ms | 6.03ms | 0.563× | 0.63% | PASS |
| file_reads | `groupby_scan` | 31.14ms | 31.91ms | 1.025× | 0.91% | PASS |
| file_reads | `index_join` | 10.39ms | 9.99ms | 0.962× | 1.11% | PASS |
| file_reads | `index_join_scan` | 4.22ms | 4.95ms | 1.171× | 1.30% | PASS |
| file_reads | `types_table_scan` | 886.21ms | 987.49ms | 1.114× | 1.22% | PASS |
| file_reads | `table_scan` | 1.04s | 1.06s | 1.023× | 1.92% | PASS |
| file_reads | `oltp_read_only` | 217.50ms | 158.72ms | 0.730× | 1.19% | PASS |
| file_writes | `oltp_bulk_insert` | 236.78ms | 320.00ms | 1.351× | 1.67% | PASS |
| file_writes | `oltp_insert` | 28.53ms | 46.91ms | 1.644× | 14.94% | PASS |
| file_writes | `oltp_update_index` | 151.48ms | 168.57ms | 1.113× | 5.24% | PASS |
| file_writes | `oltp_update_non_index` | 130.96ms | 119.19ms | 0.910× | 0.44% | PASS |
| file_writes | `oltp_delete_insert` | 131.12ms | 131.32ms | 1.002× | 3.85% | PASS |
| file_writes | `oltp_write_only` | 90.85ms | 101.32ms | 1.115× | 3.58% | PASS |
| file_writes | `types_delete_insert` | 80.33ms | 79.48ms | 0.990× | 1.25% | PASS |
| file_writes | `oltp_read_write` | 148.66ms | 168.93ms | 1.136× | 5.01% | PASS |
| ac_reads | `oltp_point_select` | 47.23ms | 52.40ms | 1.109× | 0.91% | PASS |
| ac_reads | `oltp_range_select` | 18.34ms | 18.38ms | 1.002× | 1.24% | PASS |
| ac_reads | `oltp_sum_range` | 16.45ms | 17.78ms | 1.081× | 0.81% | PASS |
| ac_reads | `oltp_order_range` | 3.33ms | 3.30ms | 0.991× | 0.83% | PASS |
| ac_reads | `oltp_distinct_range` | 4.11ms | 4.12ms | 1.002× | 1.11% | PASS |
| ac_reads | `oltp_index_scan` | 6.29ms | 7.30ms | 1.160× | 0.75% | PASS |
| ac_reads | `select_random_points` | 23.63ms | 25.61ms | 1.084× | 1.23% | PASS |
| ac_reads | `select_random_ranges` | 8.37ms | 8.98ms | 1.073× | 0.94% | PASS |
| ac_reads | `covering_index_scan` | 5.95ms | 6.00ms | 1.009× | 0.95% | PASS |
| ac_reads | `groupby_scan` | 30.65ms | 31.85ms | 1.039× | 0.73% | PASS |
| ac_reads | `index_join` | 8.04ms | 9.97ms | 1.240× | 1.01% | PASS |
| ac_reads | `index_join_scan` | 3.81ms | 4.94ms | 1.297× | 1.33% | PASS |
| ac_reads | `types_table_scan` | 877.90ms | 986.41ms | 1.124× | 0.65% | PASS |
| ac_reads | `table_scan` | 1.01s | 1.06s | 1.045× | 1.55% | PASS |
| ac_reads | `oltp_read_only` | 148.20ms | 158.79ms | 1.072× | 0.98% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 19.51ms | 54.57ms | 2.798× | 11.62% | PASS |
| ac_writes | `oltp_insert_ac` | 23.65ms | 73.83ms | 3.122× | 10.82% | PASS |
| ac_writes | `oltp_update_index_ac` | 25.64ms | 88.29ms | 3.443× | 17.50% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 19.13ms | 67.67ms | 3.537× | 10.98% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 22.33ms | 75.29ms | 3.371× | 9.47% | PASS |
| ac_writes | `oltp_write_only_ac` | 23.01ms | 75.35ms | 3.274× | 7.09% | PASS |
| ac_writes | `types_delete_insert_ac` | 23.51ms | 63.72ms | 2.710× | 10.70% | PASS |
| ac_writes | `oltp_read_write_ac` | 26.57ms | 80.48ms | 3.029× | 6.96% | PASS |

</details>

## Version-control latency

Wall time: 1m 49s. Samples per benchmark: 101.

| Benchmark | Median | Ceiling | Ceiling used | MAD | Result |
|---|---:|---:|---:|---:|---|
| `status_clean_many_tables` | 61.46ms | 200.00ms | 30.7% | 0.64% | PASS |
| `status_dirty_many_tables` | 64.50ms | 200.00ms | 32.3% | 0.79% | PASS |
| `diff_regular_working_one_table` | 57.73ms | 150.00ms | 38.5% | 0.99% | PASS |
| `diff_regular_working_many_tables` | 69.14ms | 200.00ms | 34.6% | 0.55% | PASS |
| `diff_stat_working_many_tables` | 68.83ms | 200.00ms | 34.4% | 0.48% | PASS |
| `diff_schema_working_many_tables` | 68.89ms | 200.00ms | 34.4% | 0.47% | PASS |
| `branch_list_many_branches` | 16.76ms | 100.00ms | 16.8% | 1.22% | PASS |
| `branch_create_delete` | 19.11ms | 100.00ms | 19.1% | 1.18% | PASS |
| `checkout_branch_clean` | 88.52ms | 200.00ms | 44.3% | 0.48% | PASS |
| `merge_data_no_conflicts` | 28.31ms | 150.00ms | 18.9% | 4.20% | PASS |
| `merge_schema_no_conflicts` | 17.42ms | 100.00ms | 17.4% | 1.62% | PASS |
| `merge_data_conflicts` | 73.92ms | 250.00ms | 29.6% | 0.73% | PASS |
| `merge_data_conflicts_with_resolve` | 73.82ms | 250.00ms | 29.5% | 0.72% | PASS |

Version-control ceiling result: **PASS**.

## Reproducing

The workload definitions live in `test/sysbench_compare*.sh` and `test/vc_perf_ceiling.sh`. The nightly workflow retains the complete raw samples and generated reports as Actions artifacts for 30 days.
