# Titanic Dataset — Data Visualizations & Basic Statistics

This project analyzes the Titanic dataset using Python to uncover patterns in passenger demographics, ticket pricing, and survival rates through statistical computation and data visualizations.

---

## 📁 Files in this Repository

| File | Description |
|------|-------------|
| `Titanic_Analysis.ipynb` | Main Jupyter Notebook with all code |
| `titanic_dataset.csv` | Dataset used for analysis |
| `Titanic_Data_Visualizations.docx` | Project report (Word document) |
| `step1_survival_barchart.png` | Bar chart — Survival Count |
| `step2_fare_boxplot.png` | Box Plot — Fare by Passenger Class |

---

## 🛠️ Libraries Used

- **pandas** — Data loading and statistical computation
- **matplotlib** — Chart creation and customization
- **seaborn** — Statistical visualizations

---

## 📊 Visualizations

### 1. Bar Chart — Passenger Survival Count
Compares the total number of passengers who survived vs. those who did not. Each bar is labeled with the exact count.

### 2. Box Plot — Fare Distribution by Passenger Class
Displays the spread of ticket fares across 1st, 2nd, and 3rd class, highlighting the significant price gap between classes.

---

## 📈 Basic Statistics

| Statistic | Value |
|-----------|-------|
| Mean Age | ~29.70 years |
| Median Age | 28.00 years |

---

## 🔍 Key Observations

- More passengers did **not** survive than those who did, reflecting the tragic reality of the disaster.
- **1st-class passengers** paid significantly higher fares with greater variation, while 3rd-class fares were consistently low.
- The mean and median age are very close, indicating a roughly symmetric age distribution among passengers.

---

## ▶️ How to Run

1. Clone the repository
2. Make sure `titanic_dataset.csv` is in the same folder as the notebook
3. Install required libraries:
   ```bash
   pip install pandas matplotlib seaborn
   ```
4. Open and run `Titanic_Analysis.ipynb` in Jupyter Notebook

---

## 📂 Dataset

**Source:** [Kaggle — Titanic: Machine Learning from Disaster](https://www.kaggle.com/c/titanic/data)
