## OBJECTIVE

To understand and implement NLP and NLTK features.

***

## SOFTWARE REQUIRED

PyCharm, Python 3 / Python 2.

***
## IMPLEMENTATION:

### QUESTION 1: Change the classifier in the given code to

**a.**  Calculate accuracy score using SVC model

* From fetch_20newsgroups dataset create train and test data.

* Select categories to make the process time effective.

* SVM gets created.

* Now pass the data to fit into the model.

*  Find the predicated score and calculate the score.

**b.** Changing the tfidfvectorizer to bigram and set the range to (1,2).

* The vector will be transformed to range (1,2)

* Create MultinominalNB model and fit this data into that model.

* Now find the predicated score on the test data followed by calculating accuracy score.

**c.** Setargument stop_words='english' and calculate the score

* Set the argument as "stop_words='english'"

* Create a MultinomialNB model and fit the data into it.

* Calculate the score.

**Output scores are as follows:**

![](https://github.com/PallaviArikatla/Python/blob/master/ICP7/Documentation/1%20output%20scores.PNG)

### QUESTION 2: Extract content in given url to a text file using beautifulsoup

* Install beautifulsoup importing from bs4.

* Hit the url and extract the content in that page.

* Modify the content using html parser.

### QUESTION 3: Save the data extracted above to a new file input.txt.

* Save this content into a input.txt file.

**The text file will be created as follows:**

![](https://github.com/PallaviArikatla/Python/blob/master/ICP7/Documentation/2%20output%20textfile.PNG)

### QUESTION 4: Apply different NLP features to the input.txt file created above.

* Import all the NLP and NLTK packages required.

![](https://github.com/PallaviArikatla/Python/blob/master/ICP7/Documentation/3%201%20packages%20import.PNG)

* Tokenization:

Apply word and sentence tokenizations on the input.txt file.

![](https://github.com/PallaviArikatla/Python/blob/master/ICP7/Documentation/3%202%20tokenization.PNG)

* Stemming:

Apply three types of stemming: PorterStemmer, LancasterStemmer, SnowballStemmer.

The output will be as follows:

![](https://github.com/PallaviArikatla/Python/blob/master/ICP7/Documentation/3%203%20stemming.PNG)

* Lemmatization:

Apply POS method after tokenization. Later apply lemmatization on tokens using wordnet.

![](https://github.com/PallaviArikatla/Python/blob/master/ICP7/Documentation/3%204%20lemmetization.PNG)

* Trigram:

Applies ngram with count 3 on the tokens.

![](https://github.com/PallaviArikatla/Python/blob/master/ICP7/Documentation/3%205%20trigram.PNG)

* Named Entity Recognition:

Applying name entity recognition locate and classifies these entities into text.

![](https://github.com/PallaviArikatla/Python/blob/master/ICP7/Documentation/3%206%20name%20entity%20recognisation.PNG)



 