**# DEEP LEARNING LAB ASSIGNMENT-3**

NAME : AVASARALA RATNAVALLI

CLASS ID : 5

### **I. Introduction:**

The task of this lab assignment is to perform text classification of data using different classification neural networks like convolutional neural network, recurrent neural networks and a subset of RNN i.e. Long Short-Term Memory.
 
**II. Objectives:**

The objective of this programming is to learn how the text classification is performed using various models with the same dataset (red riding hood), comparing the accuracies and loss of the output to know which model suits better for the given text classification scenario.

**III. Approaches/Methods:**

The methods/approaches used for this assignment are:
•	Basic CNN model which used forward propagation alone.
•	The RNN(&LSTM) models which are know for recurrence along the network.

**IV. Datasets:**

RNN performs better when there is a sequential or ordered dataset. To utilize the scenario here, I took a story to perform the text classification and record the performance of the models based on the prediction of the words, giving meaningful story.

**V. Workflow:**

•	Importing all the necessary modules for the text classification.
•	Defining the dataset in a text file and giving the file as input for our model to predict and classify. Here, I used the raw dataset without any filtration.
•	Defining placeholders for input, output, dropout.
•	Defining and initializing the hyperparameters required to improve the accuracy of the model.
•	For the text classification problem, we use embedding layer first followed by convoluting and pooling.
•	For CNN define the embedding layer, then the convoluting with say max-pooling on a taken filter after introducing the non-linearity through activation function.
•	For the other two models the weights with their biases are initialized first.
•	Training of model is to be done and accordingly hyperparameters are to be redefined.
•	The mean-cross entropy loss is calculated, and accuracy is determined.
•	Final scores and predictions are calculated.
•	The graphs are to be obtained.

**VI. Parameters:**

Various Hyperparameters are used in these models. Some of them are listed below
•	Batch size
•	Embedding dimensions
•	Learning rate
•	Filter size
•	Number of classes
•	Number of filters
•	Training epochs


**VII. Evaluation and Discussion:**
**1.	CNN**

The below screenshots represent the evaluation of the CNN model on text dataset.
First, all the hyperparameters and the placeholders are intialised.

![](https://github.com/ratnavalli24/Python-Lab/blob/master/DL%20Assignment%203/Documentation/CNN-1.PNG)








Then, the CNN evaluation is modelled on the dataset

![](https://github.com/ratnavalli24/Python-Lab/blob/master/DL%20Assignment%203/Documentation/CNN-2.PNG)
 



Training the model

![](https://github.com/ratnavalli24/Python-Lab/blob/master/DL%20Assignment%203/Documentation/CNN-3.PNG)
 

 

The accuracy of the model is obtained as 48% for the CNN model

![](https://github.com/ratnavalli24/Python-Lab/blob/master/DL%20Assignment%203/Documentation/CNN-ACCURACY.PNG)
 
The loss for the model is obtained to be 0.006.

![](https://github.com/ratnavalli24/Python-Lab/blob/master/DL%20Assignment%203/Documentation/CNN-LOSS.PNG)







Graph for the model:

![](https://github.com/ratnavalli24/Python-Lab/blob/master/DL%20Assignment%203/Documentation/CNN-MAIN%20GRAPH.PNG)
 


**RNN Model:**

Import the modules and give the dataset to the model

![](https://github.com/ratnavalli24/Python-Lab/blob/master/DL%20Assignment%203/Documentation/RNN-1.PNG)
 

Read the dataset to count the most common words

![](https://github.com/ratnavalli24/Python-Lab/blob/master/DL%20Assignment%203/Documentation/RNN-2.PNG)






Parameters are defined with placeholders for graph input

![](https://github.com/ratnavalli24/Python-Lab/blob/master/DL%20Assignment%203/Documentation/RNN-3.PNG)

 

Rnn model evaluation

![](https://github.com/ratnavalli24/Python-Lab/blob/master/DL%20Assignment%203/Documentation/RNN-4.PNG)
 
The accuracy of the model is obtained as 34%

![](https://github.com/ratnavalli24/Python-Lab/blob/master/DL%20Assignment%203/Documentation/RNN-ACCURACY.PNG)
 
The loss of the model is obtained to be 0.007

![](https://github.com/ratnavalli24/Python-Lab/blob/master/DL%20Assignment%203/Documentation/RNN-LOSS.PNG)
 

Graph of the model

 ![](https://github.com/ratnavalli24/Python-Lab/blob/master/DL%20Assignment%203/Documentation/LSTM-MAIN%20GRAPH.PNG)

LSTM Model:

LSTM is similar to RNN and the code snippets are shown below:

![](https://github.com/ratnavalli24/Python-Lab/blob/master/DL%20Assignment%203/Documentation/LSTM-1.PNG)


![](https://github.com/ratnavalli24/Python-Lab/blob/master/DL%20Assignment%203/Documentation/LSTM-2.PNG)
 

 




The accuracy of the LSTM model is obtained as 28%

![](https://github.com/ratnavalli24/Python-Lab/blob/master/DL%20Assignment%203/Documentation/LSTM-ACCURACY.PNG)

 

The loss of the LSTM is obtained as 0.0006

![](https://github.com/ratnavalli24/Python-Lab/blob/master/DL%20Assignment%203/Documentation/LSTM-LOSS.PNG)

 

### **# Conclusion:**

For the considered dataset when text classification is performed using CNN, RNN and LSTM we notice that the CNN outperforms the other two models with higher accuracy of around 48%. The performance of RNN and LSTM are almost similar in their accuracies.






