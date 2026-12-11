\# Climate Risk and Health Prediction



\## Project Overview



This project focuses on building machine learning classification models to predict whether an individual is climate-sensitive based on demographic, climatic and geographical features.



The project involves data inspection and cleaning, exploratory data analysis, feature engineering, preprocessing, model training, evaluation and hyperparameter tuning.



The target variable is `is\_climate\_sensitive`, where:

\- `0` represents Not Climate-Sensitive.

\- `1` represents Climate-Sensitive.



\## Dataset Description



The dataset contains \*\*3,146 records and 13 original columns\*\*.



The features include:



\- \*\*Demographic:\*\* Age and gender.

\- \*\*Geographical:\*\* Zone, location, latitude and longitude.

\- \*\*Climate-related:\*\* Average temperature, maximum temperature, minimum temperature and precipitation.

\- \*\*Target:\*\* Climate sensitivity status.



The dataset also contains an ID column and a deathdate column.



\## Project Workflow



\### 1. Data Inspection and Cleaning



The initial inspection covered:

\- Dataset dimensions and data types.

\- Missing values.

\- Duplicate records and duplicate IDs.

\- Summary statistics.

\- Target variable distribution.

\- Age values and other data validity checks.



Zero values in the age column were treated as missing values and replaced with the median age of 35.



\### 2. Exploratory Data Analysis (EDA)



The exploratory analysis examined:

\- Distribution of the target variable.

\- Distribution of categorical features, including zone and gender.

\- Distribution of numerical features.

\- Age and climate variables in relation to climate sensitivity.

\- Climate sensitivity across gender and geographical zones.

\- Correlations between numerical variables.

\- Climate sensitivity rates across locations.



\### 3. Feature Engineering



A new feature, `temperature\_range`, was created by subtracting minimum temperature from maximum temperature.



The ID and deathdate columns were excluded from the model features.



\### 4. Data Preprocessing



The dataset was separated into features and target variable, followed by a stratified train-test split using an 80:20 ratio.



The preprocessing steps were incorporated into a Scikit-learn ColumnTransformer and Pipeline:



\- \*\*StandardScaler:\*\* Applied to numerical features.

\- \*\*OneHotEncoder:\*\* Applied to zone and gender.

\- \*\*Custom FrequencyEncoder:\*\* Applied to location because of its high number of unique categories.



\### 5. Model Development



A DummyClassifier using the most frequent class was established as the baseline model.



Three classification algorithms were trained and evaluated:



1\. Logistic Regression

2\. Random Forest Classifier

3\. Gradient Boosting Classifier



\### 6. Model Evaluation



The models were evaluated using:

\- Accuracy

\- Precision

\- Recall

\- F1 Score

\- ROC-AUC



Five-fold Stratified Cross-Validation was also performed using F1 and Macro F1 scoring.



\### 7. Hyperparameter Tuning



RandomizedSearchCV was used to tune the three classification models.



Macro F1 was selected as the tuning metric to give consideration to the performance of both target classes.



The tuned models were subsequently evaluated on the held-out test set using accuracy, macro precision, macro recall and macro F1. Classification reports and confusion matrices were also examined.



\## Model Results



\### Default Models



The default model evaluation produced the following test-set results:



| Model | Accuracy | F1 Score |

|---|---:|---:|

| Baseline | 0.651 | 0.788 |

| Logistic Regression | 0.746 | 0.825 |

| Random Forest | 0.690 | 0.781 |

| Gradient Boosting | 0.732 | 0.808 |



Logistic Regression recorded the highest default test-set F1 score.



\### Tuned Models



The tuned models produced the following test-set results:



| Model | Accuracy | Macro F1 |

|---|---:|---:|

| Logistic Regression | 0.721 | 0.679 |

| Random Forest | 0.711 | 0.677 |

| Gradient Boosting | 0.732 | 0.676 |



Random Forest recorded the highest cross-validation Macro F1 during hyperparameter tuning, while Logistic Regression recorded the highest test-set Macro F1 among the tuned models.



The confusion matrices and classification reports provide additional information about how the models performed across the two classes.



\## Limitations



\- The target variable is moderately imbalanced, with more observations belonging to the climate-sensitive class.

\- The models did not perform equally well across both classes. In particular, identifying individuals in the not-climate-sensitive class remains a challenge.

\- Model performance is based on the available dataset and the selected train-test split.

\- The results should not be interpreted as proof of a causal relationship between climate conditions and climate sensitivity.



\## Tools and Technologies



\- Python

\- Pandas

\- NumPy

\- Matplotlib

\- Seaborn

\- Scikit-learn

\- Jupyter Notebook



\## Project Structure



```text

Climate-risk-and-health-prediction-project/

│

├── reports/

│

├── results/

│

├── visualizations/

│

├── climate\_data.csv

│

├── climate\_risk\_and\_health\_prediction.ipynb

│

├── requirements.txt

│

└── README.md

```



\## How to Run the Project



1\. Clone or download the project repository.

2\. Open the project folder.

3\. Install the required Python libraries:



```bash

pip install -r requirements.txt

```



4\. Open Jupyter Notebook.

5\. Open `climate\_risk\_and\_health\_prediction.ipynb`.

6\. Ensure that `climate\_data.csv` is available in the project folder.

7\. Run the notebook cells to follow the analysis and modelling workflow.



\## Conclusion



This project demonstrates the application of exploratory data analysis and machine learning classification techniques to a climate and health-related prediction problem.



It compares a baseline classifier with three machine learning algorithms, evaluates their performance and applies hyperparameter tuning to investigate whether model performance can be improved.

