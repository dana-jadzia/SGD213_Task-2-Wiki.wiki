# Options For Consideration
 
## Component
 
Component architecture is a single-responsibility design approach that structures software into self-contained components that each handle one distinct part of the program behaviour. Each component is designed to be modular and reusable, encapsulating a specific piece of functionality that interacts with other components through well-defined, optional interfaces.
 
Within game development, component architecture is used to separate tasks into single-responsibility components that can be swapped in and out of various game objects. For example, a Movement component exclusively handles movement logic, while a Weapon component deals strictly with weapons. These components are loosely related but not dependent on each other, meaning if one component tries to call another that isn’t present, the game should still function correctly.
 
This design approach has several benefits, including:
 
- Each class/component is focused and easy to understand.
- Components are easy to modify, extend, or replace.
- Well-designed components can be reused across different projects.
- Problems are easier to isolate and fix because functionality is compartmentalised.
 
However, there are disadvantages:

- You may end up managing many small scripts, which can become overwhelming.
- More components can sometimes mean more processing at runtime.
- Not all tasks break down cleanly into components—forcing it can lead to code duplication or convoluted logic.
 
## Inheritance
 
Inheritance architecture is an object-oriented programming design approach that structures classes in a hierarchy, with children inheriting behaviour and functionality from a parent class. Classes within Unity typically derive from MonoBehaviour. If a child class inherits from a parent that already uses MonoBehaviour, it will automatically be passed down the inheritance chain. For example, a cat is a child of the class Feline, which is a child of the class Animal, etc.

Inheritance programming is most often used when a game features various types of characters with shared behaviour and characteristics that can be grouped into branches of an inheritance tree. However, inheritance is not ideal if a game object requires functionality from multiple, unrelated branches.

This design approach is beneficial for streamlining development through:

- Logical hierarchy making the structure of the code easier to follow
- Parent and Child classes/objects can be treated interchangeably in many cases
- Shared code living in one place (the parent), reducing duplicate code.

Inheritance is not always ideal, as:

- Changes to the parent can ripple throughout all child classes.
- Deep and complex hierarchies can become difficult to manage.
- The inflexibility of architecture can make it difficult to mix and match behaviours without relying on multiple inheritances.
 
## Interfaces