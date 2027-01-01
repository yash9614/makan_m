# ML Tracker: 28-Day Roadmap to Industrial and Production-Level Machine Learning with Strong Statistics

An optimized 28-day roadmap for mastering **supervised learning, unsupervised learning and the statistics behind them**, built from three reference repos:

- [yash9614/ml-core-notes](https://github.com/yash9614/ml-core-notes): core ML theory, maths, runnable scripts and ML interview Q&A. Its [notes folder](https://github.com/yash9614/ml-core-notes/tree/main/notes) and [roadmap](https://github.com/yash9614/ml-core-notes/blob/main/ROADMAP.md) set the order of the supervised and unsupervised topics.
- [yash9614/dapz](https://github.com/yash9614/dapz): hands-on Maven Analytics practice. The *Data Science in Python: Unsupervised Learning* course (data prep, clustering, anomaly detection, dimensionality reduction, recommenders and a final segmentation project), the *Data Prep & EDA* course, the *NLP in Python* course (text classification with Naive Bayes and logistic regression, topic modeling), and the Excel-based *Maven ML Demos* workbook with the *Visual Guide to Machine Learning* slides (KNN, Naive Bayes, decision trees, logistic and linear regression, time series, K-means, Apriori, outlier detection).
- [yash9614/st_aats1](https://github.com/yash9614/st_aats1): statistics notes, the [formulas cheatsheet](https://github.com/yash9614/st_aats1/blob/main/formulas_cheatsheet.md), worked examples, statistics interview Q&A rounds and runnable scripts, used to make every modelling decision statistically rigorous.

Each day lists the source files to open, the specific concepts and formulas, hands-on must-dos, and interview questions with answers hidden in toggles so you can test yourself first. The last four days turn notebook ML into production ML: end-to-end architecture, leakage and statistical auditing, MLOps with drift monitoring and serving, and a timed case study with a full mock interview.

Days are numbered **Day 1** to **Day 28** with no calendar dates, so you can start whenever you like and pause without falling behind a schedule.

**Default recommendation: the [Optimized Fast-Track](#optimized-fast-track--priority-path).** The full 28-day track is dense, about 70–100 hours at 2.5–3.5 hours per day. Most learners should follow the fast-track (core days and core must-dos) by default, then apply the production habits to 1–2 portfolio projects (see the [Portfolio Checkpoint](#portfolio-checkpoint-after-day-25)). The full 28-day schedule stays available for deeper study.

## How to use this tracker

**Daily loop (about 2.5–3.5 hours)**

1. **Warm-up (10 min):** redo one must-do or re-derive one formula from the day before without looking.
2. **Study (45–75 min):** read the day's source notes across the three repos. Read the statistics note first when a day has one, because it explains *why* the ML method works.
3. **Must-dos (60–90 min):** run the linked scripts, work the dapz assignment notebooks **before** opening the solutions, and do the production-practice tasks. Keep your work in a local practice folder and never edit the repo files.
4. **Interview questions (20–30 min):** answer each question out loud as if in an interview, then open the answer toggle and compare with the linked Q&A in the repos.
5. **End-of-day check (5 min):** answer the self-check. If you can't, revisit the concepts before moving on. Tick the boxes you finished and update the progress table.

**Legend**

- `- [ ]` not done yet; change it to `- [x]` when done.
- **Repo links** go to files on GitHub (`blob/main`). Clone the repo and work on a local copy.
- **Core** days are on the [Optimized Fast-Track](#optimized-fast-track--priority-path), the default route for most learners. **Stretch** marks optional deep-dives inside a day or an optional day.
- **Concepts** are checkboxes too: tick a concept once you can explain it, write its formula from memory, and name its main failure mode.
- **Interview questions** have the answer hidden in a toggle. Try first, then open the toggle and compare with the linked Q&A in the repos.
- The checkboxes in the [Production ML & Statistics Standards Checklist](#production-ml--statistics-standards-checklist) at the bottom are a reference checklist and are not counted in the progress table.
- Math is written with dollar-sign delimiters so it renders on GitHub.

**What the material covers**

| Repo | Material used | Role in this roadmap |
| --- | --- | --- |
| ml-core-notes | [notes/](https://github.com/yash9614/ml-core-notes/tree/main/notes) (01–20 plus Codebasics takeaways), [docs/](https://github.com/yash9614/ml-core-notes/tree/main/docs) (maths, worked examples, pitfalls, algorithm comparison), [code/](https://github.com/yash9614/ml-core-notes/tree/main/code) scripts 01–22, [interview/](https://github.com/yash9614/ml-core-notes/tree/main/interview) | Core ML theory, derivations, runnable demonstrations, ML interview answers |
| dapz | [unsupervised_learning/](https://github.com/yash9614/dapz/tree/main/unsupervised_learning), [Data Prep & EDA](https://github.com/yash9614/dapz/tree/main/Natural%20Language%20Processing%20in%20Python/Data%2BScience%2Bin%2BPython%2B-%2BData%2BPrep%2B%26%2BEDA), [NLP Course Materials](https://github.com/yash9614/dapz/tree/main/Natural%20Language%20Processing%20in%20Python/Course%20Materials), [Maven_ML_Demos_COMPLETE.xlsx](https://github.com/yash9614/dapz/blob/main/Natural%20Language%20Processing%20in%20Python/Maven_ML_Demos_COMPLETE.xlsx), [Visual Guide to Machine Learning](https://github.com/yash9614/dapz/blob/main/Natural%20Language%20Processing%20in%20Python/Visual%2BGuide%2Bto%2BMachine%2BLearning.pdf) | Hands-on supervised demos, data preparation practice, the full unsupervised workflow and projects |
| st_aats1 | Descriptive, probability, distributions, sampling, inference, testing, A/B, causal, Bayesian, regression, metrics and time series notes, [code/](https://github.com/yash9614/st_aats1/tree/main/code) scripts 01–22, interview rounds | Statistical foundations, assumptions, uncertainty, experiment design, statistical interview answers |

The Excel, Power BI and DAX folders in dapz are not ML material, so this roadmap does not use them (they are covered by the Excel learning repo).

## Pathway to Master Industrial & Production-Level ML (with Strong Statistics)

The pathway follows the stage order of the [ml-core-notes roadmap](https://github.com/yash9614/ml-core-notes/blob/main/ROADMAP.md) and the phase order of the [st_aats1 roadmap](https://github.com/yash9614/st_aats1/blob/main/ROADMAP.md), and slots the dapz practice next to the theory it exercises. Statistics is not a separate block at the start: each statistics topic is placed on the day where the ML method needs it (for example, confidence intervals and the bootstrap sit next to validation, and hypothesis tests sit next to feature selection and A/B testing).

| Phase | Days | Focus | Statistics (st_aats1) | Core ML theory and code (ml-core-notes) | Supervised / unsupervised practice (dapz) | Production habits added |
| --- | --- | --- | --- | --- | --- | --- |
| 1. Statistical foundations and data preparation | 1–4 | ML landscape and problem framing, descriptive statistics and outliers, probability and distributions, data cleaning, EDA and feature preparation | Descriptive statistics, outliers, data types, sampling and missing data, probability, distributions | ML landscape, EDA for features, practical workflow, feature engineering | Data Prep & EDA course (gathering, cleaning, EDA, preparing for modeling), Maven ML Demos data QA and profiling sheets | Data contracts and schema checks, missingness mechanisms, reproducible EDA, leakage-aware feature lists |
| 2. Inference, validation and leakage | 5–6 | Sampling, CLT, bootstrap, confidence intervals, hypothesis tests, train/validation/test splits, cross-validation, leakage, bias–variance | Sampling, bootstrap and CLT, inferential statistics, hypothesis testing, ANOVA, chi-square, nonparametric tests | Sampling, leakage and experiments, overfitting, metrics and validation, bias–variance script | Preparing-for-modeling notebooks (row granularity, dummy variables, scaling) | Leakage-proof `Pipeline` / `ColumnTransformer`, stratified and grouped splits, bootstrap intervals for metrics |
| 3. Supervised learning: regression | 7–9 | Linear regression and gradient descent, inference and diagnostics, regularization and nonlinear models | Regression and correlation, GLM and advanced regression, regression diagnostics | Linear regression, inference and diagnostics, regularization, scripts 01–04 and 17 | Maven ML Demos linear and non-linear regression sheets | Baseline models, residual diagnostics, regularized models inside pipelines, honest holdout RMSE |
| 4. Supervised learning: classification | 10–12 | Logistic regression, Naive Bayes, discriminant analysis, SVM, metrics, thresholds, calibration, imbalance | Model evaluation metrics, Bayesian methods (Naive Bayes) | Logistic regression, Naive Bayes, discriminant analysis, SVM, metrics, class imbalance, calibration | Maven ML Demos KNN, Naive Bayes, decision tree and logistic regression sheets; NLP ML sentiment and text classification | Cost-based thresholds, calibration checks, PR-AUC for rare classes, text pipelines |
| 5. Flexible supervised models | 13–15 | KNN and distances, decision trees and pruning, bagging, random forests, boosting | Stats scripts on KNN, trees and ensembles | KNN, decision trees, ensembles, tree pruning and boosting details | Maven ML Demos KNN and decision tree sheets | Tuning with nested or held-out validation, permutation importance, early stopping, model comparison tables |
| 6. Unsupervised learning | 16–20 | Unsupervised data prep, K-means, hierarchical clustering, DBSCAN, GMMs, PCA and t-SNE, anomaly detection, recommenders, association rules, segmentation project | Clustering and anomaly detection notes, stats PCA and clustering scripts | Clustering, PCA and anomaly detection, model-based clustering and mixed data | Unsupervised Learning course: demo, assignment, project and final-project notebooks; Maven ML Demos K-means, Apriori and outlier sheets | Scaling and preprocessing saved with the model, stability checks, cluster profiling for business decisions, labeling unseen data |
| 7. Experiments, causality, time series and text | 21–23 | A/B testing, causal inference and uplift, time series validation, text features and topic modeling | A/B testing, causal inference, production experimentation, Bayesian intuition, time series | Causal inference and uplift, time series basics | Maven ML Demos autocorrelation, seasonality, smoothing and intervention sheets; NLP topic modeling and transformers | Experiment design and power, guardrail metrics, time-based backtesting, text feature pipelines |
| 8. Production ML, auditing, MLOps and interviews | 25–28 | End-to-end architecture, leakage and statistical audit, MLOps, drift, serving, timed case study, mock interview | Industry readiness checklist, statistics pitfalls, communicating uncertainty | End-to-end projects, production ML and monitoring, case-study and advanced interview Q&A | Unsupervised final project and dapz final projects as portfolio pieces | Reproducible training, experiment tracking, model registry, tests, drift detection, safe rollout and rollback |

Day 24 is the bridge between Phase 7 and Phase 8: feature engineering, feature selection and encoding, where most production leakage and skew bugs start.

**From notebook ML to production ML: the habits this roadmap builds**

- **Leakage-proof preprocessing:** fit imputers, scalers, encoders, feature selection and resampling only on training folds, inside `Pipeline` and `ColumnTransformer` (Days 6, 12, 24, 26).
- **Splits that match production:** stratified splits for imbalance, grouped splits when rows share an entity, time-based splits and backtesting for temporal data (Days 6, 12, 22).
- **Statistical assumptions and hypothesis testing:** check linearity, independence, homoskedasticity, normality of residuals and multicollinearity; choose the right test and correct for multiple comparisons (Days 5, 8, 21, 26).
- **Uncertainty on every metric:** bootstrap confidence intervals for AUC, RMSE or F1, and paired comparisons between models instead of single-number leaderboards (Days 5, 6, 26).
- **Calibration and threshold optimization:** judge probabilities with calibration curves and Brier score, then pick thresholds from business costs (Days 11, 12, 25).
- **Error analysis:** inspect residuals and misclassified rows by segment before changing the model (Days 8, 11, 25).
- **Interpretability:** coefficients and odds ratios, permutation importance, partial dependence and SHAP, with the caveat that importance is not causation (Days 9, 15, 25).
- **Experiment tracking and reproducibility:** fixed seeds, pinned environments, versioned data, logged parameters and metrics, a model registry (Days 25, 27).
- **Drift detection and monitoring:** PSI, KS tests and performance tracking with delayed labels (Day 27).
- **Serving and testing:** serialize preprocessing and model together, validate inputs, test the prediction path, roll out with shadow, canary or A/B and keep a rollback plan (Days 25, 27).

### Optimized Fast-Track / Priority Path

The **fast-track is the default recommendation for most learners**. The full 28-day roadmap is dense (about 70–100 hours at 2.5–3.5 hours per day), so follow the fast-track first, apply the production habits to 1–2 portfolio projects, and come back for the stretch material and the full schedule when you want deeper study.

**Non-negotiable core (22 days):** Days 1, 2, 4, 5, 6, 7, 8, 9, 10, 11, 12, 14, 15, 16, 17, 18, 19, 25, 26, 27, 28, plus Day 21 (experiments) if you interview for product or decision-science roles.

**Core must-dos inside every day:** the must-dos that build a baseline, a leakage-proof pipeline, a correct validation scheme, the right metric and threshold, and a written interpretation. Stretch items are marked **Stretch** in the must-do lists.

**Stretch / deep-dive:**

- Day 3 (probability and distributions in depth): skim the distributions note and do the Bayes base-rate exercise; the rest is stretch.
- Day 13 (KNN): core idea only if short on time; distance variants and KD-trees are stretch.
- Day 20 (recommenders and association rules): stretch unless the role involves recommendations.
- Day 22 (time series) and Day 23 (text and topic modeling): stretch unless the role involves forecasting or NLP.
- Day 24 (feature engineering and selection): core for production work; do at least the leakage and encoding must-dos.
- Derivations in [ML_MATH](https://github.com/yash9614/ml-core-notes/blob/main/docs/ML_MATH.md) beyond the day's key formula are stretch.

**Fast-track order:** 1 → 2 → 4 → 5 → 6 → 7 → 8 → 9 → 10 → 11 → 12 → 14 → 15 → 16 → 17 → 18 → 19 → 21 → 24 → 25 → 26 → 27 → 28.

## Progress

| Day | Phase | Must-dos | Concepts | Interview questions | Notes |
| --- | --- | --- | --- | --- | --- |
| [Day 1](#day-1-ml-landscape-problem-framing-and-data-foundations) | 1 | 0 / 5 | 0 / 6 | 0 / 4 | Core |
| [Day 2](#day-2-descriptive-statistics-distributions-of-features-and-outliers) | 1 | 0 / 5 | 0 / 6 | 0 / 4 | Core |
| [Day 3](#day-3-probability-bayes-and-the-distributions-behind-ml) | 1 | 0 / 5 | 0 / 6 | 0 / 4 | Stretch day |
| [Day 4](#day-4-data-gathering-cleaning-eda-and-preparing-data-for-modeling) | 1 | 0 / 5 | 0 / 6 | 0 / 4 | Core |
| [Day 5](#day-5-sampling-distributions-the-clt-the-bootstrap-and-confidence-intervals) | 2 | 0 / 5 | 0 / 6 | 0 / 4 | Core |
| [Day 6](#day-6-hypothesis-testing-validation-splits-cross-validation-leakage-and-biasvariance) | 2 | 0 / 6 | 0 / 7 | 0 / 5 | Core |
| [Day 7](#day-7-linear-regression-least-squares-and-gradient-descent) | 3 | 0 / 5 | 0 / 6 | 0 / 4 | Core |
| [Day 8](#day-8-regression-inference-assumptions-and-diagnostics) | 3 | 0 / 6 | 0 / 6 | 0 / 4 | Core |
| [Day 9](#day-9-regularization-polynomial-and-spline-regression-robust-and-weighted-regression) | 3 | 0 / 5 | 0 / 7 | 0 / 4 | Core |
| [Day 10](#day-10-logistic-regression-and-generalized-linear-models) | 4 | 0 / 5 | 0 / 7 | 0 / 4 | Core |
| [Day 11](#day-11-classification-metrics-roc-and-pr-curves-thresholds-and-calibration) | 4 | 0 / 7 | 0 / 8 | 0 / 5 | Core |
| [Day 12](#day-12-class-imbalance-naive-bayes-discriminant-analysis-and-svm) | 4 | 0 / 5 | 0 / 7 | 0 / 4 | Core |
| [Day 13](#day-13-k-nearest-neighbors-and-distance-metrics) | 5 | 0 / 5 | 0 / 6 | 0 / 4 | Stretch-friendly |
| [Day 14](#day-14-decision-trees-split-criteria-and-pruning) | 5 | 0 / 6 | 0 / 7 | 0 / 4 | Core |
| [Day 15](#day-15-ensembles-bagging-random-forests-and-boosting) | 5 | 0 / 6 | 0 / 7 | 0 / 5 | Core |
| [Day 16](#day-16-data-preparation-for-unsupervised-learning) | 6 | 0 / 5 | 0 / 7 | 0 / 4 | Core |
| [Day 17](#day-17-k-means-and-hierarchical-clustering) | 6 | 0 / 6 | 0 / 6 | 0 / 4 | Core |
| [Day 18](#day-18-dbscan-gaussian-mixtures-mixed-data-and-the-clustering-project) | 6 | 0 / 5 | 0 / 6 | 0 / 4 | Core |
| [Day 19](#day-19-dimensionality-reduction-pca-and-t-sne) | 6 | 0 / 6 | 0 / 6 | 0 / 4 | Core |
| [Day 20](#day-20-anomaly-detection-recommender-systems-and-association-rules) | 6 | 0 / 5 | 0 / 8 | 0 / 4 | Anomaly core; recommenders stretch |
| [Day 21](#day-21-ab-testing-experiments-causal-inference-and-uplift) | 7 | 0 / 5 | 0 / 8 | 0 / 4 | Core for product roles |
| [Day 22](#day-22-time-series-basics-for-ml-and-forecasting) | 7 | 0 / 5 | 0 / 7 | 0 / 4 | Stretch |
| [Day 23](#day-23-text-features-text-classification-and-topic-modeling) | 7 | 0 / 5 | 0 / 7 | 0 / 4 | Stretch |
| [Day 24](#day-24-feature-engineering-encoding-and-feature-selection-for-production) | 7 → 8 | 0 / 5 | 0 / 7 | 0 / 4 | Core for production |
| [Day 25](#day-25-end-to-end-production-ml-architecture-and-the-unsupervised-final-project) | 8 | 0 / 6 | 0 / 7 | 0 / 4 | Capstone project |
| [Day 26](#day-26-leakage-and-statistical-auditing-of-ml-pipelines) | 8 | 0 / 5 | 0 / 6 | 0 / 4 | Audit |
| [Day 27](#day-27-mlops-drift-detection-monitoring-and-serving) | 8 | 0 / 7 | 0 / 8 | 0 / 5 | MLOps |
| [Day 28](#day-28-timed-ml-and-statistics-case-study-and-full-mock-interview) | 8 | 0 / 5 | 0 / 6 | 0 / 5 | Timed case + mock interview |
| **Total** | 8 phases | **0 / 151** | **0 / 187** | **0 / 117** | |

Must-do, concept and interview question totals count the checkboxes in that day's Must-dos, Specific concepts & formulas, and 🎯 Interview questions sections. Source material lists and end-of-day checks are not counted. Phase numbers refer to the [pathway](#pathway-to-master-industrial--production-level-ml-with-strong-statistics).

---

## Day 1: ML landscape, problem framing and data foundations

**Phase 1 · Statistical foundations and data preparation** · Core

### Day 1 · Source material

- [ml-core-notes: ML landscape](https://github.com/yash9614/ml-core-notes/blob/main/notes/01-ml-landscape.md): supervised, unsupervised and reinforcement settings; instance-based vs model-based; parametric vs non-parametric; batch vs online.
- [ml-core-notes: ML project lifecycle](https://github.com/yash9614/ml-core-notes/blob/main/notes/codebasics/ml-project-lifecycle.md): the 10 stages from requirements to monitoring.
- [ml-core-notes: foundations for ML](https://github.com/yash9614/ml-core-notes/blob/main/docs/book_notes/practical_statistics_for_data_scientists/00-foundations-for-ml.md): why holdout data matters.
- [ml-core-notes: code README](https://github.com/yash9614/ml-core-notes/blob/main/code/README.md): environment setup for the scripts used throughout this roadmap.
- [st_aats1: data types, sampling and missing data](https://github.com/yash9614/st_aats1/blob/main/data_types_sampling_missing_data.md): population vs sample, variable types, NOIR scales, sampling techniques, missing data.
- [st_aats1: roadmap](https://github.com/yash9614/st_aats1/blob/main/ROADMAP.md): the statistics phases this roadmap draws on.
- [dapz: Visual Guide to Machine Learning](https://github.com/yash9614/dapz/blob/main/Natural%20Language%20Processing%20in%20Python/Visual%2BGuide%2Bto%2BMachine%2BLearning.pdf): course outline for the ML landscape, classification, regression and unsupervised sections.
- [dapz: Maven ML Demos workbook (completed)](https://github.com/yash9614/dapz/blob/main/Natural%20Language%20Processing%20in%20Python/Maven_ML_Demos_COMPLETE.xlsx): *Table of Contents* and *Preliminary QA* sheets.

### Day 1 · Specific concepts & formulas

- [ ] **Learning settings:** supervised (labelled target: regression for numeric targets, classification for categorical targets), unsupervised (no target: clustering, dimensionality reduction, anomaly detection, association rules), semi-supervised and reinforcement learning.
- [ ] **Model families:** parametric models (fixed number of parameters, e.g. linear and logistic regression) vs non-parametric models (complexity grows with data, e.g. KNN, trees); instance-based vs model-based learning; batch vs online learning.
- [ ] **Population, sample, parameter, statistic:** a parameter describes the population (e.g. $\mu$), a statistic describes the sample (e.g. $\bar{x}$); ML training sets are samples, so every metric is an estimate with uncertainty.
- [ ] **Variable types and scales:** numerical (continuous, discrete) vs categorical (nominal, ordinal); nominal, ordinal, interval and ratio (NOIR) scales decide which summaries, distances and encodings are valid.
- [ ] **Sampling techniques and bias:** simple random, stratified, cluster and systematic sampling; selection bias, non-response bias and survivorship bias make a sample unrepresentative of the population the model will serve.
- [ ] **Problem framing for production:** translate a business question into a prediction target, prediction unit, prediction time, success metric and baseline before touching data; write down what decision the prediction will drive.

### Day 1 · Must-dos (hands-on production practice)

- [ ] Clone the three repos into a local folder and create a Python environment with [ml-core-notes requirements](https://github.com/yash9614/ml-core-notes/blob/main/code/requirements.txt) and [st_aats1 requirements](https://github.com/yash9614/st_aats1/blob/main/requirements.txt). Run ml-core-notes script 01 once to confirm the setup works.
- [ ] Open the *Preliminary QA* sheet of the Maven ML Demos workbook and list every data-quality issue you can see (missing values coded as 0, dates formatted as text, inconsistent category labels). Write the check you would automate for each.
- [ ] Write a one-page **problem framing** for a churn model: business decision, target definition and time window, prediction unit, available-at-prediction-time features, offline metric, business metric, baseline, and failure costs.
- [ ] For three dapz datasets (for example wholesale clients, employee data and house listings), classify each column by type and NOIR scale, and note which columns are IDs that must not become features.
- [ ] Start a learning log with one entry per day: what you learned, what confused you, and one interview question you could not answer.

### Day 1 · 🎯 Interview questions

- [ ] **What is the difference between supervised and unsupervised learning? Give one example of each.** ([answer in ml-core-notes](https://github.com/yash9614/ml-core-notes/blob/main/interview/codebasics_interview_qa_answers.md#b2-supervised-vs-unsupervised-learning))
  <details><summary>Answer</summary>

  Supervised learning learns a mapping from features to a known target (e.g. predicting house prices or spam vs not spam). Unsupervised learning finds structure in data without a target (e.g. customer segmentation with K-means, or PCA for dimensionality reduction). The practical difference is evaluation: supervised models are scored against held-out labels, while unsupervised results need internal measures (silhouette, reconstruction error) and business judgement.
  </details>
- [ ] **What is the difference between a parameter and a statistic, and why does it matter for ML evaluation?**
  <details><summary>Answer</summary>

  A parameter is a fixed but usually unknown value of the population (population mean $\mu$, true model accuracy). A statistic is computed from a sample (sample mean $\bar{x}$, test-set accuracy). Test metrics are statistics, so they vary from sample to sample; report them with uncertainty (a confidence interval or bootstrap interval) and do not treat a 0.5-point difference between two models as real without checking its variability.
  </details>
- [ ] **What are parametric and non-parametric models?** ([answer in ml-core-notes](https://github.com/yash9614/ml-core-notes/blob/main/interview/interview_qa_2020_pdf.md#p1-what-are-parametric-and-non-parametric-models))
  <details><summary>Answer</summary>

  Parametric models assume a fixed functional form with a fixed number of parameters (linear regression, logistic regression, Naive Bayes); they train fast and are interpretable but can underfit complex patterns. Non-parametric models do not fix the number of parameters in advance (KNN, decision trees, kernel methods); they are flexible but need more data and can overfit.
  </details>
- [ ] **What are the steps of an ML project, from business problem to monitoring?** ([answer in ml-core-notes](https://github.com/yash9614/ml-core-notes/blob/main/interview/codebasics_interview_qa_answers.md#b4-what-are-the-ml-project-steps))
  <details><summary>Answer</summary>

  Frame the problem and success criteria, collect data, prepare and explore the data, engineer features, select and train candidate models, evaluate and fine-tune with proper validation, deploy, then monitor and retrain. In production the loop closes: monitoring feeds back into data collection and retraining.
  </details>

### Day 1 · End-of-day check

Can you classify a new problem as regression, classification or unsupervised, name the variable types in a dataset, and write a problem-framing statement that includes the prediction time and a baseline? If yes, tick the day in the progress table.

---

## Day 2: Descriptive statistics, distributions of features and outliers

**Phase 1 · Statistical foundations and data preparation** · Core

### Day 2 · Source material

- [st_aats1: descriptive statistics and outliers](https://github.com/yash9614/st_aats1/blob/main/descriptive_statistics_outliers.md): central tendency, spread, outliers and robust detection.
- [st_aats1: descriptive statistics extras](https://github.com/yash9614/st_aats1/blob/main/descriptive_statistics_extras.md): five-number summary, histograms, KDE, skewness, covariance and correlation.
- [st_aats1: formulas cheatsheet](https://github.com/yash9614/st_aats1/blob/main/formulas_cheatsheet.md): descriptive formulas in one place.
- [st_aats1: code 01 EDA location and variability](https://github.com/yash9614/st_aats1/blob/main/code/01_eda_location_variability.py) and [code 18 descriptive casebook outliers](https://github.com/yash9614/st_aats1/blob/main/code/18_descriptive_casebook_outliers.py).
- [ml-core-notes: EDA for features](https://github.com/yash9614/ml-core-notes/blob/main/docs/book_notes/practical_statistics_for_data_scientists/01-eda-for-features.md): robust estimates, shape, outliers and feature decisions.
- [ml-core-notes: code 15 EDA for features](https://github.com/yash9614/ml-core-notes/blob/main/code/15_eda_for_features.py).
- [dapz: EDA demo notebook](https://github.com/yash9614/dapz/blob/main/Natural%20Language%20Processing%20in%20Python/Data%2BScience%2Bin%2BPython%2B-%2BData%2BPrep%2B%26%2BEDA/Slide%20and%20Demo%20Notebooks/section06_exploratory_data_analysis_code.ipynb) and [visualizing data assignment](https://github.com/yash9614/dapz/blob/main/Natural%20Language%20Processing%20in%20Python/Data%2BScience%2Bin%2BPython%2B-%2BData%2BPrep%2B%26%2BEDA/Course%20Assignment%20Notebooks/section06_visualizing_data_assignments.ipynb).
- [dapz: Maven ML Demos workbook](https://github.com/yash9614/dapz/blob/main/Natural%20Language%20Processing%20in%20Python/Maven_ML_Demos_COMPLETE.xlsx): *Histograms*, *Normal Distribution*, *Frequency Table* and *Correlation* sheets.

### Day 2 · Specific concepts & formulas

- [ ] **Location:** mean $\bar{x} = \frac{1}{n}\sum_{i=1}^{n} x_i$, median, trimmed mean and weighted mean. The median and trimmed mean resist outliers; the mean does not.
- [ ] **Spread:** sample variance $s^2 = \frac{1}{n-1}\sum_{i=1}^{n}(x_i - \bar{x})^2$ (the $n-1$ corrects bias), standard deviation, IQR $= Q_3 - Q_1$, MAD $= \operatorname{median}(|x_i - \operatorname{median}(x)|)$, and coefficient of variation $CV = s/\bar{x}$.
- [ ] **Outlier rules:** Tukey fences $Q_1 - 1.5\,IQR$ and $Q_3 + 1.5\,IQR$; z-score $|z| > 3$ with $z = (x - \bar{x})/s$; modified z-score $M_i = 0.6745\,(x_i - \tilde{x})/\text{MAD}$ with $|M_i| > 3.5$. Z-scores can be masked by the outliers themselves, so prefer robust rules for skewed data.
- [ ] **Shape:** skewness and kurtosis; right-skewed features (income, prices, counts) often benefit from $\log(1+x)$ or Box-Cox transforms before linear models or distance-based methods.
- [ ] **Relationships:** Pearson correlation $r = \frac{\sum (x_i-\bar{x})(y_i-\bar{y})}{\sqrt{\sum (x_i-\bar{x})^2 \sum (y_i-\bar{y})^2}}$ measures linear association; Spearman correlation uses ranks and captures monotonic association. Correlation is not causation, and $r$ near 0 does not rule out a nonlinear relationship.
- [ ] **Categorical summaries:** frequency tables, contingency tables and mode; watch for rare categories and inconsistent labels that later break encoders.

### Day 2 · Must-dos (hands-on production practice)

- [ ] Run [st_aats1 code 01](https://github.com/yash9614/st_aats1/blob/main/code/01_eda_location_variability.py) and [code 18](https://github.com/yash9614/st_aats1/blob/main/code/18_descriptive_casebook_outliers.py). Record where the mean and median disagree and which outlier rule flags the most points.
- [ ] Run [ml-core-notes code 15](https://github.com/yash9614/ml-core-notes/blob/main/code/15_eda_for_features.py) and write down one correlation trap it demonstrates.
- [ ] Complete the dapz [visualizing data assignment](https://github.com/yash9614/dapz/blob/main/Natural%20Language%20Processing%20in%20Python/Data%2BScience%2Bin%2BPython%2B-%2BData%2BPrep%2B%26%2BEDA/Course%20Assignment%20Notebooks/section06_visualizing_data_assignments.ipynb) (distributions and correlations) before checking the solutions.
- [ ] Write a reusable `profile_numeric(df)` function that returns count, missing rate, mean, median, SD, MAD, IQR, skewness and outlier counts by the IQR and modified z-score rules. This becomes the EDA step of your production checklist.
- [ ] On the dapz wholesale clients data, compare outlier flags from the three rules and decide, with a reason, whether each flagged row is an error or a real high-value client.

### Day 2 · 🎯 Interview questions

- [ ] **When would you use the median instead of the mean?** ([answer in st_aats1](https://github.com/yash9614/st_aats1/blob/main/statistics_interview_answers.md#mean-vs-median))
  <details><summary>Answer</summary>

  Use the median for skewed distributions or data with outliers (income, house prices, latency), because it is not pulled by extreme values. Use the mean when the distribution is roughly symmetric and every value should count, or when totals matter. In ML, the same logic decides between mean and median imputation.
  </details>
- [ ] **Why do we divide by $n-1$ for the sample variance?**
  <details><summary>Answer</summary>

  Deviations are taken from the sample mean, which is fitted to the same data and makes the squared deviations slightly too small. Dividing by $n-1$ (Bessel's correction) makes the sample variance unbiased for the population variance. With large $n$ the difference is negligible.
  </details>
- [ ] **How do you detect and treat outliers?** ([answer in ml-core-notes](https://github.com/yash9614/ml-core-notes/blob/main/interview/interview_qa_2020_pdf.md#p13-how-do-you-treat-outliers))
  <details><summary>Answer</summary>

  Detect with box plots, IQR fences, robust z-scores (MAD) or model-based methods, and check whether each outlier is an error or a real extreme. Treat by correcting errors, removing impossible values, capping (winsorizing), transforming (log), or using robust models and metrics (MAE, Huber loss, trees). Never delete outliers just because they hurt a metric, and fit any capping thresholds on training data only.
  </details>
- [ ] **Does a Pearson correlation of 0 mean two variables are unrelated?**
  <details><summary>Answer</summary>

  No. Pearson correlation measures linear association only. A U-shaped or other nonlinear relationship can have $r \approx 0$. Plot the data, and consider Spearman correlation or mutual information for monotonic or nonlinear relationships.
  </details>

### Day 2 · End-of-day check

Can you compute the IQR fences and modified z-score by hand, explain z-score masking, and choose a location and spread measure for a skewed feature? If yes, tick the day in the progress table.

---

## Day 3: Probability, Bayes and the distributions behind ML

**Phase 1 · Statistical foundations and data preparation** · Stretch day (fast track: Bayes base-rate exercise and the distribution table only)

### Day 3 · Source material

- [st_aats1: probability theory](https://github.com/yash9614/st_aats1/blob/main/probability_theory.md): rules, conditional probability, independence, Bayes.
- [st_aats1: distributions](https://github.com/yash9614/st_aats1/blob/main/distributions.md) and [practical distribution examples](https://github.com/yash9614/st_aats1/blob/main/distributions_practical_examples.md).
- [st_aats1: Bayesian methods](https://github.com/yash9614/st_aats1/blob/main/bayesian_methods.md): Bayes as updating and the rare-event base-rate example.
- [st_aats1: code 02 distributions](https://github.com/yash9614/st_aats1/blob/main/code/02_distributions.py) and [code 13 distributions and transformations](https://github.com/yash9614/st_aats1/blob/main/code/13_distributions_transformations.py).
- [ml-core-notes: statistics interview Q&A, probability, Bayes, MLE and MAP](https://github.com/yash9614/ml-core-notes/blob/main/interview/statistics_interview_qa.md#probability-bayes-mle-and-map).
- [ml-core-notes: ML maths, cost functions](https://github.com/yash9614/ml-core-notes/blob/main/docs/ML_MATH.md#7-cost-functions): losses as negative log-likelihoods.

### Day 3 · Specific concepts & formulas

- [ ] **Probability rules:** $P(A \cup B) = P(A) + P(B) - P(A \cap B)$; conditional probability $P(A \mid B) = P(A \cap B)/P(B)$; independence means $P(A \cap B) = P(A)P(B)$.
- [ ] **Bayes' theorem:** $P(A \mid B) = \frac{P(B \mid A)\,P(A)}{P(B)}$. With a rare event, a high-sensitivity test can still have a low positive predictive value because of the base rate.
- [ ] **Expectation and variance:** $E[X] = \sum x\,p(x)$, $\operatorname{Var}(X) = E[X^2] - (E[X])^2$; expected value underlies expected-cost decisions and loss functions.
- [ ] **Distributions for ML:** Bernoulli and binomial (binary outcomes, logistic regression), Poisson (counts), normal (errors, initialization), log-normal (skewed positive features), exponential (waiting times), beta (probabilities, Bayesian updating).
- [ ] **Normal distribution and z-scores:** $X \sim N(\mu, \sigma^2)$, $z = (x-\mu)/\sigma$; about 68%, 95% and 99.7% of values lie within 1, 2 and 3 SD of the mean.
- [ ] **Likelihood, MLE and MAP:** maximum likelihood chooses parameters that maximize $L(\theta) = \prod_i p(x_i \mid \theta)$; MAP adds a prior, and a Gaussian prior corresponds to L2 regularization while a Laplace prior corresponds to L1.

### Day 3 · Must-dos (hands-on production practice)

- [ ] Run [st_aats1 code 02](https://github.com/yash9614/st_aats1/blob/main/code/02_distributions.py) and make a table of each distribution: support, parameters, mean, variance and an ML use.
- [ ] Solve the rare-event base-rate example in [Bayesian methods](https://github.com/yash9614/st_aats1/blob/main/bayesian_methods.md) by hand, then check it with code. Explain the result in terms of precision for a fraud or disease model.
- [ ] **Stretch:** run [st_aats1 code 13](https://github.com/yash9614/st_aats1/blob/main/code/13_distributions_transformations.py) and compare log, Box-Cox and Yeo-Johnson transforms on a skewed feature.
- [ ] Simulate 10,000 draws from a log-normal distribution, plot a histogram, and show that the log transform makes it roughly normal. Note why this matters for linear models.
- [ ] Write two sentences connecting log loss to maximum likelihood for a Bernoulli target.

### Day 3 · 🎯 Interview questions

- [ ] **State Bayes' theorem and explain the base-rate fallacy.**
  <details><summary>Answer</summary>

  $P(A \mid B) = P(B \mid A)P(A)/P(B)$. The base-rate fallacy is ignoring the prior prevalence $P(A)$. If a disease affects 1% of people and a test has 99% sensitivity and 95% specificity, then of 10,000 people about 99 true positives and 495 false positives are flagged, so a positive result is correct only about 17% of the time. Rare-class models have the same issue: precision depends on prevalence.
  </details>
- [ ] **What is the difference between MLE and MAP?**
  <details><summary>Answer</summary>

  MLE picks the parameters that maximize the likelihood of the observed data. MAP maximizes the posterior, likelihood times prior. With a Gaussian prior, MAP is equivalent to L2 regularization; with a Laplace prior it is equivalent to L1. With a flat prior or lots of data, MAP and MLE agree.
  </details>
- [ ] **When is a Poisson distribution appropriate, and what is overdispersion?**
  <details><summary>Answer</summary>

  Poisson models counts of independent events in a fixed interval, with mean equal to variance ($\lambda$). Overdispersion is when the variance exceeds the mean, often from clustering or unobserved heterogeneity; a negative binomial model handles it.
  </details>
- [ ] **Why is log loss the natural loss for classification?**
  <details><summary>Answer</summary>

  For a Bernoulli target, the negative log-likelihood of the data is $-\sum_i \left[y_i \log p_i + (1-y_i)\log(1-p_i)\right]$, which is exactly log loss (binary cross-entropy). Minimizing it is maximum likelihood estimation and it is a proper scoring rule, so it rewards calibrated probabilities.
  </details>

### Day 3 · End-of-day check

Can you compute a posterior probability for a rare event, match common ML targets to distributions, and explain how priors relate to regularization? If yes, tick the day in the progress table.

---

## Day 4: Data gathering, cleaning, EDA and preparing data for modeling

**Phase 1 · Statistical foundations and data preparation** · Core

### Day 4 · Source material

- [dapz: gathering data demo](https://github.com/yash9614/dapz/blob/main/Natural%20Language%20Processing%20in%20Python/Data%2BScience%2Bin%2BPython%2B-%2BData%2BPrep%2B%26%2BEDA/Slide%20and%20Demo%20Notebooks/section04_gathering_data_code.ipynb): flat files, Excel and SQL sources.
- [dapz: cleaning data demo](https://github.com/yash9614/dapz/blob/main/Natural%20Language%20Processing%20in%20Python/Data%2BScience%2Bin%2BPython%2B-%2BData%2BPrep%2B%26%2BEDA/Slide%20and%20Demo%20Notebooks/section05_cleaning_data_code.ipynb) and [cleaning assignments](https://github.com/yash9614/dapz/blob/main/Natural%20Language%20Processing%20in%20Python/Data%2BScience%2Bin%2BPython%2B-%2BData%2BPrep%2B%26%2BEDA/Course%20Assignment%20Notebooks/section05_assignments.ipynb).
- [dapz: preparing for modeling demo](https://github.com/yash9614/dapz/blob/main/Natural%20Language%20Processing%20in%20Python/Data%2BScience%2Bin%2BPython%2B-%2BData%2BPrep%2B%26%2BEDA/Slide%20and%20Demo%20Notebooks/section08_preparing_for_modeling_code.ipynb) and [assignments](https://github.com/yash9614/dapz/blob/main/Natural%20Language%20Processing%20in%20Python/Data%2BScience%2Bin%2BPython%2B-%2BData%2BPrep%2B%26%2BEDA/Course%20Assignment%20Notebooks/section08_prepping_for_modeling_assignments.ipynb).
- [dapz: Data Prep & EDA final project](https://github.com/yash9614/dapz/blob/main/Natural%20Language%20Processing%20in%20Python/Data%2BScience%2Bin%2BPython%2B-%2BData%2BPrep%2B%26%2BEDA/Course%20Assignment%20Notebooks/section09_final_project.ipynb).
- [ml-core-notes: practical end-to-end ML workflow](https://github.com/yash9614/ml-core-notes/blob/main/notes/practical-workflow.md): missing-value patterns and preprocessing.
- [ml-core-notes: common pitfalls, data and validation](https://github.com/yash9614/ml-core-notes/blob/main/docs/COMMON_PITFALLS.md#data-and-validation).
- [st_aats1: missing data section](https://github.com/yash9614/st_aats1/blob/main/data_types_sampling_missing_data.md#5-missing-data).

### Day 4 · Specific concepts & formulas

- [ ] **Data quality checks:** data types, missing values, inconsistent text and typos, duplicate rows, outliers and impossible values; record row counts before and after every cleaning step.
- [ ] **Missingness mechanisms:** MCAR (missing completely at random), MAR (depends on observed variables) and MNAR (depends on the missing value itself). The mechanism decides whether dropping rows is safe or biases the model.
- [ ] **Imputation:** mean/median/mode, constant or "missing" category, and model-based imputation; add a missing-indicator column when missingness itself is informative; fit imputers on training data only.
- [ ] **Combining tables:** `concat` stacks rows or columns; `merge` joins on keys with inner, left, right and outer joins. Check key uniqueness and row counts after joins to catch duplicated rows.
- [ ] **Preparing columns:** dummy variables for nominal categories, ordinal encoding for ordered categories, datetime components (year, month, weekday), and text-derived columns.
- [ ] **Transforms and scaling:** log transform for right-skewed features; min-max normalization $x' = (x - x_{min})/(x_{max} - x_{min})$ and standardization $z = (x - \mu)/\sigma$. Scaling matters for gradient descent, regularization, KNN, SVM, K-means and PCA; trees do not need it.

### Day 4 · Must-dos (hands-on production practice)

- [ ] Work through the dapz [cleaning assignments](https://github.com/yash9614/dapz/blob/main/Natural%20Language%20Processing%20in%20Python/Data%2BScience%2Bin%2BPython%2B-%2BData%2BPrep%2B%26%2BEDA/Course%20Assignment%20Notebooks/section05_assignments.ipynb) and then the [preparing for modeling assignments](https://github.com/yash9614/dapz/blob/main/Natural%20Language%20Processing%20in%20Python/Data%2BScience%2Bin%2BPython%2B-%2BData%2BPrep%2B%26%2BEDA/Course%20Assignment%20Notebooks/section08_prepping_for_modeling_assignments.ipynb) before opening the solutions.
- [ ] Write a `validate_schema(df, schema)` function that checks required columns, dtypes, allowed category values, value ranges and duplicate keys, and raises an error with a clear message. Save it for the production days.
- [ ] Build a cleaning log for one dapz dataset: each step, rows before, rows after, and the reason.
- [ ] Create a `ColumnTransformer` that median-imputes numeric columns, most-frequent-imputes and one-hot encodes categoricals, and standardizes numeric columns. Fit it on a training split only and transform the test split.
- [ ] **Stretch:** complete the dapz [Data Prep & EDA final project](https://github.com/yash9614/dapz/blob/main/Natural%20Language%20Processing%20in%20Python/Data%2BScience%2Bin%2BPython%2B-%2BData%2BPrep%2B%26%2BEDA/Course%20Assignment%20Notebooks/section09_final_project.ipynb) end to end.

### Day 4 · 🎯 Interview questions

- [ ] **What are the steps in data pre-processing?** ([answer in ml-core-notes](https://github.com/yash9614/ml-core-notes/blob/main/interview/codebasics_interview_qa_answers.md#b5-steps-in-data-pre-processing))
  <details><summary>Answer</summary>

  Collect and inspect the data, fix types, handle missing values, fix inconsistent categories and duplicates, handle outliers, encode categorical variables, scale or transform numeric features, engineer and select features, then split into train and test. In production these steps live in one fitted pipeline so training and serving apply exactly the same transformations.
  </details>
- [ ] **Why is feature scaling important, and for which algorithms?** ([answer in ml-core-notes](https://github.com/yash9614/ml-core-notes/blob/main/interview/codebasics_interview_qa_answers.md#b7-why-is-feature-scaling-important))
  <details><summary>Answer</summary>

  Features on larger scales dominate distances, gradients and penalties. Scaling is important for KNN, K-means, SVM, PCA, regularized linear and logistic regression, and neural networks. Tree-based models split one feature at a time and are scale-invariant.
  </details>
- [ ] **How do you encode nominal vs ordinal categorical variables?** ([answer in ml-core-notes](https://github.com/yash9614/ml-core-notes/blob/main/interview/codebasics_interview_qa_answers.md#i5-encoding-nominal-vs-ordinal-categorical-variables))
  <details><summary>Answer</summary>

  Nominal variables (no order) are usually one-hot encoded; high-cardinality ones may use target, frequency or hashing encodings fitted without leakage. Ordinal variables (a real order, such as low/medium/high) can be mapped to integers that preserve the order. Label-encoding a nominal variable invents an order that linear and distance-based models will misread.
  </details>
- [ ] **A column has more than 30% missing values. What do you do?** ([answer in ml-core-notes](https://github.com/yash9614/ml-core-notes/blob/main/interview/interview_qa_2020_pdf.md#p14-variables-with-more-than-30-missing-values-what-do-you-do))
  <details><summary>Answer</summary>

  There is no fixed cutoff. Investigate why it is missing and whether missingness is informative, check its predictive value and whether it will be available in production. Options: keep it with an indicator and imputation, use a model that handles missing values natively, or drop it if it adds little and is unreliable. Decide using validation, not a rule of thumb alone.
  </details>

### Day 4 · End-of-day check

Can you list the cleaning checks in order, explain MCAR/MAR/MNAR, and build a preprocessing pipeline that is fitted only on training data? If yes, tick the day in the progress table.

---


## Day 5: Sampling distributions, the CLT, the bootstrap and confidence intervals

**Phase 2 · Inference, validation and leakage** · Core

### Day 5 · Source material

- [st_aats1: sampling, bootstrap and CLT](https://github.com/yash9614/st_aats1/blob/main/sampling_bootstrap_clt.md) and [inferential statistics](https://github.com/yash9614/st_aats1/blob/main/inferential_statistics.md).
- [st_aats1: code 03 bootstrap CI and CLT](https://github.com/yash9614/st_aats1/blob/main/code/03_bootstrap_ci_clt.py).
- [st_aats1: confidence interval exercise](https://github.com/yash9614/st_aats1/blob/main/codebasics_confidence_interval_exercise.md).
- [st_aats1: communicating uncertainty](https://github.com/yash9614/st_aats1/blob/main/communicating_uncertainty.md).
- [ml-core-notes: sampling, leakage and experiments](https://github.com/yash9614/ml-core-notes/blob/main/docs/book_notes/practical_statistics_for_data_scientists/02-sampling-leakage-and-experiments.md#the-bootstrap).
- [ml-core-notes: code 14 bias–variance and resampling](https://github.com/yash9614/ml-core-notes/blob/main/code/14_bias_variance_and_resampling.py): bootstrap CI for AUC.
- [ml-core-notes: statistics interview Q&A, sampling and confidence intervals](https://github.com/yash9614/ml-core-notes/blob/main/interview/statistics_interview_qa.md#sampling-estimation-and-confidence-intervals).

### Day 5 · Specific concepts & formulas

- [ ] **Sampling distribution and standard error:** the SD of a statistic across repeated samples. For the mean, $SE = \sigma/\sqrt{n}$ (use $s/\sqrt{n}$); for a proportion, $SE = \sqrt{\hat{p}(1-\hat{p})/n}$.
- [ ] **Central limit theorem:** for large enough $n$, the sampling distribution of the sample mean is approximately normal regardless of the population shape, which justifies many intervals and tests. It does not say the data itself becomes normal.
- [ ] **Confidence interval for a mean:** $\bar{x} \pm t_{n-1,\,1-\alpha/2}\,\frac{s}{\sqrt{n}}$ (use $z$ when $\sigma$ is known or $n$ is large). A 95% CI means the procedure covers the true value in 95% of repeated samples, not that there is a 95% probability the fixed parameter lies in this interval.
- [ ] **Bootstrap:** resample $n$ rows with replacement many times (e.g. 1,000+), recompute the statistic, and use the percentiles of the bootstrap distribution as the interval. Works for medians, AUC, F1 and other statistics without formulas.
- [ ] **Sample size:** halving the standard error needs four times the data, because $SE \propto 1/\sqrt{n}$.
- [ ] **Uncertainty for model metrics:** report test metrics with bootstrap intervals; compare models with paired bootstrap differences on the same test rows.

### Day 5 · Must-dos (hands-on production practice)

- [ ] Run [st_aats1 code 03](https://github.com/yash9614/st_aats1/blob/main/code/03_bootstrap_ci_clt.py). Compare the formula SE with the bootstrap SE, and check the coverage of percentile and BCa intervals.
- [ ] Simulate the CLT: draw samples of size 5, 30 and 100 from an exponential distribution and plot the distribution of sample means.
- [ ] Write `bootstrap_metric_ci(y_true, y_pred, metric, n_boot=1000)` that returns the metric and a 95% percentile interval. Use it on any classifier you trained earlier or on a quick logistic regression.
- [ ] Complete the [confidence interval exercise](https://github.com/yash9614/st_aats1/blob/main/codebasics_confidence_interval_exercise.md).
- [ ] Write one sentence a stakeholder would understand that correctly explains a 95% confidence interval for a model's AUC.

### Day 5 · 🎯 Interview questions

- [ ] **Explain the central limit theorem and why it matters.** ([answer in st_aats1](https://github.com/yash9614/st_aats1/blob/main/statistics_interview_answers.md#central-limit-theorem))
  <details><summary>Answer</summary>

  As the sample size grows, the distribution of the sample mean approaches a normal distribution with mean $\mu$ and SD $\sigma/\sqrt{n}$, even if the population is not normal. It lets us build confidence intervals and z/t tests for means and proportions, and it explains why averaging reduces noise at the rate $1/\sqrt{n}$.
  </details>
- [ ] **What is the bootstrap and when would you use it in ML?**
  <details><summary>Answer</summary>

  The bootstrap repeatedly samples the observed data with replacement and recomputes a statistic to approximate its sampling distribution. In ML it gives confidence intervals for metrics such as AUC or RMSE without analytic formulas, compares models with paired differences, and underlies bagging.
  </details>
- [ ] **How do you interpret a 95% confidence interval?** ([answer in st_aats1](https://github.com/yash9614/st_aats1/blob/main/statistics_interview_answers.md#margin-of-error--sample-size))
  <details><summary>Answer</summary>

  If we repeated the sampling and interval construction many times, about 95% of the intervals would contain the true parameter. It is a statement about the procedure. The margin of error shrinks with $\sqrt{n}$, so quadrupling the sample halves it.
  </details>
- [ ] **Why report a confidence interval with a test-set metric?**
  <details><summary>Answer</summary>

  A test metric is an estimate from a finite sample. The interval shows how much it could vary, prevents over-interpreting small differences between models, and tells stakeholders how reliable the reported performance is.
  </details>

### Day 5 · End-of-day check

Can you compute a standard error, explain the CLT correctly, and bootstrap a confidence interval for a model metric? If yes, tick the day in the progress table.

---

## Day 6: Hypothesis testing, validation splits, cross-validation, leakage and bias–variance

**Phase 2 · Inference, validation and leakage** · Core

### Day 6 · Source material

- [st_aats1: hypothesis testing worked examples](https://github.com/yash9614/st_aats1/blob/main/hypothesis_testing_worked_examples.md), [ANOVA, chi-square and nonparametric tests](https://github.com/yash9614/st_aats1/blob/main/anova_chi_square_nonparametric.md) and [which test or method](https://github.com/yash9614/st_aats1/blob/main/which_test_or_method.md).
- [st_aats1: code 04 permutation test](https://github.com/yash9614/st_aats1/blob/main/code/04_permutation_test.py), [code 05 ANOVA, chi-square and multiple testing](https://github.com/yash9614/st_aats1/blob/main/code/05_anova_chisquare_multiple_testing.py) and [code 14 model evaluation, CV and regularization](https://github.com/yash9614/st_aats1/blob/main/code/14_model_evaluation_cv_regularization.py).
- [ml-core-notes: metrics and validation](https://github.com/yash9614/ml-core-notes/blob/main/notes/12-metrics-and-validation.md) and [overfitting and underfitting](https://github.com/yash9614/ml-core-notes/blob/main/notes/overfitting-underfitting.md).
- [ml-core-notes: sampling, leakage and experiments](https://github.com/yash9614/ml-core-notes/blob/main/docs/book_notes/practical_statistics_for_data_scientists/02-sampling-leakage-and-experiments.md#data-leakage).
- [ml-core-notes: code 16 sampling, leakage and experiments](https://github.com/yash9614/ml-core-notes/blob/main/code/16_sampling_leakage_experiments.py).
- [ml-core-notes: ML maths, bias–variance and resampling](https://github.com/yash9614/ml-core-notes/blob/main/docs/ML_MATH.md#18-biasvariance-decomposition).
- [st_aats1: statistics pitfalls, sampling and ML](https://github.com/yash9614/st_aats1/blob/main/statistics_pitfalls.md#classification-and-machine-learning).

### Day 6 · Specific concepts & formulas

- [ ] **Hypothesis testing:** null $H_0$ and alternative $H_1$; the p-value is the probability, if $H_0$ is true, of a result at least as extreme as observed. Type I error $\alpha$ (false positive), Type II error $\beta$ (false negative), power $= 1-\beta$. A p-value is not the probability that $H_0$ is true.
- [ ] **Choosing a test:** z or t tests for means, Welch's t test when variances differ, paired t test for paired data, chi-square for categorical association, ANOVA for 3+ group means, Mann–Whitney or Wilcoxon when assumptions fail, permutation tests when distributions are awkward.
- [ ] **Multiple testing:** testing many hypotheses inflates false positives; Bonferroni controls the family-wise error rate ($\alpha/m$), Benjamini–Hochberg controls the false discovery rate. Trying many models or features is a form of multiple testing.
- [ ] **Train / validation / test:** train fits parameters, validation (or CV) selects models and hyperparameters, test is touched once for the final unbiased estimate. Typical splits are 60% / 20% / 20% or 80% / 20% with CV inside training.
- [ ] **Cross-validation:** k-fold, stratified k-fold for classification (keeps class proportions), grouped k-fold when rows share an entity (same customer or patient), time-series split for temporal data. Preprocessing must be fitted inside each fold.
- [ ] **Data leakage:** target leakage (features computed from or after the outcome), train-test contamination (scaling, imputation, feature selection or resampling before splitting), temporal leakage and duplicate rows across splits.
- [ ] **Bias–variance decomposition:** $E[(y - \hat{f}(x))^2] = \operatorname{Bias}[\hat{f}(x)]^2 + \operatorname{Var}[\hat{f}(x)] + \sigma^2$. High bias gives underfitting; high variance gives overfitting.

### Day 6 · Must-dos (hands-on production practice)

- [ ] Run [ml-core-notes code 16](https://github.com/yash9614/ml-core-notes/blob/main/code/16_sampling_leakage_experiments.py) and write down how much the leaky feature-selection setup inflates the CV score.
- [ ] Run [st_aats1 code 14](https://github.com/yash9614/st_aats1/blob/main/code/14_model_evaluation_cv_regularization.py) and compare KFold, StratifiedKFold, TimeSeriesSplit and LOOCV.
- [ ] Build a leaky vs correct comparison: select the top-k features by correlation with the target on all data, then repeat with selection inside a `Pipeline` and CV. Record both scores.
- [ ] Create a grouped dataset (repeat rows per customer by sampling with replacement within groups, or use an ID column) and compare random KFold with GroupKFold scores.
- [ ] Run [st_aats1 code 05](https://github.com/yash9614/st_aats1/blob/main/code/05_anova_chisquare_multiple_testing.py) and note how many "significant" results survive Bonferroni, Holm and BH correction.
- [ ] Plot learning curves (training and validation score vs training size) for a high-variance model and diagnose bias vs variance.

### Day 6 · 🎯 Interview questions

- [ ] **What is data leakage? Give examples.**
  <details><summary>Answer</summary>

  Leakage is when information that would not be available at prediction time, or from the evaluation data, influences training. Examples: a feature recorded after the outcome (e.g. "cancellation reason" for churn), scaling or feature selection done before splitting, oversampling before the split, the same customer in train and test, or future data in time-series features. It produces optimistic validation scores and poor production performance.
  </details>
- [ ] **Why use stratified k-fold on small, imbalanced data?** ([answer in ml-core-notes](https://github.com/yash9614/ml-core-notes/blob/main/interview/codebasics_interview_qa_answers.md#a3-standard-k-fold-on-small-imbalanced-data))
  <details><summary>Answer</summary>

  Plain k-fold can create folds with very few or no minority-class examples, making fold scores unstable or undefined for metrics like recall. Stratified k-fold keeps the class proportions in each fold, giving more reliable estimates.
  </details>
- [ ] **Explain the bias–variance trade-off.** ([answer in ml-core-notes](https://github.com/yash9614/ml-core-notes/blob/main/interview/codebasics_interview_qa_answers.md#i7-bias-and-variance-underfitting-and-overfitting))
  <details><summary>Answer</summary>

  Expected prediction error splits into bias squared, variance and irreducible noise. Simple models have high bias and low variance (underfitting); complex models have low bias and high variance (overfitting). Choose complexity with validation curves, regularization, more data or ensembles.
  </details>
- [ ] **What is a p-value, and what is the difference between Type I and Type II errors?** ([answer in st_aats1](https://github.com/yash9614/st_aats1/blob/main/statistics_interview_answers.md#p-value))
  <details><summary>Answer</summary>

  A p-value is the probability of observing data at least as extreme as the result if the null hypothesis is true. A Type I error rejects a true null (false positive, rate $\alpha$); a Type II error fails to reject a false null (false negative, rate $\beta$). Power $1-\beta$ grows with sample size and effect size.
  </details>
- [ ] **What is the difference between a validation set and a test set?** ([answer in ml-core-notes](https://github.com/yash9614/ml-core-notes/blob/main/interview/interview_qa_2020_pdf.md#p38-what-is-the-difference-between-a-validation-set-and-a-test-set))
  <details><summary>Answer</summary>

  The validation set (or CV) is used repeatedly to choose models and tune hyperparameters. The test set is held out and used once at the end to estimate generalization. Tuning on the test set makes its score optimistic.
  </details>

### Day 6 · End-of-day check

Can you pick the right CV scheme for imbalanced, grouped and temporal data, demonstrate a leakage bug and its fix, and explain p-values and error types correctly? If yes, tick the day in the progress table.

---

## Day 7: Linear regression, least squares and gradient descent

**Phase 3 · Supervised learning: regression** · Core

### Day 7 · Source material

- [ml-core-notes: linear regression](https://github.com/yash9614/ml-core-notes/blob/main/notes/02-linear-regression.md) and [Codebasics regression takeaways](https://github.com/yash9614/ml-core-notes/blob/main/notes/codebasics/supervised-regression-takeaways.md).
- [ml-core-notes: regression and prediction (book ch. 4)](https://github.com/yash9614/ml-core-notes/blob/main/docs/book_notes/practical_statistics_for_data_scientists/ch4-regression-and-prediction.md).
- [ml-core-notes: ML maths, least squares and gradient descent](https://github.com/yash9614/ml-core-notes/blob/main/docs/ML_MATH.md#2-least-squares-and-the-normal-equation).
- [ml-core-notes: linear regression assignment notebook](https://github.com/yash9614/ml-core-notes/blob/main/notes/02-linear-regression/regression_ex1.ipynb).
- [st_aats1: regression and correlation](https://github.com/yash9614/st_aats1/blob/main/regression_correlation.md).
- [st_aats1: code 16 OLS, gradient descent and PCA maths](https://github.com/yash9614/st_aats1/blob/main/code/16_ols_gradient_descent_pca_math.py).
- [dapz: Maven ML Demos workbook](https://github.com/yash9614/dapz/blob/main/Natural%20Language%20Processing%20in%20Python/Maven_ML_Demos_COMPLETE.xlsx): *Univariate Linear Regression* sheet (slope, intercept, squared error).

### Day 7 · Specific concepts & formulas

- [ ] **Model:** $y = \beta_0 + \beta_1 x_1 + \dots + \beta_p x_p + \varepsilon$; in matrix form $\hat{\beta} = (X^\top X)^{-1} X^\top y$ (normal equation), which needs $X^\top X$ to be invertible.
- [ ] **Least squares objective:** minimize $\text{RSS} = \sum_{i=1}^{n}(y_i - \hat{y}_i)^2$. Squared error corresponds to Gaussian errors and is sensitive to outliers.
- [ ] **Gradient descent:** $\beta \leftarrow \beta - \eta \nabla_\beta J(\beta)$, with MSE gradient $\nabla_\beta J = \frac{2}{n} X^\top (X\beta - y)$. Batch, stochastic and mini-batch variants; too large a learning rate diverges, too small converges slowly.
- [ ] **Regression metrics:** $\text{MAE} = \frac{1}{n}\sum |y_i - \hat{y}_i|$, $\text{RMSE} = \sqrt{\frac{1}{n}\sum (y_i - \hat{y}_i)^2}$, $R^2 = 1 - \frac{SS_{res}}{SS_{tot}}$, adjusted $R^2 = 1 - (1-R^2)\frac{n-1}{n-p-1}$.
- [ ] **Baseline:** always compare against predicting the training mean (or median); a model that cannot beat it is not useful.
- [ ] **Correlation vs regression slope:** $\hat{\beta}_1 = r\,\frac{s_y}{s_x}$ in simple regression.

### Day 7 · Must-dos (hands-on production practice)

- [ ] Run [st_aats1 code 16](https://github.com/yash9614/st_aats1/blob/main/code/16_ols_gradient_descent_pca_math.py) and confirm the closed form, matrix form and gradient descent give the same coefficients.
- [ ] Implement linear regression with gradient descent in NumPy; plot the loss vs iterations for three learning rates.
- [ ] Work the *Univariate Linear Regression* sheet logic: compute slope, intercept and sum of squared errors by hand for a few points, then check with `LinearRegression`.
- [ ] Train a baseline (mean predictor) and a linear regression on a regression dataset, and report MAE, RMSE and $R^2$ on a held-out test set with bootstrap intervals. Build the linear regression as a `sklearn.pipeline.Pipeline` of a `ColumnTransformer` (median imputation + `StandardScaler` for numeric columns, most-frequent imputation + `OneHotEncoder(handle_unknown="ignore")` for categoricals) followed by `LinearRegression`, split train/test first, and call `fit` only on the training split (never on the full data).
- [ ] Complete the [regression exercise notebook](https://github.com/yash9614/ml-core-notes/blob/main/notes/02-linear-regression/regression_ex1.ipynb).

### Day 7 · 🎯 Interview questions

- [ ] **How is the best-fit line found in linear regression, and how does gradient descent do it?** ([answer in ml-core-notes](https://github.com/yash9614/ml-core-notes/blob/main/interview/codebasics_interview_qa_answers.md#i3-best-fit-line-in-linear-regression-with-gradient-descent))
  <details><summary>Answer</summary>

  Ordinary least squares minimizes the sum of squared residuals. It has a closed form, the normal equation $\hat{\beta} = (X^\top X)^{-1}X^\top y$. Gradient descent starts from initial coefficients and repeatedly moves them against the gradient of the loss, scaled by the learning rate. It is preferred when $p$ is large or $X^\top X$ is expensive to invert.
  </details>
- [ ] **Why is MSE often preferred over MAE, and when is MAE better?** ([answer in ml-core-notes](https://github.com/yash9614/ml-core-notes/blob/main/interview/codebasics_interview_qa_answers.md#i4-why-is-mse-preferred-over-mae-in-linear-regression))
  <details><summary>Answer</summary>

  MSE is smooth and differentiable everywhere, has a closed-form solution, and corresponds to Gaussian errors. It penalizes large errors heavily, so it is sensitive to outliers. MAE is robust to outliers and is in the target's units; use it or Huber loss when outliers should not dominate.
  </details>
- [ ] **What does $R^2$ tell you, and what does it not tell you?**
  <details><summary>Answer</summary>

  $R^2$ is the fraction of target variance explained compared with predicting the mean. It does not show whether assumptions hold, whether the model is biased in parts of the range, or whether predictions are accurate in absolute units. It never decreases when predictors are added, so use adjusted $R^2$ or validation error for model comparison.
  </details>
- [ ] **What is a learning rate, and what happens if it is wrong?** ([answer in ml-core-notes](https://github.com/yash9614/ml-core-notes/blob/main/interview/interview_qa_2020_pdf.md#p48-what-is-a-learning-rate-and-what-happens-if-it-is-wrong-gradient-descent-convergence))
  <details><summary>Answer</summary>

  The learning rate scales each gradient step. Too large and the loss oscillates or diverges; too small and training is very slow or stalls before the minimum. Feature scaling makes gradient descent converge faster and more reliably.
  </details>

### Day 7 · End-of-day check

Can you write the normal equation and the gradient descent update, implement gradient descent, and compare a model against a mean baseline with MAE, RMSE and $R^2$? If yes, tick the day in the progress table.

---

## Day 8: Regression inference, assumptions and diagnostics

**Phase 3 · Supervised learning: regression** · Core

### Day 8 · Source material

- [ml-core-notes: regression inference and diagnostics](https://github.com/yash9614/ml-core-notes/blob/main/notes/14-regression-inference-and-diagnostics.md).
- [ml-core-notes: code 01 linear regression inference](https://github.com/yash9614/ml-core-notes/blob/main/code/01_linear_regression_inference.py) and [code 02 regression diagnostics](https://github.com/yash9614/ml-core-notes/blob/main/code/02_regression_diagnostics.py).
- [ml-core-notes: ML maths, inference and diagnostics](https://github.com/yash9614/ml-core-notes/blob/main/docs/ML_MATH.md#4-regression-diagnostics-leverage-influence-vif).
- [st_aats1: regression and correlation](https://github.com/yash9614/st_aats1/blob/main/regression_correlation.md) and [code 07 regression diagnostics](https://github.com/yash9614/st_aats1/blob/main/code/07_regression_diagnostics.py).
- [st_aats1: interview Q&A industry round, regression and assumptions](https://github.com/yash9614/st_aats1/blob/main/interview_qa_industry_round10.md#regression--assumptions).
- [dapz: Maven ML Demos workbook](https://github.com/yash9614/dapz/blob/main/Natural%20Language%20Processing%20in%20Python/Maven_ML_Demos_COMPLETE.xlsx): *Non-Linear Regression* sheet (regression summary output with t, p-values and confidence intervals).

### Day 8 · Specific concepts & formulas

- [ ] **Explain vs predict:** inference cares about unbiased coefficients and their uncertainty; prediction cares about out-of-sample error. A variable can be useful for prediction but misleading as an explanation.
- [ ] **Coefficient inference:** $t = \hat{\beta}_j / SE(\hat{\beta}_j)$; CI $\hat{\beta}_j \pm t_{n-p-1,\,1-\alpha/2}\,SE(\hat{\beta}_j)$. Confidence intervals are for the mean response; prediction intervals are wider because they include individual noise.
- [ ] **LINE assumptions:** linearity, independence of errors, normality of errors (for small-sample inference), equal variance (homoskedasticity). Check with residual vs fitted plots, QQ-plots, Durbin–Watson and Breusch–Pagan.
- [ ] **Multicollinearity:** $\text{VIF}_j = 1/(1 - R_j^2)$; VIF above 5–10 signals unstable coefficients. It hurts interpretation more than prediction.
- [ ] **Leverage and influence:** leverage $h_{ii}$ from the hat matrix $H = X(X^\top X)^{-1}X^\top$; Cook's distance $D_i = \frac{e_i^2}{p\,\hat{\sigma}^2}\frac{h_{ii}}{(1-h_{ii})^2}$ flags points that change the fit.
- [ ] **Factor variables and confounding:** categorical predictors use dummy coding with a reference level; omitted confounders bias coefficients; interactions let effects depend on another variable.

### Day 8 · Must-dos (hands-on production practice)

- [ ] Run [ml-core-notes code 01](https://github.com/yash9614/ml-core-notes/blob/main/code/01_linear_regression_inference.py) and explain the difference between the confidence and prediction intervals it prints.
- [ ] Run [ml-core-notes code 02](https://github.com/yash9614/ml-core-notes/blob/main/code/02_regression_diagnostics.py) and [st_aats1 code 07](https://github.com/yash9614/st_aats1/blob/main/code/07_regression_diagnostics.py). List each diagnostic, the assumption it checks and what you would do if it fails.
- [ ] Fit a statsmodels OLS model on a regression dataset, produce residual vs fitted, QQ and scale-location plots, compute VIF, and write a short diagnostics report.
- [ ] Do an error analysis: find the 10 largest absolute residuals and look for a common segment or pattern.
- [ ] **Pipeline practice:** build a `Pipeline` of a `ColumnTransformer` (median imputation + `StandardScaler` for numeric columns, most-frequent imputation + `OneHotEncoder(handle_unknown="ignore")` for categoricals) followed by a regression model, fit it on the training split only, and use `cross_val_score` so preprocessing is refitted inside each fold. Compare its CV RMSE with the same steps done manually on the full data, and explain any difference.
- [ ] **Stretch:** add an interaction term and compare coefficients and validation RMSE with and without it.

### Day 8 · 🎯 Interview questions

- [ ] **What are the assumptions of linear regression?**
  <details><summary>Answer</summary>

  Linearity between predictors and the mean response, independent errors, constant error variance (homoskedasticity), and, for exact small-sample inference, normally distributed errors. Predictors should not be perfectly collinear. Check residuals vs fitted values, QQ-plots and VIF.
  </details>
- [ ] **Two independent variables are highly correlated. What happens and what do you do?** ([answer in ml-core-notes](https://github.com/yash9614/ml-core-notes/blob/main/interview/codebasics_interview_qa_answers.md#i6-two-independent-variables-are-highly-correlated))
  <details><summary>Answer</summary>

  Multicollinearity inflates coefficient standard errors, so coefficients become unstable and hard to interpret, although predictions can still be good. Detect it with correlation matrices and VIF. Remedies: drop or combine one variable, use ridge or elastic net, or use PCA, depending on whether interpretation or prediction is the goal.
  </details>
- [ ] **What is the difference between a confidence interval and a prediction interval in regression?**
  <details><summary>Answer</summary>

  A confidence interval estimates the mean response at given predictor values. A prediction interval estimates where a new individual observation will fall, so it adds the residual variance and is always wider.
  </details>
- [ ] **What is heteroskedasticity and how do you handle it?**
  <details><summary>Answer</summary>

  Heteroskedasticity means the error variance changes with the fitted values or predictors, seen as a funnel shape in residual plots and tested with Breusch–Pagan. Coefficients stay unbiased, but standard errors, p-values and intervals are wrong. Use robust (HC) standard errors, transform the target (e.g. log), or use weighted least squares.
  </details>

### Day 8 · End-of-day check

Can you check the LINE assumptions with plots and tests, compute and interpret VIF, and explain leverage and Cook's distance? If yes, tick the day in the progress table.

---

## Day 9: Regularization, polynomial and spline regression, robust and weighted regression

**Phase 3 · Supervised learning: regression** · Core

### Day 9 · Source material

- [ml-core-notes: regularization](https://github.com/yash9614/ml-core-notes/blob/main/notes/03-regularization.md) and [regularization notebook](https://github.com/yash9614/ml-core-notes/blob/main/notes/03-regularization/l1_l2_regularization.ipynb).
- [ml-core-notes: code 03 model selection and CV](https://github.com/yash9614/ml-core-notes/blob/main/code/03_model_selection_cv.py), [code 04 nonlinear regression](https://github.com/yash9614/ml-core-notes/blob/main/code/04_nonlinear_regression.py) and [code 17 weighted, robust and factor regression](https://github.com/yash9614/ml-core-notes/blob/main/code/17_weighted_robust_factor_regression.py).
- [ml-core-notes: ML maths, regularization](https://github.com/yash9614/ml-core-notes/blob/main/docs/ML_MATH.md#9-regularization-l2-l1-elastic-net).
- [st_aats1: GLM and advanced regression](https://github.com/yash9614/st_aats1/blob/main/glm_and_advanced_regression.md).
- [ml-core-notes: worked examples, ridge shrinkage](https://github.com/yash9614/ml-core-notes/blob/main/docs/WORKED_EXAMPLES.md#11-ridge-shrinkage).
- [dapz: Maven ML Demos workbook](https://github.com/yash9614/dapz/blob/main/Natural%20Language%20Processing%20in%20Python/Maven_ML_Demos_COMPLETE.xlsx): *Non-Linear Regression* sheet.

### Day 9 · Specific concepts & formulas

- [ ] **Ridge (L2):** $\min_\beta \; \text{RSS} + \lambda \sum_{j=1}^{p} \beta_j^2$. Shrinks coefficients towards zero but not exactly to zero; handles correlated predictors; needs scaled features.
- [ ] **Lasso (L1):** $\min_\beta \; \text{RSS} + \lambda \sum_{j=1}^{p} |\beta_j|$. Can set coefficients exactly to zero, so it performs feature selection; with correlated predictors it tends to keep one.
- [ ] **Elastic net:** $\lambda \left( \alpha \sum |\beta_j| + \frac{1-\alpha}{2}\sum \beta_j^2 \right)$, mixing selection and grouping.
- [ ] **Choosing $\lambda$:** cross-validation (`RidgeCV`, `LassoCV`); larger $\lambda$ means more bias and less variance. Do not penalize the intercept.
- [ ] **Polynomial and spline regression:** polynomial terms model curvature but oscillate and extrapolate badly; splines are piecewise polynomials joined at knots and are more stable.
- [ ] **Model selection criteria:** $\text{AIC} = 2k - 2\ln \hat{L}$ and $\text{BIC} = k\ln n - 2\ln \hat{L}$; BIC penalizes complexity more for large $n$.
- [ ] **Robust and weighted regression:** Huber regression downweights large residuals; weighted least squares minimizes $\sum_i w_i (y_i - \hat{y}_i)^2$ when observations have different variance or importance.

### Day 9 · Must-dos (hands-on production practice)

- [ ] Run [ml-core-notes code 03](https://github.com/yash9614/ml-core-notes/blob/main/code/03_model_selection_cv.py) and record the chosen $\lambda$ and which lasso coefficients became zero.
- [ ] Run [code 04](https://github.com/yash9614/ml-core-notes/blob/main/code/04_nonlinear_regression.py) and describe the extrapolation failure of high-degree polynomials.
- [ ] Build a `sklearn.pipeline.Pipeline` of a `ColumnTransformer` (median imputation + `StandardScaler` for numeric columns, most-frequent imputation + `OneHotEncoder(handle_unknown="ignore")` for categoricals) followed by `Ridge`/`Lasso`/`ElasticNet`, fit it on the training split only (no manual fit on full data), tune $\lambda$ with CV inside training, and compare test RMSE with plain linear regression and the mean baseline.
- [ ] Plot coefficient paths against $\lambda$ for ridge and lasso.
- [ ] **Stretch:** run [code 17](https://github.com/yash9614/ml-core-notes/blob/main/code/17_weighted_robust_factor_regression.py) and compare OLS, Huber and WLS coefficients on data with outliers.

### Day 9 · 🎯 Interview questions

- [ ] **What is regularisation, and what is the difference between L1 and L2?** ([answer in ml-core-notes](https://github.com/yash9614/ml-core-notes/blob/main/interview/codebasics_interview_qa_answers.md#b9-l1-vs-l2-regularisation))
  <details><summary>Answer</summary>

  Regularisation adds a penalty on coefficient size to reduce overfitting. L2 (ridge) penalizes squared coefficients and shrinks them smoothly; L1 (lasso) penalizes absolute values and can set some coefficients exactly to zero, acting as feature selection. Both need standardized features so the penalty treats them fairly.
  </details>
- [ ] **When is ridge preferable to lasso?** ([answer in ml-core-notes](https://github.com/yash9614/ml-core-notes/blob/main/interview/interview_qa_2020_pdf.md#p17-when-is-ridge-preferable-to-lasso))
  <details><summary>Answer</summary>

  Ridge is preferable when most predictors carry some signal and many are correlated, because it shares weight among them and is stable. Lasso is preferable when you believe only a few predictors matter and want a sparse, interpretable model. Elastic net is a compromise.
  </details>
- [ ] **What is the difference between regularisation and normalisation?** ([answer in ml-core-notes](https://github.com/yash9614/ml-core-notes/blob/main/interview/interview_qa_2020_pdf.md#p18-what-is-the-difference-between-regularisation-and-normalisation))
  <details><summary>Answer</summary>

  Normalisation rescales feature values (e.g. to 0–1). Regularisation changes the training objective by penalizing model complexity. They are often used together because penalties depend on feature scale.
  </details>
- [ ] **Why can a high-degree polynomial be dangerous?**
  <details><summary>Answer</summary>

  It can fit training noise (high variance) and behaves wildly outside the training range, so extrapolation is unreliable. Splines, regularization or tree-based models are usually safer for nonlinear relationships.
  </details>

### Day 9 · End-of-day check

Can you write the ridge and lasso objectives, explain why lasso selects features, and tune $\lambda$ with cross-validation inside a pipeline? If yes, tick the day in the progress table.

---


## Day 10: Logistic regression and generalized linear models

**Phase 4 · Supervised learning: classification** · Core

### Day 10 · Source material

- [ml-core-notes: logistic regression](https://github.com/yash9614/ml-core-notes/blob/main/notes/04-logistic-regression.md) and [logistic assignment notebook](https://github.com/yash9614/ml-core-notes/blob/main/notes/04-logistic-regression/logistic_assignment.ipynb).
- [ml-core-notes: classification (book ch. 5)](https://github.com/yash9614/ml-core-notes/blob/main/docs/book_notes/practical_statistics_for_data_scientists/ch5-classification.md#logistic-regression).
- [ml-core-notes: code 06 logistic regression GLM](https://github.com/yash9614/ml-core-notes/blob/main/code/06_logistic_regression_glm.py).
- [ml-core-notes: ML maths, logistic regression](https://github.com/yash9614/ml-core-notes/blob/main/docs/ML_MATH.md#8-logistic-regression-sigmoid-odds-log-loss).
- [ml-core-notes: Codebasics classification takeaways](https://github.com/yash9614/ml-core-notes/blob/main/notes/codebasics/supervised-classification-takeaways.md#logistic-regression-binary).
- [st_aats1: GLM and advanced regression](https://github.com/yash9614/st_aats1/blob/main/glm_and_advanced_regression.md).
- [dapz: Maven ML Demos workbook](https://github.com/yash9614/dapz/blob/main/Natural%20Language%20Processing%20in%20Python/Maven_ML_Demos_COMPLETE.xlsx): *Logistic Regression* sheet (likelihood optimization).

### Day 10 · Specific concepts & formulas

- [ ] **Sigmoid model:** $p(x) = \sigma(\beta_0 + \beta^\top x) = \frac{1}{1 + e^{-(\beta_0 + \beta^\top x)}}$; the linear part models the log-odds.
- [ ] **Odds and odds ratios:** odds $= p/(1-p)$; $\log\frac{p}{1-p} = \beta_0 + \beta^\top x$; $e^{\beta_j}$ is the multiplicative change in odds for a one-unit increase in $x_j$, holding other variables fixed.
- [ ] **Log loss:** $J = -\frac{1}{n}\sum_{i=1}^{n}\left[y_i \log p_i + (1-y_i)\log(1-p_i)\right]$; gradient $\frac{1}{n}X^\top(p - y)$, the same form as linear regression.
- [ ] **Fitting:** maximum likelihood via iterative optimization; no closed form. Regularization (`C` in sklearn is inverse strength) controls overfitting.
- [ ] **Assumptions and pitfalls:** independent observations, linearity in the log-odds, little multicollinearity, enough events per predictor; complete separation makes coefficients diverge without regularization.
- [ ] **Multiclass:** one-vs-rest or multinomial (softmax) logistic regression, $p_k = e^{z_k}/\sum_j e^{z_j}$.
- [ ] **Threshold:** default 0.5 is rarely optimal; choose it from costs and the precision–recall trade-off (Day 11).

### Day 10 · Must-dos (hands-on production practice)

- [ ] Run [ml-core-notes code 06](https://github.com/yash9614/ml-core-notes/blob/main/code/06_logistic_regression_glm.py) and interpret each odds ratio in plain language.
- [ ] Implement logistic regression with gradient descent in NumPy and compare coefficients with sklearn.
- [ ] Complete the [logistic assignment notebook](https://github.com/yash9614/ml-core-notes/blob/main/notes/04-logistic-regression/logistic_assignment.ipynb).
- [ ] Build a leakage-proof `sklearn.pipeline.Pipeline` of a `ColumnTransformer` (median imputation + `StandardScaler` for numeric columns, most-frequent imputation + `OneHotEncoder(handle_unknown="ignore")` for categoricals) followed by `LogisticRegression` for a binary classification dataset. Split first, fit only on the training split, tune `C` with stratified CV (preprocessing refitted inside each fold), and save the fitted pipeline with `joblib`.
- [ ] On the Maven *Logistic Regression* sheet, observe how changing $\beta_0$ and $\beta_1$ changes the likelihood, and relate it to maximum likelihood.

### Day 10 · 🎯 Interview questions

- [ ] **Why is logistic regression a classification algorithm even though it is called regression?**
  <details><summary>Answer</summary>

  It regresses the log-odds of the positive class on the features and outputs a probability through the sigmoid. A threshold turns the probability into a class label, so it is used for classification. It is a generalized linear model with a binomial likelihood and logit link.
  </details>
- [ ] **OLS is to linear regression as maximum likelihood is to logistic regression. Explain.** ([answer in ml-core-notes](https://github.com/yash9614/ml-core-notes/blob/main/interview/interview_qa_2020_pdf.md#p16-ols-is-to-linear-regression-as-maximum-likelihood-is-to-logistic-regression-explain))
  <details><summary>Answer</summary>

  Both are estimation principles. OLS minimizes squared errors, which is maximum likelihood under Gaussian errors. Logistic regression has Bernoulli outcomes, so it is fitted by maximizing the Bernoulli likelihood, equivalently minimizing log loss. There is no closed form, so iterative methods are used.
  </details>
- [ ] **Why is MSE a poor cost function for logistic regression?** ([answer in ml-core-notes](https://github.com/yash9614/ml-core-notes/blob/main/interview/codebasics_interview_qa_answers.md#a1-mse-as-the-cost-function-for-logistic-regression))
  <details><summary>Answer</summary>

  With the sigmoid, MSE becomes non-convex with flat regions, so gradient descent can get stuck and learns slowly when predictions are confidently wrong. Log loss is convex for logistic regression and penalizes confident wrong predictions strongly.
  </details>
- [ ] **How do you interpret a logistic regression coefficient of 0.7?**
  <details><summary>Answer</summary>

  The log-odds increase by 0.7 for a one-unit increase in that feature, holding others fixed. The odds are multiplied by $e^{0.7} \approx 2.01$, so they roughly double. The change in probability depends on the starting probability.
  </details>

### Day 10 · End-of-day check

Can you write the sigmoid, log-odds and log-loss formulas, interpret odds ratios, and train a regularized logistic regression inside a pipeline? If yes, tick the day in the progress table.

---

## Day 11: Classification metrics, ROC and PR curves, thresholds and calibration

**Phase 4 · Supervised learning: classification** · Core

### Day 11 · Source material

- [ml-core-notes: metrics and validation](https://github.com/yash9614/ml-core-notes/blob/main/notes/12-metrics-and-validation.md).
- [ml-core-notes: code 07 classification metrics](https://github.com/yash9614/ml-core-notes/blob/main/code/07_classification_metrics.py).
- [ml-core-notes: ML maths, evaluation metrics](https://github.com/yash9614/ml-core-notes/blob/main/docs/ML_MATH.md#17-evaluation-metrics).
- [ml-core-notes: worked examples, confusion matrix and cost-based cutoff](https://github.com/yash9614/ml-core-notes/blob/main/docs/WORKED_EXAMPLES.md#14-cost-based-cutoff).
- [st_aats1: model evaluation metrics](https://github.com/yash9614/st_aats1/blob/main/model_evaluation_metrics.md) and [code 08 classification metrics](https://github.com/yash9614/st_aats1/blob/main/code/08_classification_metrics.py).
- [ml-core-notes: Codebasics model evaluation and fine-tuning](https://github.com/yash9614/ml-core-notes/blob/main/notes/codebasics/model-evaluation-fine-tuning.md).

### Day 11 · Specific concepts & formulas

- [ ] **Confusion matrix:** true positives (TP), false positives (FP), false negatives (FN), true negatives (TN).
- [ ] **Core metrics:** accuracy $= (TP+TN)/N$; precision $= TP/(TP+FP)$; recall (sensitivity, TPR) $= TP/(TP+FN)$; specificity $= TN/(TN+FP)$; $F_1 = 2\,\frac{PR}{P+R}$; $F_\beta = (1+\beta^2)\frac{PR}{\beta^2 P + R}$.
- [ ] **ROC and AUC:** ROC plots TPR against FPR across thresholds; AUC is the probability that a random positive is ranked above a random negative. ROC-AUC can look good on imbalanced data where PR-AUC is poor.
- [ ] **Precision–recall curve and PR-AUC:** better for rare positives; the baseline PR-AUC equals the positive prevalence.
- [ ] **Lift and gains:** lift in the top decile = response rate in that decile / overall response rate; used to target the highest-scoring customers.
- [ ] **Threshold selection:** choose the threshold that minimizes expected cost $C_{FP}\,FP + C_{FN}\,FN$, or meets a precision/recall constraint, using validation predictions.
- [ ] **Calibration:** predicted probabilities match observed frequencies; check with a calibration curve, Brier score $\frac{1}{n}\sum (p_i - y_i)^2$, and fix with Platt scaling or isotonic regression on held-out data.
- [ ] **Log loss:** a proper scoring rule that evaluates probability quality, not just ranking.

### Day 11 · Must-dos (hands-on production practice)

- [ ] Run [ml-core-notes code 07](https://github.com/yash9614/ml-core-notes/blob/main/code/07_classification_metrics.py) and [st_aats1 code 08](https://github.com/yash9614/st_aats1/blob/main/code/08_classification_metrics.py). Reproduce AUC by the pairwise definition.
- [ ] Compute a confusion matrix and all core metrics by hand for a small example, then check with sklearn.
- [ ] For your Day 10 classifier, plot ROC and PR curves, compute a lift table by decile, and choose a threshold that minimizes cost assuming a false negative costs 5 times a false positive.
- [ ] Plot a calibration curve and compute the Brier score; apply isotonic calibration with `CalibratedClassifierCV` and compare.
- [ ] Do an error analysis of false positives and false negatives by segment (e.g. category or region).
- [ ] Bootstrap a 95% interval for test AUC with your Day 5 function.
- [ ] **Pipeline practice:** wrap your Day 10 `Pipeline` + `ColumnTransformer` in `CalibratedClassifierCV` and choose the cost-based threshold from out-of-fold `cross_val_predict` probabilities on the training split only. Confirm that no preprocessing step was fitted on the full data or on the test set.

### Day 11 · 🎯 Interview questions

- [ ] **What is the purpose of the F1 score?** ([answer in ml-core-notes](https://github.com/yash9614/ml-core-notes/blob/main/interview/codebasics_interview_qa_answers.md#b13-purpose-of-the-f1-score))
  <details><summary>Answer</summary>

  F1 is the harmonic mean of precision and recall, so it is high only when both are high. It is useful for imbalanced classification where accuracy is misleading and both false positives and false negatives matter. $F_\beta$ weights recall more ($\beta > 1$) or precision more ($\beta < 1$).
  </details>
- [ ] **Why can 96% accuracy be a bad result?** ([answer in ml-core-notes](https://github.com/yash9614/ml-core-notes/blob/main/interview/interview_qa_2020_pdf.md#p41-why-can-96-accuracy-be-a-bad-result))
  <details><summary>Answer</summary>

  If 96% of cases are negative, a model that always predicts negative gets 96% accuracy but finds none of the positives. Compare with the majority baseline and use precision, recall, F1, PR-AUC or cost-based metrics.
  </details>
- [ ] **False positives and false negatives: which matters more?** ([answer in ml-core-notes](https://github.com/yash9614/ml-core-notes/blob/main/interview/interview_qa_2020_pdf.md#p40-false-positives-and-false-negatives-which-matters-more))
  <details><summary>Answer</summary>

  It depends on business costs. In cancer screening or fraud detection a false negative is usually costlier, so favour recall; in spam filtering a false positive (losing a real email) may be costlier, so favour precision. Set the threshold by expected cost on validation data.
  </details>
- [ ] **What is probability calibration and why does it matter?**
  <details><summary>Answer</summary>

  A calibrated model's predicted probabilities match observed frequencies: among cases scored 0.8, about 80% are positive. Calibration matters when probabilities feed decisions, expected-value calculations or downstream systems. Some models (Naive Bayes, random forests, boosted trees, SVMs) are often miscalibrated; check calibration curves and Brier score, and calibrate on held-out data with Platt scaling or isotonic regression.
  </details>
- [ ] **What is the relationship between true positive rate and recall?** ([answer in ml-core-notes](https://github.com/yash9614/ml-core-notes/blob/main/interview/interview_qa_2020_pdf.md#p42-what-is-the-relationship-between-true-positive-rate-and-recall))
  <details><summary>Answer</summary>

  They are the same quantity: $TP/(TP+FN)$. ROC curves plot it on the y-axis.
  </details>

### Day 11 · End-of-day check

Can you compute precision, recall, F1 and AUC from a confusion matrix, choose a cost-based threshold, and judge whether probabilities are calibrated? If yes, tick the day in the progress table.

---

## Day 12: Class imbalance, Naive Bayes, discriminant analysis and SVM

**Phase 4 · Supervised learning: classification** · Core (Naive Bayes and imbalance) with stretch (LDA/QDA and SVM details)

### Day 12 · Source material

- [ml-core-notes: class imbalance](https://github.com/yash9614/ml-core-notes/blob/main/notes/class-imbalance.md), [Naive Bayes](https://github.com/yash9614/ml-core-notes/blob/main/notes/06-naive-bayes.md), [discriminant analysis](https://github.com/yash9614/ml-core-notes/blob/main/notes/15-discriminant-analysis.md) and [SVM](https://github.com/yash9614/ml-core-notes/blob/main/notes/07-svm.md).
- [ml-core-notes: code 05 Naive Bayes and LDA](https://github.com/yash9614/ml-core-notes/blob/main/code/05_naive_bayes_and_lda.py), [code 08 imbalanced data](https://github.com/yash9614/ml-core-notes/blob/main/code/08_imbalanced_data.py) and [code 19 calibration, rare class and uplift](https://github.com/yash9614/ml-core-notes/blob/main/code/19_calibration_rare_class_and_uplift.py).
- [ml-core-notes: SVM maths](https://github.com/yash9614/ml-core-notes/blob/main/docs/ML_MATH.md#14-svm-margins-and-kernels) and [Naive Bayes and discriminant analysis maths](https://github.com/yash9614/ml-core-notes/blob/main/docs/ML_MATH.md#10-naive-bayes-and-discriminant-analysis).
- [st_aats1: Bayesian methods, Naive Bayes classifier](https://github.com/yash9614/st_aats1/blob/main/bayesian_methods.md#naive-bayes-classifier-book-ch-5).
- [dapz: Maven ML Demos workbook](https://github.com/yash9614/dapz/blob/main/Natural%20Language%20Processing%20in%20Python/Maven_ML_Demos_COMPLETE.xlsx): *Naive Bayes* sheet (conditional probabilities).
- [dapz: NLP with machine learning demo](https://github.com/yash9614/dapz/blob/main/Natural%20Language%20Processing%20in%20Python/Course%20Materials/Slide%20and%20Demo%20Notebooks/section4_nlp_with_machine_learning_code.ipynb): Naive Bayes with CountVectorizer and logistic regression with TF-IDF.

### Day 12 · Specific concepts & formulas

- [ ] **Naive Bayes:** $P(c \mid x) \propto P(c)\prod_j P(x_j \mid c)$ with the conditional-independence assumption; Laplace smoothing $\hat{P}(x_j \mid c) = \frac{n_{jc} + \alpha}{n_c + \alpha K}$ avoids zero probabilities. Variants: Gaussian, multinomial, Bernoulli.
- [ ] **Generative vs discriminative:** generative models learn $P(x \mid c)$ and $P(c)$ (Naive Bayes, LDA); discriminative models learn $P(c \mid x)$ directly (logistic regression, SVM).
- [ ] **Discriminant analysis:** LDA finds directions that maximize between-class variance relative to within-class variance and assumes shared covariance; QDA allows class-specific covariance.
- [ ] **SVM:** maximize the margin $2/\|w\|$ subject to $y_i(w^\top x_i + b) \ge 1$; soft margin adds $C\sum \xi_i$. Kernels (linear, polynomial, RBF $K(x, x') = \exp(-\gamma\|x-x'\|^2)$) allow nonlinear boundaries; scale features.
- [ ] **Imbalance strategies:** class weights, undersampling, oversampling, SMOTE (synthetic minority points between neighbours), threshold moving, and PR-AUC instead of accuracy.
- [ ] **Resampling rules:** resample only the training folds, never validation or test data; oversampling before splitting leaks duplicates.
- [ ] **Prior correction after undersampling:** undersampling inflates predicted probabilities; correct them back to the original prevalence before using them for decisions.

### Day 12 · Must-dos (hands-on production practice)

- [ ] Run [ml-core-notes code 05](https://github.com/yash9614/ml-core-notes/blob/main/code/05_naive_bayes_and_lda.py) and compute one Naive Bayes prediction by hand with Laplace smoothing.
- [ ] Run [code 08](https://github.com/yash9614/ml-core-notes/blob/main/code/08_imbalanced_data.py) and [code 19](https://github.com/yash9614/ml-core-notes/blob/main/code/19_calibration_rare_class_and_uplift.py); record ROC-AUC vs PR-AUC and the effect of prior correction.
- [ ] Build an imbalanced classification `sklearn.pipeline.Pipeline` with a `ColumnTransformer` (median imputation + `StandardScaler` for numeric columns, most-frequent imputation + `OneHotEncoder(handle_unknown="ignore")` for categoricals) before the classifier, and compare: no handling, `class_weight="balanced"`, and SMOTE inside an `imblearn` pipeline within stratified CV. Fit preprocessing and resampling on training folds only (never on the full data), and compare recall, precision and PR-AUC.
- [ ] Work the dapz NLP ML assignment on text classification ([section 4 assignments](https://github.com/yash9614/dapz/blob/main/Natural%20Language%20Processing%20in%20Python/Course%20Materials/Course%20Assignment%20Notebooks/section4_assignments.ipynb)) and compare Naive Bayes and logistic regression.
- [ ] **Stretch:** train linear and RBF SVMs on scaled data, tune `C` and `gamma`, and compare with logistic regression.

### Day 12 · 🎯 Interview questions

- [ ] **What is "naive" in Naive Bayes?** ([answer in ml-core-notes](https://github.com/yash9614/ml-core-notes/blob/main/interview/interview_qa_2020_pdf.md#p20-what-is-naive-in-naive-bayes))
  <details><summary>Answer</summary>

  The assumption that features are conditionally independent given the class. This is rarely true, but it makes estimation simple and works surprisingly well for text classification. Probabilities can be poorly calibrated, but rankings are often good.
  </details>
- [ ] **How do you handle imbalanced data?** ([answer in ml-core-notes](https://github.com/yash9614/ml-core-notes/blob/main/interview/codebasics_interview_qa_answers.md#b11-handling-imbalanced-data))
  <details><summary>Answer</summary>

  Use suitable metrics (precision, recall, F1, PR-AUC), stratified splits, class weights, resampling (undersampling, oversampling, SMOTE) applied only to training folds, threshold tuning based on costs, and collect more minority data if possible. Keep the evaluation data at the real prevalence.
  </details>
- [ ] **What are support vectors, and what is a kernel?** ([support vectors](https://github.com/yash9614/ml-core-notes/blob/main/interview/interview_qa_2020_pdf.md#p21-what-are-support-vectors), [kernels](https://github.com/yash9614/ml-core-notes/blob/main/interview/codebasics_interview_qa_answers.md#i10-what-is-a-kernel-in-svm))
  <details><summary>Answer</summary>

  Support vectors are the training points closest to the margin; they determine the decision boundary. A kernel computes similarity as if data were mapped into a higher-dimensional space without computing the mapping, letting a linear margin separate nonlinear patterns (e.g. the RBF kernel).
  </details>
- [ ] **What is the difference between generative and discriminative models?** ([answer in ml-core-notes](https://github.com/yash9614/ml-core-notes/blob/main/interview/interview_qa_2020_pdf.md#p3-what-is-the-difference-between-generative-and-discriminative-models))
  <details><summary>Answer</summary>

  Generative classifiers model how the features are distributed within each class and use Bayes' theorem to get class probabilities (Naive Bayes, LDA). Discriminative classifiers model the boundary or $P(y \mid x)$ directly (logistic regression, SVM). Discriminative models often win with enough data; generative models can work well with small data or missing features.
  </details>

### Day 12 · End-of-day check

Can you compute a Naive Bayes prediction with smoothing, explain SMOTE and why resampling must stay inside training folds, and describe the SVM margin and kernel trick? If yes, tick the day in the progress table.

---


## Day 13: K-nearest neighbors and distance metrics

**Phase 5 · Flexible supervised models** · Stretch-friendly (core idea required; distance variants are stretch)

### Day 13 · Source material

- [ml-core-notes: KNN](https://github.com/yash9614/ml-core-notes/blob/main/notes/05-knn.md) and [code 09 KNN and distances](https://github.com/yash9614/ml-core-notes/blob/main/code/09_knn_and_distances.py).
- [ml-core-notes: ML maths, distances and scaling](https://github.com/yash9614/ml-core-notes/blob/main/docs/ML_MATH.md#11-distances-and-scaling).
- [ml-core-notes: worked examples, KNN with and without scaling](https://github.com/yash9614/ml-core-notes/blob/main/docs/WORKED_EXAMPLES.md#4-knn-with-and-without-scaling).
- [st_aats1: code 09 KNN, trees and ensembles](https://github.com/yash9614/st_aats1/blob/main/code/09_knn_trees_ensembles.py).
- [dapz: Maven ML Demos workbook](https://github.com/yash9614/dapz/blob/main/Natural%20Language%20Processing%20in%20Python/Maven_ML_Demos_COMPLETE.xlsx): *K Nearest Neighbors (KNN)* sheet (scaled Spotify features, 20 nearest neighbors).

### Day 13 · Specific concepts & formulas

- [ ] **KNN prediction:** classify by majority vote (or weighted vote) of the $k$ nearest training points; regress by averaging their targets. It is instance-based and lazy: no explicit training, but prediction costs grow with data size.
- [ ] **Distances:** Euclidean $d(x, z) = \sqrt{\sum_j (x_j - z_j)^2}$, Manhattan $\sum_j |x_j - z_j|$, Minkowski $\left(\sum_j |x_j - z_j|^p\right)^{1/p}$, cosine distance $1 - \frac{x^\top z}{\|x\|\|z\|}$, Mahalanobis $\sqrt{(x-z)^\top \Sigma^{-1}(x-z)}$.
- [ ] **Scaling:** unscaled features with large ranges dominate distances; standardize or normalize using training statistics only.
- [ ] **Choosing $k$:** small $k$ gives low bias and high variance (noisy boundary); large $k$ gives smoother boundaries and more bias. Choose by cross-validation; odd $k$ avoids ties in binary classification.
- [ ] **Curse of dimensionality:** in high dimensions distances concentrate and neighbourhoods become less meaningful; reduce dimensions or select features.
- [ ] **Speed-ups:** KD-trees and ball trees speed up neighbour search in low-to-moderate dimensions.

### Day 13 · Must-dos (hands-on production practice)

- [ ] Run [ml-core-notes code 09](https://github.com/yash9614/ml-core-notes/blob/main/code/09_knn_and_distances.py) and compare accuracy with and without scaling and across distance metrics.
- [ ] Work through the Maven *K Nearest Neighbors (KNN)* sheet: identify the 20 nearest neighbors of the test song and compute the predicted outcome and confidence.
- [ ] Build a `sklearn.pipeline.Pipeline` of a `ColumnTransformer` (median imputation + `StandardScaler` for numeric columns, most-frequent imputation + `OneHotEncoder(handle_unknown="ignore")` for categoricals) followed by `KNeighborsClassifier`, fit it on the training split only (no manual fit on full data), tune $k$ with stratified CV, and plot validation score vs $k$.
- [ ] Implement KNN classification from scratch in NumPy for a small dataset.
- [ ] **Stretch:** compare brute force, KD-tree and ball tree prediction times as the number of features grows.

### Day 13 · 🎯 Interview questions

- [ ] **How is KNN different from K-means?** ([answer in ml-core-notes](https://github.com/yash9614/ml-core-notes/blob/main/interview/interview_qa_2020_pdf.md#p4-how-is-knn-different-from-k-means))
  <details><summary>Answer</summary>

  KNN is supervised: it predicts a label or value from the nearest labelled neighbours. K-means is unsupervised: it partitions unlabelled data into $k$ clusters around centroids. Both use distances, so both need scaling.
  </details>
- [ ] **How do you choose $k$ in KNN?**
  <details><summary>Answer</summary>

  Evaluate a range of $k$ values with cross-validation and pick the best validation score, balancing bias and variance. Small $k$ overfits noise; large $k$ oversmooths. Scale features first.
  </details>
- [ ] **Why use Euclidean distance rather than Manhattan distance?** ([answer in ml-core-notes](https://github.com/yash9614/ml-core-notes/blob/main/interview/interview_qa_2020_pdf.md#p24-why-use-euclidean-distance-rather-than-manhattan-distance-in-knn-or-k-means))
  <details><summary>Answer</summary>

  Neither is always better. Euclidean distance suits continuous features in low-to-moderate dimensions; Manhattan can be more robust in higher dimensions or with grid-like data. Choose by validation, and consider cosine similarity for text or sparse vectors.
  </details>
- [ ] **What is the curse of dimensionality?**
  <details><summary>Answer</summary>

  As dimensions grow, data becomes sparse, distances between points become similar, and the amount of data needed to keep density grows exponentially. Distance-based methods like KNN and K-means suffer; feature selection, PCA or model-based methods help.
  </details>

### Day 13 · End-of-day check

Can you compute Euclidean and Manhattan distances by hand, explain the effect of $k$ and scaling, and tune KNN inside a pipeline? If yes, tick the day in the progress table.

---

## Day 14: Decision trees, split criteria and pruning

**Phase 5 · Flexible supervised models** · Core

### Day 14 · Source material

- [ml-core-notes: decision trees](https://github.com/yash9614/ml-core-notes/blob/main/notes/08-decision-trees.md).
- [ml-core-notes: code 10 trees, bagging and random forest](https://github.com/yash9614/ml-core-notes/blob/main/code/10_trees_bagging_random_forest.py) and [code 18 tree pruning and boosting details](https://github.com/yash9614/ml-core-notes/blob/main/code/18_tree_pruning_and_boosting_details.py).
- [ml-core-notes: ML maths, decision trees](https://github.com/yash9614/ml-core-notes/blob/main/docs/ML_MATH.md#12-decision-trees-entropy-gini-pruning).
- [ml-core-notes: worked examples, choosing a tree split](https://github.com/yash9614/ml-core-notes/blob/main/docs/WORKED_EXAMPLES.md#3-choosing-a-tree-split-with-gini-and-entropy).
- [ml-core-notes: statistical machine learning (book ch. 6), tree models](https://github.com/yash9614/ml-core-notes/blob/main/docs/book_notes/practical_statistics_for_data_scientists/ch6-statistical-machine-learning.md#tree-models).
- [dapz: Maven ML Demos workbook](https://github.com/yash9614/dapz/blob/main/Natural%20Language%20Processing%20in%20Python/Maven_ML_Demos_COMPLETE.xlsx): *Decision Trees* and *Decision Tree Pivot* sheets (entropy and information gain).

### Day 14 · Specific concepts & formulas

- [ ] **Entropy:** $H = -\sum_{k} p_k \log_2 p_k$; 0 for a pure node, 1 for a 50/50 binary node.
- [ ] **Gini impurity:** $G = 1 - \sum_k p_k^2$; faster to compute and usually gives similar splits to entropy.
- [ ] **Information gain:** $IG = H(\text{parent}) - \sum_c \frac{n_c}{n} H(c)$; choose the split with the highest gain (classification) or largest variance reduction (regression).
- [ ] **Regression trees:** split to minimize weighted child variance or squared error; leaf prediction is the mean target, so trees cannot extrapolate beyond training targets.
- [ ] **Why trees overfit:** grown fully, they memorize training data. Control with `max_depth`, `min_samples_leaf`, `min_samples_split` and cost-complexity pruning, which minimizes $R_\alpha(T) = R(T) + \alpha |T|$.
- [ ] **Strengths and weaknesses:** handle nonlinearities, interactions, mixed types and unscaled features; interpretable; unstable (small data changes can change splits), which ensembles fix.
- [ ] **Feature importance:** impurity-based importance is biased towards high-cardinality and continuous features; permutation importance on held-out data is more reliable.

### Day 14 · Must-dos (hands-on production practice)

- [ ] Compute entropy, Gini and information gain by hand for the split in the Maven *Decision Trees* sheet and check against the sheet.
- [ ] Run [ml-core-notes code 10](https://github.com/yash9614/ml-core-notes/blob/main/code/10_trees_bagging_random_forest.py) and plot CV score vs `max_depth`.
- [ ] Run [code 18](https://github.com/yash9614/ml-core-notes/blob/main/code/18_tree_pruning_and_boosting_details.py) and inspect the cost-complexity pruning path.
- [ ] Train a decision tree, visualize it, and write the decision rules of the top three levels in plain language.
- [ ] Compare impurity-based and permutation importance for the same tree and explain any differences.
- [ ] **Pipeline practice:** build a `sklearn.pipeline.Pipeline` of a `ColumnTransformer` (median imputation for numeric columns, most-frequent imputation + `OneHotEncoder(handle_unknown="ignore")` for categoricals; trees need no scaling) followed by `DecisionTreeClassifier`. Fit it on the training split only, tune `max_depth` and `ccp_alpha` with CV, and save the whole pipeline with `joblib`.

### Day 14 · 🎯 Interview questions

- [ ] **What are the steps in building a decision tree?** ([answer in ml-core-notes](https://github.com/yash9614/ml-core-notes/blob/main/interview/interview_qa_2020_pdf.md#p27-what-are-the-steps-in-building-a-decision-tree))
  <details><summary>Answer</summary>

  Start with all training data at the root, evaluate candidate splits on every feature (and threshold for numeric features) by information gain, Gini reduction or variance reduction, pick the best split, and repeat recursively on each child until a stopping rule (pure node, minimum samples, maximum depth). Optionally prune afterwards.
  </details>
- [ ] **What is pruning, and how is it done?** ([answer in ml-core-notes](https://github.com/yash9614/ml-core-notes/blob/main/interview/interview_qa_2020_pdf.md#p28-what-is-pruning-and-how-is-it-done))
  <details><summary>Answer</summary>

  Pruning removes branches that add little predictive value to reduce overfitting. Pre-pruning stops growth early with limits like maximum depth or minimum leaf size. Post-pruning grows a full tree and removes subtrees, e.g. cost-complexity pruning that trades error against the number of leaves using a penalty $\alpha$ chosen by cross-validation.
  </details>
- [ ] **Compute the entropy of the target [0, 0, 0, 1, 1, 1, 1, 1].** ([answer in ml-core-notes](https://github.com/yash9614/ml-core-notes/blob/main/interview/interview_qa_2020_pdf.md#p49-entropy-of-the-target-0-0-0-1-1-1-1-1))
  <details><summary>Answer</summary>

  $p_0 = 3/8 = 0.375$, $p_1 = 5/8 = 0.625$. $H = -(0.375\log_2 0.375 + 0.625\log_2 0.625) \approx 0.954$ bits.
  </details>
- [ ] **Why can't decision trees extrapolate?**
  <details><summary>Answer</summary>

  A leaf predicts a constant, usually the mean or majority of its training targets. For inputs beyond the training range the tree returns the value of the outermost leaf, so predictions flatten instead of following a trend.
  </details>

### Day 14 · End-of-day check

Can you compute entropy, Gini and information gain for a split, explain pruning, and say why impurity importance can mislead? If yes, tick the day in the progress table.

---

## Day 15: Ensembles: bagging, random forests and boosting

**Phase 5 · Flexible supervised models** · Core

### Day 15 · Source material

- [ml-core-notes: ensembles](https://github.com/yash9614/ml-core-notes/blob/main/notes/09-ensembles.md) and [ensemble assignment notebook](https://github.com/yash9614/ml-core-notes/blob/main/notes/09-ensembles/ensemble_ex1_assignment.ipynb).
- [ml-core-notes: Codebasics ensemble takeaways](https://github.com/yash9614/ml-core-notes/blob/main/notes/codebasics/ensemble-learning-takeaways.md).
- [ml-core-notes: code 11 boosting](https://github.com/yash9614/ml-core-notes/blob/main/code/11_boosting.py) and [code 18 pruning and boosting details](https://github.com/yash9614/ml-core-notes/blob/main/code/18_tree_pruning_and_boosting_details.py).
- [ml-core-notes: ML maths, ensembles](https://github.com/yash9614/ml-core-notes/blob/main/docs/ML_MATH.md#13-ensembles-bagging-adaboost-gradient-boosting-xgboost).
- [ml-core-notes: algorithm comparison, bagging vs boosting](https://github.com/yash9614/ml-core-notes/blob/main/docs/ML_ALGORITHM_COMPARISON.md#bagging-vs-boosting).
- [st_aats1: code 09 KNN, trees and ensembles](https://github.com/yash9614/st_aats1/blob/main/code/09_knn_trees_ensembles.py).

### Day 15 · Specific concepts & formulas

- [ ] **Bagging:** train many trees on bootstrap samples and average (regression) or vote (classification). For $B$ models with variance $\sigma^2$ and pairwise correlation $\rho$, ensemble variance $\approx \rho\sigma^2 + \frac{1-\rho}{B}\sigma^2$; bagging mainly reduces variance.
- [ ] **Random forest:** bagging plus a random subset of features at each split (often $\sqrt{p}$ for classification), which decorrelates trees. Out-of-bag (OOB) samples give a built-in validation estimate.
- [ ] **AdaBoost:** fit weak learners sequentially, increasing weights of misclassified rows; learner weight $\alpha_m = \frac{1}{2}\ln\frac{1-\varepsilon_m}{\varepsilon_m}$.
- [ ] **Gradient boosting:** add trees that fit the negative gradient of the loss (residuals for squared error), with learning rate (shrinkage) $\nu$: $F_m(x) = F_{m-1}(x) + \nu\, h_m(x)$.
- [ ] **XGBoost-style regularization:** penalties on leaf weights and number of leaves, row and column subsampling, and early stopping on a validation set.
- [ ] **Bagging vs boosting:** bagging trains independent deep trees in parallel and reduces variance; boosting trains shallow trees sequentially and reduces bias (and can overfit if too many rounds or too high a learning rate).
- [ ] **Tuning knobs:** number of trees, depth, learning rate, subsample, column sampling, minimum child weight; use randomized search with CV and early stopping.

### Day 15 · Must-dos (hands-on production practice)

- [ ] Run [ml-core-notes code 11](https://github.com/yash9614/ml-core-notes/blob/main/code/11_boosting.py) and compute one AdaBoost round by hand.
- [ ] Run [code 18](https://github.com/yash9614/ml-core-notes/blob/main/code/18_tree_pruning_and_boosting_details.py) and compare bagging vs boosting RMSE.
- [ ] Build a model comparison table on one dataset: baseline, logistic/linear model, single tree, random forest, gradient boosting. Put each model in a `sklearn.pipeline.Pipeline` with the same `ColumnTransformer` (imputation, scaling where needed, one-hot encoding), fit only on training folds (no manual fit on full data), use the same CV folds, report mean and SD, and bootstrap test intervals.
- [ ] Tune a gradient boosting model with randomized search and early stopping; plot validation loss vs number of rounds.
- [ ] Compute permutation importance for the best model, then write a basic SHAP example yourself: `pip install shap`, create `shap.TreeExplainer(model)` on the fitted tree ensemble, compute SHAP values for the test rows, and draw a `shap.summary_plot` (beeswarm) plus a `shap.plots.waterfall` (or force plot) for one prediction. Write three insights and one caveat (importance is not causation).
- [ ] Complete the [ensemble assignment notebook](https://github.com/yash9614/ml-core-notes/blob/main/notes/09-ensembles/ensemble_ex1_assignment.ipynb).

### Day 15 · 🎯 Interview questions

- [ ] **What is the difference between bagging and boosting?**
  <details><summary>Answer</summary>

  Bagging trains base models independently on bootstrap samples and averages them, mainly reducing variance (random forest). Boosting trains models sequentially, each correcting the errors of the previous ensemble, mainly reducing bias (AdaBoost, gradient boosting, XGBoost). Boosting is often more accurate but more sensitive to noise and hyperparameters.
  </details>
- [ ] **Are 50 small trees better than one large tree?** ([answer in ml-core-notes](https://github.com/yash9614/ml-core-notes/blob/main/interview/interview_qa_2020_pdf.md#p29-are-50-small-trees-better-than-one-large-tree))
  <details><summary>Answer</summary>

  Usually yes when combined as an ensemble: averaging many decorrelated trees reduces variance without increasing bias much, and small trees in boosting capture patterns gradually. A single large tree has low bias but high variance and is unstable.
  </details>
- [ ] **A random forest with 10,000 trees has training error 0 and validation error 34%. What happened?** ([answer in ml-core-notes](https://github.com/yash9614/ml-core-notes/blob/main/interview/interview_qa_2020_pdf.md#p30-a-random-forest-with-10000-trees-has-training-error-0-and-validation-error-34-what-happened))
  <details><summary>Answer</summary>

  Fully grown trees memorize the training data, so training error is zero. Random forests usually resist overfitting because they average many trees, so a 34% validation error with zero training error suggests something else: leakage or duplicates across the split, a validation set from a different distribution, label problems, or a bug in evaluation. Check depth and leaf size limits, data quality, and whether validation data comes from the same distribution; more trees alone does not fix overfitting in individual deep trees, though forests are fairly robust.
  </details>
- [ ] **GridSearchCV is too slow for random forest tuning. What do you do?** ([answer in ml-core-notes](https://github.com/yash9614/ml-core-notes/blob/main/interview/codebasics_interview_qa_answers.md#a4-gridsearchcv-is-too-slow-for-random-forest-tuning))
  <details><summary>Answer</summary>

  Use randomized search or Bayesian optimization over sensible ranges, fewer CV folds, a subsample for the search, parallel jobs, and narrower grids around promising values. For boosting, use early stopping to choose the number of rounds.
  </details>
- [ ] **Why can a simple linear model be preferable to a large XGBoost model in production?**
  <details><summary>Answer</summary>

  If performance is similar, a linear model is faster, smaller, easier to explain, easier to monitor and debug, and less likely to behave unexpectedly. Choose the simplest model that meets the business requirement.
  </details>

### Day 15 · End-of-day check

Can you explain how bagging reduces variance, write the gradient boosting update, and build a fair model comparison table with uncertainty? If yes, tick the day in the progress table.

---

## Day 16: Data preparation for unsupervised learning

**Phase 6 · Unsupervised learning** · Core

### Day 16 · Source material

- [dapz: data prep for unsupervised learning demo](https://github.com/yash9614/dapz/blob/main/unsupervised_learning/Data%2BScience%2Bin%2BPython%2B-%2BUnsupervised%2BLearning/Slide%20and%20Demo%20Notebooks/section03_data_prep_code.ipynb): row granularity, nulls, dummy variables, feature engineering, selection and scaling.
- [dapz: data prep assignments](https://github.com/yash9614/dapz/blob/main/unsupervised_learning/Data%2BScience%2Bin%2BPython%2B-%2BUnsupervised%2BLearning/Course%20Assignment%20Notebooks/section03_data_prep_assignments.ipynb) and [solutions](https://github.com/yash9614/dapz/blob/main/unsupervised_learning/Data%2BScience%2Bin%2BPython%2B-%2BUnsupervised%2BLearning/Course%20Assignment%20Notebooks/section03_data_prep_solutions.ipynb).
- [dapz: Unsupervised Learning slides](https://github.com/yash9614/dapz/blob/main/unsupervised_learning/Data%2BScience%2Bin%2BPython%2B-%2BUnsupervised%2BLearning.pdf).
- [ml-core-notes: unsupervised learning (book ch. 7), scaling and categorical variables](https://github.com/yash9614/ml-core-notes/blob/main/docs/book_notes/practical_statistics_for_data_scientists/ch7-unsupervised-learning.md#scaling-and-categorical-variables).
- [ml-core-notes: model-based clustering and mixed data](https://github.com/yash9614/ml-core-notes/blob/main/notes/16-model-based-clustering-and-mixed-data.md#scaling-and-dominant-variables).
- [ml-core-notes: Codebasics unsupervised takeaways](https://github.com/yash9614/ml-core-notes/blob/main/notes/codebasics/unsupervised-learning-takeaways.md).

### Day 16 · Specific concepts & formulas

- [ ] **Unsupervised goals:** segmentation/clustering, dimensionality reduction and visualization, anomaly detection, association rules and recommendation; evaluation relies on internal metrics and business usefulness.
- [ ] **Row granularity:** one row per entity to cluster (e.g. one row per customer), built with `groupby` aggregation or `pivot`; the wrong granularity clusters events instead of entities.
- [ ] **Non-null numeric inputs:** handle missing values, convert types, extract datetime components, apply conditional logic and dummy-encode categories.
- [ ] **Feature engineering for segments:** ratios, per-period rates, bins and proxy variables that reflect the business question.
- [ ] **Feature selection:** drop ID columns and redundant or dominant features; highly correlated features double-count a dimension.
- [ ] **Scaling:** standardization $z = (x-\mu)/\sigma$ or min-max normalization; without scaling, large-range features dominate distances. Save the fitted scaler to transform new data the same way.
- [ ] **Mixed data:** Gower's distance combines numeric, categorical and ordinal differences; k-prototypes extends K-means to mixed types.

### Day 16 · Must-dos (hands-on production practice)

- [ ] Work through the dapz [data prep demo](https://github.com/yash9614/dapz/blob/main/unsupervised_learning/Data%2BScience%2Bin%2BPython%2B-%2BUnsupervised%2BLearning/Slide%20and%20Demo%20Notebooks/section03_data_prep_code.ipynb), then complete the [data prep assignments](https://github.com/yash9614/dapz/blob/main/unsupervised_learning/Data%2BScience%2Bin%2BPython%2B-%2BUnsupervised%2BLearning/Course%20Assignment%20Notebooks/section03_data_prep_assignments.ipynb) before checking the solutions.
- [ ] Write a reusable preprocessing function for clustering that sets granularity, handles missing values, encodes categoricals, drops IDs and scales, and returns both the matrix and the fitted transformers.
- [ ] Cluster the same data with and without scaling and compare cluster assignments; explain the difference.
- [ ] Check the correlation matrix of your clustering features and drop one of any pair with $|r| > 0.9$, documenting why.
- [ ] Write the business question your segmentation should answer in one sentence.

### Day 16 · 🎯 Interview questions

- [ ] **What are unsupervised learning techniques?** ([answer in ml-core-notes](https://github.com/yash9614/ml-core-notes/blob/main/interview/interview_qa_2020_pdf.md#p31-what-are-unsupervised-learning-techniques))
  <details><summary>Answer</summary>

  Clustering (K-means, hierarchical, DBSCAN, Gaussian mixtures), dimensionality reduction (PCA, t-SNE, UMAP), anomaly detection (Isolation Forest, LOF), association rule mining and some recommender methods. They find structure without labels.
  </details>
- [ ] **Why is scaling important before clustering?**
  <details><summary>Answer</summary>

  Clustering algorithms such as K-means and hierarchical clustering rely on distances. A feature measured in thousands dominates one measured between 0 and 1, so clusters reflect units rather than structure. Standardize or normalize first, and apply the same fitted scaler to new data.
  </details>
- [ ] **Why does row granularity matter in customer segmentation?**
  <details><summary>Answer</summary>

  Segmentation should group entities, so each row must represent one customer (or store, product). Transaction-level rows would cluster purchases, mixing the same customer's behaviour across clusters. Aggregate to the entity level with sums, averages, counts and recency features.
  </details>
- [ ] **How do you evaluate an unsupervised result without labels?**
  <details><summary>Answer</summary>

  Use internal metrics (silhouette, Davies–Bouldin, inertia, reconstruction error), stability checks across seeds and subsamples, and external checks if some labels exist. Most importantly, profile the segments and check they are interpretable and useful for the business decision.
  </details>

### Day 16 · End-of-day check

Can you turn transaction data into one row per customer, prepare and scale features for clustering, and explain why IDs and dominant features must be handled? If yes, tick the day in the progress table.

---


## Day 17: K-means and hierarchical clustering

**Phase 6 · Unsupervised learning** · Core

### Day 17 · Source material

- [dapz: clustering demo](https://github.com/yash9614/dapz/blob/main/unsupervised_learning/Data%2BScience%2Bin%2BPython%2B-%2BUnsupervised%2BLearning/Slide%20and%20Demo%20Notebooks/section04_clustering_code.ipynb): K-means, inertia plot, tuning, hierarchical clustering, DBSCAN, comparing models, labeling unseen data.
- [dapz: clustering assignments](https://github.com/yash9614/dapz/blob/main/unsupervised_learning/Data%2BScience%2Bin%2BPython%2B-%2BUnsupervised%2BLearning/Course%20Assignment%20Notebooks/section04_clustering_assignments.ipynb) and [solutions](https://github.com/yash9614/dapz/blob/main/unsupervised_learning/Data%2BScience%2Bin%2BPython%2B-%2BUnsupervised%2BLearning/Course%20Assignment%20Notebooks/section04_clustering_solutions.ipynb).
- [ml-core-notes: clustering](https://github.com/yash9614/ml-core-notes/blob/main/notes/10-clustering.md) and [code 13 clustering](https://github.com/yash9614/ml-core-notes/blob/main/code/13_clustering.py).
- [ml-core-notes: ML maths, clustering](https://github.com/yash9614/ml-core-notes/blob/main/docs/ML_MATH.md#16-clustering-k-means-linkage-gaussian-mixtures).
- [ml-core-notes: worked examples, K-means by hand](https://github.com/yash9614/ml-core-notes/blob/main/docs/WORKED_EXAMPLES.md#7-k-means-by-hand).
- [st_aats1: clustering and anomaly detection](https://github.com/yash9614/st_aats1/blob/main/clustering_anomaly_detection.md#silhouette-score) and [code 10 PCA and clustering](https://github.com/yash9614/st_aats1/blob/main/code/10_pca_clustering.py).
- [dapz: Maven ML Demos workbook](https://github.com/yash9614/dapz/blob/main/Natural%20Language%20Processing%20in%20Python/Maven_ML_Demos_COMPLETE.xlsx): *K-Means* sheet (rounds of assignment and centroid updates).

### Day 17 · Specific concepts & formulas

- [ ] **K-means objective (inertia):** minimize $W = \sum_{k=1}^{K}\sum_{x_i \in C_k} \|x_i - \mu_k\|^2$; alternate assigning each point to the nearest centroid and moving centroids to cluster means until stable. It finds a local optimum, so use `n_init` restarts and `k-means++` initialization.
- [ ] **Choosing $K$:** elbow method on inertia, silhouette score, stability across seeds, and business usefulness.
- [ ] **Silhouette:** $s(i) = \frac{b(i) - a(i)}{\max(a(i), b(i))}$, where $a(i)$ is the mean distance to points in the same cluster and $b(i)$ the mean distance to the nearest other cluster; ranges from $-1$ to $1$.
- [ ] **K-means assumptions and limits:** favours spherical, similarly sized clusters; sensitive to outliers and scaling; needs $K$ in advance.
- [ ] **Hierarchical clustering:** agglomerative merging by linkage: single (nearest points), complete (farthest points), average, Ward (minimizes the increase in within-cluster variance). Read the dendrogram and cut it at a chosen height.
- [ ] **Labeling unseen data:** apply the saved preprocessing and scaler, then `predict` with the fitted K-means model.

### Day 17 · Must-dos (hands-on production practice)

- [ ] Work through the dapz [clustering demo](https://github.com/yash9614/dapz/blob/main/unsupervised_learning/Data%2BScience%2Bin%2BPython%2B-%2BUnsupervised%2BLearning/Slide%20and%20Demo%20Notebooks/section04_clustering_code.ipynb), then complete the [clustering assignments](https://github.com/yash9614/dapz/blob/main/unsupervised_learning/Data%2BScience%2Bin%2BPython%2B-%2BUnsupervised%2BLearning/Course%20Assignment%20Notebooks/section04_clustering_assignments.ipynb) (K-means, inertia plot, tuning, model selection, hierarchical clustering) before checking solutions.
- [ ] Follow the rounds on the Maven *K-Means* sheet and do two iterations of K-means by hand on a small dataset.
- [ ] Run [ml-core-notes code 13](https://github.com/yash9614/ml-core-notes/blob/main/code/13_clustering.py) and compare linkage methods.
- [ ] Plot inertia and silhouette for $K = 2$ to $10$, choose $K$, and profile each cluster by its mean feature values in original units.
- [ ] Check stability: rerun K-means with 10 seeds and compare assignments with the adjusted Rand index.
- [ ] Assign clusters to new rows using the saved scaler and model, as in the demo's "Labeling Unseen Data" section.

### Day 17 · 🎯 Interview questions

- [ ] **How do you choose $k$ for K-means, and what are its limitations?** ([answer in ml-core-notes](https://github.com/yash9614/ml-core-notes/blob/main/interview/codebasics_interview_qa_answers.md#a5-choosing-k-for-k-means-limitations-and-evaluation))
  <details><summary>Answer</summary>

  Use the elbow of the inertia curve, silhouette scores, stability and business interpretability. Limitations: must choose $k$, assumes roughly spherical clusters of similar size, sensitive to initialization, scaling and outliers, and struggles with non-convex shapes.
  </details>
- [ ] **Explain the silhouette score.**
  <details><summary>Answer</summary>

  For each point, $s = (b - a)/\max(a, b)$, comparing its average distance to its own cluster ($a$) with the average distance to the nearest other cluster ($b$). Values near 1 mean well-clustered, near 0 mean on a boundary, and negative mean possibly misassigned. The average silhouette helps compare clusterings.
  </details>
- [ ] **What is the difference between single, complete and Ward linkage?**
  <details><summary>Answer</summary>

  Single linkage merges clusters by the closest pair of points and can create chains. Complete linkage uses the farthest pair and favours compact clusters. Ward linkage merges the pair that increases total within-cluster variance least and often gives balanced, compact clusters.
  </details>
- [ ] **Why can K-means give different results on different runs?**
  <details><summary>Answer</summary>

  It converges to a local minimum that depends on the initial centroids. Use k-means++ initialization, multiple restarts (`n_init`), and check stability across seeds.
  </details>

### Day 17 · End-of-day check

Can you run K-means iterations by hand, choose $K$ with inertia and silhouette, read a dendrogram, and assign new data to clusters? If yes, tick the day in the progress table.

---

## Day 18: DBSCAN, Gaussian mixtures, mixed data and the clustering project

**Phase 6 · Unsupervised learning** · Core (DBSCAN and project) with stretch (GMM and mixed data)

### Day 18 · Source material

- [dapz: clustering project](https://github.com/yash9614/dapz/blob/main/unsupervised_learning/Data%2BScience%2Bin%2BPython%2B-%2BUnsupervised%2BLearning/Course%20Assignment%20Notebooks/section05_clustering_project.ipynb) and [solutions](https://github.com/yash9614/dapz/blob/main/unsupervised_learning/Data%2BScience%2Bin%2BPython%2B-%2BUnsupervised%2BLearning/Course%20Assignment%20Notebooks/section05_clustering_project_solutions.ipynb): wholesale clients segmentation.
- [dapz: clustering demo, DBSCAN and comparing models](https://github.com/yash9614/dapz/blob/main/unsupervised_learning/Data%2BScience%2Bin%2BPython%2B-%2BUnsupervised%2BLearning/Slide%20and%20Demo%20Notebooks/section04_clustering_code.ipynb).
- [ml-core-notes: model-based clustering and mixed data](https://github.com/yash9614/ml-core-notes/blob/main/notes/16-model-based-clustering-and-mixed-data.md).
- [ml-core-notes: clustering, DBSCAN](https://github.com/yash9614/ml-core-notes/blob/main/notes/10-clustering.md#dbscan).
- [st_aats1: clustering and anomaly detection, DBSCAN](https://github.com/yash9614/st_aats1/blob/main/clustering_anomaly_detection.md#dbscan) and [code 15 clustering and anomaly detection](https://github.com/yash9614/st_aats1/blob/main/code/15_clustering_anomaly_detection.py).
- [ml-core-notes: unsupervised learning (book ch. 7), model-based clustering](https://github.com/yash9614/ml-core-notes/blob/main/docs/book_notes/practical_statistics_for_data_scientists/ch7-unsupervised-learning.md#model-based-clustering).

### Day 18 · Specific concepts & formulas

- [ ] **DBSCAN:** a core point has at least `min_samples` points within distance `eps`; clusters grow through density-reachable core points; border points belong to a cluster; other points are noise (label $-1$). Finds arbitrary shapes and flags outliers; struggles with varying densities.
- [ ] **Choosing DBSCAN parameters:** k-distance plot for `eps`; `min_samples` often at least the number of dimensions plus one.
- [ ] **Gaussian mixture models:** $p(x) = \sum_{k=1}^{K} \pi_k \, \mathcal{N}(x \mid \mu_k, \Sigma_k)$, fitted with expectation–maximization; gives soft (probabilistic) assignments and elliptical clusters.
- [ ] **Choosing GMM components:** $\text{BIC} = k\ln n - 2\ln\hat{L}$; choose the number of components with the lowest BIC.
- [ ] **Comparing clustering methods:** number of clusters, silhouette, noise share, stability, interpretability and fit to the business goal.
- [ ] **Segment recommendation:** turn cluster profiles into named segments and actions, and state limitations.

### Day 18 · Must-dos (hands-on production practice)

- [ ] Complete the dapz [clustering project](https://github.com/yash9614/dapz/blob/main/unsupervised_learning/Data%2BScience%2Bin%2BPython%2B-%2BUnsupervised%2BLearning/Course%20Assignment%20Notebooks/section05_clustering_project.ipynb): data prep, K-means, hierarchical, DBSCAN, comparison, client segment recommendations and predicting a new client's cluster.
- [ ] Run [st_aats1 code 15](https://github.com/yash9614/st_aats1/blob/main/code/15_clustering_anomaly_detection.py) and compare DBSCAN and K-means on moons; identify core, border and noise points.
- [ ] **Stretch:** fit GMMs with 1 to 10 components, plot BIC, and compare hard K-means labels with GMM soft assignments.
- [ ] Write a one-page segmentation summary: method chosen, $K$, cluster profiles, recommended actions and caveats.
- [ ] Save the preprocessing, scaler and clustering model together so new clients can be scored consistently.

### Day 18 · 🎯 Interview questions

- [ ] **How does DBSCAN overcome K-means limitations?** ([answer in ml-core-notes](https://github.com/yash9614/ml-core-notes/blob/main/interview/codebasics_interview_qa_answers.md#a6-how-dbscan-overcomes-k-means-limitations))
  <details><summary>Answer</summary>

  DBSCAN finds clusters of arbitrary shape, does not need the number of clusters in advance, and labels sparse points as noise, which helps with outliers. It still needs `eps` and `min_samples`, is sensitive to scaling, and struggles when clusters have very different densities.
  </details>
- [ ] **What is a Gaussian mixture model and how is it fitted?**
  <details><summary>Answer</summary>

  A GMM assumes data comes from a weighted sum of Gaussian distributions. Expectation–maximization alternates computing the probability that each point belongs to each component (E-step) and updating weights, means and covariances (M-step). It gives soft assignments and can model elliptical clusters.
  </details>
- [ ] **You identified four customer types and want to find users similar to each type. Which algorithm?** ([answer in ml-core-notes](https://github.com/yash9614/ml-core-notes/blob/main/interview/interview_qa_2020_pdf.md#p51-you-identified-four-individual-types-and-want-to-find-users-similar-to-each-type-which-algorithm))
  <details><summary>Answer</summary>

  If the four types are known labelled examples, this is a supervised similarity or classification task (e.g. KNN or a classifier). If the types came from clustering, assign users to the nearest cluster centroid using the same preprocessing. Clarify which case applies before answering.
  </details>
- [ ] **How do you cluster mixed numeric and categorical data?**
  <details><summary>Answer</summary>

  Use Gower's distance with hierarchical clustering or PAM, k-prototypes (K-means plus matching dissimilarity for categories), or encode categories carefully and scale. Avoid treating one-hot columns as ordinary Euclidean features without considering their weight.
  </details>

### Day 18 · End-of-day check

Can you explain core, border and noise points in DBSCAN, fit a GMM and choose components by BIC, and turn cluster profiles into business recommendations? If yes, tick the day in the progress table.

---

## Day 19: Dimensionality reduction: PCA and t-SNE

**Phase 6 · Unsupervised learning** · Core

### Day 19 · Source material

- [dapz: dimensionality reduction demo](https://github.com/yash9614/dapz/blob/main/unsupervised_learning/Data%2BScience%2Bin%2BPython%2B-%2BUnsupervised%2BLearning/Slide%20and%20Demo%20Notebooks/section07_dimensionality_reduction_code.ipynb): PCA, interpreting components, t-SNE, PCA/t-SNE with cluster colours.
- [dapz: dimensionality reduction assignments](https://github.com/yash9614/dapz/blob/main/unsupervised_learning/Data%2BScience%2Bin%2BPython%2B-%2BUnsupervised%2BLearning/Course%20Assignment%20Notebooks/section07_dimensionality_reduction_assignments.ipynb) and [solutions](https://github.com/yash9614/dapz/blob/main/unsupervised_learning/Data%2BScience%2Bin%2BPython%2B-%2BUnsupervised%2BLearning/Course%20Assignment%20Notebooks/section07_dimensionality_reduction_solutions.ipynb).
- [ml-core-notes: anomaly detection and PCA, PCA intuition](https://github.com/yash9614/ml-core-notes/blob/main/notes/11-anomaly-and-pca.md#pca--intuition) and [code 12 PCA](https://github.com/yash9614/ml-core-notes/blob/main/code/12_pca.py).
- [ml-core-notes: ML maths, PCA](https://github.com/yash9614/ml-core-notes/blob/main/docs/ML_MATH.md#15-pca-covariance-eigenvectors-svd).
- [ml-core-notes: worked examples, PCA of a 2-by-2 covariance matrix](https://github.com/yash9614/ml-core-notes/blob/main/docs/WORKED_EXAMPLES.md#6-pca-of-a-2-by-2-covariance-matrix).
- [ml-core-notes: unsupervised learning (book ch. 7), PCA](https://github.com/yash9614/ml-core-notes/blob/main/docs/book_notes/practical_statistics_for_data_scientists/ch7-unsupervised-learning.md#principal-components-analysis).
- [ml-core-notes: advanced interview Q&A, dimensionality reduction](https://github.com/yash9614/ml-core-notes/blob/main/interview/ml_interview_qa_advanced.md#dimensionality-reduction-and-feature-selection).

### Day 19 · Specific concepts & formulas

- [ ] **PCA idea:** find orthogonal directions of maximum variance. The principal components are eigenvectors of the covariance matrix $\Sigma v = \lambda v$, or come from the SVD of the centered data matrix $X = U S V^\top$.
- [ ] **Explained variance ratio:** $\lambda_k / \sum_j \lambda_j$; choose the number of components by cumulative explained variance (e.g. 90–95%) or a scree plot.
- [ ] **Loadings:** components of the eigenvectors; large absolute loadings show which original features drive a component, used to interpret it.
- [ ] **Scaling before PCA:** PCA on the covariance matrix is dominated by high-variance features; standardize first unless features share units and scale.
- [ ] **PCA in pipelines:** fit PCA on training data only; principal component regression uses components as predictors to handle collinearity.
- [ ] **t-SNE:** nonlinear embedding that preserves local neighbourhoods for visualization; distances between clusters and cluster sizes in the plot are not meaningful, and results depend on perplexity and seed. Do not use t-SNE coordinates as model features without care.

### Day 19 · Must-dos (hands-on production practice)

- [ ] Work through the dapz [dimensionality reduction demo](https://github.com/yash9614/dapz/blob/main/unsupervised_learning/Data%2BScience%2Bin%2BPython%2B-%2BUnsupervised%2BLearning/Slide%20and%20Demo%20Notebooks/section07_dimensionality_reduction_code.ipynb) and complete the [assignments](https://github.com/yash9614/dapz/blob/main/unsupervised_learning/Data%2BScience%2Bin%2BPython%2B-%2BUnsupervised%2BLearning/Course%20Assignment%20Notebooks/section07_dimensionality_reduction_assignments.ipynb) before checking solutions.
- [ ] Run [ml-core-notes code 12](https://github.com/yash9614/ml-core-notes/blob/main/code/12_pca.py) and compare PCA from covariance eigenvectors, SVD and sklearn.
- [ ] Compute PCA by hand for a 2-by-2 covariance matrix and check with NumPy.
- [ ] Plot explained variance and cumulative explained variance for the dapz cereal data; interpret the first two components from their loadings.
- [ ] Visualize K-means clusters on PCA and t-SNE plots, and write down what each view shows and what it can mislead you about.
- [ ] Compare PCA with and without standardization.

### Day 19 · 🎯 Interview questions

- [ ] **Explain PCA in simple terms.**
  <details><summary>Answer</summary>

  PCA rotates the data to new orthogonal axes (principal components) ordered by how much variance they capture. Keeping the first few components reduces dimensions while preserving most variance, which helps visualization, removes redundancy and speeds up models. Components are linear combinations of the original features.
  </details>
- [ ] **Why standardize features before PCA?**
  <details><summary>Answer</summary>

  PCA maximizes variance. Features with larger scales have larger variances and dominate the components. Standardizing puts features on comparable scales so each can contribute.
  </details>
- [ ] **How do you choose the number of principal components?**
  <details><summary>Answer</summary>

  Use a scree plot (look for an elbow), cumulative explained variance thresholds such as 90–95%, cross-validated downstream performance if PCA feeds a model, or two or three components for visualization.
  </details>
- [ ] **What is the difference between PCA and t-SNE?**
  <details><summary>Answer</summary>

  PCA is linear, deterministic, fast, and preserves global variance; its components can be interpreted and applied to new data. t-SNE is nonlinear and focuses on preserving local neighbourhoods for visualization; it is slower, stochastic, sensitive to perplexity, and distances between clusters in the plot are not reliable.
  </details>

### Day 19 · End-of-day check

Can you compute PCA for a small covariance matrix, interpret loadings and explained variance, and explain when t-SNE plots mislead? If yes, tick the day in the progress table.

---

## Day 20: Anomaly detection, recommender systems and association rules

**Phase 6 · Unsupervised learning** · Anomaly detection core; recommenders and association rules stretch

### Day 20 · Source material

- [dapz: anomaly detection demo](https://github.com/yash9614/dapz/blob/main/unsupervised_learning/Data%2BScience%2Bin%2BPython%2B-%2BUnsupervised%2BLearning/Slide%20and%20Demo%20Notebooks/section06_anomaly_detection_code.ipynb) and [assignments](https://github.com/yash9614/dapz/blob/main/unsupervised_learning/Data%2BScience%2Bin%2BPython%2B-%2BUnsupervised%2BLearning/Course%20Assignment%20Notebooks/section06_anomaly_detection_assignments.ipynb).
- [dapz: recommenders demo](https://github.com/yash9614/dapz/blob/main/unsupervised_learning/Data%2BScience%2Bin%2BPython%2B-%2BUnsupervised%2BLearning/Slide%20and%20Demo%20Notebooks/section08_recommenders_code.ipynb), [assignments](https://github.com/yash9614/dapz/blob/main/unsupervised_learning/Data%2BScience%2Bin%2BPython%2B-%2BUnsupervised%2BLearning/Course%20Assignment%20Notebooks/section08_recommenders_assignments.ipynb) and [recommender project](https://github.com/yash9614/dapz/blob/main/unsupervised_learning/Data%2BScience%2Bin%2BPython%2B-%2BUnsupervised%2BLearning/Course%20Assignment%20Notebooks/section09_recommender_project.ipynb).
- [ml-core-notes: anomaly detection and PCA](https://github.com/yash9614/ml-core-notes/blob/main/notes/11-anomaly-and-pca.md).
- [st_aats1: clustering and anomaly detection, Isolation Forest](https://github.com/yash9614/st_aats1/blob/main/clustering_anomaly_detection.md#isolation-forest-anomaly-detection).
- [dapz: Maven ML Demos workbook](https://github.com/yash9614/dapz/blob/main/Natural%20Language%20Processing%20in%20Python/Maven_ML_Demos_COMPLETE.xlsx): *Apriori*, *Markov Chain* and *Outlier Detection* sheets.
- [ml-core-notes: 2020 interview Q&A, unsupervised learning and recommender systems](https://github.com/yash9614/ml-core-notes/blob/main/interview/interview_qa_2020_pdf.md#recommender-systems).

### Day 20 · Specific concepts & formulas

- [ ] **Anomaly vs outlier:** outliers are extreme values in one variable; anomalies are unusual combinations or patterns, possibly across many variables.
- [ ] **Isolation Forest:** isolates points with random splits; anomalies need fewer splits, giving shorter average path lengths and higher anomaly scores. `contamination` sets the expected anomaly share.
- [ ] **Local Outlier Factor (LOF):** compares a point's local density with its neighbours' densities; good for local anomalies.
- [ ] **DBSCAN noise** and distance-based methods (nearest-neighbor distance) as anomaly signals.
- [ ] **Evaluating anomaly detection:** labels are rare; use precision at $k$, review by domain experts, and tune thresholds to investigation capacity.
- [ ] **Content-based filtering:** recommend items similar to those a user liked, using item features and cosine similarity $\cos(\theta) = \frac{x^\top z}{\|x\|\|z\|}$.
- [ ] **Collaborative filtering:** user-item matrix factorized with TruncatedSVD or similar; recommend by predicted ratings; cold start for new users or items.
- [ ] **Association rules:** support $\operatorname{supp}(A \Rightarrow B) = P(A \cap B)$, confidence $\operatorname{conf}(A \Rightarrow B) = P(B \mid A)$, lift $= \frac{P(A \cap B)}{P(A)P(B)}$; lift $> 1$ means positive association. Apriori prunes itemsets below minimum support.

### Day 20 · Must-dos (hands-on production practice)

- [ ] Work through the dapz [anomaly detection demo](https://github.com/yash9614/dapz/blob/main/unsupervised_learning/Data%2BScience%2Bin%2BPython%2B-%2BUnsupervised%2BLearning/Slide%20and%20Demo%20Notebooks/section06_anomaly_detection_code.ipynb) and complete the [assignments](https://github.com/yash9614/dapz/blob/main/unsupervised_learning/Data%2BScience%2Bin%2BPython%2B-%2BUnsupervised%2BLearning/Course%20Assignment%20Notebooks/section06_anomaly_detection_assignments.ipynb) (Isolation Forest and DBSCAN).
- [ ] Compare anomalies flagged by Isolation Forest, LOF and DBSCAN on the same data; inspect overlap and profile a few flagged rows.
- [ ] **Stretch:** complete the dapz [recommenders assignments](https://github.com/yash9614/dapz/blob/main/unsupervised_learning/Data%2BScience%2Bin%2BPython%2B-%2BUnsupervised%2BLearning/Course%20Assignment%20Notebooks/section08_recommenders_assignments.ipynb) and the [recommender project](https://github.com/yash9614/dapz/blob/main/unsupervised_learning/Data%2BScience%2Bin%2BPython%2B-%2BUnsupervised%2BLearning/Course%20Assignment%20Notebooks/section09_recommender_project.ipynb).
- [ ] **Stretch:** on the Maven *Apriori* sheet, compute support, confidence and lift for two item pairs by hand.
- [ ] Write how you would monitor an anomaly detector in production: alert volume, review feedback and drift in anomaly scores.

### Day 20 · 🎯 Interview questions

- [ ] **How does Isolation Forest detect anomalies?**
  <details><summary>Answer</summary>

  It builds random trees that split on random features and thresholds. Anomalies are easier to isolate, so they have shorter average path lengths and higher anomaly scores. It scales well to large, high-dimensional data.
  </details>
- [ ] **What is the difference between collaborative filtering and content-based filtering?** ([answer in ml-core-notes](https://github.com/yash9614/ml-core-notes/blob/main/interview/interview_qa_2020_pdf.md#p35-collaborative-filtering-vs-content-based-filtering))
  <details><summary>Answer</summary>

  Collaborative filtering uses patterns of user–item interactions (users with similar behaviour like similar items) and needs interaction history. Content-based filtering uses item (or user) attributes to recommend similar items and can handle new items with known features. Hybrid systems combine both and help with cold start.
  </details>
- [ ] **Define support, confidence and lift.** ([answer in ml-core-notes](https://github.com/yash9614/ml-core-notes/blob/main/interview/interview_qa_2020_pdf.md#p32-what-is-association-rule-mining))
  <details><summary>Answer</summary>

  Support is the share of transactions containing the itemset. Confidence is the share of transactions with the antecedent that also contain the consequent. Lift divides confidence by the consequent's overall frequency; above 1 means the items co-occur more than chance.
  </details>
- [ ] **How would you evaluate an anomaly detection system without labels?**
  <details><summary>Answer</summary>

  Review top-scored anomalies with domain experts, track precision among reviewed alerts, check stability across time windows and parameter settings, inject synthetic anomalies as a sanity check, and monitor alert volume against investigation capacity.
  </details>

### Day 20 · End-of-day check

Can you explain Isolation Forest and LOF, compute support, confidence and lift, and describe content-based vs collaborative filtering and cold start? If yes, tick the day in the progress table.

---


## Day 21: A/B testing, experiments, causal inference and uplift

**Phase 7 · Experiments, causality, time series and text** · Core for product and decision-science roles

### Day 21 · Source material

- [st_aats1: A/B testing](https://github.com/yash9614/st_aats1/blob/main/ab_testing.md): design, power, variance reduction, network effects, testing model versions.
- [st_aats1: causal inference practical](https://github.com/yash9614/st_aats1/blob/main/causal_inference_practical.md) and [production experimentation](https://github.com/yash9614/st_aats1/blob/main/production_experimentation.md).
- [st_aats1: Bayesian intuition](https://github.com/yash9614/st_aats1/blob/main/bayesian_intuition.md).
- [st_aats1: code 06 power, sample size and bandits](https://github.com/yash9614/st_aats1/blob/main/code/06_power_sample_size_bandit.py).
- [ml-core-notes: causal inference and uplift](https://github.com/yash9614/ml-core-notes/blob/main/notes/19-causal-inference-and-uplift.md).
- [ml-core-notes: code 19 calibration, rare class and uplift](https://github.com/yash9614/ml-core-notes/blob/main/code/19_calibration_rare_class_and_uplift.py).
- [ml-core-notes: statistics interview Q&A, A/B testing](https://github.com/yash9614/ml-core-notes/blob/main/interview/statistics_interview_qa.md#ab-testing-and-experiments).
- [dapz: Maven ML Demos workbook](https://github.com/yash9614/dapz/blob/main/Natural%20Language%20Processing%20in%20Python/Maven_ML_Demos_COMPLETE.xlsx): *Intervention Analysis* sheet (before/after comparison of conversion rate).

### Day 21 · Specific concepts & formulas

- [ ] **Randomized experiments:** random assignment balances confounders in expectation, so differences in outcomes can be attributed to the treatment.
- [ ] **Two-proportion z-test:** $z = \frac{\hat{p}_1 - \hat{p}_2}{\sqrt{\hat{p}(1-\hat{p})(1/n_1 + 1/n_2)}}$ with pooled $\hat{p}$; CI for the difference uses the unpooled SE.
- [ ] **Power and sample size:** sample size grows with variance and with smaller minimum detectable effects; for proportions per arm roughly $n \approx \frac{(z_{1-\alpha/2} + z_{1-\beta})^2 (p_1(1-p_1) + p_2(1-p_2))}{(p_1 - p_2)^2}$.
- [ ] **Experiment pitfalls:** peeking (repeated testing inflates false positives), sample ratio mismatch, novelty effects, multiple metrics without correction, interference between units, stopping early.
- [ ] **Variance reduction:** CUPED adjusts outcomes with pre-experiment data; stratification helps too.
- [ ] **Causal inference from observational data:** confounding, DAGs, selection bias, matching, regression adjustment, difference-in-differences, instrumental variables, regression discontinuity.
- [ ] **Uplift modeling:** estimate the individual treatment effect $\tau(x) = E[Y \mid T=1, x] - E[Y \mid T=0, x]$ with two-model (T-learner), single-model with interactions, or uplift trees; evaluate with uplift/Qini curves.
- [ ] **Testing model versions in production:** A/B or interleaving compares business metrics, not just offline scores; shadow mode tests serving without affecting users.

### Day 21 · Must-dos (hands-on production practice)

- [ ] Run [st_aats1 code 06](https://github.com/yash9614/st_aats1/blob/main/code/06_power_sample_size_bandit.py) and compute the sample size for a conversion lift from 10% to 11% at 80% power.
- [ ] Simulate peeking: run repeated A/B tests under the null and check significance daily; record the inflated false-positive rate.
- [ ] Design an experiment to test a new model version: unit of randomization, primary metric, guardrail metrics, sample size, duration, stopping rule and analysis.
- [ ] Run the uplift part of [ml-core-notes code 19](https://github.com/yash9614/ml-core-notes/blob/main/code/19_calibration_rare_class_and_uplift.py) and explain why targeting by predicted outcome differs from targeting by uplift.
- [ ] Read the *Intervention Analysis* sheet and explain why a before/after comparison is weaker evidence than a randomized experiment.

### Day 21 · 🎯 Interview questions

- [ ] **How do you know an A/B test is trustworthy?** ([answer in st_aats1](https://github.com/yash9614/st_aats1/blob/main/statistics_interview_answers.md#ab-testing-trustworthiness))
  <details><summary>Answer</summary>

  Check correct randomization and sample ratio mismatch, adequate sample size and power decided in advance, no peeking or early stopping without correction, consistent tracking, no interference between groups, and guardrail metrics. Report effect sizes with confidence intervals, not only p-values.
  </details>
- [ ] **What is peeking and why is it a problem?**
  <details><summary>Answer</summary>

  Peeking means checking results repeatedly and stopping when significant. Each look is another chance for a false positive, so the overall Type I error becomes much larger than $\alpha$. Use a fixed horizon, sequential testing methods, or alpha spending.
  </details>
- [ ] **Why does randomization let us estimate causal effects?**
  <details><summary>Answer</summary>

  Random assignment makes treatment independent of confounders, observed or not, in expectation. Differences in outcomes between groups can then be attributed to the treatment rather than pre-existing differences.
  </details>
- [ ] **What is uplift modeling and when is it useful?**
  <details><summary>Answer</summary>

  Uplift modeling estimates how much an action changes an individual's outcome, not just the outcome. It targets "persuadables" in marketing or retention, avoiding spend on people who would act anyway or react negatively. It needs randomized treatment and control data to train and evaluate.
  </details>

### Day 21 · End-of-day check

Can you size an A/B test, list experiment pitfalls, explain confounding, and describe uplift modeling? If yes, tick the day in the progress table.

---

## Day 22: Time series basics for ML and forecasting

**Phase 7 · Experiments, causality, time series and text** · Stretch

### Day 22 · Source material

- [ml-core-notes: time series basics for ML](https://github.com/yash9614/ml-core-notes/blob/main/notes/20-time-series-basics-for-ml.md).
- [st_aats1: time series fundamentals](https://github.com/yash9614/st_aats1/blob/main/time_series_fundamentals.md).
- [dapz: Maven ML Demos workbook](https://github.com/yash9614/dapz/blob/main/Natural%20Language%20Processing%20in%20Python/Maven_ML_Demos_COMPLETE.xlsx): *Auto Correlation*, *One-Hot Encoding*, *Seasonality + Trend*, *Smoothing* and *Non-Linear Trend* sheets.
- [ml-core-notes: 2020 interview Q&A, time-series cross-validation](https://github.com/yash9614/ml-core-notes/blob/main/interview/interview_qa_2020_pdf.md#p54-which-cross-validation-should-you-use-for-time-series).

### Day 22 · Specific concepts & formulas

- [ ] **Components:** trend, seasonality, cycles and remainder; additive $y_t = T_t + S_t + R_t$ or multiplicative $y_t = T_t \cdot S_t \cdot R_t$.
- [ ] **Stationarity:** constant mean, variance and autocovariance over time; many classical models assume it; differencing and transforms help.
- [ ] **Autocorrelation:** $\rho_k = \operatorname{Corr}(y_t, y_{t-k})$; seasonal lags show strong autocorrelation.
- [ ] **Time-based validation:** never shuffle; use a holdout at the end and rolling or expanding-window backtesting (`TimeSeriesSplit`).
- [ ] **Features:** lag features, rolling means and standard deviations, calendar features, one-hot encoded months; compute rolling features using only past values to avoid leakage.
- [ ] **Baselines:** naive (last value), seasonal naive, moving averages and smoothing; a model must beat them.
- [ ] **Forecast metrics:** MAE, RMSE, MAPE $= \frac{100\%}{n}\sum \left|\frac{y_t - \hat{y}_t}{y_t}\right|$ (undefined or unstable when $y_t = 0$), and scaled errors.

### Day 22 · Must-dos (hands-on production practice)

- [ ] Explore the Maven *Auto Correlation* and *Seasonality + Trend* sheets and identify seasonal lags and trend.
- [ ] Build lag and rolling features for a time series, making sure each feature uses only past data.
- [ ] Backtest naive, seasonal naive and a regression with seasonal dummies using expanding windows; compare MAE and RMSE.
- [ ] Show how a random shuffle split gives an optimistic score compared with a time-based split.
- [ ] Plot residuals over time and check for remaining autocorrelation.

### Day 22 · 🎯 Interview questions

- [ ] **Which cross-validation should you use for time series?** ([answer in ml-core-notes](https://github.com/yash9614/ml-core-notes/blob/main/interview/interview_qa_2020_pdf.md#p54-which-cross-validation-should-you-use-for-time-series))
  <details><summary>Answer</summary>

  Use forward-chaining validation: train on past data and validate on the next period, rolling or expanding the window. Random k-fold lets the model learn from the future and gives optimistic scores.
  </details>
- [ ] **What is stationarity and why does it matter?**
  <details><summary>Answer</summary>

  A stationary series has statistical properties (mean, variance, autocorrelation) that do not change over time. Many forecasting models assume it; trends and seasonality make a series non-stationary. Differencing, seasonal differencing and transformations can help.
  </details>
- [ ] **How can feature engineering leak the future in time series?**
  <details><summary>Answer</summary>

  Centered rolling windows, scaling fitted on the full series, using target values from the forecast period, or aggregations that include future records all leak. Compute features with past-only windows and fit preprocessing on training periods only.
  </details>
- [ ] **Why compare forecasts with a naive baseline?**
  <details><summary>Answer</summary>

  Naive and seasonal naive forecasts are simple and often strong. If a complex model cannot beat them in backtesting, it is not adding value.
  </details>

### Day 22 · End-of-day check

Can you decompose a series, set up expanding-window backtests, and spot future leakage in time-series features? If yes, tick the day in the progress table.

---

## Day 23: Text features, text classification and topic modeling

**Phase 7 · Experiments, causality, time series and text** · Stretch

### Day 23 · Source material

- [dapz: text preprocessing demo](https://github.com/yash9614/dapz/blob/main/Natural%20Language%20Processing%20in%20Python/Course%20Materials/Slide%20and%20Demo%20Notebooks/section3_text_preprocessing_code.ipynb) and [assignments](https://github.com/yash9614/dapz/blob/main/Natural%20Language%20Processing%20in%20Python/Course%20Materials/Course%20Assignment%20Notebooks/section3_assignments.ipynb).
- [dapz: NLP with machine learning demo](https://github.com/yash9614/dapz/blob/main/Natural%20Language%20Processing%20in%20Python/Course%20Materials/Slide%20and%20Demo%20Notebooks/section4_nlp_with_machine_learning_code.ipynb) and [assignments](https://github.com/yash9614/dapz/blob/main/Natural%20Language%20Processing%20in%20Python/Course%20Materials/Course%20Assignment%20Notebooks/section4_assignments.ipynb): sentiment analysis, text classification, topic modeling with NMF.
- [dapz: Hugging Face transformers demo](https://github.com/yash9614/dapz/blob/main/Natural%20Language%20Processing%20in%20Python/Course%20Materials/Slide%20and%20Demo%20Notebooks/section7_hugging_face_transformers_code.ipynb): embeddings and document similarity.
- [ml-core-notes: Naive Bayes](https://github.com/yash9614/ml-core-notes/blob/main/notes/06-naive-bayes.md).
- [ml-core-notes: coding concepts, cosine similarity](https://github.com/yash9614/ml-core-notes/blob/main/notes/13-coding-concepts.md#cosine-similarity).
- [dapz: Maven ML Demos workbook](https://github.com/yash9614/dapz/blob/main/Natural%20Language%20Processing%20in%20Python/Maven_ML_Demos_COMPLETE.xlsx): *Sentiment Analysis* sheet (bag of words with logistic regression).

### Day 23 · Specific concepts & formulas

- [ ] **Text preprocessing:** lowercasing, removing punctuation, tokenization, stop-word removal, stemming vs lemmatization; keep negation words when sentiment matters.
- [ ] **Bag of words and count vectors:** document-term matrix of counts; n-grams capture short phrases.
- [ ] **TF-IDF:** $\operatorname{tfidf}(t, d) = \operatorname{tf}(t, d) \cdot \log\frac{N}{\operatorname{df}(t)}$ (variants add smoothing); downweights terms common across documents.
- [ ] **Text classifiers:** multinomial Naive Bayes and logistic regression with TF-IDF are strong, fast baselines; linear SVM also works well.
- [ ] **Topic modeling:** NMF factorizes the TF-IDF matrix into document-topic and topic-term matrices; LDA is a probabilistic alternative.
- [ ] **Embeddings and similarity:** dense vectors from pretrained models; cosine similarity compares documents.
- [ ] **Leakage in text pipelines:** fit vectorizers on training text only; duplicate or near-duplicate documents across splits inflate scores.

### Day 23 · Must-dos (hands-on production practice)

- [ ] Complete the dapz [text preprocessing assignments](https://github.com/yash9614/dapz/blob/main/Natural%20Language%20Processing%20in%20Python/Course%20Materials/Course%20Assignment%20Notebooks/section3_assignments.ipynb) and [NLP with ML assignments](https://github.com/yash9614/dapz/blob/main/Natural%20Language%20Processing%20in%20Python/Course%20Materials/Course%20Assignment%20Notebooks/section4_assignments.ipynb).
- [ ] Build a `Pipeline` of `TfidfVectorizer` and `LogisticRegression`, compare with multinomial Naive Bayes, and inspect the most informative words per class.
- [ ] Fit NMF topics on the reviews and label each topic; combine topics with sentiment as in the demo.
- [ ] Check for duplicate texts across train and test splits.
- [ ] **Stretch:** compute document similarity with transformer embeddings from the Hugging Face demo.

### Day 23 · 🎯 Interview questions

- [ ] **What is TF-IDF vectorization?** ([answer in ml-core-notes](https://github.com/yash9614/ml-core-notes/blob/main/interview/interview_qa_2020_pdf.md#p11-what-is-tf-idf-vectorization))
  <details><summary>Answer</summary>

  TF-IDF weights a term by how often it appears in a document (term frequency) and how rare it is across documents (inverse document frequency). Common words get low weights, and distinctive words get high weights, producing features useful for classification and similarity.
  </details>
- [ ] **How would you design an email spam filter?** ([answer in ml-core-notes](https://github.com/yash9614/ml-core-notes/blob/main/interview/interview_qa_2020_pdf.md#p26-how-would-you-design-an-email-spam-filter))
  <details><summary>Answer</summary>

  Collect labelled emails, clean and tokenize text, build TF-IDF or count features, train a baseline such as Naive Bayes or logistic regression, evaluate with precision and recall (false positives are costly), tune the threshold, deploy, and monitor drift as spam patterns change.
  </details>
- [ ] **Why can cosine similarity be better than Euclidean distance for text?**
  <details><summary>Answer</summary>

  Cosine similarity compares direction, not magnitude, so documents of different lengths with similar word proportions are still similar. Euclidean distance grows with document length.
  </details>
- [ ] **What is topic modeling?**
  <details><summary>Answer</summary>

  An unsupervised technique that discovers latent themes in a collection of documents, representing each document as a mixture of topics and each topic by its top words. NMF and LDA are common methods.
  </details>

### Day 23 · End-of-day check

Can you build a TF-IDF text classification pipeline without leakage, explain TF-IDF weights, and interpret NMF topics? If yes, tick the day in the progress table.

---

## Day 24: Feature engineering, encoding and feature selection for production

**Bridge to Phase 8 · Production ML** · Core for production work

### Day 24 · Source material

- [ml-core-notes: Codebasics feature engineering](https://github.com/yash9614/ml-core-notes/blob/main/notes/codebasics/feature-engineering.md): feature selection with correlation and VIF.
- [ml-core-notes: practical workflow, preprocessing patterns](https://github.com/yash9614/ml-core-notes/blob/main/notes/practical-workflow.md#from-the-reference-course-preprocessing-patterns-from-the-practical-notebooks).
- [ml-core-notes: common pitfalls](https://github.com/yash9614/ml-core-notes/blob/main/docs/COMMON_PITFALLS.md).
- [dapz: preparing for modeling demo](https://github.com/yash9614/dapz/blob/main/Natural%20Language%20Processing%20in%20Python/Data%2BScience%2Bin%2BPython%2B-%2BData%2BPrep%2B%26%2BEDA/Slide%20and%20Demo%20Notebooks/section08_preparing_for_modeling_code.ipynb).
- [dapz: unsupervised data prep demo, feature engineering and selection](https://github.com/yash9614/dapz/blob/main/unsupervised_learning/Data%2BScience%2Bin%2BPython%2B-%2BUnsupervised%2BLearning/Slide%20and%20Demo%20Notebooks/section03_data_prep_code.ipynb).
- [ml-core-notes: advanced interview Q&A, data preparation and leakage](https://github.com/yash9614/ml-core-notes/blob/main/interview/ml_interview_qa_advanced.md#data-preparation-and-leakage).
- [st_aats1: statistics pitfalls, regression](https://github.com/yash9614/st_aats1/blob/main/statistics_pitfalls.md#regression).

### Day 24 · Specific concepts & formulas

- [ ] **Feature engineering types:** transformations (log, Box-Cox), combinations and ratios, aggregations per entity, datetime features, binning, domain features, text and interaction features.
- [ ] **Encoding choices:** one-hot for low-cardinality nominal features, ordinal encoding for ordered features, target/mean encoding with cross-fitting or smoothing to avoid leakage, frequency or hashing for high cardinality.
- [ ] **Feature selection families:** filter methods (correlation, chi-square, mutual information), wrapper methods (recursive feature elimination), embedded methods (lasso, tree importance). Selection must happen inside CV.
- [ ] **Correlation and VIF filters:** drop one of a highly correlated pair; $\text{VIF}_j = 1/(1-R_j^2)$.
- [ ] **Availability at prediction time:** every feature must be computable when the prediction is made; check timestamps and upstream data delays.
- [ ] **Training-serving skew:** the same transformation code and fitted parameters must be used in training and serving; custom transformers should subclass `BaseEstimator` and `TransformerMixin`.
- [ ] **High-dimensional data:** when $p \gg n$, use regularization, dimensionality reduction or careful selection; too many features compared to observations invites overfitting.

### Day 24 · Must-dos (hands-on production practice)

- [ ] Write a custom sklearn transformer (e.g. ratio features or datetime features) and include it in a `Pipeline`.
- [ ] Compare one-hot, ordinal and target encoding on a dataset with a high-cardinality categorical feature; implement target encoding with cross-fitting and show the leakage from naive target encoding.
- [ ] Run feature selection with mutual information and with lasso inside CV, and compare with selection done before splitting.
- [ ] Build a feature availability table: feature, source, computation, available at prediction time (yes/no), leakage risk.
- [ ] Use VIF to remove multicollinear features from a linear model and compare coefficient stability.

### Day 24 · 🎯 Interview questions

- [ ] **Why does one-hot encoding increase dimensionality while label encoding does not?** ([answer in ml-core-notes](https://github.com/yash9614/ml-core-notes/blob/main/interview/interview_qa_2020_pdf.md#p8-why-does-one-hot-encoding-increase-dimensionality-while-label-encoding-does-not))
  <details><summary>Answer</summary>

  One-hot encoding creates one binary column per category (or one fewer), so dimensionality grows with the number of categories. Label encoding maps categories to integers in a single column, but imposes an artificial order that many models misinterpret.
  </details>
- [ ] **What is target leakage in target encoding and how do you prevent it?**
  <details><summary>Answer</summary>

  Replacing a category with the mean target computed on all rows lets each row's own target influence its feature, inflating validation scores. Prevent it with out-of-fold (cross-fitted) encoding, smoothing towards the global mean, and computing encodings from training folds only.
  </details>
- [ ] **You have too many features compared to observations. What do you do?** ([answer in ml-core-notes](https://github.com/yash9614/ml-core-notes/blob/main/interview/codebasics_interview_qa_answers.md#i2-too-many-features-compared-to-observations))
  <details><summary>Answer</summary>

  Use regularized models (lasso, elastic net, ridge), feature selection inside cross-validation, dimensionality reduction such as PCA, collect more data if possible, and validate carefully because overfitting risk is high.
  </details>
- [ ] **What is training-serving skew?**
  <details><summary>Answer</summary>

  Training-serving skew happens when features are computed differently in training and in production, e.g. different code, stale lookup tables, or preprocessing fitted on different data. Prevent it by packaging preprocessing with the model, using shared feature definitions or a feature store, and testing that offline and online features match.
  </details>

### Day 24 · End-of-day check

Can you choose encodings for different categorical features, prevent leakage in target encoding and feature selection, and document feature availability at prediction time? If yes, tick the day in the progress table.

---


## Day 25: End-to-end production ML architecture and the unsupervised final project

**Phase 8 · Production ML, auditing, MLOps and interviews** · Core

### Day 25 · Source material

- [ml-core-notes: end-to-end ML projects](https://github.com/yash9614/ml-core-notes/blob/main/notes/17-end-to-end-ml-projects.md): modular layout, training and prediction pipelines, Flask and FastAPI serving, experiment tracking.
- [ml-core-notes: Codebasics ML project lifecycle](https://github.com/yash9614/ml-core-notes/blob/main/notes/codebasics/ml-project-lifecycle.md).
- [ml-core-notes: practical workflow, industrial relevance](https://github.com/yash9614/ml-core-notes/blob/main/notes/practical-workflow.md#industrial-relevance).
- [dapz: unsupervised learning final project](https://github.com/yash9614/dapz/blob/main/unsupervised_learning/Data%2BScience%2Bin%2BPython%2B-%2BUnsupervised%2BLearning/Course%20Assignment%20Notebooks/section11_final_project.ipynb) and [solutions](https://github.com/yash9614/dapz/blob/main/unsupervised_learning/Data%2BScience%2Bin%2BPython%2B-%2BUnsupervised%2BLearning/Course%20Assignment%20Notebooks/section11_final_project_solutions.ipynb): employee segmentation with K-means and PCA.
- [ml-core-notes: case-study interview Q&A, framework](https://github.com/yash9614/ml-core-notes/blob/main/interview/case_study_interview_qa.md#a-framework-for-case-questions).
- [st_aats1: industry readiness checklist](https://github.com/yash9614/st_aats1/blob/main/industry_readiness_checklist.md).

### Day 25 · Specific concepts & formulas

- [ ] **Modular project layout:** ingestion → validation → transformation → training → evaluation → saved artifacts → prediction pipeline → API; configuration separate from code; logging and custom exceptions.
- [ ] **Reproducible training:** fixed random seeds, pinned package versions, versioned data snapshots, config files, and a single command that reruns training.
- [ ] **Experiment tracking:** log parameters, metrics, artifacts, data version and code version for every run (e.g. MLflow); compare runs before promoting a model.
- [ ] **Model selection for production:** compare against a baseline, consider latency, interpretability, maintenance and cost, not only the metric.
- [ ] **Threshold and decision layer:** separate the model's probability output from the business decision rule, so thresholds can change without retraining.
- [ ] **Error analysis and interpretability:** slice metrics by segment; explain predictions with coefficients, permutation importance or SHAP.
- [ ] **Segmentation deliverable:** the unsupervised final project combines data prep, K-means, PCA visualization, cluster profiling (attrition by cluster) and recommendations.

### Day 25 · Must-dos (hands-on production practice)

- [ ] Complete the dapz [unsupervised final project](https://github.com/yash9614/dapz/blob/main/unsupervised_learning/Data%2BScience%2Bin%2BPython%2B-%2BUnsupervised%2BLearning/Course%20Assignment%20Notebooks/section11_final_project.ipynb) and write recommendations for reducing attrition by segment.
- [ ] Build a supervised project as a modular pipeline: data validation, `ColumnTransformer`, model comparison (baseline, linear/logistic, random forest, gradient boosting), calibration, threshold selection, and saving the full pipeline with `joblib`.
- [ ] Log at least five runs with parameters and metrics (MLflow or a CSV run log) and record the chosen model with reasons.
- [ ] Write an error analysis: metrics by segment, top errors, and hypotheses for causes.
- [ ] Write a model card: purpose, data, metrics with intervals, threshold and cost assumptions, limitations, and monitoring plan.
- [ ] Wrap the saved pipeline in a small prediction function that validates inputs and returns probability and decision.

### Day 25 · 🎯 Interview questions

- [ ] **Walk me through how you would take a model from notebook to production.**
  <details><summary>Answer</summary>

  Frame the problem and metrics, build a reproducible data pipeline with validation, train and compare models with leakage-proof CV, calibrate and choose thresholds, analyse errors, package preprocessing and model together, add tests, serve through batch jobs or an API, track experiments and register versions, then monitor data drift, predictions and performance with a retraining and rollback plan.
  </details>
- [ ] **Why keep configuration, data validation and transformation as separate stages?**
  <details><summary>Answer</summary>

  Separate stages are easier to test, reuse and debug, make failures visible at the right step, and let you rerun only what changed. Configuration outside code lets the same pipeline run in different environments.
  </details>
- [ ] **What should a model card contain?**
  <details><summary>Answer</summary>

  Intended use and users, training and evaluation data, metrics with uncertainty and by segment, threshold and decision logic, ethical or fairness considerations, limitations, version and date, and monitoring and retraining plans.
  </details>
- [ ] **How do you decide whether a more complex model is worth deploying?**
  <details><summary>Answer</summary>

  Compare against the baseline and simpler models with uncertainty, check gains on the business metric, and weigh latency, cost, interpretability, robustness and maintenance. Deploy complexity only if the improvement is meaningful and reliable.
  </details>

### Day 25 · End-of-day check

Can you build a modular, reproducible training pipeline, track experiments, write a model card, and present segmentation results as business recommendations? If yes, tick the day in the progress table.

---

### Portfolio Checkpoint (after Day 25)

> **Pick one earlier project and re-implement it with the production habits from Days 25–27.** Good candidates are the dapz unsupervised final project, the dapz Data Prep & EDA final project, or a supervised model from Days 7–15. Rebuild it with a leakage-proof `Pipeline` + `ColumnTransformer`, the right split for the data, metrics with bootstrap intervals, calibration and a cost-based threshold where relevant, error analysis, a model card, experiment logging, tests and a drift check.
>
> Completing the core track and applying these production habits to 1–2 end-to-end portfolio projects is what bridges self-study to junior/mid ML readiness. Real data messiness, stakeholder communication and deployment constraints come with practice on real projects.

---

## Day 26: Leakage and statistical auditing of ML pipelines

**Phase 8 · Production ML, auditing, MLOps and interviews** · Core

### Day 26 · Source material

- [ml-core-notes: common pitfalls](https://github.com/yash9614/ml-core-notes/blob/main/docs/COMMON_PITFALLS.md).
- [ml-core-notes: code 16 sampling, leakage and experiments](https://github.com/yash9614/ml-core-notes/blob/main/code/16_sampling_leakage_experiments.py).
- [ml-core-notes: case-study interview Q&A, Spot the Bug](https://github.com/yash9614/ml-core-notes/blob/main/interview/case_study_interview_qa.md#spot-the-bug--continued).
- [ml-core-notes: Codebasics Q&A, Spot the Bug scenarios](https://github.com/yash9614/ml-core-notes/blob/main/interview/codebasics_interview_qa_answers.md#spot-the-bug--debugging-scenarios).
- [st_aats1: statistics pitfalls](https://github.com/yash9614/st_aats1/blob/main/statistics_pitfalls.md) and [communicating uncertainty](https://github.com/yash9614/st_aats1/blob/main/communicating_uncertainty.md).
- [st_aats1: which test or method, assumptions checklist](https://github.com/yash9614/st_aats1/blob/main/which_test_or_method.md#7-quick-reference-assumptions-checklist).

### Day 26 · Specific concepts & formulas

- [ ] **Leakage audit checklist:** target leakage, preprocessing before splitting, resampling before splitting, feature selection before splitting, group leakage, temporal leakage, duplicates across splits, and test-set reuse for tuning.
- [ ] **Suspiciously good results:** near-perfect AUC or $R^2$ on real-world problems often signals leakage; check feature importance for features that encode the target.
- [ ] **Statistical audit:** check assumptions behind reported tests and intervals, independence of observations, multiple comparisons, and whether differences between models exceed uncertainty.
- [ ] **Data audit:** schema drift, missingness changes, label quality, class balance changes, sampling bias and representativeness of training data.
- [ ] **Evaluation audit:** metric matches the business goal, threshold chosen on validation data, calibration checked, slices reviewed, confidence intervals reported.
- [ ] **Reproducibility audit:** seeds, versions, data snapshot, environment and code produce the same results.

### Day 26 · Must-dos (hands-on production practice)

- [ ] Take your Day 25 pipeline and deliberately introduce three bugs: scaling before the split, SMOTE before the split, and a leaky feature. Measure the inflated scores, then fix them.
- [ ] Write an audit script that checks duplicate rows across train and test, group overlap, time ordering for temporal data, and that preprocessing is inside the pipeline.
- [ ] Work through the Spot the Bug scenarios in [case-study Q&A](https://github.com/yash9614/ml-core-notes/blob/main/interview/case_study_interview_qa.md#spot-the-bug--continued) and [Codebasics answers](https://github.com/yash9614/ml-core-notes/blob/main/interview/codebasics_interview_qa_answers.md#spot-the-bug--debugging-scenarios).
- [ ] Re-evaluate your final model with bootstrap intervals and a paired comparison against the baseline.
- [ ] Write an audit report: issues found, evidence, fixes and remaining risks.

### Day 26 · 🎯 Interview questions

- [ ] **A model shows 99% AUC in validation but performs poorly in production. What do you check?**
  <details><summary>Answer</summary>

  Look for leakage (features derived from the target or future, preprocessing or resampling before splitting, duplicates or the same entity across splits), a validation set that does not match production data, training-serving skew, and drift. Reproduce the production features offline and compare.
  </details>
- [ ] **Why must oversampling happen inside cross-validation folds?**
  <details><summary>Answer</summary>

  If oversampling happens before splitting, copies of the same minority rows can appear in both training and validation folds, so the model is evaluated on rows it has seen. Resampling only the training part of each fold keeps validation honest.
  </details>
- [ ] **How do you compare two models fairly?**
  <details><summary>Answer</summary>

  Use the same data splits and metric, tune both properly, compare cross-validation means with variability, and use paired tests or paired bootstrap intervals on held-out predictions. Consider calibration, latency and interpretability too.
  </details>
- [ ] **What is the multiple comparisons problem in model selection?**
  <details><summary>Answer</summary>

  Trying many models, features or hyperparameters and reporting the best validation score overstates performance, because the winner benefits partly from chance. Keep a final untouched test set, use nested CV, and be cautious about small differences.
  </details>

### Day 26 · End-of-day check

Can you find and fix common leakage bugs, audit data and evaluation statistically, and write an audit report with evidence? If yes, tick the day in the progress table.

---

## Day 27: MLOps, drift detection, monitoring and serving

**Phase 8 · Production ML, auditing, MLOps and interviews** · Core

### Day 27 · Source material

- [ml-core-notes: production ML, feature stores and monitoring](https://github.com/yash9614/ml-core-notes/blob/main/notes/18-production-ml-and-monitoring.md).
- [ml-core-notes: end-to-end ML projects, network security project](https://github.com/yash9614/ml-core-notes/blob/main/notes/17-end-to-end-ml-projects.md#project-2-network-security-classification-fastapi-tracking).
- [ml-core-notes: Codebasics lifecycle, monitoring and MLOps feedback](https://github.com/yash9614/ml-core-notes/blob/main/notes/codebasics/ml-project-lifecycle.md#monitoring-and-mlops-feedback).
- [ml-core-notes: 2020 interview Q&A, deployment, scale and maintenance](https://github.com/yash9614/ml-core-notes/blob/main/interview/interview_qa_2020_pdf.md#deployment-scale-and-maintenance).
- [ml-core-notes: Codebasics answers, serving, orchestration and drift](https://github.com/yash9614/ml-core-notes/blob/main/interview/codebasics_interview_qa_answers.md#a7-designing-an-efficient-and-secure-model-serving-api).
- [st_aats1: A/B testing model versions in production](https://github.com/yash9614/st_aats1/blob/main/ab_testing.md#ab-testing-model-versions-in-production).

### Day 27 · Specific concepts & formulas

- [ ] **Serving patterns:** batch prediction, online REST API (Flask/FastAPI), streaming; latency, throughput and cost trade-offs; serialize preprocessing and model together.
- [ ] **Model registry and versioning:** track model versions, stages (staging, production, archived), lineage and approvals; enable rollback.
- [ ] **CI/CD for ML:** automated tests for data validation, pipeline outputs, model quality thresholds and API responses; reproducible builds.
- [ ] **Data drift:** input distribution changes; measure with Population Stability Index $\text{PSI} = \sum_b (a_b - e_b)\ln\frac{a_b}{e_b}$ (rule of thumb: $<0.1$ little change, $0.1$–$0.25$ moderate, $>0.25$ significant), KS test, or chi-square for categories.
- [ ] **Concept drift and prediction drift:** the relationship between features and target changes; output distribution shifts. Monitor performance when labels arrive, even with delay.
- [ ] **Monitoring with delayed labels:** track proxy metrics, drift and business KPIs until ground truth arrives.
- [ ] **Rollout strategies:** shadow deployment, canary, blue-green and A/B tests of model versions; rollback plan.
- [ ] **Feature stores:** offline and online stores with point-in-time correct joins to avoid leakage and skew.

### Day 27 · Must-dos (hands-on production practice)

- [ ] Write a FastAPI (or Flask) endpoint that loads the saved pipeline, validates the request schema, and returns probability, decision and model version.
- [ ] Add tests: schema validation rejects bad inputs, predictions are deterministic for fixed inputs, probabilities are within [0, 1], and a known input gives the expected output range.
- [ ] Implement PSI for numeric features and compare training data with a simulated drifted batch; also run a KS test.
- [ ] Simulate concept drift by changing the relationship between a feature and the target, and show that input drift checks can miss it while performance monitoring catches it.
- [ ] Write a monitoring plan: metrics, thresholds, alert owners, retraining triggers and rollback steps.
- [ ] Design a canary rollout for a new model version with success and guardrail metrics.
- [ ] **Optional (lightweight MLOps):** log one experiment for a single model with MLflow. Install it with `pip install mlflow`, point it at a local SQLite store with `mlflow.set_tracking_uri("sqlite:///mlflow.db")` (recent MLflow versions, such as 3.x, refuse the `mlruns/` file store unless `MLFLOW_ALLOW_FILE_STORE=true` is set), or use a free DagsHub MLflow server instead. Then, inside `mlflow.start_run()`, call `mlflow.log_params(...)`, `mlflow.log_metrics(...)` and `mlflow.sklearn.log_model(pipeline, "model")`, and open the MLflow UI to compare runs. This lightweight run is enough for interviews; full MLOps platforms are overkill until you have a real model to deploy.

### Day 27 · 🎯 Interview questions

- [ ] **What is the difference between data drift and concept drift?** ([answer in ml-core-notes](https://github.com/yash9614/ml-core-notes/blob/main/interview/codebasics_interview_qa_answers.md#a10-data-drift-and-concept-drift))
  <details><summary>Answer</summary>

  Data drift is a change in the distribution of input features $P(X)$. Concept drift is a change in the relationship between features and target $P(Y \mid X)$. Data drift can be detected without labels; concept drift usually shows up as performance drops once labels are available.
  </details>
- [ ] **How do you monitor a model when ground truth arrives with delay?**
  <details><summary>Answer</summary>

  Monitor input distributions, missing rates, prediction distributions, latency and errors, and business proxy metrics. When labels arrive, compute delayed performance on recent windows. Set alerts and retraining triggers based on these signals.
  </details>
- [ ] **What are canary and blue-green deployments?** ([answer in ml-core-notes](https://github.com/yash9614/ml-core-notes/blob/main/interview/interview_qa_2020_pdf.md#p46-what-are-canary-and-blue-green-deployments))
  <details><summary>Answer</summary>

  Canary deployment sends a small share of traffic to the new model and increases it if metrics are healthy. Blue-green deployment runs old and new versions side by side and switches traffic at once, making rollback fast.
  </details>
- [ ] **How do you design an efficient and secure model-serving API?** ([answer in ml-core-notes](https://github.com/yash9614/ml-core-notes/blob/main/interview/codebasics_interview_qa_answers.md#a7-designing-an-efficient-and-secure-model-serving-api))
  <details><summary>Answer</summary>

  Validate and sanitize inputs, authenticate and authorize callers, rate-limit, load the model once at startup, batch when possible, log requests and predictions without sensitive data, return model version, handle errors gracefully, and monitor latency and failures.
  </details>
- [ ] **How regularly must a model be updated?** ([answer in ml-core-notes](https://github.com/yash9614/ml-core-notes/blob/main/interview/interview_qa_2020_pdf.md#p44-how-regularly-must-a-model-be-updated))
  <details><summary>Answer</summary>

  It depends on how quickly the data and relationships change. Monitor drift and performance and retrain on a schedule or when metrics cross thresholds, validating the new model before promotion.
  </details>

### Day 27 · End-of-day check

Can you serve a model behind a validated API with tests, compute PSI and interpret it, distinguish drift types, and design a safe rollout and rollback? If yes, tick the day in the progress table.

---

## Day 28: Timed ML and statistics case study, and full mock interview

**Phase 8 · Production ML, auditing, MLOps and interviews** · Core

### Day 28 · Source material

- [ml-core-notes: case-study interview Q&A](https://github.com/yash9614/ml-core-notes/blob/main/interview/case_study_interview_qa.md).
- [ml-core-notes: advanced ML interview Q&A](https://github.com/yash9614/ml-core-notes/blob/main/interview/ml_interview_qa_advanced.md).
- [ml-core-notes: book ML questions, scenario questions](https://github.com/yash9614/ml-core-notes/blob/main/interview/book_ml_questions.md#scenario-questions) and [round 2 flashcards](https://github.com/yash9614/ml-core-notes/blob/main/interview/book_ml_questions_round2.md#flashcards).
- [ml-core-notes: coding questions](https://github.com/yash9614/ml-core-notes/blob/main/interview/coding_questions.md).
- [st_aats1: industry round interview Q&A](https://github.com/yash9614/st_aats1/blob/main/interview_qa_industry_round10.md) and [practical interview questions](https://github.com/yash9614/st_aats1/blob/main/practical_interview_questions.md).
- [ml-core-notes: roadmap, self-test](https://github.com/yash9614/ml-core-notes/blob/main/ROADMAP.md#self-test-before-moving-on).
- [ml-core-notes: Kaggle must-try list](https://github.com/yash9614/ml-core-notes/blob/main/kaggle/must-try.md).

### Day 28 · Specific concepts & formulas

- [ ] **Case framework:** clarify the goal and decision, define target and metric, check data and leakage, choose baseline and candidates, design validation, evaluate with uncertainty, plan deployment and monitoring.
- [ ] **Metric choice under constraints:** business costs, class imbalance, latency and interpretability requirements.
- [ ] **Statistical reasoning under pressure:** state assumptions, uncertainty and caveats clearly.
- [ ] **Coding primitives:** confusion matrix, logistic regression gradient, Gini split, cosine similarity, stable softmax.
- [ ] **Communication:** structure answers as claim, reasoning, example, caveat.
- [ ] **Gap review:** list weak topics from the learning log and schedule revisits.

### Day 28 · Must-dos (hands-on production practice)

- [ ] **Timed case study (90 minutes):** pick a dataset (e.g. dapz wholesale clients or employee data, or a Kaggle dataset from the must-try list). Frame the problem, audit data, build a leakage-proof pipeline, compare models, calibrate and choose a threshold, analyse errors, and write a one-page recommendation with monitoring plan.
- [ ] **Mock interview (45–60 minutes):** answer out loud: 5 statistics questions, 8 ML concept questions, 2 case questions and 1 coding primitive, using the linked Q&A banks. Record yourself if possible.
- [ ] Solve two coding primitives from [coding questions](https://github.com/yash9614/ml-core-notes/blob/main/interview/coding_questions.md) without libraries beyond NumPy.
- [ ] Review the learning log and list the five weakest topics with a plan to revisit them.
- [ ] Go through the [Production ML & Statistics Standards Checklist](#production-ml--statistics-standards-checklist) and tick what you can now do unaided.

### Day 28 · 🎯 Interview questions

- [ ] **A product team wants to predict which users will churn next month. How do you approach it?**
  <details><summary>Answer</summary>

  Clarify the decision and definition of churn, define the prediction time and horizon, collect features available at that time, check leakage, build a baseline, train interpretable and tree-based models with time-based validation, evaluate with PR-AUC, calibration and lift, choose a threshold or top-k by retention capacity and costs, then deploy, monitor drift and measure impact with an experiment.
  </details>
- [ ] **How would you explain a model's prediction to a business stakeholder?**
  <details><summary>Answer</summary>

  Start with the decision and the prediction, then explain key drivers using interpretable coefficients, permutation importance or SHAP, show examples and error patterns, state uncertainty and limitations, and avoid causal claims unless supported by experiments.
  </details>
- [ ] **Your model's offline AUC improved but the business metric did not. Why?**
  <details><summary>Answer</summary>

  AUC measures ranking, not decisions at the operating threshold or calibration. The improvement may be within noise, on a non-representative validation set, or offset by threshold, latency or user-behaviour effects. Check threshold metrics, calibration, slices, and run an online experiment.
  </details>
- [ ] **Implement a confusion matrix from scratch and derive precision and recall.**
  <details><summary>Answer</summary>

  Count TP, FP, FN and TN by comparing predicted and true labels. Precision $= TP/(TP+FP)$, recall $= TP/(TP+FN)$. Handle zero denominators explicitly.
  </details>
- [ ] **How do you handle a stakeholder who wants a guarantee that the model is accurate?**
  <details><summary>Answer</summary>

  Explain that predictions carry uncertainty, report metrics with confidence intervals and by segment, describe failure modes and monitoring, and propose a phased rollout with guardrails rather than a guarantee.
  </details>

### Day 28 · End-of-day check

Can you complete an end-to-end case in 90 minutes with a written recommendation, and answer statistics, ML, case and coding questions out loud with clear assumptions and caveats? If yes, tick the day in the progress table.

---


## Production ML & Statistics Standards Checklist

Reference checklist. These boxes are not counted in the progress table.

### Data and leakage hygiene

- [ ] Keep raw data unchanged and version data snapshots used for training.
- [ ] Validate schema, types, ranges, categories, duplicates and missing rates before training and before scoring.
- [ ] Define the prediction time and confirm every feature is available then.
- [ ] Split data before fitting imputers, scalers, encoders, feature selection or resampling; put preprocessing in `Pipeline` / `ColumnTransformer`.
- [ ] Use stratified splits for imbalanced classes, grouped splits when rows share entities, and time-based splits for temporal data.
- [ ] Check for duplicate rows and entity overlap across train, validation and test.
- [ ] Keep the test set untouched until the final evaluation.

### Statistical rigor

- [ ] Choose location, spread and outlier rules that suit the distribution; prefer robust measures for skewed data.
- [ ] State assumptions behind tests and models, and check them (linearity, independence, homoskedasticity, normality of residuals, multicollinearity).
- [ ] Report uncertainty: confidence or bootstrap intervals for metrics and effect sizes.
- [ ] Interpret p-values and confidence intervals correctly; distinguish statistical and practical significance.
- [ ] Correct for multiple comparisons when testing many hypotheses, features or variants.
- [ ] Size experiments with power analysis and avoid peeking, sample ratio mismatch and uncorrected multiple metrics.
- [ ] Separate prediction from causation; use randomized experiments or causal methods for causal claims.

### Modeling and validation

- [ ] Always compare against a simple baseline.
- [ ] Use cross-validation inside training for model and hyperparameter selection.
- [ ] Choose metrics that match the business goal: PR-AUC and recall for rare positives, MAE for outlier-robust regression, lift for targeting.
- [ ] Check calibration and choose thresholds from costs or constraints on validation data.
- [ ] Analyse errors by segment before changing the model.
- [ ] Use interpretability tools (coefficients, permutation importance, SHAP) and remember importance is not causation.
- [ ] Prefer the simplest model that meets the requirements for latency, interpretability and maintenance.

### Reproducibility and MLOps

- [ ] Fix random seeds and pin package versions.
- [ ] Keep configuration separate from code and rerun training with one command.
- [ ] Track experiments: parameters, metrics, artifacts, data and code versions.
- [ ] Register model versions with lineage and approval status.
- [ ] Test data validation, pipeline outputs, model quality thresholds and API behaviour in CI.
- [ ] Save preprocessing and model together as one artifact.

### Serving and monitoring

- [ ] Validate inputs at serving time and return model version with predictions.
- [ ] Monitor data drift (PSI, KS), prediction drift, performance with delayed labels, latency and error rates.
- [ ] Define alert thresholds, owners, retraining triggers and rollback steps.
- [ ] Roll out new models with shadow, canary, blue-green or A/B strategies.
- [ ] Prevent training-serving skew with shared preprocessing and point-in-time correct features.
- [ ] Document the model in a model card.

### Formula quick reference

| Need | Formula |
| --- | --- |
| Sample variance | $s^2 = \frac{1}{n-1}\sum_i (x_i - \bar{x})^2$ |
| Standard error of the mean | $SE = s/\sqrt{n}$ |
| z-score | $z = (x - \mu)/\sigma$ |
| Modified z-score | $M_i = 0.6745\,(x_i - \tilde{x})/\text{MAD}$ |
| Bayes' theorem | $P(A \mid B) = P(B \mid A)P(A)/P(B)$ |
| Normal equation | $\hat{\beta} = (X^\top X)^{-1}X^\top y$ |
| $R^2$ | $1 - SS_{res}/SS_{tot}$ |
| VIF | $1/(1 - R_j^2)$ |
| Ridge | $\text{RSS} + \lambda\sum_j \beta_j^2$ |
| Lasso | $\text{RSS} + \lambda\sum_j \lvert\beta_j\rvert$ |
| Sigmoid | $1/(1 + e^{-z})$ |
| Log loss | $-\frac{1}{n}\sum_i [y_i\log p_i + (1-y_i)\log(1-p_i)]$ |
| Precision / recall | $TP/(TP+FP)$ / $TP/(TP+FN)$ |
| $F_1$ | $2PR/(P+R)$ |
| Entropy | $-\sum_k p_k\log_2 p_k$ |
| Gini | $1 - \sum_k p_k^2$ |
| Bias–variance | $\operatorname{Bias}^2 + \operatorname{Var} + \sigma^2$ |
| K-means inertia | $\sum_k\sum_{x_i \in C_k}\lVert x_i - \mu_k\rVert^2$ |
| Silhouette | $(b - a)/\max(a, b)$ |
| Cosine similarity | $x^\top z / (\lVert x\rVert\,\lVert z\rVert)$ |
| Lift (association rule) | $P(A \cap B)/(P(A)P(B))$ |
| PSI | $\sum_b (a_b - e_b)\ln(a_b/e_b)$ |

## Industry ML practice set

For solved practice alongside this tracker, use the [industry ML practice set](https://github.com/yash9614/ml-core-notes/blob/add-industry-ml-practice/industry_ml_practice.md) in ml-core-notes. It has 18 items with the reference solution directly below each prompt: from-scratch linear regression, logistic regression, a decision tree split, k-means, kNN and Gaussian naive Bayes checked against scikit-learn, plus pipelines, leakage-safe validation, class imbalance, threshold tuning, calibration, permutation importance, business profit thresholds and a model card.

| Tracker days | Practice items |
| --- | --- |
| Days 7 and 10 | M1 linear regression and M2 logistic regression from scratch |
| Days 12-14 and 17 | M3 tree split, M4 k-means, M5 kNN, M6 naive Bayes |
| Days 6 and 26 | M7 pipeline, M8 leakage, M16 time split, M17 grouped split |
| Days 11 and 12 | M9 imbalance, M10 threshold tuning, M11 calibration |
| Days 15 and 24 | M12 impurity versus permutation importance, M18 coefficients |
| Days 25 and 28 | M13 business profit, M14 model card, M15 baseline comparison |
