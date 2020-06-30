### Introduction:

This ICP is about usage of Basic NLP techniques like unigram, bigram, trigram, tokenization, pos tagging, lemmatization, normalization, entity extraction, language model

### Question 1:

### a) Use SVM and see accuracy changes

### Procedure:
1. Creates train and test data from fetch_20newsgroups dataset by importing sklearn.datasets.
1. Created SVM model. 
1. Passed the trained data to fit inot the model.
1. Found predicated data with the test data.
1. Calculated accuracy score

![](https://github.com/JagadeeshMaroju/Python/blob/master/ICP_7/Documentation/1a.PNG)

### b) Change the tfidfvectorizer to use bigram

### procedure:
1. Changed the trained data with nggram range(1,2).
1. Created MultinomialNB model
1. Passed the trained data to fit into the created model.
1. Found predicated score on the test data
1. Calculated score.

### c) Setargument stop_words='english'

### procedure:
1. Changed the trained data with stop words english.
1. Created MultinomialNB model
1. Passed the trained data to fit into the created model.
1. Found predicated score on the test data
1. Calculated score.

![](https://github.com/JagadeeshMaroju/Python/blob/master/ICP_7/Documentation/1bc.PNG)

### Question 2:
Extract google wiki page content to a text file using BeautifulSoup

### procedure:
1. Hit the google wiki url with urllib.request.urlopen() method.
1. Modify the source content with html parser using BeautifulSoup library.


### Question 3:
Save the wiki page content into a text file

Created a file called 'input.txt' and written the content of the wiki page got from 2nd question into it.

![](https://github.com/JagadeeshMaroju/Python/blob/master/ICP_7/Documentation/2.PNG)

### Question 4:
Apply different word algorithms on the created file input.txt

### procedure:
1. Imported nltk library and required packages.
1. Applied word_tokenization and sentence_tokenization on the file.
1. Applied POS using nltk.pos_tag() method after tokenization.
1. Applied PorterStemmer, LancastersStemmer and SnowballStemmer algorithms.
1. Applied Lemmatization on the tokenized content.
1. Applied ngrams with count 3 on the tokenized content.
1. Applied Name Entity Recognization.


![](https://github.com/JagadeeshMaroju/Python/blob/master/ICP_7/Documentation/4a.PNG)

![](https://github.com/JagadeeshMaroju/Python/blob/master/ICP_7/Documentation/4a1.PNG)

![](https://github.com/JagadeeshMaroju/Python/blob/master/ICP_7/Documentation/4b.PNG)

![](https://github.com/JagadeeshMaroju/Python/blob/master/ICP_7/Documentation/4c1.PNG)

![](https://github.com/JagadeeshMaroju/Python/blob/master/ICP_7/Documentation/4c2.PNG)

![](https://github.com/JagadeeshMaroju/Python/blob/master/ICP_7/Documentation/4c3.PNG)

![](https://github.com/JagadeeshMaroju/Python/blob/master/ICP_7/Documentation/4d.PNG)

![](https://github.com/JagadeeshMaroju/Python/blob/master/ICP_7/Documentation/4e.PNG)

![](https://github.com/JagadeeshMaroju/Python/blob/master/ICP_7/Documentation/4f.PNG)