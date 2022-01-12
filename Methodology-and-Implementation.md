The project utilises techniques from different areas such as computer vision and artificial intelligence, specifically adapting and evolving research around cancer.

## Frameworks and Programming language
Python3 will be used as the main programming language and both TensorFlow and PyTorch have been considered for this project. Programming was done using Google Cloud Compute via Google Colab and data was stored an shared on Google Drive 

## Data Source
In order to train the AI, data was taken from the challenge's Dataiku repository. Data was moved to Google Cloud as it allowed easy transfer between Colab Notebooks. Pre-trained models which were trained on other histological cell data were downloaded from GitHub where possible and imported. 

## Evaluation Function
The project's final evaluation is done in MAPE but during training, the model will evaluate using L1 loss. This is because of the penalties applied due to a over-forcast in MAPE.

Our target is the datasets OS feature

## Model Pre-Training 

We opt to not use models purely trained on ImageNet such as ResNet or Intervention because ImageNet, while large, isn't trained on any histological images. 

Sample of ImageNet
![](https://production-media.paperswithcode.com/datasets/ImageNet-0000000008-f2e87edd_Y0fT5zg.jpg)

This could make it difficult to detect important features in our images. 

For the full model training, we opt to use a pre-trained model based on the ResNet-18 architecture called 10Percent [2] for feature extraction. TenPercent was trained using histological data such as breast and throat tissue. This was done to give an extra boost given the small data size and early visualizations showed that it was able to interpret cell structures right from the get go as it was trained on other types of histological data. 

## Training 

Data on the Dataiku is split into files depending on layers from their original .TIF files

Training was done using K-Fold using all layers together with 5 total folds, using all raw images and using all layers as they are. We did this streamline development and allow the model to make it's own decisions.

Early stopping and best model saving was used.

# Implementation 
Our implementation of the work describe can be found [here](https://github.com/BurgundyIsAPublicEnemy/ORLIAn/blob/main/Run_Model_ipynb.ipynb)

Our model architecture can be summed up in this image

![](https://github.com/BurgundyIsAPublicEnemy/ORLIAn/blob/main/images/ModelArch.png)

## Explainability
One issue with ResNet is that they can be considered 'black boxes.' With this in mind, we aim to explain our model's results through the methods described in the paper: Interpretable Explanations of Black Boxes by Meaningful Perturbation [1]

We use techniques such as GRADCAM and Perbutations to visualise model decisions through it's network

[1] Fong, R.C. and Vedaldi, A., 2017. Interpretable explanations of black boxes by meaningful perturbation. In Proceedings of the IEEE international conference on computer vision (pp. 3429-3437).

[2] @article{SelfSupervisedHisto,
  title={Self supervised contrastive learning for digital histopathology},
  author={Ciga Ozan, Xu Tony, Martel Anne},
  journal={arXiv preprint arXiv:2011.13971},
  year={2020}
}