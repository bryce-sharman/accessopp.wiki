# Getting ready to run *r5py*

This installation step is only required if a user is looking to compute travel time matrices using *r5py*.

## Background about *r5py*

[r5py](https://github.com/r5py/r5py) is an open-source Python wrapper for the Conveyal's [R5](https://github.com/conveyal/r5/) -- **Rapid Realistic Routing on Real-world and Reimagined networks* -- routing engine. 

> INFO
> We would like to thank Conveyal, who have released *R5* so that it can be run without any costs, but without technical support. If you are interested in learning more about *R5* or Conveyal's full web-hosted service you can find more information on their [website](https://conveyal.com/).

## Installing and setup of *r5py* and *R5*

The installation of the Python *r5py* front end is already included when installing *accessopp*. The final step is to prepare *R5* so that it can be called from the *r5py* Python package. 

### Installing JAVA

Like OpenTripPlanner, [R5] is a Java program, and requires a sufficiently up to date Java Runtime Environment (JRE). Please see [OTP installation](installation_otp) of this wiki for more information on installing Java.

Another option is to install JAVA JDK using Python's `pip` installer. This approach, which is what was used in development, installs the JDK into the conda environment. 

``` pip install install-jdk=17 ```

### Download *r5* JAR file 

While *r5py* is designed to fetch an *r5* JAR file, we have found that this did not work on City of Toronto computers. Hence we have found the need to download the file as a separate step, save it locally and pass this location into *r5py* through its config file.

The *R5* JAR file is available on their [GitHub page](https://github.com/conveyal/r5/releases). As of the time of development, the latest version is version 7.2, *r5-v7.2-all.jar*.  Download this and store in a local directory, such as in `C:\MyPrograms\r5\'.

You will then need to setup the r5py config file, which among other things will point r5py to this file. On a windows machine *r5py* looks for this file in the `%APPDATA%\Roaming` directory. You can find this by typing `%APPDATA%` in the URL of an Explorer window. Create a text file called `r5py.yml` in this directory. The snippet below shows the contents of this file on the testing computer. Feel free to adjust the maximum memory, location of the *R5* jar file or verbosity options as desired. More information on r5py config files can be found in the *r5py* documentation. [1](#1).

```yaml
--max-memory=8G
--r5-classpath=C:\MyPrograms\r5\r5-v7.2-r5py-all.jar
--verbose=True
```

## References

<a id=1>1</a> https://r5py.readthedocs.io/en/stable/user-guide/user-manual/configuration.html#configuration-via-config-files