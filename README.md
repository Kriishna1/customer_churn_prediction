# Customer Churn Prediction

## Overview
This project predicts customer churn for a telecom company using machine learning. It analyzes customer data to identify those likely to leave the service, helping the company take proactive retention measures.

## Dataset
- **File:** `dataset_customers.csv`
- **Rows:** 7043
- **Columns:**
  - `customerID`, `gender`, `SeniorCitizen`, `Partner`, `Dependents`, `tenure`, `PhoneService`, `MultipleLines`, `InternetService`, `OnlineSecurity`, `OnlineBackup`, `DeviceProtection`, `TechSupport`, `StreamingTV`, `StreamingMovies`, `Contract`, `PaperlessBilling`, `PaymentMethod`, `MonthlyCharges`, `TotalCharges`, `Churn`

## Workflow
```mermaid
flowchart TD
    A[Load Dataset] --> B[Data Cleaning]
    B --> C[EDA & Visualization]
    C --> D[Feature Engineering]
    D --> E[Data Preprocessing]
    E --> F[Train/Test Split]
    F --> G[Model Training]
    G --> H[Model Evaluation]
    H --> I[Result Visualization]
```

## Steps
1. **Load Dataset**: Read customer data from CSV.
2. **Data Cleaning**: Handle missing values, convert data types.
3. **EDA & Visualization**: Explore data, visualize churn distribution.
4. **Feature Engineering**: Encode categorical variables.
5. **Data Preprocessing**: Scale features for model input.
6. **Train/Test Split**: Split data into training and test sets.
7. **Model Training**: Train a Random Forest classifier.
8. **Model Evaluation**: Assess accuracy and confusion matrix.
9. **Result Visualization**: Display churn distribution and confusion matrix.

## Technologies Used
- Python
- Pandas, NumPy
- Seaborn, Matplotlib
- Scikit-learn

## Usage
1. Open `customer_churn_prediction.ipynb` in Jupyter/Colab.
2. Run all cells sequentially.
3. View model accuracy and churn predictions.

## Example Output
- **Model Accuracy:** ~0.80
- **Confusion Matrix:** Visualizes true/false churn predictions.

## File Structure
```
├── customer_churn_prediction.ipynb  # Main notebook
├── dataset_customers.csv            # Dataset
```

## Author
- Krishnanand Yadav

## License
This project is licensed under the MIT License.
