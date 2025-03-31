# Overview

Mission scripts in Crash Time games exist as compiled Lua files in the `Missions` directory with the custom extension `*.lc`. They can be decompiled using unluac. The games can however read uncompiled Lua script files.

## Getting Started

The basic layout of a mission script in Crash Time 5 looks as follows.

```lua
StartParams = {
  Scenario = "Autobahn",
  Track = 2,
  RaceMode = "FreeMode",
  Cars = {
    [0] = {
      Car = MissionData.StartCarIndex,
      Name = "Player",
      Mode = 2,
      BodyVl = 3,
      BodyVl = 2,
      AutoSetBackEnabled = false
    }
  },
  Traffic = 50
}
function OnLoadingDone()
  Engine.ClearObjects()
  RaceInfos:SetCountdown(0)
end
```
### StartParams
The `StartParams` global table is mandatory and defines the basic settings for this mission, such as:
* the scenario
* the game mode (free roam, single race, etc.)
* the start location (for free roam) or track (for races)
* the amount of traffic
* the cars and their respective settings

### OnLoadingDone
The `OnLoadingDone` function is one of a number of engine callbacks and serves as the entry point for the mission scripting.