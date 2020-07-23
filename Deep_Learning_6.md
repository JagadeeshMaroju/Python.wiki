### Introduction:
This ICP is about Simple autoencoder-Reconstructing and Stacked autoencoder

### Question 1:
Add one more hidden layer to autoencoder to the given source code.
### Question 2:
Do the prediction on the test data and then visualize one of the reconstructed version of that test data. Also, visualize the same test data before reconstruction using Matplotlib

### Procedure:
1. Import the required libraries.
1. Create the encoding model.
1. Add one more hidden layer with relu activation
1. Create the decoder model.
1. compile the auto encoder model.
1. Create train and test data and split it.
1. fit the autoencoder model and create the history object with 5 epochs.
1. Now use autoencoder to predict the data on test data.
1. Plotted 10 figures for original and reconstruction model figures.

![](https://github.com/JagadeeshMaroju/Python/blob/master/Deep_Learning_6/Documentation/1-new%20layer.PNG)

![](https://github.com/JagadeeshMaroju/Python/blob/master/Deep_Learning_6/Documentation/1-visualize.PNG)


### Question 3:
Repeat the question 2 on the denoisening autoencoder.

### Proceudure:
1. Utilized question 1 code and added noise factor 0.5 to the train and test data.
1. Create the decoder model.
1. compile the auto encoder model.
1. Create train and test data and split it.
1. fit the autoencoder model and create the history object with 5 epochs.
1. Now use autoencoder to predict the data on test data.

![](https://github.com/JagadeeshMaroju/Python/blob/master/Deep_Learning_6/Documentation/2-Noice%20Intro.PNG)


### Question 4:
plot loss and accuracy using the history object.

### Procedure:
1. Plotted the loss and accuracy plots for both question 1 and 2.
1. Get the history object by passing the train and test object to model.fit()
1. Take accuracy and value_accuracy and plotted the graph.
1. For loss, take loss and loss values using the history object from given code to plot object.
1. Plotted graph for both loss and accuracy.

![](![](https://github.com/JagadeeshMaroju/Python/blob/master/Deep_Learning_6/Documentation/1-Accuracy.PNG))

![](https://github.com/JagadeeshMaroju/Python/blob/master/Deep_Learning_6/Documentation/2-accuracy.PNG)

### Bonus question:
Visualize the compressed version of the input data in the middle layer

### Procedure:
1. Created encoder images using test data with predict method.
1. Using matplot, plotted the images for test data and encoded image data.

![](https://github.com/JagadeeshMaroju/Python/blob/master/Deep_Learning_6/Documentation/Bonus.PNG)

![](https://github.com/JagadeeshMaroju/Python/blob/master/Deep_Learning_6/Documentation/2-plot%20n%20bonus.PNG)