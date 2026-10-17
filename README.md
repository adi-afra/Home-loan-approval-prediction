# loan-approval-prediction

 This project focusses on training three different machine learning algorithms, Logistic Regression, Decision Tree, Random Forest to do a classification task regarding the approval of loans for customers and finding the best performing one. It will also focus on Feature Engineering by creating new features and assessing the effect of them on the performance of our models. This project will also include data exploration through visualizations, data cleaning, preprocessing techniques such as categorical encoding, model training, and individual evaluation of each model using the Loan-Approval-Prediction-Dataset found on Kaggle. The dataset can be found [**Here**]( https://www.kaggle.com/datasets/architsharma01/loan-approval-prediction-dataset).
 
---

## Project Overview


---

## Dataset

The dataset contains information, including:

| Feature | Description | Data Type |
|---------|-------------|-----------|
|loan_id|unique Id for each loan|Numerical|
|no_of_dependents|Level of education of the applicant|Numerical|
|education|Level of education of the applicant|Categorical|
|self_employed|Showing if the applicant is self employed or not|Binary (Yes, No)|
|income_annum|Anual income of the applicant|Numerical|
|loan_amount|The amount of loan the applicant has taken|Numerical|
|loan_term|The term of the loan in years|Numerical|
|cibil_score|The credit score of the applicant|Numerical|
|residential_assets_value|The value of the applicants residential assets|Numerical|
|commercial_assets_value|The value of the applicants commercial assets|Numerical|
|luxury_assets_value|The value of the applicants luxury assets|Numerical|
|bank_asset_value|The value of the applicants bank assets|Numerical|
|loan_status|Showing the status of the loan (**Target Variable**)|Binary (Approved, Rejected)|

---

## Project Workflow

- Loading and understanding the data
- Data Cleaning
- Exploratory Data Analysis (EDA)
    - Feature Analysis
        - Individual feature distributions
        - Relationships between features
    - Traget analysis
        - Target distribution
        - Feature to target relationships
- Feature Engineering 
- Preprocessing
    - Train-test split
    - Encoding 
    - Feature scalling 
- Model Training and Evaluation
    - Logistic Regression
        - Original features
        - Engineered features
    - Decision Tree
        - Original features
        - Engineered features
    - Random Forest
        - Original features
        - Engineered features
- Model Comparison and Feature Engineering Impact
    - Model Comparison
    - Feature Engineering Impact
    - Final Model Selection
- Conslusion


---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

---

## Project Structure

```
bank-customer-churn-prediction/
│
├── data/
│   └── loan_approval_dataset.csv
│
├── images/
│   ├── Annual Income Distribution.png
│   └── ...
│
├── notebooks/
│   └── notebook.ipynb
│
├── requirements.txt
├── README.md
└── .gitignore
```

---

## Results

The result showed that tree based models had the best performance with a Decision Tree with an engendered set of features having the best performance based on weighted avarge f1-score of 100 percent. Moreover, the feature engendering improved the performance of all models with the highst positive impact on Decision Tree with 2.3 percent increase on its weighted avarge f1-score.

---

## Future Improvements

- Implement ML Pipelines
- cross validation
- Hyper prammeter tunning

---

## Installation

Clone the repository:

```bash
git clone <repository-url>
```

Install the required packages:

```bash
pip install -r requirements.txt
```

Run the Jupyter notebook to reproduce the analysis and model.

---

## Hadi Ahmadifar