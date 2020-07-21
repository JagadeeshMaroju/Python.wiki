### Introduction:
This ICP is about sentimental analysis on twitter data using ANNs and Recurrent Neural Network,

### Question 1:
Save the model and use the saved model to predict on new text data (ex, “A lot of good things are happening. We are respected again throughout the world, and that's a great thing.@realDonaldTrump”)

### Procedure:
1. Import the required libraries.
1. Read the CSV file using pandas data frame.
1. Take only necessary two columns in the data frame.
1. Replace the special characters in the text data.
1. Convert the text data into lower case.
1. Maximum features taken is 2000.
1. Use tokenizer and perform fit to text and text to sequence methods on the text data.
1. Initialized the sequential layer
1. Added the embedded layer, dropout is 0.2 and output layer is softmax
1. Loss used is categorical_crossentropy, the optimizer is Adam and Metics is accuracy.
1. Converting the categorical Y data to the numerical format and split it into test and train data.
1. Called the model Fit on the train data to calculate accuracy and loss values.

![](https://github.com/JagadeeshMaroju/Python/blob/master/Deep_Learning_5/Documentation/1-Model%20evaluation.PNG)

### Question 2:
Apply GridSearchCV on the source code provided in the class

### Procedure:
1. Follow the same steps as question 1 but the model used here is KerasClassifier.
1. Used the grid search CV to find out the best hyper parameters to train the model.
1. Initialized the Grid Search Model with the above parameters while fitting the model on the train data.
1. found the accuracy for the tuned parameters.

![](https://github.com/JagadeeshMaroju/Python/blob/master/Deep_Learning_5/Documentation/2-Grid%20Search.PNG)


### Question 3:
Apply the code on spam data set available in the source code.

### Procedure:
1. Followed same steps of question 1
1. Used spam data set to create data frame.
1. Removed unnecessary columns.
1. Removed special characters from text data.
1. Converted text data into integer using Label Encoder.
1. Split the data into train and test data.
1. Initialized model and compiled.
1. Found the accuracy and loss.

![](https://github.com/JagadeeshMaroju/Python/blob/master/Deep_Learning_5/Documentation/3-Loss%20and%20Accuracy.PNG)

### Bonus Question:
Visualize Loss and Accuracy

### Procedure:

Plotted loss and accuracy plots for both question 1 and 3.
1. Get the history object by passing the train and test object to model.fit()
1. Take accuracy and value_accuracy and plotted the graph.
1. For loss, take loss and loss values using the history object from given code to plot object.
1. Plotted graph for both loss and accuracy.

![](https://github.com/JagadeeshMaroju/Python/blob/master/Deep_Learning_5/Documentation/1-Visualization.PNG)

![](https://github.com/JagadeeshMaroju/Python/blob/master/Deep_Learning_5/Documentation/3-Visualization.PNG)