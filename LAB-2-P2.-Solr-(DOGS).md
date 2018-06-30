### SOLR (Dogs Use case) *personal idea

For this Lab I decided to go ahead with some sample Dog data to create queries against using SOLR. Here in this next few screenshots you can see the general setup creating the --instancedir and the file space that holds my schema.

## Objective
The objective of this lab was to show use cases and and QT (Query-Times) through using Solr on top of Lucene. Which is very close to 0 with the near real-time indexing done on the information.

## The Data
Explaining the data set I went with some general information about dogs such as name and relative weight, then I went into classification of their family, and I thought it needed something a little more to make my search criteria a little more robust and fun, so I figured it would be a good idea if they were rescued or not.

## Eval
So upon evaluation I created my queries based upon a few of these questions.
1. How many rescues were female?
2. what were the size of the dogs that were rescued.
3. what was the size of rescued dogs that were not female.
4. difference between rescues of male vs female. 
 -Some of these were generated in mostly nested queries (as its more fun and intuitive).
*Also in each image shown 'Query-Time' is relatively 0. As real-time indexing is done on the system as you make a call.

## Conclusion
After investigating and playing more with SOLR it's clear to see the use case of on-site use for real-time queries on a set of data. But as the system gets much, much larger it will bog down because of the real-time indexing could only cache so much as the cluster the data set is put on. which ultimately, if you have many fields to index on your eating up more space and blocks which can actually slow down your queries. Also, as a final note 'at-run-time' indexing isn't always the best solution for fast queries. Creating your own indexing blocks is most of the time preferred and the system doesn't always make the best choices for optimal queries.
