# Analysis Tabs
SLiMEnrich has seven tabs, i.e. Uploaded Data, Potential DMIs, Predicted DMIs, Statistics, Histogram, ELM distribution and Network. Each tab can be clicked to visualize the required results. 

## 1- Uploaded Data:
This tab shows the content of the uploaded files. Here, we have uploaded four files i.e. SLiMs, PPIs, Domain and Motif-Domain. Files are available in [`example\`](https://github.com/slimsuite/SLiMEnrich/tree/master/example) folder (Fig 1).

![uploadeddata](https://github.com/slimsuite/SLiMEnrich/blob/master/doc/screenshots/upload_new.png?raw=true)
 
**Fig 1. Uploaded files and their content.**

## 2- Potential DMIs
The potential DMIs tab shows all possible DMIs through mapping all unique Motif containing proteins (mProteins) to all unique domain containing proteins (dProteins). This represents the overall pool of the DMIs, ignoring the actual PPI data.
For more details of how mapping is done, refer to [Input Data Mapping](https://github.com/slimsuite/SLiMEnrich/wiki/SLiMEnrich-Schema#input-data-mapping) (Fig 2).

![potentialdmis](https://github.com/slimsuite/SLiMEnrich/blob/master/doc/screenshots/potentialDMIs_new.png?raw=true)

**Fig 2. Potential DMIs. **

## 3- Predicted DMIs
This tab shows the actual DMIs that are predicted in the PPI dataset through mapping mProtein and dProtein in PPIs to the mProtein and dProtein of all possible DMIs (potential DMIs). For more details of how mapping is done, refer to [Input Data Mapping](https://github.com/slimsuite/SLiMEnrich/wiki/SLiMEnrich-Schema#input-data-mapping) (Fig 3).

![preddmis](https://github.com/slimsuite/SLiMEnrich/blob/master/doc/screenshots/predDMIs_new.png?raw=true)

**Fig 3. Predicted DMIs.**

## 4- Summary Statistics
This tab gives a graphical representation of the unique number of mProteins, motifs,domains and dProteins involved in the predicted DMI dataset. Numbers can be visualized upon mouse hover on the bars (Fig 4).

 ![summaryStats](https://github.com/slimsuite/SLiMEnrich/blob/master/doc/screenshots/stat.png?raw=true)

**Fig 4. Summary Statistics (bar chart)**

## 5- Histogram
The histogram tab shows the background distribution of the DMIs through a randomization approach and marks the observed number of predicted DMIs and P-value. The purpose is to see how likely are the predicted DMIs being randomly associated (Fig 5).

![hist](https://github.com/slimsuite/SLiMEnrich/blob/master/doc/screenshots/his_new.png?raw=true)

**Fig 5. Histogram showing the enrichment. The left panel shows the histogram marking the observed and P-value and right panel shows the summary of the histogram.**

## 6- ELM Distribution
This shows the frequency and Biological function of the ELMs in involved in the predicted DMIs. The frequency of the ELMs can be visualized in an interactive view. Frequency of each ELM can be checked by mouse hover on the bars. Moreover, user can hide/show particular ELMs by left mouse click in the interactive view (Fig 6).

![hist](https://github.com/slimsuite/SLiMEnrich/blob/master/doc/screenshots/elmdis.png?raw=true)

**Fig 6. An interactive chart to show the distribution of ELMs in the predicted DMIs.**

## 7- Network
Network tab generates the DMI network using the predicted DMI dataset. Different network layouts can be selected and network can be explored by dragging and moving nodes (Fig 7).

![network](https://github.com/slimsuite/SLiMEnrich/blob/master/doc/screenshots/network_small.png?raw=true)

**Fig 7. Domain Motif Interaction Network. mProteins are shown in red, motifs in yellow, domains in purple and dProteins  in blue.**
