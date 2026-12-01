# Stroke Risk Prediction

Predicts whether a patient will have a stroke from demographic and clinical data. Six classic machine learning models are trained and compared, with a focus on catching the rare stroke cases.

## About the project

The dataset is heavily imbalanced. Only 249 of the 5,110 patients in `data/Stroke_dataset.csv` had a stroke. A model can look accurate by predicting "no stroke" for everyone, so we judged models on how well they found the stroke cases.

## How it works

**Data.** Each row has gender, age, hypertension, heart disease, marital status, work type, residence type, average glucose level, BMI, smoking status, and the stroke label.

**Preparation.** Missing BMI values are filled with the mean and missing smoking status with the most common value. Categorical columns are encoded. The data is split 67/33 into train and test, and features are standardized. The training set is then oversampled so both classes are the same size.

**Models.** Logistic Regression, Decision Tree, Random Forest, XGBoost, K-Nearest Neighbors, and a linear Support Vector Classifier. Each is scored on accuracy, sensitivity, specificity, F1, and ROC-AUC, with confusion matrices.

## Results
The Support Vector Classifier gave the best balance on the stroke class. It reached a ROC-AUC of 76.16% and a sensitivity of 79.17%. These numbers come from the model comparison in `report/final_report.pdf`.

## Tech

- Python, pandas, and NumPy
- scikit-learn, imbalanced-learn, and XGBoost
- Matplotlib and seaborn
- Jupyter

## How to run

```bash
python -m venv .venv
.venv\Scripts\activate        # on macOS or Linux use source .venv/bin/activate
pip install -r requirements.txt
jupyter lab
```

Open `notebook/Stroke_Prediction.ipynb` and run all cells.

## Project structure

```
data/Stroke_dataset.csv           Dataset
notebook/Stroke_Prediction.ipynb  Cleaning, modeling, and evaluation
report/final_report.pdf           Final report
requirements.txt
LICENSE
```

## Authors
This was a two-person group project for IE 7275 Data Mining in Engineering at Northeastern University.
- Harish Padmanabhan
- Ragul Narayanan Magesh

## License

MIT. See [LICENSE](LICENSE).
