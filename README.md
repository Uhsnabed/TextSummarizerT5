# Text Summarization using T5 Transformer

A deep learning-based text summarization project that uses a fine-tuned **T5 (Text-to-Text Transfer Transformer)** model to generate concise summaries from longer text passages.

## Project Overview

This project explores abstractive text summarization using the T5-small pretrained transformer model. The model is fine-tuned to understand input text and generate shorter, meaningful summaries while preserving the key information.

## Tech Stack

- **Language:** Python
- **Deep Learning:** PyTorch
- **Model:** T5-small
- **Library:** Hugging Face Transformers
- **Data Processing:** Pandas, NumPy
- **Environment:** Google Colab, Jupyter Notebook

## Key Features

- Utilizes a pretrained T5-small transformer architecture.
- Fine-tunes the model for text summarization.
- Implements text preprocessing and tokenization using `T5Tokenizer`.
- Generates abstractive summaries from input text.
- Uses Hugging Face's `T5ForConditionalGeneration` for sequence generation.

## Model Training

The pretrained T5-small model is fine-tuned using a summarization dataset.

Training configuration includes:
- Model: T5-small
- Training epochs: 6
- Tokenization: T5Tokenizer
- Framework: PyTorch and Hugging Face Transformers

## Project Structure

```text
Text-Summarization-T5/
├── notebook/
│   └── text_summarization.ipynb
├── saved_model/
├── README.md
└── requirements.txt
```

## Getting Started

1. Clone the repository:

   ```bash
   git clone <repository-url>
   cd Text-Summarization-T5
   ```

2. Install dependencies:

   ```bash
   pip install torch transformers sentencepiece pandas numpy
   ```

3. Load the fine-tuned model and tokenizer:

   ```python
   from transformers import T5Tokenizer, T5ForConditionalGeneration

   tokenizer = T5Tokenizer.from_pretrained("t5-small")
   model = T5ForConditionalGeneration.from_pretrained("./saved_model")
   ```

4. Provide input text and generate a summary using the model.

## Applications

- News article summarization
- Document summarization
- Information extraction and text compression
- NLP-based content processing

## Note

This project was developed to explore transformer architectures, transfer learning, and abstractive text summarization using the Hugging Face ecosystem.
