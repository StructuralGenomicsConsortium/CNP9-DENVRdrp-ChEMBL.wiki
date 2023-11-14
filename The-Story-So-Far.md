#### Current status

This project has reached **step 4** in the [AViDD hit confirmation cascade](https://openlabnotebooks.org/avidd-filters-compound-filtering-sop-for-hit-to-lead/). 


***

## Library selection and initial screening efforts

![image](https://github.com/StructuralGenomicsConsortium/CNP9-DENVRdrp-ChEMBL/assets/135242493/38c026aa-ca74-45e0-9106-ba1c97e9a6df)

### SMACC Library

For this series we used the [Small Molecule Antiviral Compound Collection](https://smacc.mml.unc.edu/) (SMACC) library which is mined from the [ChEMBL database](https://www.ebi.ac.uk/chembl/). The SMACC library is a focused library that contains about 32,500 entries from the 2.4 million ChEMBL database, and the compounds have been specifically selected because they interact with viral targets. The SMACC library, and the conditions used to establish it, is described in a recent [publication](https://doi.org/10.1016/j.antiviral.2023.105620) by Martin et al.


From the SMACC library, compounds active against Flaviviruses were selected, generating a focused library of approximately 2,000 compounds. This curated library was further diluted by the following criteria:  

* Selectivity for DENV over other Flaviviruses
* Proper assay annotation in the original data
* The [STOPLIGHT](https://stoplight.mml.unc.edu/) calculator
* Chemical clustering (selecting only one representative compound from each cluster)
* Additional manual inspection
* Commercial availability and cost

This generated a list of 73 compounds that were purchased and tested.  


  
### Phenotypic screening

The selected compounds were screened in DENV2 and DENV4 [phenotypic assays] resulting in 10 compounds that displayed activity at 1 µL, and 50 compounds that showed activity at 10 µL. Further the library of 73 compounds was screened in a DENV2 Rdrp [picogreen assay] to determine %-inhibition. The 30 most promising compounds from these screens were selected and the IC<sub>50</sub> was determined in the DENV Rdrp picogreen assay. 




## Results and evaluation

These 12 compounds showed the most promising DENV Rdrp IC<sub>50</sub> and were evaluated further:
<p align="left">
  <img width="840" height="560" src="https://github.com/StructuralGenomicsConsortium/CNP9-DENVRdrp-ChEMBL/assets/135242493/a5203b4d-f422-4bbe-a899-9871cd294513">
</p>


The table below summarizes the data collected in the initial assays. Notable compounds are RA-1904, RA-1936, and RA-1941 that fail to stop viral replication in the phenotypic whole cell assay (nLuc) but exhibit good inhibition of DENV2 Rdrp in the picogreen assay.

<p align="left">
<img width="630" height="280" src="https://github.com/StructuralGenomicsConsortium/CNP9-DENVRdrp-ChEMBL/assets/135242493/317d424d-f2a3-4f41-ad06-28e8e96de506">
</p>


### Additional tests and filters




