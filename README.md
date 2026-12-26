# Hospital Readmission Risk Prediction

End-to-end **Machine Learning** project predicting **30-day hospital readmissions** across **101,766 patient encounters** using a tuned **Random Forest** classifier to help care teams prioritize high-risk discharges.

---

## 📊 Business Problem & Dataset

* **Objective:** Identify diabetic patients at high risk of readmission within 30 days of discharge so hospitals can target follow-up care and reduce preventable readmissions.
* **Data:** 101,766 historical hospital encounter records (`diabetic_data.csv`, `IDS_mapping.csv`) — documented in `reports/Data_Description.pdf`.
* **Tools Used:** Python, Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn, Joblib.

---

## 📈 Key Visualizations

> Replace `<filename.png>` below with the exact filenames inside `visualizations/` (check with `dir visualizations` in Anaconda Prompt).

### 1. Readmission Rate by Age Group
![Early Readmission Rate by Age Group](visualizations/41.png)

### 2. Model Performance (Confusion Matrix)
![Model Performance](visualizations/40.png)

### 3. Top Feature Importances
![Feature Importance](visualizations/39.png)

---

## 📂 Project Structure

```text
├── models/
│   └── diabetes_readmission_pipeline.joblib
├── notebooks/
│   └── Hospital_Readmission_Prediction_Kunal_Soni.ipynb
├── reports/
│   ├── Data_Description.pdf
│   ├── Hospital_Readmission_Prediction_Kunal_Soni.pdf
│   └── Hospital_Readmission_Project_Report_Kunal_Soni.pdf
├── visualizations/
├── .gitignore
├── requirements.txt
└── README.md
```

---

## 🏆 Model Performance

* **Best Model:** Tuned Random Forest Classifier
* **Test ROC-AUC:** `0.648`
* **Recall:** `51%` (prioritized to capture more at-risk readmission cases)

---

## 🚀 Run Locally

```bash
pip install -r requirements.txt
jupyter notebook notebooks/Hospital_Readmission_Prediction_Kunal_Soni.ipynb
```

---

## 📬 Connect With Me

* **LinkedIn:** [linkedin.com/in/kunallsoni](https://www.linkedin.com/in/kunallsoni)
* **GitHub:** [github.com/kunalsoni19](https://github.com/kunalsoni19)
* **Email:** kunalsonicareer@gmail.com