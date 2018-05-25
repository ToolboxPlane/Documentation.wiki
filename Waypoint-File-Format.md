The waypoint file is a json file, the main structure is an array of all waypoints.
Each waypoint consists of a latitude, a longitude, an altitude, the maximum distance to the waypoint (all numbers),
and a boolean wheter the plane is allowed to land.

### Example
```
[
  {
    "lat": 0,
    "lon": 0,
    "altitude": 17,
    "maxDelta": 5,
    "landingAllowed": false
  },
  {
    "lat": 0,
    "lon": 0,
    "altitude": 17,
    "maxDelta": 5,
    "landingAllowed": false
  }
]
```
