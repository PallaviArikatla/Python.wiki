## INTRODUCTION: To analyze simple and stacked auto-encoders.

## IMPLEMENTATION:

### Question 1: Add one more hidden layer to autoencoder.
* We will be creating a autoencoder model.
* Add a hidden layer with "relu" activation and 512 neurons on the encoding side and apply this for the decoding side also.
* Compile the X_test data and obtain the output.

![](https://github.com/PallaviArikatla/Python/blob/master/ICP%20DL6/Documentation/1%20hidden%20layers.PNG)

![](https://github.com/PallaviArikatla/Python/blob/master/ICP%20DL6/Documentation/2%20layers%20output.PNG)

### Question 2:  Do the prediction on the test data and then visualize one of the reconstructed version of that test data. Also, visualize the same test data before reconstruction using Matplotlib.
* Perform prediction on the data after creating auto-encoder model.
* Show/Plot the original and reconstructed data.

![](https://github.com/PallaviArikatla/Python/blob/master/ICP%20DL6/Documentation/3%202code.PNG)

![](https://github.com/PallaviArikatla/Python/blob/master/ICP%20DL6/Documentation/4%202output.PNG)

* Plot for loss and accuracy.

![](https://github.com/PallaviArikatla/Python/blob/master/ICP%20DL6/Documentation/5%202%20loss%20and%20accuracy.PNG)

### Question 3: Repeat the question 2 on the denoisening auto-encoder.
* Here we are introducing noise in the x_test data and fitting it to the auto-encoder and creating a history object with 10 epochs.

![](https://github.com/PallaviArikatla/Python/blob/master/ICP%20DL6/Documentation/6%203noise%20code.PNG)

![](https://github.com/PallaviArikatla/Python/blob/master/ICP%20DL6/Documentation/7%203noise%20output.PNG)

![](https://github.com/PallaviArikatla/Python/blob/master/ICP%20DL6/Documentation/8%203images%20code.PNG)

* Input image.

![](https://github.com/PallaviArikatla/Python/blob/master/ICP%20DL6/Documentation/9%203input.PNG)

* Noisy input image.

![](https://github.com/PallaviArikatla/Python/blob/master/ICP%20DL6/Documentation/10%203noise.PNG)

* Reconstructed image.

![](https://github.com/PallaviArikatla/Python/blob/master/ICP%20DL6/Documentation/11%203reconstructed.PNG)

### Question 4: Plot the loss and accuracy using history object.

![](https://github.com/PallaviArikatla/Python/blob/master/ICP%20DL6/Documentation/12%20loss%20and%20accuracy%20code.PNG)

* Plots.

![](https://github.com/PallaviArikatla/Python/blob/master/ICP%20DL6/Documentation/13%20loss%20and%20accuracy%20plots.PNG)

### BONUS QUESTION: Visualize the compressed version of the input data in the middle layer.
* Add the encode and decode layers.
* Assign and compile the model.
* Split the model to train and test.
* Normalize the model.
* Obtain predicted values and display them.

![](https://github.com/PallaviArikatla/Python/blob/master/ICP%20DL6/Documentation/14%20bonus.PNG)
