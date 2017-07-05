## Write a simple spark program to read a dataset and do the following tasks
##  

Sample data:

![](https://github.com/rashmitripathi/CS5560RashmiLab_knowledge_discovery_mgmt/blob/master/Lab%204/documentaion/ICE/2.JPG)


## a.	Extract Triplets using OpenIE

![](https://github.com/rashmitripathi/CS5560RashmiLab_knowledge_discovery_mgmt/blob/master/Lab%204/documentaion/ICE/1.JPG)

## b.	Extract Semantic Meaning using ConceptNet

Code changes in dataset to take flower one:

![](https://github.com/rashmitripathi/CS5560RashmiLab_knowledge_discovery_mgmt/blob/master/Lab%204/documentaion/ICE/4.JPG)

output:

![](https://github.com/rashmitripathi/CS5560RashmiLab_knowledge_discovery_mgmt/blob/master/Lab%204/documentaion/ICE/3.JPG)

## c.	Extract Synonyms using WordNet

![](https://github.com/rashmitripathi/CS5560RashmiLab_knowledge_discovery_mgmt/blob/master/Lab%204/documentaion/ICE/5.JPG)

output: (Synonyms for word film are)

![](https://github.com/rashmitripathi/CS5560RashmiLab_knowledge_discovery_mgmt/blob/master/Lab%204/documentaion/ICE/6.JPG)


## d.	Group the Data into LDA in below given pipeline and compare results

![](https://github.com/rashmitripathi/CS5560RashmiLab_knowledge_discovery_mgmt/blob/master/Lab%204/documentaion/ICE/15.JPG)


## i.	Data=>LDA

Code:
![](https://github.com/rashmitripathi/CS5560RashmiLab_knowledge_discovery_mgmt/blob/master/Lab%204/documentaion/ICE/7.JPG)

Output:
![](https://github.com/rashmitripathi/CS5560RashmiLab_knowledge_discovery_mgmt/blob/master/Lab%204/documentaion/ICE/8.JPG)

## ii.	Data=> NLP =>LDA

Code:
![](https://github.com/rashmitripathi/CS5560RashmiLab_knowledge_discovery_mgmt/blob/master/Lab%204/documentaion/ICE/9.JPG)

Output:
![](https://github.com/rashmitripathi/CS5560RashmiLab_knowledge_discovery_mgmt/blob/master/Lab%204/documentaion/ICE/10.JPG)

## iii.	Data=>NLP=>StopWord=>LDA
Code:
![](https://github.com/rashmitripathi/CS5560RashmiLab_knowledge_discovery_mgmt/blob/master/Lab%204/documentaion/ICE/11.JPG)

Output:
![](https://github.com/rashmitripathi/CS5560RashmiLab_knowledge_discovery_mgmt/blob/master/Lab%204/documentaion/ICE/12.JPG)


## iv.	Data=>NLP=>StopWord=>TFIDF=>LDA

Code:
![](https://github.com/rashmitripathi/CS5560RashmiLab_knowledge_discovery_mgmt/blob/master/Lab%204/documentaion/ICE/13.JPG)

Output:
![](https://github.com/rashmitripathi/CS5560RashmiLab_knowledge_discovery_mgmt/blob/master/Lab%204/documentaion/ICE/14.JPG)



