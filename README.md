# Movie Industry Data Analysis – Phase II Project

## Project Overview
This project explores movie industry data to answer real-world questions about what drives success in movies. Using SQL, Python, and statistics, the notebook demonstrates how to extract, clean, analyze, and model data from multiple sources (databases and CSVs).

Key focus areas:
- Understanding relationships between budgets, revenues, popularity, and ratings
- Applying statistical tests and linear regression to uncover insights
- Visualizing industry patterns and trends to support business decision-making

---

## Objectives
- Combine data from SQLite database and CSV files  
- Clean and prepare datasets for analysis  
- Explore data with summary statistics and visualizations  
- Apply hypothesis testing and linear regression  
- Present insights in a clear and structured way  

---

## Tools and Frameworks
- SQL – Data extraction and joins  
- Python – Core programming environment  
- Jupyter Notebook – Interactive analysis and visualization  
- Pandas, NumPy – Data structures and manipulation  
- Matplotlib, Seaborn – Visualizations  
- SciPy, Statsmodels – Hypothesis testing and regression  
- Scikit-learn – Linear regression modeling  

---

## Libraries Used
```python
import pandas as pd
import numpy as np
import sqlite3
import matplotlib.pyplot as plt
import seaborn as sns
from scipy import stats
import statsmodels.api as sm
from sklearn.linear_model import LinearRegression
```
## Data Sources
1. **SQLite Database (im.db)**  
   - `movie_basics`: basic movie details  
   - `movie_ratings`: average ratings and votes  

2. **CSV Files**  
   - `bom.movie_gross.csv.gz`: box office revenue  
   - `tn.movie_budgets.csv.gz`: budgets and profits  
   - `tmdb.movies.csv`: movie popularity, votes, and metadata  

---

## Data Structures and Algorithms
**Data Structures**
- DataFrames (`pandas`) for tabular data  
- Arrays (`numpy`) for numerical operations  
- Categorical encoding for grouping budgets and votes into bins  

**Algorithms and Techniques**
- Linear Regression (predicting revenue from budget)  
- Two-sample T-Test (testing revenue differences for high vs low-rated movies)  
- Correlation Analysis (heatmaps for feature relationships)  
- Grouping and Aggregation (release trends per year)  

---

## Workflow
1. Import and load data from SQLite and CSVs  
2. Data cleaning – type conversion, handling missing values, removing duplicates  
3. Exploratory Data Analysis (EDA)  
   - Univariate: distributions, boxplots, histograms  
   - Bivariate: scatter plots, trends, correlations  
4. Mathematical Analysis  
   - Regression: Budget vs Worldwide Gross  
   - Hypothesis Testing: Do higher-rated movies earn more?  
5. Insights and Conclusions  

---

## Key Insights
- Higher budgets usually lead to higher revenues, but with higher financial risk  
- International markets are crucial for profitability  
- Higher-rated movies earn significantly more on average (p < 0.05)  
- Popularity and vote count strongly correlate with revenue; ratings less so  
- Movie production grew sharply until 2016, dipped around 2020 (COVID impact)  

---

## Example Visuals
- Distribution of Production Budgets  
- Worldwide vs Domestic Gross comparisons  
- Correlation heatmap of key numeric features  
- Linear Regression: Budget vs Worldwide Gross  

---

## Conclusion
This analysis demonstrates how data-driven insights can guide investment strategies in the movie industry. While big budgets often pay off, profitability depends on balancing production costs, audience ratings, and international performance.
