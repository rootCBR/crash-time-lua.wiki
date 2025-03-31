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

A table defining parameters for a maximum of 16 cars (minimum 1). Each item is a `CarParams` table with a `number` key starting at 0.

## `CarParams.Car`

Type: `number`  
Mandatory: no  
Default: `1`  

Index of the car to be used. Must match one of the IDs in the `automodelle` database table.

## `CarParams.Color`

Type: `number`  
Mandatory: no  
Default: depends on the car  

Index of the car color to be used.

### Valid values

| Index | Car Color |
| --- | --- |
| 0 | Black |
| 1 | White |
| 2 | Silver |
| 3 | Light Blue |
| 4 | Dark Blue |
| 5 | Red |
| 6 | Dark Red |
| 7 | Yellow |
| 8 | Orange |
| 9 | Green |

## `CarParams.Mode`

Type: `number`  
Mandatory: no  
Default: `0`  

Car mode.

### Valid values

| Index | Name |
| --- | --- |
| 0 | normal |
| 1 | invisible |
| 2 | idle |