# Project 5. Evolution of the number of authors involved in database constructions

## Research Aim : 
Investigate how the number of researchers involved in database design and release evolved through time and if the team size impacts the availability of databases

## Research questions: 

1. How did the number of authors associated to databases evolved over time?
I calculated the average number of authors associated with databases for each publication year to understand how the number of authors evolved over time. This was derived from the Project5_dataset sheet, using the following fields: 
first_publication: The year when a database was first published. 
nb_authors_max: The maximum number of authors associated with the database.
The result is a trend analysis showing how the average team size (number of authors) changed across publication years. The evolution of these values could help identify trends such as increasing or decreasing collaboration levels in database development over time. The results how that there is no significant increase or decrease in the number of authors per database over time. I used a scatter plot, and the linear equation demonstrates a slight increase in the number of authors but not of a significant increase, so in conclusion the number of authors per database relatively stayed the same throughout the years (From 1994-2022).  

2. How many databases have a large number of authors (more than 10), a medium number of authors (10 to 5), a low number of authors (less than 5)? I calculated the total number of databases grouped by the number of authors into three categories:
Low number of authors (<5): Databases created by fewer than 5 authors. Total: 579 databases
Medium number of authors (5–10): Databases created by 5 to 10 authors. Total: 1,104 databases
High number of authors (>10): Databases created by more than 10 authors. Total: 669 databases
These numbers provide insights into the distribution of databases based on team size. The medium-author group dominates the total database count. I used pie chart for research question 2 as the visualization. The main results showcase how 5-10 authors hold the majority of databases created. This significant difference suggests that databases are most commonly developed by teams of medium size, likely because such teams balance collaboration and efficiency. Smaller teams may face resource limitations, leading to fewer databases. Larger teams might have greater resources but could encounter coordination challenges, reducing their relative share. The medium group appears to be the most productive and prevalent for database creation.

3. What is the proportion of available/unavailable databases with a high, medium or low number of authors
I calculated the proportion of available and unavailable databases within each author category (high, medium, and low)
High number of authors (>10): Available: 429 (64%), Unavailable: 240 (36%).
Medium number of authors (5–10): Available: 539 (49%), Unavailable: 564 (51%).
Low number of authors (<5): Available: 205 (35%) Unavailable: 373 (65%).
I used a bar chart to highlight the results that reveal that the likelihood of database availability increases with the size of the author team. Larger teams seem better at maintaining databases, likely due to shared responsibilities, broader expertise, and better resource management. Medium-sized teams strike a balance but still face challenges, as slightly more than half of the databases in this group are unavailable. Smaller teams struggle the most with database sustainability, possibly due to limited manpower, funding, or expertise. In conclusion the data suggests a strong correlation between team size and database sustainability.
