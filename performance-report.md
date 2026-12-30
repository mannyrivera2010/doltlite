# DoltLite Performance Report

> Nightly result: **PASS**
>
> Generated: 2026-12-30 18:43 UTC
>
> Commit: [`c741ef549a0c986248e405c3eee0625ff3b55613`](https://github.com/dolthub/doltlite/commit/c741ef549a0c986248e405c3eee0625ff3b55613)
>
> Runner: ubuntu26 20261214.36.1
>
> [GitHub Actions run](https://github.com/mannyrivera2010/doltlite/actions/runs/52800016524)

This report compares optimized DoltLite against stock SQLite on the same GitHub-hosted runner. Baseline and candidate execution order alternates on each repetition. Reported timings are medians; MAD is the median absolute deviation and describes run-to-run noise.

## SQL workload summary

| Key shape | Workloads | Samples/workload | Wall time | SQLite median total | DoltLite median total | Ratio | Median paired-ratio MAD | Result |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| int | 69 | 55 | 45m 36s | 6.28s | 7.51s | 1.196× | 1.16% | **PASS** |
| textpk | 69 | 55 | 1h 25m 32s | 8.54s | 9.56s | 1.119× | 0.78% | **PASS** |
| blobpk | 69 | 55 | 1h 23m 29s | 8.60s | 9.66s | 1.123× | 1.38% | **PASS** |
| compositepk | 69 | 55 | 1h 6m 30s | 7.79s | 8.24s | 1.058× | 2.52% | **PASS** |

The absolute ceiling is 2.5× per ordinary workload and 2.0× for a section average. Durable autocommit writes use 10.0× and 5.0× ceilings respectively.

<details>
<summary>int workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 16.80ms | 17.90ms | 1.066× | 0.82% | PASS |
| mem_reads | `oltp_range_select` | 8.01ms | 8.39ms | 1.048× | 1.47% | PASS |
| mem_reads | `oltp_sum_range` | 7.56ms | 8.29ms | 1.096× | 1.32% | PASS |
| mem_reads | `oltp_order_range` | 2.01ms | 2.09ms | 1.037× | 1.10% | PASS |
| mem_reads | `oltp_distinct_range` | 2.66ms | 2.78ms | 1.045× | 0.97% | PASS |
| mem_reads | `oltp_index_scan` | 2.90ms | 3.53ms | 1.217× | 1.32% | PASS |
| mem_reads | `select_random_points` | 9.83ms | 9.09ms | 0.924× | 1.61% | PASS |
| mem_reads | `select_random_ranges` | 2.46ms | 2.56ms | 1.039× | 3.19% | PASS |
| mem_reads | `covering_index_scan` | 2.57ms | 2.65ms | 1.029× | 1.16% | PASS |
| mem_reads | `groupby_scan` | 22.23ms | 23.97ms | 1.078× | 0.55% | PASS |
| mem_reads | `index_join` | 4.43ms | 5.87ms | 1.325× | 0.73% | PASS |
| mem_reads | `index_join_scan` | 2.37ms | 3.58ms | 1.509× | 2.79% | PASS |
| mem_reads | `types_table_scan` | 773.59ms | 884.43ms | 1.143× | 0.27% | PASS |
| mem_reads | `table_scan` | 883.83ms | 976.29ms | 1.105× | 0.66% | PASS |
| mem_reads | `oltp_read_only` | 70.55ms | 79.11ms | 1.121× | 0.63% | PASS |
| mem_writes | `oltp_bulk_insert` | 104.96ms | 146.48ms | 1.396× | 0.71% | PASS |
| mem_writes | `oltp_insert` | 9.68ms | 17.52ms | 1.809× | 0.74% | PASS |
| mem_writes | `oltp_update_index` | 36.33ms | 73.95ms | 2.036× | 0.71% | PASS |
| mem_writes | `oltp_update_non_index` | 23.56ms | 40.74ms | 1.729× | 0.91% | PASS |
| mem_writes | `oltp_delete_insert` | 32.48ms | 53.64ms | 1.651× | 0.61% | PASS |
| mem_writes | `oltp_write_only` | 15.81ms | 30.55ms | 1.932× | 0.76% | PASS |
| mem_writes | `types_delete_insert` | 17.63ms | 27.77ms | 1.575× | 0.81% | PASS |
| mem_writes | `oltp_read_write` | 47.91ms | 75.24ms | 1.570× | 1.54% | PASS |
| file_reads | `oltp_point_select` | 39.63ms | 25.46ms | 0.642× | 0.80% | PASS |
| file_reads | `oltp_range_select` | 10.81ms | 9.51ms | 0.880× | 1.05% | PASS |
| file_reads | `oltp_sum_range` | 10.20ms | 9.38ms | 0.920× | 0.87% | PASS |
| file_reads | `oltp_order_range` | 2.34ms | 2.24ms | 0.956× | 1.18% | PASS |
| file_reads | `oltp_distinct_range` | 2.96ms | 2.92ms | 0.985× | 1.44% | PASS |
| file_reads | `oltp_index_scan` | 5.25ms | 4.50ms | 0.858× | 1.64% | PASS |
| file_reads | `select_random_points` | 12.73ms | 10.49ms | 0.824× | 1.19% | PASS |
| file_reads | `select_random_ranges` | 4.83ms | 3.42ms | 0.709× | 2.09% | PASS |
| file_reads | `covering_index_scan` | 4.81ms | 3.46ms | 0.720× | 1.11% | PASS |
| file_reads | `groupby_scan` | 22.84ms | 24.00ms | 1.050× | 0.69% | PASS |
| file_reads | `index_join` | 5.75ms | 6.38ms | 1.109× | 0.62% | PASS |
| file_reads | `index_join_scan` | 2.79ms | 3.86ms | 1.382× | 1.55% | PASS |
| file_reads | `types_table_scan` | 778.68ms | 901.17ms | 1.157× | 0.20% | PASS |
| file_reads | `table_scan` | 892.53ms | 983.93ms | 1.102× | 1.02% | PASS |
| file_reads | `oltp_read_only` | 107.81ms | 91.79ms | 0.851× | 0.80% | PASS |
| file_writes | `oltp_bulk_insert` | 113.38ms | 160.58ms | 1.416× | 0.67% | PASS |
| file_writes | `oltp_insert` | 13.25ms | 21.32ms | 1.609× | 2.20% | PASS |
| file_writes | `oltp_update_index` | 50.38ms | 90.05ms | 1.788× | 1.29% | PASS |
| file_writes | `oltp_update_non_index` | 35.20ms | 54.42ms | 1.546× | 1.11% | PASS |
| file_writes | `oltp_delete_insert` | 43.43ms | 68.61ms | 1.580× | 1.58% | PASS |
| file_writes | `oltp_write_only` | 27.01ms | 40.02ms | 1.482× | 2.09% | PASS |
| file_writes | `types_delete_insert` | 24.86ms | 32.38ms | 1.302× | 2.20% | PASS |
| file_writes | `oltp_read_write` | 56.52ms | 81.34ms | 1.439× | 0.92% | PASS |
| ac_reads | `oltp_point_select` | 23.94ms | 25.01ms | 1.045× | 1.00% | PASS |
| ac_reads | `oltp_range_select` | 9.19ms | 9.35ms | 1.018× | 1.09% | PASS |
| ac_reads | `oltp_sum_range` | 8.67ms | 9.24ms | 1.065× | 1.11% | PASS |
| ac_reads | `oltp_order_range` | 2.17ms | 2.23ms | 1.030× | 1.43% | PASS |
| ac_reads | `oltp_distinct_range` | 2.85ms | 2.91ms | 1.021× | 1.32% | PASS |
| ac_reads | `oltp_index_scan` | 3.88ms | 4.44ms | 1.145× | 1.34% | PASS |
| ac_reads | `select_random_points` | 11.19ms | 10.24ms | 0.915× | 1.58% | PASS |
| ac_reads | `select_random_ranges` | 3.52ms | 3.41ms | 0.968× | 1.90% | PASS |
| ac_reads | `covering_index_scan` | 3.44ms | 3.51ms | 1.019× | 1.34% | PASS |
| ac_reads | `groupby_scan` | 22.59ms | 24.16ms | 1.070× | 0.64% | PASS |
| ac_reads | `index_join` | 5.05ms | 6.45ms | 1.277× | 1.48% | PASS |
| ac_reads | `index_join_scan` | 2.62ms | 3.74ms | 1.430× | 2.14% | PASS |
| ac_reads | `types_table_scan` | 772.97ms | 894.34ms | 1.157× | 0.20% | PASS |
| ac_reads | `table_scan` | 879.54ms | 973.95ms | 1.107× | 0.46% | PASS |
| ac_reads | `oltp_read_only` | 78.99ms | 88.41ms | 1.119× | 1.11% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 8.37ms | 29.93ms | 3.574× | 6.71% | PASS |
| ac_writes | `oltp_insert_ac` | 9.48ms | 37.84ms | 3.990× | 5.16% | PASS |
| ac_writes | `oltp_update_index_ac` | 10.26ms | 47.53ms | 4.631× | 3.98% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 8.62ms | 33.81ms | 3.923× | 5.40% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 10.07ms | 44.17ms | 4.385× | 6.50% | PASS |
| ac_writes | `oltp_write_only_ac` | 9.51ms | 41.49ms | 4.364× | 3.66% | PASS |
| ac_writes | `types_delete_insert_ac` | 8.44ms | 36.06ms | 4.272× | 4.60% | PASS |
| ac_writes | `oltp_read_write_ac` | 12.00ms | 45.96ms | 3.829× | 3.65% | PASS |

</details>

<details>
<summary>textpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 23.32ms | 26.62ms | 1.142× | 0.68% | PASS |
| mem_reads | `oltp_range_select` | 11.35ms | 10.61ms | 0.935× | 1.02% | PASS |
| mem_reads | `oltp_sum_range` | 9.77ms | 10.43ms | 1.068× | 0.96% | PASS |
| mem_reads | `oltp_order_range` | 2.53ms | 2.50ms | 0.987× | 1.15% | PASS |
| mem_reads | `oltp_distinct_range` | 3.31ms | 3.30ms | 0.996× | 0.83% | PASS |
| mem_reads | `oltp_index_scan` | 3.59ms | 4.47ms | 1.245× | 1.03% | PASS |
| mem_reads | `select_random_points` | 13.98ms | 15.58ms | 1.114× | 0.95% | PASS |
| mem_reads | `select_random_ranges` | 3.28ms | 4.08ms | 1.244× | 0.99% | PASS |
| mem_reads | `covering_index_scan` | 3.71ms | 3.33ms | 0.898× | 1.53% | PASS |
| mem_reads | `groupby_scan` | 27.05ms | 27.12ms | 1.003× | 0.62% | PASS |
| mem_reads | `index_join` | 5.57ms | 6.76ms | 1.215× | 1.08% | PASS |
| mem_reads | `index_join_scan` | 4.01ms | 4.49ms | 1.121× | 1.09% | PASS |
| mem_reads | `types_table_scan` | 883.64ms | 977.15ms | 1.106× | 0.36% | PASS |
| mem_reads | `table_scan` | 1.03s | 1.06s | 1.029× | 0.39% | PASS |
| mem_reads | `oltp_read_only` | 94.31ms | 100.42ms | 1.065× | 0.75% | PASS |
| mem_writes | `oltp_bulk_insert` | 179.13ms | 268.24ms | 1.497× | 0.71% | PASS |
| mem_writes | `oltp_insert` | 17.30ms | 31.29ms | 1.808× | 0.91% | PASS |
| mem_writes | `oltp_update_index` | 57.18ms | 108.91ms | 1.905× | 0.54% | PASS |
| mem_writes | `oltp_update_non_index` | 39.80ms | 71.09ms | 1.786× | 0.74% | PASS |
| mem_writes | `oltp_delete_insert` | 41.41ms | 84.66ms | 2.044× | 0.74% | PASS |
| mem_writes | `oltp_write_only` | 23.75ms | 51.52ms | 2.170× | 0.51% | PASS |
| mem_writes | `types_delete_insert` | 26.28ms | 44.75ms | 1.703× | 0.78% | PASS |
| mem_writes | `oltp_read_write` | 66.38ms | 106.91ms | 1.611× | 0.68% | PASS |
| file_reads | `oltp_point_select` | 91.72ms | 49.95ms | 0.545× | 0.76% | PASS |
| file_reads | `oltp_range_select` | 19.09ms | 13.13ms | 0.688× | 0.77% | PASS |
| file_reads | `oltp_sum_range` | 17.36ms | 12.98ms | 0.748× | 0.50% | PASS |
| file_reads | `oltp_order_range` | 3.41ms | 2.82ms | 0.827× | 0.92% | PASS |
| file_reads | `oltp_distinct_range` | 4.18ms | 3.62ms | 0.864× | 0.78% | PASS |
| file_reads | `oltp_index_scan` | 10.98ms | 7.30ms | 0.664× | 0.47% | PASS |
| file_reads | `select_random_points` | 21.70ms | 18.22ms | 0.839× | 0.51% | PASS |
| file_reads | `select_random_ranges` | 10.33ms | 6.51ms | 0.630× | 0.63% | PASS |
| file_reads | `covering_index_scan` | 11.86ms | 6.20ms | 0.522× | 0.66% | PASS |
| file_reads | `groupby_scan` | 28.10ms | 27.64ms | 0.984× | 0.73% | PASS |
| file_reads | `index_join` | 10.09ms | 9.00ms | 0.892× | 0.75% | PASS |
| file_reads | `index_join_scan` | 4.83ms | 4.97ms | 1.029× | 0.78% | PASS |
| file_reads | `types_table_scan` | 883.68ms | 980.08ms | 1.109× | 0.44% | PASS |
| file_reads | `table_scan` | 1.03s | 1.05s | 1.023× | 0.39% | PASS |
| file_reads | `oltp_read_only` | 193.87ms | 133.77ms | 0.690× | 0.44% | PASS |
| file_writes | `oltp_bulk_insert` | 245.65ms | 360.97ms | 1.469× | 4.57% | PASS |
| file_writes | `oltp_insert` | 72.98ms | 62.36ms | 0.854× | 5.73% | PASS |
| file_writes | `oltp_update_index` | 216.20ms | 212.18ms | 0.981× | 1.56% | PASS |
| file_writes | `oltp_update_non_index` | 157.31ms | 146.91ms | 0.934× | 1.68% | PASS |
| file_writes | `oltp_delete_insert` | 178.37ms | 169.70ms | 0.951× | 1.45% | PASS |
| file_writes | `oltp_write_only` | 131.43ms | 120.31ms | 0.915× | 3.94% | PASS |
| file_writes | `types_delete_insert` | 106.33ms | 103.16ms | 0.970× | 11.89% | PASS |
| file_writes | `oltp_read_write` | 176.34ms | 175.12ms | 0.993× | 2.82% | PASS |
| ac_reads | `oltp_point_select` | 44.47ms | 49.83ms | 1.121× | 0.60% | PASS |
| ac_reads | `oltp_range_select` | 14.56ms | 13.12ms | 0.901× | 0.83% | PASS |
| ac_reads | `oltp_sum_range` | 12.78ms | 12.96ms | 1.014× | 0.79% | PASS |
| ac_reads | `oltp_order_range` | 3.02ms | 2.83ms | 0.939× | 0.75% | PASS |
| ac_reads | `oltp_distinct_range` | 3.75ms | 3.62ms | 0.967× | 0.84% | PASS |
| ac_reads | `oltp_index_scan` | 6.42ms | 7.28ms | 1.134× | 0.68% | PASS |
| ac_reads | `select_random_points` | 17.07ms | 18.30ms | 1.072× | 0.75% | PASS |
| ac_reads | `select_random_ranges` | 5.73ms | 6.53ms | 1.139× | 0.90% | PASS |
| ac_reads | `covering_index_scan` | 7.24ms | 6.21ms | 0.858× | 0.53% | PASS |
| ac_reads | `groupby_scan` | 27.68ms | 27.57ms | 0.996× | 0.66% | PASS |
| ac_reads | `index_join` | 7.86ms | 9.02ms | 1.148× | 0.90% | PASS |
| ac_reads | `index_join_scan` | 4.47ms | 5.00ms | 1.118× | 0.87% | PASS |
| ac_reads | `types_table_scan` | 885.90ms | 980.24ms | 1.106× | 0.42% | PASS |
| ac_reads | `table_scan` | 1.03s | 1.05s | 1.024× | 0.42% | PASS |
| ac_reads | `oltp_read_only` | 125.16ms | 133.71ms | 1.068× | 0.64% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 16.39ms | 49.37ms | 3.011× | 4.64% | PASS |
| ac_writes | `oltp_insert_ac` | 19.26ms | 63.97ms | 3.321× | 5.25% | PASS |
| ac_writes | `oltp_update_index_ac` | 20.67ms | 77.47ms | 3.748× | 7.15% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 16.39ms | 60.07ms | 3.665× | 5.91% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 18.25ms | 69.41ms | 3.803× | 5.36% | PASS |
| ac_writes | `oltp_write_only_ac` | 19.10ms | 69.86ms | 3.657× | 7.75% | PASS |
| ac_writes | `types_delete_insert_ac` | 15.79ms | 59.81ms | 3.788× | 6.51% | PASS |
| ac_writes | `oltp_read_write_ac` | 23.91ms | 77.57ms | 3.245× | 8.74% | PASS |

</details>

<details>
<summary>blobpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 23.59ms | 27.26ms | 1.155× | 1.70% | PASS |
| mem_reads | `oltp_range_select` | 11.13ms | 10.93ms | 0.982× | 2.55% | PASS |
| mem_reads | `oltp_sum_range` | 9.50ms | 10.43ms | 1.098× | 1.80% | PASS |
| mem_reads | `oltp_order_range` | 2.42ms | 2.51ms | 1.036× | 1.25% | PASS |
| mem_reads | `oltp_distinct_range` | 3.24ms | 3.30ms | 1.018× | 1.17% | PASS |
| mem_reads | `oltp_index_scan` | 3.56ms | 4.51ms | 1.268× | 1.65% | PASS |
| mem_reads | `select_random_points` | 13.74ms | 15.62ms | 1.136× | 1.46% | PASS |
| mem_reads | `select_random_ranges` | 3.28ms | 4.14ms | 1.263× | 1.45% | PASS |
| mem_reads | `covering_index_scan` | 3.53ms | 3.47ms | 0.984× | 3.37% | PASS |
| mem_reads | `groupby_scan` | 26.67ms | 27.24ms | 1.021× | 0.76% | PASS |
| mem_reads | `index_join` | 5.40ms | 6.86ms | 1.270× | 0.83% | PASS |
| mem_reads | `index_join_scan` | 3.53ms | 4.61ms | 1.308× | 1.90% | PASS |
| mem_reads | `types_table_scan` | 871.21ms | 980.16ms | 1.125× | 0.91% | PASS |
| mem_reads | `table_scan` | 1.02s | 1.07s | 1.052× | 2.91% | PASS |
| mem_reads | `oltp_read_only` | 91.91ms | 100.50ms | 1.094× | 0.75% | PASS |
| mem_writes | `oltp_bulk_insert` | 179.47ms | 266.34ms | 1.484× | 0.73% | PASS |
| mem_writes | `oltp_insert` | 15.56ms | 31.61ms | 2.031× | 1.24% | PASS |
| mem_writes | `oltp_update_index` | 55.76ms | 109.52ms | 1.964× | 2.08% | PASS |
| mem_writes | `oltp_update_non_index` | 41.43ms | 71.75ms | 1.732× | 1.62% | PASS |
| mem_writes | `oltp_delete_insert` | 41.33ms | 88.03ms | 2.130× | 2.39% | PASS |
| mem_writes | `oltp_write_only` | 24.08ms | 53.94ms | 2.240× | 1.50% | PASS |
| mem_writes | `types_delete_insert` | 26.50ms | 45.48ms | 1.716× | 2.04% | PASS |
| mem_writes | `oltp_read_write` | 70.11ms | 111.71ms | 1.593× | 4.02% | PASS |
| file_reads | `oltp_point_select` | 92.48ms | 50.95ms | 0.551× | 1.38% | PASS |
| file_reads | `oltp_range_select` | 19.20ms | 13.44ms | 0.700× | 2.01% | PASS |
| file_reads | `oltp_sum_range` | 16.96ms | 12.93ms | 0.762× | 1.67% | PASS |
| file_reads | `oltp_order_range` | 3.29ms | 2.82ms | 0.858× | 0.94% | PASS |
| file_reads | `oltp_distinct_range` | 4.11ms | 3.60ms | 0.877× | 0.73% | PASS |
| file_reads | `oltp_index_scan` | 10.88ms | 7.29ms | 0.670× | 1.74% | PASS |
| file_reads | `select_random_points` | 21.10ms | 18.15ms | 0.860× | 1.26% | PASS |
| file_reads | `select_random_ranges` | 10.30ms | 6.54ms | 0.636× | 0.92% | PASS |
| file_reads | `covering_index_scan` | 11.30ms | 6.15ms | 0.544× | 0.83% | PASS |
| file_reads | `groupby_scan` | 27.43ms | 27.55ms | 1.004× | 0.50% | PASS |
| file_reads | `index_join` | 10.30ms | 9.49ms | 0.921× | 3.47% | PASS |
| file_reads | `index_join_scan` | 4.45ms | 4.95ms | 1.112× | 2.15% | PASS |
| file_reads | `types_table_scan` | 875.97ms | 982.65ms | 1.122× | 1.17% | PASS |
| file_reads | `table_scan` | 1.29s | 1.13s | 0.879× | 0.59% | PASS |
| file_reads | `oltp_read_only` | 202.87ms | 139.84ms | 0.689× | 1.47% | PASS |
| file_writes | `oltp_bulk_insert` | 240.42ms | 352.08ms | 1.464× | 3.61% | PASS |
| file_writes | `oltp_insert` | 43.47ms | 62.66ms | 1.442× | 6.94% | PASS |
| file_writes | `oltp_update_index` | 198.23ms | 202.44ms | 1.021× | 1.50% | PASS |
| file_writes | `oltp_update_non_index` | 147.38ms | 138.86ms | 0.942× | 0.93% | PASS |
| file_writes | `oltp_delete_insert` | 155.88ms | 164.92ms | 1.058× | 1.10% | PASS |
| file_writes | `oltp_write_only` | 115.27ms | 117.49ms | 1.019× | 1.15% | PASS |
| file_writes | `types_delete_insert` | 97.85ms | 93.41ms | 0.955× | 7.10% | PASS |
| file_writes | `oltp_read_write` | 156.38ms | 171.51ms | 1.097× | 0.96% | PASS |
| ac_reads | `oltp_point_select` | 44.49ms | 50.22ms | 1.129× | 0.85% | PASS |
| ac_reads | `oltp_range_select` | 13.57ms | 13.28ms | 0.978× | 0.93% | PASS |
| ac_reads | `oltp_sum_range` | 12.18ms | 12.90ms | 1.060× | 0.62% | PASS |
| ac_reads | `oltp_order_range` | 2.88ms | 2.83ms | 0.983× | 1.22% | PASS |
| ac_reads | `oltp_distinct_range` | 3.63ms | 3.62ms | 0.997× | 1.02% | PASS |
| ac_reads | `oltp_index_scan` | 6.32ms | 7.30ms | 1.156× | 0.76% | PASS |
| ac_reads | `select_random_points` | 16.81ms | 18.31ms | 1.090× | 1.16% | PASS |
| ac_reads | `select_random_ranges` | 5.77ms | 6.58ms | 1.140× | 0.70% | PASS |
| ac_reads | `covering_index_scan` | 6.77ms | 6.22ms | 0.919× | 1.08% | PASS |
| ac_reads | `groupby_scan` | 27.82ms | 28.02ms | 1.007× | 0.79% | PASS |
| ac_reads | `index_join` | 7.58ms | 9.20ms | 1.213× | 1.41% | PASS |
| ac_reads | `index_join_scan` | 4.02ms | 4.97ms | 1.236× | 1.27% | PASS |
| ac_reads | `types_table_scan` | 867.24ms | 979.41ms | 1.129× | 0.52% | PASS |
| ac_reads | `table_scan` | 1.01s | 1.06s | 1.048× | 1.32% | PASS |
| ac_reads | `oltp_read_only` | 123.42ms | 134.19ms | 1.087× | 0.98% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 16.49ms | 52.24ms | 3.169× | 8.08% | PASS |
| ac_writes | `oltp_insert_ac` | 18.77ms | 71.24ms | 3.796× | 6.59% | PASS |
| ac_writes | `oltp_update_index_ac` | 20.28ms | 80.92ms | 3.991× | 7.61% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 17.46ms | 65.50ms | 3.750× | 12.23% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 19.24ms | 75.69ms | 3.934× | 16.62% | PASS |
| ac_writes | `oltp_write_only_ac` | 19.84ms | 74.25ms | 3.743× | 13.58% | PASS |
| ac_writes | `types_delete_insert_ac` | 17.40ms | 63.46ms | 3.647× | 8.74% | PASS |
| ac_writes | `oltp_read_write_ac` | 23.52ms | 74.98ms | 3.188× | 6.25% | PASS |

</details>

<details>
<summary>compositepk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 23.56ms | 25.89ms | 1.099× | 1.69% | PASS |
| mem_reads | `oltp_range_select` | 12.53ms | 12.28ms | 0.980× | 2.05% | PASS |
| mem_reads | `oltp_sum_range` | 11.36ms | 12.16ms | 1.071× | 2.04% | PASS |
| mem_reads | `oltp_order_range` | 2.34ms | 2.36ms | 1.011× | 1.77% | PASS |
| mem_reads | `oltp_distinct_range` | 2.91ms | 2.88ms | 0.988× | 1.85% | PASS |
| mem_reads | `oltp_index_scan` | 3.01ms | 3.76ms | 1.250× | 3.30% | PASS |
| mem_reads | `select_random_points` | 16.97ms | 19.51ms | 1.150× | 2.12% | PASS |
| mem_reads | `select_random_ranges` | 4.92ms | 5.42ms | 1.102× | 2.25% | PASS |
| mem_reads | `covering_index_scan` | 2.38ms | 2.98ms | 1.248× | 4.64% | PASS |
| mem_reads | `groupby_scan` | 23.53ms | 24.05ms | 1.022× | 1.46% | PASS |
| mem_reads | `index_join` | 5.19ms | 7.52ms | 1.450× | 3.58% | PASS |
| mem_reads | `index_join_scan` | 3.27ms | 4.86ms | 1.489× | 3.10% | PASS |
| mem_reads | `types_table_scan` | 835.63ms | 827.24ms | 0.990× | 2.52% | PASS |
| mem_reads | `table_scan` | 1.07s | 929.77ms | 0.867× | 2.72% | PASS |
| mem_reads | `oltp_read_only` | 92.06ms | 94.32ms | 1.025× | 2.73% | PASS |
| mem_writes | `oltp_bulk_insert` | 149.04ms | 217.96ms | 1.462× | 1.73% | PASS |
| mem_writes | `oltp_insert` | 11.73ms | 24.40ms | 2.080× | 1.74% | PASS |
| mem_writes | `oltp_update_index` | 45.11ms | 86.57ms | 1.919× | 2.79% | PASS |
| mem_writes | `oltp_update_non_index` | 36.29ms | 63.88ms | 1.760× | 2.00% | PASS |
| mem_writes | `oltp_delete_insert` | 34.69ms | 74.30ms | 2.142× | 2.02% | PASS |
| mem_writes | `oltp_write_only` | 18.76ms | 45.85ms | 2.444× | 2.11% | PASS |
| mem_writes | `types_delete_insert` | 22.63ms | 40.31ms | 1.781× | 2.03% | PASS |
| mem_writes | `oltp_read_write` | 72.38ms | 105.56ms | 1.459× | 2.51% | PASS |
| file_reads | `oltp_point_select` | 80.01ms | 46.61ms | 0.583× | 2.00% | PASS |
| file_reads | `oltp_range_select` | 19.28ms | 15.04ms | 0.780× | 3.27% | PASS |
| file_reads | `oltp_sum_range` | 18.10ms | 14.96ms | 0.826× | 1.62% | PASS |
| file_reads | `oltp_order_range` | 3.09ms | 2.67ms | 0.865× | 1.87% | PASS |
| file_reads | `oltp_distinct_range` | 3.69ms | 3.25ms | 0.880× | 1.72% | PASS |
| file_reads | `oltp_index_scan` | 9.49ms | 6.68ms | 0.704× | 2.53% | PASS |
| file_reads | `select_random_points` | 24.70ms | 22.60ms | 0.915× | 4.17% | PASS |
| file_reads | `select_random_ranges` | 10.60ms | 7.58ms | 0.716× | 1.81% | PASS |
| file_reads | `covering_index_scan` | 8.77ms | 5.24ms | 0.597× | 2.60% | PASS |
| file_reads | `groupby_scan` | 24.44ms | 24.93ms | 1.020× | 1.55% | PASS |
| file_reads | `index_join` | 8.75ms | 8.66ms | 0.990× | 3.03% | PASS |
| file_reads | `index_join_scan` | 3.79ms | 4.58ms | 1.208× | 5.86% | PASS |
| file_reads | `types_table_scan` | 752.04ms | 789.89ms | 1.050× | 2.17% | PASS |
| file_reads | `table_scan` | 897.10ms | 877.12ms | 0.978× | 2.92% | PASS |
| file_reads | `oltp_read_only` | 171.72ms | 122.09ms | 0.711× | 1.72% | PASS |
| file_writes | `oltp_bulk_insert` | 199.55ms | 276.75ms | 1.387× | 2.20% | PASS |
| file_writes | `oltp_insert` | 19.46ms | 38.74ms | 1.991× | 8.47% | PASS |
| file_writes | `oltp_update_index` | 147.03ms | 159.10ms | 1.082× | 4.14% | PASS |
| file_writes | `oltp_update_non_index` | 120.73ms | 118.31ms | 0.980× | 2.39% | PASS |
| file_writes | `oltp_delete_insert` | 123.62ms | 129.19ms | 1.045× | 5.29% | PASS |
| file_writes | `oltp_write_only` | 90.30ms | 98.35ms | 1.089× | 4.97% | PASS |
| file_writes | `types_delete_insert` | 79.77ms | 78.87ms | 0.989× | 4.38% | PASS |
| file_writes | `oltp_read_write` | 131.49ms | 151.46ms | 1.152× | 4.08% | PASS |
| ac_reads | `oltp_point_select` | 39.38ms | 43.25ms | 1.098× | 2.10% | PASS |
| ac_reads | `oltp_range_select` | 13.88ms | 13.93ms | 1.004× | 2.96% | PASS |
| ac_reads | `oltp_sum_range` | 13.35ms | 14.09ms | 1.055× | 2.15% | PASS |
| ac_reads | `oltp_order_range` | 2.68ms | 2.63ms | 0.981× | 1.96% | PASS |
| ac_reads | `oltp_distinct_range` | 3.22ms | 3.14ms | 0.976× | 2.01% | PASS |
| ac_reads | `oltp_index_scan` | 5.59ms | 6.48ms | 1.158× | 2.72% | PASS |
| ac_reads | `select_random_points` | 20.45ms | 22.13ms | 1.082× | 3.81% | PASS |
| ac_reads | `select_random_ranges` | 6.95ms | 7.50ms | 1.080× | 1.51% | PASS |
| ac_reads | `covering_index_scan` | 5.15ms | 5.24ms | 1.018× | 1.89% | PASS |
| ac_reads | `groupby_scan` | 24.12ms | 25.02ms | 1.037× | 1.55% | PASS |
| ac_reads | `index_join` | 7.04ms | 8.78ms | 1.246× | 2.72% | PASS |
| ac_reads | `index_join_scan` | 3.49ms | 5.00ms | 1.433× | 5.37% | PASS |
| ac_reads | `types_table_scan` | 805.07ms | 817.50ms | 1.015× | 3.57% | PASS |
| ac_reads | `table_scan` | 1.06s | 927.71ms | 0.875× | 1.66% | PASS |
| ac_reads | `oltp_read_only` | 124.22ms | 125.95ms | 1.014× | 2.49% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 22.29ms | 57.35ms | 2.574× | 4.27% | PASS |
| ac_writes | `oltp_insert_ac` | 26.14ms | 73.48ms | 2.812× | 5.78% | PASS |
| ac_writes | `oltp_update_index_ac` | 27.61ms | 79.70ms | 2.886× | 3.88% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 21.78ms | 65.56ms | 3.010× | 3.39% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 25.12ms | 74.07ms | 2.949× | 6.20% | PASS |
| ac_writes | `oltp_write_only_ac` | 25.58ms | 75.14ms | 2.937× | 7.09% | PASS |
| ac_writes | `types_delete_insert_ac` | 26.29ms | 66.42ms | 2.526× | 9.29% | PASS |
| ac_writes | `oltp_read_write_ac` | 28.02ms | 81.58ms | 2.911× | 4.87% | PASS |

</details>

## Version-control latency

Wall time: 1m 57s. Samples per benchmark: 101.

| Benchmark | Median | Ceiling | Ceiling used | MAD | Result |
|---|---:|---:|---:|---:|---|
| `status_clean_many_tables` | 63.70ms | 200.00ms | 31.8% | 1.10% | PASS |
| `status_dirty_many_tables` | 65.96ms | 200.00ms | 33.0% | 0.90% | PASS |
| `diff_regular_working_one_table` | 60.11ms | 150.00ms | 40.1% | 1.20% | PASS |
| `diff_regular_working_many_tables` | 71.18ms | 200.00ms | 35.6% | 0.94% | PASS |
| `diff_stat_working_many_tables` | 70.42ms | 200.00ms | 35.2% | 0.88% | PASS |
| `diff_schema_working_many_tables` | 71.18ms | 200.00ms | 35.6% | 0.77% | PASS |
| `branch_list_many_branches` | 17.77ms | 100.00ms | 17.8% | 1.97% | PASS |
| `branch_create_delete` | 28.44ms | 100.00ms | 28.4% | 2.33% | PASS |
| `checkout_branch_clean` | 96.50ms | 200.00ms | 48.2% | 2.00% | PASS |
| `merge_data_no_conflicts` | 35.21ms | 150.00ms | 23.5% | 1.91% | PASS |
| `merge_schema_no_conflicts` | 18.18ms | 100.00ms | 18.2% | 2.54% | PASS |
| `merge_data_conflicts` | 76.83ms | 250.00ms | 30.7% | 0.95% | PASS |
| `merge_data_conflicts_with_resolve` | 76.96ms | 250.00ms | 30.8% | 1.10% | PASS |

Version-control ceiling result: **PASS**.

## Reproducing

The workload definitions live in `test/sysbench_compare*.sh` and `test/vc_perf_ceiling.sh`. The nightly workflow retains the complete raw samples and generated reports as Actions artifacts for 30 days.
