# How SLiMEnrich works
## Input data mapping

SLiMEnrich starts by mapping the `mProtein` in the PPI file to the `AccNum` of the SLiMs file (slimprob.occ.csv). Then maps `Motif` in the SLiMs file to the `ELMIdentifier` in the Motif-Domain file. `InteractionDomainId` in the Motif-domain file is then mapped to the `pfam` column of domain file. This represents all possible combinations of mProteins and dProteins via SliMs. The `mProtein and dProtein` pair in the PPI file is then mapped to the `mProtein and dProtein` of the potential DMIs giving the predicted DMI dataset (Fig 1).


![Inputdatamapping](https://github.com/slimsuite/SLiMEnrich/blob/f6e4d09b8ad7714cb7ab503784d9fd99315474d3/doc/screenshots/Inputdatamapping.png)


Fig 1. An overview of input data mapping

### SLiMEnrich schema
A basic and simplified workflow of SLiMEnrich is shown in Fig 2.

![Workflow](https://github.com/slimsuite/SLiMEnrich/blob/master/doc/images/workflow.png?raw=true)

Fig 2. A schematic representation of the main pipeline. Black represents the data sources, red arrows points the input files required for SLiMEnrich, green illustrates the working of the App and blue represents the outputs.

