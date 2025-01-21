# accessopp: Access to opportunities calculator

*Access to Opportunities* is a measure of people's ability to reach desired services and activities, which together are called *opportunities*. Given that accessing opportunities is the goal of most travel, this should be a primary focus of transport planning and urban design. [(Litman)](#Litman 2) 

> [!NOTE]
> *Access to Opportunities* is also called *Accessibility* by many people. The term access to opportunities is used here to avoid confusion with providing physical access to infrastructure and places, which is a more common usage of the term Accessibility. 

*accessopp* is a library that provides a set of tools to assist in calculating to opportunities by different travel modes, in particular walking, cycling and by public transit. This library is designed to support analyses being conducted by City of Toronto staff, and hence most of the instructions are designed for City of Toronto users, and all examples and instructions are from Toronto. Others are also welcome to use this repository.

There are two main components to calculating access to opportunities:
1. Calculating a travel time matrix between origins and the desired services or activities. 
2. Using the travel time matrix to compute a measure of access to opportunities.

There are currently three tools that are supported to calculate travel time matrices: [*Open Trip Planner*](#OTP), [*r5py*](#r5py) and [*Valhalla*](#Valhalla). Users can also provide their own travel time matrices into the access to opportunities calculators. Such sources could be from travel demand models such as the GTAV4 model used for long-term forecasting in the region, or other sources such as from Google Maps.

This documentation is organized as follows:
* *Installation*: Describes installing the base Python environment, and also any third-party packages that can be used to calculate the travel time matrix.
* *Calculating travel time matrices*: Describes how to use the *wrapper* tools in this library that are designed to help users use either *Open Trip Planner*, *r5py* or *Valhalla* to easily create travel demand matrices using the list of origins and destination points, an [*OpenStreetMap*](#OSM) (OSM) network, transit schedules (for public transit access) and other optional inputs. 
* *Calculating access to opportunities*: This repository allows the ability to calculate a variety of different access to opportunity measures, which are outlined in this section.
* *Additional information*: Consolidates supporting information that may be useful when performing this work, such as downloading, trimming and cleaning OSM networks and accessing regional transit schedules.



## References
<a id="Litman"></a>Litman, Todd. *Evaluating Accessibility for Transport Planning: Measuring People’s Ability to Reach Desired Services and Activities*, Victoria Transport Policy Institute, 2022.

<a id=OSM></a> OpenStreetMap: https://www.openstreetmap.org/about

<a id=OTP></a> OpenTripPlanner: https://www.opentripplanner.org/

<a id=r5py></a> *r5py*: https://r5py.readthedocs.io/en/stable/index.html

<a id=Valhalla></a> Valhalla: https://valhalla.github.io/valhalla/</a>

