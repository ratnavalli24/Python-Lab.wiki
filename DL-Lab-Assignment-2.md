** NAME: RATNAVALLI AVASARALA**

**CLASS ID: 5**

**TASK**

1.Implement the Text classification with CNN model with a new data set (minimum 5 classes) which is not used in class.
2.Show the graph in Tensor Board.
3.Change the hyperparameter (E.g. Learning Rate) and compare the result.

**INTRODUCTION:**

The purpose of this assignment is to implement text classification using CNN with 5 classes. It allows one or more classes to a text file based on their content. These classes are chosen according to the previous taxonomy. 

**OBJECTIVE:**

The objectives of this assignment are
1)	To get more used and learn more about tensor flow by working on multi-level text classification using CNN.
2)	To monitor the changes in the accuracy and loss by changing the necessary hyperparameters, to understand the working of CNN and to obtain the results in the graphs of Tensor board.


**APPROACHES/METHODS:**

As I have been taught how to use and work with the TensorFlow from the introduction of this course, I tried to apply a similar approach learned from the last lecture’s source code on multi-class CNN using different kinds of data sets.

**WORKFLOW:**

**DATASET:**

For this project, I have chosen five different datasets from various movie rating sites like IMDB, Rotten tomatoes etc. and applied CNN text classification on them.

**PARAMETERS:**

The parameters I have used for this classification are
1)	Learning Rate
2)	Embedded size
3)	Display steps
4)	No of iterations
5)	Words
6)	Max labels
7)	Epoch

![](https://github.com/ratnavalli24/Python-Lab/blob/master/DL%20Assignment%202/Documentation/1.png)

**Evaluation and discussion:**

1)I used the soft max classifier for predicting the output for the datasets.
2) I have used the loss and accuracy functions to learn about the datasets and modified the hyperparameters accordingly to check the changes in these two.
3) Hyperparameters are declared using initial values.
4) After padding the words max pooling with convolution is applied.
5)From the results, the accuracy and loss percentages are obtained, and their graphs are plotted in the tensor board.
6) The outputs are monitored by changing the required hyper parameters until the highest accuracy is
 obtained.

![](https://github.com/ratnavalli24/Python-Lab/blob/master/DL%20Assignment%202/Documentation/2.png)

The outputs of the code and accuracy for different changes in the hypermeters are shown below:

**FIRST DATA SET**

![](https://github.com/ratnavalli24/Python-Lab/blob/master/DL%20Assignment%202/Documentation/3.png)

![](https://github.com/ratnavalli24/Python-Lab/blob/master/DL%20Assignment%202/Documentation/4.png)

![](https://github.com/ratnavalli24/Python-Lab/blob/master/DL%20Assignment%202/Documentation/5.png)

**SECOND DATA SET**

![](https://github.com/ratnavalli24/Python-Lab/blob/master/DL%20Assignment%202/Documentation/6.png)

![](https://github.com/ratnavalli24/Python-Lab/blob/master/DL%20Assignment%202/Documentation/7.png)

![](https://github.com/ratnavalli24/Python-Lab/blob/master/DL%20Assignment%202/Documentation/8.png)

**THIRD DATA SET**

![](https://github.com/ratnavalli24/Python-Lab/blob/master/DL%20Assignment%202/Documentation/9.png)

![](https://github.com/ratnavalli24/Python-Lab/blob/master/DL%20Assignment%202/Documentation/10.png)

![](https://github.com/ratnavalli24/Python-Lab/blob/master/DL%20Assignment%202/Documentation/11.png)

**FOURTH DATA SET**

![](https://github.com/ratnavalli24/Python-Lab/blob/master/DL%20Assignment%202/Documentation/12.png)

![](https://github.com/ratnavalli24/Python-Lab/blob/master/DL%20Assignment%202/Documentation/13.png)

![](https://github.com/ratnavalli24/Python-Lab/blob/master/DL%20Assignment%202/Documentation/14.png)

Out of the shown sets, I found my model works with the highest accuracy with the hyperparameters of the third set.

**OUTPUT GRAPHS:**

Below are the graphs obtained for the cnn model and I have taken the screenshots of accuracy and loss graphs for one of the datasets considered above.

![](https://github.com/ratnavalli24/Python-Lab/blob/master/DL%20Assignment%202/Documentation/15.png)

![](https://github.com/ratnavalli24/Python-Lab/blob/master/DL%20Assignment%202/Documentation/16.png)

![](https://github.com/ratnavalli24/Python-Lab/blob/master/DL%20Assignment%202/Documentation/17.png)










