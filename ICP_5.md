### Introduction:
This ICP is about usage of Regression Model

### Question 1:
Delete all the outlierdata for the GarageArea field (for the same data set in the use case: House Prices).* for this task you need to plot GaurageArea field and SalePrice in scatter plot, then check which numbers are anomalies. 

### Solution steps:
1. Imported pandas and red the given dataset and created data frame.
1. imported matplot library for plotting the scatter plot.
1. Plotted scatter plot with the columns GarageArea and salePrice.
1. Now removed outlier data considering garage area with less than 1000 and greater than 400 and SalePrice less than 500000 and created new dataframe.
1. Plotted scatter plot with the newly created data frame after removing outlier data.

![](https://github.com/JagadeeshMaroju/Python/blob/master/ICP_5/Documentation/Ouput%201.PNG)

![](https://github.com/JagadeeshMaroju/Python/blob/master/ICP_5/Documentation/Ouput%202.PNG)

### Question 2:
Create Multiple Regression for the “wine quality” dataset. In this data set “quality” is the target label.Evaluate the model using RMSE and R2 score.
You need to delete the null values in the data set and You need to find the top 3 most correlated features to the target label(quality)

### Solution steps:
1. Imported given dataset and created data frame out of it.
1. Got the numeric_features from the data frame.
1. Found the correlation by taking quality column.
1. Deleted null values by using isnull() method
1. Removed missing values using interpolate() method.
1. Created model for linear regression.
1. Splitted the data as train and test data.
1. Trained the model with the train data.
1. Found R2 score and RMSE score.

![](https://github.com/JagadeeshMaroju/Python/blob/master/ICP_5/Documentation/Output%203.PNG)
