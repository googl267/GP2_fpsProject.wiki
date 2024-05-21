While units function independent of the UM(Unit Manager) they cannot delegate actions (ie: having a unit provide covering fire for an attacking unit). The UM is responsible for tracking and controlling these relations.

## Unit Manager
#### Tasks
To make sure groups of units dynamically act together, the UM will only allow a certain number of units to do certain tasks.
Tasks:
- Melee, id: 1
- Fire, id: 2
- Cover Fire, id: 3
- Move, id: 4
- Take Cover, id: 5

#### Variables
- `Dictionary<int, Unit> units` list of all Units the UM can talk to
- `Dictionary<int, string> tasksManual` list of task id's and their names

#### Methods
- `void HandleUnitCreate(Unit active)` To be called when a high level unit is created
- `void HandleUnitDestroy(Unit active)` To be called when a unit is removed from the scene