# Why?
First, why are we using an ECS? A few reasons:
1. Flexibility

An ECS would allow us to easily create new entities, systems, and properties. It's also much easier to understand, and use.

2. Maintainability

It's much easier to maintain an ECS, and as the game becomes more complicated, it's benefits increase. It fixes a lot of the problems we would normally have. (Mainly performance and maintenance.)

3. Speed

An ECS is much faster, and uses a lot less of the computer's resources.

# How?

An Entity Component System is a super cool idea! It's made up of 3 things!

### Entities
Entities are just identifiers with a bunch of components. They have a unique ID, and a list of components, and their values.
### Components
Components are properties. Components should have a type, but no value. They should run a system when they change, but otherwise, they just sit there and look pretty.
### Systems
Systems are what actually run the game. Components and entities are just data. Pure data. They can't do anything. The systems do everything.

Systems should only run when components are changed.

##Example
Let's visualize a scene. 

A rock, tree, 5 grasses, and a cow.