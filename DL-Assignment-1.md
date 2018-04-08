## Assignment 1

**Deep Learning Programming**
 
**NAME: RATNAVALLI AVASARALA**

**CLASS ID: 5**

           
**TASK: **

1.Implement the Logistic regression with new data set which is not used in class
2.Show the graph in TensorBoard.
3.Change the hyperparameter and compare the result.


**INTRODUCTION:**

Tensor flow, used for deep and machine learning, with its flexible architecture is widely used across various platforms accessible from many devices and is know well for its high numerical computation. Few of its advantages are, its flexibility to serve simultaneously different versions of a same model, its great accessibility, reproducibility and performance.

**OBJECTIVE:**

The objectives of this assignment are
1)	To get more used and learn more about tensor flow by working on logistic regression with a new data set.
2)	To grasp the changes in the results by changing hyperparameters, to understand the flow in the program and analyze the results in the graphs of Tensorboard.


**APPROCHES/METHODS:**

As I have been taught how to use and work with the Tensorflow from the introduction of this course, I tried to apply a similar approach learnt from the last lecture’s source code on linear regression using Tensorflow to develop a code for logistic regression on Minst dataset from the Tensorflow’s library for this assignment.


**WORKFLOW:**

**DATASET:**

**Step 1: **

To import and read the minst dataset from tensorflow.org.

The minst dataset contains the images of handwritten digits from 0 to 9 and only 0 and 1 are used for image setting. A 784-feature vector is created for every image.

**PARAMETERS:**

**Step 2: **

 Defining the model parameters, learning rate, epochs and batch size. By batching the data, we can reduce the pain in calculating the gradient of the data and to do this we make use of the placeholders in the tensorflow.

![](https://github.com/ratnavalli24/Python-Lab/blob/master/DL%20Assignment%201/Documentation/Untitled.png)


**Step 3:**

Create weights and bias.
Shape of w depends on the dimension of X and Y.



**Step 4:**

Predict y from x and w using softmax layer.

**Step 5:**

Define the loss function and optimizer using GradientDescentOptimizer to reduce the cost.

![](https://github.com/ratnavalli24/Python-Lab/blob/master/DL%20Assignment%201/Documentation/2.png) 

**Step 6:**

Start the training cycle and loop over the batches.

![](https://github.com/ratnavalli24/Python-Lab/blob/master/DL%20Assignment%201/Documentation/3.png)

**Step 7:**
 
Calculate the accuracy.

![](https://github.com/ratnavalli24/Python-Lab/blob/master/DL%20Assignment%201/Documentation/4.png)

**EVALUATION AND DISCUSSION:**

The evaluation of the code and accuracy is show below:

![](https://github.com/ratnavalli24/Python-Lab/blob/master/DL%20Assignment%201/Documentation/5.png)

The tensor flow graph gives us a briefing on how to use the operations while using sessions to run on the operators. It contains the tensors and operations defined on that graph. In this example for logistic regression I used the code to get a graph in tensor flow for loss and accuracy. The tensorboard can be reached by running a command in the command line and opening the local host on the specified port.
The below are the screenshots of the graphs in tensorboard obtained for the logistic regression example.

![](https://github.com/ratnavalli24/Python-Lab/blob/master/DL%20Assignment%201/Documentation/6.png)

![](https://github.com/ratnavalli24/Python-Lab/blob/master/DL%20Assignment%201/Documentation/7.png)

![](https://github.com/ratnavalli24/Python-Lab/blob/master/DL%20Assignment%201/Documentation/8.png)


**CONCLUSION:**

I tried to change the hyperparameters with the goal to achieve an increase in the accuracy of the model. I found that changing the hyperparameters randomly within the specific range is the easiest way to train the data. I ran the model for different hyperparameters and within the scope I found the best accuracy achieved for the below show values of the parameters. I have attached the screenshots of the result and the screenshots of the graphs of loss and accuracy for the changed parameters.

![](https://github.com/ratnavalli24/Python-Lab/blob/master/DL%20Assignment%201/Documentation/9.png)

![](https://github.com/ratnavalli24/Python-Lab/blob/master/DL%20Assignment%201/Documentation/10.png)

![](https://github.com/ratnavalli24/Python-Lab/blob/master/DL%20Assignment%201/Documentation/11.png)


**REFERENCES:**

https://www.tensorflow.orgs

https://www.kaggle.com/autuanliuyc/logistic-regression-with-tensorflow

www.stackflow.com

www.machinelearningguru.com


