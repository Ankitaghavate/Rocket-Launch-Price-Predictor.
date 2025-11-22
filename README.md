# 🚀 Rocket Launch Price Predictor

A Machine Learning + Flask Web Application

## 📌 1. Project Overview

The **Rocket Launch Price Predictor** is a data science and machine learning project designed to estimate the **launch cost of space missions** using regression models.
This project provides insights into the commercial space-launch market, helping satellite companies, researchers, and investors estimate pricing based on mission characteristics.

The project includes:

* A machine learning model trained on space mission cost data
* A Flask web app for real-time predictions
* A Jupyter notebook for detailed analysis
* A structured dataset for training

---

## ⭐ 2. Features

### 🧠 Machine Learning

Uses regression algorithms such as:

* Linear Regression
* Random Forest Regressor
* XGBoost (optional based on environment)

The model predicts either:

* **Total launch cost**
* **Cost per kilogram to orbit**

### 📊 Feature Engineering & Insights

Considers multiple cost-driving parameters:

* Payload Mass
* Target Orbit (LEO, GTO, GEO, etc.)
* Launch Provider (SpaceX, ULA, ISRO, Arianespace)
* Vehicle Type
* Reusability (Reusable / Expendable booster)
* Launch Site
* Launch Year (inflation adjustment)

### 🌐 Flask Web Application

The web interface allows users to enter mission parameters and get **real-time predictions** from the trained ML model.

### 📁 Jupyter Notebook (LaunchVision.ipynb)

Contains:

* Exploratory Data Analysis (EDA)
* Data cleaning steps
* Feature selection
* Model training and evaluation
* Saving `best_model.pkl` and `encoder.pkl`

---

## 🗂️ 3. Project Structure

Matches your GitHub repository exactly:

```
Rocket-Launch-Price-Predictor/
│
├── static/css/              # CSS files for Flask UI
├── templates/               # HTML templates (frontend)
│
├── app.py                   # Flask web application
├── LaunchVision.ipynb       # Jupyter notebook (EDA + Model Training)
├── requirements.txt         # Python dependencies
├── Procfile                 # Deployment (Heroku)
│
├── best_model.pkl           # Trained regression model
├── encoder.pkl              # Categorical encoder
│
├── space_mission_data.csv   # Dataset
└── .gitignore
```

---

## 🛠️ 4. Tech Stack

| Category            | Technology          | Purpose                     |
| ------------------- | ------------------- | --------------------------- |
| **Language**        | Python              | Main language               |
| **Framework**       | Flask               | Web interface               |
| **Data Processing** | pandas, numpy       | Data cleaning, manipulation |
| **ML Libraries**    | scikit-learn        | Training and evaluation     |
| **Visualization**   | matplotlib, seaborn | EDA, plots                  |
| **Deployment**      | Gunicorn, Procfile  | (Optional) Cloud deployment |
| **Saving Models**   | pickle              | Serializing ML models       |

---

## 📘 5. How to Run the Project Locally

### 🔹 Step 1: Clone the Repository

```bash
git clone https://github.com/your-username/Rocket-Launch-Price-Predictor.git
cd Rocket-Launch-Price-Predictor
```

### 🔹 Step 2: Create and Activate Virtual Environment

```bash
python -m venv venv

# Windows
venv\Scripts\activate

# macOS/Linux
source venv/bin/activate
```

### 🔹 Step 3: Install Dependencies

```bash
pip install -r requirements.txt
```

### 🔹 Step 4: Run the Flask Application

```bash
python app.py
```

Application will run locally on:

```
http://127.0.0.1:5000/
```

---

## 📊 6. Running the Jupyter Notebook

To explore EDA and model training:

```bash
jupyter notebook
```

Open:

```
LaunchVision.ipynb
```

---

## 📁 7. Dataset

**space_mission_data.csv** contains:

* Payload mass
* Orbit type
* Rocket type
* Launch site
* Provider
* Reusability
* Launch cost
* Launch year

The dataset is cleaned and processed inside the notebook.

---

## 🤖 8. Model Files

* **best_model.pkl** → trained regression model
* **encoder.pkl** → encodes categorical features (provider, vehicle, orbit, etc.)

Both are auto-loaded inside `app.py` during prediction.

---

## 🚀 9. Future Improvements

* Add Streamlit version for better UI
* Add launch success probability prediction
* Enhance model with more features
* Deploy on Render / Railway / Heroku

---

## 📬 10. Contact

If you want improvements or custom features, feel free to open an issue or contribute!

---
