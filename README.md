# Smart Hire: Job Salary & Income Prediction

A supervised machine learning course project that demonstrates two machine learning tasks using two datasets:

- **Regression:** estimate annual salary in USD for data-science roles using Linear Regression.
- **Classification:** predict whether an individual's annual income is `>50K` or `<=50K` using Logistic Regression and the UCI Adult dataset.

> **Scope clarification:** The classification model predicts an income category, not job eligibility. The project title is retained, but the model targets are described accurately throughout the notebook and documentation.

## Repository structure

```text
Smart_Hire_ML_Project/
├── notebooks/
│   └── Smart_Hire_ML_Project.ipynb
├── data/
│   └── (datasets are downloaded by the notebook)
├── Project_Documentation.docx
├── requirements.txt
└── README.md
```

## Requirements

- Python 3.10 or later
- VS Code
- Python and Jupyter extensions in VS Code
- Internet connection for downloading the datasets

Install dependencies:

```bash
python -m venv .venv
# Windows:
.venv\Scripts\activate
# macOS/Linux:
source .venv/bin/activate

pip install -r requirements.txt
```

Open `notebooks/Smart_Hire_ML_Project.ipynb` in VS Code, select the `.venv` Python kernel, and run the notebook cells from top to bottom.

## Datasets

1. **Data Science Job Salaries** — used for salary regression. The original dataset contains 607 records; 565 records remained after the notebook's basic cleaning and duplicate removal.
   - https://huggingface.co/datasets/hugginglearners/data-science-job-salaries
2. **UCI Adult** — used for income classification. The dataset contains 48,842 records.
   - https://archive.ics.uci.edu/dataset/2/adult

## Models and evaluation

| Task | Model | Target | Evaluation metrics |
|---|---|---|---|
| Regression | Linear Regression | `salary_in_usd` | MAE, RMSE, R² |
| Classification | Logistic Regression | `income` (`>50K` / `<=50K`) | Accuracy, Precision, Recall, F1-score, Confusion Matrix |

## Actual results

The following results were obtained by running the submitted notebook with its current train/test split and preprocessing pipelines.

### Regression — Salary Prediction

| Metric | Result |
|---|---:|
| MAE | 46,006.55 USD |
| RMSE | 66,957.42 USD |
| R² | 0.0667 |

The R² value indicates that the Linear Regression model explains a relatively small proportion of the variation in the test salaries. The results are included as the actual baseline performance; they are not presented as a highly accurate salary predictor.

### Classification — Income Category Prediction

| Metric | Result |
|---|---:|
| Accuracy | 80.27% |
| Precision | 55.89% |
| Recall | 83.45% |
| F1-score | 66.94% |

The model identifies a substantial proportion of the `>50K` class, as reflected by its recall. Its lower precision means that some predictions of the `>50K` class are incorrect. The confusion matrix and classification report are available in the notebook.

## Methodology and notes

- Data exploration, cleaning, preprocessing, visualization, model training, and evaluation are included in the notebook.
- Preprocessing is implemented using scikit-learn Pipelines and ColumnTransformer.
- Numeric features are imputed and scaled; categorical features are imputed and one-hot encoded.
- The classification model excludes `race`, `sex`, and `fnlwgt` from its input features. This exclusion does not guarantee that the model is fair or unbiased.
- The Adult dataset is based on historical US Census data and should be treated as an educational dataset.
- These models are for coursework and should not be used to make real hiring, salary, or financial decisions.

## Video presentation

Add the Microsoft Teams recording link here after recording:

`[Insert video link]`

## References

- Becker, B. & Kohavi, R. (1996). *Adult*. UCI Machine Learning Repository. https://doi.org/10.24432/C5XW20
- *Data Science Job Salaries* dataset, Hugging Face: https://huggingface.co/datasets/hugginglearners/data-science-job-salaries
- scikit-learn documentation: https://scikit-learn.org/stable/
