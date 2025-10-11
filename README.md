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

The objective of this project is to explore and visualize the key risk factors associated with strokes, using a dataset that includes demographic, lifestyle, and health variables.
The dashboard aims to support both health professionals and non-technical stakeholders (e.g., public health managers, policymakers) by providing clear, evidence-based insights into:

1. Which factors are most strongly associated with stroke occurrence.
2. How these risk factors vary across demographics (age, gender, occupation, etc.).
3. Whether basic statistical and machine learning models can predict stroke likelihood from these variables.
4. How insights can inform awareness campaigns or early prevention strategies.

These requirements are aligned with the business need to improve data-driven public health awareness and enable accessible communication of complex analytics through interactive dashboards.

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
│  └─ cleaned/ (contains cleaned CSV)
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

---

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
* List your business requirements and a rationale to map them to the Data Visualisations

## Analysis techniques used
* List the data analysis methods used and explain limitations or alternative approaches.
* How did you structure the data analysis techniques. Justify your response.
* Did the data limit you, and did you use an alternative approach to meet these challenges?
* How did you use generative AI tools to help with ideation, design thinking and code optimisation?

## Ethical considerations
* Were there any data privacy, bias or fairness issues with the data?
* How did you overcome any legal or societal issues?

## Dashboard Design
* List all dashboard pages and their content, either blocks of information or widgets, like buttons, checkboxes, images, or any other item that your dashboard library supports.
* Later, during the project development, you may revisit your dashboard plan to update a given feature (for example, at the beginning of the project you were confident you would use a given plot to display an insight but subsequently you used another plot type).
* How were data insights communicated to technical and non-technical audiences?
* Explain how the dashboard was designed to communicate complex data insights to different audiences. 

## Unfixed Bugs
* Please mention unfixed bugs and why they were not fixed. This section should include shortcomings of the frameworks or technologies used. Although time can be a significant variable to consider, paucity of time and difficulty understanding implementation are not valid reasons to leave bugs unfixed.
* Did you recognise gaps in your knowledge, and how did you address them?
* If applicable, include evidence of feedback received (from peers or instructors) and how it improved your approach or understanding.

## Development Roadmap
* What challenges did you face, and what strategies were used to overcome these challenges?
* What new skills or tools do you plan to learn next based on your project experience? 

---

## Main Data Analysis Libraries
I used the following python libraries in the project
- `pandas` for basic data manipulation
- `matplotlib`, `seaborn` and `plotly` for data visualization
- `scipy` for statistical tests
- `scikit-learn` for machine learning preprocessing, modelling and model evaluation

## Credits 

- OpenAI's ChatGPT was used extensively in this project, especially for code snippets (some of which were later modified by me if needed)
- The model evaluation functions (`confusion_matrix_and_report()` and `clf_performance()`) were taken from the Code institute's LMS.
- The definitions in the visualization_and_statistics notebook were taken from Wikipedia and from chatGPT output
- The dataset itself was taken from [Kaggle](https://www.kaggle.com/datasets/fedesoriano/stroke-prediction-dataset)