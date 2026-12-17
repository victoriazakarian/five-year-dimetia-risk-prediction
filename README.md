🧠 Five-Year Dementia Risk Prediction

A machine learning project focused on predicting the risk of dementia onset within five years using clinical and cognitive assessment data from the PAQUID longitudinal study.

📌 Project Overview

This project explores the application of machine learning techniques to early dementia risk prediction. Using clinical and cognitive assessment data, multiple classification algorithms were developed, optimized, and evaluated to identify individuals at risk of developing dementia within a five-year period.

The project also incorporates unsupervised learning techniques to explore patterns and structures within the dataset.

📊 Dataset

The dataset originates from the PAQUID longitudinal study.

Description	Value
Original observations	2,250
Unique patients	500
Variables	12
Eligible patients for modeling	321
Positive cases	31
Negative cases	290

Note: The dataset is imbalanced, with significantly fewer positive cases than negative cases. This was considered during model evaluation.

⚙️ Methodology

The project followed a structured machine learning workflow:

Data Collection: Data collection and web scraping.
Data Cleaning and Preprocessing: Handling missing values, inconsistencies, and preparing the dataset.
Exploratory Data Analysis (EDA): Investigating variable distributions and relationships.
Correlation Analysis: Applying Pearson and Spearman correlation methods.
Feature Engineering: Preparing and selecting relevant predictive features.
Model Development: Training multiple machine learning classification algorithms.
Hyperparameter Optimization: Searching for optimal model configurations.
Model Evaluation: Applying nested cross-validation to assess model performance.
🤖 Machine Learning Algorithms

The following supervised learning algorithms were implemented and evaluated:

Decision Tree
K-Nearest Neighbors (KNN)
Logistic Regression
Gaussian Naive Bayes
Support Vector Machine (SVM)
Random Forest
🔍 Unsupervised Learning

Unsupervised learning techniques were also applied to explore the underlying structure of the dataset:

Principal Component Analysis (PCA): Dimensionality reduction and visualization.
K-Means Clustering: Identifying groups of observations based on their characteristics.
Silhouette Score Analysis: Evaluating clustering quality and separation.
🏆 Final Results

The final model evaluation using nested cross-validation achieved the following results:

Metric	Result
Accuracy	84.79%
Recall	80.00%

These results demonstrate the potential of machine learning approaches for identifying individuals at risk of dementia.

Given the imbalanced dataset, recall is particularly important because it reflects the model's ability to identify positive cases.

🛠️ Technologies & Tools
Programming Language: Python
Data Manipulation: Pandas, NumPy
Data Visualization: Matplotlib, Seaborn
Machine Learning: Scikit-learn
Web Scraping: BeautifulSoup
Development Environment: Jupyter Notebook, Google Colab
📂 Project Structure
text
Five-Year-Dementia-Risk-Prediction/
│
├── notebooks/          # Jupyter notebooks and analysis
├── data/               # Dataset (if redistribution is permitted)
├── README.md
└── requirements.txt    # Project dependencies (if available)

🚀 View the Complete Project

Explore the complete implementation, data analysis, visualizations, and machine learning experiments:

View Project on Google Colab

View GitHub Repository

👩‍💻 Author

Victoria Zakaryan

French University in Armenia (UFAR)

⚠️ Disclaimer

This project was developed for academic and research purposes only. It is an educational machine learning experiment and is not intended to serve as a clinical diagnostic tool or replace professional medical evaluation.

⭐ If you find this project interesting, feel free to explore the repository!
