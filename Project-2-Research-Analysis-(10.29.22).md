# Research Aim: 
Investigate if the popularity of databases (the number of citations of the database) impacts the availability of databases.

# Methods: 
Protocol 5 Video specifically for the Project 2 Dataset


# Research questions: 

1. How many databases have a very high number of citations (more than 100 citations), a medium range number of citations (100 to 10 citations), low citation number (less than 10 citations), and no citations?

- To find the number of databases that had No citation we used a function with a certain criteria to calculate: =COUNTIFS('2.Project2_Dataset'!D$2:D$2282,0)
- The Number of Low citations was calculated using the same function but different criteria for this particular data range: =COUNTIFS('2.Project2_Dataset'!D$2:D$2282,">0",'2.Project2_Dataset'!D$2:D$2282,"<10")
- The Number of Medium Citations was found using this function and criteria from the data set: =COUNTIFS('2.Project2_Dataset'!D$2:D$2282,">=10",'2.Project2_Dataset'!D$2:D$2282,"<=100")
- A Very high number of Citations was calculated using this specific function and criteria:
 =COUNTIFS('2.Project2_Dataset'!D$2:D$2282,">=100")

Conclusions and results : A pie chart was used to visualize that there were 30 databases with No citations, there were 362 databases that had <10 citations, approximately 1148 databases had 10-100 citations, and 746 databases had over 100 citations.

2. How many databases with a very high number of citations (more than 100 citations) are old databases (published more than 10 years ago) ?
- We calculated the number of old and new databases from the total number of databases in the 4 citation categories above.
- Please refer to the excel file for the specific formula, function and criteria for each category. 

Conclusions and Results: A Bar chart was used to visualize out of the 30 databases that had no citations 1 was old from before the year 2012 and 29 were newer databases published in or after 2012. We can see that out of 362 databases that had less than 10 citations, 65 of them were old databases, and 297 databases were newer published in or after the year 2012. Out of the 1148 databases that had 10-100 citations, 600 were old, and 543 of them were newer databases.Lastly, Out of the 746 databases that had More than 100 citations, 522 were old, and 224 were new. 

3. Are databases with a high or medium number of citations less susceptible to be discontinued than databases with a low or no citations?
- We calculated the number of databases that were discontinued or still available from the total number of databases in the 4 citation categories from the first question.
- Here is an example of the formula, function, criteria and conditions used to calculate how many databases were available or discontinued for the 30 databases that had zero citations: 
=COUNTIFS('2.Project2_Dataset'!D$2:D$2282,0,'2.Project2_Dataset'!E2:E2282,TRUE) was used for sources that were available, and =COUNTIFS('2.Project2_Dataset'!D$2:D$2282,0,'2.Project2_Dataset'!E2:E2282,FALSE) was used for discontinued sources

- Please refer to the excel file for the specific formula, function, criteria, and conditions for each number found in each category

Conclusions and Results: A stacked bar chart was used to visualize that out of the 30 databases that had no citations 26 were available and 4 were discontinued. Out of the 362 databases that had (<10 citations) we see that 272 are available, and 90 are discontinued. While out of the 1148 databases that had (10-100 citations) we see that 613 are available and 530 were discontinued. Lastly, out of the 746 databases that had (>100 citations) we see that 524 databases are available while 222 were discontinued.




