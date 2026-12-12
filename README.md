# AI Usage & Impact on Students and Professionals

## Project Overview

This project explores how students and professionals use Artificial Intelligence (AI) in their daily lives and how it affects their productivity, accuracy, time management, and overall satisfaction.

Using Microsoft Excel, I am working with an AI usage dataset to clean, organize, and analyze the data. I am also creating additional calculated columns using Excel formulas to understand user behavior, identify usage patterns, and classify users based on different conditions.

The project focuses on developing practical Excel skills through hands-on data cleaning, logical functions, and data classification.

## Dataset Description

The dataset contains information about AI users, including:

- **User Information:** User ID, Age, Gender, Country, User Type
- **Education & Profession:** Education Level, Profession
- **AI Usage:** AI Tool, AI Purpose, AI Usage Hours Per Day, Tasks Performed
- **Financial Information:** Monthly Income, Monthly AI Cost
- **Performance Metrics:** Productivity Score, Accuracy Rating, Satisfaction Score, Time Saved Hours Per Week
- **User Feedback:** Would Recommend, Work or Study Hours Per Day

## Excel Skills & Techniques

### Excel Functions Used

- IF
- IFS
- AND
- OR
- IF with AND
- IF with OR
- NUMBERVALUE

### Excel Features & Tools

- Data Cleaning
- Applying Filters
- Creating Calculated Columns
- Using Logical Conditions for Data Classification
- Converting text values into numbers

## Daily Practice & Problem Solving

Along with cleaning and organizing the dataset, I am solving new questions and creating practical problems based on the available dataset every day.

These questions help me:

- Improve my understanding of the dataset.
- Practise Excel formulas and logical functions.
- Apply different conditions to real-world data scenarios.
- Develop problem-solving and analytical thinking skills.
- Explore patterns and relationships within the data.

I am continuously adding new questions, solutions, and formulas to strengthen my Excel skills and improve my ability to work with data.

## Calculated Columns Created

- Accuracy Status
- Accuracy Status for All
- AI Usage Status
- Work & Recommendation Status
- High Engagement Flag
- Client Segmentation
- Billing Criteria Fixed

## Formula Implementation

### 1. Billing Criteria Fixed

**Formula:**
```excel
=NUMBERVALUE(IF(OR(O2>5,H2>5000),"20","5"))
```

**Logic:**

- Uses the OR function to check two conditions.
- If the value in O2 is greater than 5 OR the value in H2 is greater than 5000, the billing criteria is set to 20.
- If neither condition is met, the billing criteria is set to 5.
- NUMBERVALUE converts the returned text value into a numeric value.

This creates a fixed billing classification based on the specified conditions.

## Project Objectives

- Explore AI adoption among students and professionals.
- Understand AI usage patterns and user behavior.
- Examine productivity, accuracy, and satisfaction levels.
- Practice Excel logical functions and conditional formulas.
- Classify users based on multiple conditions.
- Develop practical data handling and analytical skills.

## Tools Used

- Microsoft Excel
- GitHub for project documentation and version control

## Project Status

**Ongoing**

This project is being updated as I learn and apply new Excel functions and techniques. New calculated columns, formulas, analysis, questions, solutions, and insights will be added as the project progresses.
