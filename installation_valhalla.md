# Getting ready to run *Valhalla* routing

This installation step is only required if a user is looking to compute travel time matrices using r5py.

## Background about Valhalla

[Valhalla](https://github.com/valhalla/valhalla) is an open-source routing engine and accompanying libraries for use with OpenStreetMap data, which provides convenient tools to calculate travel-time matrices. At the time of writing, there is a particular interest in testing *Valhalla* for calculating walk and bike travel time matrices as it provides additional features important to the travellers such as elevation changes. 

> [!WARNING]
> We have had issues in running *Valhalla* bicycle routing on small networks and have flagged this to their team. We have also not developed Valhalla transit routing front-end into the *accessopp*. This will be made available in a future release if there is interest.

## Install Docker Desktop
The [Valhalla readme](https://github.com/valhalla/valhalla?tab=readme-ov-file#installation) recommends running Valhalla using Docker, hence this is the approach used in *accessopp*, which automatically builds and runs Docker containers as part of its *Valhalla* wrapper. 

It is required to download and install [Docker Desktop](https://www.docker.com/products/docker-desktop/)

> [!NOTE]
> Docker Desktop installation requires admin privileges. For City of Toronto employees, contact IT after downloading 

This is the only installation step required. *accessopp* will create the Docker container in which Valhalla will be run. More information is available in the [Creating travel time matrices using Valhalla](ttmatrices_valhalla).