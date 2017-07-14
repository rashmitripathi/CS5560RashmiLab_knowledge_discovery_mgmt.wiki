## Enhance your question answering system (from lab 4) using the classification/clustering techniques with your datasets (questions and answers) by following steps in task. (1).a.Using two datasets 1) Your own data 2) Yahoo! Answer data (The training data contains 2,698 questions, already labeled with one of the following 7 categories. The test data contains 1,874 questions that are unlabeled). Questions into one of the following 7 categories:1)Business&Finance 2)Computers&Internet 3)Entertainment&Music 4)Family&Relationships 5)Education&Reference 6)Health 7)Science&Mathematics

## b.Report on the results on clustering your questions/answers datasets:  K-Means vs LDA 


I am using my own dataset for TensorFlow collected as part of thesis

![](https://github.com/rashmitripathi/CS5560RashmiLab_knowledge_discovery_mgmt/blob/master/Lab%205/documentaion/Screenshot%20(1).png)


With LDA

![](https://github.com/rashmitripathi/CS5560RashmiLab_knowledge_discovery_mgmt/blob/master/Lab%205/documentaion/Screenshot%20(2).png)

![](https://github.com/rashmitripathi/CS5560RashmiLab_knowledge_discovery_mgmt/blob/master/Lab%205/documentaion/Screenshot%20(3).png)

![](https://github.com/rashmitripathi/CS5560RashmiLab_knowledge_discovery_mgmt/blob/master/Lab%205/documentaion/Screenshot%20(4).png)

With KMeans

![](https://github.com/rashmitripathi/CS5560RashmiLab_knowledge_discovery_mgmt/blob/master/Lab%205/documentaion/Screenshot%20(6).png)


# c.Report on the results on the different Feature Vectors used in classification on your questions/answers datasets
# 1)FV1: Data => NLP => TF==> Feature Vector 

![](https://github.com/rashmitripathi/CS5560RashmiLab_knowledge_discovery_mgmt/blob/master/Lab%205/documentaion/21.JPG)

# 2)FV2: Data => NLP => TFIDF => Feature Vector 

Code changes:

![](https://github.com/rashmitripathi/CS5560RashmiLab_knowledge_discovery_mgmt/blob/master/Lab%205/documentaion/22.JPG)

![](https://github.com/rashmitripathi/CS5560RashmiLab_knowledge_discovery_mgmt/blob/master/Lab%205/documentaion/23.JPG)

# 3)FV3: Data => TFIDF  => Feature Vector.

Code Changes:

![](https://github.com/rashmitripathi/CS5560RashmiLab_knowledge_discovery_mgmt/blob/master/Lab%205/documentaion/25.JPG)

Output:

![](https://github.com/rashmitripathi/CS5560RashmiLab_knowledge_discovery_mgmt/blob/master/Lab%205/documentaion/24.JPG)


# Report on the results and comparative evaluation on the following Classification algorithms using different feature vectors (FV1, FV2, FV3)
# 1)Random Forest 
# 2)Naïve Bayes
# 3)Decision Tree.
# Report your insights on each of the task.Question Answering system should be able to enrich the questions and answers based Machine Learning approaches (classification of questions and answers).