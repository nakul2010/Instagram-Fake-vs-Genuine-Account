Instagram Fake vs Genuine Account Detection
Project Overview :-

Fake and spam accounts are a serious issue on social media platforms, especially Instagram. They affect user trust, engagement quality, and overall platform credibility.

In this project, I built a machine learning model to classify Instagram accounts as fake or genuine using profile information and engagement-related features. Along with machine learning, I also performed SQL-based analysis and data visualization to better understand behavioral patterns.

This project combines Data Analysis, Machine Learning, SQL, and Visualization into one complete end-to-end workflow.

Tools & Technologies Used :-

Python

Pandas & NumPy

Matplotlib & Seaborn

Scikit-learn

SQL

Excel

Tableau (for visualization)

Dataset Information :-

The dataset contains Instagram account-level information such as:

Profile picture presence

Username characteristics

Full name details

Bio/description length

External URL availability

Privacy status

Number of posts

Number of followers

Number of accounts followed

Target label (Fake = 1, Genuine = 0)

The dataset was clean :-

No missing values

Balanced class distribution

Only two duplicate records (removed during preprocessing)

Training dataset size: 576 records
Test dataset size: 120 records

Project Workflow :-
1. Data Preparation :-

Imported and inspected the dataset

Checked for null values and duplicates

Verified data types

Confirmed balanced distribution of fake vs genuine accounts

2. Exploratory Data Analysis (EDA) :-

During analysis, I identified several behavioral differences between fake and genuine accounts:

Fake accounts often follow many users but have fewer followers

Genuine accounts tend to have stronger follower counts

Accounts without profile pictures are more likely to be fake

Usernames with higher numeric patterns are commonly associated with fake accounts

Fake accounts generally have shorter descriptions

Heatmaps, box plots, histograms, and count plots were used to visualize these differences.

3. Feature Engineering :-

I created an additional feature :-

Follower-to-Following Ratio

This helped capture abnormal engagement behavior more clearly and improved model interpretability.

Feature engineering was kept minimal to avoid overfitting due to dataset size.

4. Model Building :-

Two models were experimented with:

Decision Tree Classifier

Random Forest Classifier

The dataset was split using train-test methodology with stratification.

Random Forest was selected for its ability to handle structured data and capture non-linear relationships effectively.

Model Performance :-
Validation Performance

Accuracy: ~87%

Final Test Performance

Accuracy: 94%

Precision and Recall balanced across both classes

Confusion Matrix showed strong classification capability

The slight variation between validation and final test performance indicates good generalization with minimal overfitting.

Feature Importance Insights :-

The most important features were:

Number of followers

Profile picture presence

Follower-following ratio

Username numeric patterns

This shows that engagement behavior is a stronger indicator of authenticity than just profile details.

SQL-Based Analysis :-

In addition to machine learning, I created a structured SQL workflow:

Designed a database schema

Imported Instagram account data

Ran analytical queries to validate insights

Calculated engagement ratios using SQL

Compared fake vs genuine patterns directly in the database

This strengthened the business interpretation of the results.

Business Insights :-

From this project, the key findings are:

Low follower count combined with high following count increases fake probability

Absence of profile picture is a strong red flag

Numeric-heavy usernames are often associated with automated accounts

Engagement behavior is more reliable than basic profile attributes

These insights can help social media platforms flag suspicious accounts proactively.

Folder Structure :-

This project folder includes:

Jupyter Notebook (Model development and analysis)

Training and Test CSV files

SQL queries

Project Report (PDF & DOCX)

Database file

Supporting Excel files

Visual outputs

Future Improvements

Hyperparameter tuning using GridSearchCV

Testing Gradient Boosting or XGBoost

Expanding dataset size

Deploying the model as a web-based detection tool

Real-time API integration

Conclusion :-

This project demonstrates how machine learning, SQL analysis, and visualization can be combined to solve a real-world classification problem.

The model achieved strong accuracy and provided meaningful behavioral insights into fake account detection.

It reflects practical skills in:

Data cleaning

Exploratory analysis

Feature engineering

Model building

Performance evaluation

SQL-based validation
