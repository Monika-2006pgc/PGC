# PARALLEL MAXIMUM/MINIMUM SEARCH USING OPENMP

**Parallel Computing / GPU – Evaluation Experiment**

## Experiment Overview

Experiment: Parallel Maximum/Minimum Search  
Parallel Model: OpenMP  
Programming Language: C  
Dataset: Generated Integer Dataset  
Maximum Dataset Size: 400,000 values  
CPU Processors: 12  
Performance Metrics: Execution Time, Speedup, and Efficiency  

## 1. Problem Statement

Find the maximum and minimum values in a large dataset using parallel processing with OpenMP threads.

## 2. Objectives

1. Define the maximum and minimum search problem.
2. Implement maximum and minimum search using OpenMP.
3. Execute the program with different dataset sizes and thread counts.
4. Measure execution time, speedup, and efficiency.
5. Analyze the performance of the parallel implementation.

## 3. Parallel Model

**OpenMP**

OpenMP (Open Multi-Processing) is used to parallelize the search for maximum and minimum values using multiple threads.

The parallel implementation uses an OpenMP parallel for loop with reduction operations for maximum and minimum values.

## 4. Implementation

### 4.1 OpenMP Implementation

The OpenMP program reads the input dataset and distributes the search operation across multiple threads.

Each thread processes a portion of the dataset. OpenMP reduction operations combine the individual thread results to obtain the final maximum and minimum values.

### 4.2 Sequential Implementation

A sequential implementation is included to provide a baseline for calculating speedup and efficiency.

### 4.3 Dataset Generation

The dataset is generated using a C program and stored in:

`data/data.txt`

The experiment was evaluated using the following dataset sizes:

- 100,000 values
- 200,000 values
- 300,000 values
- 400,000 values

5. Project Structure
 ```
Eval-OpenMP-Parallel-Max-Min/
│
├── README.md
│
├── generate_data.c
├── generate_data
├── generate_graphs.py
├── max_min_openmp
├── max_min_sequential
│
├── data/
│   └── data.txt
│
├── src/
│   ├── max_min_openmp.c
│   └── max_min_sequential.c
│
├── results/
│   ├── results.csv
│   └── results.txt
│
└── graphs/
    ├── execution_time_vs_threads.png
    ├── execution_time_vs_dataset_size.png
    ├── threads_vs_dataset_size.png
    ├── speedup_vs_threads.png
    └── efficiency_vs_threads.png

 ```
## 6. Execution

### 6.1 Compile OpenMP Program

Command:

`gcc -O2 -fopenmp src/max_min_openmp.c -o max_min_openmp`

### 6.2 Compile Sequential Program

Command:

`gcc -O2 -fopenmp src/max_min_sequential.c -o max_min_sequential`

### 6.3 Run OpenMP Program

Command:

`./max_min_openmp`

### 6.4 Run Sequential Program

Command:

`./max_min_sequential`

### 6.5 Generate Performance Graphs

Command:

`python3 generate_graphs.py`

7. PERFORMANCE ANALYSIS

The experiment was executed using different dataset sizes and thread counts.

| Test | Dataset Size | Threads | CPU Processors | Sequential Time (s) | Parallel Time (s) | Speedup | Efficiency |
|---|---|---|---|---|---|---|---|
| 1 | 100,000 | 6 | 12 | 0.000243 | 0.001176 | 0.2066× | 3.44% |
| 2 | 100,000 | 8 | 12 | 0.000243 | 0.004268 | 0.0569× | 0.71% |
| 3 | 200,000 | 10 | 12 | 0.000411 | 0.007784 | 0.0528× | 0.53% |
| 4 | 200,000 | 12 | 12 | 0.000411 | 0.014891 | 0.0276× | 0.23% |
| 5 | 300,000 | 14 | 12 | 0.000804 | 0.012609 | 0.0638× | 0.46% |
| 6 | 400,000 | 16 | 12 | 0.000846 | 0.006312 | 0.1340× | 0.84% |

8. PERFORMANCE METRICS

8.1 Speedup

Speedup measures the performance improvement obtained from parallel execution.

Formula:

Speedup = Sequential Execution Time / Parallel Execution Time

8.2 Efficiency

Efficiency measures how effectively the available threads are utilized.

Formula:

Efficiency = (Speedup / Number of Threads) × 100

9. PERFORMANCE GRAPHS

| Section | Graph Name | Description | Graph File |
|---|---|---|---|
| 9.1 | Execution Time vs Threads | Shows the variation in OpenMP execution time with the number of threads. | execution_time_vs_threads.png |
| 9.2 | Execution Time vs Dataset Size | Shows the variation in execution time as dataset size increases. | execution_time_vs_dataset_size.png |
| 9.3 | Threads vs Dataset Size | Shows the thread count used for different dataset sizes. | threads_vs_dataset_size.png |
| 9.4 | Speedup vs Threads | Shows the measured speedup for different thread counts. | speedup_vs_threads.png |
| 9.5 | Efficiency vs Threads | Shows the measured parallel efficiency for different thread counts. | efficiency_vs_threads.png |

10. RESULTS AT A GLANCE

| Metric | Observed Result |
|---|---|
| Largest Dataset | 400,000 values |
| Highest Threads Tested | 16 |
| CPU Processors | 12 |
| Best Speedup | 0.2066× |
| Highest Efficiency | 3.44% |
| Best Performing Test | Test 1 |
| Parallel Faster Than Sequential | No |

11. ANALYSIS AND OBSERVATIONS

| No. | Observation |
|---|---|
| 1 | The sequential implementation achieved lower execution time than the OpenMP implementation for all tested cases. |
| 2 | Speedup remained below 1 for all tests, indicating that parallel execution was slower. |
| 3 | OpenMP introduces thread-management and synchronization overhead. |
| 4 | Efficiency remained low, ranging from 0.23% to 3.44%. |
| 5 | The best measured speedup was 0.2066× in Test 1. |
| 6 | The highest efficiency was 3.44%, also observed in Test 1. |

KEY OBSERVATION:

Increasing the number of threads did not directly improve performance because parallel execution overhead was greater than the computational benefit for the tested workloads.

12. CONCLUSION

The experiment demonstrates the implementation of parallel maximum and minimum search using OpenMP.

Different dataset sizes and thread counts were tested, and execution time, speedup, and efficiency were measured.

For the tested workloads, the sequential implementation performed better because the computation was relatively simple and the overhead associated with OpenMP thread management and synchronization was significant.

The experiment demonstrates that parallelization does not always result in faster execution, particularly when the workload is small or the computation per element is simple.

13. EXPERIMENT FILES

| No. | File / Folder | Description |
|---|---|---|
| 1 | src/max_min_openmp.c | OpenMP parallel implementation |
| 2 | src/max_min_sequential.c | Sequential baseline implementation |
| 3 | generate_data.c | Dataset generation program |
| 4 | generate_graphs.py | Performance graph generation script |
| 5 | data/data.txt | Input dataset |
| 6 | results/results.csv | Performance results in CSV format |
| 7 | results/results.txt | Performance results in text format |
| 8 | graphs/ | Contains all generated performance graphs |

OpenMP • Parallel Computing • Performance Analysis • C
