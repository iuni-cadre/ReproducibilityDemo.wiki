1. genderDetect.R
* Input files: "newdataCombined.csv"
* Output files: "output/OpenSci3.csv", "figures/SinglePie.pdf", "figures/MultiPie.pdf"

2. journalDisciplineMatch
* Input files: "output/OpenSci3.csv", "input/OpenSci3Journal.csv"
* Output files: "output/OpenSci3Discipline.csv"

3. genderAnalysis.R
* Input files: "output/OpenSci3Discipline.csv"
* Output files: "figures/TimeHist.pdf"(Figure S1), "figures/TeamSizeHist.pdf"(Figure S1), "figures/TeamSizeHist_fem.pdf", "figures/TimeTrends_fem.pdf"(not used in paper), "figures/PredictedProbs_multiauthor_spline2.pdf", "figures/FoS_appearances.pdf"(not used in paper), "figures/spline_estimates.pdf"(not used in paper), "figures/PredictedProbs_multiauthor_spline2_FOS.pdf" (not used in paper) 

Note: needs clean up for unused outputs
***

Once you are inside the Jupyter Lab environment. Navigate to the code-data folder and open the "genderDetect.ipynb" notebook.

The first 3 cells of the notebook read papers from "newdataCombined.csv" within the 2010-2017 range. Then we we use "Year2" for birth year estimate, i.e. assuming authors are in the age range [35-55] when they publish. 

Next 2 cells break the author list into names and further into name parts for gender detection. We use the [gender package]( https://github.com/ropensci/gender) in R (Lincoln Mullen (2015)) to predict the probability of each name part (in reversed order, i.e. last name first) being female. We exclude parts representing initials. Authors with probability over 0.5 are labeled “female” and those with probability below 0.5 are labeled “male”.  Authors with no usable name parts are labeled “unknown”.  

The gender labeled data is then aggregated back to paper level according to author orders and reorganized as "output/OpenSci3.csv" for further statistical analysis. We also group the paper level data into categories in preparation for plotting. The last 4 cells reorganize the data and uses [ggplot2](https://ggplot2.tidyverse.org/) to generate pie charts in Figure 2 of the paper.
![Open Science](https://github.com/iuni-cadre/ReproducibilityDemo/blob/master/code-data/figures/MultiPie_Page_1.png)
![Reproducibility](https://github.com/iuni-cadre/ReproducibilityDemo/blob/master/code-data/figures/MultiPie_Page_2.png)

The "journalDisciplineMatch.ipynb" notebook will read from "output/OpenSci3.csv" and "input/OpenSci3Journal.csv". It maps papers/journals to corresponding disciplines according to the UCSD map of science which is used for downstream discipline specific analysis.
https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0039464

The "genderAnalysis.ipynb" notebook reads from "output/OpenSci3Discipline.csv" and conduct in-depth statistical analysis based on gender labels. In particular, association between team size and high-status female authorship are analyzed and multiple histogram is generated, including Figure S1 which appeared in the supplemental information of the paper. This series of analyses concludes with Figure 3 "TeamSizeHist_fem.pdf".
![Open Science](https://github.com/iuni-cadre/ReproducibilityDemo/blob/master/code-data/figures/TeamSizeHist_fem.png)

We then studied women's participation over time in "Open Science" and "Reproducibility". Again, several figures are produced, including another panel of Figure S1 in the supplemental information of the paper. This series of analyses concludes with Figure 4 "PredictedProbs_multiauthor_spline2.pdf". To quantify the time trends, multiple statistical models are employed to verify our findings, including discipline specific analysis. Please refer to the METHODS section of the paper for more details.
![Open Science](https://github.com/iuni-cadre/ReproducibilityDemo/blob/master/code-data/figures/PredictedProbs_multiauthor_spline2.png)