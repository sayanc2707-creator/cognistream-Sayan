# 🧠 CogniStream
### Developer Flow-State & Cognitive Load Analytics

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10+-blue?logo=python" />
  <img src="https://img.shields.io/badge/Analysis-Statistical%20%26%20Econometric-green" />
  <img src="https://img.shields.io/badge/Dashboard-Plotly%20%7C%20Dash-purple" />
  <img src="https://img.shields.io/badge/Notebook-Jupyter-orange?logo=jupyter" />
</p>

**CogniStream** is a Python-based data analytics project that explores developer productivity, uninterrupted focus, workflow interruptions, and cognitive context switching.

The project uses simulated developer activity data to identify patterns in focus time, analyse interruptions, compare development teams, and examine factors associated with developer focus.

---

## 📌 Project Overview

In modern software development, frequent interruptions, meetings, notifications, and context switching can disrupt uninterrupted coding sessions.

CogniStream attempts to analyse these patterns through data analytics and statistical modelling.

The project transforms simulated developer activity records into meaningful productivity indicators and interactive visual insights.

## 🎯 Project Objectives

- Measure developer focus and uninterrupted working hours.
- Analyse coding sessions and flow-state achievement.
- Examine the relationship between interruptions and focus.
- Investigate the impact of context switching.
- Compare productivity indicators across development teams.
- Perform correlation, hypothesis testing, and regression analysis.
- Develop an interactive analytics dashboard.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming |
| Pandas & NumPy | Data manipulation |
| Polars | Flow-block calculations |
| Matplotlib & Seaborn | Data visualization |
| SciPy | Statistical testing |
| Statsmodels | Econometric regression |
| Scikit-learn | KPI normalization |
| Plotly | Interactive visualization |
| Dash | Dashboard development |
| Jupyter Notebook | Development environment |

## 📊 Project Methodology

The project follows a structured analytical workflow:

1. Synthetic Data Generation
2. Coding Session and Interruption Event Generation
3. Flow Block Calculation using Polars
4. Dataset Loading
5. Data Cleaning and Preprocessing
6. Exploratory Data Analysis
7. KPI Calculation
8. Correlation and Hypothesis Testing
9. Regression Analysis
10. Team Comparison
11. Regression Diagnostics
12. Final Findings and Interpretation
13. Context-Switching Tax Analysis
14. Exporting Results and Visualizations
15. Interactive Dashboard Development

## 📈 Key Performance Indicators

The project calculates several developer productivity indicators:

- **Focus Ratio:** Percentage of working hours spent in uninterrupted focus.
- **Flow Achievement Rate:** Share of sessions achieving an uninterrupted 90-minute block.
- **Context-Switching Tax:** Share of flow-eligible sessions that fail to achieve an uninterrupted 90-minute block.
- **Interruption Rate:** Frequency of workflow interruptions.
- **Uninterrupted Focus Hours:** Time spent working without interruptions.
- **Focus-Flow Index:** A normalized composite indicator combining focus, flow achievement, and reduced context switching.

## 📉 Statistical & Econometric Analysis

The project includes:

- Pearson correlation analysis.
- Hypothesis testing.
- Ordinary Least Squares (OLS) regression.
- Cluster-robust standard errors at the developer level.
- Regression coefficient and significance analysis.
- Residual distribution analysis.
- Residual-versus-predicted diagnostics.
- One-way ANOVA for team comparisons.

### Regression Model

The dependent variable is Focus Ratio.

Explanatory variables include:

- Interruptions
- Context Switches
- Meeting Hours
- Slack Alerts
- Working Hours

## 🔍 Key Findings

Based on the simulated dataset:

- Flow was achieved in **6.73% of sessions**.
- **73.5% of sessions lasting at least 90 minutes** failed to achieve an uninterrupted 90-minute block.
- CI/CD Slack alerts accounted for **38.9% of interruptions** in broken flow sessions.
- Daily interruptions were negatively associated with focus ratio (p = 0.006).
- Developer-level interruption and focus correlation was not statistically significant (p = 0.69).
- No statistically significant difference in average focus ratio was detected across teams (p = 0.44).

*Note: These findings reflect the simulated data and should not be interpreted as empirical evidence about actual software developers.*

## 📊 Interactive Dashboard

The project also includes a dashboard developed using Plotly and Dash.

Dashboard features include:

- Team and developer filters.
- Focus Ratio KPI.
- Flow Achievement KPI.
- Context-Switching Tax KPI.
- Total commits and IDE hours.
- Interruption source analysis.
- Daily focus trends.
- Uninterrupted session analysis.
- Team comparisons.
- Regression coefficient visualization.

## 📁 Repository Structure

```text
CogniStream/
│
├── README.md
├── CogniStream_Complete.ipynb
├── requirements.txt
│
├── Dataset/
│   ├── developers.csv
│   ├── daily_activity.csv
│   ├── session_logs.csv
│   └── interruption_events.json
│
├── Results/
│   ├── regression_results.csv
│   ├── developer_ranking.csv
│   └── team_findings.csv
│
└── Dashboard/
    └── Dashboard screenshots
```

*The structure above describes the intended organization of the repository.*

## ⚙️ Installation & Usage

Clone the repository:

```bash
git clone https://github.com/sayanc2707-creator/cognistream-Sayan.git
```

Install the dependencies:

```bash
pip install -r requirements.txt
```

Open the Jupyter Notebook:

```bash
jupyter notebook
```

Run the notebook cells sequentially to generate the datasets, perform the analysis, export results, and launch the dashboard.

## ⚠️ Dataset Disclaimer

This project uses synthetically generated developer activity data. The results are intended for analytical demonstration, statistical modelling, and dashboard development rather than real-world employee performance evaluation.

## 👨‍💻 Author

**Sayan Chowdhury**

MA Financial Economics  
University of Hyderabad

**Areas of Interest:** Financial Economics | Econometrics | Data Analytics | Python | Statistical Modelling

---

⭐ If you find this project interesting, feel free to explore the repository and its analytical workflow.
