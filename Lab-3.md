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

Defined a deep learning model and fit it on the training dataset. We defined the model based on merge model. It has 3 parts.
Photo Feature Extractor: This is a 16-layer VGG model pre-trained on the ImageNet dataset. We have pre-processed the photos with the VGG model (without the output layer) and will use the extracted features predicted by this model as input.
Sequence Processor:This is a word embedding layer for handling the text input, followed by a Long Short-Term Memory (LSTM) recurrent neural network layer.
Decoder (for lack of a better name): Both the feature extractor and sequence processor output a fixed-length vector. These are merged together and processed by a Dense layer to make a final prediction. 

![](https://github.com/SireeshaKeesara/bda_lab/blob/master/lab3/screenshots/Screenshot%20(106).png)

![](https://github.com/SireeshaKeesara/bda_lab/blob/master/lab3/screenshots/Screenshot%20(107).png)

![](https://github.com/SireeshaKeesara/bda_lab/blob/master/lab3/screenshots/Screenshot%20(108).png)

![](https://github.com/SireeshaKeesara/bda_lab/blob/master/lab3/screenshots/Screenshot%20(109).png)

![](https://github.com/SireeshaKeesara/bda_lab/blob/master/lab3/screenshots/Screenshot%20(110).png)

![](https://github.com/SireeshaKeesara/bda_lab/blob/master/lab3/screenshots/Screenshot%20(111).png)



 