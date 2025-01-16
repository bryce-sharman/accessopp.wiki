# Getting ready to run *r5py*

[r5py](https://github.com/r5py/r5py) is an open-source Python wrapper for the Conveyal's [R5](https://github.com/conveyal/r5/) -- **Rapid Realistic Routing on Real-world and Reimagined networks* -- routing engine. This installation step is only required if a user is looking to compute travel time matrices using *r5py*.

> INFO
> We would like to thank Conveyal, who have released *R5* so that it can be run without any costs, but without technical support. If you are interested in learning more about [R5] or Conveyal's full web-hosted service you can find more information on their [website](https://conveyal.com/).

The installation of the Python *r5py* front end is already included when installing *accessto*. The final step is to prepare *R5* so that it can be called from the *r5py* Python package. 

Like OpenTripPlanner, [R5] is a Java program, and requires a sufficiently up to date Java Runtime Environment (JRE). Please see [OTP installation](installation_otp) of this wiki for more information on installing Java.

## 6. Download *r5* JAR file and setup the `r5py`` config file (only if using r5py)

On City of Toronto computers, we've found that it's best to run using a local 
copy of the r5 .jar file. 

Download the `r5` JAR file, which is the package that performs the travel time 
computations. This is available on *r5's* GitHub page: 
https://github.com/conveyal/r5/releases.
As of the time of writing, the latest version is version 7.2, *r5-v7.2-all.jar*.  
Download this and store in a local directory.

You will then need to setup the r5py config file, which among other things will 
point r5py to this file. On a windows machine *r5py* looks for this file in 
the `%APPDATA% \Roaming` directory. You can find this by typing 
`%APPDATA%` in the URL of an explorer window. Create a text file called 
`r5py.yml` in this directiory. The snippet below shows  the contents of this 
file on the testing computer.

```yaml
--max-memory=8G
--r5-classpath=C:\MyPrograms\r5\r5-v7.2-r5py-all.jar
--verbose=True
```

More information on r5py config files can be found on their documentation:
https://r5py.readthedocs.io/en/stable/user-guide/user-manual/configuration.html#configuration-via-config-files
