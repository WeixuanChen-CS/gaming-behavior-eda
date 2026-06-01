# Gaming Behavior and Mental Health EDA

This repository contains my exploratory data analysis (EDA) work for a data mining project on gaming behavior and mental health indicators. The analysis uses a survey-style dataset to explore how gaming habits, sleep patterns, social isolation, productivity, and addiction-related symptoms vary across different gaming addiction risk levels.

The goal of this repository is to present the EDA portion of the project in a clean and reproducible format, including the notebook, dataset, and generated visualizations.

---

## Project Overview

Video games are a major form of digital entertainment, but excessive gaming may be associated with disrupted sleep, social isolation, reduced productivity, and other behavioral concerns. This project explores these relationships through descriptive and visual analysis.

The EDA focuses on:

* Distribution of gaming addiction risk levels
* Numeric feature distributions
* Behavioral differences across addiction risk groups
* Gender and platform subgroup comparisons
* Correlations between gaming, lifestyle, and well-being indicators
* Addiction-related symptom patterns across risk categories

---

## Dataset

The dataset used in this project is `Gaming and Mental Health.csv`, stored in the `data/` folder.

It contains survey-style records with variables related to:

* Demographics: age, gender
* Gaming habits: daily gaming hours, platform, spending, years of gaming experience
* Lifestyle and health indicators: sleep hours, sleep quality, exercise, social isolation, productivity, GPA
* Addiction-related symptoms: withdrawal symptoms, loss of interest, continued gaming despite problems
* Target label: gaming addiction risk level

The main target variable is:

```text
gaming_addiction_risk_level
```

with four risk categories:

```text
Low, Moderate, High, Severe
```

---

## Repository Structure

```text
gaming-behavior-eda/
│
├── README.md
│
├── data/
│   └── Gaming and Mental Health.csv
│
├── src/
│   └── 02_eda.ipynb
│
└── outputs/
    ├── 02a_target_distribution.png
    ├── 02b_distributions.png
    ├── 02c_boxplots_by_risk.png
    ├── 02d_gender_comparison.png
    ├── 02e_platform_comparison.png
    ├── 02f_correlation_heatmap.png
    └── 02g_boolean_features.png
```

---

## Analysis Notebook

The main analysis is contained in:

```text
src/02_eda.ipynb
```

This notebook performs exploratory analysis on the gaming and mental health dataset and generates the visualizations saved in the `outputs/` folder.

---

## Key EDA Outputs

| Output File                   | Description                                      |
| ----------------------------- | ------------------------------------------------ |
| `02a_target_distribution.png` | Distribution of gaming addiction risk levels     |
| `02b_distributions.png`       | Histograms of numeric features                   |
| `02c_boxplots_by_risk.png`    | Numeric features grouped by addiction risk level |
| `02d_gender_comparison.png`   | Average daily gaming hours by gender             |
| `02e_platform_comparison.png` | Average daily gaming hours by gaming platform    |
| `02f_correlation_heatmap.png` | Correlation heatmap of numeric variables         |
| `02g_boolean_features.png`    | Addiction-related symptom rates by risk level    |

---

## Main Findings

The exploratory analysis shows several clear behavioral patterns:

1. The target variable is imbalanced, with the Low-risk group representing the largest portion of the dataset.

2. Daily gaming hours increase noticeably from the Low-risk group to the Severe-risk group.

3. Sleep hours and exercise hours generally decrease as addiction risk increases.

4. Monthly game spending tends to be higher among higher-risk groups.

5. Social isolation is positively associated with higher addiction risk.

6. Boolean symptom indicators, including withdrawal symptoms, loss of other interests, and continued gaming despite problems, become more common as risk level increases.

7. Gender and platform differences in average daily gaming hours exist, but they are smaller than the differences observed across addiction risk levels.

Overall, the EDA suggests a consistent behavioral gradient: lower-risk users tend to have lower gaming intensity, healthier sleep patterns, and lower social isolation, while higher-risk users tend to show heavier gaming involvement, poorer sleep-related outcomes, and more addiction-related symptoms.

---

## How to Run

### 1. Clone the repository

```bash
git clone https://github.com/WeixuanChen-CS/gaming-behavior-eda.git
cd gaming-behavior-eda
```

### 2. Create a virtual environment

For macOS or Linux:

```bash
python3 -m venv gaming_env
source gaming_env/bin/activate
```

For Windows:

```bash
python -m venv gaming_env
gaming_env\Scripts\activate
```

### 3. Install required packages

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

### 4. Open the notebook

```bash
jupyter notebook src/02_eda.ipynb
```

Then run the notebook cells from top to bottom.

---

## Tools Used

* Python
* pandas
* NumPy
* matplotlib
* seaborn
* Jupyter Notebook

---

## Notes

This repository focuses only on my exploratory data analysis contribution. The original course project also included additional modeling components such as classification, clustering, and association rule mining, but those parts are not included here because this repository is intended to present the EDA portion clearly and independently.
