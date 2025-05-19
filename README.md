# Context-gate Fine-tuning for MobileBERT

This repository contains code for fine-tuning the MobileBERT model for context memory management in conversational AI systems.

## Project Overview

The goal of this project is to train a model that can identify whether a given piece of text is worthy of being added to context memory for future reference. This is crucial for efficient context management in conversational AI systems, allowing them to selectively store only valuable information while discarding transient or non-informative text. By optimizing context memory usage, the model helps maintain relevant conversation history without wasting computational resources on storing unnecessary content.

## Dataset

The dataset (`contextable_data.csv`) contains text samples labeled with:
- `1`: Text that is self-contained and worth storing in context memory
- `0`: Text that is not worth storing in context memory (e.g., transient, ambiguous, or context-dependent queries)

## Repository Structure

- `Context_gate_MobileBERT.ipynb`: Main notebook for fine-tuning the MobileBERT model
- `data_processing.ipynb`: Notebook for processing and preparing the dataset
- `contextable_data.csv`: The processed dataset with labeled text samples
- `data/`: Directory containing raw text data files

## Model

This project uses Google's MobileBERT, a lightweight version of BERT optimized for mobile devices. The model is fine-tuned for a binary classification task to determine if a text should be added to context memory for future reference.

## Results

The fine-tuned model achieves excellent performance:
- Accuracy: 99.7%
- F1 Score: 99.7% 
- Precision: 99.4%
- Recall: 100%

## Usage

1. The `data_processing.ipynb` notebook demonstrates how to process the raw data files into the format needed for training.
2. The `Context_gate_MobileBERT.ipynb` notebook contains the complete workflow:
   - Loading the dataset
   - Tokenizing the text
   - Initializing the MobileBERT model
   - Setting up training arguments
   - Training the model with the Hugging Face Trainer API
   - Evaluating model performance
   - Saving the fine-tuned model

## Requirements

- Python 3.6+
- PyTorch
- Transformers (Hugging Face)
- Pandas
- Scikit-learn
- Datasets (Hugging Face)
