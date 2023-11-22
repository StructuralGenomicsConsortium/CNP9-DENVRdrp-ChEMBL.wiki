#### Current status

This project has reached **step 4** in the [AViDD hit confirmation cascade](https://openlabnotebooks.org/avidd-filters-compound-filtering-sop-for-hit-to-lead/). 

In the [ongoing work section](https://github.com/StructuralGenomicsConsortium/CNP9-DENVRdrp-ChEMBL/wiki/The-Story-So-Far#ongoing-work) results pending are listed.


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

Kinetic solubility measurements identified five compounds with poor solubility as determined by the AViDD hit confirmation cascade (good kinetic solubility = 10×IC<sub>50</sub>): RA-1904, RA-1933, RA-1941, RA-1952, and RA-1954. Aggregation studies using [dynamic light scattering techniques] showed one compound with high % aggregation at 50 µM (RA-1933).

An orthogonal antiviral assay (using [Huh7] cells) was utilized to again determine the whole cell effect of the compounds. RA-1895, RA-1904, and RA1952 showed a very unfavorable IC<sub>50</sub>; RA-1936 and RA-1941 have not been evaluated in the assay.

Further studies on the Huh7 cells showed all the tested compounds displayed poor CC<sub>50</sub> values, indicating possible toxicity issues. A gelbased assay (using similar conditions as described [here](https://doi.org/10.3390/v11040326) showed that with the exception of RA-1895, RA-1904, and RA-1914, all compounds were able to block DENV Rdrp function. Unfortunately, they also showed effect on human mitochondrial RNA production, further adding to the picture that these compounds may not be suitable to explore due to toxicity. 

The data from the additional assays are outlined below:

<p align="left">
<img width="900" height="270" src="https://github.com/StructuralGenomicsConsortium/CNP9-DENVRdrp-ChEMBL/assets/135242493/47428f7b-4c7d-42e4-a400-6561ccb50b4b">
</p>   


### Additional tests and filters

An expansion was done focusing on compounds around RA-1914 (10 analogues) and RA-1926 (5 analogues) along with 5 additional compounds from the SMACC library (three from the original screen above: RA-1925, RA-1926, RA-1947). Of these, 12 compounds showed an IC<sub>50</sub> of >100 µM. Of the remaining 8 compounds one displayed assay interference, and the three from the previous tests had been excluded due to poor toxicity profiles. 

This left four compounds that were submitted to the [STOPLIGHT](https://stoplight.mml.unc.edu/) calculator and checked in an online [PAINs remover program](https://www.cbligand.org/PAINS/login.php); these filters showed the remaining four compounds are likely false positives due to their reactive nature. The results are summarized below.

<p align="left">
  <img width="700" height="180" src="https://github.com/StructuralGenomicsConsortium/CNP9-DENVRdrp-ChEMBL/assets/135242493/93e432ca-3eea-4ab0-913a-301e029a88d6">
</p>



<p align="left">
<img width="480" height="300" src="https://github.com/StructuralGenomicsConsortium/CNP9-DENVRdrp-ChEMBL/assets/135242493/3f68020d-e153-4097-bd71-60aa47834b55">
</p>   



## Phenotypic screen analysis

The 74 compounds submitted in the phenotypic assay for analysis were filtered through the [STOPLIGHT](https://stoplight.mml.unc.edu/) calculator and checked in an online [PAINs remover program](https://www.cbligand.org/PAINS/login.php):  

* In the PAINs remover, 48 compounds passed the filter and 26 were identified as likely false positives.
* STOPLIGHT showed 68 compounds as yellow (may be unwise to progress) and only six compounds as green (likely no issues). 

From these results all likely false positives were removed from the data. Three reference compounds had been included in the screen - [EIDD-2749](https://doi.org/10.1126/science.abj5508) (RA-1350) an Rdrp inhibitor with some reported activity on DENV, [NITD-688](https://doi.org/10.1126/scitranslmed.abb2181) (RA-1551) a DENV pan-serotype inhibitor, and [sinefugin](https://pubchem.ncbi.nlm.nih.gov/compound/Sinefungin) (RA-1794) which showed no activity in the pehnotypic assay.

Compounds which showed poor or no effect in the phenotypic [NanoGlo luciferase assay] of DENV2 and DENV4 were removed, this left 24 compounds showed good activity at 10 µM and 11 compounds with activity at 1 µM (n.b. low value = good activity; high value = low activity). Three reference compounds were added to the original screen:



<p align="left">
<img width="450" height="480" src="https://github.com/StructuralGenomicsConsortium/CNP9-DENVRdrp-ChEMBL/assets/135242493/e16fbe71-766a-4a4c-ad6f-aa78cda2e1b1">
</p>   

From this data two clusters of compounds were identified as possible starting points for further development:

<p align="left">
<img width="880" height="480" src="https://github.com/StructuralGenomicsConsortium/CNP9-DENVRdrp-ChEMBL/assets/135242493/dd4e551c-296b-414d-bc29-3a9b9b7ac0e1">
</p>   



### Ongoing work

* RA-1936 and RA-1941 have been submitted for antiviral testing on a whole cell assay.  

* Return to the phenotypic development as [outlined above](https://github.com/StructuralGenomicsConsortium/CNP9-DENVRdrp-ChEMBL/wiki/The-Story-So-Far#phenotypic-screen-analysis)

