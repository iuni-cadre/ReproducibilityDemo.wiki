* Input files: 
1. "input/Open-old.csv" : The raw output table for the papers with the "open science" fields of study tag from MAG. Generated directly using a U-sql query from a 02-03-2019 snapshot of MAG on Azure. 
1. "input/Reproduce-old.csv": The raw output table for the papers with the "reproducibility" fields of study tag from MAG. Generated directly using a U-sql query from a 02-03-2019 snapshot of MAG on Azure. 
1. "input/OpenSci3Journal.csv":
1.  "input/Lancet Dictionaries.csv"

* Output files: "figures/openScience.pdf", "figures/reproducibility.pdf", "output/OpenSci3.csv", "output/OpenSci3Discipline.csv", "figures/SinglePie.pdf", "figures/MultiPie.pdf", "figures/TimeHist.pdf", "figures/TeamSizeHist.pdf", "figures/TeamSizeHist_fem.pdf", "figures/TimeTrends_fem.pdf", "figures/PredictedProbs_multiauthor_spline2.pdf", "figures/PredictedProbs_multiauthor_spline2_FOS.pdf", "figures/ProSocialHist.pdf"

***

Once you are inside the Binder [![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/iuni-cadre/ReproducibilityDemo.git/d4e0c4e738e054ea24a5ce21fab12dffe1acef70?urlpath=lab/tree/code-data/genderAnalysis.ipynb) environment, start a new terminal. Then run the following commands:

```
cd code-data
snakemake -F
snakemake --forceall --dag | dot -Tpng > workflow.png
```
You can delete output files like "OpenSci3.csv" and reproduce them, including the following DAG "workflow.png".

![](https://github.com/iuni-cadre/ReproducibilityDemo/blob/master/code-data/workflow.png)