AMoDSim collects data during its execution and produces a set of results that enable statistical analysis related to both the point of view of the provider and of users.

## Provider-related metrics
Regarding the provider viewpoint, AMoDSim provides the following information per-vehicle:

### Traveled Distance
This statistic shows how many kilometers has been traveled by each vehicle.

**Details**
 ```
Name:       traveledDistance
Type:       vector (double)
Size:       same as the number of vehicles
Unit:       km
Stats:      count, min, max, mean, std.dev, median, 95th percentile 
```

### Passengers on board
Count the number of passengers in each vehicle at the snapshot time. An entry in the vector is the number of passengers on board in a specific vehicle.

**Details**
 ```
Name:       passengersOnBoard
Type:       vector (double)
Size:       same as the number of vehicles
Unit:       none
Stats:      count, min, max, mean, std.dev, median, 95th percentile 
```

### To drop-off requests
Number of picked-up requests but not yet dropped-off at the snapshot time. An entry in the vector is the number of requests that should be dropped-off by a specific vehicle.

**Details**
 ```
Name:       toDropoffRequests
Type:       vector (double)
Size:       same as the number of vehicles
Unit:       none
Stats:      count, min, max, mean, std.dev, median, 95th percentile 
```

### To pick-up requests
Number of requests not yet picked-up by the vehicles. An entry in the vector is the number of requests that should be picked-up by a specific vehicle.

**Details**
 ```
Name:       toPickupRequests
Type:       vector (double)
Size:       same as the number of vehicles
Unit:       none
Stats:      count, min, max, mean, std.dev, median, 95th percentile 
```

### Requests assigned per vehicle
Total requests assigned to the vehicles. An entry in the vector is the total number of requests assigned to a specific vehicle. It includes also the "toPickup" and "toDropoff" requests.

**Details**
 ```
Name:       requestsAssignedPerVehicle
Type:       vector (double)
Size:       same as the number of vehicles
Unit:       none
Stats:      count, min, max, mean, std.dev, median, 95th percentile 
```

### Travel*-Time
This is a set of statistics that collect the idle time and the travel time with "x" passengers of the vehicles:
*  Travel-1-Time is the IDLE time
*  Travel0-Time is the travel time without passengers on board
*  Travel1-Time is the travel time with one passenger on board
... 

The set size depends on the number of seats of the vehicles. Each statistic in the set is a vector where an entry is the travel time related to a specific vehicle.

**Details per statistic**
 ```
Name:       travel*-time
Type:       vector (double)
Size:       same as the number of vehicles
Unit:       minute
Stats:      count, min, max, mean, std.dev, median, 95th percentile 
```

## Users' requests-related metrics
### Trip length
The length of the submitted trip requests. An entry in the vector is the length of a specific trip.

**Details**
 ```
Name:       trip_distance
Type:       vector (double)
Size:       same as the number of dropped-off requests
Unit:       km
Stats:      count, min, max, mean, std.dev, median, 95th percentile 
```

### Total Requests
Total trip requests that the system has received and assigned to the vehicles.

**Details**
 ```
Name:       totrequests
Type:       scalar (double)
Unit:       none
```

### Rejected Requests
Total trip requests that can not be served by the system.

**Details**
 ```
Name:       uRequests
Type:       scalar (double)
Unit:       none
```

### Pending Requests
Total trip requests that the system is processing at the snapshot time.

**Details**
 ```
Name:       pendingRequests
Type:       scalar (double)
Unit:       none
```

## User-related metrics

### Waiting time
Time that a customer spends in the pick-up location waiting for the vehicle. An entry in the vector is the waiting time related to a specific Trip request.

**Details**
 ```
Name:       waitingTime
Type:       vector (double)
Size:       same as the number of picked-up requests
Unit:       minutes
Stats:      count, min, max, mean, std.dev, median, 95th percentile 
```

### Actual trip time
Actual time that the passengers spent in the vehicle. An entry in the vector is the actual time that a passenger spent in the vehicle.

**Details**
 ```
Name:       actualTripTime
Type:       vector (double)
Size:       same as the number of dropped-off requests
Unit:       minutes
Stats:      count, min, max, mean, std.dev, median, 95th percentile 
``` 

### Stretch
Ratio between the ideal trip time and the actual one. An entry in the vector is the stretch related to a specific trip.

**Details**
 ```
Name:       stretch
Type:       vector (double)
Size:       same as the number of dropped-off requests
Unit:       none
Stats:      count, min, max, mean, std.dev, median, 95th percentile 
```