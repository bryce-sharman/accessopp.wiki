# r5py

*r5py* is a Python library that provides a simple and friendly interface to $R^5$, the Rapid Realistic Routing on Real-world and Reimagined networks, a [routing engine](https://github.com/conveyal/r5) developed by Conveyal. These libraries are optimized to calculate multimodal (walk, bike, public transport, and car) transport travel time matrices, and can complete large matrices much faster than using other tools such as OpenTripPlanner2. Hence of the three available routing tools that are supported in *accessopp* *r5py* is the recommended tool to calculate large scale (e.g. city-wide or region-wide) transit travel time matrices. 

> [!WARNING]
> *r5py* uses jpype under the hood to interface with the *r5* java program. There appears to be an issue with jpype version 1.5.0 that stops importing of r5py, and other packages as well. Hence ensure that jpype version 1.5.0 is installed. You can check this using the command `conda list`. If you need to change the version of jpype, simply run the following command in the conda prompt, ensuring that the right environment is activated: `conda install --channel conda-forge jpype1=1.5.0`.


The example below shows how to calculate walk, bike and transit matrices on the test network. 

# Complete Example

```python
# Code to view which JAVA will be used by r5py
import os
print(os.environ['JAVA_HOME'])

# Importing the Required Packages
from datetime import datetime, timedelta
from geopandas import GeoSeries
from pathlib import Path
from shapely import Point

from accessopp.travel_time_computer.r5py import R5PYTravelTimeComputer

# Instantiate R5PYTravelTimeComputer class
r5i = R5PYTravelTimeComputer()

root_dir = Path(r"C:\accessopp_examples")
osm_path = root_dir / "network" / "osm" / "queensway_test.osm.pbf"
gtfs_path = root_dir / "network" / "gtfs" / "GTFS_rt80.zip"
r5i.build_network(
    osm_pbf=osm_path,
    gtfs=gtfs_path
)

# Set the origin and destination points
origins = GeoSeries(
    index=[11, 12, 13],
    data=[
        Point(-79.52809, 43.61918), 
        Point(-79.52353, 43.62561), 
        Point(-79.51702, 43.62160)
    ],
    crs="EPSG:4326"
)
destinations = GeoSeries(
    index=[21, 22],
    data=[
        Point(-79.5012, 43.62924), 
        Point(-79.49908, 43.62977)
    ],
    crs="EPSG:4326"
)

# Set trip parameters:
# Note that the example GTFS file spans the range of Jan 22, 2024
#  to Feb 16, 2024. Hence we need to pick a date in this range. 
# Selecting a start time of 8:00, (Thursday) Jan 25th, 2024.
start_time = datetime(2024, 1, 25, 8, 0, 0)
departure_time_window = timedelta(hours=1)
time_increment = timedelta(minutes=1)

# Calculate walk and transit travel time matrices
walk_matrix = r5i.compute_walk_traveltime_matrix(
    origins=origins,
    destinations=destinations,
    speed_walking = 5.0 # kilometers per hour
)

bike_matrix = r5i.compute_bike_traveltime_matrix(
    origins=origins,
    destinations=destinations,
    speed_cycling = 16.0, # kilometers per hour
    max_bicycle_traffic_stress=2
)

transit_matrix = r5i.compute_transit_traveltime_matrix(
    origins=origins,
    destinations=destinations,
    departure=start_time,
    departure_time_window=departure_time_window,
    speed_walking = 5.0 # kilometers per hour
)

```
