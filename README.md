# Synthetic vocal identity signals with paRsynth

This repository holds code for a paper on creating synthetic vocal identity signals by sonifying character strings with the `paRsynth` and `soundgen` packages. We verified that our package worked as expected by using a computational pipeline to detect the social level at which we had originally encoded more identity information (the group or individual level). The repository holds scripts and functions as well results from our simulation experiments. 

[![DOI](https://zenodo.org/badge/github/1050664248.svg)](https://doi.org/10.5281/zenodo.25510515)

To cite this repository, please cite both the repository (click the button to Cite this repository in the About section), as well as the associated paper:
<br />

Coppinger, B. A., Eckhardt, S. G., Cross, A.<sup>†</sup>, Samman, R.<sup>†</sup>, Juárez, G. A.<sup>†</sup>, Ferdinand, V.\*, & Smith-Vidaurre, G\*. (2026). Sonification of character strings into synthetic vocal identity signals

†equal contributions, \*co-senior authors
<br />

Below we describe the code, figure, and data directory structures and file contents on the main branch, then our code review process.

The **`code`** directory holds the sub-directories and scripts described below. Across each of these files, we make scripts available as RMarkdown files that can be used to reproduce our results. We also make the knitted HTML reports associated with most RMarkdown documents available. These knitted reports document the results produced by this code on our local machines that were used to write the associated paper.

`./example_datasets`:

  1. `Generate_Example_Datasets.Rmd`: We created two datasets of synthetic vocal identity signals that contain more group membership information ("group-specific" dataset) or more individual identity information ("individually distinctive" dataset). During manuscript preparation, we saved the audio files and metadata spreadsheet produced on Grace's computer in a shared Google Drive folder for internal collaboration and code reviewing purposes.
  
  2. `Example_Spectrograms.Rmd`: Here we generated spectrogram image files that were used for preliminary visual inspection, as well as spectrograms that we used in call catalogues for main figures of the associated paper. Image files of spectrograms produced on Grace's computer for visual checks were saved during manuscript preparation in a shared Google Drive folder for internal collaboration purposes. This script also contains code to create spectrograms for main figures in the paper. For these spectrograms, we used `seewave::ggspectro()`, then we used `imagemagick` to resize image files and add colored borders for publication-quality figures.
  
  3. `Conceptual_Figure.Rmd`: This script contains code to build individual components of a conceptual figure highlighting the pipeline used to generate synthetic vocal identity signals through sonification of character strings with the `paRsynth` and `soundgen` packages.
  
  4. `Example_Datasets_Similarity_Calculations.Rmd`: Here we performed spectrographic cross-correlation (SPCC) to calculate acoustic similarity across all audio files in both example datasets generated above. We also calculated the distance amongst all character strings using the Levenshtein edit distance. We then carried out multidimensional scaling (MDS) on the SPCC matrix (after converting this to distance measurements) and the edit distance matrix to convert all distance measurements to features. The SPCC and edit distance matrices and the MDS coordinates produced on Grace's computer were also saved on the shared Google Drive folder to avoid having to rerun this computationally intensive code over and over during internal collaboration. Whenever the vocal identity signal datasets are changed in `Generate_Example_Datasets.Rmd`, this script should be run again.
  
  5. `Example_Main_AcousticSpacePlots.Rmd`: We used the multidimensional scaling coordinates across the example call datasets and distance measurement methods to build low-dimensional acoustic space plots for main manuscript figures. These acoustic space plots were focused on SPCC and edit distance acoustic spaces (a universal space per method), and we drew convex hull polgyons around sets of calls by the  social level that had the most identity information encoded. For instance, the main figure for the group-specific dataset included a catalogue of spectrograms, a panel of the edit distance acoustic space and a panel of SPCC acoustic space, both with group-level polygons.
  
  6. `Example_Supplementary_AcousticSpacePlots.Rmd`: In this script we built acoustic space plots for supplementary figures to show the two example vocalization datasets with polygons drawn at both social levels, as well as using both distance methods to analyze the character string and audio representations of the vocalizations. These plots include the full datasets of vocalizations and also represent a universal acoustic space. This is the same universal space represented in the acoustic space plots generated in `Example_Main_AcousticSpacePlots.Rmd`.
  
`./simulation_experiments`:
  
  1. `Simulation_Experiments.Rmd`: We carried out simulation experiments to address how well the original identiy information encoded at two social levels can be detected using computational pipelines that rely on distance measurements with SPCC (audio) and the edit distance (character strings). We then used multidimensional scaling features generated per distance method to cluster calls back to their original classes at each social level. These experiments were performed over different information encoding treatments at the group and individual levels and signaling environment densities (numbers of groups and individuals in the simulated signaling environment).
  
  2. `Simulation_Experiments_HPCC.Rmd`: After code review, we updated the `Simulation_Experiments.Rmd` script to run 1000 iterations per treatment on Michigan State University's High Performance Computing Center (HPCC). Specifically, this code contains changes to pathing structures and file naming conventions. We ran 10 batches, each containing 100 iterations of every combination of information encoding treatment and signaling environment density. The code creating the audio files and performing the analysis pipeline has not changed.
  
  3. `Simulation_Experiments_HPCC_additional.Rmd`: Some specific treatment combinations from batches run on the HPCC with the `Simulation_Experiments_HPCC.Rmd` code needed to be rerun because they failed to complete in the requested timeframe or with the requested memory during initial submissions. This version of the code to run simulation experiments on the HPCC allows for running specific, targeted treatment combinations through specification of 1 number of classes options and 1 group/individual information option. This required an update to how group and individual information proportions were calculated, allowing for each proportion to be calculated in a single treatment, instead of across treatments, as the original code did. The code creating the audio files and performing the analysis pipeline has not changed.
  
  4. `AccuracyPlots_EffectSize.Rmd`: We plotted the accuracy results from simulation experiments and calculated effect sizes for statistical inference about identity information detection performance. In this script we also made a figure of the accuracy value distributions and effect size results.

  5. `AccuracyPlots_EffectSize_HPCC.Rmd`: We updated the `AccuracyPlots_EffectSize.Rmd` script to integrate the data files produced from the `Simulation_Experiments_HPCC.Rmd` and`Simulation_Experiments_HPCC_additional.Rmd` run on the HPCC. Updates occurred after code review of the initial script. We made changes to how data files were read into the script, to account for the new batch naming conventions, and applied various checks to ensure that all iterations had the correct conditions and treatment combinations. This code removes any duplicated files or files with errors. Additionally, this script contains code to create a figure of density plots of accuracy values for only class sizes of 2 and 8, and only 100 iterations per treatment combination for these conditions, which is used as Fig 6. in the manuscript. 
  
The `./functions` directory holds:

1. `accuracy_score.R`: This is a function written to calculate the accuracy of predicting true class labels using k-means clustering. The function uses bipartite matching between original class labels and cluster labels to calculate all possible accuracy values for a given clustering solution.

The **`simulation_results`** directory contains lightweight spreadsheets of accuracy values computed at the individual and group levels using spectrographic cross-correlation or the edit distance. Each spreadsheet in .csv format holds accuracy results computed across iterations for each treatment combination. The file name of each spreadsheet indicates the unique treatment combination (the number of classes and the amount of group information) and the batch in which results were generated in on the supercomputer. Each row of the spreadsheet contains results from 1 iteration. These spreadsheets can be used as input in the script `./code/simulation_experiments/AccuracyPlots_EffectSize.Rmd`. Each spreadsheet contains the following columns and information:

- `n_groups, n_individuals, n_calls_per_level`: The number of simulated groups, individuals within groups, and synthetic vocalizations used at each level (group or individual). Together, these parameters represent the number of classes that was manipulated to simulate less or more crowded signaling environments. These manipulations were symmetric across social levels.

- `group_information`: The number of characters allocated to group membership information in each character string.

- `individual_information`: The number of characters allocated to group membership information in each character string.

- `iteration`: A unique numeric identifier for the iteration of each experimental treatment combination per run batch.

- `group_information_proportion`: The proportion of characters allocated to group membership information relative to the length of the identity information encoding section within each character string.

- `individual_information_proportion`: The proportion of characters allocated to individual identity information relative to the length of the identity information encoding section within each character string.

- `accuracy_SPCC_group`: The group-level accuracy value obtained using spectrographic cross-correlation (SPCC) (analysis of audio files). This value represents the maximum accuracy computed at the group level using bipartite matching.

- `accuracy_edit_group`:The group-level accuracy value obtained using the edit distance (analysis of character strings). This value represents the maximum accuracy computed at the group level using bipartite matching. 

- `accuracy_mean_SPCC_individual`: The individual-level accuracy value obtained using SPCC (analysis of audio files). This value was obtained by computing the maximum accuracy at the individual level within groups through bipartite matching, then taking the mean of these accuracy values across groups. 

- `accuracy_mean_edit_individual`: The individual-level accuracy value obtained using the edit distance (analysis of character strings). This value was obtained by computing the maximum accuracy at the individual level within groups through bipartite matching, then taking the mean of these accuracy values across groups. 

- `notes`: This column contains notes from different steps of the computational pipeline used to compute accuracy for each treatment combination. These notes were intended to capture information on how SPCC and edit distance matrices were modified prior to clustering analyses. Notes from different steps were separated using a semi-colon. Treatment combinations that did not have any modifications to SPCC or edit distance matrices should contain the pattern `; ;`.

Our code review process was completed using an internal version of a repository for this paper. We performed code review on a separate branch that held copies of scripts that underwent two rounds of code review: one by the lead author of each script, and then a second round by another member of the co-authorship team. Code review was finalized prior to performing simulation experiments on the supercomputer.

In our internal (private) version of this repository, we also hold separate nested directories per figure, including supplementary figures. Each sub-directory per figure contains plots written out directly from R, vector graphics (SVG) files that we used to arrange composite figures in Inkscape, and a bash script to resize and format final image files. Anyone interested in more information about how we created our figures, or anyone with questions about our paper and code can contact the corresponding author: Grace Smith-Vidaurre (smithvid@msu.edu, gsvidaurre@gmail.com). 
