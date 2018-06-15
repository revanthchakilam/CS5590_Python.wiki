Name: Revanth Chakilam  |  ClassID: 02  | StudentID: 16241583
***
Name: Swati Singh  |  ClassID: 33  
***
Team id # 16    
***
Lab #1
***
Youtube link: [Watch the video here](https://youtu.be/aOqBqopCMT0)
***
# Introduction

This Wiki/Report contains the basic Python programming concepts which includes Object Oriented approaches (Polymorphism, Inheritance, Data Encapsulation), class design, implementing data structures(list, array, tuples, set), random number generation, logical algorithms/problems etc

# Objectives

- The motive is to understand python programming and its features to solve real time problems.
- Task #1: Any web application in order to login, the user password need to be validated against database rules. So we designed a sample logic which will validate the provided password against the password creation criteria
- Task #2: Should develop a Python function which will accept a sentence of words from the user and determine the Middle word, Longest word in the sentence and also reverses all the words in the sentence
- Task #3: A python program to display the triplet combinations in the list which gives the sum of zero.
- Task #4: To find the common and uncommon students between tow courses lists
- Task #5: Class design using object oriented approach and its features
- Task #6: Generate a random vector of size 15 and find maximum and minimum values in it

# Task 1: Validation of passwords

## Approach/Method:  
We need to take input from the user and validate the input with the password criteria. For the validation we used regular expressions for pattern matching and loops and conditional statements, user defined functions etc and displaying the success and failure messages 

![](https://github.com/revanthchakilam/CS5590_Python/blob/master/LabAssignments/LabAssignment-1/Documentation/1a.JPG)

![](https://github.com/revanthchakilam/CS5590_Python/blob/master/LabAssignments/LabAssignment-1/Documentation/1b.JPG)

# Task 2: To allow input fro the user and find Middle word, Longest word and also Reverse the words in the sentence
## Approach/Method: 
Firstly we allow input sentence from the user and initialize few variables like index, maximum length, words length and declare an empty array for the middle words and declare a list for reversing the sentence. For finding the middle word I divided the words length by 2 and based on the reminder setting the index and retrieving the middle words. For finding the longest word iterating all the words with its lengths and while comparison between the word lengths, I add the longest word to the empty string declared earlier. For reversing the sentence, iterate all the words and reverse each word and append the reversed word to the list

![](https://github.com/revanthchakilam/CS5590_Python/blob/master/LabAssignments/LabAssignment-1/Documentation/2a.JPG)

![](https://github.com/revanthchakilam/CS5590_Python/blob/master/LabAssignments/LabAssignment-1/Documentation/2b.JPG)

# Task 3: To find the triplets which sums to zero
## Approach/Method: 
From Itertools import the combinations package. Declare a list with the input and combination value as 3 such that triplets of 3 numbers are iterated. Define an empty array and initialize a variable index to 0. Now using a range function from 0 to length of the list, iterate through each value and check if sum becomes equal to zero. When the sum is equal to zero append the value from the list based on the index position.

![](https://github.com/revanthchakilam/CS5590_Python/blob/master/LabAssignments/LabAssignment-1/Documentation/3a.JPG)

# Task 4: To find the common and uncommon elements between the two classes/lists  
## Approach/Method:
Declare the input lists of 2 classes and sort both the lists. Find the length of the each list and store the values. Initialize two indexes with 0 for each of the list. Crate an empty arrays for common and uncommon students. Using condition statements (if,else,elseif,while) iterate both the list with one of the static and second list go through all elements. When ever a common element is found, append that particular name based on the list index in to the output array we created. Follow vice versa for uncommon elements.

![](https://github.com/revanthchakilam/CS5590_Python/blob/master/LabAssignments/LabAssignment-1/Documentation/4a.JPG)
![](https://github.com/revanthchakilam/CS5590_Python/blob/master/LabAssignments/LabAssignment-1/Documentation/4b.JPG)
![](https://github.com/revanthchakilam/CS5590_Python/blob/master/LabAssignments/LabAssignment-1/Documentation/4c.JPG)

# Task 5: Class design, multiple class creation, oops features etc
## Approach/Method
I have created 6 classes employee, fulltime employee,manager, recruiter, job applicants, interview schedule. Classemployee is the parent/base class which has parameters like name, dept, salary etc. Using constructor setter methods I have assigned values for the parameters and using getter methods displaying those values. Created child classes fulltime employee which extends parent class classemployee features and additionally employee city. In the same way another child class class Manager which has additional attribute experience. Scheduled an interview class which inherits from multiple classes called Recruiter and Applicants and displayed the interview schedule for the job applicant. In addition calculated the count of non full time employees and full time employees and their average salaries too.

![](https://github.com/revanthchakilam/CS5590_Python/blob/master/LabAssignments/LabAssignment-1/Documentation/5a.JPG)
![](https://github.com/revanthchakilam/CS5590_Python/blob/master/LabAssignments/LabAssignment-1/Documentation/5b.JPG)
![](https://github.com/revanthchakilam/CS5590_Python/blob/master/LabAssignments/LabAssignment-1/Documentation/5c.JPG)
![](https://github.com/revanthchakilam/CS5590_Python/blob/master/LabAssignments/LabAssignment-1/Documentation/5d.JPG)
![](https://github.com/revanthchakilam/CS5590_Python/blob/master/LabAssignments/LabAssignment-1/Documentation/5e.JPG)
 
# Task 6: Generate random array of size 15 and find min and max values from those array
## Approach/Method
Using numpy library importing it, I have declared the vector size of 15 ( using random class ) consisting of values ranging between 0 and 20. Using the predefined method "bincount" by passing "maximum repeated" as argument we can display the most frequent item from that vector.

![](https://github.com/revanthchakilam/CS5590_Python/blob/master/LabAssignments/LabAssignment-1/Documentation/6a.JPG)

# Parameters: N/A

# Evaluation/Discussion: 
The program logic is been tested with various kinds of inputs and successfully executed in all cases.

# Conclusion:
The above tasks are been implemented from knowledge gained via class lectures and In class programming.

# References:

- https://stackoverflow.com/ (for logics and errors)
- https://www.geeksforgeeks.org/ (programming basics and libraries)



