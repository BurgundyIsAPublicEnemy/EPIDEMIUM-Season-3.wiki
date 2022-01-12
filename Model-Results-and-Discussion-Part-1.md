# Model Results

## TL;DR
We believe the model pretty much exploited the dates in the metadata order optimise on OS instead of using the images. In order to get it to learn off the images, we had to purposely remove these features, resulting in a weaker model but a model which can be better explained.

**Part 1 talks about using all data available and building the best model we could.**

Part 2 talks about putting together a model which better suited the medical side of the project.

Both models are trained on all layers and all images.


# Performance comparison against other ResNet, 10Percent and model built from scratch
![](https://github.com/BurgundyIsAPublicEnemy/ORLIAn/blob/main/images/performancevsmodels.png)

A significant improvement on the original ResNet! Furthermore, the model performs marginally better than a model trained from scratch. However, it is interesting to note that 10Percent and Eln-AI-ny performed similarly.

This is suspicious! 

### Investigating what is going on here

Was using a pre-trained model trained on histological data truly the deciding factor when explaining the performance? 

In an experiment, we retrain our models but replace 10Percent with ResNet. The aim of this experiment is to understand the impact of using a pre-trained model. Furthermore, we include 10Percent but do not allow training on the CNN (which means only the part of the model where the tabular and images are combined is being trained), which proves similar performance.

![](https://github.com/BurgundyIsAPublicEnemy/ORLIAn/blob/main/images/startingpointtraining.png)

We find that using 10Percent as a base only marginally performs better on its validation set compared to using ResNet as a base. 

## Visualising what is going on here

### Using GRADCAM to investigate what the model is seeing
GRADCAM is an algorithm used to debug models by generating heat-maps over earlier layers in the model to help us visualise what a model is looking at when it's making it's decisions

When using GRADCAM on other pre-trained models (top to bottom in order: Alexnet, VGG, DenseNet, SqueezeNet, ResNet and 10Percent), result in the following heat-maps

![](https://github.com/BurgundyIsAPublicEnemy/ORLIAn-Source-Code/blob/main/images/alex_cam.png)
![](https://github.com/BurgundyIsAPublicEnemy/ORLIAn-Source-Code/blob/main/images/vgg_cam.png)
![](https://github.com/BurgundyIsAPublicEnemy/ORLIAn-Source-Code/blob/main/images/dense_cam.png)
![](https://github.com/BurgundyIsAPublicEnemy/ORLIAn-Source-Code/blob/main/images/squeezenet_cam.png)
![](https://github.com/BurgundyIsAPublicEnemy/ORLIAn-Source-Code/blob/main/images/resnet_cam.png)
![](https://github.com/BurgundyIsAPublicEnemy/ORLIAn-Source-Code/blob/main/images/tenpercent_cam.png)

El-nAI-ny performs the following evaluation when making it's decision:

![](https://github.com/BurgundyIsAPublicEnemy/ORLIAn/blob/main/images/best-cam.png)

As one can see, El-nAI-ny keeps hold of some it's Res-Net characteristics (similarly like 10Percent) suggesting it hasn't been able to fully learn features in the data much further than 10Percent.


***

This performance can be explained by two things: 

### 10Percent is just that good
If that was the case, why did the Scratch network train well?

### Model is more dependent on features taken from tabular than literature 
If this is the case, then this would mean the combined model is learning more from the tabular features. This could possible be due to learning a relationship between the dates and OS. 

# Role of Pre-trained Models in training

We switch the original pre-trained model between ResNet and 10Percent to see if there is any major difference. Furthermore, we remove the tabular training.

![](https://github.com/BurgundyIsAPublicEnemy/ORLIAn/blob/main/images/justimages.png)

Interesting... it can't learn the images... 

Training with tabular provides results identical to the patterns we see above however.

To ensure there is no data leak, we print data during train time:

```OMS                0```
```sexe (0=F 1=M)     0```
```DDN               61```
```Date biopsie       9```
```Age au diag       52```
```Name: 582, dtype: object```
```74```
```OMS                1```
```sexe (0=F 1=M)     1```
```DDN               81```
```Date biopsie       7```
```Age au diag       74```
```Name: 141, dtype: object```
```15```
```OMS                0```
```sexe (0=F 1=M)     0```
```DDN               63```
```Date biopsie       9```
```Age au diag       54```
```Name: 150, dtype: object```
```70```

No OS. However, it appears our feature engineering actually creates a short cut for the AI to exploit!

### Experiment 2
Our aim was to optimise on the tabular. We use a simpler XgBoost alongside our engineered features due to time constraints and easy explainability. This model scored 8.40696 on its validation set (MAE) suggesting attributes of the patient such as how old they are, their gender and how many years ago their biopsy was taken, are a bigger indicator of OS than images of the microenvironment.

![](https://github.com/BurgundyIsAPublicEnemy/ORLIAn/blob/main/images/feature_importance_tabular.png)
![](https://github.com/BurgundyIsAPublicEnemy/ORLIAn/blob/main/images/sampleTrainingHead.png)

Feature 2 is our modified DDN (which shows the current age of the patient had they survived up to now). Feature 4 is our modified age they would've been when they got their diagnosis. The graph shows they had a large role to play in the predictions.

## Take-away
There appears to be a relationship between the age of the patient as well as other attributes when modelling Overall Survival. This should be investigated further in future work. 

However while this is performant, this is not helpful to the medical community as nothing is learned from the images. We aim to rectify this in Section 2.

# Performance on Challenge Macro
Eln-AI-ny scored 0.8290088521605542 against the macro using this submission