Name: Revanth Chakilam  |  ClassID: 02  | StudentID: 16241583
***
Name: Swati Singh  |  ClassID: 33  
***
Team id # 16    
***
Lab #2
***
Youtube link: [Watch the video here]()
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

If we make K a giant number then it will look at a lot of nearest neighbors, take the majority of them and assign the most frequent class, so the accuracy would be very bad because it would label everything as the most frequent class, which would not be true.

If we make K too small like K=1 then the model will become incredibly complex because it will look at its nearest neighbor and if that one neighbor is class 2 then it will be class 2, but then if we take one next to it and that one ended up being class 3 then you’ll have a class 2 and 3 next to it, and if that continues you could end up with a checkered-like pattern, and a very complex model that won’t be able to generalize well.

The simplest solution is probably K-Fold Cross Validation:
You can use this method for any kind of model selection, but it is particularly suited here since: (i) you typically have only a few possible candidates for K (e.g. in the order 3 - 10 or 50 - 100); and (ii) performance is rather monotone on the number of neighbours.
An alternative, widely used technique is bootstrapping. The choice of K equal to the square root of the number of instances is an empirical rule-of-thumb popularized by the "Pattern Classification"

What I learned from the results is that K=10 was found through extensive experimentation to be the best number to use for KNN. Obviously, we can also find a good KNN for our specific model through trial and error.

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


