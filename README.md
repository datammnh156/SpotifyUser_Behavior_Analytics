# Spotify User Behavior Analytics

## Project Overview

This project analyzes Spotify user behavior to identify factors influencing user engagement, retention, and churn. Using Python and data analytics techniques, the project explores listening patterns, user activity metrics, and behavioral characteristics to generate actionable business insights.

The analysis follows a complete data analytics workflow, including data cleaning, feature engineering, exploratory data analysis (EDA), customer segmentation, and churn analysis.

---

## Objectives

* Clean and preprocess user behavioral data.
* Engineer meaningful features to measure engagement and loyalty.
* Identify key drivers of user churn.
* Segment users into distinct behavioral groups using clustering techniques.
* Generate insights that support customer retention and personalized marketing strategies.

---

## Dataset

The dataset contains Spotify user activity information, including:

* User demographics
* Listening behavior
* Subscription type
* Engagement metrics
* Platform usage patterns
* Churn indicators

---

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* Jupyter Notebook / Google Colab

---

## Project Workflow

### 1. Data Cleaning

* Handled missing values
* Corrected data inconsistencies
* Treated age outliers
* Standardized variables for analysis

### 2. Feature Engineering

Created a normalized engagement score (0.0–1.0) to measure user loyalty and platform interaction.

### 3. Exploratory Data Analysis (EDA)

Analyzed:

* User demographics
* Listening habits
* Subscription behavior
* Churn distribution
* Engagement patterns

### 4. Churn Analysis

Identified behavioral characteristics associated with higher churn risk, including:

* High skip rates
* Frequent advertisement exposure
* Lower engagement levels
* Free-tier subscription usage

### 5. Customer Segmentation

Applied K-Means Clustering with feature scaling to group users into distinct behavioral segments.

Methods used:

* StandardScaler
* Elbow Method
* K-Means Clustering (k = 3)

---

## Key Insights

* Free-tier users showed significantly higher churn rates than premium subscribers.
* Users with high advertisement exposure and frequent track skipping were more likely to leave the platform.
* Engagement score was a strong indicator of customer retention.
* Behavioral segmentation revealed distinct user groups that can be targeted with personalized retention strategies.

---

## Repository Structure

```text
SpotifyUser_Behavior_Analytics/
│
├── SpotifyUser_Behavior_Analytics.ipynb
├── final_spotify_churn_cleaned.csv
└── README.md
```

---

## How to Run

1. Clone the repository

```bash
git clone https://github.com/datammnh156/SpotifyUser_Behavior_Analytics.git
```

2. Install dependencies

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

3. Open the notebook

```bash
jupyter notebook SpotifyUser_Behavior_Analytics.ipynb
```

or run it directly in Google Colab.

---

## Business Value

The findings from this project can help streaming platforms:

* Improve customer retention strategies
* Identify at-risk users early
* Personalize marketing campaigns
* Enhance user engagement
* Optimize premium subscription conversion efforts

---

## Author

**Lý Danh Tâm**

* GitHub: https://github.com/datammnh156
* Email: [datammnh1506@email.com](mailto:datammnh1506@email.com)
