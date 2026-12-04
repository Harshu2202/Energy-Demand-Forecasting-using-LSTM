# ⚡ Electricity Demand Forecasting Using LSTM

A Deep Learning project that uses **Long Short-Term Memory (LSTM)** neural networks to predict electricity demand using historical energy consumption, weather conditions, calendar patterns, and time-series features.

## 📌 Project Overview

Electricity demand forecasting plays an important role in power generation, energy distribution, and grid management.

This project explores the use of deep learning to forecast electricity demand using historical daily energy consumption data.

A multi-layer LSTM model is implemented using PyTorch to learn temporal patterns and relationships in electricity demand.

The project includes data preprocessing, feature engineering, time-series sequence generation, model training, and performance evaluation.

## 🎯 Objectives

- Analyze historical electricity demand patterns.
- Prepare time-series data for deep learning.
- Engineer useful temporal and lag-based features.
- Build an LSTM-based forecasting model using PyTorch.
- Evaluate model performance using regression metrics.
- Visualize actual versus predicted electricity demand.

## 🗂️ Project Structure

```text
Electricity-Demand-Forecasting/
│
├── EDF Project.ipynb
├── README.md
├── requirements.txt
│
└── data/
    └── delhi_energy_demand_daily_clean.csv
```

*Note: The dataset should be added separately if you have permission to redistribute it.*

## 📊 Dataset and Features

The project uses daily electricity demand data.

The input features include:

| Feature | Description |
|---|---|
| Temperature | Daily temperature |
| Humidity | Daily humidity |
| Day Sin / Cos | Cyclical day-of-year features |
| Day of Week Sin / Cos | Weekly cyclical patterns |
| Is Holiday | Holiday indicator |
| Is Weekend | Weekend indicator |
| Lag 1 | Previous day's demand |
| Lag 7 | Demand from 7 days earlier |
| Lag 14 | Demand from 14 days earlier |
| Lag 30 | Demand from 30 days earlier |

**Target Variable:** `energy_demand`

## ⚙️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- PyTorch
- Jupyter Notebook / Google Colab

## 🔍 Methodology

### 1. Data Preprocessing
- Loaded the electricity demand dataset.
- Parsed and formatted date values.
- Handled missing values.
- Prepared numerical input features.

### 2. Feature Engineering

Created additional time-series features, including:
- Cyclical date encoding using sine and cosine transformations.
- Historical demand features using lag values.
- Weekend and holiday indicators.

### 3. Data Preparation

- Applied StandardScaler to input features and target values.
- Converted the dataset into sequential time-series samples.
- Used a sequence length of 60 days.
- Divided the sequences chronologically:

| Dataset | Percentage |
|---|---:|
| Training | 70% |
| Validation | 15% |
| Testing | 15% |

### 4. LSTM Model Architecture

Implemented a custom LSTM neural network using PyTorch.

Model configuration:

| Parameter | Value |
|---|---:|
| Hidden Dimensions | 128 |
| LSTM Layers | 3 |
| Dropout | 0.3 |
| Sequence Length | 60 |
| Batch Size | 32 |
| Training Epochs | 25 |
| Optimizer | Adam |
| Loss Function | Mean Squared Error |

The model processes historical sequences and uses the final LSTM output to predict electricity demand.

### 5. Model Evaluation

The model is evaluated using the following metrics:

- **MAE:** Mean Absolute Error
- **RMSE:** Root Mean Squared Error
- **MAPE:** Mean Absolute Percentage Error
- **R² Score:** Coefficient of Determination
- **Normalized RMSE:** RMSE normalized by the observed test-target range.

Additional percentage-error thresholds are calculated to understand how often predictions fall within ±3%, ±5%, and ±10% of actual demand.

### 6. Visualization

The notebook includes an actual-versus-predicted electricity demand plot to examine how closely the model follows historical demand patterns.

## 🛠️ Installation and Usage

### Step 1: Clone the repository

```bash
git clone https://github.com/YOUR-USERNAME/electricity-demand-forecasting-lstm.git
```

### Step 2: Navigate to the project directory

```bash
cd electricity-demand-forecasting-lstm
```

### Step 3: Install dependencies

```bash
pip install -r requirements.txt
```

### Step 4: Open the notebook

Open `EDF Project.ipynb` using Jupyter Notebook or Google Colab.

### Step 5: Load the dataset

Place the dataset in the appropriate location and update the CSV file path in the notebook if necessary.

### Step 6: Run the notebook

Execute the cells sequentially to preprocess the data, train the LSTM model, and evaluate its predictions.

## 📈 Results

The notebook calculates multiple regression metrics and generates actual-versus-predicted visualizations.

The numerical results will be added here after executing the final, validated version of the notebook.

## 🚀 Future Improvements

- Compare LSTM with traditional Machine Learning models.
- Experiment with different LSTM architectures and hyperparameters.
- Improve recursive multi-step forecasting.
- Add more advanced time-series visualizations.
- Explore GRU and hybrid forecasting architectures.

## 👨‍💻 Author

**Harshit**


Interested in Data Science, Machine Learning, Deep Learning, and AI.

---

⭐ If you find this project interesting, feel free to explore the notebook and share your feedback.
