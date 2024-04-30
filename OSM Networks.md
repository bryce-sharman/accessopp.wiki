# OSM Networks

## Osmosis
Osmosis is a command line java application for processing OSM data. Details can be found at
https://wiki.openstreetmap.org/wiki/Osmosis

Version 0.49.2 was used for this work, and is compatible with  Java JDK 17.

This wiki and scripts in this library show some examples on how to use Osmosis. This is a very powerful tool and the description and examples here only scratch the surface of what this tool can do. Please see their documentation for more details.

### Install osmosis

You can download all versions of osmosis on their GitHub page: https://github.com/openstreetmap/osmosis/releases

Look for version 0.48.2 in the release page and download the zip file, `osmosis-0.49.2.zip`.

Extract this file and copy to a location of your choice. If you prefer, you can remove the releast number from the folder name. 

You can optionally add the `bin` folder in this directory to your PATH variable, which will allow you to call osmosis without specifying the full path. 

In the Windows Start menu, select `Windows System` -> `Control Panel`. 

Then select `System`. In this page, look for `Advanced System Settings`, then select the `Environment Variables` button at the bottom. You can add the `bin` folder of your osmosis package to the `Path` User variable for your account. There is no need to change the system variables.

## Downloading OSM Networks

The preferred way to download an OpenStreetMap network depends on the size of the area that you are studying.

For small areas it is possible to download OSM networks directly from the OSM website: https://www.openstreetmap.org/

There is an **Export** button on top-left of this website, which allows you to select a bounding box to export a small portion of the network. If the study area is too large to export in this way, you can try the **OverPass Api** export option from this website.

For larger study areas it may be easiest to use one of the following sources to download a large study area, which can be trimmed as [described below](#trimming_osm_networks). Three sites are:
1.[**Geofrabrik downoads:**](https://download.geofabrik.de/). This site is updated daily, but only large areas are available. For example in the Toronto area, the smallest available file is for the Province of Ontario.
2. [**BBBike**](https://download.bbbike.org/osm/). Allows downloads of 200 areas (of which Toronto is one). The update frequency is unknown, but the latest date for each area is shown.
3. [**Interline:**](https://www.interline.io/osm/extracts/) Provides daily updated OpenStreetMap planet, and creates region-sized extracts. You will need to subscribe to *OSM Extracts** to get an API token, but this subscription is free.


## Viewing OSM networks

OpenTripPlanner allows a web-based front end where users can enter trips and calculate travel times interactively. This front and has an option [.....] which allows you to see the built graph in detail. It is also possible to see the routing of input trips.

We have found these two capabilities to be invaluable when checking for errors in the OSM network, locations where the OSM and GTFS transit networks are not well aligned. See the [Modifying OSM Networks](#modifying-osm-networks) section for more details on how to modify networks.

## Trimming and cleaning OSM Networks

Please see the [Osmosis](#osmosis) section for more details on this tool.

### Trimming study area

Osmosis allows trimming of an OSM network using a bounding polygon, allowing you to include only the part of the network that you need. To do this, run Osmosis as follows from a command line.

```console
> osmosis --rb [OSM file.pbf] --bounding-polygon file=[bounding box file] completeWays=yes completeRelations=yes clipIncompleteEntities=true --wb [output file.pbf]
```
This command does the following:
1. reads in the OSM file, the --rb flag tells osmosis to read a binary format file (.pbf)
2. applies the bounding box specified in the [bounding box file]. 
3. The next commands inform network cleanup, such as clipping incomplete entries, ways and relations., and
4. Write the clipped file in binary (.pbf) format to the specified file.

A simple bounding box file, specifying only a single polygon, is structured as follows:
```
polygon
1
[repeat the following for each point]
<tab>longitude<tab>latitude
END
END
```

You can check the integrity of the file as follows:
```
osmosis --rb [output file.pbf] --report-integrity file=[report file.txt]
```

### Cleaning uneeded OSM elements
OpenStreetMap contains a lot of details that are not required for transportation analyses, such as buildings, political boundaries, and natural features. Removing these features can reduce the filesize of your network and make editing much easier.

The current code to filter the unneeded OSM elements is as follows. This may change over time.
```
REM First filter
osmosis ^
  --rb toronto_clipped.osm.pbf ^
  --tf reject-ways addr:interpolation=* ^
  --tf reject-ways aerialway=* ^
  --tf reject-ways aeroway=* ^
  --tf reject-ways barrier=* ^
  --tf reject-ways boundary=* ^
  --tf reject-ways building=* ^
  --tf reject-ways canvec:UUID=* ^
  --tf reject-ways craft=* ^
  --tf reject-ways emergency=* ^
  --tf reject-ways healthcare=* ^
  --tf reject-ways historic=* ^
  --tf reject-ways landuse=* ^
  --tf reject-ways leisure=* ^
  --tf reject-ways natural=* ^
  --tf reject-ways office=* ^
  --tf reject-ways place=* ^
  --tf reject-ways power=* ^
  --tf reject-ways shop=* ^
  --tf reject-ways sport=*  ^
  --tf reject-ways water=* ^
  --tf reject-ways waterway=* ^
  --tf reject-ways amenity=animal_boarding,bank,bench,bicycle_parking ^
  --tf reject-ways amenity=bleacher,bleachers,boat_storage,cafe,car_rental ^
  --tf reject-ways amenity=car_wash,cinema,clinic,clock,college,commercial ^
  --tf reject-ways amenity=community_centre,courthouse,crematorium,doctors ^
  --tf reject-ways amenity=fast_food,fountain,fire_station,food_court,fuel, ^
  --tf reject-ways amenity=grave_yard,hospital,kindergarten,library,loading_dock ^
  --tf reject-ways amenity=marketplace,mpp_office,old_parking,outdoor_seating ^
  --tf reject-ways amenity=parcel_locker,parking,parking_entrance,parking_space ^
  --tf reject-ways amenity=pharmacy,place_of_worship,playground,police,post_office ^
  --tf reject-ways amenity=prison,public_building,razed,restaurant,sanitary_dump_station ^
  --tf reject-ways amenity=school,shelter,skylight,social_facility,splash_pad ^
  --tf reject-ways amenity=storage,storage_rental,studio,taxi,theatre,Tobogganing ^
  --tf reject-ways amenity=toilets,university,vent,waste_disposal ^
  --tf reject-ways amenity=waste_transfer_station,yacht_club ^
  --used-node --wb 2_toronto_clipped_filtered_1.osm.pbf
```


## Modifying OSM Networks

There are two ways that we know of to modify OSM networks.

The preferred way will be for City staff to make modifications directly on the OpenStreetMap website. This will allow changes made by City staff to be available to all users, and thus contribute to this project. The [City of Toronto Style Guide](#City_of_toronto_osm_style_guide) is currently being developed to ensure consistent coding standards by City staff.

For internal changes, namely ones that are not meant to be viewable by the public, it is possible to modify the OSM network in XML format using a text editor. While these files can be very large, we have found the VSCode is capabable of opening an XML file of Toronto and surrounding regions. You can use [Osmosis](#osmosis) section for more details on this tool to convert the OSM network to XML format for editing, and then back to the PBF format for use in OpenTripPlanner or r5py. 

Using Osmosis to convert between PBF and XML formatted network can be done as follows:

```console
Osmosis ^
  --rb [PBF file] --write-xml [XML file]
```
or
```console
Osmosis ^
  --read-xml [XML file] --wb [PBF file]
```