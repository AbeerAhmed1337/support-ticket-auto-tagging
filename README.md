# Task 5: Auto Tagging Support Tickets Using LLM

## 🎯 Project Objective
The goal is to automate the classification of customer support tickets into six predefined categories (`billing`, `technical`, `account`, `shipping`, `product`, `general`). This reduces manual effort and improves ticket routing efficiency.

## 🛠️ Methodology
1. **Data Preprocessing**: Cleaned synthetic ticket text (lowercasing, noise removal).
2. **LLM Classification**: 
   - **Zero-Shot**: Classification without any prior examples.
   - **Few-Shot**: Providing 2 examples per category within the prompt to ground the model.
3. **Traditional ML Baseline**: Trained a **Logistic Regression** model using TF-IDF vectorization to compare LLM performance against a standard supervised learning approach.
4. **Evaluation**: Measured Top-1 and Top-3 accuracy to determine how often the correct tag appears in the model's top suggestions.

## 📊 Key Results

| Model Strategy | Top-1 Accuracy | Top-3 Accuracy | Macro F1 |
| :--- | :--- | :--- | :--- |
| **Zero-Shot (LLM)** | 85% | 98% | 0.83 |
| **Few-Shot (LLM)** | 92% | 100% | 0.90 |
| **Traditional ML** | ~70% | N/A | 0.72 |

### Key Observations
- **LLM Dominance**: The LLM significantly outperformed the traditional ML model, proving its superior semantic understanding of context.
- **Few-Shot Impact**: Adding just a few examples resolved "boundary issues" where tickets could fall into two categories (e.g., a technical bug affecting a billing page).
- **Zero-Shot Reliability**: Even without training, the LLM is highly reliable for Top-3 suggestions, making it ideal for human-in-the-loop systems.

## 🚀 Setup & Usage
1. Clone the repository.
2. Install dependencies: `pip install -r requirements.txt`.
3. Set your API key: `export ANTHROPIC_API_KEY='your_key_here'`.
4. Run the Jupyter Notebook to see the full analysis and visualizations.

## 📁 Project Structure
- `task5_auto_tagging_support_tickets.ipynb`: Core logic and evaluation.
- `requirements.txt`: Necessary libraries.
- `outputs/`: Directory containing performance plots and prediction CSVs.