# Data Jobs Dashboard | Power BI

![Data Jobs Dashboard Overview](images/overview.gif)

**[📊 Open Interactive Dashboard](https://app.powerbi.com/view?r=eyJrIjoiNTVjMDA4YzUtZmQ5Yi00NmRiLThjNGUtNWI5ODU1MGRiNWJmIiwidCI6IjFjOWYyN2VmLWZlZTYtNDVmNC05YTY0LTI1NWE4YzhlMjVhNSIsImMiOjh9)**

---

## Project Overview

This dashboard was built to help **job seekers and career switchers** better understand the 2024 data job market. Instead of scattered job postings across multiple platforms, I created a single, interactive tool to explore job counts, salary trends, and global distribution of data-related roles.

The project is based on a real-world dataset of data science job postings and demonstrates end-to-end Power BI development — from data cleaning to advanced interactivity.

---

## Key Insights & Findings

During the analysis I discovered several important patterns:

- **Data Engineer**, **Data Analyst**, and **Data Scientist** are by far the most in-demand roles.
- **Median annual salary** across data roles is approximately **$120K**, with significant variation depending on title and experience.
- A major limitation of the dataset is that **salary information is missing for the majority of postings**.  
  To highlight this issue, I added a dedicated table showing the percentage of known salary data per job title (many roles have less than 20–30% salary coverage). This is critical context when interpreting compensation trends.

---

## Dashboard Structure

### Page 1 — High-Level Market Overview
- Key KPIs (total jobs, companies, median salaries)
- Trend of job postings over time
- Top job titles by volume
- Education mention frequency across roles

### Page 2 — Job Title Drill-Through
- Detailed view for any selected job title
- Salary distribution (Annual & Hourly)
- Work-from-home and benefits statistics
- Global job distribution on map
- Top hiring platforms

---

## Technical Skills Demonstrated

- **Power Query (ETL)**: Data cleaning, handling missing values, data type transformations, and creating calculated columns.
- **DAX & Measures**: Created key metrics including median salaries and dynamic aggregations.
- **Data Modeling & Interactivity**: Implemented slicers, drill-through actions, bookmarks, and buttons for smooth navigation.
- **Visualization**: Built a mix of charts (bar, column, line, area, map, gauge, table) with thoughtful formatting and color usage.
- **Dashboard Design**: Focused on clarity, hierarchy, and user experience for non-technical audiences (job seekers).

---

## Data Limitations

One important finding from this project is the **incomplete salary data**. Many job postings do not disclose compensation, which can skew the analysis. I intentionally included a table showing the percentage of known salary data per role to make this limitation transparent to users.

---

## Conclusion

The Data Jobs Dashboard transforms scattered job market data into an actionable tool. It not only showcases my technical Power BI skills but also demonstrates analytical thinking — particularly in identifying and transparently communicating data quality issues.

**Technologies used:** Power BI Desktop, Power Query, DAX

**Dataset:** 2024 Data Science Job Postings