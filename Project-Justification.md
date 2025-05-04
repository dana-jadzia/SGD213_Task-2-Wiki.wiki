
[//]: # (This section is an example of justifying your design and development decisions.)

# Overview

### Brief
[//]: # (What was the client's brief?)
The client, Daniell is seeking a proof of concept for a simple yet entertaining FPS game that can be used as a template to provide to prospective programmers as a starting point for demonstrating correct programming processes. 
* Users should be drawn to the game by its catchy name, fun theme, and engaging gameplay
* The gameplay should be fast-paced, quick to gain feedback and quick to retry
* Gameplay is prioritised over art style; simple geometry and attractive colour palettes will be used
* The game should be a FPS template, that is ideal for providing to a class, that has 2 weapons, grenades, pick-ups and enemies that wander around

### Communication
* When do you need this prototype by?
> I need the prototype by the 1st of June 2025.

* What kind of FPS games do you think are good?
> Classic-style FPS like Doom, Quake, Halo 1-2 and Duke Nukem. It should be a fast-paced level encompassing full 3D with responsive player movement, creating a simple yet engaging game.

* Since you only need a prototype, are you happy for us to focus on gameplay and use based geometry for art assets?
> Yes, perfect. The prototype is a proof of concept. Please don't waste time creating art assets; just change the colour palette to be aesthetically pleasing. Placeholder assets like primitives and capsules are fine for this project's scope, and there is no need for custom animations; the focus should be kept on functionality and gameplay.

* Do you require a menu system or UI?
> Well, I need to be able to take this to show my classes, and if I need to quit out of it every time I finish, that will not work. The prototype should include basic UI functionality of a start menu and an in-game pause menu, quitting out of the game, exiting the application, and returning to the main menu. Since this is for a FPS, the UI should also include player health, ammo count, grenade count, and a crosshair as the essentials.

* What types of control compatibility are required?
> Keyboard and mouse will be the default controls for the game, and it is assumed that the players will know the basic controls. Rebinding controls within the game is not required, and a short document explaining the controls should be submitted alongside the prototype.

* What kind of level/scene is the game taking place in?
> Just one level is required with the theme of a training grounds to showcase the features of the game. The player should not be able to exit the level geometry, however, the layout and any obstacles are up to you.

* What kind of movement and combat features should the player have?
> The player must be able to walk around, jump, and switch between weapons. With weapons, the player should be able to fire and reload their guns and also have to ability to throw grenades. No sprinting, crouching, or melee options are required in this game.

* What are the enemies required to do?
> The enemies should wander around randomly while also following a path. When moving around, if the player is detected within the enemy's cone of vision, the enemy will look and face the player. The enemy is not required to shoot or respawn.

* What should be an adjustable variable with the Unity editor?
> Since this is a template for my class, a lot of the variables are required to be customisable within the editor. Some examples include the enemy's cone of vision, weapon properties (like the rate of fire and damage), grenade properties (like bounce and explosion radius) and player speed.

---

# Project Understanding

### Requirements
[//]: # (What are the requirements of the finished project?)
* The client needs the product in 5 weeks.
* The game must be in full 3D
* Two weapons that the player starts with and can switch between
    * A variety of base weapons can be created for the prototype, such as SMGs and sniper rifles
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
* Aesthetically looking UI with basic FPS features like health, ammo, and crosshairs
* Responsive player movement, allowing the player to jump, however, sprinting and crouching are **not** required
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
* Players will know the basic movement and controls for a FPS game, therefore, a tutorial is **not** required, although a simple control document should be included for the prototype
* The player is **not** required to pick up weapons beyond the initial two they start with
* The project will consist of one level to showcase the implemented systems and the basics of a FPS game

---
# Risks and Constraints
 
### Risk Identification
 
- The project is corrupted, or branches cannot be pushed, resulting in a rollback and potential loss of work.
- Working with a group may cause miscommunication issues.
- Code may be filled with bugs and errors due to the short work time.
- Essential code may be incomplete due to misunderstandings of importance.
- The client is unclear about their desired outcomes of the project.
- Team members are unable to complete their work due to unforeseen circumstances.

### Risk Management
 
- Create approval requirements in source control to stop unapproved merge requests. Using source control to roll back if changes cause corruption to the work.
- Regular communication between team members to ensure everyone is clear on the project tasks and goals.
- Consistent testing of code throughout production to minimise potential issues.
- Regular communication between team members to ensure clarity on the project outcomes, along with a Trello board to track tasks and progress.
- Task priority list to ensure the most essential aspects are delivered.

### Constraints

[//]: # (What are the constraints of this project)
- We have a tight 5-week timeframe, so we will need to make fast decisions, which may be less than perfect.
- Lack of experience with C# and Unity could pose an issue with team members skills and knowledge surrounding programming.


---

# Justification
[//]: # (Explain your design decisions in regards to the client's requirements.)
We really liked the classic FPS games, such as Halo and Doom, that the client referenced. To follow the same style we focused on fast, responsive movement, weapon switching with a grenade, and a simple enemy AI that patrols and faces the player. The design was kept minimal and modular so that the template is easy to teach from and to expand further.

Example: We really like the mention of "silly games catch people's eyes". So we took your suggestion of dragons and built on it with alliteration as a starting point. We went through many ideas, but finally came up with a title called "Donuts, Daggers & Dragons.

The name along was enough to get conversation happening, and we soon found ourselves thinking of countless, comical and enjoyable scenarios stemming from the title.



