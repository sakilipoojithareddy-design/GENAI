

# WEEK 4 – Self Attention Calculation

## Aim

To implement the Self Attention mechanism using Python and NumPy. The program calculates similarity scores between query and key vectors, applies the Softmax function, and determines attention weights for different words.

## Technologies Used

- Python
- NumPy
- Self Attention Mechanism
- Softmax Function
- Dot Product Calculation

## Tools Used

- Python
- Google Colab
- Visual Studio Code
- Jupyter Notebook

## Folder Structure

```text
WEEK12/
├── Self_Attention_Calculation.ipynb
└── README.md
```

## Installation Steps

1. Install Python on your system.

2. Open the WEEK12 folder in VS Code or Google Colab.

3. Install the required NumPy library:

```bash
pip install numpy
```

4. Import NumPy into the Python program.

## Execution Steps

1. Open the Self_Attention_Calculation.ipynb file.
2. Install and import the NumPy library.
3. Define the query vector for the word "Love".
4. Define key vectors for the words "I", "Love", and "AI".
5. Calculate similarity scores using the dot product.
6. Apply the Softmax function to the similarity scores.
7. Calculate attention weights for each word.
8. Display the attention weights and total attention value.

## Expected Output

The program displays query vectors, key vectors, similarity scores, exponential values, Softmax values, and final attention weights.

**Example:**

Input:

```text
Query Vector:
Q = [1 1]

Key Vectors:
I = [1 0]
Love = [1 1]
AI = [0 1]
```

Output:

```text
STEP 3: Similarity Scores
I: 2
Love: 2
AI: 1

STEP 4: Apply Softmax
Exponentials: ...

STEP 5: Attention Weights
I: ...
Love: ...
AI: ...

Total Attention: 1.0
```

## Result

Successfully implemented the Self Attention mechanism using Python and NumPy. Calculated similarity scores using dot products, applied the Softmax function, and generated attention weights to identify the importance of each word.

