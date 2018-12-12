# Welcome to the Legacy wiki!
* [1) What is Legacy?](#1-what-is-legacy)
   * [1.1) Overview](#11-overview)
   * [1.2) Technology Stack](#12-technology-stack)
   * [1.3) Milestones](#13-milestones)
* [2) Gameplay](#2-gameplay)
   * [2.1) Description](#21-description)
   * [2.2) Flow Diagram](#22-sequence-diagram)
   * [2.3) Class Diagram](#23-class-diagram)
   * [2.4) Sequence Diagram](#24-sequence-diagram)
* [3) Environment](#3-environment)
   * [3.1) Description](#31-description)
   * [3.2) Use Case Diagram](#32-use-case-diagram)
   * [3.3) Functional Requirements](#33-functional-requirements)
* [4) Enemies](#4-enemies)
   * [4.1) Seek and Destroy](#41-seek-and-destroy)
   * [4.2) Ranged Attacker](#42-ranged-attacker)
   * [4.3) Functional Requirements](#43-functional-requirements)
* [5) Legacy Weapons](#5-legacy-weapons)
   * [5.1) Overview](#51-overview)
   * [5.2) Use Case Diagram](#52-use-case-diagram)
   * [5.3) Functional Requirements](#53-functional-requirements)
* [6) User Interface](#6-user-interface)
   * [6.1) Functional Requirements](#61-functional-requirements)
* [7) Nonfunctional Requirements](#7-nonfunctional-requirements)
 

# 1) What is Legacy?
## 1.1) Overview
Legacy is a 2d action rogue-like dungeon crawling game, where players battle through randomly generated rooms to find new weapons and loot to help them in their quests. Players will upgrade their weapons to add to the legacy of the weapon. Upon death the players weapon will be taken and stored in our legacy system.
## 1.2) Technology Stack
* Game Development Platform: Unity (Version 2018.2.14f1)
* Languages: C Sharp and Python 3.6 and PythonAnywhere and Flask
* IDE: Visual Studio
* Software Development Platform: Github
## 1.3) Milestones
| Due Date      |   Milestone   |  Status  |
| ------------- | ------------- | -------- |
| 10/11  | Pre Production Documentation | Completed |
| 10/23  | Core Function Prototypes     | Completed |
| 11/6   | Minimal Viable Product       | Completed |
| 11/29  | Alpha                        | In Progress |

## 1.4) Non-Functional Requirements


# 2) Gameplay
## 2.1) Description
The user controls a 2d player character that is able to interact with other characters and world elements. The player will navigate through various levels of the game in order to obtain rare weapons, and armor which will allow them to fight stronger enemies and face more difficult challenges on their quest to become the best.
## 2.2) Flow Diagram
![](https://github.com/zdayscott/Legacy/blob/Feature_1.1.1/GameplayDiagram.png)
## 2.3) Class Diagram
![](https://github.com/zdayscott/Legacy/blob/master/LegacyClassDiagram.png)
## 2.4) Sequence Diagram
![](https://cdn.discordapp.com/attachments/489208202962141195/522242839514710031/SequenceDiagram.png)
# 3) Environment
## 3.1) Description
The level design of the game will be structured as a tower based level system. Each level is comprised of randomly generated rooms where the player will progress through finding loot, fending off various monsters and surviving the treacherous dungeons. The player will have to navigate through each room until they are met with a formidable foe guarding the door leading to the next level. Defeating this boss is your key into progressing through the game and obtaining advantageous loot will prove to be helpful along your journey.
Each room will have the players and enemies travel in a grid based system. Each room will be randomly generated as the player navigates through the level. The rooms will be different than the last but will mainly include enemies, traps and sometimes loot. 
## 3.2) Use Case Diagram
![Legacy System Use Case Diagram](https://cdn.discordapp.com/attachments/509175643020460037/520050653167353897/UML_Legacy_Level_Design_1.png)
## 3.3) Functional Requirements
### FR_Env_3.1)
TITLE: Spawn Room

DESC: This room will be where the player spawns when entering each level. This room in relation to the others will be in the center of the level while various other rooms will randomly spawn around it.

RAT: In order for the player to spawn into the game

DEP: None

### FR_Env_3.2)
TITLE: Random Room

DESC: This room will primarily be the filler rooms of the level. Each room will have a random probability of spawning up to 3 adjacent rooms around it. Each room will vary in environment from enemy spawns to special loot probability. The player will have to traverse through these rooms in order to access the boss room and to proceed to the next level.

RAT: In order for the player to enhance their skills either through weapon levels or physical player enhancements.

DEP: FR_Env_3.1

### FR_Env_3.3)
TITLE: Spawn Room and Random Room should be able to spawn a set of random rooms

DESC: The spawn room should be able to spawn random rooms so that random rooms could be able to spawn other sets of random rooms, this is so that the player would be able to generate experience and obtain loot and equipment as they progress through a level.

RAT: In order for the player to obtain experience and equipment.

DEP: FR_Env_3.1 - FR_Env_3.2

### FR_Env_3.4)
TITLE: Boss Room

DESC: This room will house an Elite Boss Enemy Type where the player will have to defeat in order to obtain specialized loot and access to the next level. This room’s position in relation to other rooms will be primarily towards the edge of the level where no other rooms besides the room that access the boss room are connected.

RAT: In order for the player to proceed to the next level.

DEP: FR_Env_3.1

# 4) Enemies
## 4.1) Seek-and-Destroy
This enemy will relentlessly attack any player in its range. It should be only slightly slower than the player as 
to challenge the player but still leave an avenue for escape.

## 4.2) Ranged Attacker
The ranged attacker will avoid the player while lobbing shots. The accuracy of these shots should be able to scale 
with the difficulty of the room. A dangerous foe and as such should be prioritized.

## 4.3) Functional Requirements:

### FR_EIA_4.1)
TITLE: Find Target

DESC: Quickly search area to find if player is within range.

RAT: If player is in range then attack otherwise stay idle

DEP: None

### FR_EIA_4.2)
TITLE: Pathfind to Target

DESC: Find the optimal path to from the object's current location to the target destination.

RAT: If the object needs to move, it needs to do so in the most appropriate manner.

DEP: 4.1

### FR_EIA_4.3)
TITLE: Attack

DESC: If target is within range, perform attack action.

RAT: Once the target is in range the attack may be attempted 

DEP: 4.1

### FR_EIA_4.4)
TITLE: Take Damage

DESC: If object is damaged by another object, update current health to reflect. If current health is less than 0 destroy the object.

RAT: The object must react appropriately to incoming damage.

DEP: None

# 5) Legacy Weapons
## 5.1) Overview
Weapons will be were the legacy aspect comes from. Each weapon will have a unique story that is crafted from the players that have wielded it in the past. The Legacy system will be comprised of a block-chain system that will store the individual efforts that each player has put into the weapon. When a new weapon is added to the Legacy system a chain will be created for the weapon. When any player discards the weapon, their stats and story will be added as a block in the chain. The weapon will then be sent to another players game as loot. This new player will be able to upgrade the weapon beyond the max capabilities of their predecessor, thus allowing the loot of the game to grow and evolve with the player base. In this way Legacy seeks to create a lore that is influenced and expanded by the community.
## 5.2) Use Case Diagram
![Legacy System Use Case Diagram](https://github.com/zdayscott/Legacy/blob/master/LegacySystem_usecase.png)
## 5.3) Functional Requirements:

### FR_LS_5.1)
TITLE: Write Weapon to Json File

DESC: To save the weapon it must be converted to a Json format

RAT: For transport to the Legacy Server

DEP: None

### FR_LS_5.2)
TITLE: Register New Weapon

DESC: When a new weapon is sent to be added to the Legacy system it must be registered within the system and assigned a blockchain

RAT: For serialization of the weapons and initialization of the Chain

DEP: 5.1

### FR_LS_5.3)
TITLE: Store Weapon in Server

DESC: The current stats of the weapon must be saved and stored on the server. This process will also grade the weapon to weight its loot chance.

RAT: When a Weapon is not being utilized by a game, it must be stored in a offsite server.

DEP: 5.2

### FR_LS_5.4)
TITLE: Find Weapon

DESC: When a game is started, the client will attempt to connect to the server. If successful the client will compare its loot table with the server’s current stored weapons and if there is a new weapon that is not on the current client loot table, the new weapon will replace a new weapon. If there are any stored player weapons they will be stored on the server during this task.

RAT: Core functionality of the legacy system. Finding the weapons and keeping the loot table fresh will be key to the gameplay experience.

DEP: 5.3

### FR_LS_5.5)
TITLE: Import weapon to Client Game

DESC: If a new weapon is found within the server the weapon will be imported to the clients loot table. This will usually require a weapon from the current client loot table to be exported to the server.

RAT: This will act as the link between the client’s database and the server database

DEP: 5.2, 5.3, 5.4

# 6) User Interface
## 6.1) Functional Requirements
### FR_UI_6.1
TITLE: Menu Button

DESC: The main menu

RAT: This will be where various game options are located

DEP: None

### FR_UI_6.2
TITLE: Map Frame

DESC: Map of the level

RAT: This will be where the map is contained

DEP: 6.1

### FR_UI_6.3
TITLE: Character Frame

DESC: Character stats, weapon, and inventory will be visible here

RAT: This will be where the character stats, weapon, and inventory are contained

DEP: 6.1

### FR_UI_6.4
TITLE: Escape Button

DESC: Exits the game

RAT: Allows the player to leave game

DEP: 6.1

### FR_UI_6.5
TITLE: Experience Bar

DESC: Where a players experience is located

RAT: Allows the player to see their experience

DEP: None

### FR_UI_6.6
TITLE: Health Bar

DESC: Where a players health bar is located

RAT: Allows the player to see their current health

DEP: None

### FR_UI_6.7
TITLE: Minimap

DESC: Where the minimap is located

RAT: Allows the player to see a smaller version of the map

DEP: None

# 7) Nonfunctional Requirements
### NFR 7.1
TITLE: Minimum Framerate

DESC: Minimum playable frame rate of 15

RAT: If the game has too low a framerate the player will not be able to play

DEP: None

### NFR 7.2
TITLE: Usability

DESC: The game must be easy to understand and the player must be able to differentiate between different enemy types and the boss

RAT: If the player does not know what is going on they will not be able to enjoy the game

DEP: None

### NFR 7.3
TITLE: Response Time

DESC: The game must be able to respond in .5 seconds

RAT: If it takes to long for an action to occur the player will get bored

DEP: None




