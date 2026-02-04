
---

## 🏠 Linear Regression – Implemented Methods

The Linear Regression module includes the following approaches:

### 1️⃣ Ordinary Least Squares (From Scratch)
- Closed-form solution using mathematical equations
- Direct computation of:
  - Slope (m)
  - Intercept (c)

### 2️⃣ Gradient Descent (From Scratch)
- Iterative optimization
- Manual computation of gradients
- Tunable learning rate and epochs

### 3️⃣ Linear Regression (scikit-learn)
- Implemented using `LinearRegression`
- Uses OLS internally

### 4️⃣ Stochastic Gradient Descent (scikit-learn)
- Implemented using `SGDRegressor`
- Uses gradient descent internally
- Feature scaling using `StandardScaler`

---

## ⚙️ Data Processing

- Dataset: `Housing.csv`
- Feature used: `area`
- Target variable: `price`
- Normalization:
  - Max normalization (manual models)
  - Standard scaling (SGDRegressor)
- Train/Test split: **70% / 30%**

---

## 📊 Evaluation Metrics

- **Mean Squared Error (MSE)** is used to evaluate all models
- Predictions are compared against actual values
- Results are visualized using plots

---

## 📈 Visualizations Included

- Actual vs Predicted scatter plots
- Regression line plots
- Comparison of:
  - Manual OLS
  - Manual Gradient Descent
  - sklearn OLS
  - SGD Regressor
- Separate subplots for each regression line

---

## 🧠 Key Learning Outcomes

- Difference between **OLS and Gradient Descent**
- How optimization affects learning
- Importance of feature scaling
- Understanding model coefficients (`m`, `c`)
- Verifying that different approaches converge to similar solutions

---

## ▶️ How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/ML-Fundamental.git
