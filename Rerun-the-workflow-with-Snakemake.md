* Input files: 
1. "input/Open-old.csv" : The raw output tsv for the papers with the "open science" fields of study tag from MAG. Generated directly using a U-sql query from a 02-03-2019 snapshot of MAG on Azure. 
1. "input/Reproduce-old.csv": The raw output tsv for the papers with the "reproducibility" fields of study tag from MAG. Generated directly using a U-sql query from a 02-03-2019 snapshot of MAG on Azure. 
1. "input/OpenSci3Journal.csv": The journal matched csv for all "open science" and "reproducibility" papers after data transformation and gender detection. Compared with the inter-mediate output "OpenSci3.csv", it has additional columns that maps papers to standardized Web of Science journal names as well as WoS ids.
1.  "input/Lancet Dictionaries.csv": Custom dictionaries for sentiment analysis (Jorge please add explanations here).

* Output files: 
1. "figures/openScience.pdf", "figures/reproducibility.pdf": Network visualizations using Gephi. The networks are built after data transformation and cleaning. Used in Figure 1 of the paper.
1. "output/OpenSci3.csv", "output/OpenSci3Discipline.csv": Inter-mediate output data tables used in the paper for analysis. OpenSci3 is the result after data transformation and cleaning. OpenSci3Discipline includes additional columns that maps papers/journals to corresponding disciplines according to the UCSD map of science.
https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0039464
1. "figures/SinglePie.pdf", "figures/MultiPie.pdf": Pie charts "Gender representation in high-status author positions" in Figure 2.
1. "figures/TeamSizeHist_fem.pdf", "figures/PredictedProbs_multiauthor_spline2.pdf": Team size and women’s representation in high-status positions (Figure 3), Estimated regression effects of team size and year of publication on women’s representation in high-status positions (Figure 4).
1. "figures/ProSocialHist.pdf": Distribution of communal and pro-social word density of abstracts in the Open Science and Reproducibility literatures (Figure 5).

***

Once you are inside the Binder [![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/iuni-cadre/ReproducibilityDemo.git/d4e0c4e738e054ea24a5ce21fab12dffe1acef70?urlpath=lab/tree/code-data/genderAnalysis.ipynb) environment, start a new terminal. Then run the following commands:

```
cd code-data
snakemake -F
snakemake --forceall --dag | dot -Tpng > workflow.png
```
You can delete output files like "OpenSci3.csv" and reproduce them, including the following DAG "workflow.png".

![](https://github.com/iuni-cadre/ReproducibilityDemo/blob/master/code-data/workflow.png)