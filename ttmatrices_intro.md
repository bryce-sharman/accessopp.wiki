# Introduction to calculating travel time matrices in *accessopp*

## Routing engine options

The first -- and usually the hardest step -- in calculating access to opportunities is creating a travel time matrix from origins of interest to the desired services or activities, called opportunities. Fortunately there are a number of open-source routing libraries that are available that can perform this step. *accessopp* currently supports the following routing packages by acting as a wrapper for the different packages, attempting to keep a consistent interface so that the user usually does not need to worry about the details of running these packages themselves. The currently supported packages are shown below. This wiki page provides a brief outline of the each of the routing methods. Details and examples of how to run each method are shown on separate pages in this wiki.

### OpenTripPlanner 2:

"OpenTripPlanner (OTP) is an open source multi-modal trip planner, focusing on travel by scheduled public transportation in combination with bicycling, walking, and mobility services including bike share and ride hailing." [1](#1) 

OTP2 is designed to be run on a server, with the client machine making requests to the server to compute the trips. *accessopp* aims to take care of this by setting up a server on the user's machine (LocalHost) and take care of network building and trip requests. 

In general, the focus of OpenTripPlanner2 is on providing detailed trip details for a single trip as its primary intent is to assist users with public transit routing. Trip requests are submitted separately to the server and calculated one-by-one. This approach requires much more computational effort and overhead than *r5py*, discussed below. Hence the OTP is best used for a small number of trips and/or for small study areas.

One of the primary benefits of using OTP2 is that it provides route visualization, which we have found to be absolutely essential in network and parameter debugging. Once we are reasonably confident in the network from OTP2 tests, we would then often use *r5py* to calculate the travel demand matrices if we are doing a city-wide analysis.

### r5py:
$R^5py$ is a Python library that provides a simple and friendly interface to $R^5$ -- Rapid Realistic Routing on Real-world and Reimagined networks -- routing engine developed by [Conveyal](https://github.com/conveyal/r5).

$R^5$, and hence $R^5py$, are optimized to find travel time matrices over large areas, and don't require computing individual travel times. Hence this algorithm runs much faster than the other travel time computers and hence is the recommended routing engine for larger study areas.

> [!NOTE]
> It appears that *r5py* calculates the trip duration as the trip end time - the trip start time. This is different that what is used in the OTP2 and Valhalla travel time computers, where the trip duration is calculated as the trip end time - *desired* trip start time. The difference is that *r5py* will start a trip only when need to arrive on-time at the first transit stop and excludes a waiting penalty. Hence transit travel times are not comparable between the different travel time matrix calculators.

### Valhalla:
Valhalla is an open-source routing engine and accompanying libraries for use with OpenStreetMap data. It is being testing primarily to produce walk and bike travel times as it has features, such as elevation changes, that are not available in the other routing software. It can also be used to calculate transit travel times.


## Data requirements

In general, computing a travel time requires the following information:
1. Vectors of *origin* and *destination* points
2. Network
3. Transit schedules (for public transit routing)
4. Trip definitions such as departure times and maximum distance. 

This section outlines how to define these intputs.

### Vectors of origin and destination points

Origins and destinations are expected in the form of a `geopandas.GeoSeries`, where the index is the point index. Due to the design of the underlying routing libraries, the index is expected to be an integer value.

Here is an example code snippet to create a GeoSeries with three points:
```python
origins = gpd.GeoSeries(
    index=[11, 12, 13],
    data=[
        Point(-79.52809, 43.61918), 
        Point(-79.52353, 43.62561), 
        Point(-79.51702, 43.62160)
    ],
    crs="EPSG:4326"
)
```

### Networks

All of the route calculatators use [OpenStreetMap](https://www.openstreetmap.org/) as the underlying network on which all routing occurs. See the [OSM networks](osm_networks) page in this wiki for more details on accessing, trimming and cleaning OSM files.

### Transit Schedules

GTFS format transit schedules are made publicly available by most transit providers. See the [GTFS Schedules](gtfs_schedules) page in this wiki for more information on where you can find these pages.

### Defining trip parameters
The required trip information depends on the trip mode. 

Active modes require three inputs:
- *origins*: origins from which to calculate travel time matrix
- *destinations*: destination to which to calculate travel time matrix. If this is not defined then origins matrix is also used for the destinations.
- *speed_walking*: walking speed in km/hr.

When computing transit travel time matrices, an average travel time is computed across a time window. 
The following additional information is required:
- *departure*: start of the trip departure time window, defined using Python's datetime.datetime(). 
- *departure_time_window*: Length of the departure time window used when calculating an average travel time. Defined using date.time.timedelta(). Default is one hour.
- *time_increment*: time between successive travel time calculations. Defined using date.time.timedelta(). Default is one minute.

The following code highlights how these can be set:
```python
from datetime import datetime, timedelta
start_time = datetime(2024, 1, 25, 8, 0, 0)
departure_time_window = timedelta(hours=1)
time_increment = timedelta(minutes=1)
```
> [!NOTE]
> Note that this start time must be within the range of all provided GTFS schedules.


## Opening Jupyter Lab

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

## Computing travel times

The call to compute travel times is the same for all the travel time routing algorithms. Currently the following three travel time matrix calls are supported:
1. `compute_walk_traveltime_matrix`
2. `compute_bike_traveltime_matrix` 
3. `compute_transit_traveltime_matrix`


## Computer travel times using *accessopp*


You will now be able to create your own Notebook and calculate your own travel times. 



Please see the wiki page for the travel time matrix calculator that you plan to use for examples on how to calculate travel times using different the different open-source calculators.
 
## Output travel time matrix format
*accessopp* modifies the output from each open-source travel time matrix calculator to its own version, primarily to have a consistent interface regardless of what route calculator is used. This matrix file format is simply a *.csv* file with three columns: `origin_id`, 'destination_id`, `cost`.

Here is an example of a simple travel time matrix from three origin (from) points [1, 2, 3] to three destination (to) points [100, 101, 102].
| origin_id | destination_id | cost |
| --------- | -------------- | ---- |
|     1     |        100     |  11  |
|     1     |        101     |  12  |
|     1     |        102     |  13  |
|     2     |        100     |  21  |
|     2     |        101     |  22  |
|     2     |        102     |  23  |
|     3     |        100     |  31  |
|     3     |        101     |  32  |
|     3     |        102     |  33  |


## References
<a id=1>1</a> https://docs.opentripplanner.org/en/latest/