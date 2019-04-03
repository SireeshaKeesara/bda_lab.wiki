# **Team Details**
***
 ## **Member 1** 
 ### **Sireesha Keesara**
 ### **Class Id: 11**
 ## **Member 1** 
 ### **Sirisha Rella**
 ### **Class Id: 23**
### Objective:
  1.Creating a show and tell model using Flickr_8k dataset which will be used in our project for sports dataset. 
    Generating captions using that model and reporting accuracy using BLEU image caption evaluation metric measure.
  2.Perform analytics on your own dataset using Kmeans Clustering a MachineLearningand Deep Learning based Unsupervised 
    Learning.
### Approach:
  Step 1: Extracted the features from Flickr_8k dataset using VGG model. we use Keras which provides this pre-trained 
  model directly and stored it in features.pk1 file.
  ![](https://github.com/SireeshaKeesara/bda_lab/blob/master/lab3/screenshots/Screenshot%20(103).png)

  Preparing the text data for the images by minimizing descriptions for each image and writing it to a descriptions.txt file. 

  ![](https://github.com/SireeshaKeesara/bda_lab/blob/master/lab3/screenshots/Screenshot%20(104).png)

Defined a deep learning model and fit it on the training dataset. We defined the model based on merge model. It has 3 parts.Photo Feature Extractor, Sequence Processor and decoder.

![](https://github.com/SireeshaKeesara/bda_lab/blob/master/lab3/screenshots/Screenshot%20(106).png)

In Generating Captions model we used Tokenizer to enode the generated words. We create the tokenizer and save it in the pickle file tokenizer.pkl.

![](https://github.com/SireeshaKeesara/bda_lab/blob/master/lab3/screenshots/Screenshot%20(107).png)

BLEU metric accuracy for the model generated.

![](https://github.com/SireeshaKeesara/bda_lab/blob/master/lab3/screenshots/Screenshot%20(108).png)

![](https://github.com/SireeshaKeesara/bda_lab/blob/master/lab3/screenshots/Screenshot%20(109).png)

Step 2: Performed analytics on dataset using KMeans Clustering.

![](https://github.com/SireeshaKeesara/bda_lab/blob/master/lab3/screenshots/Screenshot%20(110).png)

![](https://github.com/SireeshaKeesara/bda_lab/blob/master/lab3/screenshots/Screenshot%20(111).png)



 