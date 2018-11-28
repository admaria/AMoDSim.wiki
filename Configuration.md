As required by Omnetpp, the AMoDSim needs the configuration of the simulation environment by means of a _.ini_ file. Refer to `simulation/omnetpp.ini` as an example.

## Configuration parameters
### Network

| Parameter     | Description
| ------------- |-------------|
| description   | a description about the simulation |
| network       | the network name, e.g. AMoD. A network NED type named as the network name should be created |
| xNodeDistance | distance between crossroads in x axes (_meters_)|
| yNodeDistance | distance between crossroads in y axes (_meters_)|
| height        | number of crossroads in y axes |
| width         | number of crossroads in x axes |

### Fleet of vehicles
| Parameter        | Description
| -------------    |-------------|
| numberOfVehicles | number of autonomous vehicles |
| seatsPerVehicle  | number of seats per vehicle |
| speed            | the cruise speed (_kmph_) |
| acceleration     | the acceleration (_mpss_) |
| boardingTime     | time needed for boarding a passenger (_seconds_) |
| alightingTime    | time needed for alighting a passenger (_seconds_) |

### Trip Requests
| Parameter            | Description
| -------------        |-------------|
| passengersPerRequest | number of passengers per request |
| maxDelay             | the maximum delay allowed per request (_minute_)|
| sendIaTime           | the time between a single trip request submission and the next one. It refers to a single node (_minute_)|
| destAddresses        | the range of nodes to be considered in the drop-off selection. This could allow to focus the requests on a specific network area |
| minTripLength        | the minimum distance between the pick-up and drop-off location (_meters_) |

### Node and Coordinator
| Parameter            | Description
| -------------        |-------------|
| appType              | the nodes' application level type. Only _App_ is allowed |
| isRequestGenerator   | enable specific nodes to submit the requests |
| routingType          | the routing type. It can be 'ManhattanRouting' (works properly only with Grid network) or 'Routing' (works for any network topology) |
| netmanagerType       |  NetworkManager type. It can be 'ManhattanNetworkManager' (works properly only with Grid network) or 'AdaptiveNetworkManager' (works for any network topology) |
| onlineRouting        | enable the online routing (allowed only for AdaptiveNetworkManager) |
| requestAssignmentStrategy | 0 if the minimum cost assignment; 1 if the minimum waiting time assignment |
| coordType | the coordinator type: _RadioTaxiCoord_ or _HeuristicCoord_ |

## Configuration Template
Here is the _.ini_ configuration file template.

```
[General]
sim-time-limit =
num-rngs =
seed-set =
tkenv-plugin-path = ../../../etc/plugins
repeat = 1
[Config Network]
description =
network =
**.n[*].trsubmitter.passengersPerRequest =
**.n[*].trsubmitter.maxDelay =
**.n[*].trsubmitter.sendIaTime =
**.n[*].trsubmitter.destAddresses =
**.n[*].routingType =
**.n[*].appType =
**.n[*].isRequestGenerator =
**.minTripLength =
*.boardingTime =
*.alightingTime =
*.netmanager.numberOfVehicles =
**.n[*].app.seatsPerVehicle =
*.netmanagerType =
*.netmanager.onlineRouting =
*.tcoord.requestAssignmentStrategy
*.coordType =
*.speed =
*.acceleration =
*.xNodeDistance =
*.yNodeDistance =
*.height =
*.width =
result-dir =
```
Note that the single-asterisk wildcard in first position is for matching a single module or parameter name in the path name, while double-asterisk can be used to match several components in the path. For example, **.queue.bufSize matches the bufSize parameter of any module. The single-asterisk in square brackets is to match any index.

### Example
```
[General]
sim-time-limit = ${simHours=4}h
num-rngs = 5 #Random Number Generators: omnet will associate a set of seed to each RNG that we have defined
seed-set = 0 #Use the same seed-set for all simulations
tkenv-plugin-path = ../../../etc/plugins
repeat = 1  #Each configuration set must be run only once

########################################
[Config AMoD_Network]
description = Autonomous Mobility on Demand Simulator
network = AMoD

#######################################
#Node's TRIP REQUEST SUBMITTER Configuration
#######################################
**.n[*].trsubmitter.passengersPerRequest = intuniform(1, 1, 1)
**.n[*].trsubmitter.maxDelay = ${maxdelay=5,10,15}minute
**.n[*].trsubmitter.sendIaTime = exponential(${iatime=228, 114, 57}minute, 0) 
**.n[*].trsubmitter.destAddresses = 99 
**.n[*].trsubmitter.maxSubmissionTime = -1h  #Max request submission time (set < 0 to stop the simulation only when the sim-time-limit has been reached)
**.n[*].routingType = "ManhattanRouting"
**.n[*].isRequestGenerator = true #All nodes generate trip requests
**.minTripLength = 1600m

#######################################
#Node's Application Level Configuration
#######################################
**.n[*].appType = "App"	

#########################
# Network Parameters
#########################
*.boardingTime = 5s
*.alightingTime = 10s
*.netmanager.numberOfVehicles = ${vehicles= 500,1000,1500}
**.n[*].app.seatsPerVehicle = ${seatsPerVehicle= 1, 2} 
*.netmanagerType = "ManhattanNetworkManager"
*.tcoord.requestAssignmentStrategy = 0
*.coordType = "HeuristicCoord"								

*.speed = 35kmph
*.acceleration = 1.676mpss
*.xNodeDistance = 1km	
*.yNodeDistance = 1km
*.height = 10													
*.width = 10												  

result-dir = results/simHours-${simHours}/coordType-Heuristic/maxDelay-${maxdelay}/sendIaTime-${iatime}/vehicles-${vehicles}/seats-${seatsPerVehicle}
```