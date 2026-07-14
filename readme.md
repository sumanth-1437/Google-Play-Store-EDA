# 📊 Google Play Store Data Analysis (EDA)

## 📌 Project Overview

This project performs **Exploratory Data Analysis (EDA)** on the Google Play Store dataset using **Python, Pandas, NumPy, and Matplotlib**. The objective is to clean the dataset, analyze app trends, visualize insights, and prepare the data for Power BI dashboard development.

This project demonstrates practical data cleaning, feature engineering, statistical analysis, and visualization skills commonly used by Data Analysts.

---

## 🎯 Objectives

- Clean and preprocess the Google Play Store dataset.
- Handle missing values and duplicate records.
- Convert data into appropriate formats.
- Perform Exploratory Data Analysis (EDA).
- Visualize important business insights.
- Prepare a cleaned dataset for Power BI Dashboard.

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Jupyter Notebook
- Power BI

---

## 📂 Dataset

Dataset: **Google Play Store Dataset**

It contains information such as:

- App Name
- Category
- Rating
- Reviews
- Size
- Installs
- Type (Free/Paid)
- Price
- Content Rating
- Genres
- Last Updated
- Android Version

---

## 🧹 Data Cleaning

The following preprocessing steps were performed:

- Removed duplicate applications
- Removed corrupted records
- Converted Reviews to numeric values
- Converted Installs into numeric format
- Converted Price into numeric format
- Converted Size into MB
- Converted Last Updated into datetime format
- Removed invalid ratings
- Checked and handled missing values

---

## 📊 Exploratory Data Analysis

The project answers several business questions, including:

- Total number of apps
- Total number of categories
- Average app rating
- Highest-rated categories
- Most installed categories
- Top reviewed applications
- Most expensive applications
- Free vs Paid app distribution
- Content rating distribution
- Correlation between numerical features

---

## 📈 Visualizations

The following visualizations were created using Matplotlib:

- Missing Values Bar Chart
- Rating Distribution Histogram
- Top Categories Bar Chart
- Free vs Paid Apps Pie Chart
- Highest Rated Categories
- Top Categories by Installs
- Reviews vs Rating Scatter Plot
- App Size Distribution
- Paid App Price Distribution
- Top Reviewed Apps

---

## 📊 Power BI Dashboard

The cleaned dataset was exported and used to build an interactive Power BI dashboard.

Dashboard includes:

- KPI Cards
- Category Analysis
- Rating Analysis
- Install Analysis
- Free vs Paid Analysis
- Content Rating Distribution
- Interactive Filters (Slicers)

---

## 📁 Project Structure

```
Google-Playstore-Data-Analysis/
│
├── Google-Playstore-Data-Analysis.ipynb
├── googleplaystore.csv
├── googleplaystore_cleaned.csv
├── README.md
├── requirements.txt
```

---


```

---

## 🚀 How to Run

### Clone the repository

```bash
git clone https://github.com/yourusername/Google-Playstore-Data-Analysis.git
```

### Navigate to project folder

```bash
cd Google-Playstore-Data-Analysis
```

### Install required libraries

```bash
pip install -r requirements.txt
```

### Launch Jupyter Notebook

```bash
jupyter notebook
```

Open:

```
Google-Playstore-Data-Analysis.ipynb
```

Run all cells.

---

## 📌 Key Insights

- Family category contains the highest number of applications.
- Most applications are available for free.
- Ratings are concentrated between **4.0 and 4.5**.
- Communication and Social apps have the highest installation counts.
- Paid applications represent only a small percentage of the Play Store.

---

## 🔮 Future Improvements

- Build an interactive Streamlit dashboard.
- Perform sentiment analysis using app reviews.
- Apply machine learning models to predict app ratings.
- Deploy the project online using Streamlit Cloud.

---

## 👤 Author

**Sumanth Reddy**

- GitHub: https://github.com/sumanth-1437
- LinkedIn: https://linkedin.com/in/sumanth-reddy-092275239

---

## ⭐ If you found this project helpful, consider giving it a Star!