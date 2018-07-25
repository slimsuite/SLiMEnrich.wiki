# SLiMEnrich Domain-Motif Interaction Prediction Strategies

![DMI Strategies](figures/dmistrategies.png)

SLiMEnrich uses known DMI from the [ELM database](http://elm.eu.org/) to identify known DMIs or predict DMIs within the supplied PPI data. In this example, Motif A is known to interact with Domain B. Motif A has two known occurrences in the data (green circles) and two predicted occurrences (red circles). Domain B is present in four proteins (squares). ELM has two annotated interactions between proteins with Motif A and proteins with Domain B (blue). In the simplest and purest strategy, only known ELM interactions are used to assess enrichment (right panel, top left box). For small PPI datasets it might be necessary to increase the number of predicted DMI. This can be done in two ways. Top row: known motif occurrences (green circles) can be connected to all proteins known to interact with that motif class (blue squares, top centre), or connected to all proteins containing a domain that interacts with that motif class (all squares, top right). Bottom row: to increase the number of DMI further, known ELM occurrences can be replaced with SLiM predictions (all circles).


