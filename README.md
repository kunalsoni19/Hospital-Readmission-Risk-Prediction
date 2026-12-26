# Hospital Readmission Risk Prediction

End-to-end **Machine Learning** project predicting **30-day hospital readmissions** across **101,766 patient encounters** using a tuned **Random Forest** classifier to help care teams prioritize high-risk discharges.

---

## 📊 Business Problem & Dataset

* **Objective:** Identify diabetic patients at high risk of readmission within 30 days of discharge so hospitals can target follow-up care and reduce preventable readmissions.
* **Data:** 101,766 historical hospital encounter records (`diabetic_data.csv`, `IDS_mapping.csv`) — documented in `reports/Data_Description.pdf`.
* **Tools Used:** Python, Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn, Joblib.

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