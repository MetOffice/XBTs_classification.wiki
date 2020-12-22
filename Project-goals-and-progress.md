## Project goals 
This section lists the main intended outcomes of the project
* understand the contents of the XBT profile dataset
* understand the distribution of missing data
* reproduce previous work on deterministic and machine-learning based algorithms
  * paper: intelligent metadata algorithm https://journals.ametsoc.org/doi/full/10.1175/JTECH-D-17-0129.1
  * initial XBT ML paper https://journals.ametsoc.org/doi/pdf/10.1175/JTECH-D-18-0012.1
* extend and enhance these with further ML techniques
* evaluate which techniques work best
* produce a classification dataset is a suitable format for feeding in to the ocean temperature dataset.
* produce a library so that classification can be reproduced by rerunning the algorithms when new profiles are added to the XBT dataset.
* Share experience on software engineering and reproducible research in the context of Data Science and machine learning through blog posts and a paper.

## Project progress overview.

General development progress can be monitored through the issues in each milestone in the [list of milestones](../milestones).

This section provides a easier to follow narrative the main developments in the project through the code, results and analysis presented in these [Jupyter notebooks](../blob/master/notebooks) (which should be viewed in order to follow project development):

* [Data Exploration](../blob/master/dataexploration/xbt_data_exploration.ipynb)
* Reproducing previous work
  * [iMeta reproduction](../blob/master/notebooks/imeta_demo.ipynb)
  * [Previous ML work reproduction](../blob/master/notebooks/first_ml_paper.ipynb)
* [extending iMeta - Decision Trees](../blob/master/notebooks/imeta_ml_tree.ipynb)
* alternative input feature sets
  * [lat/lon instead of country](https://github.com/MetOffice/XBTs_classification/blob/master/notebooks/imeta_ml_tree_LatLon.ipynb)
  * [max depth and year only](../blob/master/notebooks/imeta_ml_tree_depthYear.ipynb)
  * [country and lat/lon, as well as max depth and year](../blob/master/notebooks/imeta_ml_tree_countryAndLatLon.ipynb)
* alternative algorithms
  * [Neural Network (MLP)](../blob/master/notebooks/first_ml_paper.ipynb) (same as previously listed under extending previous work)
  * [random forest](../blob/master/notebooks/imeta_ml_randomForest_countryLatLon.ipynb)
  * [nearest neighbour](../blob/master/notebooks/imeta_ml_nearest_neighbour.ipynb)
  * other algorithms were tried for completeness (e.g. logistic regression), but did not produce significant results, and so have not been included in the main project narrative, but are available to be examined in the [classification folder](../tree/master/classification). 
* evaluating results:
  * [cross-validation](../blob/master/notebooks/imeta_ml_tree_cross_validate.ipynb)
  * [hyperparameter tuning](../blob/master/notebooks/imeta_ml_tree_cvhpt.ipynb)
  * [comparing results for different classifier/input combinations](../blob/master/notebooks/xbt_classification_results.ipynb)
  * [split sensitivity analysis](../blob/master/notebooks/ml_tree_split_sensitivity_analysis.ipynb) Notebook demonstrating the effect on recall on using different scikit-learn fold algorithm to split data for cross-validation.


## Underlying code
There are also some underlying modules which further describe what has been done
* [preprocessing data](../blob/master/extract_years.py) Code for producing per-year CSV files from raw data from original sources e.g. WOD
* [dataset module](../blob/master/xbt/dataset.py) Module for loading and selecting XBT data for use in classification.
* [classification experiment framework](..//blob/master/xbt/classification.py) Module containing classes for running different sorts of classification experiments.
* [launch experiments module](../blob/master/xbt/experiment.py) Module for launching different sorts of experiments, using classes in the classification framework, from the command line.
  * [notebook demonstrating use of the experiment class](../blob/master/notebooks/batch_script_demo.ipynb)

## Platform specific
* AzureML - The Microsoft Azure machine learning platform:
  * [AzureML code](../blob/master/xbt/azureml.py) all underlying code that is specific to the AzureML platform.
  * [AzureML notebooks](../blob/master/notebooks/azureml/) - notebooks designed to run on AzureML and demonstrating possible ways of using the platform can be found in this directory
* [Spice/Slurm batch processing](../blob/master/slurm/) - scripts for running batch processing on the Met Office Spice cluster (which uses the SLURM scheduler) can be found in this directory