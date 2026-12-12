**Project Title**

Can baseline clinical measurements predict diabetes disease progression?


**Simple overview of use/purpose.**

This project explores a diabetes dataset using
exploratory data analysis and machine-learning methods. The goal is to investigate
whether baseline clinical measurements can predict a quantitative
measure of diabetes disease progression.

The analysis was completed in Python using a Google Colab notebook. It
includes descriptive statistics, visualisation, correlation analysis,
K-nearest neighbours (KNN) regression, and principal component analysis
(PCA).

**Description**

The dataset was imported from sklearn.datasets.load_diabetes and contains
442 observations. Each observation represents a patient, with ten
baseline variables and a quantitative target measuring disease
progression one year after baseline.

The ten input features are:
- Age
- Sex
- Body mass index (BMI)
- Average blood pressure
- Six blood-serum measurements (LDL Cholesterol, HDL Cholesterol, Cholesterol Ratio, Total Cholesterol, Triglycerides Measure, Blood Sugar Measure)
  
The original feature values are standardised in the Scikit-learn version
of the dataset. The target (disease progression) is a continuous disease-progression measure. 


**Getting Started**

**Dependencies**

None.

**Analysis workflow**

The notebook follows these main stages:
1. Load and inspect the data - load the diabetes dataset. Create a
   Pandas DataFrame, and inspect its structure and values.
2. Exploratory data analysis - examine descriptive statistics and
   distribution. Visualise relationships between certain features
   and disease progression .
3. Correlation analysis - calculate pairwise correlations between
   numeric variables and display them as a heatmap. Identify highly
   positive and negative feature correlations.
4. KNN regression - train KNN regression models using selected
   clinical features. Compares a model using two features
   with one using a broader set of features.
5. PCA - standardise the input features, examine cumulative
   explained variance, and use principal components as a reduced
   representation of the predictors.
6. PCA followed by KNN regression -- combine scaling, PCA and KNN
   in a Scikit-learn pipeline, then evaluate predictions.

**Libraries**

- Python
- pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

The diabetes dataset itself is loaded directly through Scikit-learn, so no separate download is required.

**Running the analysis**
1. Open the notebook in Google
   Colab or a local Jupyter
   environment.
2. Run the notebook cells in order, from the dataset-loading section
through to model evaluation.
