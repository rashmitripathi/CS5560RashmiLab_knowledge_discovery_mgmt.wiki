## 1.	In Class Question
## Generate the output (changes or transformations in the data) manually when the following tasks are applied on the input text. Show your output in details.

## Input: 
## Doc#1: The dog saw John in the park
## Doc#2: The little bear saw the fine fat trout in the rocky brook.
## Doc#3: The dog started chasing John.
## Doc#4: The little bear caught a fish in the rocky brook.

## Tasks:
## a.	Find out the top TF-IDF words for the above input.

![](https://github.com/rashmitripathi/CS5560RashmiLab_knowledge_discovery_mgmt/blob/master/Lab%203/documentation/toptf.JPG)

## b.	Find out the top TF-IDF words for the lemmatized input

![](https://github.com/rashmitripathi/CS5560RashmiLab_knowledge_discovery_mgmt/blob/master/Lab%203/documentation/toptfwithlemma.JPG)


## c.	Find out the top TF-IDF words for the n-gram based input.

![](https://github.com/rashmitripathi/CS5560RashmiLab_knowledge_discovery_mgmt/blob/master/Lab%203/documentation/toptfwithngrams.JPG)

### Code link:

[https://github.com/rashmitripathi/CS5560RashmiLab_knowledge_discovery_mgmt/blob/master/Lab%203/source/Spark_TFIDF_W2V/src/main/scala/TF_IDF.scala](Lemma&nonLemma)
[https://github.com/rashmitripathi/CS5560RashmiLab_knowledge_discovery_mgmt/blob/master/Lab%203/source/Spark_TFIDF_W2V/src/main/scala/TFIDFWidNgrams.scala](Ngrams)

## Draw Map-Reduce Diagram for the TF-IDF and W2V.



## 2.	In Class Question
## Write a simple spark program to read a dataset and find the W2V Synonyms for the Top TF-IDF Words
##  

I have tried to find for top 5 TF-IDF in each case
[https://github.com/rashmitripathi/CS5560RashmiLab_knowledge_discovery_mgmt/blob/master/Lab%203/source/Spark_TFIDF_W2V/src/main/scala/W2VwithTFIDF.scala](W2VCode)

Screenshot:

![](https://github.com/rashmitripathi/CS5560RashmiLab_knowledge_discovery_mgmt/blob/master/Lab%203/documentation/w2v.JPG)

## a.	Try without NLP
![](https://github.com/rashmitripathi/CS5560RashmiLab_knowledge_discovery_mgmt/blob/master/Lab%203/documentation/w2vtfidf.JPG.JPG)

## b.	Try with Lemmatization
![](https://github.com/rashmitripathi/CS5560RashmiLab_knowledge_discovery_mgmt/blob/master/Lab%203/documentation/w2vtfidflemma.JPG)

## c.	Try with NGrams
![](https://github.com/rashmitripathi/CS5560RashmiLab_knowledge_discovery_mgmt/blob/master/Lab%203/documentation/w2vtfidfwidngram.JPG)

