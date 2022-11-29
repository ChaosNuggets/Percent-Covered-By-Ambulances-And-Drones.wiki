The simulation is split into 2 programs: [Download Data](#download-data) and [Calculate Coverage](). There is a third program called [Clean Isochrones]() which is not used in the simulation but is instead used for displaying some polygons for presentation purposes.



# Download Data
In order to see what is reachable and what is not reachable by an ambulance in 5 minutes, we use the [Mapbox Isochrone API](https://docs.mapbox.com/api/navigation/isochrone/). This API takes in a starting point and a driving time and returns a polygon that encloses the region that is reachable within the given driving time. In the simulation, we use 567 police stations across Indiana as the starting points, and 5 minutes for the driving time. In order to download the data, we use [libcurl](https://curl.se/libcurl/c/).

Here's a flowchart of the program:

