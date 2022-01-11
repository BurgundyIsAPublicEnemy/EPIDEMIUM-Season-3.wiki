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

The model captures mainly stroma with less ResNet artefacts hanging around! With additional training, it could do a much better job and potentially, be useful.  

## Future prospects and why this is important 

Ideally, with more advancements, we should focus on finding inflammatory cell population(s) in tumour regions. As The Microenvironment of Head and Neck Cancers: Papillomavirus Involvement and Potential Impact of Immunomodulatory Treatments [1] suggests, intratumoral infiltration by regulatory TLs is correlated with a good prognosis.

We show that through the novelty of using a pre-trained model trained on different histological data compared to using something like ResNet or Intervention can detect features better.

![](https://pubmed.ncbi.nlm.nih.gov/32124416/#&gid=article-figures&pid=fig-4-uid-3)

## Score against Dataiku Macro
6.00

[1] Outh-Gauer S, Morini A, Tartour E, Lépine C, Jung AC, Badoual C. The Microenvironment of Head and Neck Cancers: Papillomavirus Involvement and Potential Impact of Immunomodulatory Treatments. Head Neck Pathol. 2020 Jun;14(2):330-340. doi: 10.1007/s12105-020-01147-x. Epub 2020 Mar 2. PMID: 32124416; PMCID: PMC7235119.