# Stroke data analysis capstone project
Stroke data analysis project is a comprehensive data analysis and machine learning initiative designed to identify factors associated with stroke occurrence based on patient health and lifestyle attributes.
The project applies statistical analysis, machine learning, and data visualization techniques to derive insights from healthcare data, with the end goal of improving early stroke risk identification.
The analysis is performed in Jupyter Notebooks, and insights are summarized and visualized interactively in a Power BI dashboard for both technical and non-technical audiences.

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
All data is anonymized and used solely for educational and analytical purposes.

## Business Requirements
The goal of this project is to analyze the relationship between key medical factors and the likelihood of stroke, using the Stroke Prediction Dataset as a case study.
Due to time constraints, the analysis focuses specifically on clinical and physiological variables, excluding social or demographic ones.

### Business Objectives
1. Identify medical factors (age, hypertension, heart disease, glucose level, BMI, and smoking status) that are presumed to be significantly associated with stroke risk.
2. Quantify the statistical strength of these relationships using hypothesis testing methods.
3. Communicate the results effectively through visualizations and summaries suitable for both technical and non-technical audiences in Power BI.
4. Use data-driven evidence to illustrate how early medical indicators could inform stroke prevention strategies.

## Hypothesis testing
I will split hypotheses into 3 groups: binary (hypothesis 1), numerical (hypothesis 2) and categorical (hypothesis 3), which will be further split according to variables we are testing vs stroke:

### Hypothesis 1
Individuals with *heart disease (1A)* and *hypertension (1B)* are also more likely to have suffered stroke
- Validation: Perform a chi squared test to compare these two binary values with likelihood of experiencing a stroke
- Expected outcome: Patients with heart disease and hypertension are more likely to get a stroke

### Hypothesis 2
Individuals with higher average age (2A) glucose levels (2B) and higher BMI (2C) are more likely to suffer a stroke.
- Validation: Perform an t-test or Mann–Whitney U test comparing mean glucose levels between stroke and non-stroke groups.
- Expected outcome: Significantly risk of stroke for patients who have higher glucose levels, higher BMI, and patients who are older.

### Hypothesis 3
Smoking status influence stroke occurrence.
- Validation: Perform a chi squared test of smoking status vs stroke. Visualize proportions with bar charts and cross-tabs. Interpret results statistically and narratively.
- Expected outcome: smoking increases stroke risk.

All hypotheses will be tested in the Jupyter Notebook, with results exported and visualized in Power BI for interpretability.

## Project Structure
**Python version 12.10** was used for this project.Here is the structure of the project:

```
stroke-prediction-project/
├─ dashboard/
│  └─ stroke-risk-dashboard.pbix
├─ data/
│  ├─ raw/ (contains original CSV)
│  ├─ cleaned/ (contains cleaned CSV)
│  └─ summaries/ (contains summary stat test table)
├─ notebooks/
│  ├─ data_cleaning.ipynb
│  ├─ machine_learning.ipynb
│  └─ visualization_and_statistics.ipynb
├─ requirements.txt
├─ .gitignore
└─ README.md
```

Here is the explanation of what the files do:
- `stroke-risk-dashboard.pbix`: Power BI file that contains the dashboard for the project
- `data_cleaning.ipynb`: cleans the .csv data file from the `data/raw/` folder. Saves the cleaned data into the `data/cleaned/` folder.
- `machine_learning.ipynb`: contains cleaned data preprocessing for the machine learning model, modelling and model evaluation. 
- `visualization_and_statistics.ipynb`: this is where the **hypothesis testing** was conducted. Contains visualization of data with seaborn and plotly, and statistical tests. 
- `requirements.txt`: contains list of libraries required to run the project locally

## Project plan

### High-Level Steps

1. Data Collection: Import and inspect the Kaggle dataset.
2. Data Cleaning: 
    - check for uniqueness (check whether arr IDs are unique)
    - check the data types and categories
    - standardize the data (merge categories with very few rows, rename columns and categories to match others)
    - deal with null values (fill in BMI  missing values with the median)
    - check the numerical data distribution and check for extreme outliers
3. Visualize the data and test the hypotheses:
    - Exploratory Data Analysis: Visualize distributions, correlations, and relationships.
    - Statistical Testing: Conduct hypothesis testing (t-test, chi-square and Mann–Whitney U test).
