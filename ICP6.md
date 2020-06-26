## OBJECTIVE: Implementation of Kmeans algorithm, Scaling and PCA.

### QUESTION 1: Implement Kmeans. Remove null values present in the data and identify number of clusters in the data using Elbow method.

* Remove all the nulls in the given dataset.

![](https://github.com/PallaviArikatla/Python/blob/master/ICP6/Documentation/remove%20null%20values%20code.PNG)

Null values gets replaced by null using this function and the output will be as follows:

![](https://github.com/PallaviArikatla/Python/blob/master/ICP6/Documentation/Null%20values%20removal.PNG)

* Elbow method: With which we can identify number of clusters.

![](https://github.com/PallaviArikatla/Python/blob/master/ICP6/Documentation/elbow%20method%20code.PNG)

A graph gets plotted. Analyzing the graph and the given dataset we can identify number of clusters. Here with my data I have divided my clusters to 3. 

And the plotted graph will be as follows:

![](https://github.com/PallaviArikatla/Python/blob/master/ICP6/Documentation/Elbow%20method%20(Graph).PNG)

* Calculate silhouette score for the original data.

![](https://github.com/PallaviArikatla/Python/blob/master/ICP6/Documentation/silhouette%20score.PNG)

Score:

![](https://github.com/PallaviArikatla/Python/blob/master/ICP6/Documentation/first%20score.PNG)

* Apply scaling and calculate silhouette score for the scaled data.

![](https://github.com/PallaviArikatla/Python/blob/master/ICP6/Documentation/score%20after%20scaling%20code.PNG)

Score:

![](https://github.com/PallaviArikatla/Python/blob/master/ICP6/Documentation/score%20after%20scaling.PNG)

* Apply PCA on original and scaled data.

![](https://github.com/PallaviArikatla/Python/blob/master/ICP6/Documentation/apply%20pca%20code.PNG)

### Bonus Question:

* Apply Kmeans on PCA result; PCA and Kmeans; Scaled, PCA and Kmeans. And plot the graph for Scaled, PCA and Kmeans.

![](https://github.com/PallaviArikatla/Python/blob/master/ICP6/Documentation/Bonus%20code.PNG)

Scores:

![](https://github.com/PallaviArikatla/Python/blob/master/ICP6/Documentation/scaling%20values%20(all).PNG)

Graph:

![](https://github.com/PallaviArikatla/Python/blob/master/ICP6/Documentation/vizualization%20of%20s%2Bp%2Bk.PNG)
 
