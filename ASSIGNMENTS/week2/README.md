
# WEEK 2 – Token Economy: Token Counting and Optimization

## Aim

To develop a Token Economy application using Python that calculates the number of tokens in original and optimized prompts using the Tiktoken library and measures token savings and percentage reduction.

## Technologies Used

- Python
- Tiktoken
- Tokenization
- Prompt Optimization

## Tools Used

- Python
- Google Colab
- Visual Studio Code
- Jupyter Notebook

## Folder Structure

```text
WEEK10/
├── Token_Economy.ipynb
└── README.md
```

## Installation Steps

1. Install Python on your system.

2. Open the WEEK10 folder in VS Code or Google Colab.

3. Install the required package:

```bash
pip install tiktoken
```

4. Import the Tiktoken library into the Python program.

## Execution Steps

1. Open the Token_Economy.ipynb file.
2. Install and import the Tiktoken library.
3. Select the cl100k_base tokenizer.
4. Define the original prompt with detailed instructions.
5. Define an optimized prompt with fewer words.
6. Calculate the token count of the original prompt.
7. Calculate the token count of the optimized prompt.
8. Calculate the number of tokens saved.
9. Calculate the percentage of token reduction.
10. Display the results.

## Expected Output

The program displays the original prompt, optimized prompt, token counts, tokens saved, and token reduction percentage.

**Example:**

Input:

```text
Original Prompt:
Can you please explain the concept of machine learning
in a very simple and easy-to-understand way?

Optimized Prompt:
Explain machine learning simply for a beginner
with one real-world example.
```

Output:

```text
Original Tokens: (calculated value)
Optimized Tokens: (calculated value)
Tokens Saved: (calculated value)
Token Reduction: (calculated percentage) %
```

## Result

Successfully implemented token counting and prompt optimization using the Tiktoken library. The program calculates token usage, identifies the number of tokens saved, and measures the percentage of token reduction.


