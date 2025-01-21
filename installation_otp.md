# Getting ready to run OpenTripPlanner2 (OTP2)

This installation step is only required if a user is looking to compute travel time matrices using *r5py*.

## OTPv2 version

*accessopp* was designed using the OpenTripPlanner2 *RestAPI*, which was the primary API up to OTP v2.4. Hence *accessopp* currently requires OTPv2.4. This may be updated at a later point if there is a need from users to use an updated version of OTP2.
 
## Install Java

OTP2 is a Java program, and is provided by the OpenTripPlanner project as a Java ARchive (JAR) file. The recommended version of Java for OpenTripPlanner 2.4, which in the version used in development of *accessopp* requires that the system has a JavaDevelopmentKit (JDK) version 17, or higher, while OpenTripPlanner 2.5 requires JDK version 21. 

At the time of writing, City of Toronto computers had an older version of Java installed, hence a new JDK must be installed prior to running OTP2. *accessopp* was developed using OTPv2.4, hence these instructions show installation of JDK v17. If a newer JDK is required, the first step is to download the desired version. *accessopp* was developed using the [Microsoft OpenJDK 17](https://learn.microsoft.com/en-us/java/openjdk/download#openjdk-17). After downloading, install the JDK onto the computer. 

> [!INFO]
> JDK installation requires admin priviledges. City of Toronto users will need IT support for this. Note that you can install multiply JDK versions on a computer and the installation need not overwrite the default Java installation. 

JDK version 17.0.9.8 was installed during development, to the location `"C:\Program Files\Microsoft\jdk-17.0.9.8-hotspot`. It is likely that other, newer, JDK versions can also be used but they have not been tested as of the time of writing this wiki.

## Download the OpenTripPlanner2 JAR file

*OpenTripPlanner* is distributed as a single stand-alone runnable JAR file. OTP v2.4.0 can be downloaded from the [OpenTripPlanner GitHub Repository](https://github.com/opentripplanner/OpenTripPlanner/releases/tag/v2.4.0). Download the *(shaded jar* file, *e.g. otp-2.4.0-shaded.jar*.

No additional installation is required, just note the JAVA path, *e.g. "C:\Program Files\Microsoft\jdk-17.0.9.8-hotspot\bin\java"*, as this will be required when calculating travel time matrices using OTPv2. See [*Running using OpenTripPlanner*](ttmatrices_otp) for information on how to use OTP to calculate travel time matrices.
