# Analysis Overview
Clicking the **LOAD DATA** button (or running `slimenrich.R`) will load the four input files and parse the relevant fields, depending on the **DMI strategy** selected:

* **elmiprot** links ELM instances directly to ELM interaction partners: `mProtein`-`dProtein`. (Motif and Domain file content is ignored. For custom DMI data, make sure the "Motif" field has `mProtein` content and the "Domain" field has `dProtein` content.)
* **elmcprot** links ELM classes to their interacting proteins: `mProtein`-`Motif`-`dProtein`. (Domain file content is ignored. For custom DMI data, make sure the "Domain" field has `dProtein` content.)
* **elmcdom** links ELM classes to their interacting domains: `mProtein`-`Motif`-`Domain`-`dProtein`.

**NOTE:** Although SLiMEnrich uses ELM interactions by default, these can be replaced by uploading a custom DMI File. 

Once [loaded and parsed](#uploaded), all possible DMI are extracted and compared to loaded PPI data (`mProtein`-`dProtein`) to identify/predict DMIs in these data. Random PPI datasets are generated and used to establish the null distribution of expected DMI counts in the absence of real DMIs. Real and random data is compared and output as a [histogram](#histogram), along with a network of the identified/predicted DMIs in the data. These are discussed in more detail with the relevant output tab of the app, below. Outputs for the [commandline version](#commandline) of SLiMEnrich are similar but less interactive.

# SLiMEnrich Output tabs

The SLiMEnrich App has nine display tabs: [Uploaded Data](#uploaded), [Potential DMIs](#potential), Predicted DMIs, Statistics, Histogram, Motifs, Domains, Network and Help. Each tab can be clicked to visualise the required results. 

<a name="uploaded" />

## 1- Uploaded Data:
This tab shows the content of the four uploaded files used for analysis: PPIs, DMI, Motifs and Domains. (**NOTE:** for **elmiprot** and **elmcprot** strategies, the Motif and/or Domain file will have been made from the DMI file.) Unless user files are selected for upload, these will be the relevant files from [`data/`](https://github.com/slimsuite/SLiMEnrich/tree/master/data). For human PPI data, the user need only load their PPI data and press **LOAD DATA**. In the absence of a PPI file, the example PPI data from [`data/`](https://github.com/slimsuite/SLiMEnrich/tree/master/data) will be used. By default, the full file contents will be shown in the tables. Checking the **Show parsed data columns** box will display which data have been parsed from each input file for the later stages (e.g. what data is being used for `mProtein`, `Motif`, `Domain` and `dProtein`).

![uploadeddata](https://github.com/slimsuite/SLiMEnrich/blob/master/doc/screenshots/upload_new.png?raw=true)

<a name="potential" /> 

## 2- Potential DMIs
This tab shows all possible DMIs for the loaded PPI data by mapping all possibe `mProtein`-`Motif`-`Domain`-`dProtein` links from the loaded data, where `mProtein` and `dProtein` are both found in the PPI data, but not necessarily interacting with each other. This represents the overall pool of the DMIs, given the proteins (but ignoring the actual interactions) in the PPI data. For more details of how mapping is done, refer to [Input Data Mapping](https://github.com/slimsuite/SLiMEnrich/wiki/SLiMEnrich-Schema#input-data-mapping).

![potentialdmis](https://github.com/slimsuite/SLiMEnrich/blob/master/doc/screenshots/potentialDMIs_new.png?raw=true)

## 3- Predicted DMIs
This tab shows the actual DMIs that are predicted in the PPI dataset through mapping mProtein and dProtein in PPIs to the mProtein and dProtein of all possible DMIs (potential DMIs). For more details of how mapping is done, refer to [Input Data Mapping](https://github.com/slimsuite/SLiMEnrich/wiki/SLiMEnrich-Schema#input-data-mapping) (Fig 3).

![preddmis](https://github.com/slimsuite/SLiMEnrich/blob/master/doc/screenshots/predDMIs_new.png?raw=true)

**Fig 3. Predicted DMIs.**

## 4- Summary Statistics
This tab gives a graphical representation of the unique number of mProteins, motifs,domains and dProteins involved in the predicted DMI dataset. Numbers can be visualized upon mouse hover on the bars (Fig 4).

 ![summaryStats](https://github.com/slimsuite/SLiMEnrich/blob/master/doc/screenshots/stat.png?raw=true)

**Fig 4. Summary Statistics (bar chart)**

<a name="histogram" />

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

<a name="commandline" />

# Commandline output

Details of the commandline version of the app will be added here. They are similar to Shiny version, and will be generated in an output directory (`--output FILE`, default `./output/`). `STDOUT` will report the outputs as the program runs.
