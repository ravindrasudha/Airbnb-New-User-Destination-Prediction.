
# Airbnb New-User Destination Prediction

> Where will a first-time Airbnb user book their first trip?

A machine-learning project that predicts the first-booking country for new Airbnb users and ranks the **top 3 most likely destinations**, so personalised emails, search results and marketing can start from day one.

## Project Overview

Most people who sign up for Airbnb never book, and the ones who do mostly book in the US. This project uses sign-up details and pre-booking website behaviour to predict which country a new user will book first. Because marketing needs a shortlist more than a single answer, the model is judged on **NDCG@3**, the quality of its top-3 ranking.

## Dataset

| File | Contents |
|------|----------|
| `train_users.csv` | One row per user: demographics, sign-up details and the target `country_destination` |
| `sessions.csv` | One row per website action (about 10.5M events) |
| `age_gender_bkts.csv` | Reference table (not used in the model) |
| `countries.csv` | Reference table (not used in the model) |

- **213,451 users** from 2009 to 2014
- **88,908 users (about 42%) booked**; the other 124,543 are labelled `NDF` (No Destination Found)
- Session data exists for about 135K users
- Age is missing for about 41% of users

## Business Objectives

- Predict the first-booking country for each new user
- Rank the top 3 destinations, not just one
- Find which signals (behaviour, timing, demographics) matter most
- Show how the model could support personalisation, marketing and supply planning

## Approach

1. **Load the data** into pandas.
2. **Health check:** confirm a missing `date_first_booking` means the user never booked (`NDF`).
3. **Clean age:** cap values to 16–100, because some users typed a birth year.
4. **Fix dates:** convert text and integer columns to datetimes.
5. **Explore:** plot first-active and sign-up counts over time.
6. **Time-based split:** train on users first active before 1 March 2014, test on users after.
7. **Time features:** days between first visit and sign-up, plus month and weekday.
8. **Sign-up-method profile features:** average, median and spread of age per method, built on training data only to avoid leakage.
9. **Session features:** total actions, time spent and action-type counts per user.
10. **Model table:** join all features and keep bookers only.
11. **Class imbalance:** random undersampling caps the US class at 10,000 rows.
12. **Train:** XGBoost multi-class classifier.
13. **Evaluate:** accuracy, confusion matrix and NDCG@3.
14. **Deep dive:** rank distribution, accuracy by age group, feature importance, model confidence and rank distribution per country.

## Model

| Setting | Value |
|---------|-------|
| Algorithm | XGBoost (`multi:softprob`) |
| Classes | 11 destinations |
| Trees | 400, max depth 6, learning rate 0.05 |
| Sampling | `subsample` 0.5, `colsample_bytree` 0.3 |
| Primary metric | NDCG@3 |

## Results

- **Plain accuracy: about 46%.**
- **NDCG@3: about 0.70.**
- The true destination is ranked **#1 for 46%**, in the **top 2 for 78%** and in the **top 3 for 85%** of test bookers.
- Accuracy is highest for ages 20–30 (52%) and 40–50 (51%), and lowest for under-20 (34%) and 50+ (43%).
- The US (58.6% ranked #1), "other" (95% in the top 3) and France (55% in the top 3) are covered well. Australia, the Netherlands and Portugal are almost never ranked in the top 3.

## Key Insights

- About 58% of sign-ups never book, which is the largest conversion opportunity.
- US trips make up about 70% of training bookers, so international destinations are rare and hard to predict.
- Behaviour matters more than demographics: time on site, number of actions and sign-up lag outrank simple profile fields.
- Self-reported age is unreliable (mean 49.7 vs median 34, because of birth-year typos).
- A date-based split gives a more honest estimate than a random split, because user behaviour changes over time.

## Business Recommendations

- Show each new user their top-3 predicted destinations in the homepage and emails.
- Personalise strongly when model confidence is high, and fall back to popular destinations when it is low.
- Target campaigns for France, Italy and Spain at users with a high predicted probability.
- Validate age at entry, for example with a date picker.
- Use predicted demand by destination to guide host acquisition.

## Limitations and Next Steps

- Add a "will they book at all?" model in front of this one.
- Handle rare countries better with class weights, SMOTE or a hierarchical US / Europe / rest model.
- Use richer session features such as listings viewed, search filters and action sequences.
- Tune hyperparameters and compare with LightGBM and CatBoost.
- Add fairness checks across age groups.

## Tech Stack

Python, pandas, NumPy, scikit-learn, XGBoost, imbalanced-learn, Matplotlib, Seaborn, Jupyter Notebook

## How to Run

```bash
pip install pandas numpy matplotlib seaborn scikit-learn xgboost imbalanced-learn gdown
jupyter notebook Airbnb_Destination_Prediction.ipynb
```

The first notebook cell downloads the five data files with `gdown`. Run the cells from top to bottom.

## Repository Structure

```
Airbnb-Destination-Prediction
│
├── Airbnb_Destination_Prediction.ipynb
├── Images
└── README.md
```

## Author
Sudha Ravindra


