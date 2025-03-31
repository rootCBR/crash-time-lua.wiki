# Members

## `Scenario`

Type: `string`  
Mandatory: yes  

Name of the scenario to load from the `Scenarios` directory.


## `RaceMode`

Type: `string` or `number`  
Mandatory: no  
Default: last used  

Name or index of the game mode.

### Valid values

| Number | String |
| --- | --- |
| 1 | SingleRace |
| 2 | Training |
| 3 | Waypoint |
| 4 | Checkpoint |
| 5 | TrackCheckpoint |
| 6 | FreeRide |
| 7 | KORace |
| 8 | FoxHunting |
| 9 | Rallye |
| 10 | TestDrive |
| 11 | MarginTime |
| 12 | MarginSpace |
| 13 | Destroy |
| 14 | HitCount |
| 15 | Stop |
| 16 | Contact |
| 17 | Speed |
| 18 | BrakeFail |
| 19 | WayPointFree |
| 20 | FreeMode |

## `Track`

Type: `number`  
Mandatory: no  
Default: `1`  

For race modes: Index of the race track. Must match one of the scenario's `trk` files, e.g. `Scenarios\Autobahn\V1\Tracks\Autobahn_01.trk`.  
For free roam mode: Index of the start location waypoint. Must match one of the waypoints defined in the scenario's `wyp` file, e.g. `Scenarios\Autobahn\V1\Tracks\Autobahn.wyp`.  

## `Laps`

Type: `number`  
Mandatory: no  
Default: `1`  

For race modes: Number of laps that have to be completed.

## `Cars`

Type: `table`  
Mandatory: yes  

A table defining parameters for a maximum of 16 cars (minimum 1). Each item is a `Car` table with a `number` key starting at 0.