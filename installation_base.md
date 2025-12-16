# Installation

This page documents how to install Python and the *accessopp* package. Additional installation steps may be required afterwards depending on if travel time matrix computation tools are also required. The subsequent installation steps will be documented on other pages in this wiki.

> [!NOTE]
> This installation guide is designed primarily for City of Toronto employees to install this library and its dependencies on (Windows) City Infrastructure. This may vary slightly for other users.

It is recommended to using *conda* to install the python distribution and packages as it is easier to install the required dependencies than using the Python's *pip* installer. [conda](#anaconda) is an open-source package and environment management system that can install, run, and update packages and their dependencies. 

> [!WARNING]
> City of Toronto must use *miniconda* instead of the more complete-featured *conda* for City projects, and install packages from the `conda-forge` channel. These are the procedures described in this documentation.

## 1. Download Miniconda package and environment management system. 

The latest version of miniconda can be found at the [Miniconda respository](https://repo.anaconda.com/miniconda/) website. The latest download for Windows is `Miniconda3-latest-Windows-x86_64.exe`.

Install for a single-user (just me option), as to install for all users requires administrative privileges. At the time of writing, the default installation folder for a single-user installation is `C:\Users\[user name]\AppData\Local\miniconda3`. You can use the default advanced installation options.

## 2. Download *accesto*

One way to access and maintain the files in this repository is through *git*. This will simplify receiving updates to this package for those familiar with this software. If using *git*, first download and install a suitable git executable from [git downloads](https://git-scm.com/downloads). git currently does not require admin privileges. 

On City of Toronto machines, we've found that we had to inform git about the local certificates due to security software. Open the program *Git Bash* from the Windows Start Menu and enter the following command before cloning the repository 
Thanks [StackOverflow](https://stackoverflow.com/questions/23885449/unable-to-resolve-unable-to-get-local-issuer-certificate-using-git-on-windows) 
for the tip.
```console
git config --global http.sslbackend schannel
```
Now you can download the code from this release and store in a convenient location. First go to the folder that you would like to hold this directory.

If using *git*, right-click the folder, select *Git BASH Here', and run the following command:
```console
$ git clone https://github.com/bryce-sharman/accessopp.git
```

If not using *git*, then you can download from this GitHub repository by clicking the green `<> Code` button at the top of the root page of this repository on GitHub and selecting the `Download ZIP` option. You will then need to manually unzip this file in your location of choice. You will need to do this every time you want to incorporate any updates to the package.

## 3. Install *accessopp*

Installing the package *accessopp* is a two-step process. The first step is to create a *conda* environment that contains all dependencies, the second
is to install *accessopp* into this environment.

### 3.1: Create a *conda* environment with required dependencies.

First run Miniconda. From the Windows Start Menu, open *Anaconda Prompt (Miniconda3)*. Then change to the root directory of the downloaded *accessopp* package.


<!--
The *accessopp* repository contains a conda *environment.yml* file that defines the *conda environment*, including the environment name, python version and all required dependencies and from where to download required packages (*conda-forge*). To create a conda environment with the required 
dependencies, simply run the following command.

```console
(base) [local directory]> cd [path to root folder of this library] 
(base) [local directory]> conda env create -f environment.yml
```
-->

In order to use full pyogrio and fiona functions (for example as required to read shapefiles in geopandas), it appears to be necessary to install `pyogrio` and `fiona` packages before installing their dependencies. The following conda commands were found to be produce a suitable enviroment for `accessopp`, and also `pyogrio` capabilities.

```console
conda create --name accessopp python=3.11
conda activate accessopp
conda install -c conda-forge pyogrio fiona
conda install -c conda-forge jpype1=1.5.0
conda install -c conda-forge jupyterlab matplotlib openpyxl pytest r5py=0.1.1 yaml
```


### 3.2 Install *accessopp* into *conda* environment.

First, activate the new conda environment. You will need to do this step whenever using the package.
```console
(base) [local directory]> conda activate accessopp
(accessopp) [local directory]> cd [path to root folder of this library] 
```

Then the change directory to the root folder in this library and install *accessopp* using *pip*. Note that all dependencies have already been defined in the *conda* environment, hence the *pip* install should not install any dependencies, as is defined by the `--no-build-isolation` `--no-deps install` argument into *pip*. The `-e` argument tells *pip* to install from a local directory, which is `.` (the current directory).
```console
(accessopp) [local directory]> pip install --no-build-isolation --no-deps -e .
```

When updating this package, replace the previous install command by adding the --upgrade` option, as follows:
```console
(accessopp) [local directory]> pip install --no-build-isolation --no-deps --upgrade -e .
```

