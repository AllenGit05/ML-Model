# 📧 Task 4: Spam Email Detection - Machine Learning Model Implementation

**COMPANY**: CODTECH IT SOLUTION

**NAME**: ALLEN SAM AJI

**INTERN ID**: CT08DL1122

**DURATION**: 8 WEEKS

**MENTOR**: NEELA SANTOSH

---
# DESCRIPTION OF TASK LIKE HOW YOU PERFORMED AND WHAT YOU HAVE DONE AND PASTE PICTURES OF OUTPUT

## Overview
This project demonstrates how to implement a **Machine Learning classification model** using Python and Scikit-learn to **detect spam emails**. The objective was to preprocess a labeled dataset of SMS messages and train a predictive model capable of classifying messages as either **spam** or **ham (not spam)**. The final model was evaluated for accuracy, precision, recall, and F1-score using standard performance metrics. This task highlights core ML concepts including data cleaning, vectorization, model training, and evaluation.

---

## Features
- 📂 Loads and processes a CSV dataset of SMS messages
- 🧹 Cleans and encodes text labels using `LabelEncoder`
- 🔢 Transforms text to numerical data using `TfidfVectorizer`
- 📊 Splits data into training and testing sets
- 🤖 Trains a Multinomial Naive Bayes model for classification
- 📈 Evaluates accuracy, precision, recall, and F1-score
- 📋 Displays confusion matrix and detailed classification report

---

## Technologies Used
- **Python 3**
- **Jupyter Notebook**
- **scikit-learn** (for machine learning and evaluation)
- **Pandas** (data handling)
- **TfidfVectorizer** (feature extraction)
- **Matplotlib / Seaborn** (for visualizing performance)

---

## How to Run

1. Download the dataset from [Kaggle - SMS Spam Collection Dataset](https://www.kaggle.com/datasets/uciml/sms-spam-collection-dataset) or use the provided `spam.csv`.
2. Open the `.ipynb` file using Jupyter Notebook or Google Colab.
3. Run each cell step by step to load the data, preprocess, train the model, and evaluate it.
4. Install required libraries:
   ```bash
   pip install pandas scikit-learn matplotlib seaborn

---

## Objective
The goal of this task was to demonstrate the process of building a machine learning model for text classification using real-world data. Specifically, we aimed to create a spam detection system that could accurately distinguish between spam and non-spam SMS messages.

---

## Implementation Process
We began by loading the dataset using Pandas and inspecting the structure. The dataset contained two columns: label (which indicated whether a message was "ham" or "spam") and message (the text content of the message).

### ✅ Missing Value Check

    label      0
    message    0
    dtype: int64
    
Next, we encoded the text labels into binary values using LabelEncoder:

Ham = 0

Spam = 1

To transform the text messages into a format that a machine learning model could understand, we used TfidfVectorizer. This converts the text into numerical feature vectors based on term frequency and inverse document frequency, which is effective for text classification tasks.

Once the data was vectorized, we split it into training and test sets (80-20 split). We chose Multinomial Naive Bayes as the classifier, as it performs well on text-based problems.

The model was then trained and used to make predictions on the test set.

---

## Results
### ✅ Accuracy Score
    Accuracy: 0.9856502242152466
### ✅ Classification Report
                   precision    recall  f1-score   support

               0       0.99      0.99      0.99       966
               1       0.94      0.95      0.95       149

        accuracy                           0.99      1115
       macro avg       0.97      0.97      0.97      1115
    weighted avg       0.99      0.99      0.99      1115

These metrics show that the model performs exceptionally well, especially for real-world spam detection tasks. The confusion matrix and classification report highlight the precision and robustness of the model.

---

## Conclusion
This task demonstrated a complete machine learning pipeline: from loading and preprocessing real-world data, to building a predictive model, to evaluating it using standard performance metrics. The model achieved a very high accuracy of ~98.56%, showing it is highly effective in predicting spam messages.

The exercise provided hands-on experience in working with text classification using Scikit-learn and showcased practical steps used in real-world Natural Language Processing projects.

---

## 📊 Output

![Image](https://github.com/user-attachments/assets/0079f53d-93bc-4c2b-8c74-763f7b11d4bd)

![Image](https://github.com/user-attachments/assets/36e77669-df26-4737-96f2-fa1ce344bd5b)

### ✅ Accuracy Output

![Image](https://github.com/user-attachments/assets/5cab2f88-2b0d-4fd4-a73b-154fdde2641d)

### ✅ Classification Report

![Image](https://github.com/user-attachments/assets/935445b4-498b-47e8-b771-379f4353ffac)

### ✅ Confusion Matrix

![Image](https://github.com/user-attachments/assets/b259f61f-efa5-4d75-b9f9-4ca65233b69b)

---

## License
This project is open-source and free to use for educational and learning purposes.
