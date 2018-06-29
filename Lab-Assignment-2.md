Name: Revanth Chakilam  |  ClassID: 02  | StudentID: 16241583
***
Name: Swati Singh  |  ClassID: 33  
***
Team id # 16    
***
Lab #2
***
Youtube link: [watch the full video here](https://youtu.be/HRZJhTIIR-4)
***
# Introduction

This Wiki/Report contains the basic Python programming concepts which include "Introduction to machine learning, Terminology in machine learning, Regression, Clustering, Classification, Bias versus variance, evaluating model, Natural Language processing, Python NLTK package, Stemming, POS, Lemmatization, n-grams, Name entity recognition

# Objectives

- Task #1: Pick any dataset from the dataset sheet in the class sheet and make one prediction model using your imagination with Linear Discriminant Analysis
- Task #2: Implement Support Vector Machine classification
- Task #3: Reading an input and applying NLP techniques on the data
- Task #4: Report your views on the k nearest neighbor algorithm when we change the K how it will affect the accuracy. 

# Task 1: Linear Discriminant Analysis

## Approach/Method:  
I have selected the iris data for my linear discriminant analysis. Firstly import all the necessary packages and load the iris data. Declare the necessary test, train variables and split the data between the test and training. I have assigned 30% test data. Apply the logistic regression and LDA model and do the prediction. Later I have found the accuracy of both the model predictions and displayed on the console. 

The fundamental methods are different between Logistic regression and LDA. Discriminant analysis creates discriminant function(s) in order to maximize the difference between the groups on the function. Logistic regression works like ordinary least squares regression but on the logit of the dependent variable.

Discriminant analysis is really used only for categorization. Logistic regression is often used when we aren’t even interested in categorization but in getting the odds ratios for each variable.

![](https://github.com/revanthchakilam/CS5590_Python/blob/master/LabAssignments/LabAssignment-2/documentation/1a.JPG)

![](https://github.com/revanthchakilam/CS5590_Python/blob/master/LabAssignments/LabAssignment-2/documentation/1b.JPG)

![](https://github.com/revanthchakilam/CS5590_Python/blob/master/LabAssignments/LabAssignment-2/documentation/1c.JPG)

# Task 2: Implement Support Vector Machine classification

## Approach/Method: 
I have selected the iris data for my linear discriminant analysis. Firstly import all the necessary packages and load the iris data. Declare the necessary test, train variables and split the data between the test and training. I have divided the data into 20% testing data, 80% training data. Followed by, I have applied SVC with both the kernel models a) Linear kernel b) RBF kernel. 

I have predicted against the test data and calculated the accuracies for both the models and displayed them. From my results, RBF kernel model accuracy is consistently high along with splitting of test data. With IRIS dataset into consideration, RBF kernel is best. 

You can increase the by normalizing the data, using the ensemble technique, which works like a democracy by taking votes from different sets of classifiers. You can also use a validation set, so instead of splitting the data into test and training, you would split the test into a test, training, and validation set and then do training, validation, and proceed to test.

![](https://github.com/revanthchakilam/CS5590_Python/blob/master/LabAssignments/LabAssignment-2/documentation/2a.JPG)

![](https://github.com/revanthchakilam/CS5590_Python/blob/master/LabAssignments/LabAssignment-2/documentation/2b.JPG)

![](https://github.com/revanthchakilam/CS5590_Python/blob/master/LabAssignments/LabAssignment-2/documentation/2c.JPG)

# Task 3: Applying Natural Language Processing techniques

## Approach/Method: 
I have imported the necessary packages and nltk packages for performing NLP operations. I have created the input file with a text corpus and read the file. Then I loaded the input file data into a different variable and applied tokenization using wordnet database. Then I applied lemmatization to each word and printed the lemmas for each word by iterating each word through the corpus and applying it to the lemmatizer function. Then applied bigrams to the corpus and found the frequency count for each bigram. Also found the top 5 bigrams using counter functions. Applied concatenation in the end,

![](https://github.com/revanthchakilam/CS5590_Python/blob/master/LabAssignments/LabAssignment-2/documentation/3a.JPG)

![](https://github.com/revanthchakilam/CS5590_Python/blob/master/LabAssignments/LabAssignment-2/documentation/3b.JPG)

![](https://github.com/revanthchakilam/CS5590_Python/blob/master/LabAssignments/LabAssignment-2/documentation/3c.JPG)

![](https://github.com/revanthchakilam/CS5590_Python/blob/master/LabAssignments/LabAssignment-2/documentation/3d.JPG)

![](https://github.com/revanthchakilam/CS5590_Python/blob/master/LabAssignments/LabAssignment-2/documentation/3e.JPG)

# Task 4: Report your views on the k nearest neighbor algorithm when we change the K how it will affect the accuracy.

## Approach/Method: 

If k value is huge, the accuracy would be very bad because it would point entire data at the most frequent class.
If K value is too small like K=1 then model will become very complex 
The simplest solution is K-Fold Cross Validation. Its advantages are
(i)	you typically have only a few possible candidates for K 
(ii)	performance is rather monotone on the number of neighbors.
An alternative widely used technique is bootstrapping. The choice of K equal to the square root of the number of instances is an empirical rule-of-thumb popularized by the "Pattern Classification"
The things I observed from the results was that value of K=10 was found through rigorous experiments to be the best k value to use for K Nearest Neighbor. Therefore, we can find a good KNN for our specific model through trial and error process.

## k=1
![](https://github.com/revanthchakilam/CS5590_Python/blob/master/LabAssignments/LabAssignment-2/documentation/4a.JPG)

## output
![](https://github.com/revanthchakilam/CS5590_Python/blob/master/LabAssignments/LabAssignment-2/documentation/4b.JPG)

## k=80
![](https://github.com/revanthchakilam/CS5590_Python/blob/master/LabAssignments/LabAssignment-2/documentation/4c.JPG)

## output
![](https://github.com/revanthchakilam/CS5590_Python/blob/master/LabAssignments/LabAssignment-2/documentation/4d.JPG)

# Parameters: N/A

# Evaluation/Discussion: 
The program logic is been tested with various kinds of inputs and successfully executed in all cases.

# Conclusion:
The above tasks are been implemented from knowledge gained via class lectures and In-class programming.

# References:

- https://stackoverflow.com/ (for logic and errors)
- https://www.geeksforgeeks.org/ (programming basics and libraries)
- https://www.youtube.com/
- https://www.researchgate.net/ (choosing a k value)


