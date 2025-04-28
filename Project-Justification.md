
[//]: # (This section is an example of justifying your design and development decisions.)

## Overview

### Brief
[//]: # (What was the client's brief?)
The client, Daniell is seeking a proof of concept for a simple yet entertaining FPS game that can be used as a template to provide to classes as a starting point and demonstration. 
* Users should be drawn to the game by its catchy name, fun theme, and engaging gameplay
* The gameplay should be fast-paced, quick to gain feedback and quick to retry
* Gameplay is prioritised over art style; simple geometry and attractive colour palettes will be used

### Communication
* When do you need this prototype by?
> I need the prototype by Friday Week 13.

* What kind of games do you think are good?
> Couch coop games appear to be simple enough to develop and can move reasonable units if done well.

* Since you only need a prototype, are you happy for us to focus on gameplay and use based geometry for art assets?
> Yes perfect, the prototype is a proof of concept, please don't waste time on creating art assets; if the game is fun with simple art assets, that is perfect. At least change the colour palette to be aesthetically pleasing though.

* Do you need a menu system?
> Well I need to be able to take this to potential investors to sell the idea. If I need to quit out of it every time I finish that will not work. It will need basic UI functionality, pausing, quitting out of game, exiting the application, returning to main menu, playing the game from main menu.

* Are there any themes you think are popular or you would like to see in your game?
> Hmm... not really. I do like dragons though! I think silly games catch people's eyes?

---

## Project Understanding

### Requirements
[//]: # (What are the requirements of the finished project?)
* The client needs the product in 5 weeks.
* Two weapons that the player can switch between
* Implement grenade mechanics
* Basic AI enemy features
    * Enemies will patrol and face the player when in range
* Responsive player movement and aesthetically looking UI
* Gameplay should be fast-paced and engaging to keep players immersed
* Individual game rounds should be short to maintain interest
* The game runs smoothly and as intended 
* The game and player should be quick to restart on death
* Continuous feedback and communication are major points
* People should be drawn to the game by its appearance and design
    * Therefore, the game needs a catchy name and a fun style

### Expectations
[//]: # (What are the client's expectations?)
* The project is delivered on time
* Weekly updates on progress
* Communication with the client when design issues are encountered
* Quality transparent project management
* Modular and reusable codebase to act as a basic FPS template
* Does **not** require audio
* Does **not** require the enemy to shoot back
* Does **not** require high quality art
    * Can use basic geometry
    * Should still look aesthetically pleasing using colour palettes

### Assumptions
[//]: # (What are you assuming based on client responses)
* UI art does not need to be high quality, will use basic Unity UI sprites
* Particles will be important, but since we shouldn't spend time on art, we will use standard assets or free particle assets

---
## Risks
# Project Risks 
 
## Risk Identification
 
- The project is corrupted, or branches cannot be pushed, resulting in a rollback and potential loss of work.
- Working with a group may cause miscommunication issues.
- Code may be filled with bugs and errors due to the short work time.
- Essential code may be incomplete due to misunderstandings of importance.
- The client is unclear about their desired outcomes of the project.
- Team members are unable to complete their work due to unforeseen circumstances.

## Risk Management
 
- Create approval requirements in source control to stop unapproved merge requests. Using source control to roll back if changes cause corruption to the work.
- Regular communication between team members to ensure everyone is clear on the project tasks and goals.
- Consistent testing of code throughout production to minimise potential issues.
- Regular communication between team members to ensure clarity on the project outcomes, along with a Trello board to track tasks and progress.
- Task priority list to ensure the most essential aspects are delivered.

### Risks
[//]: # (What are the risks of this project)
* Unity and C# are excellent prototyping tools, but working quickly often means less than perfect code
    * Project may not be fit for use in further development
    * Bugs may be present in prototype due to the short turn-around
    * Working quickly is error-prone

### Risk Management
[//]: # (How are you managing the mentioned risks)
* All coding will aim to be designed in an extensible manner
* Testing will be undertaken throughout prototype development
* Using source control we will ensure our code is safe and usable at all times

---

## Constraints

### Constraints
[//]: # (What are the constraints of this project)
* We have a tight 5-week timeframe, so we will need to make fast decisions, which may be less than perfect

---

## Justification
[//]: # (Explain your design decisions in regards to the client's requirements.)
We really liked the classic FPS games, such as Halo and Doom, that the client referenced. To follow the same style we focused on fast, responsive movement, weapon switching with a grenade, and a simple enemy AI that patrols and faces the player. The design was kept minimal and modular so that the template is easy to teach from and to expand further.

Example: We really like the mention of "silly games catch people's eyes". So we took your suggestion of dragons and built on it with alliteration as a starting point. We went through many ideas, but finally came up with a title called "Donuts, Daggers & Dragons.

The name along was enough to get conversation happening, and we soon found ourselves thinking of countless, comical and enjoyable scenarios stemming from the title.



