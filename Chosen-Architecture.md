# Chosen Architecture

This project will be built using a primarily component-oriented architecture favoring composition over inheritance.

Reasoning:

1. Aligns with design of the chosen game engine (Unity)
2. Allows easy decoupling of features for reuse across the project
3. Separation of components & dependencies enables developers to work more easily in parallel
4. Allows easy extension in the future

This can result in a very large number of individual scripts in the project so maintaining a logical directory structure in the project will be necessary to avoid confusion. 


## Process Flows

This shows the logical flows of information between the different major parts of the project.

![](https://raw.githubusercontent.com/dana-jadzia/SGD213_Task-2-Wiki/refs/heads/main/game-process-flow.drawio.png)

## Entity Architecture

This shows the primary game entities, their components and relationships.

![](https://raw.githubusercontent.com/dana-jadzia/SGD213_Task-2-Wiki/refs/heads/main/Entities.drawio.png)

## AI State Machine Design

This is the architecture of the AI system.

![](https://raw.githubusercontent.com/dana-jadzia/SGD213_Task-2-Wiki/refs/heads/main/AI%20StateMachine-ClassDiagram.drawio.png)

