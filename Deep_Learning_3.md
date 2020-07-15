### Introduction:
Sentiment Analysis on the imdb dataset

### Question 1:
In the code provided,there are three mistake which stop the code to get run successfully; find those mistakes and explain why they need to be corrected to be able to get the code run.

### Solution:
There are three changes which needs to be done to execute the code properly.
1. Give the vale for input_dim variable.
1. Change the second hidden layer dense value to 3 since we have three values in the label and they are neg, pos and unsup.
1. Apply softmax activation.

After doing the above steps, able to execute the code properly and below is the output.

![](https://github.com/JagadeeshMaroju/Python/blob/master/Deep_Learning_3/Documentation/1st%20Question.PNG)


### Question 2:
Add embedding layer to the model, did you experience any improvement?

### Solution:
1. Imported Embedding from keras layers.
1. Added Embedding hidden layer
1. plotted the accuracy

![](https://github.com/JagadeeshMaroju/Python/blob/master/Deep_Learning_3/Documentation/2nd%20Question.PNG)

### Question 3:
Apply the code on 20_newsgroup data set we worked in the previous classes

1. Imported the fetch_20newsgroups dataset
1. run the given code on the fetch_20newsgroups dataset.
1. Found the accuracy.

![](https://github.com/JagadeeshMaroju/Python/blob/master/Deep_Learning_3/Documentation/3rd%20Question%20output.PNG)


### Bonus question 1:
Plot the loss and accuracy using history object

### Solution:
1. Take accuracy and value_accuracy and plotted the graph.
1. For loss, take loss and loss values using the history object from given code to plot object.
1. Plotted graph for both loss and accuracy

![](https://github.com/JagadeeshMaroju/Python/blob/master/Deep_Learning_3/Documentation/4th%20Question.PNG)

### Bonus question 2:
Predict over one sample of data and check what will be the prediction for that

### Solution:
Found prediction on 3rd test data.
![](https://github.com/JagadeeshMaroju/Python/blob/master/Deep_Learning_3/Documentation/5th%20Question.PNG)