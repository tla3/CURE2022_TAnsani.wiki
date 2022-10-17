# Project 2. Impact of the number of citations on database long term availability

## Research Aim : 
Investigate if the popularity of databases (the number of citations of the database) impacts the availability of databases.

## Research questions: 

1. How many databases have a very high number of citations (more than 100 citations), a medium range number of citations (100 to 10 citations), low citation number (less than 10 citations), and no citations?

**Hypothesis** : We can compare the number of databases that have a very high number of citations to databases that have medium, low, or no citation numbers. It's anticipated that the higher and lower number of citations impacts the availability of databases. 

 (hint: What do you think is the range of citations for most databases?)

**Methods** : One could then calculate the number of databases that have a high, medium, low, or zero number of citations, and compare them using a statistical analysis 

**Potential visualizations**: A bar chart could be used to visualize the proportion across the different ranking categories that details how many databases been cited a certain amount of times

2. How many databases with a very high number of citations (more than 100 citations) are old databases (published more than 10 years ago) ?

**Hypothesis** : The goal is to try to find the percentage of how many old databases (published more than 10 years ago) have a very high number of citations.
(hint: What is the category of databases that should have the most citations?)

**Methods** : This can be done by calculating the percentage of the number of old databases that have a very high number of citations

**Potential visualizations**: One can use a pie chart to visualize one whole proportion between how many databases with a very high number of citations were published more than 10 years ago. 

3. Are databases with a high or medium number of citations less susceptible to be discontinued than databases with a low or no citations?

**Hypothesis** : We want to explore the availability of databases falling under the category of high and medium number of citations to the availability of databases with low to no citations. 

**Methods** : One can calculate how many databases with a high or medium number of citations were discontinued out of the total number of databases in the high or medium number of citation category. This calculation can be done for how many databases were discontinued with low or no citations out of the total number of databases in the little to no citation category. 

**Potential visualizations**: a histogram/ box and whisker plot may be the best to visualize the distribution of 1 variable (# of discontinued databases) across the categories of databases with a high and medium number of citations to databases with low or no citations. 

## Dataset description:

2282 entries (1 entry per database). Excluded the Databases never online and the Databases never archived in Wayback Machine.


## Variables included:
- db_id : Unique identifier for the database in JL_DB dataset
- resource_name : Name of the database
- first_publication : Date of the first article publication of the database
- total_citations : Number of citations for the article(s) describing the database
- available_2022 : TRUE if the database is available online in 2022, FALSE if not
- last_accessible_year : If the database is not accessible in 2022, date of the last accessible year archived in the wayback machine
