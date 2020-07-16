### Introduction:
This ICP is about image Classification with CNN by Training the and Evaluating the model.

### Question 1:
Follow the instructions given(for a)and then report how the performance changed.

### Procedure:
1. Import required libraries keras, cifar10, numpy
1. Read the cifar10 data
1. Split the data into train and test
1. Change into float type and dividing it by 255to normalize the data.
1. Change the categorical data to numerical data.
1. Initializing the deep learning sequential model.
1. Adding below layers to the existing model
1. Adding Conv2D layer is activation: Relu output-shape 64 feature maps with a size of 3×3
1. Adding dropout layer 0.2
1. Adding Conv2D layer is activation: Relu output-shape 128 feature maps with a size of 3×3
1. Adding MaxPooling2D layer of pool size (2,2)
1. Flatting the layer
1. No of neurons in the dense layer is 1024, activation: Relu and dropout of 0.2
1. No of neurons in the dense layer is 512, activation: Relu and dropout of 0.2
1. Adding a final layer of softmax to generate the predicted outputs.
1. No of epochs were given is 2, as per the system configurations constrains.
1.The loss function used is categorical_crossentropy and LR is 0.01, a metric used is accuracy
1. Accuracy is 10.51%


![](https://github.com/JagadeeshMaroju/Python/blob/master/Deep_Learning_4/Documentation/1st%20Question.PNG)

### Question 2:
predict the first 4 image of the test data. Then, print the actual label for those 4 images

### Proceudure:
1. Find predicated value using model.predict by passing the test image
1. Find predict class using model,predict_classes to the same test image
1. Loop through the above steps for the range of 4 
1. Find the actual value
1. Finally get the actual prediction and predicted prediction

![](https://github.com/JagadeeshMaroju/Python/blob/master/Deep_Learning_4/Documentation/3rd%20question%20output.PNG)

### Question 3:
Visualize Loss and Accuracy using the history object

### Procedure:
1. Get the history object by passing the train and test object to model.fit()
1. Take accuracy and value_accuracy and plotted the graph.
1. For loss, take loss and loss values using the history object from given code to plot object.
1. Plotted graph for both loss and accuracy

![](https://github.com/JagadeeshMaroju/Python/blob/master/Deep_Learning_4/Documentation/3rd%20Question.PNG)

### Bonus Question:
Programthe question 2 using the saved mode

### Procedure:
1. Save the model from the question 1
1. Find predicated value using model.predict by passing the test image
1. Find predict class using model,predict_classes to the same test image
1. Loop through the above steps for the range of 4 
1. Find the actual value
1. Finally get the actual prediction and predicted prediction

![](https://github.com/JagadeeshMaroju/Python/blob/master/Deep_Learning_4/Documentation/4th%20Question%20output.PNG)