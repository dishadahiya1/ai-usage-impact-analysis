# AI Usage & Impact Analysis

## Project Overview

This is an Excel-based data analysis project focused on understanding AI usage patterns among students and professionals.

The project explores how people use different AI tools, their productivity, accuracy, and usage behaviour through data preparation and Excel-based analysis.

The objective is to apply Excel functions to transform raw data into meaningful categories and develop practical data analysis skills.

## Dataset Description

**Dataset:** AI_Usage_and_Impact_on_Students_and_Professionals

The dataset contains information related to:
- User demographics
- AI tools and their purposes
- AI usage patterns
- Productivity scores
- Accuracy ratings
- Working hours
- Recommendation responses

## Tools Used

- Microsoft Excel
- Excel Formulas & Logical Functions
- GitHub

## Work Completed So Far

### 1. Data Preparation

- Explored the dataset and its available columns.
- Worked with the dataset in Microsoft Excel.
- Added calculated columns to categorise and evaluate different aspects of AI usage.

### 2. Calculated Columns & Excel Formulas

Added four calculated columns using Excel's logical functions.

**1. Accuracy Status**

Used the IF function to classify users based on their accuracy rating.

Formula:

`=IF(O2<=3,"Low Performer","High Performer")`

Categories:
- Low Performer
- High Performer

**2. Accuracy Status for All**

Used the IFS function to create more detailed accuracy categories.

Formula:

`=IFS(O2=2,"Low",O2=3,"Moderate",O2=4,"Good",O2=5,"Excellent")`

Categories:
- Low
- Moderate
- Good
- Excellent

**3. AI Usage Status**

Used the IFS function to categorise AI usage based on the usage value.

Formula:

`=IFS(K2<=2,"Normal Work",K2<=6,"Good Work Productivity",K2>6,"Over Usage")`

Categories:
- Normal Work
- Good Work Productivity
- Over Usage

**4. Work & Recommendation Status**

Used the AND function to check two conditions simultaneously.

Formula:

`=AND(R2>8,S2="yes")`

Conditions:
- Working hours are greater than 8.
- Recommendation response is "yes".

The formula returns TRUE when both conditions are satisfied and FALSE otherwise.

## Excel Functions Practised

| Function | Application |
|---|---|
| IF | Conditional classification |
| IFS | Multiple-condition classification |
| AND | Evaluating multiple conditions simultaneously |

## Skills Developed

- Working with structured datasets
- Creating calculated columns
- Applying logical functions
- Building conditional classifications
- Evaluating multiple conditions
- Understanding formula-based data analysis

## Current Project Status

**In Progress**

This project is being developed incrementally as I continue practising Excel and applying different analytical techniques to the dataset.

More calculated columns, formulas, and analysis will be added as the project progresses.

## Author

**Disha Dahiya**

LinkedIn: www.linkedin.com/in/disha-dahiya9729

---

*Learning by doing — applying Excel functions to real-world-style data analysis scenarios.*

