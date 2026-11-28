# Explainable Online Harassment Detection and Severity Classification System

An AI-powered web application designed to identify toxic, abusive, and potentially harmful text using Natural Language Processing (NLP) and Deep Learning. The project aims to promote safer digital communication through automated text analysis and explainable predictions.

## 📌 Project Overview

Online harassment, cyberbullying, hate speech, and abusive language have become significant challenges across digital platforms. Manually identifying harmful content at scale is difficult and time-consuming.

This project aims to develop an intelligent detection system that analyzes user-submitted text and identifies potentially harmful content. By leveraging transformer-based NLP models, the system aims to provide automated classification and support better understanding of online harassment.

## 🎯 Objectives

- Detect toxic and potentially harmful text using AI and NLP.
- Classify text into relevant categories of harmful content.
- Explore severity-based classification of detected harassment.
- Provide prediction confidence to help users interpret results.
- Explore explainable AI techniques to highlight influential words.
- Develop an accessible web-based interface for text analysis.

## 🛠️ Technology Stack

| Component | Technologies |
|---|---|
| Frontend | React.js, Vite |
| Backend | Python, FastAPI |
| Machine Learning | PyTorch |
| NLP Framework | Hugging Face Transformers |
| Model | DistilBERT |
| Dataset | Jigsaw Toxic Comment Classification |
| Development | VS Code, Google Colab, Git, GitHub |

## 🧠 Machine Learning Approach

The project explores transformer-based language models for understanding and classifying text.

**DistilBERT** is used as the primary model in the initial training workflow. It is a lightweight transformer model derived from BERT through knowledge distillation.

The model workflow includes:
1. Dataset collection and preparation.
2. Text cleaning and preprocessing.
3. Tokenization using the DistilBERT tokenizer.
4. Fine-tuning the pretrained DistilBERT model.
5. Model evaluation using classification metrics.
6. Saving the trained model for subsequent integration.

### Dataset

The initial model-training workflow uses the **Jigsaw Toxic Comment Classification Dataset**.

The dataset contains user comments labelled across six toxicity categories:

- Toxic
- Severe Toxic
- Obscene
- Threat
- Insult
- Identity Hate

For the initial binary classification workflow, these labels are combined into:
- `0` – Non-toxic
- `1` – Toxic

**Dataset source:** [Jigsaw Toxic Comment Classification – Hugging Face](https://huggingface.co/datasets/Heliosoph/Jigsaw-Toxic-Comments)

*Note: The Jigsaw dataset focuses on toxic comments and is not exclusively a cyberbullying or online harassment dataset. This distinction is considered when interpreting model performance and planning further evaluation.*

## ⚙️ System Workflow

1. **User Input:** The user submits text through the web interface.
2. **Text Processing:** The input is prepared for NLP analysis.
3. **Tokenization:** Text is converted into model-compatible tokens.
4. **AI Prediction:** The fine-tuned DistilBERT model analyzes the text.
5. **Classification:** The system predicts whether the text is toxic or non-toxic.
6. **Result Presentation:** The prediction is presented through the application interface.

## 📊 Model Evaluation

The model-training workflow uses the following
