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

## 5. Project Structure

Eval-OpenMP-Parallel-Max-Min/

├── README.md

├── generate_data.c

├── generate_data

├── generate_graphs.py

├── max_min_openmp

├── max_min_sequential

├── data/

│   └── data.txt

├── src/

│   ├── max_min_openmp.c

│   └── max_min_sequential.c

├── results/

│   ├── results.csv

│   └── results.txt

└── graphs/

    ├── execution_time_vs_threads.png

    ├── execution_time_vs_dataset_size.png

    ├── threads_vs_dataset_size.png

    ├── speedup_vs_threads.png

    └── efficiency_vs_threads.png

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

## 7. Performance Analysis

The experiment was executed using different dataset sizes and thread counts.

| Test | Dataset Size | Threads | CPU Processors | Sequential Time (s) | Parallel Time (s) | Speedup | Efficiency |
|---|---:|---:|---:|---:|---:|---:|---:|
| 1 | 100,000 | 6 | 12 | 0.000243 | 0.001176 | 0.2066× | 3.44% |
| 2 | 100,000 | 8 | 12 | 0.000243 | 0.004268 | 0.0569× | 0.71% |
| 3 | 200,000 | 10 | 12 | 0.000411 | 0.007784 | 0.0528× | 0.53% |
| 4 | 200,000 | 12 | 12 | 0.000411 | 0.014891 | 0.0276× | 0.23% |
| 5 | 300,000 | 14 | 12 | 0.000804 | 0.012609 | 0
