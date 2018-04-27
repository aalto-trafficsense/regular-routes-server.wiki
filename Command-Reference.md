_Obsolete: The maintenance commands have been moved to regularroutes-scheduler and are no longer available as REST calls. The dev-server is normally not even installed. Not deleting the page yet, as there may be some links pointing to it._

# Command Reference

Prefix all commands with `http://address.of.server`. The server commands used exclusively by the mobile client are excluded from the list.

The REST api commands available on the _regular-routes-server_ are:

* `/api/maintenance/duplicates`: Remove duplicate points from device_data. Reports the number of duplicates removed. Executed daily as a cronjob by the default installation.
 
* `/api/maintenance/snapping`: Snaps new GPS points from device_data to closest waypoints. Reports the number of points snapped. Executed daily as a cronjob by the default installation.

Additional commands on the dev path (since Jan 7th 2016) are:

* `/dev/visualize/<device_id>`: Show the routes of <device_id> on a map. The date is selected by a date picker.

The colors of route points are based on the detected activity as follows:

    ON_BICYCLE: green (#008c58)
    ON_FOOT / WALKING: green (#20ac29)
    RUNNING: green (#add500)
    IN_VEHICLE: red (#dd0020)
    TILTING: blue
    STILL: white
    UNKNOWN: gray
    Unrecognized activity: black

* `/dev/predict/<device_id>`: Show the 5-, 15- and 30-minute predicted points of <device_id> on a map.

* `/dev/waypoints`: Show all waypoints on the map.

* `/dev/csv/`: Return device_data in CSV format. _Warning: Can get pretty large!_

* `/dev/csv/<page>`: Return the specified <page> (number) of the device_data in CSV format.

* `/dev/csv/waypoints`: Return the waypoints database (id, longitude, latitude) in CSV format.

