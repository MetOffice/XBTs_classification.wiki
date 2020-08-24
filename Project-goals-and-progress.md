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
* Share experience on software engineering and reprodcible research in the context of Data Science and machine learning through blog posts and a paper.

## Project progress overview.

General development progress can be monitored through the issues in each milestone:
https://github.com/MetOffice/XBTs_classification/milestones

This section provides a easier to follow narrative the main developments in the project through the code, results and analysis presented in these Jupyter notebooks (which should be viewed in order):

* Data Exploration https://github.com/MetOffice/XBTs_classification/blob/master/dataexploration/xbt_data_exploration.ipynb
* iMeta reproduction - https://github.com/MetOffice/XBTs_classification/blob/master/classification/imeta_demo.ipynb
* Previous ML work reproduction https://github.com/MetOffice/XBTs_classification/blob/master/classification/first_ml_paper.ipynb
* extending iMeta - Decision Trees https://github.com/MetOffice/XBTs_classification/blob/master/classification/imeta_ml_tree.ipynb
* cross validation / hyperparameter tuning https://github.com/MetOffice/XBTs_classification/blob/master/classification/imeta_ml_tree_cross_validate.ipynb
* alternative input feature sets
  * lat/lon instead of country https://github.com/MetOffice/XBTs_classification/blob/master/classification/imeta_ml_tree_LatLon.ipynb
  * [max depth and year only](../blob/master/classification/imeta_ml_tree_LatLon.ipynb)
  * country and lat/lon, as well as max depth and year
* alternative algorithms
  * MLP https://github.com/MetOffice/XBTs_classification/blob/master/classification/first_ml_paper.ipynb (same as previously listed under extending previous work)
  * random forest https://github.com/MetOffice/XBTs_classification/blob/master/classification/imeta_ml_randomForest_countryLatLon.ipynb
  * nearest neighbour https://github.com/MetOffice/XBTs_classification/blob/master/classification/imeta_ml_nearest_neighbour.ipynb
* comparing results for diffrent classifier/input combinations https://github.com/MetOffice/XBTs_classification/blob/master/classification/xbt_classification_results.ipynb

## Underlying code
There are also some underlying modules which further describe what has been done
* dataset module - https://github.com/MetOffice/XBTs_classification/blob/master/dataexploration/xbt_dataset.py
* scripts for command line interface to run experiments: https://github.com/MetOffice/XBTs_classification/blob/master/classification/classification.py
* experiment framework - https://github.com/MetOffice/XBTs_classification/blob/master/classification/experiment.py