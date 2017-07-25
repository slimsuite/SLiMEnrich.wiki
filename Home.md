# SLiMEnrich
The SLiMEnrich App allows users to predict Domain-Motif Interactions (DMIs) from Protein-Protein Interaction data (PPI) and to estimate the background distribution of expected DMI by chance through a randomisation approach. A visual schematic is provided in [Fig 1](https://github.com/slimsuite/SLiMEnrich/wiki#how-slimenrich-works), below.

SLiMEnrich can be used to:
* Estimate the enrichment of SLiM-mediated DMI in a given PPI dataset.
* Generate predictions for DMI-mediated from a PPI dataset. Predictions are based on known SLiM-Domain interactions.
* Estimate the False Positive Rate of those DMI predictions.

With a bit of imagination, SLiMEnrich can be adapted to generate and assess predictions for other kinds of interactions. See docs for details or [contact us][2] if you need help.

SLiMEnrich is also available via the [SLiMEnrich RShiny Webserver][1].

## SLiMEnrich Documentation
* [Installation and Setup](https://github.com/slimsuite/SLiMEnrich/wiki/Installation-and-Setup). How to run SLiMEnrich locally.
* [Quick Tutorial](https://github.com/slimsuite/SLiMEnrich/wiki/Quick-Tutorial). Start here. Analysis walkthrough using example data.
* [SLiMEnrich Input](https://github.com/slimsuite/SLiMEnrich/wiki/Input-files-and-formats). Input data and formatting requirements.
* [Analysis and Outputs](https://github.com/slimsuite/SLiMEnrich/wiki/Analysis-and-Outputs). Explanations of SLiMEnrich outputs.

## How SLiMEnrich works

![Schema](https://raw.githubusercontent.com/slimsuite/SLiMEnrich/940f089136c3195b8b972619d0608d636bdcb276/doc/images/schema.png)

**Fig 1. A schematic representation of the main pipeline.** Protein sequences of the motif containing proteins (mProteins) in PPI data were used to predict Eukaryotic Linear Motifs (ELMs) through SLiMProb tool. ELM binding domains (EBDs) and ELM Occurances (ELMOcc) were retrieved from the ELM database (ELMdb). Domains and their respective domain containing proteins (dProteins) were parsed using SLiMBench tool.  Proteins were mapped to ELMs and domains which were then mapped to their respective dProteins. This represents the overall pool of the Domain-Motif Interactions (potential DMIs). Potential DMIs were then mapped to PPI data to find DMIs captured by PPI dataset. PPI data is then randomized 1000x and mapped to potential DMIs to see if any DMIs are randomly associated and how enriched is a particular PPI dataset for DMI predictions. Results are generated in the form of a histogram showing observed value and P-value of the data. Moreover, Predicted DMIs are used to generate summary statistics and an interactive DMI network.

## Citing SLiMEnrich

The SLiMEnrich paper is currently under submission. If you use SLiMEnrich in your research, please cite:

**Idrees S, Pérez-Bercoff Å and Edwards RJ (2016).** Predicting molecular mimicry in viruses using computational methods [version 1; not peer reviewed]. **_F1000Research_ 5:2599** (poster) (doi: [10.7490/f1000research.1113345.1][3])

<!-- External Links -->

[1]: http://shiny.slimsuite.unsw.edu.au/SLiMEnrich/
[2]: https://edwardslab.blogspot.com.au/p/contact.html
[3]: http://dx.doi.org/10.7490/f1000research.1113345.1
