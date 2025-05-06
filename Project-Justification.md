
[//]: # (This section is an example of justifying your design and development decisions.)

# Overview

### Brief
[//]: # (What was the client's brief?)
The client, Daniell, is seeking a proof of concept for a simple yet entertaining FPS game that can be used as a template to provide prospective programmers with a starting point for demonstrating correct programming processes. 
* Users should be drawn to the game by its catchy name, fun theme, and engaging gameplay
* The gameplay should be fast-paced, quick to gain feedback and quick to retry
* Gameplay is prioritised over art style; simple geometry and attractive colour palettes will be used
* The game should be a FPS template that is ideal for providing to a class
* Game will have 2 weapons, grenades, pick-ups and enemies that wander around

---
# Audience
People who want a basic template of a first-person shooter game to build on and/or show to a class.

## Target Audience
* All ages
* FPS players
* Teachers looking to give to a class
* For beginner gaming programmers to expand on
* Suits casual and serious gamers
* Hardware requirements are kept to a moderate level to increase the player base and diverse usability 

---

# About the Client
## Contract Information
Our client is looking for a single-player first-person shooter template that can be used for their classes.
The client has expressed particular interest in FPS games such as Doom, Halo 1-2, Quake or Duke Nukem.
> * I'm looking for a standard Doom, Halo 1-2, Quake or Duke Nukem-style FPS template that I can use for my classes.
> * I need some basic enemy AI that walks around and looks at the player when in range (They do not have to shoot back).
> * The player character needs to have 2 guns that can be switched between, a grenade, and basic movement.

## Intentions
The client wants the game to:
* Be a simple, basic FPS template
* Have a basic enemy AI that walks around and looks at the player
* The player has 2 guns and a grenade
* The player has basic movement and UI like in an FPS
* Proposal should be delivered by 4/5/2025
* Prototype needs to be completed by 1/6/2025

---

# Communication
* When do you need this prototype by?
> I need the prototype by the 1st of June 2025.

* What kind of FPS games do you think are good?
> Classic-style FPS like Doom, Quake, Halo 1-2 and Duke Nukem. It should be a fast-paced level encompassing full 3D with responsive player movement, creating a simple yet engaging game.

* Since you only need a prototype, are you happy for us to focus on gameplay and use based geometry for art assets?
> Yes, perfect. The prototype is a proof of concept. Please don't waste time creating art assets; just change the colour palette to be aesthetically pleasing. Placeholder assets like primitives and capsules are fine for this project's scope, and there is no need for custom animations; the focus should be kept on functionality and gameplay.

* Do you require a menu system or UI?
> Well, I need to be able to take this to show my classes, and if I need to quit out of it every time I finish, that will not work. The prototype should include basic UI functionality of a start menu and an in-game pause menu, quitting out of the game, exiting the application, and returning to the main menu. Since this is for an FPS, the UI should also include player health, ammo count, grenade count, and a crosshair as the essentials.

* What types of control compatibility are required?
> Keyboard and mouse will be the default controls for the game, and it is assumed that the players will know the basic controls. Rebinding controls within the game is not required, and a short document explaining the controls should be submitted alongside the prototype.

* What kind of level/scene is the game taking place in?
> Just one level is required with the theme of a training ground to showcase the features of the game. The player should not be able to exit the level geometry, however, the layout and any obstacles are up to you.

* What kind of movement and combat features should the player have?
> The player must be able to walk around, jump, and switch between weapons. With weapons, the player should be able to fire and reload their guns and also have to ability to throw grenades. No sprinting, crouching, or melee options are required in this game.

* What are the enemies required to do?
> The enemies should wander around randomly while also following a path. When moving around, if the player is detected within the enemy's cone of vision, the enemy will look and face the player. The enemy is not required to shoot or respawn.

* What should be an adjustable variable with the Unity editor?
> Since this is a template for my class, a lot of the variables are required to be customisable within the editor. Some examples include the enemy's cone of vision, weapon properties (like the rate of fire and damage), grenade properties (like bounce and explosion radius) and player speed.


---
# Risks and Constraints
 
### Risk Identification
 
* The project is corrupted, or branches cannot be pushed, resulting in a rollback and potential loss of work.
* Working with a group may cause miscommunication issues.
* Code may be filled with bugs and errors due to the short work time.
* Essential code may be incomplete due to misunderstandings of importance.
* The client is unclear about their desired outcomes of the project.
* Team members are unable to complete their work due to unforeseen circumstances.

### Risk Management
 
* Create approval requirements in source control to stop unapproved merge requests. Using source control to roll back if changes cause corruption to the work.
* Regular communication between team members to ensure everyone is clear on the project tasks and goals.
* Consistent testing of code throughout production to minimise potential issues.
* Regular communication between team members to ensure clarity on the project outcomes, along with a Trello board to track tasks and progress.
* Task priority list to ensure the most essential aspects are delivered.

### Constraints

[//]: # (What are the constraints of this project?)
* We have a tight 5-week timeframe, so we will need to make fast decisions, which may be less than perfect.
* Lack of experience with C# and Unity could pose an issue with team members' skills and knowledge surrounding programming.


---

# Justification
[//]: # (Explain your design decisions in regards to the client's requirements.)
We took inspiration from classic FPS games, such as Halo and Doom, previously referenced by the client. To follow the same style, we focused on a fast-paced gameplay that incorporated responsive movement, weapon switching, grenades, and a simple enemy AI that patrols and faces the player. The design was kept minimal and modular so that the template is perfect for teaching, easily editable and customisable, and great for future expansion. Rather than focusing on art and assets, we plan to use basic geometry and placeholder assets with a simple UI menu so that the game is fully playable from start to end, even as a prototype.




