# Warp-Level CUDA Reductions for Softmax and LayerNorm

> A CUDA implementation and performance study comparing **Shared-Memory Block Reduction** and **Warp-Level Shuffle Reduction** for Softmax and LayerNorm across different input matrix sizes.

## Table of Contents
- [Overview](#overview)
- [Problem Statement](#problem-statement)
- [Objectives](#objectives)
- [Concepts](#concepts)
- [Proposed Approach](#proposed-approach)
- [Experimental Setup](#experimental-setup)
- [Tested Matrix Sizes](#tested-matrix-sizes)
- [Implementation and Testing](#implementation-and-testing)
- [Results and Graphs](#results-and-graphs)
- [Correctness and Numerical Accuracy](#correctness-and-numerical-accuracy)
- [How to Run](#how-to-run)
- [Repository Structure](#repository-structure)
- [Conclusion](#conclusion)

## Overview

Softmax and LayerNorm are important operations used in deep-learning models, including Transformer architectures. Both operations require reduction calculations such as maximum, sum, mean, and variance.

This project implements and compares two CUDA reduction approaches:

1. **Shared-Memory Reduction** – threads in a CUDA block write intermediate values to shared memory and combine them to produce a result.
2. **Warp-Level Shuffle Reduction** – threads within a warp exchange values directly using warp shuffle instructions, reducing the need for shared-memory communication for warp-level exchanges.

The two approaches are evaluated for both Softmax and LayerNorm using different matrix sizes. The main evaluation metrics are execution time and numerical accuracy against a CPU reference.

## Problem Statement

Softmax and LayerNorm require reduction operations that involve communication and coordination between GPU threads. The way threads exchange intermediate values can affect execution time and performance.

The project implements Shared-Memory Reduction and Warp-Level Shuffle Reduction for Softmax and LayerNorm, then compares their execution time and numerical accuracy across different input matrix sizes on an NVIDIA GPU.

## Objectives

- Understand the reduction operations used in Softmax and LayerNorm.
- Implement CPU reference versions for validation.
- Implement CUDA kernels using shared-memory reduction.
- Implement CUDA kernels using warp-level shuffle reduction.
- Test the implementations with multiple matrix dimensions.
- Compare execution time between the two CUDA approaches.
- Measure numerical error against CPU reference results.
- Study how input size affects performance.

## Concepts

### Softmax

Softmax converts a set of input scores into probability-like values. The output values are non-negative and sum to approximately 1 along the selected dimension.

A numerically stable implementation commonly subtracts the maximum input value before exponentiation:

\[
\operatorname{Softmax}(x_i)=
\frac{\exp(x_i-\max(x))}
{\sum_j \exp(x_j-\max(x))}
\]

The maximum and sum are reduction operations.

### Layer Normalization (LayerNorm)

LayerNorm normalizes values using their mean and variance over the selected feature dimension. A simplified expression is:

\[
\operatorname{LayerNorm}(x_i)=
\frac{x_i-\mu}{\sqrt{\sigma^2+\epsilon}}\gamma+\beta
\]

where:
- \(\mu\) is the mean,
- \(\sigma^2\) is the variance,
- \(\epsilon\) is a small value for numerical stability,
- \(\gamma\) and \(\beta\) are scale and shift parameters (when enabled).

Mean and variance calculations use reductions.

### Shared-Memory Reduction

Threads in a CUDA thread block place intermediate values in shared memory. The block combines these values to calculate the reduction result. Threads must coordinate correctly, and block-level synchronization may be required.

### Warp-Level Shuffle Reduction

A warp is a group of GPU threads that execute together. CUDA shuffle instructions allow threads in the same warp to exchange register values directly. This can reduce shared-memory traffic and synchronization for reductions that fit within a warp-level exchange pattern.

## Proposed Approach

The project evaluates the following combinations:

| Operation | CUDA approach 1 | CUDA approach 2 |
|---|---|---|
| Softmax | Shared-Memory Reduction | Warp-Level Shuffle Reduction |
| LayerNorm | Shared-Memory Reduction | Warp-Level Shuffle Reduction |

For each tested matrix size:
1. Prepare the input matrix.
2. Calculate the CPU reference result.
3. Run the Softmax and LayerNorm CUDA implementations.
4. Repeat benchmark runs (the program output reports progress such as `Run 1 of 5` through `Run 5 of 5`).
5. Record execution time.
6. Compare GPU results with the CPU reference to measure numerical error.
7. Save benchmark data and generate comparison graphs.

**Meaning of “Run 5 of 5”:** the fifth repetition of the same benchmark configuration has completed. It does not mean five different matrices.

## Experimental Setup

| Parameter | Configuration |
|---|---|
| GPU | NVIDIA GeForce RTX 5060 Ti |
| GPU Compute Capability | 12.0 |
| CUDA Toolkit | 13.4 |
| CUDA block size | 256 threads |
| Warps per block | 8 |

The values above are the configuration reported by the project test environment. Add the host operating system, compiler version, driver version, and CPU model here if they are recorded in your environment.

## Tested Matrix Sizes

The project tests the following matrix dimensions:

| Matrix size | Rows | Columns | Number of elements |
|---|---:|---:|---:|
| `1024 × 256` | 1,024 | 256 | 262,144 |
| `2048 × 1024` | 2,048 | 1,024 | 2,097,152 |
| `4096 × 4096` | 4,096 | 4,096 | 16,777,216 |

The same matrix-size configurations are used to evaluate Softmax and LayerNorm with both CUDA reduction approaches.

## Implementation and Testing

The implementation contains these logical parts:

1. **Input module** – prepares matrices of different dimensions.
2. **CPU reference module** – calculates reference Softmax and LayerNorm outputs.
3. **Shared-memory CUDA module** – performs reductions using block shared memory.
4. **Warp-shuffle CUDA module** – performs reductions using warp shuffle instructions.
5. **Evaluation module** – measures execution time, checks numerical error, and records results.

The test output includes benchmark repetitions, execution timings, and numerical comparison information. The test log also reports completion of the test cases.

## Results and Graphs

Place the generated project graphs in `report/graphs/` and retain the filenames below. These Markdown image links will display the graphs on GitHub when the files are committed to the repository.

### Softmax comparison

![Softmax comparison](report/graphs/softmax_comparison.png)

### LayerNorm comparison

![LayerNorm comparison](report/graphs/layernorm_comparison.png)

### Warp-level speedup

![Warp-level speedup](report/graphs/warp_speedup.png)

### Overall performance

![Overall performance](report/graphs/overall_performance.png)

### Benchmark data

If the project includes `results/performance.csv`, commit it and link it here:

[View raw benchmark results](results/performance.csv)

For a complete results report, include the measured values from the CSV in a table with:
- Matrix dimensions
- Operation (Softmax or LayerNorm)
- Reduction approach (Shared Memory or Warp Shuffle)
- Average execution time
- Maximum numerical error
- Speedup, if calculated

**Important:** Do not enter estimated or illustrative timings. Copy the actual measured values from the benchmark CSV generated by the project.

## Correctness and Numerical Accuracy

GPU results are checked against CPU reference outputs. Numerical error indicates the difference between the GPU result and the CPU reference.

The project test output includes numerical-error checks and a completion message after the test cases finish. Include the exact maximum-error values from the final benchmark output or CSV when publishing the final results.

## How to Run

The exact build and run commands depend on the build files included in this repository. Use the commands documented by the project itself (for example, its `CMakeLists.txt`, Makefile, or provided build script).

Typical workflow:

1. Install a compatible NVIDIA GPU driver.
2. Install the CUDA Toolkit.
3. Open a terminal in the project root directory.
4. Build the CUDA source using the repository's build configuration.
5. Run the generated executable.
6. Check the terminal output and the generated results/graphs.

Before publishing, replace this section with the exact commands tested on your machine. Do not copy commands for a build system that is not present in the repository.

## Repository Structure

The following is the expected layout for the report and generated artifacts. Adjust names to match the actual source tree before committing:

```text
.
├── README.md
├── src/                       # CUDA and CPU implementation files
├── results/
│   └── performance.csv        # Recorded benchmark results
└── report/
    └── graphs/
        ├── softmax_comparison.png
        ├── layernorm_comparison.png
        ├── warp_speedup.png
        └── overall_performance.png
```

Keep the source files, CSV results, and graph image files in the repository. A README image link works only if the referenced image file is also committed at that relative path.

## Conclusion

This project implements and compares two CUDA reduction techniques—Shared-Memory Reduction and Warp-Level Shuffle Reduction—for Softmax and LayerNorm. By testing different matrix dimensions and measuring execution time and numerical accuracy against CPU reference results, the project studies the performance trade-offs of the two approaches.

---

## Project Status

- [x] CPU reference for Softmax
- [x] CPU reference for LayerNorm
- [x] Shared-memory CUDA kernels
- [x] Warp-level shuffle CUDA kernels
- [x] Benchmark and correctness test execution
- [ ] Add final measured benchmark table from `results/performance.csv`
- [ ] Verify that all graph files referenced above are committed to GitHub
- [ ] Add exact build and run commands from the repository
