# benchmark_md

Benchmark package for comparing molecular dynamics production speed across multiple systems in **Amber** and **GROMACS**.

## Included files

- `GPR3_R1_test_package_20260429.tar.bz2`: packaged benchmark inputs and reference outputs
- `GPR3_R1_test_package_20260429.contents`: archive manifest

## Included systems

The package currently contains 3 benchmarked systems:

1. `GPR3_R1`
2. `m06_large`
3. `m06_small`

## Benchmark prompt

Use the following prompt to compare simulation speed across systems:

```text
Untar the benchmark package and inspect all included systems.

For each system, first check the local Amber and GROMACS installations and confirm which GPU-enabled binaries are available.
Do not use CPU-only binaries if a GPU version is installed.

Required checks before running benchmarks:
- check local Amber install
- check local GROMACS install
- identify GPU-enabled binaries, such as pmemd.cuda_SPFP / pmemd.cuda_DPFP and gmx mdrun GPU support
- check GPU model and current GPU availability

Then benchmark each system and compare Amber vs GROMACS simulation performance.

For every system, report:
- system name
- atom count
- input file used
- engine used (Amber or GROMACS)
- exact binary used
- whether GPU version was used
- wall time of the short benchmark
- performance in ns/day

If both Amber and GROMACS inputs are available for the same system, benchmark both and compare directly.
If only one engine is available for a system, report that clearly.

Output a final comparison table summarizing:
- system
- Amber ns/day
- GROMACS ns/day
- speed ratio (GROMACS/Amber)
- notes on GPU utilization or bottlenecks
```

## Notes

- `GPR3_R1` includes both Amber- and GROMACS-related restart/input materials.
- `m06_large` includes the original large Amber system and GROMACS `pull.tpr` / `pull.log` reference.
- `m06_small` includes the reduced Amber test system and benchmark outputs.
- Always verify that the tested command is the GPU build before interpreting performance numbers.
