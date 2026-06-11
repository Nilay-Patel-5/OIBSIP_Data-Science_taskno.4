# OIBSIP_Data-Science_taskno.4
# Email Spam Detection Using Machine Learning

## 📧 Project Overview

This project was completed as part of the **Oasis Infobyte Data Science Internship (Task 4)**.

The objective of this project is to build a Machine Learning model capable of detecting whether an email/SMS message is Spam or Not Spam (Ham).

The project uses Natural Language Processing (NLP) techniques along with Machine Learning algorithms to classify messages based on their content.

This project demonstrates the complete workflow of text classification including data preprocessing, text vectorization, model training, evaluation, and prediction.

---

## 📊 Dataset Information

Dataset: **SMS Spam Collection Dataset**

### Dataset Source

https://www.kaggle.com/datasets/uciml/sms-spam-collection-dataset

The dataset contains thousands of SMS messages labeled as either:

* Ham (Legitimate Message)
* Spam (Unwanted/Promotional Message)

---

## 📋 Dataset Features

| Feature | Description                 |
| ------- | --------------------------- |
| v1      | Message Category (Ham/Spam) |
| v2      | Message Content             |

### Example

| Category | Message                                |
| -------- | -------------------------------------- |
| ham      | Hi, how are you?                       |
| spam     | Congratulations! You won a free prize. |

---

## 🎯 Project Objectives

* Analyze SMS message data.
* Clean and preprocess text data.
* Convert text into numerical format.
* Train a Machine Learning classification model.
* Detect spam messages automatically.
* Evaluate model performance.

---

## 🛠 Technologies Used

* Python
* Pandas
* Scikit-Learn
* Jupyter Notebook
* Natural Language Processing (NLP)

---

## 🤖 Machine Learning Algorithm

### Multinomial Naive Bayes

Multinomial Naive Bayes is a supervised machine learning classification algorithm widely used for text classification tasks.

It predicts the probability that a message belongs to a specific category.

### Why Multinomial Naive Bayes?

✅ Fast and Efficient

✅ Excellent for Text Classification

✅ Works Well on Large Text Datasets

✅ High Accuracy for Spam Detection

---

## 📂 Project Workflow

### Step 1: Import Required Libraries

Libraries Used:

* Pandas
* train_test_split
* TfidfVectorizer
* MultinomialNB
* accuracy_score

---

### Step 2: Load Dataset

The spam dataset is loaded into a Pandas DataFrame.

---

### Step 3: Data Cleaning

Performed operations:

* Selected required columns
* Renamed columns
* Checked missing values

---

### Step 4: Label Encoding

Converted text labels into numerical format:

| Original Label | Converted Value |
| -------------- | --------------- |
| Ham            | 0               |
| Spam           | 1               |

---

### Step 5: Feature and Target Selection

#### Features (X)

Message Text

#### Target (y)

Message Category

* 0 → Ham
* 1 → Spam

---

### Step 6: Text Vectorization

### TF-IDF (Term Frequency - Inverse Document Frequency)

Text messages are converted into numerical vectors using TF-IDF Vectorization.

Example:

Before:

```text
Win a free iPhone now
```

After:

```text
[0.25, 0.51, 0.82, ...]
```

This allows the Machine Learning model to process textual data.

---

### Step 7: Train-Test Split

Dataset is divided into:

* Training Data: 80%
* Testing Data: 20%

Random State:

42

---

### Step 8: Train Machine Learning Model

The Multinomial Naive Bayes classifier is trained using:

```python
model.fit(X_train, y_train)
```

---

### Step 9: Make Predictions

The trained model predicts whether messages are spam or not.

```python
y_pred = model.predict(X_test)
```

---

### Step 10: Evaluate Model Performance

### Accuracy Score

Measures how many predictions were correct.

Formula:

Accuracy = Correct Predictions / Total Predictions

---

## 📈 Model Performance

Typical Results:

```text
Accuracy: 97% - 99%
```

This indicates excellent spam detection capability.

---

## 📧 Sample Prediction

Input Message:

```text
Congratulations! You have won a free iPhone. Click now.
```

Output:

```text
Spam Message
```

---

## 📚 Learning Outcomes

Through this project, I gained practical experience in:

✅ Data Cleaning

✅ Text Preprocessing

✅ Natural Language Processing (NLP)

✅ TF-IDF Vectorization

✅ Naive Bayes Classification

✅ Model Training

✅ Model Evaluation

✅ Spam Detection Systems

---

## 🚀 How to Run the Project

### Install Required Libraries

```bash
pip install pandas scikit-learn
```

### Run the Script

```bash
python spam_detection.py
```

or open the notebook in Jupyter Notebook and execute all cells.

---

## 📩 Internship Details

Internship Provider: Oasis Infobyte

Domain: Data Science

Task: Task 4 – Email Spam Detection Using Machine Learning

---

## 👨‍💻 Author

Nilay Patel

Data Science Intern – Oasis Infobyte

GitHub:
https://github.com/Nilay-Patel-5

---

## 🔗 Dataset Link

https://www.kaggle.com/datasets/uciml/sms-spam-collection-dataset

---

## ✅ Conclusion

This project successfully classifies SMS messages as Spam or Ham using Natural Language Processing and Machine Learning techniques. By applying TF-IDF Vectorization and the Multinomial Naive Bayes algorithm, the model achieves high accuracy and demonstrates a practical real-world application of text classification and spam filtering systems.
