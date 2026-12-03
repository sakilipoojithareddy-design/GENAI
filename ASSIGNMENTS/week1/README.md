
# WEEK 1 – Tokenization: BPE and WordPiece

## Aim

To implement Byte Pair Encoding (BPE) tokenization using Python. The program calculates adjacent character pair frequencies, identifies the most frequent pair, and merges the selected pairs iteratively to generate final tokens.

## Technologies Used

- Python
- Byte Pair Encoding (BPE)
- Tokenization

## Tools Used

- Python
- Google Colab
- Visual Studio Code
- Jupyter Notebook

## Folder Structure

```text
WEEK9/
├── Tokenization_BPE_and_WordPiece.ipynb
└── README.md
```

## Installation Steps

1. Install Python on your system.

2. Open the WEEK9 folder in VS Code or Google Colab.

3. Install Jupyter Notebook if required:

```bash
pip install notebook
```

4. No additional external libraries are required for this program.

## Execution Steps

1. Open the Tokenization_BPE_and_WordPiece.ipynb file.
2. Define input words with their frequencies.
3. Convert each word into character-level tokens.
4. Calculate the frequencies of adjacent character pairs.
5. Identify the most frequently occurring pair.
6. Merge the selected pair into a single token.
7. Repeat the merging process for the specified iterations.
8. Display the updated tokens and final tokenization.

## Expected Output

The program displays pair frequencies, selected pairs, merging iterations, updated tokens, and final tokenization.

**Example:**

Input:

```text
Low: 5
Lower: 2
Newest: 3
Wildest: 4
```

Output:

```text
Iteration 1
Pair Frequencies: ...
Selected Pair: ...
Frequency: ...

Updated Tokens:
Low : ...
Lower : ...
Newest : ...
Wildest : ...

Final Tokenization:
Low : ...
Lower : ...
Newest : ...
Wildest : ...
```

## Result

Successfully implemented Byte Pair Encoding (BPE) tokenization using Python by calculating character pair frequencies and merging the most frequent pairs iteratively to generate final tokens.


