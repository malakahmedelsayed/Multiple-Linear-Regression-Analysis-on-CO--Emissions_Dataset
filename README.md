# Multiple Linear Regression Analysis on CO₂ Emissions_Dataset

## 📌 Project Overview This project implements a **custom Multiple Linear Regression (MLR) model in Python** without relying on libraries like `sklearn.linear_model`.

The project applies MLR on a dataset of **CO₂ emissions from vehicles**, exploring how fuel consumption and engine features affect emission levels.

The analysis covers: 

- **Data preprocessing** (handling outliers using IQR method, feature selection).

- **Correlation analysis** using a heatmap to identify relationships between variables.

- **Model implementation**: A `MultipleLinearRegression` class is built from scratch, including:
- Gradient Descent optimization
- SSE, MSE, SSR, and SST calculations
- ANOVA table generation
- Hypothesis testing (F-test)
- Confidence interval estimation
- **Model evaluation** using MSE and R² metrics.
- **Visualization** of data distribution and correlation.
-## 📊 Dataset - Dataset: `co2.csv` (contains information about vehicles, their engine size, fuel consumption, and CO₂ emissions).
- Key features used in this project:
- `Fuel Consumption City (L/100 km)`   - `Fuel Consumption Comb (L/100 km)`   - `CO2 Emissions (g/km)`4

---  ## ⚙️ Project Workflow 

1. **Data Loading & Cleaning**   

- Remove missing values     - Detect and remove outliers in `CO2 Emissions` using the IQR method.
2. **Exploratory Data Analysis (EDA)**
- Boxplots to visualize outliers    - Heatmap correlation matrix to explore variable relationships
3. **Feature Scaling**
- Standardization using `StandardScaler`
4. **Model Building**
- Implemented a custom `MultipleLinearRegression` class    - Trained the model using Gradient Descent
5. **Model Evaluation**
- Mean Squared Error (MSE)    - R² score    - ANOVA table    - Hypothesis testing    - Confidence interval estimation for coefficients  ---
--## 📈 Results
- Achieved **R² score**: ~0.87 (example value – depends on dataset split and scaling)
- ANOVA confirms significance of the regression model.
- Confidence intervals provide insights into coefficient reliability.
---  ## 🛠️ Technologies Used
- **Python**
- - Libraries: `numpy`, `pandas`, `matplotlib`, `seaborn`, `scipy`, `sklearn`
