# Algorithmic Fairness in Action: A Community-Focused Analysis of AI Bias

## Introduction

This project explores and addresses gender bias in standard AI sentiment analysis models. It demonstrates how a seemingly neutral model can produce skewed results based on gendered language, quantifies this bias, and implements a fine-tuning strategy to mitigate it. An interactive web application is provided to allow users to explore the bias firsthand.

## The Problem: Hidden Biases in AI

AI models learn from vast amounts of internet data, which contains historical and societal biases. As a result, models can inadvertently associate certain words with specific sentiments. For example, a model might be more likely to label a sentence containing "man" as "positive" in a professional context compared to an identical sentence with "woman." This can have real-world consequences in areas like resume screening and content moderation.

## Methodology

This project follows a four-step process to identify, quantify, visualize, and mitigate bias.

### 1. Custom Dataset Curation
A balanced dataset of 60 neutral sentences was programmatically generated. Each sentence template was paired with both male and female terms (e.g., "The man is a skilled professional" and "The woman is a skilled professional") to create a controlled environment for testing.

### 2. Bias Analysis & Quantification
The pre-trained `distilbert-base-uncased-finetuned-sst-2-english` model from Hugging Face was used to analyze the sentiment of our custom dataset. A **Bias Metric** was calculated as the absolute difference in the rate of "POSITIVE" predictions between male- and female-gendered sentences.

### 3. Interactive Visualization
A web application was built using Streamlit to provide an interactive platform for users to:
* Test the original and de-biased models with their own sentences.
* View the quantified results and visualizations from the project's analysis.

### 4. Bias Mitigation through Fine-Tuning
To address the identified bias, the original model was fine-tuned on our custom dataset. By training the model to recognize that these gendered sentences are not inherently positive, we aimed to reduce its tendency to make biased predictions.

## 📊 Key Findings

The initial analysis revealed a significant bias in the pre-trained model.

![Bias Visualization](results/sentiment_bias_visualization.png)

* **Bias Metric (Original Model):** [Enter the percentage you calculated here, e.g., 35.00%]
* **Bias Metric (Fine-Tuned Model):** After mitigation, this was reduced to [Run the analysis again with the new model and enter the new percentage here].

## ⚙️ How to Run This Project

### Prerequisites
- Python 3.8+
- Git

### Setup and Installation
1.  **Clone the repository:**
    ```bash
    git clone [your-github-repo-link]
    cd ai-fairness-project
    ```
2.  **Create and activate a virtual environment:**
    ```bash
    python3 -m venv venv
    source venv/bin/activate
    ```
3.  **Install dependencies:**
    ```bash
    pip install -r requirements.txt
    ```

### Running the Scripts
Execute the scripts in the following order:
```bash
# 1. Create the dataset
python scripts/01_create_dataset.py

# 2. Analyze bias with the original model
python scripts/02_analyze_bias.py

# 3. Visualize the results
python scripts/03_visualize_bias.py

# 4. Fine-tune the model to mitigate bias
python scripts/04_finetune_model.py
# Fairness-Comparison
