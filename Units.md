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


## Unit Managers
While units function independent of the UN(Unit Manager) they cannot delegate actions (ie: having a unit provide covering fire for an attacking unit). The UN is responsible for tracking and controlling these relations.

#### Tasks
To make sure groups of units dynamically act together the UN will only allow a certain number of units to do certain tasks:
- melee
- firing
- accurate firing
- taking cover
- moving

#### Signals
Signals force a units behavior tree force or block a certain branch. Signals like find will force the unit to find, even if that object is out of view distance
- ignore `<Unit>`
- ignore all
- find `<GameObject> <track> <focusLevel>` 
