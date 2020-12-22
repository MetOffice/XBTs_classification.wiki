## Python API
The 2 key classes in the XBT code bases are the `XbtDataset` class in [xbt_dataset.py](https://github.com/MetOffice/XBTs_classification/blob/master/dataexploration/xbt_dataset.py) and `ClassificationExperiment` in [experiment.py](https://github.com/MetOffice/XBTs_classification/blob/master/classification/experiment.py).

See the following notebooks for examples of using the classes:
* Dataset class: [imeta_ml_tree.ipynb](https://github.com/MetOffice/XBTs_classification/blob/master/classification/imeta_ml_tree.ipynb)
* Experiment class: [batch_script_demo.ipynb](https://github.com/MetOffice/XBTs_classification/blob/master/classification/batch_script_demo.ipynb)

## Command-line interface
There are several scripts for running experiments and other tasks from the command line.

### Running experiments
Scripts for running experiments include:
* `run_single_experiment` - This is primarily for development purposes, it runs training, inference and evaluation with a single train/test split. The script save the classification output, trained classifier and metric results.
* `run_cv_experiment` - This runs an experiment with cross validation. The script save the classification output, trained classifiers for each split and metric results.
* `run_hpt_experiment` - This runs an experiment hyper parameter tuning with inner cross validation for each parameter set, but not outer cross validation. The script save the classification output, trained classifiers for each split and metric results.
* `run_cvhpt_experiment` - This runs an experiment with cross validation and hyper parameter tuning. The script save the classification output, trained classifiers for each split and metric results.
* `run_inference` - This script does no training but loads in saved classifiers, runs inference and saves the results.

The machine learning experiment scripts take these arguments:
* `--json-experiment` - The path to a JSON file with the experiment specifications. The main experiments are defined a [repo folder](https://github.com/Fracappo87/XBTs_classification/tree/master/examples).
* `--input-path` - The path to XBT input data folder, containing raw netcdf or preprocessed CSV files.
* `--output-path` - The path where the experiment output will be written. A subfolder of this path will be created based on the experiment name in the JSON file.
* `--do-preproc-extract` - *optional*  If this argument is specified, then preprocessing will first be applied to the data files in the input directory before running the ML classification experiment.
he path to where raw input files are found, that will be used as input to preprocessing to produce per year files. If this is defined preprocessing will be run first. This is a fairly costly process, so you may want to consider rather using the separate preprocessing script for the data source and running that once to produce and save the CSV files that are the input to the ML scripts.
* `--output-file-split` - *optional* Specify how output classifications will be split for outputting to files. Option are either `single`, to output all profiles to one CSV file, `yearly` to split profiles by year, or `monthly` to split profiles by month

### Running other tasks

Scripts for running tasks other than the core experiment code include:
* `wod_extract_years` - This is the script for preprocessing data from the World Ocean Database, ready for use by the machine learning experiment scripts.


## SPICE
For running scripts on spice in batch mode, there in a helper script [launch_spice_experiment](https://github.com/MetOffice/XBTs_classification/blob/master/slurm/launch_spice_experiment)

The following arguments should be supplied as positional arguments in the following order:
* `XBT_EXEC` - the script to run (based on the scripts defined above).
* `XBT_EXP_NAME` - The name of the XBT experiment to used for log names.
* `XBT_REPO_ROOT` - The path the local copy of the XBT repository
* `XBT_JSON_EXP` - The path to the JSON experiment file.

Additional options arguments can specified as environment variable. If a value is not specified a sensible default will be used. These arguments include
* `XBT_INPUT_PATH` - The path to where the input netcdf or csv files can be found.
* `XBT_OUTPUT_PATH` - The path to where the output files, including classifications, trained algorithms and evaluation metrics should be written.
* `XBT_PREPROC_ARG` - If a the input needs preprocessing as part of running the experiment, this value should be set to the preprocessing argument ``

## AzureML
For running the experiments on AzureML, you can either work through the command line locally on a compute instance, or a notebook example which submits experiment runs to a compute cluster.
* Notebooks - these notebooks demonstrate how to use the XBT code o the azureML platform in batch:
   * [run single experiment](../blob/master/notebooks/azureml/azml_cluster_exp_demo.ipynb) Demonstrates how to set up the environment then run a single experiment (as defined by a JSON) using the AzureML API for running and managing experiments and storing output.
   * [run all experiments](../blob/master/notebooks/azureml/azml_cluster_run_all_exps.ipynb) This demonstrates how all the experiment definitions can be run efficiently on an AzureML compute cluster.
* Command line scripts - these are version of the standard scripts which use AzureML specific classes:
  * [single experiment](../blob/master/bin/run_azml_experiment)
  * [cross validation experiment](../blob/master/bin/run_azml_cv_experiment)
  * [cross-validation with hyperparameter tuning experiment](../blob/master/bin/run_azml_cvhpt_experiment)


