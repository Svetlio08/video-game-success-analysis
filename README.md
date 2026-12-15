
# What Makes a Video Game Successful?
## A Statistical Analysis of Video Game Ratings and Global Sales

## Project Overview

This project investigates the relationship between video game critic ratings and commercial success.

The main objective is to determine whether games with higher critic scores tend to achieve higher global sales.

The project combines data from VGChartz and Metacritic and applies statistical analysis, data cleaning, exploratory data analysis, hypothesis testing, and regression models.

## Research Question

**Are video games with higher critic ratings more commercially successful than games with lower critic ratings?**

### Hypotheses

- **H0 (Null Hypothesis):** There is no statistically significant positive correlation between critic scores and global video game sales.
- **H1 (Alternative Hypothesis):** Games with higher critic scores tend to achieve higher global sales.

The significance level used in this project is α = 0.05.

## Data Sources

The project uses two datasets with different underlying data origins:

- **VGChartz Video Game Sales:** Provides regional and global video game sales information.
- **Video Game Sales with Ratings:** Provides additional information originating from Metacritic, including critic scores, user scores, and review counts.

The ratings dataset already contains VGChartz sales information. Therefore, the original VGChartz dataset is used for sales variables, while the ratings dataset contributes rating-related variables.

See [DATA_SOURCES.md](DATA_SOURCES.md) for detailed source information and data provenance.

## Project Structure

```text
Video-Game-Success-Analysis/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── notebook/
│   └── video_game_analysis.ipynb
│
├── DATA_SOURCES.md
├── README.md
└── requirements.txt
```

## Technologies and Libraries

The project is implemented in Python using Jupyter Notebook.

Main libraries:

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Scikit-learn

## Methodology

The project follows these main steps:

1. Data loading and initial inspection.
2. Data quality assessment.
3. Data cleaning and duplicate handling.
4. Data integration using game name, platform, and release year.
5. Exploratory Data Analysis (EDA).
6. Descriptive statistics.
7. Pearson and Spearman correlation analysis.
8. Statistical hypothesis testing.
9. Regression modelling.
10. Model evaluation and residual analysis.
11. Interpretation of results and limitations.

## Main Results

The correlation analysis identified a positive relationship between critic scores and global sales.

| Analysis | Result |
|---|---:|
| Pearson correlation | 0.2453 |
| Spearman correlation | 0.3935 |
| Linear Regression R² | 0.1714 |
| Extended Regression R² | 0.2716 |

The extended regression model includes critic scores, game genres, and platforms.

It achieved the best predictive performance among the evaluated models:

- R²: 0.2716
- MAE: 0.2704
- RMSE: 0.3939

The results suggest that critic ratings are positively associated with commercial success. However, additional factors also influence video game sales.

Correlation does not imply causation.

## Limitations

Several limitations affect the interpretation of the results:

- Many games have missing critic scores.
- The sales dataset may underrepresent games with very low sales.
- The datasets are not fully independent because the ratings dataset incorporates VGChartz sales information.
- The analysis is observational and cannot establish causation.
- Marketing, development budgets, franchise popularity, and other relevant factors are not included.
- The regression models explain only part of the variation in global sales.

## Author

**Svetlomir Penev**

Academic Data Science Project – 2026
