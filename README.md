# Medicine Expiry Prediction & Clustering System

## Overview

This project is a Machine Learning based Medicine Expiry Prediction and Clustering System developed using Python and Scikit-learn. The system analyzes medicine manufacturing and expiry dates, predicts expiry status, and groups medicines based on shelf life and remaining days.

The project helps pharmacies, hospitals, and medical inventory systems identify:

* Expired medicines
* Near-expiry medicines
* Safe medicines
* Disease-based medicine clusters

---

## Features

* Calculate medicine shelf life automatically
* Predict medicine expiry status
* Detect near-expiry medicines
* Perform clustering using K-Means
* Disease-based medicine categorization
* Data visualization using Matplotlib & Seaborn
* Random Forest Classification model
* Export processed datasets as CSV files

---

## Technologies Used

* Python
* Pandas
* NumPy
* Scikit-learn
* Matplotlib
* Seaborn
* Joblib
* Jupyter Notebook

---

## Project Structure

```bash
Medicine-Expiry-Prediction/
│
├── Modelexpiryprediction.ipynb
├── medicine_with_mfg_expiry.csv
├── medicine_clustered_output.csv
├── medicine_disease_clustered.csv
├── requirements.txt
└── README.md
```

---

## Dataset Information

The dataset contains:

* Medicine Name
* Manufacturing Date
* Expiry Date
* Indication/Disease
* Shelf Life
* Days Left
* Expiry Status

---

## Machine Learning Models Used

### 1. K-Means Clustering

Used for grouping medicines based on:

* Shelf Life Days
* Remaining Days

### 2. Random Forest Classifier

Used for predicting:

* Expired
* Near Expiry
* Safe

---

## Installation

### Clone the Repository

```bash
git clone https://github.com/your-username/Medicine-Expiry-Prediction.git
cd Medicine-Expiry-Prediction
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

---

## Required Libraries

```txt
pandas
numpy
matplotlib
seaborn
scikit-learn
joblib
```

---

## How to Run

### Step 1: Open Jupyter Notebook

```bash
jupyter notebook
```

### Step 2: Open the Notebook

Open:

```bash
Modelexpiryprediction.ipynb
```

### Step 3: Run All Cells

The notebook will:

* Load the dataset
* Process dates
* Calculate shelf life
* Predict expiry status
* Perform clustering
* Generate graphs
* Save output CSV files

---

## Expiry Status Logic

| Days Left | Status      |
| --------- | ----------- |
| < 0       | Expired     |
| 0 - 90    | Near Expiry |
| > 90      | Safe        |

---

## Visualizations

The project includes:

* Medicine expiry distribution graphs
* Cluster scatter plots
* Disease-based clustering visualization
* Status count plots

---

## Sample Output

### Expiry Prediction Categories

* Expired
* Near Expiry
* Safe

### Generated Files

* medicine_clustered_output.csv
* medicine_disease_clustered.csv

---

## Future Improvements

* Deploy as a Flask/Django web application
* Add real-time expiry alerts
* Build dashboard for inventory monitoring
* Integrate barcode scanning
* Cloud database integration
* Deep learning based forecasting

---

## Applications

* Pharmacy Management Systems
* Hospital Inventory Tracking
* Medical Supply Chain Monitoring
* Healthcare Analytics

---

## Author

**Prince Raj**

GitHub: [https://github.com/prince12raj/forgottendoseMlmodel](https://github.com/prince12raj/forgottendoseMlmodel)

---

## License

This project is licensed under the MIT License.
