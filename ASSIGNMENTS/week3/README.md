
# WEEK 3 – Positional Encoding in Transformers

## Aim

To implement Positional Encoding using Python and NumPy. The program generates positional encoding values using sine and cosine functions and adds them to word embeddings to provide positional information to tokens.

## Technologies Used

- Python
- NumPy
- Positional Encoding
- Sine and Cosine Functions
- Word Embeddings

## Tools Used

- Python
- Google Colab
- Visual Studio Code
- Jupyter Notebook

## Folder Structure

```text
WEEK11/
├── Positional_Encoding.ipynb
└── README.md
```

## Installation Steps

1. Install Python on your system.

2. Open the WEEK11 folder in VS Code or Google Colab.

3. Install the required NumPy library:

```bash
pip install numpy
```

4. Import NumPy into the Python program.

## Execution Steps

1. Open the Positional_Encoding.ipynb file.
2. Import the NumPy library.
3. Define the input sentence as a list of tokens.
4. Set the embedding dimension (d_model).
5. Define sample word embeddings.
6. Create an empty positional encoding matrix.
7. Calculate positional encoding using sine and cosine functions.
8. Add positional encoding values to the word embeddings.
9. Display the tokens, word embeddings, positional encoding, and final encoding.

## Expected Output

The program displays the input tokens, original word embeddings, positional encoding values, and final encoding values.

**Example:**

Input:

```text
Tokens:
['The', 'dog', 'chases', 'the', 'cat']
```

Output:

```text
Word Embeddings:
[[0.1 0.2 0.3 0.4 0.5]
 [0.2 0.3 0.4 0.5 0.6]
 ...]

Positional Encoding:
[[0.0000 1.0000 ...]
 ...]

Final Encoding (Embedding + PE):
[[0.1000 1.2000 ...]
 ...]
```

## Result

Successfully implemented Positional Encoding using Python and NumPy. Generated sine and cosine positional values and added them to word embeddings to provide positional information to tokens.


