# Week 12 Class 2 EDA

## Questions

### Univariate 1
How is BMI (`bmi`) distributed across the 442 records?

### Univariate 2
How does the diabetes progression measure (`target`) vary across the records?

### Bivariate 1
Is there an observable relationship between BMI (`bmi`) and the target variable?

### Bivariate 2
Is there an observable relationship between blood pressure (`bp`) and the target variable?

## Dataset

**Source:** scikit-learn Diabetes dataset (`load_diabetes`), public educational research data.

The dataset contains 442 records, 10 predictor variables and one target variable. The predictor variables are already standardised.

No causal or clinical interpretation is intended.

## Findings with evidence

1. **BMI distribution:** BMI had a mean of approximately 0.000 and a standard deviation of 0.0476. Its values ranged from -0.0903 to 0.1706, with a median of -0.0073. The values are centred close to zero, which is consistent with the standardised nature of the predictor variable.

2. **Target distribution:** The target variable had a mean of 152.13 and a standard deviation of 77.09. Values ranged from 25 to 346, with a median of 140.5. The mean being higher than the median suggests some right-skewness in the distribution.

3. **Bivariate relationships:** BMI had a positive correlation of 0.586 with the target, while blood pressure had a positive correlation of 0.441. BMI therefore showed a stronger positive linear association with the target than blood pressure in this dataset. These correlations do not establish causation.

## Limitations

1. The predictor variables were already standardised, so their original measurement scales and units are not directly available.

2. The dataset is observational. Correlations and visual associations do not establish causation, and the findings should not be used as individual health advice.

## How to run

1. Open the repository in VS Code.
2. Activate the project's Python virtual environment.
3. Install the required packages:

   `python -m pip install -r daytwo/04_LAB/requirements.txt`

4. Open `daytwo/04_LAB/student_eda_STARTER.ipynb`.
5. Select the project environment as the notebook kernel.
6. Use **Restart & Run All** to reproduce the analysis.

## Pull request

Paste your PR link here after creating the GitHub pull request.
