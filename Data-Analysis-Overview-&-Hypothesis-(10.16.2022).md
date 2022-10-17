# Project 2. Impact of the number of citations on database long term availability

## Research Aim : 
Investigate if the popularity of databases (the number of citations of the database) impacts the availability of databases.

## Research questions: 

1. How many databases have a very high number of citations (more than 100 citations), a medium range number of citations (100 to 10 citations), low citation number (less than 10 citations), and no citations?

**Hypothesis** : One can compare the proportion of databases that have a very high number of citations to databases that have medium, low, or no citation numbers. It's anticipated that the higher number of citations impacts the availability of databases. 

 (hint: What do you think is the range of citations for most databases?)

**Methods** : One could calculate the number of databases that have a high, medium, low, or zero number of citations, and compare them using a statistical analysis

**Potential visualizations**: One could use a a bar chart to visualize the proportion across the different categories determining the number of times a database has been cited 

2. How many databases with a very high number of citations (more than 100 citations) are old databases (published more than 10 years ago) ?

**Hypothesis** : One can compare the percentage of how many old databases (published more than 10 years ago) have a very high number of citations.
(hint: What is the category of databases that should have the most citations?)

**Methods** : This can be done by calculating the percentage of old databases have a very high number of citations

**Potential visualizations**: One can use a pie chart to visualize one whole proportion between how many databases with a very high number of citations were published more than 10 years ago. 

3. Are databases with a high or medium number of citations less susceptible to be discontinued than databases with a low or no citations?

**Hypothesis** : 

**Methods** : TODO

**Potential visualizations**: TODO

## Dataset description:

2282 entries (1 entry per database). Excluded the Databases never online and the Databases never archived in Wayback Machine.


## Variables included:
- db_id : Unique identifier for the database in JL_DB dataset
- resource_name : Name of the database
- first_publication : Date of the first article publication of the database
- total_citations : Number of citations for the article(s) describing the database
- available_2022 : TRUE if the database is available online in 2022, FALSE if not
- last_accessible_year : If the database is not accessible in 2022, date of the last accessible year archived in the wayback machine
