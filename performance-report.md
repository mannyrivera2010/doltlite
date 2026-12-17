# DoltLite Performance Report

> Nightly result: **PASS**
>
> Generated: 2026-12-17 17:31 UTC
>
> Commit: [`c741ef549a0c986248e405c3eee0625ff3b55613`](https://github.com/dolthub/doltlite/commit/c741ef549a0c986248e405c3eee0625ff3b55613)
>
> Runner: ubuntu26 20261129.15.1
>
> [GitHub Actions run](https://github.com/mannyrivera2010/doltlite/actions/runs/50095157756)

This report compares optimized DoltLite against stock SQLite on the same GitHub-hosted runner. Baseline and candidate execution order alternates on each repetition. Reported timings are medians; MAD is the median absolute deviation and describes run-to-run noise.

## SQL workload summary

| Key shape | Workloads | Samples/workload | Wall time | SQLite median total | DoltLite median total | Ratio | Median paired-ratio MAD | Result |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| int | 69 | 55 | 56m 9s | 6.70s | 7.48s | 1.116× | 3.03% | **PASS** |
| textpk | 69 | 55 | 58m 38s | 6.88s | 8.02s | 1.166× | 1.56% | **PASS** |
| blobpk | 69 | 55 | 1h 30m 6s | 9.31s | 11.55s | 1.241× | 1.39% | **PASS** |
| compositepk | 69 | 55 | 1h 28m 47s | 11.08s | 12.14s | 1.096× | 1.51% | **PASS** |

The absolute ceiling is 2.5× per ordinary workload and 2.0× for a section average. Durable autocommit writes use 10.0× and 5.0× ceilings respectively.

<details>
<summary>int workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 18.42ms | 18.48ms | 1.003× | 2.27% | PASS |
| mem_reads | `oltp_range_select` | 6.76ms | 7.20ms | 1.064× | 3.15% | PASS |
| mem_reads | `oltp_sum_range` | 6.51ms | 7.36ms | 1.131× | 3.58% | PASS |
| mem_reads | `oltp_order_range` | 1.76ms | 1.84ms | 1.045× | 1.64% | PASS |
| mem_reads | `oltp_distinct_range` | 2.29ms | 2.37ms | 1.037× | 1.75% | PASS |
| mem_reads | `oltp_index_scan` | 2.72ms | 3.51ms | 1.289× | 2.36% | PASS |
| mem_reads | `select_random_points` | 10.37ms | 9.15ms | 0.882× | 3.92% | PASS |
| mem_reads | `select_random_ranges` | 2.25ms | 2.57ms | 1.143× | 3.50% | PASS |
| mem_reads | `covering_index_scan` | 2.31ms | 2.62ms | 1.138× | 5.44% | PASS |
| mem_reads | `groupby_scan` | 19.39ms | 20.30ms | 1.047× | 1.49% | PASS |
| mem_reads | `index_join` | 3.85ms | 6.09ms | 1.581× | 4.66% | PASS |
| mem_reads | `index_join_scan` | 2.63ms | 3.85ms | 1.463× | 4.29% | PASS |
| mem_reads | `types_table_scan` | 748.99ms | 804.33ms | 1.074× | 3.03% | PASS |
| mem_reads | `table_scan` | 939.37ms | 922.83ms | 0.982× | 1.90% | PASS |
| mem_reads | `oltp_read_only` | 76.22ms | 77.24ms | 1.013× | 2.13% | PASS |
| mem_writes | `oltp_bulk_insert` | 109.74ms | 159.44ms | 1.453× | 1.48% | PASS |
| mem_writes | `oltp_insert` | 9.69ms | 19.50ms | 2.013× | 2.94% | PASS |
| mem_writes | `oltp_update_index` | 41.84ms | 92.70ms | 2.216× | 3.76% | PASS |
| mem_writes | `oltp_update_non_index` | 27.63ms | 47.16ms | 1.707× | 3.85% | PASS |
| mem_writes | `oltp_delete_insert` | 32.19ms | 61.55ms | 1.913× | 3.75% | PASS |
| mem_writes | `oltp_write_only` | 15.68ms | 35.46ms | 2.261× | 3.25% | PASS |
| mem_writes | `types_delete_insert` | 18.85ms | 31.17ms | 1.654× | 2.99% | PASS |
| mem_writes | `oltp_read_write` | 45.72ms | 72.25ms | 1.580× | 4.42% | PASS |
| file_reads | `oltp_point_select` | 72.16ms | 36.86ms | 0.511× | 2.06% | PASS |
| file_reads | `oltp_range_select` | 12.54ms | 9.11ms | 0.726× | 1.99% | PASS |
| file_reads | `oltp_sum_range` | 12.14ms | 9.28ms | 0.764× | 2.36% | PASS |
| file_reads | `oltp_order_range` | 2.36ms | 2.03ms | 0.860× | 1.79% | PASS |
| file_reads | `oltp_distinct_range` | 2.90ms | 2.52ms | 0.870× | 1.99% | PASS |
| file_reads | `oltp_index_scan` | 8.79ms | 5.73ms | 0.652× | 2.52% | PASS |
| file_reads | `select_random_points` | 17.03ms | 11.37ms | 0.668× | 4.03% | PASS |
| file_reads | `select_random_ranges` | 8.03ms | 4.61ms | 0.574× | 2.75% | PASS |
| file_reads | `covering_index_scan` | 8.66ms | 5.07ms | 0.585× | 3.07% | PASS |
| file_reads | `groupby_scan` | 20.29ms | 20.53ms | 1.012× | 1.72% | PASS |
| file_reads | `index_join` | 7.48ms | 7.37ms | 0.985× | 5.07% | PASS |
| file_reads | `index_join_scan` | 3.37ms | 4.21ms | 1.249× | 5.59% | PASS |
| file_reads | `types_table_scan` | 719.36ms | 782.75ms | 1.088× | 1.98% | PASS |
| file_reads | `table_scan` | 823.41ms | 842.73ms | 1.023× | 2.91% | PASS |
| file_reads | `oltp_read_only` | 143.47ms | 94.18ms | 0.656× | 2.31% | PASS |
| file_writes | `oltp_bulk_insert` | 140.15ms | 197.91ms | 1.412× | 1.83% | PASS |
| file_writes | `oltp_insert` | 19.65ms | 27.82ms | 1.416× | 6.22% | PASS |
| file_writes | `oltp_update_index` | 130.85ms | 138.58ms | 1.059× | 3.57% | PASS |
| file_writes | `oltp_update_non_index` | 104.95ms | 97.42ms | 0.928× | 2.95% | PASS |
| file_writes | `oltp_delete_insert` | 110.65ms | 116.78ms | 1.055× | 3.91% | PASS |
| file_writes | `oltp_write_only` | 84.72ms | 78.36ms | 0.925× | 4.04% | PASS |
| file_writes | `types_delete_insert` | 64.47ms | 58.92ms | 0.914× | 8.77% | PASS |
| file_writes | `oltp_read_write` | 112.53ms | 110.27ms | 0.980× | 7.15% | PASS |
| ac_reads | `oltp_point_select` | 35.08ms | 36.98ms | 1.054× | 1.89% | PASS |
| ac_reads | `oltp_range_select` | 9.05ms | 9.31ms | 1.029× | 2.72% | PASS |
| ac_reads | `oltp_sum_range` | 8.60ms | 9.38ms | 1.092× | 2.78% | PASS |
| ac_reads | `oltp_order_range` | 2.07ms | 2.06ms | 0.995× | 2.21% | PASS |
| ac_reads | `oltp_distinct_range` | 2.58ms | 2.59ms | 1.003× | 1.42% | PASS |
| ac_reads | `oltp_index_scan` | 5.13ms | 5.81ms | 1.132× | 1.87% | PASS |
| ac_reads | `select_random_points` | 12.81ms | 11.36ms | 0.886× | 5.60% | PASS |
| ac_reads | `select_random_ranges` | 4.13ms | 4.47ms | 1.081× | 2.56% | PASS |
| ac_reads | `covering_index_scan` | 4.83ms | 4.96ms | 1.027× | 3.26% | PASS |
| ac_reads | `groupby_scan` | 19.69ms | 20.64ms | 1.048× | 1.86% | PASS |
| ac_reads | `index_join` | 5.47ms | 7.32ms | 1.337× | 4.10% | PASS |
| ac_reads | `index_join_scan` | 2.94ms | 4.22ms | 1.434× | 6.67% | PASS |
| ac_reads | `types_table_scan` | 717.43ms | 785.37ms | 1.095× | 1.44% | PASS |
| ac_reads | `table_scan` | 826.66ms | 850.35ms | 1.029× | 2.51% | PASS |
| ac_reads | `oltp_read_only` | 85.34ms | 91.15ms | 1.068× | 2.05% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 20.66ms | 54.34ms | 2.631× | 4.70% | PASS |
| ac_writes | `oltp_insert_ac` | 21.75ms | 66.33ms | 3.049× | 4.05% | PASS |
| ac_writes | `oltp_update_index_ac` | 23.95ms | 78.37ms | 3.272× | 3.43% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 21.09ms | 65.06ms | 3.084× | 6.20% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 22.46ms | 71.99ms | 3.204× | 4.40% | PASS |
| ac_writes | `oltp_write_only_ac` | 23.06ms | 73.32ms | 3.179× | 6.58% | PASS |
| ac_writes | `types_delete_insert_ac` | 20.65ms | 68.57ms | 3.320× | 8.41% | PASS |
| ac_writes | `oltp_read_write_ac` | 25.70ms | 78.36ms | 3.049× | 3.84% | PASS |

</details>

<details>
<summary>textpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 21.09ms | 25.25ms | 1.197× | 0.77% | PASS |
| mem_reads | `oltp_range_select` | 10.87ms | 10.24ms | 0.942× | 1.90% | PASS |
| mem_reads | `oltp_sum_range` | 10.78ms | 10.00ms | 0.928× | 1.23% | PASS |
| mem_reads | `oltp_order_range` | 2.32ms | 2.34ms | 1.008× | 1.84% | PASS |
| mem_reads | `oltp_distinct_range` | 2.97ms | 2.99ms | 1.008× | 1.33% | PASS |
| mem_reads | `oltp_index_scan` | 3.41ms | 4.62ms | 1.352× | 1.50% | PASS |
| mem_reads | `select_random_points` | 15.04ms | 17.51ms | 1.164× | 0.96% | PASS |
| mem_reads | `select_random_ranges` | 3.01ms | 3.80ms | 1.265× | 2.13% | PASS |
| mem_reads | `covering_index_scan` | 3.07ms | 3.08ms | 1.002× | 2.98% | PASS |
| mem_reads | `groupby_scan` | 23.50ms | 24.50ms | 1.042× | 0.69% | PASS |
| mem_reads | `index_join` | 5.62ms | 6.89ms | 1.226× | 1.89% | PASS |
| mem_reads | `index_join_scan` | 3.93ms | 4.74ms | 1.205× | 3.66% | PASS |
| mem_reads | `types_table_scan` | 795.64ms | 887.87ms | 1.116× | 1.21% | PASS |
| mem_reads | `table_scan` | 960.26ms | 984.66ms | 1.025× | 4.45% | PASS |
| mem_reads | `oltp_read_only` | 87.15ms | 94.73ms | 1.087× | 1.48% | PASS |
| mem_writes | `oltp_bulk_insert` | 136.36ms | 210.26ms | 1.542× | 0.57% | PASS |
| mem_writes | `oltp_insert` | 14.63ms | 25.63ms | 1.752× | 0.61% | PASS |
| mem_writes | `oltp_update_index` | 51.20ms | 96.00ms | 1.875× | 1.52% | PASS |
| mem_writes | `oltp_update_non_index` | 33.60ms | 60.91ms | 1.813× | 0.96% | PASS |
| mem_writes | `oltp_delete_insert` | 35.97ms | 72.56ms | 2.017× | 1.09% | PASS |
| mem_writes | `oltp_write_only` | 20.52ms | 42.76ms | 2.084× | 0.94% | PASS |
| mem_writes | `types_delete_insert` | 22.10ms | 38.33ms | 1.735× | 1.15% | PASS |
| mem_writes | `oltp_read_write` | 59.37ms | 96.81ms | 1.631× | 1.41% | PASS |
| file_reads | `oltp_point_select` | 42.11ms | 31.57ms | 0.750× | 1.30% | PASS |
| file_reads | `oltp_range_select` | 12.02ms | 10.54ms | 0.877× | 2.51% | PASS |
| file_reads | `oltp_sum_range` | 12.21ms | 10.34ms | 0.847× | 1.79% | PASS |
| file_reads | `oltp_order_range` | 2.51ms | 2.34ms | 0.933× | 1.91% | PASS |
| file_reads | `oltp_distinct_range` | 3.16ms | 3.04ms | 0.962× | 1.31% | PASS |
| file_reads | `oltp_index_scan` | 5.64ms | 5.21ms | 0.924× | 2.47% | PASS |
| file_reads | `select_random_points` | 17.14ms | 18.22ms | 1.063× | 1.18% | PASS |
| file_reads | `select_random_ranges` | 5.17ms | 4.42ms | 0.854× | 1.39% | PASS |
| file_reads | `covering_index_scan` | 5.29ms | 3.89ms | 0.736× | 1.75% | PASS |
| file_reads | `groupby_scan` | 23.55ms | 24.65ms | 1.047× | 0.60% | PASS |
| file_reads | `index_join` | 6.90ms | 7.63ms | 1.107× | 2.67% | PASS |
| file_reads | `index_join_scan` | 4.26ms | 4.98ms | 1.167× | 3.75% | PASS |
| file_reads | `types_table_scan` | 818.13ms | 896.36ms | 1.096× | 1.26% | PASS |
| file_reads | `table_scan` | 952.60ms | 980.11ms | 1.029× | 1.10% | PASS |
| file_reads | `oltp_read_only` | 118.50ms | 103.57ms | 0.874× | 1.57% | PASS |
| file_writes | `oltp_bulk_insert` | 147.59ms | 228.44ms | 1.548× | 0.91% | PASS |
| file_writes | `oltp_insert` | 22.41ms | 33.25ms | 1.483× | 1.68% | PASS |
| file_writes | `oltp_update_index` | 71.56ms | 117.89ms | 1.647× | 1.54% | PASS |
| file_writes | `oltp_update_non_index` | 48.98ms | 74.93ms | 1.530× | 1.85% | PASS |
| file_writes | `oltp_delete_insert` | 53.48ms | 88.01ms | 1.646× | 1.63% | PASS |
| file_writes | `oltp_write_only` | 35.47ms | 55.93ms | 1.577× | 1.76% | PASS |
| file_writes | `types_delete_insert` | 32.99ms | 47.91ms | 1.452× | 2.20% | PASS |
| file_writes | `oltp_read_write` | 72.94ms | 105.79ms | 1.450× | 1.56% | PASS |
| ac_reads | `oltp_point_select` | 26.85ms | 31.04ms | 1.156× | 0.77% | PASS |
| ac_reads | `oltp_range_select` | 11.04ms | 10.66ms | 0.965× | 2.61% | PASS |
| ac_reads | `oltp_sum_range` | 11.52ms | 10.67ms | 0.926× | 1.24% | PASS |
| ac_reads | `oltp_order_range` | 2.47ms | 2.41ms | 0.977× | 1.53% | PASS |
| ac_reads | `oltp_distinct_range` | 3.11ms | 3.08ms | 0.991× | 2.03% | PASS |
| ac_reads | `oltp_index_scan` | 4.27ms | 5.17ms | 1.212× | 1.75% | PASS |
| ac_reads | `select_random_points` | 15.77ms | 18.01ms | 1.142× | 1.12% | PASS |
| ac_reads | `select_random_ranges` | 3.83ms | 4.35ms | 1.135× | 1.31% | PASS |
| ac_reads | `covering_index_scan` | 3.86ms | 3.66ms | 0.947× | 1.61% | PASS |
| ac_reads | `groupby_scan` | 23.24ms | 24.44ms | 1.052× | 0.49% | PASS |
| ac_reads | `index_join` | 6.21ms | 7.41ms | 1.194× | 1.20% | PASS |
| ac_reads | `index_join_scan` | 3.62ms | 4.63ms | 1.280× | 7.71% | PASS |
| ac_reads | `types_table_scan` | 801.00ms | 897.75ms | 1.121× | 1.20% | PASS |
| ac_reads | `table_scan` | 949.04ms | 978.55ms | 1.031× | 2.24% | PASS |
| ac_reads | `oltp_read_only` | 92.92ms | 101.06ms | 1.088× | 1.39% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 8.57ms | 30.18ms | 3.523× | 5.99% | PASS |
| ac_writes | `oltp_insert_ac` | 10.30ms | 39.45ms | 3.831× | 3.53% | PASS |
| ac_writes | `oltp_update_index_ac` | 11.12ms | 50.15ms | 4.511× | 4.52% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 8.80ms | 37.36ms | 4.245× | 4.79% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 9.78ms | 44.08ms | 4.509× | 5.29% | PASS |
| ac_writes | `oltp_write_only_ac` | 10.02ms | 43.13ms | 4.306× | 3.95% | PASS |
| ac_writes | `types_delete_insert_ac` | 8.35ms | 35.31ms | 4.231× | 4.60% | PASS |
| ac_writes | `oltp_read_write_ac` | 12.48ms | 47.38ms | 3.797× | 4.63% | PASS |

</details>

<details>
<summary>blobpk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 29.80ms | 36.65ms | 1.230× | 1.09% | PASS |
| mem_reads | `oltp_range_select` | 13.08ms | 14.18ms | 1.084× | 1.09% | PASS |
| mem_reads | `oltp_sum_range` | 11.45ms | 13.64ms | 1.191× | 1.41% | PASS |
| mem_reads | `oltp_order_range` | 2.95ms | 3.16ms | 1.071× | 1.16% | PASS |
| mem_reads | `oltp_distinct_range` | 3.95ms | 4.33ms | 1.095× | 0.92% | PASS |
| mem_reads | `oltp_index_scan` | 4.42ms | 6.09ms | 1.376× | 1.52% | PASS |
| mem_reads | `select_random_points` | 17.25ms | 19.79ms | 1.147× | 1.29% | PASS |
| mem_reads | `select_random_ranges` | 3.92ms | 5.20ms | 1.326× | 1.81% | PASS |
| mem_reads | `covering_index_scan` | 4.30ms | 4.36ms | 1.013× | 1.03% | PASS |
| mem_reads | `groupby_scan` | 32.77ms | 36.62ms | 1.118× | 2.54% | PASS |
| mem_reads | `index_join` | 6.69ms | 8.93ms | 1.335× | 1.75% | PASS |
| mem_reads | `index_join_scan` | 4.01ms | 5.24ms | 1.306× | 2.03% | PASS |
| mem_reads | `types_table_scan` | 1.05s | 1.23s | 1.172× | 0.67% | PASS |
| mem_reads | `table_scan` | 1.18s | 1.33s | 1.127× | 0.64% | PASS |
| mem_reads | `oltp_read_only` | 119.80ms | 136.38ms | 1.138× | 0.94% | PASS |
| mem_writes | `oltp_bulk_insert` | 238.55ms | 356.77ms | 1.496× | 0.92% | PASS |
| mem_writes | `oltp_insert` | 19.42ms | 40.40ms | 2.080× | 0.67% | PASS |
| mem_writes | `oltp_update_index` | 66.72ms | 132.73ms | 1.990× | 1.33% | PASS |
| mem_writes | `oltp_update_non_index` | 48.06ms | 86.36ms | 1.797× | 1.36% | PASS |
| mem_writes | `oltp_delete_insert` | 47.77ms | 105.06ms | 2.199× | 1.12% | PASS |
| mem_writes | `oltp_write_only` | 27.43ms | 63.52ms | 2.315× | 1.04% | PASS |
| mem_writes | `types_delete_insert` | 31.98ms | 56.56ms | 1.769× | 1.07% | PASS |
| mem_writes | `oltp_read_write` | 83.03ms | 141.06ms | 1.699× | 1.14% | PASS |
| file_reads | `oltp_point_select` | 99.09ms | 60.62ms | 0.612× | 0.74% | PASS |
| file_reads | `oltp_range_select` | 20.24ms | 16.81ms | 0.831× | 1.60% | PASS |
| file_reads | `oltp_sum_range` | 18.67ms | 16.28ms | 0.872× | 1.36% | PASS |
| file_reads | `oltp_order_range` | 3.81ms | 3.51ms | 0.920× | 1.85% | PASS |
| file_reads | `oltp_distinct_range` | 4.85ms | 4.63ms | 0.955× | 1.18% | PASS |
| file_reads | `oltp_index_scan` | 11.57ms | 8.78ms | 0.759× | 1.56% | PASS |
| file_reads | `select_random_points` | 25.23ms | 23.08ms | 0.915× | 2.09% | PASS |
| file_reads | `select_random_ranges` | 10.79ms | 7.61ms | 0.705× | 1.25% | PASS |
| file_reads | `covering_index_scan` | 11.47ms | 7.09ms | 0.619× | 1.05% | PASS |
| file_reads | `groupby_scan` | 33.84ms | 35.96ms | 1.063× | 2.76% | PASS |
| file_reads | `index_join` | 10.85ms | 11.11ms | 1.024× | 1.50% | PASS |
| file_reads | `index_join_scan` | 5.03ms | 5.76ms | 1.145× | 1.79% | PASS |
| file_reads | `types_table_scan` | 1.05s | 1.23s | 1.165× | 0.44% | PASS |
| file_reads | `table_scan` | 1.19s | 1.33s | 1.113× | 0.72% | PASS |
| file_reads | `oltp_read_only` | 223.35ms | 172.93ms | 0.774× | 0.88% | PASS |
| file_writes | `oltp_bulk_insert` | 254.07ms | 384.00ms | 1.511× | 0.99% | PASS |
| file_writes | `oltp_insert` | 31.00ms | 53.32ms | 1.720× | 1.81% | PASS |
| file_writes | `oltp_update_index` | 102.33ms | 168.47ms | 1.646× | 1.50% | PASS |
| file_writes | `oltp_update_non_index` | 77.90ms | 112.04ms | 1.438× | 1.42% | PASS |
| file_writes | `oltp_delete_insert` | 80.16ms | 134.48ms | 1.678× | 1.56% | PASS |
| file_writes | `oltp_write_only` | 55.29ms | 87.82ms | 1.588× | 1.50% | PASS |
| file_writes | `types_delete_insert` | 51.45ms | 73.91ms | 1.436× | 1.62% | PASS |
| file_writes | `oltp_read_write` | 114.51ms | 165.01ms | 1.441× | 1.39% | PASS |
| ac_reads | `oltp_point_select` | 52.51ms | 60.79ms | 1.158× | 1.39% | PASS |
| ac_reads | `oltp_range_select` | 16.21ms | 16.85ms | 1.040× | 1.65% | PASS |
| ac_reads | `oltp_sum_range` | 14.41ms | 16.34ms | 1.134× | 0.96% | PASS |
| ac_reads | `oltp_order_range` | 3.49ms | 3.55ms | 1.016× | 1.49% | PASS |
| ac_reads | `oltp_distinct_range` | 4.53ms | 4.67ms | 1.030× | 1.19% | PASS |
| ac_reads | `oltp_index_scan` | 7.27ms | 8.80ms | 1.212× | 1.37% | PASS |
| ac_reads | `select_random_points` | 20.74ms | 23.23ms | 1.120× | 1.26% | PASS |
| ac_reads | `select_random_ranges` | 6.44ms | 7.65ms | 1.188× | 1.34% | PASS |
| ac_reads | `covering_index_scan` | 7.42ms | 7.14ms | 0.962× | 1.98% | PASS |
| ac_reads | `groupby_scan` | 33.66ms | 37.05ms | 1.100× | 2.24% | PASS |
| ac_reads | `index_join` | 8.75ms | 11.20ms | 1.280× | 1.55% | PASS |
| ac_reads | `index_join_scan` | 4.68ms | 5.84ms | 1.248× | 2.09% | PASS |
| ac_reads | `types_table_scan` | 1.05s | 1.23s | 1.166× | 0.43% | PASS |
| ac_reads | `table_scan` | 1.19s | 1.33s | 1.114× | 0.91% | PASS |
| ac_reads | `oltp_read_only` | 155.03ms | 173.29ms | 1.118× | 1.26% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 21.19ms | 63.40ms | 2.992× | 6.36% | PASS |
| ac_writes | `oltp_insert_ac` | 24.11ms | 87.61ms | 3.633× | 8.03% | PASS |
| ac_writes | `oltp_update_index_ac` | 26.08ms | 97.47ms | 3.738× | 7.85% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 21.30ms | 76.33ms | 3.583× | 6.61% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 24.05ms | 88.44ms | 3.677× | 6.33% | PASS |
| ac_writes | `oltp_write_only_ac` | 24.33ms | 87.37ms | 3.590× | 5.80% | PASS |
| ac_writes | `types_delete_insert_ac` | 20.82ms | 81.25ms | 3.903× | 9.99% | PASS |
| ac_writes | `oltp_read_write_ac` | 30.41ms | 95.84ms | 3.152× | 4.80% | PASS |

</details>

<details>
<summary>compositepk workload details</summary>

| Section | Workload | SQLite median | DoltLite median | Ratio | Paired-ratio MAD | Result |
|---|---|---:|---:|---:|---:|---|
| mem_reads | `oltp_point_select` | 33.08ms | 37.17ms | 1.124× | 1.34% | PASS |
| mem_reads | `oltp_range_select` | 20.15ms | 20.30ms | 1.007× | 2.28% | PASS |
| mem_reads | `oltp_sum_range` | 17.92ms | 19.54ms | 1.090× | 1.39% | PASS |
| mem_reads | `oltp_order_range` | 3.74ms | 3.83ms | 1.023× | 1.04% | PASS |
| mem_reads | `oltp_distinct_range` | 4.75ms | 4.84ms | 1.019× | 0.86% | PASS |
| mem_reads | `oltp_index_scan` | 4.63ms | 5.69ms | 1.227× | 1.63% | PASS |
| mem_reads | `select_random_points` | 25.91ms | 29.12ms | 1.124× | 0.95% | PASS |
| mem_reads | `select_random_ranges` | 7.43ms | 8.16ms | 1.098× | 1.03% | PASS |
| mem_reads | `covering_index_scan` | 4.32ms | 4.38ms | 1.012× | 2.48% | PASS |
| mem_reads | `groupby_scan` | 38.63ms | 39.78ms | 1.030× | 0.89% | PASS |
| mem_reads | `index_join` | 8.07ms | 9.95ms | 1.233× | 0.93% | PASS |
| mem_reads | `index_join_scan` | 4.13ms | 5.58ms | 1.352× | 1.47% | PASS |
| mem_reads | `types_table_scan` | 1.17s | 1.28s | 1.093× | 2.71% | PASS |
| mem_reads | `table_scan` | 1.37s | 1.38s | 1.009× | 2.41% | PASS |
| mem_reads | `oltp_read_only` | 154.43ms | 161.99ms | 1.049× | 1.83% | PASS |
| mem_writes | `oltp_bulk_insert` | 241.58ms | 350.25ms | 1.450× | 0.69% | PASS |
| mem_writes | `oltp_insert` | 18.95ms | 38.05ms | 2.008× | 0.95% | PASS |
| mem_writes | `oltp_update_index` | 69.22ms | 125.70ms | 1.816× | 2.11% | PASS |
| mem_writes | `oltp_update_non_index` | 52.43ms | 90.02ms | 1.717× | 1.40% | PASS |
| mem_writes | `oltp_delete_insert` | 50.53ms | 102.72ms | 2.033× | 1.62% | PASS |
| mem_writes | `oltp_write_only` | 27.82ms | 65.22ms | 2.344× | 1.30% | PASS |
| mem_writes | `types_delete_insert` | 35.16ms | 59.79ms | 1.701× | 1.56% | PASS |
| mem_writes | `oltp_read_write` | 100.44ms | 155.35ms | 1.547× | 1.92% | PASS |
| file_reads | `oltp_point_select` | 121.07ms | 67.10ms | 0.554× | 0.81% | PASS |
| file_reads | `oltp_range_select` | 31.39ms | 24.09ms | 0.767× | 2.53% | PASS |
| file_reads | `oltp_sum_range` | 29.42ms | 23.66ms | 0.804× | 2.18% | PASS |
| file_reads | `oltp_order_range` | 4.70ms | 4.21ms | 0.897× | 2.16% | PASS |
| file_reads | `oltp_distinct_range` | 5.71ms | 5.25ms | 0.919× | 2.23% | PASS |
| file_reads | `oltp_index_scan` | 13.70ms | 9.13ms | 0.667× | 1.64% | PASS |
| file_reads | `select_random_points` | 35.23ms | 32.67ms | 0.927× | 1.51% | PASS |
| file_reads | `select_random_ranges` | 16.78ms | 11.45ms | 0.683× | 1.27% | PASS |
| file_reads | `covering_index_scan` | 13.70ms | 7.64ms | 0.558× | 1.26% | PASS |
| file_reads | `groupby_scan` | 39.80ms | 41.25ms | 1.036× | 1.37% | PASS |
| file_reads | `index_join` | 13.67ms | 13.23ms | 0.968× | 2.00% | PASS |
| file_reads | `index_join_scan` | 5.33ms | 6.33ms | 1.187× | 1.16% | PASS |
| file_reads | `types_table_scan` | 1.26s | 1.32s | 1.045× | 1.72% | PASS |
| file_reads | `table_scan` | 1.54s | 1.41s | 0.919× | 1.81% | PASS |
| file_reads | `oltp_read_only` | 286.55ms | 207.49ms | 0.724× | 1.00% | PASS |
| file_writes | `oltp_bulk_insert` | 256.78ms | 373.20ms | 1.453× | 0.54% | PASS |
| file_writes | `oltp_insert` | 25.70ms | 49.06ms | 1.909× | 0.93% | PASS |
| file_writes | `oltp_update_index` | 101.16ms | 157.46ms | 1.557× | 1.37% | PASS |
| file_writes | `oltp_update_non_index` | 79.80ms | 113.69ms | 1.425× | 0.85% | PASS |
| file_writes | `oltp_delete_insert` | 79.52ms | 130.34ms | 1.639× | 1.06% | PASS |
| file_writes | `oltp_write_only` | 51.98ms | 86.94ms | 1.673× | 1.56% | PASS |
| file_writes | `types_delete_insert` | 49.89ms | 70.70ms | 1.417× | 1.56% | PASS |
| file_writes | `oltp_read_write` | 122.17ms | 173.88ms | 1.423× | 1.91% | PASS |
| ac_reads | `oltp_point_select` | 60.19ms | 66.63ms | 1.107× | 0.83% | PASS |
| ac_reads | `oltp_range_select` | 23.05ms | 23.38ms | 1.014× | 1.52% | PASS |
| ac_reads | `oltp_sum_range` | 22.18ms | 23.31ms | 1.051× | 1.85% | PASS |
| ac_reads | `oltp_order_range` | 4.27ms | 4.25ms | 0.995× | 1.29% | PASS |
| ac_reads | `oltp_distinct_range` | 5.27ms | 5.29ms | 1.004× | 1.00% | PASS |
| ac_reads | `oltp_index_scan` | 7.97ms | 9.20ms | 1.153× | 0.99% | PASS |
| ac_reads | `select_random_points` | 30.52ms | 33.56ms | 1.099× | 1.24% | PASS |
| ac_reads | `select_random_ranges` | 10.68ms | 11.57ms | 1.083× | 0.83% | PASS |
| ac_reads | `covering_index_scan` | 7.64ms | 7.63ms | 0.999× | 0.73% | PASS |
| ac_reads | `groupby_scan` | 39.92ms | 41.58ms | 1.042× | 0.81% | PASS |
| ac_reads | `index_join` | 10.22ms | 12.77ms | 1.249× | 1.68% | PASS |
| ac_reads | `index_join_scan` | 4.76ms | 6.25ms | 1.312× | 1.66% | PASS |
| ac_reads | `types_table_scan` | 1.26s | 1.31s | 1.036× | 1.89% | PASS |
| ac_reads | `table_scan` | 1.58s | 1.42s | 0.898× | 1.38% | PASS |
| ac_reads | `oltp_read_only` | 201.41ms | 210.44ms | 1.045× | 0.95% | PASS |
| ac_writes | `oltp_bulk_insert_ac` | 17.24ms | 56.85ms | 3.298× | 5.67% | PASS |
| ac_writes | `oltp_insert_ac` | 20.09ms | 78.85ms | 3.926× | 5.71% | PASS |
| ac_writes | `oltp_update_index_ac` | 21.43ms | 91.03ms | 4.248× | 3.76% | PASS |
| ac_writes | `oltp_update_non_index_ac` | 17.73ms | 69.22ms | 3.905× | 6.50% | PASS |
| ac_writes | `oltp_delete_insert_ac` | 19.34ms | 81.07ms | 4.192× | 6.78% | PASS |
| ac_writes | `oltp_write_only_ac` | 19.98ms | 81.91ms | 4.098× | 5.79% | PASS |
| ac_writes | `types_delete_insert_ac` | 16.75ms | 68.39ms | 4.083× | 5.91% | PASS |
| ac_writes | `oltp_read_write_ac` | 26.32ms | 89.25ms | 3.391× | 4.68% | PASS |

</details>

## Version-control latency

Wall time: 1m 18s. Samples per benchmark: 101.

| Benchmark | Median | Ceiling | Ceiling used | MAD | Result |
|---|---:|---:|---:|---:|---|
| `status_clean_many_tables` | 46.51ms | 200.00ms | 23.3% | 0.35% | PASS |
| `status_dirty_many_tables` | 48.50ms | 200.00ms | 24.2% | 0.47% | PASS |
| `diff_regular_working_one_table` | 43.59ms | 150.00ms | 29.1% | 0.60% | PASS |
| `diff_regular_working_many_tables` | 51.49ms | 200.00ms | 25.7% | 0.34% | PASS |
| `diff_stat_working_many_tables` | 51.77ms | 200.00ms | 25.9% | 0.59% | PASS |
| `diff_schema_working_many_tables` | 52.49ms | 200.00ms | 26.2% | 0.47% | PASS |
| `branch_list_many_branches` | 12.29ms | 100.00ms | 12.3% | 1.06% | PASS |
| `branch_create_delete` | 13.28ms | 100.00ms | 13.3% | 0.91% | PASS |
| `checkout_branch_clean` | 31.48ms | 200.00ms | 15.7% | 0.55% | PASS |
| `merge_data_no_conflicts` | 15.72ms | 150.00ms | 10.5% | 0.74% | PASS |
| `merge_schema_no_conflicts` | 11.73ms | 100.00ms | 11.7% | 0.97% | PASS |
| `merge_data_conflicts` | 56.02ms | 250.00ms | 22.4% | 0.51% | PASS |
| `merge_data_conflicts_with_resolve` | 56.19ms | 250.00ms | 22.5% | 0.59% | PASS |

Version-control ceiling result: **PASS**.

## Reproducing

The workload definitions live in `test/sysbench_compare*.sh` and `test/vc_perf_ceiling.sh`. The nightly workflow retains the complete raw samples and generated reports as Actions artifacts for 30 days.
