# 📊 Energy Consumption Prediction using Deep Neural Network (DNN)

This repository contains a complete implementation of **Energy Consumption Prediction** using a Deep Neural Network (DNN). The model predicts household electricity usage (`Global_active_power`) using time-based features, electrical measurements, and 24-hour lag features.

---

## 📁 Project Structure

```
energy-consumption-prediction/
│
├── data/                     # Optional (store sample data)
├── notebooks/                # Optional Jupyter experiments
│
├── src/
│   ├── model.py              # Main Python script (full code)
│
├── results/
│   ├── loss_plot.png
│   ├── predictions_plot.png
│   ├── scatterplot.png
│
├── README.md
├── requirements.txt
├── .gitignore
```

---

## 🚀 Features

* Loads dataset automatically from UCI ML Repository
* Cleans and preprocesses raw data
* Extracts date & time features (year, month, day, hour)
* Generates 24 lag features (previous 24 hours)
* Implements a Deep Neural Network with:

  * Dense layers
  * BatchNormalization
  * Dropout
* Uses EarlyStopping + LR Scheduler callbacks
* Visualizes training and prediction results
* Provides model interpretability using SHAP

---

## 🧠 Model Architecture

* Dense (128) + ReLU
* BatchNormalization
* Dropout (0.3)
* Dense (64)
* BatchNormalization
* Dropout (0.3)
* Dense (32)
* Dense (1)

Optimizer: **Adam**
Loss: **MSE**
Metric: **MAE**

---

## 📦 Installation

### Clone the repository

```
git clone https://github.com/your-username/energy-consumption-prediction.git
cd energy-consumption-prediction
```

### Install required libraries

```
pip install -r requirements.txt
```

### Run the model

```
python src/model.py
```

---

## 📊 Results

The project generates:

* Training Loss Graph
* Predictions vs Actual Plot
* Scatterplot
* SHAP Summary Plot

Add them from the **results/** folder.

---

## 📄 Requirements

```
pandas
numpy
tensorflow
scikit-learn
matplotlib
ucimlrepo
shap
```

---

## 🔧 .gitignore

```
__pycache__/
.ipynb_checkpoints/
*.h5
*.pt
*.pkl
*.csv
*.json
.env
venv/
```

---

## 📬 Contact

If you'd like help expanding this into a full ML pipeline or Flask API, feel free to connect!

---

