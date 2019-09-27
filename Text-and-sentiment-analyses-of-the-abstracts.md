1. computeSentiment.R
* Input files: "output/OpenSci3Discipline.csv", "input/Lancet Dictionaries.csv"
* Output files: "output/abstracts_scored_custom.csv", "abstracts_scored.csv"

2. textAnalysis.R
* Input files: "output/abstracts_scored_custom.csv", "abstracts_scored.csv", "input/Lancet Dictionaries.csv"
* Output files: "figures/ProSocialHist.pdf"
***

Once you are inside the Jupyter Lab environment, navigate to the code-data folder. The "computeSentiment.ipynb" notebook will read from "OpenSci3Discipline.csv" and create multiple sentiment analysis figures, based on standard as well as custom dictionaries that we have created (Jorge please correct me if wrong). It will also extract relevant NLP statistics for downstream text analysis.

The "computeSentiment.ipynb" notebook will read from 

![](https://github.com/iuni-cadre/ReproducibilityDemo/blob/master/code-data/MultiPie.png)