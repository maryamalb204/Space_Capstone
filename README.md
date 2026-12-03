# Space_Capstone
# SpaceX Falcon 9 Landing Prediction

## Project Overview
This project analyzes SpaceX Falcon 9 launch data to understand and predict the success of the first-stage landing.

The main goal is to explore launch data, identify patterns, and compare different machine learning models.

## Tools and Technologies
- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Plotly and Dash
- Scikit-learn
- Google Colab

## Data Analysis
The dataset contains 90 launch records and 18 columns.

The analysis includes:
- Successful and unsuccessful landings.
- Landing success by launch site.
- Payload mass and landing success.
- Landing success based on the number of flights.

## Machine Learning Models

Three classification models were tested:

| Model | Accuracy |
|---|---:|
| Logistic Regression | 77.78% |
| Decision Tree | 72.22% |
| SVM | 66.67% |

Logistic Regression achieved the highest accuracy among the three models.

## Interactive Dashboard
An interactive dashboard was created using Dash and Plotly. It includes:
- Launch site selection.
- Landing success pie chart.
- Payload mass range slider.
- Payload mass versus landing outcome scatter plot.

## Conclusion
The results show that Logistic Regression performed better than the other tested models. Data visualization and machine learning helped us understand the factors related to Falcon 9 landing success.

## Project Files
- Jupyter Notebook
- Project Report
- Project Presentation
