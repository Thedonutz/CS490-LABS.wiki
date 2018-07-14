### FIFA Spark DB/RDD

For this Lab I decided to go ahead with World Cup data to create queries against Spark RDD/SqlContext. Spark is a very simple to use library ontop of hadoop that makes map/reduce along with 

## Objective
The objective of this lab was to show use cases through PySpark using SparkRDD And SparkSQLContext. Which both are very similar but a different approach if using RDD.

## The Data
Explaining the data set I went with is basically just the WorldCup Data. There were 3 tables to choose from in the Data Set provided, SO...I choose the easiest one in which to conduct queries against without conflicting table names in the CSV file. Which tends to happen with SparkSQL.

## Eval
So upon evaluation I created my queries based upon a few of these questions.
1. Distinct Winner/2nd/3rd/4th placements
2. Won more than Once
3. Distinct # of winners.
4. Distinct Runner-ups.
5. Distinct # of 3+4 placements.
6. Total Goals scored by year.
7. Avg Attendance ASC.
8. Total matches played throughout the years.
9. Avg Matches played per year.
10. Min/Max number of goals scored in Cup/per Year.

## Conclusion
After investigating and playing more with SparkDF/RDD/SqlContext. All the wonderful things that make up a Dataframe. It isn't easy. There are many factors that can alter your queries and/or change how you think something should be modeled if you don't confirm the schema of your DF upon importing a file directly into a DF. Other than that, it is extremely powerful being able to use it on top of Hadoop with an integrated library.
