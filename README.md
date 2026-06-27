# Transformer Encoder for Emotion Classification (NLP)

An academic Natural Language Processing (NLP) project implementing a Transformer Encoder architecture from scratch for multi-class emotion classification. This project focuses on understanding the internal mechanisms of Transformers rather than relying on pre-built encoder models.

---

## Overview

This project demonstrates the implementation, training, and evaluation of a Transformer-based text classification model using PyTorch. The objective is to classify textual inputs into emotion categories while exploring the impact of different multi-head attention configurations.

The implementation emphasizes the core architectural components of the Transformer encoder, providing a practical understanding of modern attention-based deep learning models.

---

## Objectives

- Implement the Transformer Encoder architecture from scratch.
- Understand the mechanics of self-attention and multi-head attention.
- Train a deep learning model for emotion classification.
- Evaluate model performance using Macro F1-score.
- Conduct an ablation study by comparing different attention head configurations.

---

## Features

- Custom implementation of Scaled Dot-Product Attention
- Multi-Head Self-Attention module
- Positional Encoding
- Transformer Encoder Block
- Feed-Forward Network (FFN)
- Residual Connections
- Layer Normalization
- Dropout Regularization
- Emotion Classification Pipeline
- Performance Visualization
- Error Analysis
- Ablation Study (4 Heads vs. 2 Heads)

---

## Model Architecture

The implemented encoder consists of:

- Token Embedding
- Positional Encoding
- Multi-Head Self-Attention
- Add & Layer Normalization
- Position-wise Feed-Forward Network
- Residual Connections
- Classification Head

---

## Dataset

The project uses a text-based emotion classification dataset containing predefined emotion labels.

Dataset splits include:

- Training Set
- Validation Set
- Test Set

Each sample consists of:

- Input sentence
- Emotion label

---

## Technologies

- Python
- PyTorch
- Hugging Face Transformers (Tokenizer)
- NumPy
- Pandas
- Matplotlib
- Scikit-learn

---

## Evaluation Metrics

The model is evaluated using:

- Macro F1-score
- Training Loss
- Validation Performance
- Test Performance

Performance curves are generated to visualize the training process and compare model configurations.

---

## Ablation Study

An experimental comparison was conducted between two Transformer configurations:

| Configuration | Attention Heads |
|---------------|----------------|
| Baseline | 4 Heads |
| Variant | 2 Heads |

The results demonstrate the effect of the number of attention heads on overall classification performance.

---
## Learning Outcomes

Through this project, the following concepts were explored:

- Transformer Architecture
- Self-Attention Mechanism
- Multi-Head Attention
- Text Representation
- Sequence Modeling
- Deep Learning for NLP
- Model Evaluation
- Experimental Analysis

---

## Future Improvements

- Stack multiple Transformer encoder layers.
- Replace learned embeddings with pretrained contextual embeddings.
- Introduce learning rate scheduling.
- Experiment with larger Transformer architectures.
- Evaluate on additional NLP benchmark datasets.

---

## License

This repository was developed for educational and academic purposes.
