# Overall results

Here are the results with points spaced 0.1 miles apart (3,648,916 total points):

|Drone Speed (mph)|Percent Covered|
|-----------------|---------------|
|0                |27.36130%      |
|5                |27.36292%      |
|10               |27.37980%      |
|15               |27.42987%      |
|20               |27.57172%      |
|25               |28.02084%      |
|30               |29.25948%      |
|35               |31.83647%      |
|40               |36.08063%      |
|45               |41.72275%      |
|50               |48.09286%      |
|55               |54.54595%      |
|60               |60.76248%      |
|65               |66.45793%      |
|70               |71.51214%      |
|75               |75.97887%      |
|80               |79.90532%      |
|85               |83.34678%      |
|90               |86.31015%      |
|95               |88.86582%      |
|100              |91.02821%      |
|105              |92.85196%      |
|110              |94.35473%      |
|115              |95.58515%      |
|120              |96.55909%      |
|125              |97.30605%      |
|130              |97.88630%      |
|135              |98.34833%      |
|140              |98.73064%      |
|145              |99.02894%      |
|150              |99.27030%      |
|155              |99.44797%      |
|160              |99.57083%      |
|165              |99.66256%      |
|170              |99.73082%      |
|175              |99.78429%      |
|180              |99.82905%      |
|185              |99.86725%      |
|190              |99.90118%      |
|195              |99.92891%      |
|200              |99.94982%      |

Graph going from 0-100mph:

<img src="https://github.com/ChaosNuggets/Percent-Covered-By-Ambulances-And-Drones/blob/master/DocumentationMedia/Results/0-100mph_graph.png" alt="0 to 100 mph graph" width="600"/>

Graph going from 0-200mph:

<img src="https://github.com/ChaosNuggets/Percent-Covered-By-Ambulances-And-Drones/blob/master/DocumentationMedia/Results/0-200mph_graph.png" alt="0 to 200 mph graph" width="600"/>

Alternatively, here is a google sheet with the results and the graphs: https://docs.google.com/spreadsheets/d/1J-o6XM3eHwT_yFE3fLCoplEnLnVJNQfRHf6BFYmB7KM/edit?usp=sharing.

Note that since this is a **land**-based calculation, this does not accurately reflect the percentage of **people** covered by various drone speeds. It is especially inaccurate in measuring this since police stations are usually centered around more heavily populated areas. If you wanted to make it more accurate in measuring this, you could do something like [testing the number of buildings covered]().

# Images

This is what the point map looks like. It looks very tall because the characters are rectangles as opposed to squares. The points are spaced 1 mile apart and the drone speed is 25mph.

What each character corresponds to:
* blank spaces - the region outside Indiana
* 'O' - points that are not covered
* '.' - points covered by an ambulance
* ',' - points covered by a drone
* ';' - points covered by both ambulances and drones

<img src="https://github.com/ChaosNuggets/Percent-Covered-By-Ambulances-And-Drones/blob/master/DocumentationMedia/indiana_point_map.png" alt="Indiana point map" width="1000"/>

Here's an image created in Matlab using the [35 mph result](https://github.com/ChaosNuggets/Percent-Covered-By-Ambulances-And-Drones/blob/master/PercentCoveredByAmbulancesAndDrones/Points/35mph.csv) in the [points folder](https://github.com/ChaosNuggets/Percent-Covered-By-Ambulances-And-Drones/tree/master/PercentCoveredByAmbulancesAndDrones/Points). Note that this used the old Indiana border so it's kind of wack on the south side. Also note that this used the old code where we didn't adjust the max time the ambulance could drive.

<img src="https://github.com/ChaosNuggets/Percent-Covered-By-Ambulances-And-Drones/blob/master/DocumentationMedia/indiana_matlab.png" alt="Indiana matlab image" width="1000"/>