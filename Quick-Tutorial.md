## Data Retrieval
### PPIs:
PPI data of the Adenoviridae family was downloaded from PHISTO database [http://www.phisto.org/] (Fig 1).

![PHISTO](https://github.com/slimsuite/SLiMEnrich/blob/master/doc/screenshots/phisto.png?raw=true)
_**Fig 1. Adenoviridae data download from PHISTO database.**_

### SLiMProb Analysis:
SLiMProb was run on viral mProteins using disorder masking feature. mProtein sequences and motif instances file [retrieved from: http://elm.eu.org/downloads.html#instances] were provided to SLiMProb and following command was run.

_**`python slimprob.py motifs=motifs.txt dismask=T seqin=proteins.fas walltime=0 maxsize=0`**_

SLiMProb generated slimprob.occ.csv file which was used as input for the SLiMEnrich.

### Domain file:
List of Domains and their respective proteins was parsed using SeqSuite module of the SLiMSuite with command:
_**`SeqSuite prog=uniprot `**_

### Motif-Domain file:
Motif-Domain file was retrieved from ELM database (http://elm.eu.org/index.html).

## Analysis
### Step 1:

Upload Adenoviridae PPIs and SLiM prediction file and press run to start the app (Fig 2).

![runApp](https://github.com/slimsuite/SLiMEnrich/blob/master/doc/screenshots/run.png?raw=true)

_**Fig 2. File uploads  A) Upload PPI and SLiMs file.**_


