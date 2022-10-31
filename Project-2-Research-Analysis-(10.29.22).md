# Research Aim: 
Investigate if the popularity of databases (the number of citations of the database) impacts the availability of databases.

# Methods: 
Protocol 5 Video specifically for the Project 2 Dataset


# Research questions: 

1. How many databases have a very high number of citations (more than 100 citations), a medium range number of citations (100 to 10 citations), low citation number (less than 10 citations), and no citations?

- No citations: Was calculated using the formula =COUNTIFS('2.Project2_Dataset'!D$2:D$2282,0)
- Number of Low citations: was calculated using the formula =COUNTIFS('2.Project2_Dataset'!D$2:D$2282,">0",'2.Project2_Dataset'!D$2:D$2282,"<10")
- Number of Medium Citations: was found using the formula =COUNTIFS('2.Project2_Dataset'!D$2:D$2282,">=10",'2.Project2_Dataset'!D$2:D$2282,"<=100")
- Very high number of Citations: was calculated using =COUNTIFS('2.Project2_Dataset'!D$2:D$2282,">=100")


- Conclusions and results :
2. How many databases with a very high number of citations (more than 100 citations) are old databases (published more than 10 years ago) ?

3. Are databases with a high or medium number of citations less susceptible to be discontinued than databases with a low or no citations?

