# WEEK 8 – Scaled Dot-Product Attention and Multi-Head Attention

## 1. Aim

To implement Scaled Dot-Product Attention and Multi-Head Attention using Python and PyTorch. The application demonstrates how attention mechanisms process input embeddings, calculate attention weights, combine multiple attention heads, and apply causal masking.

## 2. Technologies Used

- Python
- PyTorch
- Torch.nn
- Torch.nn.functional
- Math Library
- Google Colab

## 3. Folder Structure

WEEK8/
├── week8_colab.ipynb
└── README.md

## 4. Installation

Open the WEEK8 notebook in Google Colab.

Import the required libraries:

```python
import math
import torch
import torch.nn as nn
import torch.nn.functional as F
```

## 5. Configuration

Set the model parameters:

```python
batch_size = 1
seq_len = 3
d_model = 4
num_heads = 4
```

Here:

- `batch_size` represents the number of input samples.
- `seq_len` represents the number of tokens in the input sequence.
- `d_model` represents the embedding dimension.
- `num_heads` represents the number of attention heads.

The dimension of each attention head is calculated as:

```python
d_k = d_model // num_heads
```

## 6. Implementation Steps

1. Import the required PyTorch and Math libraries.
2. Create the `scaled_dot_product_attention()` function.
3. Calculate attention scores using Query (Q) and Key (K).
4. Scale the attention scores by the square root of the key dimension.
5. Apply the optional attention mask.
6. Apply the Softmax function to calculate attention weights.
7. Multiply attention weights with Value (V) to generate the attention output.
8. Create the `MultiHeadAttention` class using `nn.Module`.
9. Initialize Query, Key, Value, and Output linear layers.
10. Implement the `split_heads()` function to divide input embeddings into multiple heads.
11. Implement the `combine_heads()` function to combine attention heads.
12. Implement the `forward()` function to perform multi-head attention.
13. Generate random input embeddings using PyTorch.
14. Test unmasked self-attention.
15. Create a causal mask using a lower-triangular matrix.
16. Test masked attention and display the output shapes and attention weights.

## 7. Execution

Open the notebook in Google Colab.

Run the cells in the following order:

1. Import libraries and define the Scaled Dot-Product Attention function.
2. Define the MultiHeadAttention class.
3. Initialize input embeddings and model parameters.
4. Execute unmasked self-attention.
5. Execute causal masked attention.
6. Display attention weights and output tensors.

Run the complete notebook to view the results.

## 8. Sample Input

Model parameters:

Batch size: 1

Sequence length: 3

Embedding dimension: 4

Number of attention heads: 4

Input embeddings are generated using:

```python
torch.manual_seed(42)

x = torch.randn(batch_size, seq_len, d_model)
```

Causal mask:

```python
causal_mask = torch.tril(
    torch.ones(seq_len, seq_len)
).unsqueeze(0).unsqueeze(0)
```

## 9. Output

The program displays:

- Input tensor shape
- Output tensor shape
- Number of attention heads
- Attention weights shape
- Attention weights
- Multi-Head Attention output

Two attention tests are performed:

**Test 1: Unmasked Self-Attention**

- Every token can attend to all tokens in the sequence.
- Attention weights are calculated without a mask.

**Test 2: Causal Masking**

- Each token can attend only to itself and previous tokens.
- Future tokens are prevented from being accessed.
- A lower-triangular causal mask is applied.

Expected tensor shapes:

Input shape: `(1, 3, 4)`

Output shape: `(1, 3, 4)`

Attention weights shape: `(1, 4, 3, 3)`

## 10. Result

Successfully implemented Scaled Dot-Product Attention and Multi-Head Attention using PyTorch. The application calculates attention scores and weights, splits and combines multiple attention heads, and demonstrates unmasked self-attention and causal masking for sequence processing.

