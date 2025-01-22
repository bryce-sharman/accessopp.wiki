# Introduction to calculating travel time matrices in *accessopp*

## Routing engine options

The first -- and usually the hardest step -- in calculating access to opportunities is creating a travel time matrix from origins of interest to the desired services or activities, called opportunities. Fortunately there are a number of open-source routing libraries that are available that can perform this step. *accessopp* currently supports the following routing packages by acting as a wrapper for the different packages, attempting to keep a consistent interface so that the user usually does not need to worry about the details of running these packages themselves. The currently supported packages are shown below. This wiki page provides a brief outline of the each of the routing methods. Details and examples of how to run each method are shown on separate pages in this wiki.

### OpenTripPlanner 2:

"OpenTripPlanner (OTP) is an open source multi-modal trip planner, focusing on travel by scheduled public transportation in combination with bicycling, walking, and mobility services including bike share and ride hailing." [1](#1) 

> [!NOTE]
> OTP2 is designed to be run on a server, with the client machine making requests to the server to compute the trips. *accessopp* aims to take care of this by setting up a server on the user's machine (LocalHost) and take care of network building and trip requests. 

In general, the focus of OpenTripPlanner2 is on providing detailed trip details for a single trip as its primary intent is to assist users with public transit routing. Trip requests are submitted separately to the server and calculated one-by-one. This approach requires much more computational effort and overhead than *r5py*, discussed below. Hence the OTP is best used for a small number of trips and/or for small study areas.

One of the primary benefits of using OTP2 is that it provides route visualization, which we have found to be absolutely essential in network and parameter debugging. Once we are reasonably confident in the network from OTP2 tests, we would then often use *r5py* to calculate the travel demand matrices if we are doing a city-wide analysis.

### r5py:







## Data requirements

In general, computing a travel time requires the following information:
1. Vectors of *origin* and *destination* points
2. Network
3. Transit schedules (for public transit routing)
4. Matrix definitions such as departure times and maximum distance. 

This sec


### Origin and destination points

Origins and destinations are expected in the form of a `geopandas.GeoSeries`, where 


## Running *accessopp*


### Opening Jupyter Lab

1. From the Windows Start Menu, open *Anaconda Prompt (Miniconda3)
2. Activate the `r5py` library by typing the following in the Miniconda prompt window
    ```console 
    (base) [local directory]> conda activate accessopp
    ```
3. Open a Jupyter Lab file, then open Jupyter lab
    - first change directory to where your notebooks are stored
      ```console 
      (accessopp) [notebook location]> jupyter lab
      ```

You will now be able to create your own Notebook and calculate your own travel times. Please see the wiki page for the travel time matrix calculator that you plan to use for examples on how to calculate travel times using different the different open-source calculators.
 
## Output travel time matrix format
*accessopp* modifies the output from each open-source travel time matrix calculator to its own version, primarily to have a consistent interface regardless of what route calculator is used. This matrix file format is simply a *.csv* file with three columns: `from_id`, 'to_id`, 'travel_time`.

Here is an example of a simple travel time matrix from three origin (from) points [1, 2, 3] to three destination (to) points [100, 101, 102].
| from_id | to_id  | travel_time |
| ------- | ------ | ----------- |
|   1     |   100  |      11     |
|   1     |   101  |      12     |
|   1     |   102  |      13     |
|   2     |   100  |      21     |
|   2     |   101  |      22     |
|   2     |   102  |      23     |
|   3     |   100  |      31     |
|   3     |   101  |      32     |
|   3     |   102  |      33     |


## References
<a id=1>1</a> https://docs.opentripplanner.org/en/latest/