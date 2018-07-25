## Example data walkthrough
A walkthrough for the updated SLiMEnrich app will be added here. In the meantime, visit the [Shiny server](http://shiny.slimsuite.unsw.edu.au/SLiMEnrich/), or:

1. Clone the [GitHub repository](https://github.com/slimsuite/SLiMEnrich) or [download the release code](https://github.com/slimsuite/SLiMEnrich/releases/latest).
2. Make sure [RStudio](https://www.rstudio.com/) is installed, then double-click on `SLiMEnrich.Rproj` to open the SLiMEnrich project.
3. Open the `ui.R` or `server.R` file in RStudio and **Run App**.

Then follow the instructions to load the example data and work through the [analysis and output](Analysis-and-Outputs) tabs. If anything is unclear, please [get in touch](https://edwardslab.blogspot.com.au/p/contact.html).

<!-- This tutorial uses data from the [`example/`](https://github.com/slimsuite/SLiMEnrich/tree/master/example) directory. This section describes how these data were downloaded/generated. To learn how to run the SLiMEnrich App, skip to the [Analysis section](https://github.com/slimsuite/SLiMEnrich/wiki/Quick-Tutorial#analysis).

### 1- PPIs:
PPI data of the Adenoviridae family was downloaded from the [PHISTO database](http://www.phisto.org/) (Fig 1).
![PHISTO](https://github.com/slimsuite/SLiMEnrich/blob/master/doc/screenshots/phisto.png?raw=true)
**Fig 1. Adenoviridae data downloaded from PHISTO database.**

The Uniprot Ids of viral proteins (mProtein) and human proteins (dProtein) were extracted in a new csv file (Fig 2).

![PPI file format](https://github.com/slimsuite/SLiMEnrich/blob/master/doc/screenshots/ppicsvformat.png)

**Fig 2. Uniprot Ids of viral and human proteins in a csv file format.**

### 2- SLiMProb Analysis (SLiM prediction file):
SLiMProb v2.5.0 was run on viral proteins (mProtein) using disorder masking feature. SLiMProb requires two files as input i.e. sequence file and ELM instances file which can be downloaded from [ELM database](http://elm.eu.org/downloads.html#instances). mProtein sequences and motif instances file were provided to SLiMProb and following command was run.

_**`python slimprob.py motifs=motifs.txt dismask=T seqin=proteins.fas walltime=0 maxsize=0`**_

SLiMProb generated slimprob.occ.csv file which was used as input for the SLiMEnrich.

### 3- Domain file:
List of Domains and their respective proteins was parsed using SeqSuite module of the SLiMSuite with program:

_**`SeqSuite prog=uniprot `**_

### 4- Motif-Domain file:

Motif-Domain file was retrieved from [ELM database](http://elm.eu.org/index.html).

## Analysis
### Step 1:

Upload Adenoviridae PPIs, SLiM prediction, domain and motif-domain files and press run to start the app (Fig 3).

![uploadfiles](https://github.com/slimsuite/SLiMEnrich/blob/master/doc/screenshots/uploadallfiles.png?raw=true)

**Fig 3. File uploads  A) Upload PPI and SLiMs file.**

### Step 2: 

Click on different tabs to see the results.

#### 1. Uploaded Data Tab

Uploaded Data tab shows content of the uploaded files (Fig 2). For this example, four files namely adenofamilyPPIs.csv, slimprob.occ.csv, domain.csv and motif-domain.tsv were uploaded. Files are available in [`example/`](https://github.com/slimsuite/SLiMEnrich/tree/master/example) directory. (Fig 3)

![content](https://github.com/slimsuite/SLiMEnrich/blob/master/doc/screenshots/upload_new.png?raw=true)

**Fig 3. Content of uploaded files.**

#### 2. Potential DMIs Tab
This tab shows all possible interactions of mProteins and dProteins mediated by SLiMs (Potential DMIs). A total of 138,397 potential DMIs were predicted for adenoviridae family. These DMIs represents overall pool of the DMIs, ignoring the actual PPI data.

Results can be downloaded as .csv file through the download button (Fig 4).

![potdmis](https://github.com/slimsuite/SLiMEnrich/blob/master/doc/screenshots/potentialDMIs_new.png?raw=true)

**Fig 4. Potential DMIs tab shows all possible DMIs.**

#### 3.	Predicted DMIs Tab
This tab shows actual DMIs predicted in a PPI dataset. Out of 138,397 potential DMIs, only 91 DMIs were found to be present in the PPI data.
Results can be downloaded as .csv file through the download button (Fig 5).

![preddmis](https://github.com/slimsuite/SLiMEnrich/blob/master/doc/screenshots/predDMIs_new.png?raw=true)

**Fig 5. Predicted DMIs tab shows DMIs captured by PPIs.**

#### 4. Statistics Tab
This tab shows number of unique mProteins, motifs, domains and dProteins involved in predicted DMI dataset in the form of a bar char. A total of 16 unique mProteins interacted via 24 unique motifs with 11 unique domains of 20 dProteins (Fig 6).

![summaryStats](https://github.com/slimsuite/SLiMEnrich/blob/master/doc/screenshots/stat.png?raw=true)

**Fig 6. Summary Statistics. Summary bar chart showing unique number of proteins, motifs and domains involved in predicted DMIs(mouse hover on plot bars to see the numbers).**

#### 5. Histogram Tab
Histogram tab shows enrichment in the form of a histogram marking observed and P-values. The observed value is 91 and empirical p-value is 0.922. 
Histogram might take couple of minutes to return results depending on the data size (Fig 7). 

![histogram](https://github.com/slimsuite/SLiMEnrich/blob/master/doc/screenshots/his_new.png?raw=true)

**Fig 7. Histogram tab shows histogram, its summary and settings to change the look of the plot**

#### 6- ELM Distribution
This shows the frequency and Biological function of the ELMs in involved in the predicted DMIs. LIG_Rb_pABgroove_1 is more frequently involved in the adenoviridae DMIs. (Fig 6).

![hist](https://github.com/slimsuite/SLiMEnrich/blob/master/doc/screenshots/elmdis.png?raw=true)

**Fig 8. An interactive chart to show the distribution of ELMs in the predicted DMIs.**


#### 7. Network Tab
Network tab shows DMI network of predicted DMIs (Fig 9).

![network](https://github.com/slimsuite/SLiMEnrich/blob/master/doc/screenshots/network.png?raw=true)

**Fig 9. Network tab shows DMI network in different layouts. A circular layout is shown where mProtein=red, motif=yellow,domain=purple and dprotein=blue**

A schema of the App for example dataset is shown in Fig 10.

![example](https://github.com/slimsuite/SLiMEnrich/blob/master/doc/screenshots/example.png?raw=true)

**Fig 10. Workflow of the App for the example dataset.** -->

