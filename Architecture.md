# Overview
The eco-fps-controller is a KinematicBody that implements a simple yet strong implementation of an FPS player.
Its idea is to keep it simple and extend it with new features specific to the game. 
Like Godot's philosophy, your game must not adapt itself to the controller, it's the controller who should be adapted to your game.

# Modules
The eco-fps-controller has 3 main parts: the kinematic body, the data model and the weapons.<br>
* The kinematic body is the most important node, which implements the collision detection and movements. This node contains all public parameters and signals. It is the only node needed to add in a scene.
* The data model is the invisible node, more like a class, that contains all data specific to the player. This node should be a unique singleton for the whole game, as it contains persistant values transferable between scenes. When switching scenes, like for instance going to the next level, the controller must not be kept. Only the data model should be shared since it's his purpose. The data model doesn't know anything about the controller and it is totally decoupled. It has signals for when its attributes/values change, and the controller must intercept to signals.
* The weapons are divided in 3 parts: the base, the projectile and the impact. The base is a node stuck on the controller and act like a launcher for the projectile. The projectile, optional, is the bullet itself which goes from point A (the player) to point B. The impact is a node that is created when the bullet reaches a wall or an object, like an explosion.

# Kinematic Body

# Data Model

# Weapons
## Base

## Projectile

## Impact

# Factory

# Sounds