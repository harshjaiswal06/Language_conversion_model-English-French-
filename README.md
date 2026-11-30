# Pretrained Transformer Model – English to French Translation

## Overview
This project demonstrates how to use a pretrained Transformer model for English-to-French translation using the Hugging Face Transformers library.

I used the **T5-small** pretrained model to understand how encoder-decoder Transformer architectures perform sequence-to-sequence tasks.

## Technologies Used
- Python
- Hugging Face Transformers
- PyTorch
- SentencePiece
- Google T5-small

## Concepts Learned
- Introduction to Transformer architecture
- Encoder-decoder architecture
- Self-attention mechanism
- Tokenization
- Contextual embeddings
- Loading pretrained models and their parameters
- Sequence-to-sequence text generation
- Beam search decoding

## Implementation

1. Installed the required libraries.
2. Imported the tokenizer and pretrained model.
3. Loaded the `google-t5/t5-small` model.
4. Prepared English input sentences.
5. Tokenized the input using the T5 tokenizer.
6. Generated French translations using `model.generate()`.
7. Decoded the generated tokens into readable text.
8. Created a reusable `translate()` function for multiple sentences.

## Model Used
**Model:** `google-t5/t5-small`

The T5 model follows an encoder-decoder Transformer architecture and supports text-to-text tasks.

## Example

**Input:**
```text
translate English to French: Hello my name is Harsh Jaiswal
```

**Output:**

The model generates a French translation.

## How to Run

1. Clone this repository.
2. Install the dependencies:

```bash
pip install transformers torch sentencepiece
```

3. Open the notebook:

```bash
jupyter notebook transformers_pretrained_model.ipynb
```

4. Run the notebook cells sequentially.

Note: The pretrained model is downloaded from Hugging Face when first loaded.

## Learning Objective

The objective of this project is to understand how pretrained Transformer models can be loaded, tokenized, and used for real-world NLP tasks without training a model from scratch.

## Future Improvements
- Experiment with other pretrained Transformer models.
- Explore different translation examples.
- Understand encoder and decoder internals.
- Fine-tune a pretrained model on a custom dataset.
