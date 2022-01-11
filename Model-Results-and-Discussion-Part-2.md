## TL;DR
We believe the model pretty much exploited the dates in the metadata order optimise on OS instead of using the images. In order to get it to learn off the images, we had to purposely remove these features, resulting in a weaker model but a model which can be better explained.

Part 1 talks about using all data available and building the best model we could.
Part 2 talks about putting together a model which better suited the medical side of the project.

# New model performance VS Original ResNet
![](https://github.com/BurgundyIsAPublicEnemy/ORLIAn/blob/main/images/new_performance.png)

The model performs a little worse than the original but it still performs much better than the original ResNet.

## Visualising decision making

Now the model isn't exploiting the dates to make guesses, it produces much better visualisations 
![](https://github.com/BurgundyIsAPublicEnemy/ORLIAn/blob/main/images/cam-new.png)

The original is as such:

![](https://github.com/BurgundyIsAPublicEnemy/ORLIAn/blob/main/images/cam-new-original.png)

The model captures cellular structures much cleaner than before! With additional training, it could do a much better job and potentially, be useful. 

## Score against Dataiku Macro
6.00