# 2D Convolution and Image Filtering Using CUDA

## 1. Project Overview

This project implements 2D convolution for image filtering using CPU and NVIDIA CUDA GPU programming.

The main aim is to compare the performance of different CUDA memory optimisation techniques.

## 2. Objectives

- Implement 2D convolution using CPU.
- Implement basic CUDA convolution.
- Optimise CUDA using Constant Memory.
- Optimise CUDA using Shared Memory Tiling.
- Compare execution times and output correctness.

## 3. Technologies Used

- CUDA C/C++
- Python
- NVIDIA CUDA Toolkit
- Visual Studio Code

## 4. System Architecture

The architecture shows the flow of image processing using CPU and three CUDA implementations.

```text
             Input Grayscale Image
                  (2048 × 2048)
                         |
              +----------+----------+
              |                     |
         CPU Reference           CUDA GPU
              |                     |
          CPU Output        +--------+--------+
                            |        |        |
                          Naive   Constant  Shared
                          CUDA    Memory   Memory
                            |        |        |
                            +--------+--------+
                                     |
                              GPU Output Images
                                     |
                           Correctness Comparison
                              (CPU vs GPU)
                                     |
                            Performance Analysis
                                     |
                             Graphs and CSV
```

## 5. Implementations

### 1. CPU Reference

Performs 2D convolution using the CPU. It is used as a reference for checking GPU output correctness.

### 2. Naive CUDA

Each GPU thread calculates one output pixel by directly accessing image pixels from Global Memory.

### 3. Constant Memory CUDA

Stores filter coefficients in Constant Memory so GPU threads can access commonly used filter values efficiently.

### 4. Shared Memory Tiling CUDA

Divides the image into smaller tiles and loads image pixels into Shared Memory. Threads reuse these pixels, reducing repeated Global Memory access.

## 6. Input Details

- Image Size: 2048 × 2048 pixels
- Image Type: Grayscale
- Filter Sizes: 3×3, 5×5 and 7×7

## 7. Performance Comparison

The execution time of CPU and three CUDA implementations was measured for different filter sizes.

| Filter Size | CPU (ms) | Naive CUDA (ms) | Constant Memory (ms) | Shared Memory (ms) |
|---|---:|---:|---:|---:|
| 3×3 | 42.3285 | 0.0866 | 0.0901 | **0.0845** |
| 5×5 | 82.6065 | **0.1356** | 0.1650 | 0.1444 |
| 7×7 | 155.8290 | 0.2549 | 0.2870 | **0.1681** |

## 8. Correctness Validation

The GPU outputs were compared with the CPU reference outputs.

| Parameter | Result |
|---|---:|
| Total Comparisons | 9 |
| Passed Comparisons | 9 |
| Failed Comparisons | 0 |
| Mismatched Pixels | 0 |
| Tolerance | 0.0002 |

All 9 comparisons passed successfully with zero mismatched pixels.

## 9. Performance Analysis

- Shared Memory CUDA achieved the lowest execution time for 3×3 and 7×7 filters.
- Naive CUDA achieved the lowest execution time for the 5×5 filter.
- Constant Memory performance was slightly slower than Naive CUDA in these tests.
- Larger filter sizes require more calculations.
- Shared Memory reduces repeated Global Memory access by allowing threads to reuse image pixels.

## 10. Results

The project successfully implemented 2D convolution using CPU and three CUDA implementations.

Performance comparison was carried out using different filter sizes. Graphs and CSV files were generated to analyse the results.

## 11. Conclusion

This project demonstrates how GPU parallel processing can be used for image filtering.

It compares Naive CUDA, Constant Memory and Shared Memory Tiling techniques. The results show that different memory optimisation techniques perform differently depending on the filter size.

## 12. Author

**Monika M. Bhandari**

B.E. Computer Science and Artificial Intelligence Engineering

KLE Technological University, Hubballi
