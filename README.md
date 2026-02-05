# Predicting Vinho Verde Wine Quality with Machine Learning

## Project Overview
This project applies machine learning techniques to predict the quality of Vinho Verde white wines based on their physicochemical properties. Using a dataset of 4,898 wine samples, the goal was to determine if chemical features—such as acidity, sugar content, and alcohol levels—could reliably predict subjective quality ratings.

As a Master's student in Business Analytics specializing in the FMCG sector, this project complements my broader research into value-based pricing. While my Master's Thesis focuses on unstructured text data, this repository demonstrates my capability to handle structured datasets and build predictive classification models that outperform baseline benchmarks.

## Business Context and Value
For wine suppliers, quality assessment is traditionally time-consuming and subjective. Automating this process using data offers tangible business value:

* **Efficient Pricing:** By accurately classifying wines into "Good" or "Bad" quality tiers, suppliers can set value-based prices more effectively.
* **Targeted Marketing:** Understanding quality drivers helps in segmenting products for the right consumer groups.
* **Production Optimization:** Identifying that features like alcohol level and volatile acidity are key quality drivers allows producers to refine their winemaking process.

## Methodology & Results
The analysis followed a standard data science lifecycle, comparing multiple algorithms to find the best fit for the business problem.

1.  **Exploratory Data Analysis (EDA):** Analyzed 11 chemical features. Key insight: Alcohol level and volatile acidity showed the strongest correlation with perceived quality.
2.  **Model Comparison:** Tested **Logistic Regression** against a **Random Forest Classifier** to determine the best approach for binary classification (Good vs. Bad quality).
3.  **Key Results:**
    * **Random Forest Classifier** proved to be the superior model, achieving **84% accuracy** (compared to 75% for Logistic Regression).
    * **AUC Score:** Achieved an AUC of **0.90**, indicating excellent discrimination capability.
    * **Recall:** Improved recall from 50% (Baseline) to **70%**, ensuring fewer high-quality wines are misclassified.

## Technologies Used
* **Language:** Python
* **Data Manipulation:** Pandas, NumPy
* **Visualization:** Matplotlib, Seaborn
* **Machine Learning:** Scikit-learn (Random Forest, Logistic Regression)

## File Structure
* `Wine Quality Prediction.ipynb`: The main Jupyter Notebook containing the full analysis, code, and visualizations.

## Contact
**Topias Lahikainen**
M.Sc. Student in Business Analytics | Aalto University | https://www.linkedin.com/in/topiaslahikainen/
