# Airline Data Analysis – End-to-End Project

This project demonstrates a complete end-to-end **data engineering and data analysis pipeline** using an Airline Dataset. The workflow covers data ingestion, cleaning, transformation, loading, and visualization.

---

## 🚀 Project Overview
The goal of this project is to analyze airline performance data such as delays, cancellations, and flight trends. The entire process is automated and structured for scalability and reproducibility.

---

## 🗂️ Tech Stack Used
- **Python (Pandas, NumPy)** – Data cleaning & transformation  
- **Jupyter Notebook** – Exploratory Data Analysis  
- **Matplotlib / Seaborn** – Visualizations  
- **SQL** – Query-based analysis  
- **Excel/CSV** – Raw dataset  
- **GitHub** – Version control  

---

## 📥 Data Source
The Airline dataset includes features like:
- Flight Number  
- Airline  
- Date  
- Departure & Arrival Time  
- Delays  
- Cancellation Status  
- Distance  

Data is stored as CSV files in the `/data` folder.

---

## 🛠️ Workflow (End-to-End)
### **1. Data Ingestion**
- Load raw CSV files into Python using Pandas.
- Inspect schema and identify missing/inconsistent values.

### **2. Data Cleaning**
- Handling missing values  
- Converting data types (dates, numeric fields)  
- Removing duplicates  
- Standardizing column names  

### **3. Data Transformation**
- Creating delay categories  
- Calculating total delay time  
- Extracting month, day, and year  
- Creating aggregated tables (per airline, per route)

### **4. Data Loading**
- Cleaned data stored in `/processed` folder  
- Final dataset exported as CSV for dashboarding  

### **5. Exploratory Data Analysis**
Key insights include:
- Airlines with highest & lowest delays  
- Monthly flight trends  
- Cancellation analysis  
- Route-level performance  

Visualizations generated:
- Bar charts  
- Trend lines  
- Heatmaps  

---

## 📊 Key Insights
- Peak delays occur during holiday seasons  
- Certain airlines perform consistently better  
- Weather is a major factor behind cancellations  
- Busy routes show higher delay averages  

---

## 📦 Files in This Project
```
/data               → Raw dataset  
/processed          → Cleaned & transformed dataset  
notebooks/          → Jupyter notebook for EDA  
scripts/            → Python scripts  
README.md           → Documentation  
```

---

## ▶️ How to Run
1. Clone the repo  
2. Install dependencies  
3. Run the notebook for EDA  
4. Review insights & charts  

---

## 🙌 Author
This project is created as part of an end-to-end data analysis learning journey.

