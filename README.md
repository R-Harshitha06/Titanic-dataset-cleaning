# 🚢 Titanic Dataset — Data Cleaning, EDA & Preprocessing

A Data Analytics project that performs end-to-end **data cleaning**, **exploratory data analysis (EDA)**, and **feature engineering** on the classic Titanic dataset using Python.

---

## 📌 Project Overview

This project focuses on transforming raw, messy Titanic passenger data into a clean, analysis-ready dataset. It covers handling missing values, removing duplicates, visualizing patterns, encoding categorical features, and preparing data for downstream ML tasks.

---

## 📂 Repository Structure

```
titanic-data-cleaning/
│
├── Titanic_Data_Cleaning_EDA.ipynb   # Main Jupyter Notebook
├── README.md                         # Project documentation
└── requirements.txt                  # Python dependencies
```

> **Note:** Dataset (`test.csv`) is not included. Download it from Kaggle — link below.

---

## 📊 Dataset

- **Source:** [Kaggle - Titanic: Machine Learning from Disaster](https://www.kaggle.com/competitions/titanic/data)
- **File Used:** `test.csv`
- **Key Columns:**

| Column | Description |
|---|---|
| `PassengerId` | Unique passenger ID |
| `Pclass` | Passenger class (1, 2, 3) |
| `Name` | Passenger name |
| `Sex` | Gender |
| `Age` | Age in years |
| `Fare` | Ticket fare |
| `Embarked` | Port of embarkation (C / Q / S) |
| `Cabin` | Cabin number |

---

## 🔍 Project Workflow

| Step | Description |
|---|---|
| 1. Load Data | Read CSV into Pandas DataFrame |
| 2. Explore Data | Shape, info, dtypes, statistical summary |
| 3. Missing Values | Identify → Fill Age with median, Embarked with mode |
| 4. Duplicates | Detect and remove duplicate records |
| 5. EDA & Visualization | Violin plot, histogram, correlation heatmap |
| 6. Feature Engineering | One-hot encode `Sex` & `Embarked`, drop irrelevant columns |
| 7. Type Conversion | Convert bool columns to int |
| 8. Column Renaming | Clean up column names for readability |

---

## 📈 Visualizations

- **Violin Plot** — Fare distribution across passenger classes
- **Histogram with KDE** — Age distribution by gender
- **Correlation Heatmap** — Relationships between numerical features

---

## 🛠️ Feature Engineering

- **One-Hot Encoding:** `Sex` → `IsMale`, `Embarked` → `Embarked_Queenstown`, `Embarked_Southampton`
- **Dropped Columns:** `Name`, `Ticket`, `PassengerId`, `Cabin` (irrelevant for analysis)
- **Bool → Int conversion** for model compatibility
- **Column renaming** for better readability:

| Original | Renamed |
|---|---|
| `Pclass` | `PassengerClass` |
| `Sex_male` | `IsMale` |
| `Embarked_Q` | `Embarked_Queenstown` |
| `Embarked_S` | `Embarked_Southampton` |

---

## 💡 Key Insights

- Missing `Age` values filled with **median** to preserve distribution without skew
- Missing `Embarked` filled with **mode** (most common port)
- Fare varies significantly across passenger classes (visible in violin plot)
- Age distribution differs between male and female passengers
- Correlation heatmap reveals relationships between `Fare`, `Pclass`, and other features

---

## 🛠️ Tech Stack

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Cleaning-150458?logo=pandas)
![Seaborn](https://img.shields.io/badge/Seaborn-Visualization-teal)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-blue)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter)

---

## ⚙️ Installation & Usage

1. **Clone the repo**
   ```bash
   git clone https://github.com/R-Harshitha06/titanic-data-cleaning.git
   cd titanic-data-cleaning
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Download the dataset**
   - Go to [Kaggle Titanic Competition](https://www.kaggle.com/competitions/titanic/data)
   - Download `test.csv` and place it in the project folder

4. **Run the notebook**
   ```bash
   jupyter notebook Titanic_Data_Cleaning_EDA.ipynb
   ```

---

## 👩‍💻 Author

**R. Harshitha**  
B.Tech CSE (AI & ML) | SVCET, Chittoor  
📧 rharshitha1103@gmail.com  
🔗 [LinkedIn](https://www.linkedin.com/in/harshitha-r-6017a8347) | [GitHub](https://github.com/R-Harshitha06)

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
