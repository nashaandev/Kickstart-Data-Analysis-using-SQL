# Analyse the success of Kickstarter projects using SQL 

**Dataset**: Kickstarter data from Kaggle
https://www.kaggle.com/datasets/kemical/kickstarter-projects/data \
**Skills**: SQL

## Task
Use SQL to explore the platform’s project data to find what separates funded from failed campaigns: success rates by category, the relationship between funding goals and outcomes and the level of backer support. This is a pure SQL analysis project as a standalone demonstration of querying skills.

### Business Task/Questions:
1. What types of projects are most likely to be successful?
2. Which projects fail?

### Step 1: Retrieving Column Data Types
Identify the column names and data types for the ksprojects table

``` sql
SELECT 
    *
FROM pragma_table_info('ksprojects');
```

### Step 2: Initial Selection of Rows and Columns
Pull the relevant columns from the ksprojects table to assess a project's result based on its main category, amount of money set as a goal, number of backers, and amount of money pledged.

``` sql
SELECT
    id, 
    main_category,
    goal,
    backers,
    pledged
FROM
    'ksprojects'
LIMIT 10
```

## Analysis
### Step 3: Filtering by Category
Filter the projects by project state to learn know more about the projects that weren't successful.

``` sql 
SELECT main_category, goal, backers, pledged
  FROM ksprojects
  WHERE state = 'failed' OR 
  state = 'canceled' OR 
  state = 'suspended'
  GROUP BY main_category
  ORDER BY pledged
  LIMIT 10
```
Results show that the projects with the following main categories did not receive any backers or pledges:
* Crafts
* Dance
* Games
* Publishing
* Technology

### Step 4: Filtering by Quantity
Filter to only see projects with atleast 100 backers and $20,000 pledged. 
``` sql 
SELECT main_category, backers, pledged, goal
 FROM ksprojects
WHERE state IN ('failed', 'canceled', 'suspended') AND
backers >= 100 AND
pledged >= 20000
LIMIT 10;
```
The results showed projects in Film & Video and Technology mostly fell into this category. 

### Step 5: Sorting Results
View failed projects by category, along with the percentage of the goal that was funded.

``` sql
SELECT main_category, backers, pledged, goal, (pledged/goal) AS pct_pledged
  FROM ksprojects
 WHERE state IN ('failed')
   AND backers >= 100 AND pledged >= 20000
   ORDER BY main_category asc, pct_pledged desc 
 LIMIT 10
```
The result is that Art projects were the most common that failed, when they had more than 100 backers and over $20,000 pledged. 

### Step 6: Applying Conditional Logic
Grouping the projects into categories based on the condition of meeting its pledge goal. 

``` sql
  SELECT main_category, backers, pledged, goal,
         pledged / goal AS pct_pledged
            
       ,CASE 
       WHEN pledged/goal >=1 THEN 'Fully funded'
       WHEN pledged/goal >=0.75 AND pledged/goal <=1 THEN 'Nearly funded'
       WHEN pledged/goal <0.75 THEN 'Not nearly funded' 
       END AS funding_status
             
    FROM ksprojects
   WHERE state IN ('failed')
     AND backers >= 100 AND pledged >= 20000
ORDER BY main_category, pct_pledged DESC
   LIMIT 10;
```
   
The results show that despite some of the projects nearly meeting their pledge goal, Art projects are still failing, suggesting the number of backers or funding are not key contributers to the failing of the project.

## Further Analysis
Identify the level of backer support for each project category.
``` sql
SELECT
    main_category, 
    state, 
    backers
    
    ,CASE 
    WHEN backers >=70000 THEN 'High backer support'
    WHEN backers <= 70000 AND backers >=500 THEN 'Mid backer support'
    WHEN backers <500 THEN 'Low backer support'
    END AS backer_support
    
FROM `ksprojects`

ORDER BY backers desc
```
Results show that Games projects received the most support, with 219382 backers, followed by Design (154926 backers), then Technology (105857 backers). 

## Summary
Reminder of the business questions:
1. What types of projects are most likely to be successful?
2. Which projects fail?

Results suggest that the type of projects which are most likely to be successful include Games, Design and Technology. Whilst Art projects commonly fail regardless of number of backers and pledged amount. 

