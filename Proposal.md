# Project Overview
[//]: # (This section is an example structure for the proposal to your client.)

[//]: # (This is all sample material in here, to give you an idea on how and what to populate each section with. If you think of other sections or a different document layout, please do use it!)

## Design
[//]: # (How will you meet the client's brief, their expectations, and their requirements.)

### Project Name
Hostile Grounds

### Description
[//]: # (This is the elevator pitch, sell the idea)
Players spawn in a training ground with only 2 guns and some grenades to show off their skills and practice.
When moving around the scene, players will encounter wandering enemies that will look at the player when in range.
Players will have to find and pick up ammo and grenades to restock their supply in order to try and defeat all of the enemies.
This is just the beginning of an amazing FPS game and can be used as a template to expand upon, perfect for gaming classes.

### Begin Date
5th of May 2025

### End Date
1st of June 2025

### Justification
Read the design justification [here](Project-Justification).

---

# High-Level Concept
Hostile Grounds is a fast-paced first-person shooter game set in a basic training grounds area with obstacles. With only one survivor left in the world, the player must train and perfect their skills for what is to come. One powerful soul will control the player and defeat all of the enemies that dare look at them.

## Prototype Gameplay
## **Protagonist**
You suddenly spawn in an unknown area full of obstacles and enemies wandering around, there is only one way out. You are just an average person, but you must practice your shooting skills to defeat all of the enemies and escape successfully.

## **The Enemies**
The enemies are entities that wander around the map and look at the player when the player enters their cone of vision. They will not open fire, as that function will not be implemented in this version.

## **The Player Goal**
To defeat all of the enemies within the enclosed area using any means necessary.

## **Upgrades**
* The player spawns with 2 weapons that they can easily swap between
* There are ammo pickups scattered around the map to increase the ammo in the guns
* There are also grenade pickups scattered around the map

## Inputs & Actions

Player input will be configured using the Unity Input System. The default configuration will be provided for keyboard/mouse & game controller inputs.  Input configuration will be modifiable by the developer.

| Action | Description | Keyboard/Mouse | Controller |
| --- | :--- | --- | --- |
| **SHOOT** | Fires currently selected weapon. | Left Mouse Button | Right Trigger |
| **JUMP** | Character will jump vertically.  If moving at the time, the character will continue to move in that direction while jumping. | Spacebar | A |
| **MOVE** | Character can move forwards, backwards & side to side. | A,S,W,D | Left ThumbStick |
| **LOOK** | Controls both turning of the character on the horizontal axis & vertical angle of view | Mouse movement (y-axis inverted) | Right Thumbstick | 
| **SWITCH WEAPON** | Changes between the two currently selected weapons | E | Y |
| **RELOAD** | Restores ammunition in current weapon to full if at least one magazine of that type is carried, and then magazines is reduced by one. | R | X |
| **THROW**  | Throws a grenade.  | Q | B |

---

## Statement of Works
[//]: # (This section is about managing expectations; list out all of the qualities that will be in the final product)

### Requirements
[//]: # (What are the requirements of the finished project?)
* The client needs the product in 5 weeks.
* The game must be in full 3d
* Two weapons that the player starts with and can switch between
    * A variety of base weapons can be created for the prototype, such as SMGS and sniper rifles
    * Weapons should have limited ammo, with pickups available to increase their ammo
    * The player should reload automatically
* Implement grenade mechanics
    * The player should be able to throw grenades with a specific input
    * The player has a limited number of grenades that can be replenished via pickups
    * The class should allow for easy creation of different grenade types by adjusting the variables such as bounce behaviour, detonation triggers, and area of effect
* The weapons should be general templates with customizable properties within the Unity editor for easy adjustment
* Basic AI enemy features
    * Enemies will patrol by wandering around and following a predefined path
    * Enemies will detect and face the player when entering their cone of vision. This cone of vision should be easily adjusted in the editor
* Aesthetic UI with basic FPS features like health, ammo, and crosshairs
* Responsive player movement, allowing the player to jump. Sprinting and crouching are **not** required
* A start menu and an in-game pause menu are required
* Gameplay should be fast-paced and engaging to keep players immersed
* Individual game rounds should be short to maintain interest
* The game runs smoothly and as intended 
* The game and player should be quick to restart on death
* The player should **not** be able to escape the level geometry into out-of-bounds area, however, obstacles can be added
* Continuous feedback and communication are major points
* Modular and extendable code base to act as a basic FPS template
* Exposed variables within the editor for easy and future adjustments
* People should be drawn to the game by its appearance and design
    * Therefore, the game needs a catchy name and a fun style

### Expectations
[//]: # (What are the client's expectations?)
* The project is delivered on time
* Weekly updates on progress
* Communication with the client when design issues are encountered
* Quality transparent project management
* A pickup spawner is expected to allow ammo and grenade pickups
    * These should either be placed in the level or spawned randomly over time
    * The pickups should be interactable by the player through basic walkover interactions
* Keyboard and mouse are the default controls and should **not** be rebinding keys in-game
* The level should showcase a basic FPS game and does **not** require a quest system
* Asset creation is **not** required
* Does **not** require a melee attack
* Does **not** require audio
* Does **not** require the enemy to shoot back
* Does **not** require high-quality art or animation
    * Can use basic geometry
    * Should still look aesthetically pleasing using colour palettes
    * Basic placeholder assets can be used, and basic capsules are sufficient

### Assumptions
[//]: # (What are you assuming based on client responses)
* UI art does not need to be high quality, will use basic Unity UI sprites
* Particles will be important, but since we shouldn't spend time on art, we will use standard assets or free particle assets
* Players will know the basic movement and controls for a FPS game; therefore, a tutorial is **not** required, although a simple control document should be included for the prototype
* The player is **not** required to pick up weapons beyond the initial two they start with
* The project will consist of one level to showcase the implemented systems and the basics of an FPS game

---

## Milestones
<!-- [//]: # (Breakdown of phases of development, with estimated delivery times)
[//]: # (In practice, if you were working on fixed price phases, you would also list expected payment after each phase.) -->
| Phase | Completion Date | Description |
| --- | --- | --- |
| Technical Specifications Document | Week 9 | Outline the project proposal, architecture, and development guidelines that affect the game |
| Game Development Started | Week 10 | Begin core coding and basic scene setup for the game |
| Prototype | Week 11 | A somewhat working and playable test version to further build upon |
| Finishing Touches | Week 12 | Final error fixes, layout settings, and design tweaks |
| Finalised Game | Week 13 | Fully functional game ready to hand over to the client |

---

## Agreement
Work will be completed to fit the provided Statement of Works; any work outside of this arrangement will be billed at our hourly rate or quoted separately.\
The functioning game will be submitted with all requirements completed and all expectations met before/on the due date.

## Signatures
| Client Name | Date | Signature |
| --- | --- | --- |
| Daniell | 04-05-2025 | ______________ |

| Team Rep. | Date | Signature |
| --- | --- | --- |
| <TEAM_REP> | 04-05-2025 | ______________ |
