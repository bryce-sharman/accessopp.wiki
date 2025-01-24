# OpenTripPlanner2 (OTP2)

OTP2 uses a web-server structure in which the local computer (the client) 
requests a travel route from the server, which returns the details to the 
client for display to the user.

*accessopp* simplifies calculating a traveltime using OTP2 by providing tools 
to start a server on a local computer, manage request calls to this computer 
and parse the return for the travel times.

> [!NOTE]
> The URL of the server on a local machine is usually `http://localhost:8080`. 
This can be changed by setting `request_host_url` to the desired URL

The example below shows how to calculate walk, bike and transit matrices on the 
test network. 

# Complete Example

```python
# Importing the Required Packages
from datetime import datetime, timedelta
from geopandas import GeoSeries
from pathlib import Path
from shapely import Point
from accessopp.travel_time_computer.otp2 import OTP2TravelTimeComputer

# Instantiate and setup the OTP2 travel time computer
otpi = OTP2TravelTimeComputer()
otpi.java_path = r"C:\Program Files\Microsoft\jdk-17.0.9.8-hotspot\bin\java"
otpi.otp_jar_path = r"C:\MyPrograms\otp\2_4\otp-2.4.0-shaded.jar"
# Set the maximum required memory. 
otpi.memory_str = "50M"
# Set the maximum time to wait after launching server to ensure that the 
# OTP network is fully loaded. Larger networks may require longer wait times.
otpi.max_server_sleep_time = 30  # seconds
# Show how to set the SERVER URL, this is the default value.
otpi.request_host_url = "http://localhost:8080"   

### Building the OpenTripPlanner network from the test OpenStreetMap file
root_dir = Path(r"C:\accessopp_examples")
osm_path = root_dir / "network/osm/queensway_test.osm.pbf"
gtfs_path = root_dir / "network/gtfs/GTFS_rt80.zip"
otpi.build_network(
    osm_pbf=osm_path,
    gtfs=gtfs_path,
    launch_server=True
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
walk_matrix = otpi.compute_walk_traveltime_matrix(
    origins=origins,
    destinations=destinations,
    speed_walking = 5.0 # kilometers per hour
)

bike_matrix = otpi.compute_bike_traveltime_matrix(
    origins=origins,
    destinations=destinations,
    speed_cycling = 16.0,  # km/hr
    triangle_time_factor=0.0, 
    triangle_slope_factor=0.5, 
    triangle_safety_factor=1.0,
)

transit_matrix = otpi.compute_transit_traveltime_matrix(
    origins=origins,
    destinations=destinations,
    departure=start_time,
    departure_time_window=departure_time_window,
    time_increment=time_increment,
    speed_walking = 5.0 # kilometers per hour
)

```

# Viewing the network

One of the main advantages of using OTP2 is that it has a web viewer in which you can see the network and also route trips that you define using the UI. It then displays alternate routes on the map. This is a invaluable feature for network testing.

Note that once OpenTripPlanner is open in your browser, toggle the layer button in the top right corner of the screen and select \"Traversal permissions\" to show the network on top of the background base network.

```python
import webbrowser
webbrowser.open('http://localhost:8080/', new=2)
```