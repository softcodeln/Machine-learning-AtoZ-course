# Machine Learning A-Z: Course Code (Python & R)

My code for the **[Machine Learning A-Z™](https://www.udemy.com/course/machinelearning/)** course on Udemy (Kirill Eremenko & Hadelin de Ponteves). It implements every major family of classical ML algorithms, plus an introduction to deep learning, in **both Python and R**, with the dataset for each section.

---

## 📂 Course Map

| Part | Topic | Sections |
|------|-------|----------|
| [Part 1](Part%201%20-%20Data%20Preprocessing) | **Data Preprocessing** | Missing data, encoding categorical data, train/test split, feature scaling |
| [Part 2](Part%202%20-%20Regression) | **Regression** | Simple linear · Multiple linear (backward elimination) · Polynomial · SVR · Decision tree · Random forest |
| [Part 3](Part%203%20-%20Classification) | **Classification** | Logistic regression · K-NN · SVM · Kernel SVM · Naive Bayes · Decision tree · Random forest · Evaluating models |
| [Part 4](Part%204%20-%20Clustering) | **Clustering** | K-Means (elbow method) · Hierarchical (dendrogram) |
| [Part 5](Part%205%20-%20Association%20Rule%20Learning) | **Association Rule Learning** | Apriori (Python) · Eclat (R) |
| [Part 6](Part%206%20-%20Reinforcement%20Learning) | **Reinforcement Learning** | Upper Confidence Bound (UCB) · Thompson Sampling, each compared with random selection |
| [Part 7](Part%207%20-%20Natural%20Language%20Processing) | **Natural Language Processing** | Bag-of-words sentiment classification of restaurant reviews |
| [Part 8](Part%208%20-%20Deep%20Learning) | **Deep Learning** | ANN for bank customer churn · CNN that classifies cats vs dogs |
| [Part 9](Part%206%20-%20Reinforcement%20Learning/Part%209%20-%20Dimensionality%20Reduction) | **Dimensionality Reduction** | PCA · LDA · Kernel PCA |
| [Part 10](Part%2010%20-%20Model%20Selection%20%26%20Boosting) | **Model Selection & Boosting** | k-fold cross-validation · Grid search · XGBoost |

> Part 9 is stored inside the Part 6 folder. Copies of the PCA, LDA and Kernel PCA code are also at the top level in [`PCA/`](PCA), [`LDA/`](LDA) and [`Kernel_PCA/`](Kernel_PCA).

---

## 📊 Datasets

| Dataset | Used in | Task |
|---------|---------|------|
| `Data.csv` | Data preprocessing | Country, age and salary → purchased |
| `Salary_Data.csv` | Simple linear regression | Years of experience → salary |
| `50_Startups.csv` | Multiple linear regression | R&D, administration, marketing spend and state → profit |
| `Position_Salaries.csv` | Polynomial regression, SVR, decision tree and random forest regression | Position level → salary |
| `Social_Network_Ads.csv` | All classifiers, Kernel PCA, model selection | Age and salary → bought the SUV |
| `Mall_Customers.csv` | K-Means, hierarchical clustering | Customer segments by income and spending score |
| `Market_Basket_Optimisation.csv` | Apriori, Eclat | Rules for products bought together |
| `Ads_CTR_Optimisation.csv` | UCB, Thompson Sampling | Choosing the ad with the best click-through rate |
| `Restaurant_Reviews.tsv` | NLP | Is the review positive or negative? |
| `Churn_Modelling.csv` | ANN, XGBoost | Will a bank customer leave? |
| `Wine.csv` | PCA, LDA | Wine customer segment |
| `dataset/` (cats & dogs images) | CNN | Image classification |

---

## 🗂️ Section Layout

Most sections look like this:

```
Section N - <Algorithm>/
├── <algorithm>.py                  # Python implementation
├── <algorithm>.R                   # R implementation
├── <dataset>.csv
└── *_template.py / *_template.R    # Reusable data-preprocessing, regression or classification template
```

The classification sections also plot the **decision boundary** on the training and test sets, and print a **confusion matrix**.

---

## 🛠️ Tech Stack

**Python:** NumPy, pandas, Matplotlib, scikit-learn, statsmodels (backward elimination), NLTK (NLP), Keras (ANN/CNN), XGBoost, and `apyori` (included as [`apyori.py`](Part%205%20-%20Association%20Rule%20Learning/Section%2028%20-%20Apriori/apyori.py))

**R:** caTools, ggplot2, e1071, class, rpart, randomForest, ElemStatLearn, cluster, arules, tm, SnowballC, MASS, kernlab, caret, xgboost and h2o (packages vary by section)

---

## 🚀 Running

### Python
```bash
pip install numpy pandas matplotlib scikit-learn statsmodels nltk keras tensorflow xgboost

cd "Part 2 - Regression/Section 4 - Simple Linear Regression"
python simple_linear_regression.py
```
The scripts can also be run a few lines at a time in an IDE such as **Spyder**, so you can check the variables and plots after each step.

### R
Open a section folder in **RStudio**, set it as the working directory, install the packages the script loads, and run it.

> The code was written for 2019-era library versions. Some APIs have changed since then, for example `sklearn.cross_validation` → `sklearn.model_selection`, and `Imputer` → `SimpleImputer`. Update the imports if a script fails.

---

## 🙏 Acknowledgements

Course: **Machine Learning A-Z™: Hands-On Python & R In Data Science** by Kirill Eremenko, Hadelin de Ponteves and the SuperDataScience team. The datasets and templates come from the course materials.
