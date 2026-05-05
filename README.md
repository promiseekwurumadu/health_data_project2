readme_content = """# 🔬 Diabetes Risk Prediction Model
### Project 2 of 3 | Role: Data Scientist | Domain: Healthcare

---

## 📌 What This Project Is About

Every year the CDC surveys hundreds of thousands of Americans about 
their lifestyle and health. This project uses that data to build a 
machine learning model that can predict whether someone is at risk 
of diabetes — based purely on lifestyle factors like BMI, age, 
blood pressure, and physical activity.

This is the kind of model used in real healthcare screening tools 
to identify high-risk patients before they are formally diagnosed.

---

## 📂 Dataset

- **Source:** CDC Behavioral Risk Factor Surveillance System (BRFSS) 2015
- **Size:** 253,680 survey responses × 22 columns
- **Target:** Diabetes status (0 = healthy, 1 = prediabetic, 2 = diabetic)
- **Missing values:** None

---

## 🧹 Data Preparation

| Problem | Solution |
|---|---|
| 3 classes (0, 1, 2) with severe imbalance | Combined classes 1 and 2 into single At Risk group |
| 84% healthy vs 16% at risk (imbalanced) | Applied SMOTE to balance training data |
| Features on different scales (BMI vs Age) | Applied StandardScaler to normalise all features |
| Ugly column names | Renamed all 22 columns to plain English |

---

## 🤖 Models Built

### Model 1 — Logistic Regression
Think of this as drawing a straight line to separate healthy 
from at-risk patients. Fast, explainable, and highly interpretable.

### Model 2 — Random Forest  
Builds 100 decision trees and takes a majority vote. More powerful 
but harder to explain to a doctor.

---

## 📊 Results

| Model | Accuracy | At Risk Recall | AUC Score |
|---|---|---|---|
| Logistic Regression (original) | 73% | 75% | 0.815 |
| Logistic Regression (tuned threshold) | 70% | 84% | 0.815 |
| Random Forest | 84% | 24% | 0.790 |

### Why Logistic Regression wins despite lower accuracy:
In healthcare, missing a sick patient is far more dangerous than 
a false alarm. The tuned Logistic Regression catches 84% of at-risk 
patients — Random Forest only catches 24%. Recall matters more than 
accuracy in medical screening.

---

## 🔍 Key Findings

### Top risk factors identified by the model:
1. **BMI** — strongest predictor of diabetes risk
2. **Age Group** — risk increases significantly with age
3. **High Blood Pressure** — closely correlated with diabetes

### Protective factors:
1. **Higher Income Level** — better access to healthy food and healthcare
2. **Physical Activity** — even moderate exercise reduces risk significantly

### Sample prediction:
A 60-64 year old with BMI 32, high blood pressure, and low 
physical activity was predicted AT RISK with 73.6% confidence.

---

## 📈 Visualisations Created

1. **Class distribution chart** — showing the imbalance problem
2. **Feature comparison table** — diabetic vs non-diabetic averages
3. **Top risk factors bar chart** — what drives diabetes risk
4. **Confusion matrix** — where each model gets it right and wrong
5. **ROC curve** — comparing both models visually
6. **Feature importance chart** — what the model actually learned
7. **Model comparison chart** — accuracy vs recall vs precision vs F1

---

## 💡 Key Concepts Learned

| Concept | Plain English Meaning |
|---|---|
| Train/Test Split | Study from textbook, sit a different exam |
| SMOTE | Create realistic copies of minority group examples |
| StandardScaler | Put all features on the same measurement scale |
| Recall | Of all sick people, how many did we catch? |
| AUC Score | How well can the model separate two groups? |
| Threshold Tuning | Lower the bar for flagging risk to catch more cases |

---

## 🛠️ Tools Used

| Tool | Purpose |
|---|---|
| Python 3 | Main programming language |
| Pandas | Data manipulation |
| Scikit-learn | Machine learning models and evaluation |
| Imbalanced-learn | SMOTE for handling class imbalance |
| Matplotlib & Seaborn | Visualisations |
| Joblib | Saving trained model to disk |

---

## 🚀 How To Run This Project

1. Clone this repository
2. Install requirements:
   pip install pandas scikit-learn imbalanced-learn matplotlib seaborn joblib
3. Download dataset from CDC BRFSS link above
4. Open project2_diabetes_prediction.ipynb in Jupyter
5. Run all cells from top to bottom

---

## 🩺 Disclaimer

This model is for educational purposes only.
It is not a medical device and should never replace professional 
medical advice, diagnosis, or treatment.

---

*Part of a 3-project Health Data portfolio built over 8 weeks*
*Projects cover: Data Analysis → Data Science → Data Engineering*
"""

