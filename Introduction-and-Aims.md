The ocean dominates the global heat budget of the the earth and so calculations of ocean heat content through measurements of the ocean temperature are an important part of understanding and measuring global warming and climate change. Measurements from Expendable Bathythermographs (XBTs) are an important source of ocean temperature data, but missing metadata about the model and manufacturer of the probes used limits our ability to integrate the data and associated uncertainties into ocean temperature datasets. As there are biases in the measured values, a [bias correction](https://www.nodc.noaa.gov/OC5/XBT_BIAS/xbt_bias.html) needs to be applied based on the model and manufacturer of the probe. Where the metadata about the probe is missing, the appropriate bias correction is not known and the measurement cannot be used as is.

The XBT project aims to replace existing deterministic methods for filling in the missing metadata currently used by ocean scientists with a Machine Learning based approach. The other metadata that we do have, such as the location of the measurements and institution that made the measurement, can be used to infer the likely model and manufacturer of the probe used. We can also produce a probability of that being the correct classification, which can be used in the creation of ensemble datasets. Improved confidence in the predicted probe type where the metadata is missing should ultimately reduce the uncertainty in the ocean temperature historical record.

The high-level aims of the project are to understand the dataset then use this understanding to build on previous deterministic and machine-learning based algorithms for filling in the missing meta-data to improve classification performance. The primary outputs of the project will be the dataset will new probe type classifications, possibly with probabilities, and the code to produce these classification. The code is important as new profiles are added periodically and so the code will need to be rerun, using the previously trained algorithms.

## Previous Work

This project builds on previous work at filling in missing probe type metadata, using an heuristic algorithm based on human analysis of the dataset, as well as a machine learning approach.


Previous non-ML approaches are described in this paper on XBT intelligent metadata correction by Palmer et al.

* https://journals.ametsoc.org/doi/full/10.1175/JTECH-D-17-0129.1
* Reproduction of work - https://github.com/MetOffice/XBTs_classification/blob/master/classification/imeta_demo.ipynb

Using Neural Networks to Correct Historical Climate Observations - Thomas P. Leahy, Francesco Llopis, Matthew Palmer, Niall Robinson
* https://journals.ametsoc.org/doi/pdf/10.1175/JTECH-D-18-0012.1
* Reproduction of work - https://github.com/MetOffice/XBTs_classification/blob/master/classification/first_ml_paper.ipynb

## Data

The data for this project is freely available from the World Ocean Database. Please see the data formats [wiki page for more details](https://github.com/MetOffice/XBTs_classification/wiki/XBT-data-formats)

A snapshot of preprocessed BXT data as used in the paper has been stored on [zenodo](https://zenodo.org) and can be access [here](https://doi.org/10.5281/zenodo.7390654).
Links
* [World Ocean Database](https://www.ncei.noaa.gov/products/world-ocean-database)
* []
