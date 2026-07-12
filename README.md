# CodSoft Data Science Internship Tasks

This repository contains the Jupyter notebooks completed as part of the **CodSoft Data Science Internship**. Each task explores a different dataset and machine learning problem, covering the full workflow from exploratory data analysis (EDA) to model training and evaluation.

## Tasks

| # | Task | Type | Folder |
|---|------|------|--------|
| 1 | Titanic Survival Prediction | Classification | [`Task1_TitanicSurvivalPrediction`](./Task1_TitanicSurvivalPrediction) |
| 2 | Movie Rating Prediction | Regression | [`Task2_MovieRatingPrediction`](./Task2_MovieRatingPrediction) |
| 3 | Iris Flower Classification | Classification | [`Task3_IrisFlowerClassification`](./Task3_IrisFlowerClassification) |
| 4 | Sales Prediction | Regression | [`Task4_SalesPrediction`](./Task4_SalesPrediction) |

## Repository Structure

```
codsoft_tasks/
├── Task1_TitanicSurvivalPrediction/
│   ├── titanic_survival_prediction.ipynb
│   └── data/                 # place Titanic-Dataset.csv here
├── Task2_MovieRatingPrediction/
│   ├── movie_rating_prediction.ipynb
│   └── data/                 # place IMDb_Movies_India.csv here
├── Task3_IrisFlowerClassification/
│   ├── iris_flower_classification.ipynb
│   └── data/                 # place IRIS.csv here
├── Task4_SalesPrediction/
│   ├── sales_prediction.ipynb
│   └── data/                 # place advertising.csv here
├── requirements.txt
└── README.md
```

## Getting Started

1. Clone the repository
   ```bash
   git clone https://github.com/<your-username>/codsoft_tasks.git
   cd codsoft_tasks
   ```

2. Create a virtual environment and install dependencies
   ```bash
   python -m venv venv
   source venv/bin/activate      # On Windows: venv\Scripts\activate
   pip install -r requirements.txt
   ```

3. Add the dataset for the task you want to run into that task's `data/` folder (see each task's own README for the expected filename and source).

4. Launch Jupyter and open the notebook
   ```bash
   jupyter notebook
   ```

## Tech Stack

- Python 3
- pandas, numpy
- matplotlib, seaborn (visualization)
- scikit-learn (modeling & evaluation)
- xgboost (gradient boosting, used in Task 4)

## Author

Completed as part of the CodSoft Data Science Internship program.
