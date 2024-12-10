# Project 5. Evolution of the number of authors involved in database constructions

## Research Aim : 
Investigate how the number of researchers involved in database design and release evolved through time and if the team size impacts the availability of databases

## Research questions: 

1. How did the number of authors associated to databases evolved over time?

**Hypothesis** : Over time, the number of author contributions per database and overall has increased. 

**Methods** : For each publication, Compare the number of authors on databases from 20 years ago to more recent databases. 

**Potential visualizations**: Scatter plot or line plot

2. How many databases have a large number of authors (more than 10), a medium number of authors (10 to 5), a low number of authors (less than 5)?

**Hypothesis** : Most databases have a to medium number of authors (i.e., 10 to 5), as large teams may be less common due to resource constraints and most publications involve a relatively focused group.

**Methods** : Categorize the number of authors variable into three categories: Low (<5 authors), Medium (5-10 authors), and High (>10 authors)
and determine through distribution the number of publications each category has associated with it.

**Potential visualizations**: Histogram or box plot

3. What is the proportion of available/unavailable databases with a high, medium or low number of authors? 

**Hypothesis** : There is a higher proportion of databases with a medium or high number of authors that are available online in 2024. Larger teams might lead to better-maintained and more widely disseminated databases. smaller teams might struggle with the upkeep and availability of databases.

**Methods** : The count of databases that are available and unavailable for each author category (High, Medium, and Low).

**Potential visualizations**: Bar chart or pie chart

## Dataset description:

2355 entries (1 entry per database). Excluded the Databases never published online.

## Variables included:
- db_id : Unique identifier for the database in JL_DB dataset
- resource_name : Name of the database
- first_publication : Date of the first article publication of the database
- nb_authors_max: Number of authors in the article(s) for this database. When several publications were describing the same database, the maximum number of authors was selected.
- available_2024 : TRUE if the database is available online in 2024, FALSE if not
