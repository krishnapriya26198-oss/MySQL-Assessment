# MySQL-Assessment
E-Commerce Customer Churn Analysis
# E-Commerce Customer Churn Analysis Using MySQL

Project Overview

This project focuses on analyzing customer churn in the e-commerce industry using historical customer and transactional data.

The objective is to understand customer behaviour and identify factors that may contribute to customer attrition. The project explores customer attributes such as tenure, preferred payment methods, satisfaction scores, purchasing behaviour, complaints, and cashback amounts.

The insights from this analysis can help e-commerce businesses improve customer satisfaction, develop effective retention strategies, and build long-term customer relationships.

 Dataset

The dataset contains customer information, including:

- Customer tenure
- Preferred login device
- City tier
- Warehouse-to-home distance
- Preferred payment mode
- Gender and marital status
- App usage hours
- Registered devices
- Preferred order category
- Satisfaction score
- Coupon usage
- Order count
- Cashback amount
- Customer churn and complaint status

Dataset: [Download E-Commerce Customer Churn Dataset](https://drive.google.com/uc?export=download&id=1iKKCze_Fpk2n_g3BIZBiSjcDFdFcEn3D)

 Project Objectives

- Clean and prepare the customer dataset.
- Handle missing values using appropriate statistical methods.
- Identify and remove outliers.
- Standardize inconsistent categorical values.
- Transform the dataset for better analysis.
- Analyze customer churn patterns and purchasing behaviour.
- Explore the relationship between customer complaints and churn.
- Identify customer preferences related to payment methods and order categories.
- Analyze customer returns and their relationship with churn.

 Project Workflow

 1. Data Cleaning
- Handled missing values using mean and mode imputation.
- Removed outliers from the warehouse-to-home distance column.
- Standardized inconsistent values in device, order category, and payment mode columns.

2. Data Transformation
- Renamed columns for consistency and readability.
- Created new columns to represent customer complaint and churn status.
- Removed redundant original columns after transformation.

 3. Data Exploration and Analysis
- Analyzed active and churned customer distributions.
- Examined customer tenure and cashback patterns.
- Explored customer complaints and satisfaction levels.
- Identified customer preferences across payment methods and order categories.
- Analyzed purchasing behaviour, coupon usage, and app engagement.
- Compared churn patterns across warehouse-to-home distance categories.
- Investigated customer behaviour based on city tier and marital status.

 4. Customer Returns Analysis
- Created a separate customer returns table.
- Inserted customer return records.
- Combined customer and returns information using table joins.
- Explored the relationship between customer returns, complaints, and churn.

 Tools & Technologies

- Database: MySQL
- SQL Environment: MySQL Workbench

 Skills Demonstrated

- SQL Data Cleaning
- Data Transformation
- Data Exploration
- Data Analysis
- Handling Missing Values and Outliers
- Aggregate Functions
- Subqueries
- Conditional Logic
- Table Joins
- Relational Database Management

 Project Outcome

This project demonstrates the use of SQL to clean, transform, and analyze real-world e-commerce customer data.

It provides insights into customer churn, purchasing behaviour, satisfaction, complaints, and returns, helping businesses better understand customer attrition and identify opportunities to improve customer retention.


Created as part of a SQL and Data Analytics project.
