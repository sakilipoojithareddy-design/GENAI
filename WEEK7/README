# WEEK 7 – Next Token Prediction and Probability Analysis

## 1. Aim

To develop a Next Token Prediction application using Python and a pre-trained language model. The application analyzes input text, predicts the most probable next tokens, calculates their probabilities, and displays the top-k token predictions.

## 2. Technologies Used

- Python
- PyTorch
- Hugging Face Transformers
- DistilGPT-2 Pre-trained Language Model
- AutoTokenizer
- AutoModelForCausalLM
- Softmax Function

## 3. Folder Structure

WEEK7/
├── week7_colab.ipynb
└── README.md

## 4. Installation

Open the WEEK7 notebook in Google Colab.

Install the required packages:

```python
!pip install -q transformers torch
```

## 5. Configuration

Load the pre-trained DistilGPT-2 model using Hugging Face Transformers.

```python
model_name = "distilgpt2"

tokenizer = AutoTokenizer.from_pretrained(model_name)

model = AutoModelForCausalLM.from_pretrained(model_name)

model.eval()
```

The model is set to evaluation mode to disable dropout layers during inference.

## 6. Implementation Steps

1. Install the required Python libraries.
2. Import PyTorch and Transformers libraries.
3. Load the DistilGPT-2 pre-trained language model.
4. Load the corresponding tokenizer.
5. Set the model to evaluation mode.
6. Create the `inspect_next_tokens()` function.
7. Convert the input prompt into token IDs.
8. Pass the tokenized input to the language model.
9. Extract the logits of the last token position.
10. Apply the Softmax function to calculate probabilities.
11. Use the Top-K function to select the highest probability tokens.
12. Display token rank, token text, token ID, raw logit, and probability.
13. Test the model using factual and creative prompts.

## 7. Execution

Open the notebook in Google Colab.

Run the installation cell first.

Execute all remaining cells in sequence.

The function can be tested using:

```python
inspect_next_tokens("The capital of France is", top_k=10)
```

Additional exercises:

```python
inspect_next_tokens("Water boils at 100 degrees", top_k=5)

inspect_next_tokens("Once upon a time, there was a", top_k=5)
```

## 8. Sample Input

Prompt 1:

The capital of France is

Prompt 2:

Water boils at 100 degrees

Prompt 3:

Once upon a time, there was a

Top-K value: 5 or 10

## 9. Output

The program displays a Next Token Prediction Report containing:

- Input prompt
- Token rank
- Predicted token
- Token ID
- Raw logit value
- Probability of each predicted token

The Top-K tokens are displayed in descending order of probability.

The application demonstrates how the model predicts the next token for factual and creative sentences.

## 10. Result

Successfully developed a Next Token Prediction application using the DistilGPT-2 pre-trained language model. The application converts input text into tokens, calculates next-token probabilities using the Softmax function, and displays the Top-K predicted tokens with their token IDs, logits, and probabilities.

