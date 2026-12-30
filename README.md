# US Medical Insurance Costs Analysis

An exploratory data analysis (EDA) project examining the key drivers behind individual medical insurance charges in the United States.

## Project Overview & Goal Questions

The goal of this project is to understand what factors influence billed medical insurance costs by answering two core questions:

1. **How does smoking affect charges?**
2. **Do charges vary by region, age, and BMI?**

## Dataset

- **Rows & Columns:** 1,338 records (1,337 after removing 1 duplicate row) and 7 features.
- **Missing Values:** None.

| Column     | Type        | Description                                                              |
| ---------- | ----------- | ------------------------------------------------------------------------ |
| `age`      | Numeric     | Age of primary beneficiary (18–64)                                       |
| `sex`      | Categorical | Gender of beneficiary (`female`, `male`)                                 |
| `bmi`      | Numeric     | Body Mass Index (mean: 30.66)                                            |
| `children` | Numeric     | Number of dependents covered by insurance (0–5)                          |
| `smoker`   | Categorical | Smoking status (`yes`, `no`)                                             |
| `region`   | Categorical | US residential area (`northeast`, `northwest`, `southeast`, `southwest`) |
| `charges`  | Numeric     | Individual medical costs billed by health insurance                      |

## Repository Structure

```text
medical-insurance-cost-portfolio-project/
├── us-medical-insurance-costs.ipynb   # Main Jupyter notebook with EDA & visualizations
├── insurance.csv                      # Dataset file
├── requirements.txt                   # Python dependencies
├── .gitignore                         # To ignore neccessary file
└── README.md                          # Project documentation


## Key Findings

Smoking Status: Smoking is the strongest driver of insurance costs. Smokers average $32,050.23 in
charges compared to $8,440.66 for non-smokers (a difference of $23,609.57).

Region: Average charges vary moderately across regions, with the Southeast showing the
highest average cost ($14,735.41) and the Southwest the lowest ($12,346.94).

Age: Insurance charges trend steadily upward with age across both smokers and non-smokers, forming
distinct cost bands.

BMI: BMI shows a weak relationship with charges for non-smokers, but for smokers, charges jump
sharply once BMI exceeds 30.
```
