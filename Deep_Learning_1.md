### Introduction:
This ICP is about predicting the diabetes disease in Deep Learning programming on Keras.

### Question 1:
Add more Dense layers to the existing code and check howthe accuracy changes

### Procedure:
1. For the given code, added one more dense layer with input argument 60.
1. Could see the increased in mapping parameters value 1260.
1. Loss score became 0.54 and accuracy is 0.73 

![](https://github.com/JagadeeshMaroju/Python/blob/master/Deep_Learning_1/Documentation/Output1.PNG)

### Question 2:
Change the data source to Breast Cancerdataset * available in the source folder and make required changes

### Procedure:
1. Read the given csv file.
1. split the data set with target column 'diagnosys' and created  data.
1. split the data into train and test data.
1. Used label encoder to change the char target column value to numeric.
1. Now created the Sequential() instance and added hidden layers to it.
1. Fit the model with trained data.
1. Found out the summary and evaluation
1. Loss score is 0.14 and accuracy is 0.95

![](https://github.com/JagadeeshMaroju/Python/blob/master/Deep_Learning_1/Documentation/Output2.PNG)

### Question 3:
Normalize the data before feeding the data to the model and check how the normalization change your accuracy

### Procedure:
1. Followed the same procedure as question 2.
1. Before sending the trained and test data to model created standard scaler object and scaled the data using it.
1. Observed the loss score is 0.13 and accuracy is 0.96

![](https://github.com/JagadeeshMaroju/Python/blob/master/Deep_Learning_1/Documentation/Output3.PNG)