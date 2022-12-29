For an overview of the simulation works, check out the [programs section](#programs). If you want to know how some of the specific algorithms in the programs work, check out the [algorithms section](#algorithms).



# Programs
The simulation is split into 2 programs: [Download Data](#download-data) and [Calculate Coverage](#calculate-coverage). There is a third program called [Clean Isochrones](#clean-isochrones) which is not used in the simulation but is instead used for displaying some polygons for presentation purposes.


## Download Data
In order to see what is reachable and what is not reachable by an ambulance in 5 minutes, we use the [Mapbox Isochrone API](https://docs.mapbox.com/api/navigation/isochrone/). This API takes in a starting point and a driving time and returns a polygon that encloses the region that is reachable within the given driving time. In the simulation, we use 567 police stations across Indiana as the starting points, and 5 minutes for the driving time. We get the police station coordinates from [this website](https://koordinates.com/layer/108466-indiana-police-stations/data/), and use [this google sheets plugin](https://workspace.google.com/marketplace/app/geocode_by_awesome_table/904124517349) to convert the addresses we get from the website to coordinates. In order to download the data, we use [libcurl](https://curl.se/libcurl/c/).

Here's a flowchart of the program:

<img src="https://github.com/ChaosNuggets/Percent-Covered-By-Ambulances-And-Drones/blob/master/DocumentationMedia/Flowcharts/download_data.png" alt="Download Data Flowchart" width="600"/>

If you look inside of [the raw data folder](https://github.com/ChaosNuggets/Percent-Covered-By-Ambulances-And-Drones/tree/master/PercentCoveredByAmbulancesAndDrones/RawData), all the files are named in the format \[police station number\].json. Inside of [station_coordinates.cpp](https://github.com/ChaosNuggets/Percent-Covered-By-Ambulances-And-Drones/blob/master/PercentCoveredByAmbulancesAndDrones/Code/Include/station_coordinates.cpp), there is an array of all the police station coordinates. The indexes of the police stations correspond to the filenames in the raw data folder. So the first police station's isochrone would be inside 0.json, the second police station's isochrone would be inside 1.json, and so on.

If you want to look at the code, the main function for this program is [here](https://github.com/ChaosNuggets/Percent-Covered-By-Ambulances-And-Drones/blob/master/PercentCoveredByAmbulancesAndDrones/Code/download_data.cpp).


## Calculate Coverage
This program uses the data that we got from the download data program to calculate the percent of land covered by ambulances and drones in 5 minutes. We test various different speeds of drones, starting from 0 mph and incrementing by 5 mph until we hit 200 mph.

Here's a very high-level flowchart of this program:

<img src="https://github.com/ChaosNuggets/Percent-Covered-By-Ambulances-And-Drones/blob/master/DocumentationMedia/Flowcharts/calculate_coverage.png" alt="Calculate Coverage Flowchart" width="600"/>

Let's go through all the processes one by one.
1. extractPolygons: extracts the polygons from [the RawData folder](https://github.com/ChaosNuggets/Percent-Covered-By-Ambulances-And-Drones/tree/master/PercentCoveredByAmbulancesAndDrones/RawData) and returns them as a vector of polygons.
2. [removeConcaveCorners](#remove-concave-corners): removes the inside corners from all the polygons. If you're wondering why we even bother doing this, read [this](#why-do-we-even-do-this-in-the-first-place). Normally we wouldn't write more about this algorithm, but we came up with it ourselves and we can't find any other algorithms about this on the internet so you can click [here](#remove-concave-corners) to learn how it works.
3. fillPointMap: creates a 2d array of 8-bit unsigned integers. These integers represent points across Indiana which are evenly spaced MILES_BETWEEN_POINTS (defined in [point_map.cpp](https://github.com/ChaosNuggets/Percent-Covered-By-Ambulances-And-Drones/blob/master/PercentCoveredByAmbulancesAndDrones/Code/Include/point_map.cpp)) miles apart. All the points outside the Indiana border are set to OUTSIDE (defined in [point_map.cpp](https://github.com/ChaosNuggets/Percent-Covered-By-Ambulances-And-Drones/blob/master/PercentCoveredByAmbulancesAndDrones/Code/Include/point_map.cpp)) and all the points inside the Indiana border are set to NOT_COVERED (defined in [point_map.cpp](https://github.com/ChaosNuggets/Percent-Covered-By-Ambulances-And-Drones/blob/master/PercentCoveredByAmbulancesAndDrones/Code/Include/point_map.cpp)). To determine which points are inside the border and which points are outside, we use [this algorithm](https://www.geeksforgeeks.org/how-to-check-if-a-given-point-lies-inside-a-polygon/). (Beware as the code on this site is incorrect; the onLine function has some incorrect operators. A correct version of the code can be found [here](https://github.com/ChaosNuggets/Percent-Covered-By-Ambulances-And-Drones/blob/master/PercentCoveredByAmbulancesAndDrones/Code/Include/check_if_inside.cpp).)
4. [changeAmbulancePoints](#change-ambulance-points): changes all the points the ambulances can reach in 5 minutes to COVERED_BY_AMBULANCE (defined in [point_map.cpp](https://github.com/ChaosNuggets/Percent-Covered-By-Ambulances-And-Drones/blob/master/PercentCoveredByAmbulancesAndDrones/Code/Include/point_map.cpp)). For more information on how this function works click [here](#change-ambulance-points).
5. drone speed = 0 mph: Set the first drone speed to 0 mph.
6. drone speed <= 200 mph: Whether or not we should stop testing drone speeds
7. [changeDronePoints(drone speed)](#change-drone-points): changes all the points the drones can reach in 5 minutes to COVERED_BY_DRONE or COVERED_BY_BOTH (defined in [point_map.cpp](https://github.com/ChaosNuggets/Percent-Covered-By-Ambulances-And-Drones/blob/master/PercentCoveredByAmbulancesAndDrones/Code/Include/point_map.cpp)). For more information on how this function works click [here](#change-drone-points).
8. calculateCoverage: calculates the percentage of points covered by either ambulances or drones. It does this by looking at the point map, adding the number of points that equal COVERED_BY_AMBULANCE or COVERED_BY_DRONE or COVERED_BY_BOTH, and diving that number by the total number of points.
9. printCoverage: prints the percent covered
10. drone speed += 5 mph: increments the drone speed by 5 mph.

### Unused functions
In addition to this, there are two unused functions in the code:

* savePoints: saves each coordinate in the point map to a csv file in [the Points folder](https://github.com/ChaosNuggets/Percent-Covered-By-Ambulances-And-Drones/tree/master/PercentCoveredByAmbulancesAndDrones/Points). The name of each file is just the current drone speed we are testing in mph.
* printPointMap: prints the point map to the console, with:
   * blank spaces representing the region outside Indiana
   * 'O' representing points that are not covered
   * '.' representing points covered by an ambulance
   * ',' representing points covered by a drone
   * ';' representing points covered by both ambulances and drones\
  An example of what the printPointMap function prints can be found [here]().

If you want to look at the code, the main function for this program is [here](https://github.com/ChaosNuggets/Percent-Covered-By-Ambulances-And-Drones/blob/master/PercentCoveredByAmbulancesAndDrones/Code/calculate_coverage.cpp).


## Clean Isochrones
This program removes the concave corners from the isochrones in [the RawData folder](https://github.com/ChaosNuggets/Percent-Covered-By-Ambulances-And-Drones/tree/master/PercentCoveredByAmbulancesAndDrones/RawData) and then outputs the new isochrone to [the ConvexIsochrones folder](https://github.com/ChaosNuggets/Percent-Covered-By-Ambulances-And-Drones/tree/master/PercentCoveredByAmbulancesAndDrones/ConvexIsochrones).

Here's a flowchart of this program:

<img src="https://github.com/ChaosNuggets/Percent-Covered-By-Ambulances-And-Drones/blob/master/DocumentationMedia/Flowcharts/clean_isochrones.png" alt="Clean Isochrones Flowchart" width="300"/>

If you want to know how the removeConcaveCorners algorithm works, click [here](#remove-concave-corners). If you're wondering why we even bother doing this, read [this](#why-do-we-even-do-this-in-the-first-place).

If you want to look at the code, the main function for this program is [here](https://github.com/ChaosNuggets/Percent-Covered-By-Ambulances-And-Drones/blob/master/PercentCoveredByAmbulancesAndDrones/Code/clean_isochrones.cpp).



# Algorithms
This section covers 4 algorithms:
* [Remove Concave Corners](#remove-concave-corners)
* [Change Ambulance Points](#change-ambulance-points)
* [Change Drone Points](#change-drone-points)
* [Optimizing the Code: Creating a Bounding Box](#optimizing-the-code-creating-a-bounding-box)


## Remove Concave Corners
This algorithm removes all the inside corners from a polygon. So it will transform the polygon like so:

<img src="https://github.com/ChaosNuggets/Percent-Covered-By-Ambulances-And-Drones/blob/master/DocumentationMedia/polygon.gif" alt="Remove Concave Corners Polygon Animation" width="400"/>

Polygons in this code are stored as an array of points, each point corresponding to a corner of the polygon. If we want to find the direction of these points (clockwise or counterclockwise), we can use [this formula](https://stackoverflow.com/questions/1165647/how-to-determine-if-a-list-of-polygon-points-are-in-clockwise-order). If we want to find the direction of 3 points, we can use [this code](https://www.geeksforgeeks.org/orientation-3-ordered-points/). (note that the explanation on this website is wrong, the code is actually using the cross product to determine the orientation) In a convex polygon (no inside corners), the direction of all 3 consecutive points is going to be the same as the direction of the polygon. Thus, if we remove all the points that are causing the 3 consecutive points' directions to be the opposite of the direction of the polygon, we will get a convex polygon.

Here's a flowchart of this algorithm:

<img src="https://github.com/ChaosNuggets/Percent-Covered-By-Ambulances-And-Drones/blob/master/DocumentationMedia/Flowcharts/remove_concave_corners.png" alt="Remove Concave Corners Flowchart" width="700"/>

### Why do we even do this in the first place?
If you take a look at some of the isochrones in [the RawData folder](https://github.com/ChaosNuggets/Percent-Covered-By-Ambulances-And-Drones/tree/master/PercentCoveredByAmbulancesAndDrones/RawData), you will see that they are super tight around roads. So if we are testing a point that is slightly off of the road, it might not be counted as being covered even though it should. This algorithm to remove all the inside corners from a polygon is a quick and dirty way of solving this problem. Better ways to solve this problem are listed [here](), however, they are a lot more difficult to code.

If you want to look at the code, look for the removeConcaveCorners function inside of [remove_concave_corners.cpp](https://github.com/ChaosNuggets/Percent-Covered-By-Ambulances-And-Drones/blob/master/PercentCoveredByAmbulancesAndDrones/Code/Include/remove_concave_corners.cpp).


## Change Ambulance Points
This function tests each point in the point map to see if an ambulance can reach it within 5 minutes. It does this by testing if each point is inside of any of our convex isochrones (for more information about the convex isochrones read [here](#remove-concave-corners)). To determine which points are inside the isochrones and which points are not, we use [this algorithm](https://www.geeksforgeeks.org/how-to-check-if-a-given-point-lies-inside-a-polygon/). (Beware as the code on this site is incorrect; the onLine function has some incorrect operators. A correct version of the code can be found [here](https://github.com/ChaosNuggets/Percent-Covered-By-Ambulances-And-Drones/blob/master/PercentCoveredByAmbulancesAndDrones/Code/Include/check_if_inside.cpp).)

Now when you have over 2 million points in your point map, testing all of them to see if they are inside of each of the 500+ isochrones is going to be over a billion tests. This is not feasible, so we have to do some optimizations in the form of creating a bounding box. You can read about that [here](#optimizing-the-code-creating-a-bounding-box).

Here's a flowchart of this algorithm:

<img src="https://github.com/ChaosNuggets/Percent-Covered-By-Ambulances-And-Drones/blob/master/DocumentationMedia/Flowcharts/change_ambulance_points.png" alt="Change Ambulance Points Flowchart" width="600"/>

If you want to look at the code, look for the changeAmbulancePoints function inside of [calculate_coverage.cpp](https://github.com/ChaosNuggets/Percent-Covered-By-Ambulances-And-Drones/blob/master/PercentCoveredByAmbulancesAndDrones/Code/calculate_coverage.cpp).


## Change Drone Points
This function tests each point in the point map to see if a drone can reach it within 5 minutes, given the drone's speed. With a time and a speed, we can easily calculate the maximum distance a drone can go using the formula `distance = speed * time` (after converting units of course). We can then use the [Haversine formula](https://www.geeksforgeeks.org/program-distance-two-points-earth/) to get the distance between the police station and a point on the point map. If the distance is less than or equal to the maximum distance that the drone can travel, that point can be marked as covered. Repeat for all points in the point map to see which points are covered by that one drone. Repeat for each police station to see which points are covered in all of Indiana.

Now when you have over 2 million points in your point map, testing all of them to see if they are reachable from 500+ police stations is going to be over a billion tests. This is not feasible, so we have to do some optimizations in the form of creating a bounding box. You can read about that [here](#optimizing-the-code-creating-a-bounding-box).

Here's a flowchart of this algorithm:

<img src="https://github.com/ChaosNuggets/Percent-Covered-By-Ambulances-And-Drones/blob/master/DocumentationMedia/Flowcharts/change_drone_points.png" alt="Change Drone Points Flowchart" width="800"/>

If you want to look at the code, look for the changeDronePoints function inside of [calculate_coverage.cpp](https://github.com/ChaosNuggets/Percent-Covered-By-Ambulances-And-Drones/blob/master/PercentCoveredByAmbulancesAndDrones/Code/calculate_coverage.cpp).


## Optimizing the Code: Creating a Bounding Box
Think about this: if a point is 100 miles away from a police station there is no reason to test if an ambulance or drone can reach it within 5 minutes. So if we test all the points in the point map for every police station we are making a lot of unnecessary calculations.

The solution? Create a bounding box around our police station of reasonable size and only test the points inside of the bounding box. As opposed to a polygon, testing which points are inside of a box is easy since our point map is a 2D array. All we need to do is calculate the indexes of the leftmost side of the box, the rightmost side of the box, the highest side, and the lowest side. Then we can use two for loops to iterate from top to bottom, and left to right.

To get the size of the bounding box, we calculate how far an ambulance or drone can travel if it's going in a straight line, at max speed, for 5 minutes. We set the max ambulance speed to 70mph since the highest speed limit in Indiana is 70mph. The max drone speed is just the same as the speed of which we are currently testing. Let's say that the distance turns out to be 5 miles. Then we know that the left side of the bounding box should be 5 miles west of the police station, the right side of the bounding box should be 5 miles east of the police station, the top of the bounding box should be 5 miles north of the police station, and the bottom of the bounding box should be 5 miles south of the police station.

Here's a flowchart of this algorithm:

<img src="https://github.com/ChaosNuggets/Percent-Covered-By-Ambulances-And-Drones/blob/master/DocumentationMedia/Flowcharts/calculate_bounding_box.png" alt="Calculate Bounding Box Flowchart" width="300"/>

If you want to look at the code, look for the calculateBoundingBox function inside of [calculate_bounding_box.cpp](https://github.com/ChaosNuggets/Percent-Covered-By-Ambulances-And-Drones/blob/master/PercentCoveredByAmbulancesAndDrones/Code/Include/calculate_bounding_box.cpp).