# PR2 auto-generated findings (verify before quoting)

- Runs: 1680 kept, 180 dropped so every method in a case covers the same seconds.
- Rule violations: 0; consistency failures: 0.
- Max starvation rate (cells with demand but zero delivery) in any run: 0.125.

## Proposed vs best baseline (delivered throughput)

| Case | Best baseline | Baseline | Proposed | Δ Gbps | Δ % | vs Equal RF | Stranded (base→prop) | Jain (base→prop) | n s |
|---|---|---:|---:|---:|---:|---:|---|---|---:|
| 10k-pop | Equal RF | 662.0 | 684.3 | +22.4 | +3.4% | +3.4% | 17.9→0.0 | 0.967→0.972 | 60 |
| 10k-uniform · ISL×0.1 | Greedy-uncoordinated | 935.2 | 955.2 | +20.0 | +2.1% | +4.5% | 64.8→44.8 | 0.996→0.997 | 60 |
| 10k-uniform · ISL×0.5 | Greedy-uncoordinated | 939.4 | 986.7 | +47.3 | +5.0% | +6.9% | 60.6→13.3 | 0.996→1.000 | 60 |
| 1k-pop | Equal RF | 108.8 | 109.3 | +0.6 | +0.5% | +0.5% | 0.0→0.0 | 0.999→0.999 | 60 |
| 5k-wide-pap · ISL×0.1 | Greedy-uncoordinated | 494.1 | 498.1 | +4.0 | +0.8% | +4.0% | 0.0→0.3 | 1.000→1.000 | 60 |
| 5k-wide-pap · ISL×0.1 · GW×0.5 | Greedy-uncoordinated | 458.7 | 486.2 | +27.5 | +6.0% | +9.6% | 35.4→12.2 | 0.990→0.999 | 60 |
| 5k-wide-pap · ISL×0.5 | Greedy-uncoordinated | 494.1 | 498.3 | +4.2 | +0.9% | +3.9% | 0.0→0.1 | 1.000→1.000 | 60 |

## RF admission ceilings (from terminal files)

Sum over cells of min(terminals×100 Mbps, 8 channels × 1.28 Gbps). No allocator can admit more.

- 10k-hotspot-north: 251.2 Gbps
- 10k-hotspot-pap: 251.2 Gbps
- 10k-pop: 684.4 Gbps
- 10k-uniform: 1000.0 Gbps
- 1k-pop: 109.3 Gbps
- 1k-uniform: 100.0 Gbps
- 5k-wide-north: 500.0 Gbps
- 5k-wide-pap: 500.0 Gbps
- 5k-wide-south: 500.0 Gbps

## Median allocation time per simulated second

- Demand-proportional: 0.0211 s
- Equal RF: 0.0486 s
- Greedy-uncoordinated: 0.00695 s
- Proposed (scored-rf): 5.32 s

## Shell-0 load

| Case | Method | Admitted on shell 0 (Gbps) | Shell-0 share | Stranded shell 0 | Stranded shells 1–4 | Shell-0 sats over 20.8 Gbps |
|---|---|---:|---:|---:|---:|---:|
| 10k-pop | Demand-proportional | 257.1 | 38% | 106.1 | 0.0 | 5.9 |
| 10k-pop | Equal RF | 176.8 | 26% | 17.9 | 0.0 | 4.7 |
| 10k-pop | Greedy-uncoordinated | 49.7 | 26% | 0.0 | 0.0 | 0.0 |
| 10k-pop | Proposed (scored-rf) | 168.9 | 25% | 0.0 | 0.0 | 0.1 |
| 10k-uniform · GW×0.75 | Greedy-uncoordinated | 231.7 | 23% | 102.0 | 0.0 | 8.0 |
| 10k-uniform · ISL×0.1 | Demand-proportional | 251.3 | 25% | 79.0 | 7.9 | 8.1 |
| 10k-uniform · ISL×0.1 | Equal RF | 248.1 | 25% | 77.3 | 8.5 | 7.9 |
| 10k-uniform · ISL×0.1 | Greedy-uncoordinated | 231.7 | 23% | 60.6 | 4.2 | 8.0 |
| 10k-uniform · ISL×0.1 | Proposed (scored-rf) | 184.6 | 18% | 13.8 | 31.0 | 4.6 |
| 10k-uniform · ISL×0.5 | Demand-proportional | 251.3 | 25% | 79.0 | 0.0 | 8.1 |
| 10k-uniform · ISL×0.5 | Equal RF | 248.1 | 25% | 77.3 | 0.0 | 7.9 |
| 10k-uniform · ISL×0.5 | Greedy-uncoordinated | 231.7 | 23% | 60.6 | 0.0 | 8.0 |
| 10k-uniform · ISL×0.5 | Proposed (scored-rf) | 183.7 | 18% | 13.3 | 0.0 | 3.7 |
| 1k-pop | Demand-proportional | 56.2 | 53% | 0.0 | 0.0 | 0.0 |
| 1k-pop | Equal RF | 30.1 | 28% | 0.0 | 0.0 | 0.0 |
| 1k-pop | Greedy-uncoordinated | 31.0 | 30% | 0.0 | 0.0 | 0.0 |
| 1k-pop | Proposed (scored-rf) | 109.3 | 100% | 0.0 | 0.0 | 0.0 |
| 5k-wide-pap · GW×0.75 | Greedy-uncoordinated | 119.8 | 24% | 0.5 | 0.0 | 0.0 |
| 5k-wide-pap · ISL×0.1 | Demand-proportional | 209.7 | 42% | 70.8 | 0.0 | 5.1 |
| 5k-wide-pap · ISL×0.1 | Equal RF | 131.7 | 27% | 12.6 | 0.4 | 1.9 |
| 5k-wide-pap · ISL×0.1 | Greedy-uncoordinated | 119.8 | 24% | 0.0 | 0.0 | 0.0 |
| 5k-wide-pap · ISL×0.1 | Proposed (scored-rf) | 167.4 | 34% | 0.1 | 0.2 | 0.5 |
| 5k-wide-pap · ISL×0.1 · GW×0.5 | Demand-proportional | 209.7 | 42% | 125.2 | 0.0 | 5.1 |
| 5k-wide-pap · ISL×0.1 · GW×0.5 | Equal RF | 131.7 | 27% | 47.2 | 1.3 | 1.9 |
| 5k-wide-pap · ISL×0.1 · GW×0.5 | Greedy-uncoordinated | 119.8 | 24% | 35.4 | 0.0 | 0.0 |
| 5k-wide-pap · ISL×0.1 · GW×0.5 | Proposed (scored-rf) | 85.5 | 17% | 0.1 | 12.1 | 0.0 |
| 5k-wide-pap · ISL×0.5 | Demand-proportional | 209.7 | 42% | 70.8 | 0.0 | 5.1 |
| 5k-wide-pap · ISL×0.5 | Equal RF | 131.7 | 27% | 12.6 | 0.0 | 1.9 |
| 5k-wide-pap · ISL×0.5 | Greedy-uncoordinated | 119.8 | 24% | 0.0 | 0.0 | 0.0 |
| 5k-wide-pap · ISL×0.5 | Proposed (scored-rf) | 167.4 | 34% | 0.1 | 0.0 | 0.5 |
| 5k-wide-south | Greedy-uncoordinated | 117.8 | 24% | 0.0 | 0.0 | 0.0 |
