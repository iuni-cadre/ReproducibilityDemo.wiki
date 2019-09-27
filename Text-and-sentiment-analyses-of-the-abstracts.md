1. computeSentiment.R
* Input files: "output/OpenSci3Discipline.csv", "input/Lancet Dictionaries.csv"
* Output files: "output/abstracts_scored_custom.csv", "abstracts_scored.csv"

2. textAnalysis.R
* Input files: "output/abstracts_scored_custom.csv", "abstracts_scored.csv", "input/Lancet Dictionaries.csv"
* Output files: "figures/ProSocialHist.pdf"
***
(Jorge please add more explanation here). 

Once you are inside the Jupyter Lab environment, navigate to the code-data folder. The "computeSentiment.ipynb" notebook will read from "OpenSci3Discipline.csv" and conduct some preliminary sentiment analysis, based on standard as well as custom dictionaries that we have created. It will also extract relevant text/sentiment features for downstream text analysis.

The "textAnalysis.ipynb" notebook will first read from the extracted text/sentiment features ("abstracts_scored.csv") and filter based on language of the abstract. More in-depth semantic analysis are then conducted based on gender, team size and so on.

Starting from cell 9, we read from the extracted text/sentiment features based on our custom "pro-social motives construct score". Based on the score, we compare how papers from "open science" and "reproducibility" differ in terms of their word usage in abstracts (Figure 5).   

![](https://github.com/iuni-cadre/ReproducibilityDemo/blob/master/code-data/figures/proSocial.png)