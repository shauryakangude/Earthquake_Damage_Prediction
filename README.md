# Earthquake Damage Prediction (Nepal, Gorkha earthquake)

Predicting how badly a building was damaged in the 2015 Gorkha earthquake, using its structure, age, location and legal ownership details. This is capstone project PRCP-1015, based on the DrivenData "Richter's Predictor: Modeling Earthquake Damage" competition data.

The target, `damage_grade`, has three ordered levels:

- 1: low damage
- 2: medium damage
- 3: almost complete destruction

Everything (analysis, models, reports) lives in one notebook: `Earthquake_Damage_Prediction.ipynb`.

## What the project covers

1. **Data analysis.** 260,601 buildings, 38 features, no missing values. The target is imbalanced (9.6% / 56.9% / 33.5%).
2. **Cleaning and feature engineering.** Placeholder ages flagged and replaced, extreme values capped, rare categories grouped, and new features built from the construction materials, age and floors.
3. **Leak-free geography encoding.** The three region IDs (31 / 1,414 / 11,595 regions) are target-encoded with smoothing toward the parent region, computed out-of-fold so no row sees its own label.
4. **Modelling.** A majority-class baseline, logistic regression, LightGBM, Random Forest and XGBoost, plus class-weight experiments.
5. **Model selection.** 5-fold cross-validation, a group-aware cross-validation to check that duplicate buildings do not inflate scores, and a randomized hyperparameter search.
6. **Recommendations** for reducing earthquake damage, drawn from the findings.
7. **Three written reports** inside the notebook: Data Analysis, Model Comparison, and Challenges Faced.

## Main findings

- **Location is the strongest predictor.** Severe damage (grade 3) ranged from 8.6% to 80.8% across the 31 top-level regions.
- **Construction material is the strongest building-level factor.** Buildings made only of mud mortar stone (52.6% of all buildings) had 41.1% severe damage. Reinforced concrete, cement mortar brick and timber-only buildings had between 2.5% and 8.7%. The gap held inside each of the five largest regions.
- **Age and floors matter, but not in a straight line.** Low damage falls quickly in the first ten years of a building's age, and severe damage peaks at three floors.
- **There is a ceiling on accuracy.** About 11% of buildings have identical twins in the data, and in 31% of those groups the damage grades differ. Information such as construction quality or exact shaking is simply not in the dataset.

## Results

Scores on a stratified 20% validation split (52,121 buildings). Micro-F1 is the competition metric and equals accuracy here. Macro-F1 averages the three classes equally, so it shows how well the smaller classes are handled.

- Majority-class baseline: micro-F1 0.569, macro-F1 0.242
- Logistic regression: 0.742 / 0.682
- LightGBM: 0.752 / 0.703
- Random Forest: 0.754 / 0.703
- XGBoost: 0.755 / 0.709
- LightGBM with mild class weights: 0.743 / 0.714 (best macro-F1, much better recall for grades 1 and 3)
- LightGBM with fully balanced class weights: 0.718 / 0.692 (overcorrects and hurts both scores)

Five-fold cross-validation on the training set showed XGBoost, LightGBM and Random Forest are statistically tied (about 0.747 micro-F1). Group-aware cross-validation gave the same result, so duplicate buildings do not inflate the scores. Hyperparameter tuning did not beat the original settings.

**Recommended model: XGBoost** (max depth 8, learning rate 0.1, 500 trees), at roughly 0.75 accuracy. If finding the most damaged buildings matters more than overall accuracy, the mildly class-weighted variant is the better choice.

## Repository contents

- `Earthquake_Damage_Prediction.ipynb`: the full analysis, models and reports
- `requirements.txt`: Python packages needed to run it
- `data/`: put the dataset files here (not included in the repository, see below)
- `README.md`: this file

## How to run it

1. Clone the repository and open the folder.
2. Create an environment and install the packages:

   ```
   pip install -r requirements.txt
   ```

3. Download the dataset from the link in the project brief (the zip contains `train_values.csv`, `train_labels.csv` and `test_values.csv`) and put the files where the notebook expects them. By default the notebook reads `train_values.csv` and `train_labels.csv` from the same folder as the notebook. If you keep them in `data/`, change the two `read_csv` paths in the data loading cell.
4. Open the notebook and choose **Kernel, Restart & Run All**. The cells are in dependency order, so they should be run top to bottom. The slowest parts are the out-of-fold encoding, Random Forest, the cross-validation cells and the randomized search.

## Notes and limitations

- All findings are associations in observational data, not proof of cause.
- The categorical columns have obfuscated values (random letters), so they can be used for prediction but not interpreted.
- The geography features learn from this one earthquake. For a different event, the model would need retraining, or a model that uses only building features.
- Results come from one validation split with fixed random seeds. Test-set predictions are not included.

## Data

The data comes from the DrivenData competition "Richter's Predictor: Modeling Earthquake Damage" (https://www.drivendata.org/competitions/57/nepal-earthquake/). The dataset is not redistributed in this repository. Please download it from the source and follow its terms of use.

## Author

[Your Name]
[Link to your LinkedIn or contact]
