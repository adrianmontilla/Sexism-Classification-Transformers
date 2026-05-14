Bilingual Sexism Detection with Transformers
This project focuses on the detection and classification of sexist content in both Spanish and English using state-of-the-art Natural Language Processing (NLP) techniques.

## Overview
The notebook implements a complete pipeline to address two main challenges in hate speech analysis:

- Task 1 (Binary): Identifying whether a given text is sexist or not.

- Task 2 (Multi-class): Categorizing the specific type of sexism present in the text.

## Technical Stack
Language: Python

Environment: Google Colab / Jupyter Notebook

Main Libraries: transformers, datasets, pysentimiento, evaluate, accelerate.

Models: Primarily utilizes Robertuituo (pysentimiento/robertuito-base-uncased) for Spanish and compatible Transformer architectures for English.

## Key Components
sexism_classification_pipeline_task: A core function that encapsulates the entire workflow: data loading, tokenization, model fine-tuning (using the Hugging Face Trainer API), and evaluation.

Custom Metrics: Implementation of accuracy and F1-score specifically configured for classification tasks.

Bilingual Support: The code is structured to handle datasets and models in both Spanish and English seamlessly.

## How to Run

1. Install the required dependencies:

pip install transformers datasets evaluate accelerate pysentimiento

2. Load your training and testing datasets (CSV/Pandas DataFrames).

3. Set the model name and training parameters (e.g., num_train_epochs).

Execute the pipeline cells to train the model and see the performance results.

Performance
The notebook includes automated time tracking and evaluation logging to compare different models (like RoBERTa or BERT variants) and hyperparameter settings.