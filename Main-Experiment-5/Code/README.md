### CODE

### System Verification

```bash
nvidia-smi
nvcc --version
where.exe nvcc
where cl
```

##  Theory

A neural-network forward pass computes outputs by applying weighted sums and activation functions.

This experiment uses a two-layer feed-forward neural network.

###  Neural Network Forward Pass

The network performs the following operations:

**Layer 1:**

```text
Z1 = X × W1 + b1
A1 = ReLU(Z1)
```

**Layer 2:**

```text
Z2 = A1 × W2 + b2
Y = Sigmoid(Z2)
```

The forward pass consists of matrix multiplication with bias followed by activation functions.

This experiment performs inference (forward propagation) only. It does not include training, loss calculation, optimization, or backpropagation.

###  Matrix Multiplication with Bias

For matrices A and B:

- A has dimensions M × K.
- B has dimensions K × N.
- The output C has dimensions M × N.

The computation is:

```text
C[row, col] = Σ A[row, k] × B[k, col] + bias[col]
```

Each CUDA thread calculates one output matrix element and adds the corresponding bias value.

### ReLU Activation

ReLU stands for Rectified Linear Unit.

Formula:

```text
ReLU(x) = max(0, x)
```

- Negative values are converted to zero.
- Positive values remain unchanged.
- Each CUDA thread processes one array element.

###  Sigmoid Activation

The sigmoid activation function maps real-valued inputs into values between 0 and 1.

Formula:

```text
Sigmoid(x) = 1 / (1 + exp(-x))
```
