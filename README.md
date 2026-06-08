# 🚗 Used Car Price Prediction

A machine learning project that predicts the selling price of used cars based on their features, built as part of a data science portfolio.

---

## Project Overview

An online car marketplace wants to help sellers price their used cars accurately and help buyers identify fair prices. This project builds a **Linear Regression model** that estimates a car's selling price (in £ millions) based on features such as present price, mileage, fuel type, transmission, and age.

---

## Dataset

- **Source:** Online car marketplace dataset
- **Rows:** 301
- **Columns:** 9
- **Target Variable:** `Selling_Price` (£ millions)

| Feature | Description |
|---|---|
| `Car_Name` | Model name (dropped during preprocessing) |
| `Year` | Year of manufacture (converted to Car_Age) |
| `Selling_Price` | Price the car was sold for (£ millions) |
| `Present_Price` | Current showroom price (£ millions) |
| `Kms_Driven` | Total kilometres driven |
| `Fuel_Type` | Petrol, Diesel, or CNG |
| `Seller_Type` | Dealer or Individual |
| `Transmission` | Manual or Automatic |
| `Owner` | Number of previous owners |

---

## Project Structure

```
car-price-prediction/
│
├── data/
│   └── car_data.csv                   # Cleaned dataset
│
├── notebook/
│   └── car_price_prediction.ipynb     # Main notebook
│
├── .gitignore
├── requirements.txt
└── README.md
```

---

## Steps Taken

### 1. Problem Understanding
Defined the business problem, identified the target variable (`Selling_Price`), and outlined the features to be used in the model.

### 2. Data Exploration (EDA)
- Checked for missing values — none found
- Reviewed summary statistics
- Visualised price distributions, price vs present price, price vs mileage, average price by fuel type, seller type, and transmission
- Built a correlation heatmap — `Present_Price` showed the strongest correlation (0.88) with `Selling_Price`

### 3. Data Preprocessing
- Dropped `Car_Name` — too many unique values for linear regression
- Engineered `Car_Age` from `Year` (2025 - Year)
- Label encoded `Fuel_Type`, `Seller_Type`, and `Transmission`
- Split data 80/20 into training and test sets

### 4. Model Building
Trained a **Linear Regression** model using scikit-learn on the training set.

### 5. Model Evaluation

| Metric | Score |
|---|---|
| MAE  | £1.2218 million |
| RMSE | £1.8785 million |
| R²   | 0.8468 |

The model explains **85% of the variation** in used car selling prices.

### 6. Predictions
Generated predictions for 5 sample cars to demonstrate real-world usage.

### 7. Insights
- **Present Price** is the strongest predictor of selling price
- **Transmission** and **Fuel Type** significantly influence price
- Older cars and cars with more previous owners sell for less
- Mileage had a smaller effect than expected

---

## How to Run the Notebook

### 1. Clone the repository
```bash
git clone https://github.com/your-username/car-price-prediction.git
cd car-price-prediction
```

### 2. Create and activate a virtual environment
```bash
python -m venv venv

# Windows
venv\Scripts\activate

# Mac/Linux
source venv/bin/activate
```

### 3. Install dependencies
```bash
pip install -r requirements.txt
```

### 4. Launch the notebook
Open `notebook/car_price_prediction.ipynb` in VS Code or run:
```bash
jupyter notebook
```

---

## Requirements

- Python 3.8+
- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn
- jupyter
- ipykernel

---

## Results Summary

A Linear Regression model was trained on 301 used car records and achieved an R² score of **0.85**, meaning it explains 85% of the variation in used car selling prices. The most influential feature was the car's current showroom price (`Present_Price`), followed by transmission type and fuel type.

---

## Author

Sara  
Junior Data Scientist | Portfolio Project
