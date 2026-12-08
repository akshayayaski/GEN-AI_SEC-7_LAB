# BERT vs GPT-2: Real Attention Visualization

## 📌 Project Overview

This project demonstrates how attention mechanisms work in Transformer-based language models using **BERT and GPT-2**.

It extracts actual attention weights from both models and visualizes them using heatmaps. The visualization helps us understand how each model focuses on different words (tokens) while processing a sentence.

The project provides a simple comparison between BERT's bidirectional attention and GPT-2's causal (left-to-right) attention.

## 🎯 Objectives

- Understand the attention mechanism in Transformer models.
- Load pre-trained BERT and GPT-2 models.
- Extract real attention weights from both models.
- Visualize attention weights using heatmaps.
- Compare the attention patterns of BERT and GPT-2.
- Understand how different attention heads work.

## 🛠️ Technologies Used

- **Python** – Main programming language.
- **PyTorch** – For loading and running deep learning models.
- **Hugging Face Transformers** – For accessing pre-trained BERT and GPT-2 models.
- **Matplotlib** – For creating visualizations.
- **Seaborn** – For displaying attention heatmaps.

## 🤖 Models Used

### 1. BERT (bert-base-uncased)
- Uses bidirectional attention.
- Can attend to both previous and next tokens.
- Understands words based on their surrounding context.

### 2. GPT-2 (gpt2)
- Uses causal or masked self-attention.
- Can attend only to previous tokens and the current token.
- Predicts the next token based on the words that came before it.

## ⚙️ Project Workflow

1. Import the required Python libraries.
2. Load the pre-trained BERT and GPT-2 models.
3. Take a sentence as input from the user.
4. Convert the sentence into tokens.
5. Extract attention weights from the models.
6. Select the final transformer layer and attention head.
7. Generate heatmaps using Seaborn and Matplotlib.
8. Compare the attention patterns of both models.

## 📊 Attention Visualization

The project generates two heatmaps:

- **BERT Heatmap:** Shows how BERT attends to different tokens in both directions.
- **GPT-2 Heatmap:** Shows how GPT-2 attends only to previous tokens and itself.

### Understanding the Heatmap

- Rows represent query tokens (tokens doing the attending).
- Columns represent key tokens (tokens being attended to).
- Each cell represents an attention weight.
- Higher values indicate stronger attention.
- Each row contains attention weights that sum to approximately 1.

## 💻 Installation and Execution

### Step 1: Clone the Repository

```bash
git clone <your-github-repository-link>
```

### Step 2: Open the Project Folder

```bash
cd <project-folder>
```

### Step 3: Create a Virtual Environment (Optional)

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### Step 4: Install Required Libraries

```bash
pip install torch transformers matplotlib seaborn
```

### Step 5: Run the Python Program

```bash
python3 main.py
```

### Step 6: Enter a Sentence

Enter any sentence when prompted.

Example:

```text
Artificial Intelligence is changing the world.
```

The program loads both models and displays their attention heatmaps.

**Note:** The first execution downloads the pre-trained models from Hugging Face, so an internet connection is required.

## 🔍 Key Observations

1. BERT can attend to tokens on both the left and right sides.
2. GPT-2 can attend only to previous tokens and itself.
3. Attention weights in each row sum to 1.
4. Different attention heads learn different attention patterns.
5. Heatmaps make it easier to understand how Transformer models process text.

## 📚 Learning Outcomes

- Learned the basic concept of Transformer attention.
- Understood the difference between bidirectional and causal attention.
- Gained practical experience with PyTorch and Hugging Face.
- Learned how to extract and visualize attention weights.
- Understood the importance of attention heads in language models.

## 🚀 Conclusion

This project provides a practical demonstration of attention mechanisms in BERT and GPT-2. By visualizing actual attention weights through heatmaps, we can easily understand how these models focus on different tokens.

It helps beginners understand the working differences between encoder-based and decoder-based Transformer models.

---

**Project Topic:** BERT vs GPT-2 – Real Attention Visualization  
**Programming Language:** Python  
**Domain:** Generative AI / Natural Language Processing (NLP)
