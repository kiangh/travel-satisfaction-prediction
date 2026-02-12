# Travel Satisfaction & Return Prediction ✈️📊

## Overview
This project analyzes user travel behavior to predict:
1. **Customer satisfaction**
2. **Whether a user will travel again**

The project focuses on preprocessing real-world booking data, feature engineering from temporal variables, and preparing datasets for supervised machine learning models.

---

## Project Structure

- `satisfaction.ipynb`  
  **Customer satisfaction analysis**
  - Reading and cleaning booking data
  - Exploring satisfaction-related patterns
  - Analyzing temporal features such as:
    - Length of stay (LOS)
    - Search hour
    - Check-in date components
  - Generating aggregated statistics and JSON outputs

- `will_not_travel_again.ipynb`  
  **Return behavior prediction**
  - Target variable: `is_booking`
  - Removing high-cardinality identifiers (e.g. user ID)
  - Handling missing values in check-in and check-out dates
  - Feature engineering on dates and user behavior
  - Encoding categorical and ordinal variables
  - Scaling numerical features
  - Preparing train/validation datasets for classification

---

## Data Preprocessing & Feature Engineering
- Dropping non-informative and sensitive columns
- Handling missing values based on target distribution
- Encoding categorical and ordinal features
- One-hot encoding selected variables
- Normalizing numerical features using MinMax scaling
- Managing class imbalance in booking behavior

---

## Tools & Technologies
- Python
- Pandas
- NumPy
- scikit-learn
- Jupyter Notebook
- JSON data processing

---

## Machine Learning Tasks
- Binary classification (Will the user book again?)
- Behavioral feature engineering
- Model-ready dataset preparation
- Validation set creation for performance evaluation

---

## Example Insights
- Temporal features (search time, check-in date) strongly influence booking behavior.
- Users with shorter booking gaps are more likely to return.
- Feature selection significantly impacts model performance.
- Behavioral signals outperform raw demographic data.

---

## How to Run
1. Clone the repository:
```bash
git clone https://github.com/your-username/travel-satisfaction-prediction.git
```
2. Start Jupyter Notebook:
```
jupyter notebook
```
3. Run notebooks:
```
satisfaction.ipynb
will_not_travel_again.ipynb
```
