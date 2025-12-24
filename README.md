# Titanic Dataset - Exploratory Data Analysis

## Overview

This is a data analysis project on the Titanic passenger dataset. The goal is to explore what factors influenced passenger survival during the Titanic disaster using exploratory data analysis (EDA) and data visualization.

## The Dataset

The dataset contains information about 891 passengers on the Titanic, including:
- **Passenger Class** - which class they traveled in (1st, 2nd, or 3rd)
- **Age** - passenger age
- **Sex** - passenger gender
- **Fare** - how much they paid for their ticket
- **Family members** - number of siblings/spouses and parents/children on board
- **Embarkation port** - where they boarded from
- **Survival status** - whether they survived the disaster

Data files are located in the `data/` folder.

## What We Found

Some interesting patterns from the analysis:

- **Gender mattered a lot** - about 74% of women survived vs only 19% of men
- **Class made a difference** - 1st class had 63% survival, but 3rd class only 24%
- **Age affected chances** - children had better survival rates than adults
- **Higher fares = better survival** - people who paid more generally survived more often

## Project Structure

```
.
├── README.md              # This file
├── task2_eda.ipynb        # Main analysis notebook
├── data/
│   ├── train.csv          # Training data (891 passengers)
│   ├── test.csv           # Test data
│   └── gender_submission.csv
└── outputs/               # Generated visualizations
    ├── 01_missing_values.png
    ├── 02_univariate_numerical.png
    ├── 03_univariate_categorical.png
    ├── 04_bivariate_survival_categorical.png
    ├── 05_bivariate_survival_numerical.png
    └── 06_correlation_matrix.png
```

## How to Run

1. Make sure you have Python installed with pandas, matplotlib, and seaborn
2. Open the notebook file: `task2_eda.ipynb`
3. Run all cells from top to bottom
4. The analysis will generate visualizations and print summary statistics

The notebook walks through each step of the analysis, from loading the data to creating visualizations. You can run individual cells or execute everything at once.

## What's in the Notebook

1. **Data loading and inspection** - understanding what we're working with
2. **Handling missing values** - filling in gaps in the data
3. **Univariate analysis** - looking at individual variables
4. **Bivariate analysis** - exploring how different factors relate to survival
5. **Correlation analysis** - finding which variables have the strongest connections to survival
6. **Summary** - key takeaways from the data

## Key Insights

- Survival on the Titanic wasn't random - demographic factors played a huge role
- Gender was the strongest predictor (being female was a major advantage)
- Passenger class and ticket fare were also very important
- Age had a smaller but measurable effect