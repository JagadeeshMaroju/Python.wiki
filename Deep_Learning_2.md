### Introduction:
This ICP is about Image Classification on the hand written digitsdata set

### Question 1:
using the history object in the source code, plot the loss and accuracy for both training data and validation data. 

### Solution:
1. Take accuracy and value_accuracy and plotted the graph.
1. For loss, take loss and loss values using the history object from given code to plot object.

### Question 2:
plot one of the images in the test data, and then do inferencing to check what isthe prediction of the model on that single image in the test data

### Solution:
1. Took 20th index value of the test data to find out the predictions.
1. Applied predict_classes on the 20th index value of test data
1. Plotted graph on that value which is 9th value in the class.

### Question 3:
Try to change the number of hidden layer and the activation to tanh or sigmoid and see what happens

### Solution:
1. Added two hidden layers with activation tanh and sigmoid
1. Found the loss has been reduced on large extent.



### Question 4:
1. Removed the scaling values from the given code
1. After removing the scaling, loss has been increased and the accuracy got reduced.

