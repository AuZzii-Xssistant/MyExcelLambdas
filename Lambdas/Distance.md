# Distance

## Description

Calculates the distance (based on the Haversine formula) between two sets of coordinates with four required arguments (latitude 1, longitude 1, latitude 2, longitude 2) and an optional argument for returning in miles or kilometers (default/FALSE=kilometers).

## Formula

```excel
=LAMBDA(FromLatitude,FromLongitude,ToLatitude,ToLongitude,[InMiles],IF(ISOMITTED(InMiles),1,IF(InMiles,100000/160934,1))*IFERROR(ACOS(COS(RADIANS(90-FromLatitude))*COS(RADIANS(90-ToLatitude))+SIN(RADIANS(90-FromLatitude))*SIN(RADIANS(90-ToLatitude))*COS(RADIANS(FromLongitude-ToLongitude)))*6371,0))
```

