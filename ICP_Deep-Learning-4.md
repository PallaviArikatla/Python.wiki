## INTRODUCTION: Working on image classification with CNN followed by training and evaluating.

## IMPLEMENTATION:

### Question 1: Follow the instruction below and then report how the performance changed.(apply all at once)
* Import all the necessary libraries.
* Read and split the data to train and split.
* Before making changes, create the model.

![](https://github.com/PallaviArikatla/Python/blob/master/ICP%20DL4/Documentation/1%20create%20model.PNG)

* Compile the model.
* Model gets created.

![](https://github.com/PallaviArikatla/Python/blob/master/ICP%20DL4/Documentation/2%20created%20model.PNG)

* Fit the model and evaluate the model.
* Calculate the accuracy and print it.

![](https://github.com/PallaviArikatla/Python/blob/master/ICP%20DL4/Documentation/3%20samples%20and%20accuracy.PNG)

* Save the model and read the model.

### Question 2: predict the first 4 image of the test data. Then, print the actual label for those 4 images (label means the probability associated with them) to check if the model predicted correctly or not.
* Find predict class using model,predict_classes using the test image.
* Find the actual value and get the actual and predicted value.

![](https://github.com/PallaviArikatla/Python/blob/master/ICP%20DL4/Documentation/3%20output2%20prediction.PNG)

### Question 3: Visualize Loss and Accuracy using the history object.
* Take the values of accuracy from the above and plot the graphs against them.
* Plot graphs for both loss and accuracy.

![](https://github.com/PallaviArikatla/Python/blob/master/ICP%20DL4/Documentation/4%20plots.PNG)

### Bonus Question: 
* Consider the saved model from question 1.
* Find predict class using model,predict_classes using the test image.
*  Find the actual value and get the actual and predicted value.

![](https://github.com/PallaviArikatla/Python/blob/master/ICP%20DL4/Documentation/5%20bonus%20output.PNG)
