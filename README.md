# Stroke data analysis capstone project
Stroke data analysis project is a comprehensive data analysis and machine learning initiative designed to identify factors associated with stroke occurrence based on patient health and lifestyle attributes.
The project applies statistical analysis, machine learning, and data visualisation techniques to derive insights from healthcare data, with the end goal of improving early stroke risk identification.
The analysis is performed in Jupyter Notebooks, and insights are summarised and visualised interactively in a Power BI dashboard for both technical and non-technical audiences.

## Dataset Content

The dataset used is the [Stroke Prediction Dataset by fedesoriano](https://www.kaggle.com/datasets/fedesoriano/stroke-prediction-dataset) publicly available on Kaggle for educational purposes.

It contains 5110 patient records with the following attributes:
- `id`: unique identifier
- Demographics: 
    - `gender`: "Male", "Female" or "Other"
    - `age`: age of the patient
    - `ever_married`: "No" or "Yes"
    - `Residence_type`: "Rural" or "Urban"
- Health conditions: 
    - `hypertension`: **0** if the patient doesn't have hypertension, **1** if the patient has hypertension
    - `heart_disease`: **0** if the patient doesn't have any heart diseases, **1** if the patient has a heart disease
    - `avg_glucose_level`: average glucose level in blood
    - `bmi`: body mass index, body mass divided by the square of the body height
- Lifestyle factors: 
    - `work_type`: "children" (person who is a child), "Govt_jov", "Never_worked", "Private" or "Self-employed"
    - `smoking_status`: "formerly smoked", "never smoked", "smokes" or "Unknown" (information not available)
- Target variable: 
    - `stroke` (**1** = stroke occurred, **0** = no stroke)

The dataset includes both numerical and categorical variables and a small proportion of missing data (notably in `bmi` and `smoking_status`).
All data is anonymised and used solely for educational and analytical purposes.