4. Train basic machine learning models
    - Feature Engineering & Encoding: Prepare data for ML algorithms by encoding categorical variables and scaling numerical ones
    - Split the data into the target Series and feature DataFrame, and further into test and train sets
    - Machine Learning: Train classification models (Logistic Regression, Random Forest).
    - Evaluate the models with confusion matrix and classification reports for both test and train sets
5. Dashboard Development: Build a Power BI dashboard with interactive visuals.
6. Documentation & Reflection: Summarize findings, limitations, and ethical considerations.

### Data Management Practices

- Use Git for version control.
- Cleaned data stored in structured .csv format.
- Code documented with Markdown, docstrings and comments.
- Transparency ensured through clear workflow comments.

### Research Methodology
A quantitative, observational research approach — analyzing patterns within a pre-existing healthcare dataset using descriptive and inferential statistics.

## The rationale to map the business requirements to the Data Visualizations
| Business Requirement | Visualization |
| ------------------------------------------- | ----------------------------------------------- |
| Identify key stroke risk factors | KPI cards |
| Show heart disease and hypertension influence on stroke | Bar chart adjusted for percentage of the stroke |
| Compare age, glucose levels and BMI distributions for stroke vs no stroke | Histograms, KDE plots, violin plots (notebook), histograms (dashboard) |
| Influence of smoking on the stroke | Separate pie charts for stroke vs no stroke |
| Quantification of relationships through statistical testing | Summary table for statistical tests |
| Communicate insights to non-technical users | Text-based summaries and color-coded visuals   |

## Analysis techniques used
* List the data analysis methods used and explain limitations or alternative approaches.
* How did you structure the data analysis techniques. Justify your response.
* Did the data limit you, and did you use an alternative approach to meet these challenges?
* How did you use generative AI tools to help with ideation, design thinking and code optimisation?

**Techniques & Tools:**
- EDA: Descriptive statistics, visualizations
- Statistical Tests: T-test, chi-square test, Mann–Whitney U test
- ML Techniques: Logistic Regression, Random Forest Classifier
- Feature Engineering: Label encoding and scaling

**Visualisation:** Seaborn, Matplotlib, Plotly (interactive dashboard)

**Limitations / Alternatives:**
- Dataset imbalance (few stroke cases) — can be mitigated by `class_weight` in ML models and in data analysis calculating percentages and filtering
- “Unknown” smoking data reduced interpretability — can be handled by filtering unknowns, however it will reduce data accuracy
- Could extend analysis with larger datasets or real-world clinical data.

**Generative AI Contribution:**

- Used AI-assisted ideation (ChatGPT) for:
    - Structuring analysis
    - Code optimization.
    - Drafting hypothesis testing logic.

## Ethical considerations
**Privacy:**
- The dataset used in this project is fully anonymized and intended solely for educational purposes. It contains no personally identifiable information, and demographic attributes (such as age and gender) are generalized enough that it is impossible to trace data back to individual subjects.
**Bias:**
- The data is imbalanced, with significantly fewer stroke cases compared to non-stroke cases. There is also gender imbalance, as the dataset contains more individuals labeled “Female” than “Male,” and only one instance labeled “Other.” The latter was merged with the majority group (“Female”) during data cleaning to minimize statistical noise. All analyses and interpretations account for these limitations.
**Fairness:**
- No sensitive personal identifiers are included, and findings are interpreted cautiously to avoid overgeneralization or biased conclusions about any demographic group.
**Legal:**
- The project complies with GDPR principles for anonymized data handling, ensuring responsible and ethical use of data within an educational and non-commercial context.

## Dashboard Design

### Dashboard Structure

The project includes a single-page Power BI dashboard titled "Medical Factors Influencing Stroke Occurrence".
The decision to use one page was made to maintain focus, meet time constraints, and ensure that all essential insights are presented clearly and cohesively.

The dashboard is composed of the following key components:

