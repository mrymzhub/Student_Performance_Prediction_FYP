# Student Performance Prediction using Machine Learning

## Project Overview
This project focuses on predicting student performance and identifying students who may be academically at risk. The aim is to explore how machine learning techniques can support early intervention in educational settings.

A synthetic dataset was created to simulate student academic records, using key indicators such as attendance, coursework scores, and exam results.

Two machine learning models were implemented and compared:
- Logistic Regression (baseline model)
- Random Forest (advanced model)

---

## Objectives
- To predict whether a student is at risk of poor academic performance
- To compare the performance of different machine learning models
- To identify the most important factors influencing student risk

---

## Dataset
The dataset used in this project is synthetically generated due to ethical and privacy considerations.

Features included:
- Attendance (%)
- Coursework score
- Exam score

Target variable:
- Risk status (1 = At Risk, 0 = Not At Risk)

---

## Methodology
The project follows a structured machine learning workflow:

1. Data generation
2. Data preprocessing (feature selection, train-test split, scaling)
3. Model training:
   - Logistic Regression
   - Random Forest
4. Model evaluation using:
   - Accuracy
   - Precision
   - Recall
   - F1-score
5. Feature importance analysis

---

## Results
The Random Forest model achieved higher accuracy and recall compared to Logistic Regression, making it more effective at identifying at-risk students.

Feature importance analysis showed:
- Exam score had the highest impact
- Attendance and coursework also contributed significantly

---

## Tools and Technologies
- Python
- Google Colab
- Pandas
- NumPy
- Scikit-learn
- Matplotlib

---

## Project Structure
- `student_performance_prediction.ipynb` – Main notebook
- `student_data.csv` – Generated dataset (optional)
- `README.md` – Project documentation

---

## How to Run
1. Open the notebook in Google Colab or Jupyter Notebook
2. Run all cells from top to bottom
3. View outputs, results, and visualisations

---

## Ethical Considerations
This project uses synthetic data to avoid privacy issues related to real student records. The aim is to demonstrate methodology rather than analyse real individuals.

---

## Author
Maryam Abbasi  
BSc Data Science and Analytics  
University of Westminster
