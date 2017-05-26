# How SLiMEnrich works?

A more elaborated workflow of the App is shown in Fig 1.
![Schema](https://raw.githubusercontent.com/slimsuite/SLiMEnrich/940f089136c3195b8b972619d0608d636bdcb276/doc/images/schema.png)


_Fig 1. A schematic representation of the main pipeline. Protein sequences of the motif containing proteins (mProteins) in PPI data were used to predict Eukaryotic Linear Motifs (ELMs) through SLiMProb tool. ELM binding domains (EBDs) and ELM Occurances (ELMOcc) were retrieved from the ELM database (ELMdb). Domains and their respective domain containing proteins (dProteins) were parsed using SLiMBench tool.  Proteins were mapped to ELMs and domains which were then mapped to their respective dProteins. This represents the overall pool of the Domain-Motif Interactions (potential DMIs). Potential DMIs were then mapped to PPI data to find DMIs captured by PPI dataset. PPI data is then randomized 1000x and mapped to potential DMIs to see if any DMIs are randomly associated and how enriched is a particular PPI dataset for DMI predictions. Results are generated in the form of a histogram showing observed value and P-value of the data. Moreover, Predicted DMIs are used to generate summary statistics and an interactive DMI network._
