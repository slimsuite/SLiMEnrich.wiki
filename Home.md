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

![Schema](https://github.com/slimsuite/SLiMEnrich/blob/master/doc/images/flowchart_new.png)

**Fig 1. A schematic representation of the main pipeline.** PPI data is provided by the user as a set of pairwise putative motif-containing proteins (`mProteins`) and their domain-containing interaction partners (`dProteins`). A second file provides predictions of motifs (`ELMs`) within the `mProtein` sequences, which can be performed with [SLiMProb](http://rest.slimsuite.unsw.edu.au/slimprob). Pfam `Domains` were extracted from `Uniprot` for the `dProteins`. ELM-binding domains (`EBDs`) were retrieved from the ELM database (`ELMdb`). Motif predictions and `EBDs` are then used to establish all possible `mProtein`-`ELM`-`Domain`-`dProtein` links, which represents the overall pool of possible Domain-Motif Interactions (potential DMIs). Potential DMIs were then mapped to PPI data to find the `Predicted DMIs` captured by PPI dataset. PPI data is then randomised (shuffled) 1000 times and re-mapped to potential DMIs to determine the background distribution of predicted DMIs in the case of random association. This distribution is compared to the real PPI data to determine its enrichment for DMI predictions. Results are generated in the form of a histogram showing observed value and P-value of the data. In addition, predicted DMIs are used to generate summary statistics and an interactive DMI network.

## Citing SLiMEnrich

The SLiMEnrich paper is currently under submission. If you use SLiMEnrich in your research, please cite:

**Idrees S, Pérez-Bercoff Å and Edwards RJ (2016).** Predicting molecular mimicry in viruses using computational methods [version 1; not peer reviewed]. **_F1000Research_ 5:2599** (poster) (doi: [10.7490/f1000research.1113345.1][3])

<!-- External Links -->

[1]: http://shiny.slimsuite.unsw.edu.au/SLiMEnrich/
[2]: https://edwardslab.blogspot.com.au/p/contact.html
[3]: http://dx.doi.org/10.7490/f1000research.1113345.1
