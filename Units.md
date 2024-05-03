## Units
Unit refers to any object that needs global relations to other objects, ie: npc's, enemy's, player, wildlife, etc

## Types
types define different types of unit behavior trees and are divided into three classes

#### Low level Zombies and NPC's
Units do not ask for tasks from the the Unit Manager are classified as low level. These are simple enemy that act on their own

#### High Level: Soldiers
Units that talk back and forth with the Unit Manager are classified as high level. That can take actions such as dividing tasks between groups causing more dynamic behavior and making the game harder for the player 

#### Unique Level: Boss's and Important Characters
If a unit needs behaviors that cannot come from a high or low level tree, they are classified as Unique. These units take longer to make as they must be written from scratch but can also be the most dynamic


## Factions
> The default Faction is simply "Unit" which is neutral with every other faction
>
Unit Factions help decide how units interact with each other. Factions can have either a positive, neutral, or negative relation to another.


## Unit Script
#### Variables
Serialized:
- `string title` names are separated by commas and go "Last, First, Middle"
- `string faction` name of the faction
- `bool isInteractable` if the player can open a dialog or menu with the Unit
- `Sprite sprite` sprite of the Unit

Unit Manager (High Level):
- `(Unit, int) leaderState` the leader Units script and leading level
- `int currentTask` what task the Unit is currently preforming
- `List<Unit> ignore` list of Units to ignore
- `bool ignoreAll` if the Unit should ignore all
- `GameObject find` what gameobject the Unit should path twords
- `bool stealth` if the unit should stay in sneak/crouch mode while preforming tasks


## Unit Managers
While units function independent of the UN(Unit Manager) they cannot delegate actions (ie: having a unit provide covering fire for an attacking unit). The UN is responsible for tracking and controlling these relations.

#### Tasks
To make sure groups of units dynamically act together the UN will only allow a certain number of units to do certain tasks:
- Melee : 1
- Fire : 2
- Cover Fire : 3
- Move : 4
- Take Cover : 5

#### Signals
Signals force a units behavior tree force or block a certain branch. Signals like find will force the unit to find, even if that object is out of view distance. Unlike tasks multiple signals can be active at once
- ignore unit `<Unit>`
- ignore all
- find `<GameObject> <track> <focusLevel>`
- stealth
