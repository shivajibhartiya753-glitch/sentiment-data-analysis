# 📌 Sentiment Analysis Mini Project
**Machine Learning + Natural Language Processing (NLP)**  
**Dataset Size: 20,000 samples**

---

## 👨‍💻 Authors
- **Shivam Kumar Gautam**
- **Divyansh Tiwari**
- **Abhishek Thakur**
- **Md Kaif**

**Course:** B.Tech CSE (Data Science & Artificial Intelligence)

---

## 🎯 Project Objective
To develop a machine learning model capable of classifying textual reviews into **Positive** or **Negative** sentiment using text preprocessing, feature engineering, and predictive modeling.

---

## 📂 Project Structure

Sentiment_Data_Analysis/
│
├── plots/
│ ├── confusion_matrix_logistic_regression.png
│ ├── confusion_matrix_random_forest.png
│ ├── model_accuracy_comparison.png
│ ├── review_wordcount_distribution.png
│ └── sentiment_class_distribution.png
│
├── Sentiment_Analysis.ipynb
└── sentiment_dataset_20000.csv


---

## 📊 Dataset Information

- **Total Records:** 20,000  
- **Classes:** 10,000 Positive + 10,000 Negative  
- **Data Type:** Synthetic review dataset  

| Column Name | Description |
|-------------|-------------|
| `text`      | Raw review text |
| `sentiment` | Target label (positive / negative) |

**Dataset File:** `sentiment_dataset_20000.csv`

---

## 🧹 Text Preprocessing Applied
- Lowercasing
- Remove URLs
- Remove numeric characters
- Remove punctuation
- Trim extra spaces

---

## 🔧 Feature Engineering
Technique used: **TF-IDF Vectorization**

| Parameter | Setting |
|-----------|----------|
| `max_features` | 5000 |
| `ngram_range` | (1, 2) |

---

## 🤖 Machine Learning Models Used

| Model | Category | Purpose |
|--------|----------|----------|
| Logistic Regression | Linear baseline | Fast, interpretable |
| Random Forest | Ensemble model | Compare performance |

---

## 🖼️ Visual Results (Embedded Plots)

### 📌 Sentiment Class Distribution
![Sentiment Class Distribution](plots/sentiment_class_distribution.png)

---

### 📌 Review Word Count Distribution
![Review Wordcount Distribution](plots/review_wordcount_distribution.png)

---

### 📌 Confusion Matrix — Logistic Regression
![Confusion Matrix LR](plots/confusion_matrix_logistic_regression.png)

---

### 📌 Confusion Matrix — Random Forest
![Confusion Matrix RF](plots/confusion_matrix_random_forest.png)

---

### 📌 Model Accuracy Comparison
![Accuracy Comparison](plots/model_accuracy_comparison.png)


---

## 📈 Evaluation Metrics Considered
- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix

---

## 🧪 Results Summary

| Model | Performance Insight |
|--------|----------------------|
| Logistic Regression | Best performance due to sparse linear nature of TF-IDF text data |
| Random Forest | Slightly lower accuracy, not ideal for sparse vectors |

---

## 📌 Conclusion
- Logistic Regression outperformed Random Forest.
- TF-IDF features combined with linear modeling produced strong classification.
- The workflow successfully demonstrates an end-to-end **sentiment classification pipeline**.

---

## 🚀 Future Enhancements
- Replace synthetic data with real-world data (e.g., Amazon, Twitter, IMDb)
- Use Deep Learning models (LSTM, GRU)
- Implement Transformer-based models (BERT, RoBERTa)
- Perform hyperparameter tuning and cross-validation

---

## ▶️ How to Run

1. Install required libraries  

   ```
   pip install pandas numpy scikit-learn seaborn matplotlib wordcloud

   ```
2. Open Jupyter Notebook  
3. Run all cells in `Sentiment_Analysis.ipynb`

---

