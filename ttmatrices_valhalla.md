# Calculate travel time matrices using *Valhalla*


Valhalla is run using Docker




custom_files_path: Volume mount used to transfer files to and from the Docker container.


Docker Desktop must be running.


# Download elevation data 

**Complete me!**

Here's the link to a file, but add description

https://elevation-tiles-prod.s3.us-east-1.amazonaws.com/skadi/N44/N44W078.hgt.gz


# Complete example

```
from datetime import datetime, timedelta
from geopandas import GeoSeries
import pandas as pd
from pathlib import Path
from shapely import Point

from accessopp.travel_time_computer.valhalla import ValhallaTravelTimeComputer

custom_files_path = Path(r'C:\Users\bsharma2\Valhalla\custom_files')
queensway_dir = Path(r"C:\Users\bsharma2\Valhalla\testing\queensway")
osm_path = queensway_dir / "queensway_test.osm.pbf"
gtfs_path= queensway_dir / "GTFS_rt80.zip"
server_threads=1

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

departuretime_9_15 = datetime(2024,2,9,9,15,0)
departuretime_9_00 = datetime(2024,2,9,9,0,0)
departure_time_window = timedelta(hours=1)
time_increment = timedelta(minutes=1)

# Instantiate Valhalla travel time computer (requires custom_files_path) 
# to be defined. Remember that custom_files_path is the volume mount used 
# to transfer files to and from the Docker container.
vttc = ValhallaTravelTimeComputer(custom_files_path)

vttc.build_network(osm_path, gtfs_path, force_rebuild=True)

# Example walk travel time matrix using a non-default walk speed
walk_matrix = vttc.compute_walk_traveltime_matrix(
    origins, destinations, speed_walking=2)

# Example transit travel time matrix using non-default
# walk speeds and departure range specifications.
transit_matrix = vttc.compute_transit_traveltime_matrix(
    origins, destinations, departuretime_9_00,
    departure_time_window=timedelta(minutes=45),
    time_increment=timedelta(minutes=2),
    speed_walking=2
)
```