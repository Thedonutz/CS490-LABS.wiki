1.0 Objective

The objective for this part of the Lab was to Convert a data set to be parsable and readable into the classification models of the naive-bayes, random-tree, and decision for machine learning.

2.0 Approach

The initial set-up consisted of parsing the data into the a readable format.
I found early on a python script to easily convert the CSV files from the data sets into Libsvm files through a little manipulation. Afterwards I formulated a question.

I wanted to find out the frequency of Successful treatment which was a 1/0 in the last column of features. So naturally, first step was to switch it into my first label slow as my question.
Next, I setup the classification models and smoothed them with a few different parameters to ensure best results.

Following are Screencaptures and code of the models and running matrices with accuracy/times.

3.0 Full Source Code

![Classification Model](https://imgur.com/4i1rvgc.jpg)
![model2](https://imgur.com/a/r5P3Ogj.jpg)

