📊 Decision Tree Classifier for Customer Churn Prediction

📌 Project Overview

This project implements a Decision Tree Classifier to predict customer churn using demographic and behavioral data.
The goal is to identify whether a customer is likely to churn (leave) or not churn, based on historical purchase and customer information.

Decision Trees are chosen because they are easy to interpret, visualizable, and suitable for explaining decision logic.


🎯 Objective

To build a machine learning model that predicts customer churn

To analyze important features influencing churn

To visualize decision rules using a Decision Tree graph

📂 Dataset

Customer Churn Dataset

Contains:

Demographic attributes

Purchase details

Payment information

Target column: Churn
> Note: Identifier columns such as Customer ID, Customer Name, and Purchase Date are removed during preprocessing.

⚙️ Technologies Used

Python

Pandas

NumPy

Scikit-learn

Matplotlib

Seaborn

🛠️ Methodology

1. Imported required libraries
2. Loaded and explored the dataset
3. Cleaned the data and removed unnecessary columns
4. Encoded categorical variables using Label Encoding
5. Split the dataset into training and testing sets
6. Trained a Decision Tree Classifier using entropy criterion
7. Evaluated the model using accuracy, confusion matrix, and classification report
8. Visualized:

Feature importance bar graph

Decision Tree structure
📈 Model Evaluation

The model is evaluated using:

Accuracy Score

Confusion Matrix

Classification Report


These metrics help assess the performance of the classifier on unseen test data.


📊 Visualizations

Feature Importance Bar Graph
Shows which features contribute most to churn prediction.

Decision Tree Diagram
Displays the decision-making rules learned by the model in a tree structure.

✅ Results

The Decision Tree successfully identifies patterns related to customer churn.

Important features influencing churn are clearly highlighted.

The tree visualization provides transparency and interpretability.

📌 Conclusion

This project demonstrates how Decision Tree classifiers can be effectively used for customer churn prediction.
The interpretability of the model makes it suitable for business decision-making and academic analysis.

▶️ How to Run the Project

1. Clone the repository
2. Install required libraries
   pip install pandas numpy scikit-learn matplotlib seaborn
3. Update the dataset path in the code
4. Run the Python script







Just tell me 👍
