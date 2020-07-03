
# Introduction and Aims
Action
The ocean dominates the global heat budget of the the earth and so calculations of ocean heat content through measurements of the ocean temperature are an important part of understanding and measuring global warming and climate change. Measurements from Expendable Bathythermographs (XBTs) are an important source of ocean temperature data, but missing metadata about the model and manufacturer of the probes used limits our ability to integrate the data and associated uncertainties into ocean temperature datasets. As there are biases in the measured values, a bias correction needs to be applied based on the model and manufacturer of the probe. Where the metadata about the probe is missing, the appropriate bias correction is not known and the measurement cannot be used as is. 

The XBT project aims to replace existing deterministic methods for filling in the missing metadata currently used by ocean scientists with a Machine Learning based approach. The other metadata that we do have, such as the location of the measurements and institution that made the measurement, can be used to infer the likely model and manufacturer of the probe used. We can also produce a probability of that being the correct classification, which can be used in the creation of ensemble datasets. Improved confidence in the predicted probe type where the metadata is missing should ultimately reduce the uncertainty in the ocean temperature historical record.

The high-level aims of the project are to understand the dataset then use this understanding to build on previous deterministic and machine-learning based algorithms for filling in the missing meta-data to improve classification performance. The primary outputs of the project will be the dataset will new probe type classifications, possibly with probabilities, and the code to produce these classification. The code is important as new profiles are added periodically and so the code will need to be rerun, using the previously trained algorithms.

## Data
The source of the data is from the World Ocean Database (WOD) International Quality-controlled Ocean Database (IQuOD)
* http://www.iquod.org/  
* https://data.nodc.noaa.gov/woa/WOD/DOC/wodreadme.pdf
* The data can be downloaded through this website:
  * https://www.nodc.noaa.gov/OC5/WOD/pr_wod.html
* The classifications produced by this project will be used for bias corrections that will feed into the EN4 ocean temperature dataset:
  * EN4: https://www.metoffice.gov.uk/hadobs/en4/ 


## Project goals and progress
* understand the contents of the XBT profile dataset
* understand the distribution of missing data
* reproduce previous work on deterministic and machine-learning based algorithms
  * paper: intelligent metadata algorithm https://journals.ametsoc.org/doi/full/10.1175/JTECH-D-17-0129.1
  * initial XBT ML paper https://journals.ametsoc.org/doi/pdf/10.1175/JTECH-D-18-0012.1
* extend and enhance these with further ML techniques
* evaluate which techniques work best
* produce a classification dataset is a suitable format for feeding in to the ocean temperature dataset.
* produce a library so that classification can be reproduced by rerunning the algorithms when new profiles are added to the XBT dataset.

The project progress has mainly been documented through Jupyter notebooks.

* Data Exploration https://github.com/Fracappo87/XBTs_classification/blob/master/dataexploration/xbt_data_exploration.ipynb
* iMeta reproduction - https://github.com/Fracappo87/XBTs_classification/blob/master/classification/imeta_demo.ipynb
* Previous ML work reproduction https://github.com/Fracappo87/XBTs_classification/blob/master/classification/first_ml_paper.ipynb
* extending iMeta - Decision Trees https://github.com/Fracappo87/XBTs_classification/blob/master/classification/imeta_ml_tree.ipynb
* cross validation / hyperparameter tuning https://github.com/Fracappo87/XBTs_classification/blob/master/classification/imeta_ml_tree_cross_validate.ipynb
* additional variations
  * features: lat/lon instead of country https://github.com/Fracappo87/XBTs_classification/blob/master/classification/imeta_ml_tree_LatLon.ipynb
  * random forest https://github.com/Fracappo87/XBTs_classification/blob/master/classification/imeta_ml_randomForest_countryLatLon.ipynb
  * nearest neighbour https://github.com/Fracappo87/XBTs_classification/blob/master/classification/imeta_ml_nearest_neighbour.ipynb


Underlying modules
* dataset module - https://github.com/Fracappo87/XBTs_classification/blob/master/dataexploration/xbt_dataset.py
* experiment framework - https://github.com/Fracappo87/XBTs_classification/blob/master/classification/classification.py


Underlying 
