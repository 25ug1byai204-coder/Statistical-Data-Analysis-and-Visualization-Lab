Statistical Data Analysis and Visualization (SDAV) Lab
A collection of Python laboratory programs covering probability
distributions, statistical analysis, hypothesis testing, and time-series
forecasting.
Important: Include only the methods actually performed in the
corresponding notebook/program. Replace sample descriptions and
placeholders with your actual execution outputs, dataset details,
plots, and repository links. Do not invent results.

Contents
- Overview
- Requirements
- Setup and Execution
- Core Laboratory Programs
- Open-Ended Laboratory Programs
- Evidence and Results Checklist
- Suggested Repository Structure
- Reproducibility
Overview
This repository contains laboratory work for statistical data analysis
and visualization using Python. The programs demonstrate how to
summarize data, calculate probabilities, fit statistical models, test
hypotheses, visualize patterns, and make forecasts.
Requirements
Recommended environment:
- Python 3.9 or later
- Jupyter Notebook or Google Colab
- NumPy
- Pandas
- SciPy
- Matplotlib
- Seaborn (only where used)
- Statsmodels
- Scikit-learn (for machine-learning exercises where used)
- Openpyxl (for Excel input/output, where used)
Install commonly used packages:
pip install numpy pandas scipy matplotlib seaborn statsmodels scikit-learn openpyxl
Setup and Execution
1. Clone or download this repository.
2. Open the required .ipynb notebook in Jupyter Notebook or Google
   Colab.
3. Install any missing libraries.
4. Upload or place the required dataset in the location specified by
   the notebook.
5. Run the notebook cells in order.
6. Save the outputs, plots, and actual evaluation results.
7. Record the Python/library versions and dataset source where
   applicable.
Core Laboratory Programs
The following topics follow the experiment evidence guide and the Lab
Program 7 and 8 topics discussed for this laboratory. Use the exact
experiment title from the official lab index when preparing the final
report.
Program 1 --- Discrete Probability Distributions
Focus: Study discrete probability distributions and their
probability behaviour.

Evidence to include: - Distribution name and parameters. - PMF
(probability mass function) or calculated probability values. -
Probability/distribution plots. - Expected versus observed behaviour,
when observed data is used. - A short interpretation of the results.
Program 2 --- Continuous Distributions and Central Limit Theorem (CLT)
Focus: Study continuous probability distributions and sampling
distributions.

Evidence to include: - Distribution name and parameters. - PDF
(probability density function) or probability calculations. - Sample
means and sample sizes. - Sampling-distribution plot. - CLT
interpretation describing how sample means behave as sample size
increases.
Program 3 --- Curve Fitting
Focus: Fit a suitable mathematical curve to observed data.

Evidence to include: - Fitted equation. - Estimated model
parameters. - Observed-versus-fitted plot. - Residual plot or residual
values, if calculated. - Model-fit measures, if calculated. -
Interpretation of how well the fitted curve represents the data.
Program 4 --- Correlation and Regression
Focus: Study relationships between variables and fit a regression
model.

Evidence to include: - Pearson and/or Spearman correlation
coefficient, as performed. - Scatter plot. - Regression equation and
estimated coefficients. - Prediction results, if performed. - Fit
measures such as R-squared or error metrics, if calculated. -
Interpretation; correlation alone does not establish causation.
Program 5 --- Sampling Z-Test and Confidence Intervals
Focus: Apply Z-test methods and calculate confidence intervals,
according to the assigned problem.

Evidence to include: - Sample size and relevant sample statistics. -
Null and alternative hypotheses, where applicable. - Significance
level. - Z statistic and p-value, where calculated. - Confidence
interval and confidence level. - Decision and contextual interpretation.
Program 6 --- Statistical Inference / Assigned Experiment
Use the exact title and method from the assigned notebook or lab manual.
If this program is the t-test and Chi-square experiment, document it as
described under Program 7 below rather than adding methods that were not
performed.
Program 7 --- Student's t-Test and Chi-Square Test (Goodness of Fit)
Focus: Apply one-sample, independent two-sample, and paired t-tests,
along with Chi-square goodness-of-fit and test-of-independence methods.

Evidence to include: - Test type and assumptions. - Null hypothesis
(H₀) and alternative hypothesis (H₁). - Test statistic and degrees of
freedom. - p-value and significance level. - Decision: reject or fail to
reject H₀. - Contextual interpretation of the result. - For the
goodness-of-fit test: observed and expected frequencies. - For the
independence test: contingency table and the variables being tested.

Python/SciPy functions commonly used:
stats.ttest_1samp()
stats.ttest_ind()
stats.ttest_rel()
stats.chisquare()
stats.chi2_contingency()
Program 8 --- Time Series Analysis: Decomposition, Smoothing and ARIMA
Focus: Analyze time-dependent data, identify patterns, smooth
fluctuations, test stationarity, and forecast future observations.

Evidence to include, when performed: - Time-series plot and
description of the data frequency. - Decomposition into trend, seasonal,
and residual components. - Moving-average smoothing results for the
window sizes used. - Exponential-smoothing method and its evaluation
results. - ADF test statistic and p-value, with stationarity
interpretation. - ACF and PACF plots. - ARIMA/SARIMA model order and
fitted model summary. - Forecast plot and forecast horizon. - Forecast
evaluation metrics such as RMSE and MAPE, if calculated. - AIC/BIC
values, if calculated, and a short model discussion.

Notebook-specific details previously identified for this program: 72
monthly observations, 12-month seasonality, and a 12-month forecast.
Confirm these details against the notebook before using them in the
final report.
Open-Ended Laboratory Programs
The lab report template also lists the following open-ended case
studies. Include a case study only if it is assigned and implemented.
OE1 --- Spam Detection
Suggested evidence: - Bayes theorem and conditional probabilities. -
Naive Bayes model, if used. - Confusion matrix. - Precision, recall, and
F1-score.
OE2 --- Manufacturing Quality Control
Suggested evidence: - Distribution analysis. - Pass/fail comparison. -
Hypothesis tests, where applicable. - Quality-related findings and
interpretation.
OE3 --- House Price Prediction
Suggested evidence: - Correlation analysis. - Curve fitting or
regression model. - Regression coefficients. - Model-fit and residual
diagnostics. - Prediction results and evaluation metrics, if calculated.
OE4 --- Student Performance Analysis
Suggested evidence: - Z-test, t-test, or Chi-square test, as
applicable. - Confidence intervals. - Correlation and regression
findings. - Contextual interpretation of student-performance patterns.
OE5 --- Stock Market Analysis
Suggested evidence: - Log-return calculations. - Distribution
analysis. - Stationarity analysis. - ARIMA forecasts, if used. -
Forecast-error measures.
OE6 --- COVID-19 Data Analysis
Suggested evidence: - Bayesian analysis, if performed. - Distribution
fitting. - Hypothesis testing. - Regression analysis. - Time-series
plots and interpretation.
Evidence and Results Checklist
For each experiment, include only evidence relevant to the actual
program.
