# House Price Prediction

Predicts median house prices in California using machine learning, and compares two regression models.

## Dataset
California Housing dataset (from Scikit-Learn): about 20,000 records with 8 features, such as median income, house age and location. The target is the median house value, in units of $100,000.

## Approach
1. Explored the data with charts (price distribution, correlation heatmap, income vs price)
2. Split the data 80/20 into training and test sets
3. Trained Linear Regression and Random Forest models
4. Compared them using MAE, RMSE and R² score
5. Checked feature importance to see what drives prices

## Results

| Model | MAE | RMSE | R² |
|---|---|---|---|
| Linear Regression | 0.533 | 0.746 | 0.576 |
| Random Forest | 0.328 | 0.505 | 0.805 |

Random Forest performed clearly better. **Median income** was the strongest predictor of house prices.

## Tools
Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-Learn (Google Colab)