| **Section / Element**                | **Content and Purpose**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| ------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Header**                           | Contains the dashboard title, project subtitle, and basic project information (author, date). Establishes context for the viewer.                                                                                                                                                                                                                                                                                                                                                                                                     |
| **KPI Cards (Top Row)**              | Four cards summarizing key statistics: overall stroke prevalence, mean age, mean glucose level, and mean BMI. These provide a quick snapshot of the dataset and population characteristics.                                                                                                                                                                                                                                                                                                                                           |
| **Main Visuals (Middle Row)**        | **Heart Disease & Hypertension (H1)** – Clustered bar chart comparing stroke rates for patients with and without these conditions. **Numerical Factors (H2)** – Boxplots or scatter charts showing the relationship between stroke occurrence and age, average glucose level, and BMI. **Smoking Status (H3)** – Bar or pie chart illustrating stroke proportions across smoking categories (“Never”, “Formerly”, “Smokes”, “Unknown”). Each visual directly supports one of the hypotheses tested. |
| **Statistical Summary (Bottom Row)** | A concise table displaying results of chi-square and t/Mann–Whitney U tests, including test statistics and p-values, with short textual interpretations                                                                                                                                                                                                                                                                                            |
| **Interactive Filter (Optional)**    | A slicer enabling users to filter and explore subgroup differences.                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| **Annotations / Text Boxes**         | Brief narrative explanations accompanying visuals to describe findings in plain language.                                                                                                                                                                                                                                                                                                                                                                                                                                             |
### Communication of Insights

The dashboard was designed to effectively communicate insights to both technical and non-technical audiences:
- Technical users can interpret statistical outcomes (p-values, effect direction, distributions) and explore interactivity for detailed analysis.
- Non-technical users benefit from intuitive visuals, color-coded risk patterns, and short explanatory captions summarizing key takeaways without requiring statistical background knowledge.
- Complex results (e.g., statistical significance) are translated into clear visual cues — such as highlighted bars or annotated labels — ensuring accessibility.

### Design Rationale
- The dashboard emphasizes clarity, interpretability, and direct linkage to the hypotheses tested.
- A single-page layout was chosen to provide a cohesive overview, minimizing cognitive load and navigation time. Each visual element corresponds to one hypothesis group, ensuring that every chart has a defined analytical purpose.
- By combining concise KPIs, intuitive charts, and plain-language interpretations, the dashboard successfully communicates complex medical and statistical insights to a diverse audience while adhering to project scope and time constraints.

## Unfixed Bugs
- The data set is heavily imbalanced (only ~5% stroke cases) which might cause some unforeseen issues that I don't know about.

### Other issues
- Issues with accessibility and compatibility:
    - Plotly graphs in the notebooks are not visible on github and the project has to be installed locally in order to see them.
    - Power BI .pbix file has to be downloaded on a Windows computer with installed Power BI desktop in order to see it.
- Machine learning models used are not the best quality. 
    - Logistic regression model has only an accuracy of 72% and classifies many non-stroke cases as stroke.
    - Random forest model heavily overfits the training set.
- Smoking status data does not provide any definite conclusions due to large amount of missing values.

### Reflection
- I have some gaps in knowledge, especially with regards to these things:
    - My scikit-learn knowledge is very surface level and I don't know how to do any complex tasks without additional help,
    - I am not proficient at generating complex visualizations without external help (such as the ones for smoking that required me to keep the same color for the same categories in two datasets)

## Development Roadmap
### Challenges
- Handling class imbalance (only ~5% stroke cases). This was the greatest challenge so far. Several mitigating strategies had to be deployed at different points in the project to account for this imbalance.
- Choosing which variables to focus on for the project - I decided to focus only on medical ones and to ignore demographic factors.
- Managing categorical encoding across multiple variable types - resolved with the help of chatGPT and some research.
- Choosing which type of graph to use and which library (seaborn vs plotly).

### Next Steps for the future
- Experiment with additional ML models (XGBoost, SVM), and experiment with hyperparameters in the existing models. If the future model is good enough, save it.
- Integrate automatic model retraining with updated data.
- Create a fully functional multi-page streamlit app which includes things like dashboard and ML model that allows you to make a prediction through web interface

## Main Data Analysis Libraries
I used the following python libraries in the project
- `pandas` for basic data manipulation
- `matplotlib`, `seaborn` and `plotly` for data visualization
- `scipy` for statistical tests
- `scikit-learn` for machine learning preprocessing, modelling and model evaluation

## Credits 
- OpenAI's ChatGPT was used extensively in this project, especially for code snippets (some of which were later modified by me if needed). Also DeepSeek helped me greatly with Power BI DAX.
- The model evaluation functions (`confusion_matrix_and_report()` and `clf_performance()`) were taken from the Code institute's LMS.
- The definitions in the visualization_and_statistics notebook were taken from Wikipedia and from chatGPT output
- The dataset itself was taken from [Kaggle](https://www.kaggle.com/datasets/fedesoriano/stroke-prediction-dataset)