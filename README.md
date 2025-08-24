# linear-vs-polynomial-regression
This project demonstrates **Polynomial Regression** using Python and **scikit-learn** on a real-world manufacturing dataset. The goal is to highlight when polynomial regression outperforms linear regression and how model performance changes with different polynomial degrees.

## 📘 Concepts Covered

* When to use **Linear vs Polynomial Regression**
* **Generating Polynomial Features**
* **Fitting models with scikit-learn**
* **Visualizing regression curves**
* **Evaluating models** with R² Score, MSE, and MAE

## ⚙️ Usage

1. **Install dependencies**

   ```bash
   pip install numpy pandas matplotlib scikit-learn
   ```

2. **Run the notebook**

   ```bash
   jupyter notebook polynomial_regression.ipynb
   ```

3. **Run the script**

   ```bash
   python polynomial_regression.py
   ```

---

## 📊 Results

* **Linear Regression**: R² ≈ **0.95**
* **Polynomial Regression (Degree 2)**: R² ≈ **0.966**
* **Polynomial Regression (Degree 3)**: R² ≈ **0.966**

✅ Polynomial Regression (degree 2) provided a better fit with lower error compared to Linear Regression, while higher degrees gave no significant improvement.
