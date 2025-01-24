


> [!WARN]
> *r5py* uses jpype under the hood to interface with the *r5* java program. There appears to be an issue with jpype version 1.5.0 that stops importing of r5py, and other packages as well. Hence ensure that jpype version 1.5.0 is installed. You can check this using the command `conda list`. If you need to change the version of jpype, simply run the following command in the conda prompt, ensuring that the right environment is activated: `conda install --channel conda-forge jpype1=1.5.0`.



pip install install-jdk=17   