## Python API
The 2 key classes in the XBT code bases are the `XbtDataset` class in [xbt_dataset.py](https://github.com/MetOffice/XBTs_classification/blob/master/dataexploration/xbt_dataset.py) and `ClassificationExperiment` in [experiment.py](https://github.com/MetOffice/XBTs_classification/blob/master/classification/experiment.py).

See the following notebooks for examples of using the classes:
* Dataset class: [imeta_ml_tree.ipynb](https://github.com/MetOffice/XBTs_classification/blob/master/classification/imeta_ml_tree.ipynb)
* Experiment class: [batch_script_demo.ipynb](https://github.com/MetOffice/XBTs_classification/blob/master/classification/batch_script_demo.ipynb)

## Command-line interface
There are several scripts for running experiments and other tasks from the command line:
* `wod_extract_years` - This is the script for preprocessing data from the World Ocean Database, ready for use by the machine learning scripts.
* `run_single_experiment` - This is primarily for development purposes, it runs training, inference and evaluation with a single train/test split. The script save the classification output, trained classifier and metric results.
* `run_cvhpt_experiment` - This runs an experiment with cross validation and hyper parameter tuning. The script save the classification output, trained classifiers for each split and metric results.
* `run_inference` - This script does no training but loads in saved classifiers, runs inference and saves the results.

Each of these take three arguments:
* `--json-experiment` - The path to a JSON file with the experiment specifications. The main experiments are defined a [repo folder](https://github.com/Fracappo87/XBTs_classification/tree/master/examples).
* `--input-path` - The path to XBT input data folder, where the input data is stored as a series of CSV files.
* `--output-path` - The path where the experiment output will be written. A subfolder of this path will be created based on the experiment name in the JSON file.
* `--preproc-path` - (OPTIONAL) The path to where raw input files are found, that will be used as input to preprocessing to produce per year files. If this is defined preprocessing will be run first. This is a fairly costly process, so you may want to consider rather using the separate preprocessing script for the data source and running that once to produce and save the CSV files that are the input to the ML scripts.
* `--output-file-split` - (OPTIONAL) Specify how output classifications will be split for outputting to files. Option are either `single`, to output all profiles to one CSV file, `yearly` to split profiles by year, or `monthly` to split profiles by month

## SPICE
For running scripts on spice in batch mode, there in a helper script [launch_spice_experiment](https://github.com/MetOffice/XBTs_classification/blob/master/slurm/launch_spice_experiment)

The following arguments should be supplied as positional arguments in the following order:
* `XBT_EXEC` - the script to run (based on the scripts defined above).
* `XBT_EXP_NAME` - The name of the XBT experiment to used for log names.
* `XBT_REPO_ROOT` - The path the local copy of the XBT repository
* `XBT_JSON_EXP` - The path to the JSON experiment file.

