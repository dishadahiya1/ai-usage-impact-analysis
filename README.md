# AI Usage & Impact on Students and Professionals | Excel

## Project Overview

This project explores how students and professionals use Artificial Intelligence (AI) in their daily lives and examines its impact on productivity, accuracy, time management, and overall satisfaction.

Using **Microsoft Excel**, I worked with a dataset containing **300 records and 30 columns** to clean, organize, and analyse AI usage patterns. I applied Excel formulas, logical functions, and lookup functions to create calculated columns, classify users, and explore relationships across different variables.

The project also includes **8+ Pivot Tables, 8+ charts, KPI cards, and an interactive Excel dashboard** to summarize data and communicate key insights through visualizations.

## Dataset Overview

The dataset contains **300 records and 30 columns**, covering different aspects of AI adoption and usage.

Key information includes:

- **User Information:** User ID, Age, Gender, Country, User Type.
- **Education & Profession:** Education Level, Profession.
- **AI Usage:** AI Tool, AI Purpose, AI Usage Hours Per Day, Tasks Performed.
- **Financial Information:** Monthly Income, Monthly AI Cost.
- **Performance Metrics:** Productivity Score, Accuracy Rating, Satisfaction Score, Time Saved Hours Per Week.
- **User Feedback:** Would Recommend, Work or Study Hours Per Day.

## Tools & Technologies

- Microsoft Excel
- Excel Formulas & Functions
- Pivot Tables
- Excel Charts & Dashboards
- GitHub for Documentation and Version Control

## Data Preparation & Cleaning

Before performing the analysis, the dataset was reviewed and prepared to improve consistency and usability.

Key activities included:

- Reviewing and organizing raw dataset records.
- Identifying and handling data inconsistencies.
- Applying filters to explore specific user groups.
- Converting text-based numeric values into numerical formats.
- Creating additional calculated columns using Excel formulas.

## Excel Skills & Techniques

### Excel Functions Used

- `IF()`
- `IFS()`
- `AND()`
- `OR()`
- Nested `IF()` with `AND()`
- Nested `IF()` with `OR()`
- `NUMBERVALUE()`
- `VLOOKUP()`
- `XLOOKUP()`

### Excel Features & Tools

- Data Cleaning and Preparation
- Calculated Columns
- Logical Conditions and User Classification
- Pivot Tables (8+)
- Dashboard Creation
- Data Visualization (8+ Charts)
- KPI Cards
- Interactive Dashboard Elements

## Calculated Columns Created

Additional columns were created using Excel formulas to apply logical conditions and classify users based on defined criteria.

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

- Uses `OR()` to evaluate two conditions.
- If O2 is greater than 5 OR H2 is greater than 5000, the billing criteria is set to 20.
- If neither condition is met, the billing criteria is set to 5.
- `NUMBERVALUE()` converts the returned text into a numeric value.

This demonstrates how nested logical functions can be used to apply conditional business rules and create calculated fields.

## Project Objectives

- Explore AI adoption among students and professionals.
- Understand AI usage patterns and user behaviour.
- Examine productivity, accuracy, and satisfaction levels.
- Identify patterns across different user groups.
- Apply Excel formulas to create calculated columns and classifications.
- Summarize data using Pivot Tables and visualizations.
- Present findings through an interactive Excel dashboard.

## Key Learning Outcomes

Through this project, I gained practical experience in:

- Cleaning and organizing datasets in Excel.
- Applying logical and lookup functions.
- Creating calculated columns using multiple conditions.
- Summarizing data using Pivot Tables.
- Building charts and KPI cards.
- Developing an interactive dashboard.
- Exploring data relationships and identifying patterns.
- Improving analytical thinking through practical data questions.

## Project Status

**Ongoing**

This project is being updated as I explore additional Excel techniques, work on analytical questions, and develop further insights from the dataset.
