This page describes getting/creating an environment for running the XBT code on each of the currently supplied platforms. There are several dependencies for the XBT code including:
* [Pandas](https://pandas.pydata.org/)
* [scikit-learn](https://scikit-learn.org/stable/)
* [matplotlib](https://matplotlib.org/)

The requirements files described below all dependencies.

## Linux instance with conda environment
To run XBT on any linux instance, including a VM, create a new conda environment based on one of the conda requirements files in the [env](https://github.com/Fracappo87/XBTs_classification/tree/master/env) directory. Each notebook or script should describe which environment is required at the start of the notebook or in the help at the command line. For example, to use the xbt_env_sklearn, you could create an environment with this command:
`conda create -n my_xbt_env -f requirements_sklearn.yml`

## Pangeo
For running on a Pangeo platform, or any similar jupyter hub based platform, follow the instructions on setting up a conda environment. For running in a Jupyter notebook, you may need to register your environment as a kernel (see [Jupyter docs](https://jupyterhub.readthedocs.io/en/stable/reference/config-user-env.html) for more info)

## Met Office SPICE cluster
On the Met Office SPICE cluster you can load the required libraries by loading the *scitools* module containing the Scientific Software, which include libraries which are dependencies of the XBT library. The `experimental-current` version is required for sufficiently recent versions of the dependcies.

Commands:
`module load scitools/experimental-current`

To run the notebooks, you will need to request an interactive session through the slurm scheduler, then start a jupyter lab server.
Commands:

```
salloc --time=$TIME --ntasks=$NTASKS --mem=20G
cd $XBT_REPO_ROOT
jupyter lab
```

There are wrapper scripts for submitting command line jobs to spice discussed on the [Running XBT wiki page](https://github.com/Fracappo87/XBTs_classification/wiki/Running-XBT-experiments)