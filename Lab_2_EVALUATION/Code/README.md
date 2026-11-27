## Source Code and Execution Commands

### 1. Navigate to Project Folder

```bash
cd CUDA_Convolution_Project
```

### 2. Compile CPU Code

```bash
g++ src/cpu_reference.cpp -o cpu_reference
```

### 3. Compile Naive CUDA Code

```bash
nvcc src/naive_convolution.cu -o naive_convolution
```

### 4. Compile Constant Memory CUDA Code

```bash
nvcc src/constant_memory.cu -o constant_memory
```

### 5. Compile Shared Memory CUDA Code

```bash
nvcc src/shared_memory.cu -o shared_memory
```

### 6. Execute CPU Program

```bash
./cpu_reference
```

### 7. Execute Naive CUDA Program

```bash
./naive_convolution
```

### 8. Execute Constant Memory CUDA Program

```bash
./constant_memory
```

### 9. Execute Shared Memory CUDA Program

```bash
./shared_memory
```

### 10. Compare CPU and GPU Results

```bash
python compare_results.py
```

### 11. Generate Performance Analysis

```bash
python performance_analysis.py
```

### 12. Check NVIDIA GPU

```bash
nvidia-smi
```

### 13. Check CUDA Compiler

```bash
nvcc --version
```

## Calculation Code

### 2D Average Convolution Formula

For each output pixel:

```text
Output(i,j) = Sum of filter pixels / (N × N)
```

### Example: 3×3 Filter

```text
Input Matrix:

10  20  30
40  50  60
70  80  90

Calculation:

Sum = 10 + 20 + 30 + 40 + 50 + 60 + 70 + 80 + 90

Sum = 450

Output = 450 / (3 × 3)

Output = 450 / 9

Output = 50
```

### Example: 5×5 Filter

```text
Output = Sum of 25 pixels / 25
```

### Example: 7×7 Filter

```text
Output = Sum of 49 pixels / 49
```

## Performance Calculation

### Speedup Formula

```text
Speedup = CPU Execution Time / GPU Execution Time
```

### Naive CUDA Speedup for 3×3

```text
CPU Time = 42.3285 ms
GPU Time = 0.0866 ms

Speedup = 42.3285 / 0.0866

Speedup = 488.78 times
```

### Constant Memory Speedup for 3×3

```text
Speedup = 42.3285 / 0.0901

Speedup = 469.80 times
```

### Shared Memory Speedup for 3×3

```text
Speedup = 42.3285 / 0.0845

Speedup = 500.93 times
```

## Performance Results

| Filter Size | CPU (ms) | Naive CUDA (ms) | Constant Memory (ms) | Shared Memory (ms) |
|---|---:|---:|---:|---:|
| 3×3 | 42.3285 | 0.0866 | 0.0901 | 0.0845 |
| 5×5 | 82.6065 | 0.1356 | 0.1650 | 0.1444 |
| 7×7 | 155.8290 | 0.2549 | 0.2870 | 0.1681 |
