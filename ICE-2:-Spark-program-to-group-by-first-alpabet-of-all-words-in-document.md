## 1.In Class Question
## Generate the output (changes or transformations in the data) manually when the following Spark tasks are applied on the input text. Show your output in details.
## Input: 
## The dog saw John in the park
## The little bear saw the fine fat trout in the rocky brook.

## Spark Tasks:
## a.	Map vs FlatMap

![](https://github.com/rashmitripathi/CS5560RashmiLab_knowledge_discovery_mgmt/blob/master/Lab%202/documentation/1.JPG)


## b.	Map Reduce

![](https://github.com/rashmitripathi/CS5560RashmiLab_knowledge_discovery_mgmt/blob/master/Lab%202/documentation/2.JPG)


## c.	Group by Starting Letter (Draw diagram how the spark methods used changes the data )

![](https://github.com/rashmitripathi/CS5560RashmiLab_knowledge_discovery_mgmt/blob/master/Lab%202/documentation/3.JPG)



## 2.Write a simple spark program to read a dataset and group each word by the starting letter of its lemmatized word (in this exercise, we assume case-not-sensitive).
## a.	Write a function F in Java using CoreNLP to extract Lemmatized Words 

I have created the function in JAVA as shown in screen shot below:

![](https://github.com/rashmitripathi/CS5560RashmiLab_knowledge_discovery_mgmt/blob/master/Lab%202/documentation/nlp.JPG)


## b.	Call the function F from a Spark Transformation function

![](https://github.com/rashmitripathi/CS5560RashmiLab_knowledge_discovery_mgmt/blob/master/Lab%202/documentation/ice2.JPG)

### OUTPUT:

![](https://github.com/rashmitripathi/CS5560RashmiLab_knowledge_discovery_mgmt/blob/master/Lab%202/documentation/ice2o.JPG)

