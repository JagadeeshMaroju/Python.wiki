### Introduction:
This ICP is about implementing KMeans algorithm.

### Question 1:
Implement KMeans, remove null values and find the number of clusters using elbow method.

### solution steps:
1. Created data frame using the given data set.
1. Found null values in the columns using isnull() method.
1. removed the null values using mean() method.
1. Now splitted the data into x and y with the required columns.
1. Passed input data and plotted the graph using elbow method then concluded the number of clusters.

![](https://github.com/JagadeeshMaroju/Python/blob/master/ICP_6/Documentation/Null%20Values.PNG)

![](https://github.com/JagadeeshMaroju/Python/blob/master/ICP_6/Documentation/Elbow%20Method.PNG)

### Question 2:
Calculate the silhouette score for the above clustering.

### solution steps:
1. Created KMeans model.
1. passed x data to fit into the model.
1. found prediction values passing x values.
1. found the score.

![](https://github.com/JagadeeshMaroju/Python/blob/master/ICP_6/Documentation/Begining%20Score%20and%20Score%20After%20Scaling-PCA%2BSCALE.PNG)

### Question 3,4 and bonus questions:
Apply scaling,PCA and visualizations

### solution steps:
1. Initialized scaler and passed the x data to fit into the model.
1. got x_scaler model from transform() method.
1. Initialized PCA object.
1. got x_pca data and fit into the model.
1. predicating the data with predict() method.
1. Now found the score and we can see the reduction in the value of the score.
1. Plotted the clusters with prediction data.

![](https://github.com/JagadeeshMaroju/Python/blob/master/ICP_6/Documentation/Begining%20Score%20and%20Score%20After%20Scaling-PCA%2BSCALE.PNG)

![](https://github.com/JagadeeshMaroju/Python/blob/master/ICP_6/Documentation/Clustter%20Plot.PNG)