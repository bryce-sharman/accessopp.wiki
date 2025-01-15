# accessto: Access to opportunities calculator

**accessto** is a library that allows calculation of access to opportunities, a 
commonly used measure in transportation planning and urban design. This library 
is designed to support analyses being conducted by City of Toronto staff, 
although others are welcome to use.

**accessto** has two primary 


The hardest part of calculating access to opportunities is to find calculate
the travel times, by mode. There are many ways to do this, and the best 
approach will depend on the application.

For calculating accessibilities from travel demand forecasts, such as from the
GTAv4 model, time matrices can be output from those runs and read directly
into this calculator. 

For present-day or near-future work, it will likely be adviseable to use
one of the available open-source routing packages to calculate travel times.
These libraries have the advantage of using detailed networks from the 
OpenStreetMap consortium, and calculate exact (latitude, longitude) origins and
destinations, allowing for more precise access calculations. The currently 
supported open-source packages are *OpenTripPlanner* (OTP), *r5py* and Valhalla.

