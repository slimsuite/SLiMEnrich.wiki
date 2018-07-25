# SLiMEnrich
SLiMEnrich is a framework assessing the enrichment of domain-motif interactions in protein-protein interaction (PPI) data, implemented as a Shiny App and standalone R script. SLiMEnrich will identify or predict Domain-Motif Interactions (DMIs) from PPI data and estimate the background distribution of expected DMI by chance through a [randomisation approach](https://github.com/slimsuite/SLiMEnrich/wiki/Randomisation). Enrichment statistics and known/predicted DMI found in the PPI are [output to the user](https://github.com/slimsuite/SLiMEnrich/wiki/Analysis-and-Outputs). A visual schematic of SLiMEnrich is provided in [Fig 1](https://github.com/slimsuite/SLiMEnrich/wiki#how-slimenrich-works), below.

SLiMEnrich can be used to:

* Estimate the enrichment of SLiM-mediated DMI in a given PPI dataset.
* Generate predictions for DMI-mediated from a PPI dataset. Predictions are based on known SLiM-Domain interactions.
* Estimate the False Positive Rate of those DMI predictions.

With a bit of imagination, SLiMEnrich can be adapted to generate and assess predictions for other kinds of interactions. See docs for details or [contact us][2] if you need help.

SLiMEnrich is available via the [SLiMEnrich RShiny Webserver][1] and can be run using `Rscript` from the commandline. For commandline options, please run:

```
Rscript slimenrich.R -h
```

## SLiMEnrich Documentation
* [Installation and Setup](https://github.com/slimsuite/SLiMEnrich/wiki/Installation-and-Setup). How to run SLiMEnrich locally.
* [Quick Tutorial](https://github.com/slimsuite/SLiMEnrich/wiki/Quick-Tutorial). Start here. Analysis walkthrough using example data.
* [SLiMEnrich Input](https://github.com/slimsuite/SLiMEnrich/wiki/Input-files-and-formats). Input data and formatting requirements.
* [Analysis and Outputs](https://github.com/slimsuite/SLiMEnrich/wiki/Analysis-and-Outputs). Explanations of SLiMEnrich outputs.
* [Randomisation and Statistics](https://github.com/slimsuite/SLiMEnrich/wiki/Randomisation). Details of the SLiMEnrich calculations.

## How SLiMEnrich works

![Schema](figures/schematic.png)

**A schematic representation of the main SLiMEnrich pipeline.** SLiMEnrich takes four input files: 1. PPI data provided by the user as a set of pairwise putative motif-containing proteins ("mProteins") and their domain-containing interaction partners ("dProteins"); 2. A file providing known or predicted motif occurrences within the mProtein sequences (e.g. known [ELM][4] instances (the default) or [SLiMProb](http://rest.slimsuite.unsw.edu.au/slimprob) predictions); 3. A DMI file defining Motif-Domain interactions, relating to the [DMI Strategy employed](DMI-Strategies) (by default, known ELM interactions are used); 4. A file that links dProteins to their domain composition (by default, human Pfam domains from UniprotKB are used). Input data is combined to establish the complete set of known/predicted “potential DMI” dependent on the DMI strategy selected (see [DMI Strategies](DMI-Strategies) and [Input files and formats](Input-files-and-formats) for details): ELMi-Protein – for highest stringency, the DMI file directly links mProteins to known dProtein DMI partners (Motifs and Domains input not used); ELMc-Protein – for medium stringency, the DMI file links Motif classes to known dProtein DMI partners (Domains input not used); ELMc-Domain – for lowest stringency, the DMI file links Motif classes to known interacting Domains. Potential DMIs are then mapped on to the input PPI to identify the "Predicted DMIs" in the real data. [PPI data is randomised](Randomisation) (shuffled) 1000 times and re-mapped to potential DMIs to determine the background distribution of predicted DMIs in the case of random association (see text for details). Finally, the “Random DMI” distribution is compared to the observed “Predicted DMIs” to determine DMI enrichment in the data. [Results are output](Analysis-and-Outputs) in the form of a tables, a histogram of the Random DMI distribution with the observed count and empirical P-value marked, and an interactive network of the known/predicted DMIs found in the PPI data.


## Citing SLiMEnrich

The SLiMEnrich paper is currently under submission. If you use SLiMEnrich in your research, please cite:

**Idrees S, Pérez-Bercoff Å and Edwards RJ (2016).** Predicting molecular mimicry in viruses using computational methods [version 1; not peer reviewed]. **_F1000Research_ 5:2599** (poster) (doi: [10.7490/f1000research.1113345.1][3])

<!-- External Links -->

[1]: http://shiny.slimsuite.unsw.edu.au/SLiMEnrich/
[2]: https://edwardslab.blogspot.com.au/p/contact.html
[3]: http://dx.doi.org/10.7490/f1000research.1113345.1
[4]: http://elm.eu.org/
