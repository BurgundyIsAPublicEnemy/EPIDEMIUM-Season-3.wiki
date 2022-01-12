## TL;DR
We believe the model pretty much exploited the dates in the metadata order optimise on OS instead of using the images. In order to get it to learn off the images, we had to purposely remove these features, resulting in a weaker model but a model which can be better explained.

Part 1 talks about using all data available and building the best model we could.

**Part 2 talks about putting together a model which better suited the medical side of the project.**

Both models are trained on all layers and all images.

# New model performance VS Original ResNet
![](https://github.com/BurgundyIsAPublicEnemy/ORLIAn/blob/main/images/new_performance.png)

The model performs a little worse than the original but it still performs much better than the original ResNet.

## Visualising decision making

Now the model isn't exploiting the dates to make guesses, it produces much better visualisations 

![](https://github.com/BurgundyIsAPublicEnemy/EPIDEMIUM-Season-3/blob/main/images/Screenshot%202022-01-11%20at%2018.42.41.png)

This progression can be seen from it's original ResNet-18 architecture. Deciding to use 10Percent as a baseline provided the model with the initial capabilities to detect cellular structure and training it further made it better at understanding our data. In this image, the model picks mainly stroma.

## Sample input and prediction
| id     | usage | image\_file                                   | image\_rename                                                              | current\_directory                         | layer                  | img\_type | OMS | sexe (0=F 1=M) | DDN | Date biopsie | Age au diag | Deces Code | Code recidive | localisation | RNAscope | T | N | M | Tabac | Alcool | Data             | id\_encoding | image\_rename\_encoding |
| ------ | ----- | --------------------------------------------- | -------------------------------------------------------------------------- | ------------------------------------------ | ---------------------- | --------- | --- | -------------- | --- | ------------ | ----------- | ---------- | ------------- | ------------ | -------- | - | - | - | ----- | ------ | ---------------- | ------------ | ----------------------- |
| b4fddb | train | b4fddb\_\[11984,37261\]\_composite\_image.jpg | raw\_Cellule inflamatoire 4\_b4fddb\_\[11984,37261\]\_composite\_image.jpg | /content/drive/MyDrive/Kaggle/ORLIA/Train/ | Cellule inflamatoire 4 | raw       | 1   | 1              | 82  | 7            | 75          | 0          | 0             | 0            | 1        | 2 |   | 0 | 0     | 1      | Image + clinical | 37           | 714                     |

Actual: 66
Output: 69


# Conclusion

The progression is clear: our novelty of using a specialised pre-training model which was trained with different types of histological images does make the difference in our visualisations. 

We provide a link to all our visualisations, divided into images where OS which are high and those which are low. We invite people to check it out and study it.

https://drive.google.com/drive/folders/1CcIYwe3e7InzhtkGPYmHVUgM0BFMA6rB?usp=sharing

## Future prospects

Ideally, with more advancements, we should focus on finding inflammatory cell population(s) in tumour regions. As The Microenvironment of Head and Neck Cancers: Papillomavirus Involvement and Potential Impact of Immunomodulatory Treatments [1] suggests, intratumoral infiltration by regulatory TLs is correlated with a good prognosis.

![](https://pubmed.ncbi.nlm.nih.gov/32124416/#&gid=article-figures&pid=fig-4-uid-3)

## Score against Dataiku Macro
5.766

[1] Outh-Gauer S, Morini A, Tartour E, Lépine C, Jung AC, Badoual C. The Microenvironment of Head and Neck Cancers: Papillomavirus Involvement and Potential Impact of Immunomodulatory Treatments. Head Neck Pathol. 2020 Jun;14(2):330-340. doi: 10.1007/s12105-020-01147-x. Epub 2020 Mar 2. PMID: 32124416; PMCID: PMC7235119.