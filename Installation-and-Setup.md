_This page is undergoing revision. In the meantime, please see the [Quick Tutorial](Quick-Tutorial) or contact us if you get stuck._

<!--
# Downloading SLiMEnrich
The recommended way to download/install SLiMEnrich is by [cloning the git repository](https://help.github.com/articles/which-remote-url-should-i-use/) ([https://github.com/slimsuite/SLiMEnrich.git](https://github.com/slimsuite/SLiMEnrich.git)), which will make it easy to update in future. Alternatively, the current release is can be downloaded as [a zip file](https://github.com/slimsuite/SLiMEnrich/archive/master.zip). 

When cloned/unpacked, the main folder contains four sub-directories: 
* `data/` contains domain and motif-domain files that can be used as default files.
* `doc/` contains guides, instructions and other helping material to use the app.
* `example/` contains a dataset that can be used to test the app.
* `www/` contains images used by the [SLiMEnrich RShiny server](http://shiny.slimsuite.unsw.edu.au/SLiMEnrich/).

The main directory also contains the following two files for running the app, plus others that can be ignored:
* `slimenrichApp.R` is the main RShiny app file.
* `slimenrich.R` is a commandline version of the App. 

See [How to Run SLiMEnrich](https://github.com/slimsuite/SLiMEnrich/wiki/Installation-and-Setup#how-to-run-slimenrich), below, for more details.

# System Requirements
SliMEnrich can be run in any R environment and should work with all R versions ≥ `3.0.0`. It requires a few additional packages that will be installed upon running the App if missing: `shiny` `ggplot2` `colourpicker` `shinyBS` `shinythemes` `DT` `shinyjs` `visNetwork` `igraph` `markdown` `plotly`. No additional setup or installation should be required.


# How to run SLiMEnrich
SLiMEnrich can either be run interactively via the Shiny App (recommended) or non-interactively via the commandline.

## Running SLiMEnrich as an RShiny App
* Step 1. Open `slimenrichApp.R` in RStudio and press the “Run App” button (Fig 1).

![RunningApp](https://github.com/slimsuite/SLiMEnrich/blob/master/doc/screenshots/runapp.png?raw=true) 
**Fig 1. Running App in RStudio.**

* Step 2. Open the app by clicking "Open in Browser" (Fig 2).

![browser](https://github.com/slimsuite/SLiMEnrich/blob/master/doc/screenshots/openbrowser.png?raw=true)

**Fig 2.** Open App in browser.**

* Step 3. Upload input files and click Run button to start the analysis. See [Tutorial](https://github.com/slimsuite/SLiMEnrich/wiki/Quick-Tutorial) for details.

## Running SLiMEnrich from the commandline
### Input files
SLiMEnrich commandline version requires four files as input i.e. SLiMs file, PPI file, Domain file and Motif-Domain file.

SLiMEnrich can be run from commandline using the following command:

`Rscript slimenrich.R -s slimprob.occ.csv -p ppi.csv -d domain.csv -m motif-domain.csv`

### Output files
SLiMEnrich generates three folders:

`ouput folder` which contains:

* potentialDMIs.csv - represents overall pool of DMIs.
* predictedDMIs.csv - represents real DMI data.
* summary.csv - provides statistical significance of data i.e. p-value, FDR and E-score.
* Stats.png - shows number of mProteins, Motifs, Domains and dProteins involved in predicted DMIs.
* Histogram.png - shows enrichment of the DMIs.

`RandomFiles folder` which contains 1000 randomized PPI files (rPPI1..rPPI1000) and a randomNumber.csv file which shows the number of DMIs predicted from random PPIs

`Network folder` contains network files. Network.html file can be visualized in any browser.
-->

