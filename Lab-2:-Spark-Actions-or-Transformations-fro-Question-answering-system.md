## Create a simple question answering system as an extension of the dataset and tasks done in (2).  Continuation from Tutorial 1B. Make sure to use at least two
## Spark Transformations and two Spark Actions.

## a. Use the Question Type
## (https://en.wikipedia.org/wiki/Interrogative_word). Suggestions are When, Who, What. Also try your questions with Google Search engine (https://google.com) or the Yahoo Answer Demo (https://answers.yahoo.com/)
## b. The three steps are the below diagram is going to be basic idea of your Q&A System
## c. Start with Step I for the System, it will be easier to process data based on the question. [note that the first three (a), (b), (c) questions are same as the Tutorial 1(B)]
## d. Spark Implementation for Step III in the above diagram (How to process the Data)
## i. For Step III, Part 1 Reading Dataset: Use spark methods to read the dataset. (Hint:
## Check Tutorial 2B ppt)
## ii. For Step III, Part 2 Processing Dataset: Use the spark’s transformation and actions
## to call the coreNLP function.



Created the NLP class to process Name entity relationship.

![](https://github.com/rashmitripathi/CS5560RashmiLab_knowledge_discovery_mgmt/blob/master/Lab%202/documentation/nlp.JPG)


Then created the scala question answering system using actions and transformations

![](https://github.com/rashmitripathi/CS5560RashmiLab_knowledge_discovery_mgmt/blob/master/Lab%202/documentation/lab1.JPG)

![](https://github.com/rashmitripathi/CS5560RashmiLab_knowledge_discovery_mgmt/blob/master/Lab%202/documentation/lab2.JPG)

### output:

First question:

![](https://github.com/rashmitripathi/CS5560RashmiLab_knowledge_discovery_mgmt/blob/master/Lab%202/documentation/q3.JPG)

![](https://github.com/rashmitripathi/CS5560RashmiLab_knowledge_discovery_mgmt/blob/master/Lab%202/documentation/a3.JPG)

Second question:

![](https://github.com/rashmitripathi/CS5560RashmiLab_knowledge_discovery_mgmt/blob/master/Lab%202/documentation/q1.JPG)

![](https://github.com/rashmitripathi/CS5560RashmiLab_knowledge_discovery_mgmt/blob/master/Lab%202/documentation/a1.JPG)

Third question:
![](https://github.com/rashmitripathi/CS5560RashmiLab_knowledge_discovery_mgmt/blob/master/Lab%202/documentation/q2.JPG)

![](https://github.com/rashmitripathi/CS5560RashmiLab_knowledge_discovery_mgmt/blob/master/Lab%202/documentation/a2.JPG)


## Draw a process diagram for spark methods used (similar to the word count diagram) to guide you through the coding process. Include your diagram in your repo




