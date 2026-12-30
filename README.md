# California's Hands On Educational Gap
Hands-on education is often sought out as a primary source of bridging academic experience to real-world career skill building. By providing a palette of tools and a plethora of information, this kind of academic approach is meant to strengthen the student. In California high schools, students are provided the opportunity to engage with Career Technical Educational Pathways (CTE). 
CTE pathways aim to help students connect classroom lectures to careers, technical skills, and future college or workforce opportunities. 

This Project aims to observe and analyze California's College/Career Indicator dataset to understand if **California students are being prepared for their future college careers and occupations through hands-on learning equally across student groups.** 


## Data Source
This project uses the California Department of Education's College/Career Indicator (CCI) dataset. This dataset includes information about whether high school students are considered prepared for college or careers, based on several measures including, (and mainly), the completion of Career Technical Education pathways.

#### For this project, I decided to compare student groups using two measures:
1. Overall college or career preparedness rate
2. CTE pathway-plus preparedness rate


## College Readiness 

![education-policy-cte-analysisimage1](Charts/CTER.png)
---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
College and career readiness rates varies by student groups. This chart illustrates that there is 60.2 percent gap on student groups (Asian students at 77.9%) that are more likely to be counted as prepared for college or career than those at the bottom of the chart (Foster Youth at 17.7%).

## CTE Pathway-Plus Preparedness by Student Group

![education-policy-cte-analysisimage2](Charts/CTPP.png)
---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
CTE pathway-plus preparedness is a measurable form of hands-on education in California's accountability system. An apparent difference with the first chart highlights the limitations of CTE pathways by failing to illustrate what kind of courses students are taking within CTE as well as how they are performing. Inadequacy can be seen in the rough translation from Chart 2: CTE Pathways, to Chart 1: Career/College Readiness. For example, in Chart 2, Asian students, Filipino students, and socioeconomically disadvantaged students remain at the 3 highest percentages to complete CTE pathways with a grade of C- or better. While going back to observing Chart 1, the rank at which socioeconomic disadvantaged students stand on is not as clearly omitted, they fall to the sixth peg while Asian and Filipino students consistently rank first and second. Which can only allude to the circumstantial disadvantages that we are not able to see only through pure data. 

#### Method of Analysis

I downloaded the CCI dataset and manipulated it in Google Sheets to conduct an EDA. I filtered the data to state-level records using 'rtype = X' so the analysis would focus on California overall, rather than individual schools or districts. 
Then I created two pivot tables. The first illustrating the average overall college/career preparedness rates by student group. The second, comparing the average CTE pathway-plus readiness rate by student group. I sorted both pivot tables in descending order and removed "ALL" categories to defer arbitrary data. 

## What the Data Alone Fails to Show

The data shows the differences in college/career readiness, and CTE pathway-plus preparedness across all registered student groups. It can even help identify where gaps appear in California's education accountability data. Yet, the data lacks the ability to fully explain these differences and why gaps like these persist. It cannot show us whether students had equal access to CTE courses, counselors, adequate resources, transportation, work-based learning, or capstone courses. It also fails to illustrate whether students showed an interest in enrolling in CTE but were unable to due to scheduling, funding, or even inadequate grading thresholds that keep students from over and underperforming. 

![PACEANALYSIS](Charts/PACE.png) 
*Source: Policy Analysis for California Education (PACE), Figure 5*
---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
Policy Analysis for California Education (PACE) combines a multitude of datasets to perform a deep analysis on gender, race, and industry sector. While the overall CTE pathway completion seems to vary little by race, the differences come are only more apparent when found across specific industry sectors. These differences in the data confirm that Latine students are 54 percent of the graduating cohort of the CTE program, and 54 percent of the Building and Construction program that CTE provides (PACE, 2023). 


### Academic, Ethical, and My Concerns

The dataset is empirical data but it in itself is not enough to understand the constraints that follow. These numbers should not be interpreted as individual failures. Differences across student groups may reflect unequal access to scholarly resources, career pathways, counseling, transportation (as stated above), stable housing, disability support, as well as English learner accessibility. A more complete analysis and illustration of the possible resources accessible by students and staff is needed to determine how these resources play their part in students' lives. This would mean interviewing students, teachers, counselors, CTE coordinators, and educational policy analyists.

## Takeaway

Hands-on education is an important part of California's college and career readiness system. Evidently it is correlated with an increased graduation rate of high school students across California (PACE, 2023). Even so, the data alone suggests that career and college readiness is not equal across student groups. CTE pathways may offer students valuable career-connected learning, but understanding that the variables that take part in why certain schools have certain programs are not arbitrary, helps paint a clearer picture on the program as a whole itself. 


#### References
* Boochever, A., Bennett, S. R., & Kurlaender, M. (2023, November). *Career technical education among California high school graduates*. Policy Analysis for California Education (PACE). https://edpolicyinca.org/publications/career-technical-education-among-california-high-school-graduates
* * Policy Analysis for California Education (PACE): [Career Technical Education Among California High School Graduates](https://edpolicyinca.org/publications/career-technical-education-among-california-high-school-graduates) — Boochever, Bennett, & Kurlaender (November 2023)

#### Structure
- Google Sheets Analysis: [My Google Sheet](https://docs.google.com/spreadsheets/d/1o7HCRQHzQM-9FALLs237yu3-2e7tR1gAYpClMB2mYqM/edit?usp=sharing)
- College/Career Indicator Dataset: [CA Gov Datasets](https://www.cde.ca.gov/ta/ac/cm/ccidatafiles.asp)
- Datasource (2024-2025): [24-25 Dataset](https://www3.cde.ca.gov/researchfiles/cadashboard/ccidownload2025.xlsx) 


## Status
- Ongoing research on the target demographic of certain industries and how this may be related to economic mobility and historical materialism rather than discriminatory or related nuances.

