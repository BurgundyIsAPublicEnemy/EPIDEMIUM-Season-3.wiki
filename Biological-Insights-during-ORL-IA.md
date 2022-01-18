ORLIAn was focused on much more than just model development, having biological expertise in the team, to take and analyse the images. In this section, we discuss some of our biological insights

Pathological data from patient biopsies was anonymised and provided to fuel the ORL IA challenge. Both tabular epidemiological and histological image data were provided via the Dataiku server and used for model training.

Our main aim was to identify factors which affect Overall Survival of patients, whose cancer cases are due to Human Papillomavirus (which is spread as a sexually transmitted disease, against which a vaccine is already available). Virus infection causes cells to proliferate, forming tumors. Evolution of the cancers leading to mortality is linked to the ways in which the immune system battles against this tumor cell proliferation, with lymphocytes and inflammatory cell populations interacting in the tumor microenvironment.

The image data provided as tiff stacks was analysed in ImageJ, revealing complex arrangements of inflammatory cells in both tumor/stromal compartments, as also provided as segmentation images in the dataset.  By comparing these stacks to the files containing jpg images, it seems that in general 
(but not for all!  has different order!):<br>
Layer 1= Inflammatory cells 2<br>
Layer 2= tumor marker (cytokeratin staining)<br>
Layer 3= nuclei (DAPI stain)<br>
Layer 4= Infl cells 5 <br>
Layer 5= Infl cells 3 <br>
Layer 6= Infl cells 6 <br>
Layer 7= Infl cells 4 <br>
Layer 8= infl cells 1 <br>
Layers 9/10 = overall tissue <br>

It seems likely that these Inflammatory cell populations include 'exhausted' cells expressing the surface protein PD-1 (programmed cell death 1), which has been shown to be an inhibitory co-stimulation molecule, acting after activation of T-lymphocytes and persisting in the presence of stimuli. CD4 and CD8 T-lymphocytes, B-lymphocytes, macrophages, or natural killer (NK) are also likely highlighted by the histochemical stains. <br>

To note (from Outh-Gauer et al, 2021, Ref1): PD-1 is often viewed as an “exhaustion marker” since CD8+ PD-1+ T cells are no longer able to proliferate and release anti-tumor cytokines such as interferon γ (IFNγ). However, PD-1 may also be interpreted as an activation marker since it is induced after T cell activation. Previous work may thus be validated by the models developed in this challenge.<br>
Intriguingly, anti-PD1 blockers have already been shown to improve patient survival in Head and Neck Squamous Cell Carcinomas, and are an FDA authorized treatment.<br>

 
Here you can see the [overlay of all fluorescent tiff images from a 'long OS' patient's sections](https://drive.google.com/file/d/1Ql6_azOJxrH62mPIZavNEE6K-iFZO9Yc/view?usp=sharing).
The [segmented image](https://drive.google.com/file/d/1kvWWBE04EdwHV4hFRdAyTc-SRpjCw5Ob/view?usp=sharing) has tumor cells in red and stroma in green.


While we are glad for a response from lead scientists of the challenge, confirming the tiff stack marker ID's as listed above, it seems likely that certain markers stained are not inflammatory cell populations actually*, although certain (combinations of?) of these inflammatory cells in the tumor microenvironment can be protective (and thus increase survival times) or, in contrast, risk factors (that decrease survival) of patients. 

[Ref1](https://link.springer.com/article/10.1007/s12105-020-01147-x)
i.e. PD-1 and its ligand could be respectively, 'infl5' and 'infl6' 'cells' - certainly not all stains highlight obvious cells with nuclei... For this reason, we started just calling them markers (M1, M2...).

The [overlays are gorgeous](https://drive.google.com/drive/folders/1VODjb84yAEqTUx5kVjMZJaPJW2j7L214) and these data in photoshop are interesting, but some artifacts are evident (in particular, potential large blood vessels lighting up strongly with M6, which may confuse the model).  Possibly, this could confuse models, but maybe the AI could learn see past all this?  
