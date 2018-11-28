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

