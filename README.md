# Polycystic Ovary Syndrome (PCOS) Prediction

MCA Main Project, MES College of Engineering, Kuttippuram (APJ Abdul Kalam Technological University), 2022-23.

> Originally built in 2022-23 as my MCA main project. This code was re-uploaded to GitHub in 2026. Commit dates reflect the upload, not the original development.

## Overview

PCOS is a hormonal disorder that affects women of reproductive age and is often detected late. This project uses machine learning to predict the chance of PCOS from clinical and physical parameters, and provides a web application where users can enter their details and view a prediction.

## Dataset

- Clinical dataset of 541 patients (177 with PCOS) and 43 features
- Split into 80% training and 20% testing data

## Machine learning approach

- Data preprocessing and feature engineering
- Chi-squared based feature selection to keep the most important features
- Exploratory data analysis to find patterns linked to PCOS
- Ten models compared: SGD, Linear Regression, Random Forest, Bayesian Ridge, SVM, K-Neighbors, MLP, Logistic Regression, Gaussian Naive Bayes and Gradient Boosting
- Gaussian Naive Bayes gave the best results in the original evaluation, checked with ten-fold cross-validation
- Note: the dataset is small, so these results should be treated as a student project result, not a clinical tool

## Web application

Three roles:

- **User:** register and log in, enter symptoms and details to get a PCOS prediction, upload an ultrasound image for image-based prediction, send complaints, ask doubts and view replies and notifications
- **Expert:** log in, view and reply to user doubts, post tips, view notifications
- **Admin:** log in, manage experts, block or unblock users, reply to complaints, manage notifications

## Tech stack

- Python
- [Web framework, e.g. Flask: check the imports in `web coding.py`]
- [Machine learning libraries, e.g. scikit-learn, Pandas: check your imports]
- SQL database (`db.sql`) with `dbconnection.py`
- HTML templates

## Project structure

```
src/
  static/        CSS, images and form assets
  templates/     admin, expert and user pages
  dbconnection.py
  web coding.py  main application file
db.sql           database schema
```

## How to run

1. Install Python 3 and the required libraries: [list them here]
2. Create a database and import `db.sql`
3. Update the database details in `dbconnection.py`
4. Run `web coding.py` and open `http://127.0.0.1:5000` in a browser

## Development process

Built using Agile (Scrum) over four sprints, with user stories, a product backlog and sprint reviews.

## Author

Jalva Jebin M K