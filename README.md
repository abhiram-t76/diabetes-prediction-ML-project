

---

# **Diabetes Prediction using Machine Learning**

*A beginner-friendly ML project built as part of the YBI Foundation Internship Program.*

---

## 📌 **Project Overview**

This project aims to predict whether a person is likely to have diabetes based on various medical attributes.
The prediction is made using a Machine Learning model trained on the **PIMA Indians Diabetes Dataset**.

This project demonstrates:

* Data loading & preprocessing
* Exploratory Data Analysis (EDA)
* Feature scaling
* Model training
* Evaluation metrics
* Saving and testing predictions

---

## 🧠 **Machine Learning Model**

The following ML algorithms were explored:

* Logistic Regression *(final model used)*
* Support Vector Machine (SVM)
* Random Forest (optional)

After evaluation, **Logistic Regression** was chosen due to:

* Higher accuracy
* Faster training
* Good generalization on test data

---

## 📊 **Dataset Information**

The PIMA Diabetes dataset contains **8 features**:

| Feature                    | Description                                    |
| -------------------------- | ---------------------------------------------- |
| Pregnancies                | Number of pregnancies                          |
| Glucose                    | Plasma glucose concentration                   |
| Blood Pressure             | Diastolic blood pressure                       |
| Skin Thickness             | Triceps skin fold thickness                    |
| Insulin                    | 2-Hour serum insulin                           |
| BMI                        | Body Mass Index                                |
| Diabetes Pedigree Function | Likelihood of diabetes based on family history |
| Age                        | Age in years                                   |

**Target Variable:**

* `1` → Diabetes Positive
* `0` → Diabetes Negative

---

## 🛠️ **Technologies Used**

* Python
* NumPy
* Pandas
* Matplotlib
* Seaborn
* Scikit-learn
* Jupyter Notebook

---

## 🚀 **How to Run This Project**

1. Clone the repository

   ```bash
   git clone https://github.com/abhiram-t76/diabetes-prediction-ML-project.git
   ```
2. Navigate to the folder

   ```bash
   cd diabetes-prediction-ML-project
   ```
3. Install dependencies

   ```bash
   pip install -r requirements.txt
   ```
4. Open the notebook

   ```bash
   jupyter notebook Diabetes_Prediction_Project.ipynb
   ```

---

## 📈 **Model Accuracy**

| Dataset           | Accuracy |
| ----------------- | -------- |
| Training Accuracy | ~77–80%  |
| Testing Accuracy  | ~75–78%  |

(This may vary slightly based on scaling and random state.)

---

## 🧪 **Sample Prediction**

Example input:

```
Pregnancies: 3
Glucose: 5
Blood Pressure: 90
Skin Thickness: 75
Insulin: 60
BMI: 22
Diabetes Pedigree Function: 0.83
Age: 29
```

**Model Output:**
👉 *Diabetes Positive*

---

## 📁 **Files Included**

✔ `Diabetes_Prediction_Project.ipynb` – Full code
✔ `Diabetes_Prediction_Project_Report.pdf` – Internship-required PDF
✔ `README.md` – Project documentation
✔ `LICENSE` – MIT License

---

## 🔗 **Project Links**

* **GitHub Repository:**
  *(replace with your repo link)*
  [https://github.com/abhiram-t76/diabetes-prediction-ML-project](https://github.com/abhiram-t76/diabetes-prediction-ML-project)

* **LinkedIn Project Post:**
  *(you must upload and share URL here)*

---

## 📝 **License**

This project is licensed under the **MIT License**. You are free to use, modify, and distribute the code.

---
