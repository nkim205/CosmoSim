Means over simulated seconds (± std for throughput). Per-cell metrics (Jain, starvation) use CosmoSim's estimated per-cell delivery.

### 10k-pop  (n = 60 s per method)

| Method | Delivered (Gbps) | Stranded (Gbps) | Demand sat. | Jain (delivered) | Worst-cell sat. | Active feeders ≥90% busy | Alloc. time (s) |
|---|---:|---:|---:|---:|---:|---:|---:|
| Proposed (scored-rf) | 684.3 ± 0.0 | 0.0 ± 0.0 | 0.684 | 0.972 | 0.070 | 0.696 | 5.61 |
| Equal RF | 662.0 ± 5.3 | 17.9 ± 7.4 | 0.662 | 0.967 | 0.065 | 0.659 | 0.05 |
| Demand-proportional | 577.3 ± 7.6 | 106.1 ± 7.6 | 0.577 | 0.929 | 0.036 | 0.579 | 0.02 |
| Greedy-uncoordinated | 190.0 ± 0.0 | 0.0 ± 0.0 | 0.190 | 0.680 | 0.070 | 0.562 | 0.00 |

### 10k-uniform · ISL×0.1  (n = 60 s per method)

| Method | Delivered (Gbps) | Stranded (Gbps) | Demand sat. | Jain (delivered) | Worst-cell sat. | Active feeders ≥90% busy | Alloc. time (s) |
|---|---:|---:|---:|---:|---:|---:|---:|
| Proposed (scored-rf) | 955.2 ± 13.5 | 44.8 ± 13.5 | 0.955 | 0.997 | 0.829 | 0.567 | 10.73 |
| Equal RF | 914.3 ± 7.3 | 85.7 ± 7.3 | 0.914 | 0.986 | 0.686 | 0.563 | 0.05 |
| Demand-proportional | 913.1 ± 6.7 | 86.9 ± 6.7 | 0.913 | 0.984 | 0.676 | 0.577 | 0.04 |
| Greedy-uncoordinated | 935.2 ± 5.0 | 64.8 ± 5.0 | 0.935 | 0.996 | 0.779 | 0.571 | 0.02 |

### 10k-uniform · ISL×0.5  (n = 60 s per method)

| Method | Delivered (Gbps) | Stranded (Gbps) | Demand sat. | Jain (delivered) | Worst-cell sat. | Active feeders ≥90% busy | Alloc. time (s) |
|---|---:|---:|---:|---:|---:|---:|---:|
| Proposed (scored-rf) | 986.7 ± 16.8 | 13.3 ± 16.8 | 0.987 | 1.000 | 0.954 | 0.737 | 10.73 |
| Equal RF | 922.7 ± 7.4 | 77.3 ± 7.4 | 0.923 | 0.987 | 0.701 | 0.703 | 0.05 |
| Demand-proportional | 921.0 ± 6.5 | 79.0 ± 6.5 | 0.921 | 0.985 | 0.678 | 0.692 | 0.04 |
| Greedy-uncoordinated | 939.4 ± 4.6 | 60.6 ± 4.6 | 0.939 | 0.996 | 0.808 | 0.693 | 0.02 |

### 1k-pop  (n = 60 s per method)

| Method | Delivered (Gbps) | Stranded (Gbps) | Demand sat. | Jain (delivered) | Worst-cell sat. | Active feeders ≥90% busy | Alloc. time (s) |
|---|---:|---:|---:|---:|---:|---:|---:|
| Proposed (scored-rf) | 109.3 ± 0.0 | 0.0 ± 0.0 | 0.962 | 0.999 | 0.701 | 0.557 | 0.97 |
| Equal RF | 108.8 ± 0.7 | 0.0 ± 0.0 | 0.957 | 0.999 | 0.665 | 0.311 | 0.05 |
| Demand-proportional | 105.4 ± 0.0 | 0.0 ± 0.0 | 0.927 | 0.874 | 0.000 | 0.228 | 0.01 |
| Greedy-uncoordinated | 102.6 ± 0.0 | 0.0 ± 0.0 | 0.902 | 0.995 | 0.674 | 0.301 | 0.00 |

### 5k-wide-pap · ISL×0.1  (n = 60 s per method)

| Method | Delivered (Gbps) | Stranded (Gbps) | Demand sat. | Jain (delivered) | Worst-cell sat. | Active feeders ≥90% busy | Alloc. time (s) |
|---|---:|---:|---:|---:|---:|---:|---:|
| Proposed (scored-rf) | 498.1 ± 0.9 | 0.3 ± 0.9 | 0.996 | 1.000 | 0.989 | 0.616 | 5.16 |
| Equal RF | 479.1 ± 5.2 | 12.9 ± 10.0 | 0.958 | 0.996 | 0.737 | 0.617 | 0.05 |
| Demand-proportional | 427.6 ± 8.5 | 70.8 ± 8.5 | 0.855 | 0.979 | 0.586 | 0.698 | 0.02 |
| Greedy-uncoordinated | 494.1 ± 0.0 | 0.0 ± 0.0 | 0.988 | 1.000 | 0.985 | 0.495 | 0.01 |

### 5k-wide-pap · ISL×0.1 · GW×0.5  (n = 60 s per method)

| Method | Delivered (Gbps) | Stranded (Gbps) | Demand sat. | Jain (delivered) | Worst-cell sat. | Active feeders ≥90% busy | Alloc. time (s) |
|---|---:|---:|---:|---:|---:|---:|---:|
| Proposed (scored-rf) | 486.2 ± 6.5 | 12.2 ± 6.5 | 0.972 | 0.999 | 0.900 | 0.867 | 5.08 |
| Equal RF | 443.5 ± 14.2 | 48.5 ± 9.9 | 0.887 | 0.980 | 0.440 | 0.854 | 0.05 |
| Demand-proportional | 373.2 ± 10.6 | 125.2 ± 10.6 | 0.746 | 0.932 | 0.305 | 0.860 | 0.02 |
| Greedy-uncoordinated | 458.7 ± 3.0 | 35.4 ± 3.0 | 0.917 | 0.990 | 0.720 | 0.813 | 0.01 |

### 5k-wide-pap · ISL×0.5  (n = 60 s per method)

| Method | Delivered (Gbps) | Stranded (Gbps) | Demand sat. | Jain (delivered) | Worst-cell sat. | Active feeders ≥90% busy | Alloc. time (s) |
|---|---:|---:|---:|---:|---:|---:|---:|
| Proposed (scored-rf) | 498.3 ± 0.1 | 0.1 ± 0.1 | 0.997 | 1.000 | 0.991 | 0.664 | 5.15 |
| Equal RF | 479.4 ± 5.1 | 12.6 ± 9.6 | 0.959 | 0.996 | 0.739 | 0.645 | 0.05 |
| Demand-proportional | 427.6 ± 8.5 | 70.8 ± 8.5 | 0.855 | 0.979 | 0.586 | 0.728 | 0.02 |
| Greedy-uncoordinated | 494.1 ± 0.0 | 0.0 ± 0.0 | 0.988 | 1.000 | 0.985 | 0.500 | 0.01 |
