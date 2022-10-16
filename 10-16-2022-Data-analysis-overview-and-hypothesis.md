# Project 6. Types of discontinued databases

## Research Aim : 
Propose a classification of discontinued databases to better understand what happens to discontinued resources.

## Research questions: 

1. How many discontinued databases had a long life-span (more than 10 years), medium life span (10 to 5 years) or short life span (less than 5 years)?

**Hypothesis** : More databases had a short lifespan than the other period because even if it is short, 5 years is still a long time to continue the database

**Methods** : Research databases to find their lifespan and palce them into their respective category

**Potential visualizations**: bar graph

2. What is the most common error messages for databases discontinued more than 10 years ago, more than 5 years ago, or in the past 5 years?

**Hypothesis** : The age of discontinuation would probably not affect the error message 

**Methods** : Access the discontinued databases and record error messages to find a correlation or disprove a correlation
**Potential visualizations**: scatter plot

3. How many discontinued databases were very popular and had a high number of citations (more than 100 citations), a medium range number of citations (100 to 10 citations), low citation number (less than 10 citations), and no citations?

**Hypothesis** :Most discontinued datasets were probably less popular or had less citations

**Methods** : Find the number of citation each database had and find the percentage of each category

**Potential visualizations**: pie chart

## Dataset description:

847 entries (1 entry per database). Only includes discontinued databases that are not accessible in 2022.

## Variables included:
- db_id : Unique identifier for the database in JL_DB dataset
- resource_name : Name of the database
- first_publication : Date of the first article publication of the database
- last_accessible_year : Date until which the database was available and archived in the wayback machine
- unavailable_message : Error message displayed when trying to access the database
- total_citations; Total number of citations for the database