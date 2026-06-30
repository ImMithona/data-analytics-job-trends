# Data Analyst Job Market Analysis

## Overview

This project analyzes the U.S. data analyst job market using Python to uncover which skills employers value most, how those skill demands evolve over time, and which technologies offer the best combination of salary and demand.

The analysis is based on a filtered U.S. dataset of 206,292 job postings (17 features), including information on job titles, salaries, locations, and required skills. The project follows a full data analysis workflow, from data cleaning and transformation to exploratory analysis and data visualization, to extract meaningful insights from real-world job market data.

---

## Questions

This project answers the following questions:

1. What skills are most in demand across the three most common data careers?
2. How has demand for Data Analyst skills changed throughout the year?
3. Which roles and technical skills offer the highest salaries?
4. Which skills provide the best combination of demand and salary?

---

## Tools

* Python
* Pandas
* Matplotlib
* Seaborn
* Jupyter Notebook

---

# Analysis

## 1. Most In-Demand Skills

### Question

Which technical skills appear most frequently in the three most common data careers?

### Approach

I identified the three most common data roles in the dataset and calculated the percentage of job postings requesting each skill. The five most requested skills for each role were then compared using grouped bar charts.

### Visualization

![Most Optimal Skills for Data Analysts in the US with Coloring by Technology](img/1.png) 

### Results

The comparison highlights clear differences in employer expectations across Data Analysts, Data Scientists, and Data Engineers.

### Insights

* SQL is consistently one of the most requested skills across all three careers.
* Python dominates Data Science and Data Engineering positions.
* Data Engineering roles require more cloud and infrastructure technologies, while analyst roles emphasize business intelligence tools.

---

## 2. Skill Demand Trends

### Question

How has employer demand for Data Analyst skills changed over time?

### Approach

I filtered the dataset to Data Analyst positions and grouped job postings by month to calculate how frequently each technical skill appeared throughout the year.

### Visualization

![Most Optimal Skills for Data Analysts in the US with Coloring by Technology](img/2.png) 

### Results

The line chart reveals how demand for the five most common Data Analyst skills evolved month by month.

### Insights

* SQL remained the most consistently requested skill.
* Excel experienced noticeable growth toward the end of the year.
* Python, Tableau, and Power BI maintained relatively stable demand.

---

## 3. Salary Analysis

### Question

Which data careers and technical skills offer the highest salaries?

### Approach

I first compared salary distributions across major data careers before focusing specifically on Data Analyst positions. I then analyzed both the highest-paying skills and the most frequently requested skills to compare compensation with market demand.

### Visualization

![Most Optimal Skills for Data Analysts in the US with Coloring by Technology](img/3.png) 

![Most Optimal Skills for Data Analysts in the US with Coloring by Technology](img/4.png) 

### Results

Salary distributions show substantial differences between roles, while the skill comparison highlights the gap between highly paid and highly requested technologies.

### Insights

* Senior data roles command significantly higher salaries.
* Specialized technical skills are associated with higher compensation.
* Core tools such as SQL and Excel remain essential despite not always being the highest-paying.

---

## 4. Optimal Skills

### Question

Which technical skills provide the strongest balance between demand and salary?

### Approach

I combined salary and demand metrics into a single analysis by calculating both the frequency of each skill in job postings and its median salary. These metrics were visualized using scatter plots to identify high-value skills.

### Visualization

![Most Optimal Skills for Data Analysts in the US with Coloring by Technology](img/5.png) 

### Results

The scatter plot makes it easy to identify skills that are both widely requested and financially rewarding.

### Insights

* Python, SQL, and Tableau provide one of the strongest combinations of demand and salary.
* Oracle and SQL Server command high salaries despite lower demand.
* Programming and database technologies generally offer stronger earning potential than productivity tools.

---

## Conclusion

This project demonstrates an end-to-end exploratory data analysis workflow, including data cleaning, transformation, visualization, and insight generation. By answering practical business questions with data, the analysis provides a clearer understanding of current hiring trends and the technical skills that are most valuable in today's data analytics market.

**Credits:** This project was developed as part of my data analytics learning journey, based on the free course and resources provided by Luke Barousse.
