# 💼 Employee Sentiment Analysis

## 📄 Project Overview
This project analyzes employee email data to understand overall sentiment — **Positive**, **Negative**, or **Neutral**.  
It includes **EDA, visualizations, monthly sentiment tracking, employee ranking, and flight risk identification**, along with a **linear regression model** to evaluate sentiment trends over time.

---

## 🧰 Tools & Libraries Used
- **Python 3.12+**
- pandas  
- numpy  
- matplotlib  
- seaborn  
- scikit-learn  
- textblob  
- nltk  
- jupyter  

---

## ⚙️ Setup Instructions

### 1️⃣ Clone or Download the Repository
- Download the ZIP file and extract it locally.  
- Or clone it from GitHub using:
  ```bash
  git clone <repository-link>
  ```

### 2️⃣ Create & Activate Virtual Environment
Open your terminal or CMD inside the project folder and run:
```bash
python -m venv venv
venv\Scripts\activate
```

### 3️⃣ Install Required Packages
```bash
pip install -r requirements.txt
```
*(If `requirements.txt` is missing, you can manually install:)*  
```bash
pip install pandas numpy matplotlib seaborn scikit-learn textblob nltk jupyter
```

### 4️⃣ Open the Notebook
```bash
jupyter notebook Employee_Sentiment_Analysis.ipynb
```

---

## 📊 Project Workflow

### **1. Data Loading**
- Loads and previews the email dataset (`test(in).csv`).

### **2. Data Cleaning**
- Combines `Subject` and `Body` into one text field.  
- Removes null or empty values.  
- Converts dates into proper datetime format.

### **3. Sentiment Analysis**
- Uses **TextBlob** to assign sentiment labels:  
  - Positive  
  - Negative  
  - Neutral  

### **4. EDA & Visualization**
- Displays sentiment distributions.  
- Visualizes monthly trends.  
- Shows top employees by email activity.

### **5. Monthly Sentiment Scoring**
- Calculates average sentiment score per month.

### **6. Employee Ranking**
- Ranks employees based on email count and sentiment.

### **7. Flight Risk Detection**
- Flags employees with **low sentiment** and **low activity** as potential flight risks.

### **8. Linear Regression Model**
- Fits a regression line on monthly sentiment scores to show trend direction (improving or declining).

---

✅ **Deliverables Included**
- `Employee_Sentiment_Analysis.ipynb` — Jupyter Notebook with full analysis  
- `test(in).csv` — Dataset used  
- `README.md` — Documentation  
- `.env.example` — Environment template  
- `requirements.txt` — Dependencies list  
