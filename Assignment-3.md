                                                # Lab Assignment - 3

NAME: Ratnavalli Avasarala

CLASS ID : "5"

OBJECTIVE: The primary purpose is to make a prediction on any dataset using Linear Discriminant Analysis, to apply Linear and RBF Kernal on SVM, to apply Lemmatization on any of the considered text files and also performing Bigram and lastly to find the results of the K nearest neighbors with K values.

1)Pick any dataset from the dataset sheet in the class sheet and make one prediction model using your imagination with Linear Discriminant Analysis. In the report provide convincible explanations about the difference of logistic regression and Linear Discriminant Analysis.b.You can also pick dataset of your own.*

![](https://github.com/ratnavalli24/Python-Lab/blob/master/Assignment%203/Documentation/3-1%20py.JPG?raw=true)

plot:

![](https://github.com/ratnavalli24/Python-Lab/blob/master/Assignment%203/Documentation/3-1%20output.JPG?raw=true)

Summary :

Linear Discriminant Analysis is that in which more than 2 classes are taken, while the accuracy value is more compared to Logistic Regression in which only 2 classes are considered.

2)Implement Support Vector Machineclassification, 1)Choose one of the dataset using the datasets features in the scikit-learn2)Load the dataset3)According to your dataset, split the data to 20% testing data, 80% training data(you can also use any other number)4)Apply SVC with Linear kernel5)Apply SVC with RBF kernel6)Report the accuracy of the model on both models separately and report their differences if there is7)Report your view how can you increase the accuracyand which kernel is the best for your dataset and why?

Source Code:
![](https://github.com/ratnavalli24/Python-Lab/blob/master/Assignment%203/Documentation/3-2%20py.PNG?raw=true)
![](https://github.com/ratnavalli24/Python-Lab/blob/master/Assignment%203/Documentation/OUTPUT%202..PNG?raw=true)

Summary :

Accuracy Score/Linear Kernal : 0.9666666666666667

Accuracy Score/RBF Kernal : 0.9666666666666667.

So, the obtained accuracies are 0.967 and 0.967 for both Linear and RBF respectively. So, according to my view both Linear and RBF are considered equal, where as in few cases Linear has high accuracy value for which it is considered to be the best.

3)Write a program Take an Inputfile. Use the simple approach below to summarize a text file:-Read the file-Using Lemmatization, apply lemmatization on the words-Apply the bigram on the text-Calculate the word frequency (bi-gram frequency) of the words(bi-grams)-Choose top fivebi-gramsthat has been repeated most-Go through the original text that you had in the file-Find all the sentences with those most repeated bi-grams-Extract those sentences and concatenate -Enjoy the summarization.

![](https://github.com/ratnavalli24/Python-Lab/blob/master/Assignment%203/Documentation/INPUT%20FILE.PNG?raw=true)

![](https://github.com/ratnavalli24/Python-Lab/blob/master/Assignment%203/Documentation/3-3.JPG?raw=true)

![](https://github.com/ratnavalli24/Python-Lab/blob/master/Assignment%203/Documentation/OUTPUT%203.1..PNG)

![](https://github.com/ratnavalli24/Python-Lab/blob/master/Assignment%203/Documentation/OUTPUT%203.2..PNG)

4)Report your views on the k nearest neighbor algorithm when we change the K how it will affect the accuracy. Provide a good justification about the changes of the accuracy when we change the amount of K.For example: compare the accuracy when K=1 and K is a big number like 50, why the accuracy will change.

code:

![](https://github.com/ratnavalli24/Python-Lab/blob/master/Assignment%203/Documentation/3.4.JPG)

output
![](https://github.com/ratnavalli24/Python-Lab/blob/master/Assignment%203/Documentation/4%20out.JPG)

plot
![](https://github.com/ratnavalli24/Python-Lab/blob/master/Assignment%203/Documentation/4%20outplot.JPG)

Summary :

Considering the value of n_neighbors=1, the accuracy score value is more comparing to n_neighbors=30. Also, the accuracy scores are observed to be inverse.

References:

www.scikitlearntutorial.com

www.stackoverflow.com

www.youtube.com

https://pythonspot.com/tokenizing-words-and-sentences-with-nltk




