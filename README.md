# Lab Activity 12 – Customer Churn Prediction with an Artificial Neural Network (ANN)

**Program:** Diploma in Business Intelligence Analyst (BIA) – Willis College
**Course:** Introduction to AI – Lesson 12: Neural Networks and Deep Learning Basics
**Author:** Meryulis Zambrano

---

## Project Overview

This project builds an **Artificial Neural Network (ANN)** that predicts **customer churn**, meaning whether a bank customer is likely to leave the bank.

Predicting churn helps a bank:
- **Retain customers** by contacting at-risk customers early with personalized offers.
- **Optimize resources** by focusing retention campaigns on the customers most likely to leave.
- **Protect revenue**, because losing customers directly reduces income.
- **Improve customer experience** by understanding what drives customers to leave.

---

## Dataset

**File:** `Churn_Modelling.csv` (10,000 customers, 14 columns, no missing values)

| Column | Description |
|---|---|
| RowNumber, CustomerId, Surname | Identifiers (not used by the model) |
| CreditScore | Customer credit score |
| Geography | Country: France, Germany or Spain |
| Gender | Male / Female |
| Age | Customer age |
| Tenure | Years as a bank customer |
| Balance | Account balance |
| NumOfProducts | Number of bank products used |
| HasCrCard | Has a credit card (1 = Yes, 0 = No) |
| IsActiveMember | Active member (1 = Yes, 0 = No) |
| EstimatedSalary | Estimated annual salary |
| **Exited** | **Target: 1 = left the bank, 0 = stayed** |

About **20%** of customers left the bank and **80%** stayed.

---

## Steps

### 1. Data Preprocessing
- Imported the dataset with pandas and selected the features (`X`) and the target (`y`).
- **Label encoded** the `Gender` column (Female = 0, Male = 1).
- **One-hot encoded** the `Geography` column (France, Germany, Spain → 3 binary columns).
- Split the data into **80% training** and **20% testing** sets (`random_state = 0`).
- Scaled the features with **StandardScaler** (fitted on the training set only).

### 2. Building the ANN
- Initialized a **Sequential** model with TensorFlow / Keras.
- Added **two hidden layers** (10 neurons each) with **ReLU** activation.
- Added an **output layer** (1 neuron) with **sigmoid** activation for binary classification.

### 3. Training the ANN
- Compiled the model with the **Adam** optimizer, **binary cross-entropy** loss and the **accuracy** metric.
- Trained the model for **80 epochs** with a **batch size of 32**.

### 4. Evaluation and Prediction
- Predicted churn for a **single customer** (France, credit score 600, male, 40 years old, tenure 3, balance $60,000, 2 products, has a credit card, active member, salary $50,000).
- Predicted churn for the **whole test set** (2,000 customers).
- Evaluated the model with a **confusion matrix** and the **accuracy score**.

---

## Results

| Metric | Value |
|---|---|
| Test accuracy | ~85–86% |
| Single customer prediction | Stays with the bank (`False`) |

> Note: Results can change slightly every time the model is trained, because the neural network starts with random weights.

**Key insight:** A model that always predicts "the customer stays" would already be about 80% accurate, because most customers stay. The ANN improves on this baseline, but it still misses some of the customers who actually leave. In a real business case, **recall** (how many real churners the model finds) would be important to monitor as well as accuracy.

---

## Files in this Repository

| File | Description |
|---|---|
| `Lesson_12_lab_ann.ipynb` | Jupyter / Colab notebook with the full code and outputs |
| `Churn_Modelling.csv` | Dataset used in the lab |
| `Lesson_12_lab_ann.pdf` | Notebook exported as PDF with outputs |
| `README.md` | Project description |

---

## How to Run

1. Open `Lesson_12_lab_ann.ipynb` in **Google Colab** or **Jupyter Notebook**.
2. Upload `Churn_Modelling.csv` to the same folder as the notebook (in Colab, use the 📁 Files panel).
3. Run all cells from top to bottom (**Runtime → Run all** in Colab).

**Libraries used:** `numpy`, `pandas`, `tensorflow`, `scikit-learn`, `seaborn`

If needed, install them with:
```bash
pip install numpy pandas tensorflow scikit-learn seaborn
```

---

## Tools

Python · Google Colab · TensorFlow / Keras · scikit-learn · pandas · NumPy · seaborn · GitHub

---

## AI Use Disclosure

AI tools (Claude) were used to support code development, code review, visualizations and report writing.
