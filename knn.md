---
title: Finding similarities and making predictions in Salesforce with k-nearest neighbors and cluster analysis
---

Introduction
============

The k-nearest neighbors (KNN) is a very simple machine learning algorithm that can be used for classification and regression. It is used in many areas, such as finance, image recognition, healthcare, document classification, product recommendation, etc. In this article I will show how it can be used to classify records with free text data (TextArea) in Salesforce. Computation complexity is one of the main disadvantages of KNN algorithm because a lot of distance calculations have to be done to find nearest neighbors to a given data point. [Various solutions](https://en.wikipedia.org/wiki/Nearest_neighbor_search) exist which address this problem. Here we will use cluster analysis results to reduce the number of similarity/distance calculations during nearest neighbor search

TF-IDF
======

To apply KNN to free text data we need to find a way to calculate the similarity of text documents. One of the methods is to use the [TF-IDF](https://en.wikipedia.org/wiki/Tf%E2%80%93idf) technique to vectorize the text data and then use the [cosine distance](https://en.wikipedia.org/wiki/Cosine_similarity) as a similarity measure in clustering and KNN algorithms.

TF-IDF, short for term frequency--inverse document frequency, is a numerical statistic that is intended to reflect how important a word is to a document in a collection. It calculates a numeric weight for each word in a document and as a result the text content is converted into a very long numeric vector:

*tfidf(t,d,D) = tf(t,d) ⋅ idf(t,D)*

-   *t* - term (word), *d* - document, *D* - set of documents, *t∈d, d∈D, N -* total number of documents

-   *tf(t,d) -* term frequency - the frequency of a word in the document

-   *idf(t,D) -* inverse document frequency - measures the informativeness of the term *t*

*tf(t,d) = count of term t in document d / number of all terms in document d*

*idf(t,D) = log10(N / Number of documents with term t)*

After this a distance function can be used to calculate the similarity between 2 vectors. Euclidean distance is not a good choice in this case because of the "[curse of dimensionality](https://en.wikipedia.org/wiki/Curse_of_dimensionality)", TF-IDF vectors can have several thousand values depending on the number of unique terms (words) in the dataset and they are very sparse (most of the values are zeros). The cosine distance is a better choice in this case because it measures the cosine of an angle between 2 vectors.

Preprocessing, stop words, and stemming
---------------------------------------

Before applying TF-IDF to the text content we need to perform some preprocessing to reduce the computational complexity. First step is to remove all special characters.

To further reduce the number of terms which also reduces the number of dimensions we need to remove words which don't bring any value to the document meaning, such as "is", "are", "we", etc. These words are called stop words and should be removed during pre-processing. The most common stop words for English language can be downloaded from NLTK library.

The last step which will increase the quality of TF-IDF is [stemming](https://en.wikipedia.org/wiki/Stemming). Stemming is reducing a word to its stem For example the words "working", "worked" and "works" can be reduced to their stem "work". For english language the [Porter stemmer](http://snowball.tartarus.org/algorithms/porter/stemmer.html) algorithm can be used, its [Java implementation](https://github.com/apache/opennlp/blob/master/opennlp-tools/src/main/java/opennlp/tools/stemmer/PorterStemmer.java) can be easily ported to Salesforce Apex.

k-Nearest Neighbors
===================

The letter K in KNN is the number of nearest neighbors. It takes K data points from the historical or training data which are in close proximity to the test data point and tries to make a prediction based on their values. For classification tasks it takes the mode (the value which appears the most), for regression tasks it takes the mean value among the nearest neighbors.

![](media/knn/image5.png)

Nearest neighbors search
------------------------

As mentioned above the computation complexity is the main disadvantage of KNN. With the brute force approach we need to perform K\*N distance calculations to find K nearest neighbors among N historical data points. Several methods exist to reduce the computation complexity, such as k-d tree and ball tree. We will use cluster analysis results to improve nearest neighbor search time. The historical dataset has to be clustered into several clusters with K-Means or K-Medoids algorithms.

The search will be performed only in those clusters which are in the close proximity to the test data point. The data points from other clusters will be ignored. In the picture above the data points from clusters *C1* and *C2* will be used in calculations as the nearest clusters, the cluster *C3* will be ignored completely. Nearest clusters can be identified by calculating the distance from the test data point to cluster centroids and taking those with the minimum distance.

However the nearest clusters might still have many data points. To further reduce the KNN search subset we will use the distance to centroids index. During clustering we can store the distance value to the closest and to the second closest cluster centroids for each historical data point. During classification we will calculate the distances from the test data point to its closest and second closest centroids and take only those with similar centroid distances:

![](media/knn/image1.png)

In the image above *d1* is the distance between the test data point and its closest centroid *c1*

*d2* - distance between the test data point and the second closest centroid *c2*

*p* - tolerance which indicates the distance similarity. Initial value can be *0.1%* of *d1.*

The data points for KNN search are taken from the intersection *C1∩C2* formed by spheres *(c1, d1+p)* and *(c2, d2+p)*

The value of *p* can be further increased if no data points exist in the initial proximity.

Training, classification and regression
---------------------------------------

Our modified KNN algorithm has three phases: training, nearest neighbors search and classification

#####Training/clustering phase:

1.  Preprocess the text content: break the text content into words, remove special characters, filter out stop words and perform stemming

2.  Vectorize the processed text content for each record using TF-IDF technique

3.  Perform cluster analysis on historical data with k-medoids or k-means into 15-20 clusters depending on the data size.

4.  For each centroid store its nearest centroid

5.  For each data point store the distance *d1* to the nearest centroid and distance *d2* to the second nearest centroid.

#####Nearest neighbors search phase:

1.  Vectorize text content in the test data point with TF-IDF with the initial list of words taken from the training phase

2.  Find *n* nearest centroids to the given test data point by calculating the distance to each centroid

3.  For each nearest centroid ci

    a.  Calculate distance *d1* to ci and distance *d2* to the centroid which is nearest to *c~i~ .* Nearest centroids were calculated during step 2 of the training phase

    b.  Initialize tolerance *p* with *d1\*0.001*

    c.  Retrieve data points from cluster *Ci* which meet the criteria: *datapoint.cluster=Ci **AND** datapoint.d1 \> d1-p **AND** datapoint.d1\<d1+p **AND** datapoint.d2\>d2-p **AND** datapoint.d2\<d2+p.* Values for *datapoint.d1* and *datapoint.d2* were calculated during step 3 of the training phase

    d.  Add the retrieved data points to the *searchResults* list

    e.  Increase the tolerance *p* if no data points were found and go to step 3c

4.  Calculate distances from the test data point to all data points in searchResults

5.  Sort searchResults based on the distance to the test data point and take first *k* items

#####Classification/regression phase:

-   For classification calculate the mode of the data labels - the label that appears the most in k nearest neighbors list. For more precise voting we will use weighted mode based on distances to the test data point

-   For regression calculate the arithmetic mean of the values in k nearest neighbors list

Use case - classification of news articles
==========================================

Clustering, TF-IDF, and k-Nearest Neighbors algorithms are implemented in the [Cluster Analysis package](https://appexchange.salesforce.com/appxListingDetail?listingId=a0N3A00000G11fzUAB) for Salesforce, we will use it to classify news articles. [BBC text](https://www.kaggle.com/yufengdev/bbc-fulltext-and-category) dataset from Kaggle will be used as an example. The csv file has 2 columns: category (sport, business, politics, tech, entertainment) and text (news article content). We will check if existing articles are classified correctly and also check if the algorithms can classify new articles.

In Salesforce we will import csv file into a custom object using ["Create a Custom Object from a Speadsheet"](https://help.salesforce.com/articleView?id=dev_objectcreate_task_lex_from_spreadsheet.htm&type=5) functionality. After importing the data we will create the following cluster model for the new bbc\_text\_\_c custom object:

![](media/knn/image2.png)

We will use K-Medoids (CLARA) algorithm to group the records into 20 clusters. K-Medoids (CLARA) algorithm is faster than K-Means because it mostly works on a subset of the data. *Category\_\_c* field type is set to "Prediction" because we want to predict the value of this field. *Text\_\_c* field type is set to long text, this will tell Cluster Analysis to use TF-IDF algorithms for similarity measure.

The clustering phase took about 3 hours to complete, 2225 records were grouped into 20 clusters. t-SNE graph shows a visualization of bbc\_text\_\_c object records and formed clusters in 2 dimensions:

![](media/knn/image4.png)

Now we can test if our model classifies existing and new articles correctly. To display predictions and nearest neighbors for a bbc\_text\_\_c record we will create a lightning record page for this object and put clusterPredictResult and clusterNearestNeighbors components onto the page. After activating the lightning record page the prediction and nearest neighbors (similar records) will be displayed on the record details. If we open an existing news article about tennis we can see that the category was predicted (classified) correctly as "sport" and the KNN algorithm found similar news about tennis matches:

![](media/knn/image3.png)

The prediction took about 30 seconds to complete, internally Apex future async methods are used to calculate nearest neighbors.

Now let's see if predictions will be correct for a brand new article. We will create a new bbc\_text\_\_c record from [this article](https://www.bbc.com/news/technology-55649493) about a new smartphone. After the new record is saved a record detail page will open and we will see that the category was predicted correctly as "tech" and related news about smartphones are displayed:

![](media/knn/image6.png)

Conclusion
==========

k-Nearest Neighbors is a very simple supervised machine learning algorithm. In combination with TF-IDF it can be used to classify text documents. Its main disadvantage is a computation complexity - it is very slow on large datasets. In this article we saw how cluster analysis can improve the nearest neighbor search performance.

The distance to centroid index which is used to reduce the nearest neighbor search complexity might not work well for cosine distance because it [doesn't satisfy](https://stats.stackexchange.com/questions/198080/proving-that-cosine-distance-function-defined-by-cosine-similarity-between-two-u) all properties of a [metric space](https://en.wikipedia.org/wiki/Metric_space). To address this problem and further reduce the computational complexity we can apply dimensionality reduction techniques (such as [PCA](https://en.wikipedia.org/wiki/Principal_component_analysis) or [SVD](https://en.wikipedia.org/wiki/Singular_value_decomposition)) to TF-IDF vectors which are very sparse and use a metric distance.

The above algorithms are implemented in the "Cluster Analysis" managed package for Salesforce. The package is available for install from the [Salesforce AppExchange](https://appexchange.salesforce.com/appxListingDetail?listingId=a0N3A00000G11fzUAB), the source code is published in the [GitHub repo](https://github.com/SalesforceLabs/ClusterAnalysis).

---
Iskander Mukhamedgaliyev<br/>
Salesforce

References
==========

TF-IDF from scratch in python on real world dataset
[https://towardsdatascience.com/tf-idf-for-document-ranking-from-scratch-in-python-on-real-world-dataset-796d339a4089](https://towardsdatascience.com/tf-idf-for-document-ranking-from-scratch-in-python-on-real-world-dataset-796d339a4089)

Machine Learning Basics with the K-Nearest Neighbors Algorithm
[https://towardsdatascience.com/machine-learning-basics-with-the-k-nearest-neighbors-algorithm-6a6e71d01761](https://towardsdatascience.com/machine-learning-basics-with-the-k-nearest-neighbors-algorithm-6a6e71d01761)

Comparative Study on Classic Machine learning Algorithms
[https://towardsdatascience.com/comparative-study-on-classic-machine-learning-algorithms-24f9ff6ab222](https://towardsdatascience.com/comparative-study-on-classic-machine-learning-algorithms-24f9ff6ab222)

k-Nearest neighbors computational complexity
[https://towardsdatascience.com/k-nearest-neighbors-computational-complexity-502d2c440d5](https://towardsdatascience.com/k-nearest-neighbors-computational-complexity-502d2c440d5)
