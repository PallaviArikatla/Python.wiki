## INTRODUCTION: Sentiment Analysis on the Twitter data.

## IMPLEMENTATION: 

**Actual loss and accuracy before adding layers.**

![](https://github.com/PallaviArikatla/Python/blob/master/ICP%20DL5/Documentation/1.PNG)

### Question 1: Save the model and use the saved model to predict on new text data (ex, “A lot of good things are happening. We are respected again throughout the world, and that's a great thing.@realDonaldTrump”).
* Import all the necessary libraries.
* Read only the necessary columns in the dataset.
* Convert the text data.
* By using tokenizers, perform fit to text and then text to sequence methods.
* Add the embedded layer.
* Convert the data to numerical form and then calculate loss and accuracy.

![](https://github.com/PallaviArikatla/Python/blob/master/ICP%20DL5/Documentation/2.PNG)

### Question 2: Apply GridSearchCV on the Sentiment dataset.
* Repeat the above procedure and use grid search CV to find out the best hyper parameters to train the model.
* Find the accuracy.

![](https://github.com/PallaviArikatla/Python/blob/master/ICP%20DL5/Documentation/3.PNG)

### Question 3: Apply the code on spam data set.
* Perform same operations as in question 1.
* Use spam dataset.

![](https://github.com/PallaviArikatla/Python/blob/master/ICP%20DL5/Documentation/4%20file%20spam.PNG)

* Initialize and compile the model.
* Calculate loss and accuracy.

![](https://github.com/PallaviArikatla/Python/blob/master/ICP%20DL5/Documentation/4%20code.PNG)

**output:**
![](https://github.com/PallaviArikatla/Python/blob/master/ICP%20DL5/Documentation/4%20output.PNG)

### Bonus Question: Visualize Loss and Accuracy.
* Fit the model.

![](https://github.com/PallaviArikatla/Python/blob/master/ICP%20DL5/Documentation/5%20bonus%201.PNG)

* Plot loss and accuracy.

![](https://github.com/PallaviArikatla/Python/blob/master/ICP%20DL5/Documentation/5%20bonus%202code.PNG)

**output:**

![](https://github.com/PallaviArikatla/Python/blob/master/ICP%20DL5/Documentation/5%20bonus%202%20output.PNG)

