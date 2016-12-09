# Overview
The eco-fps-controller is a KinematicBody that implements a simple yet strong implementation of an FPS player.
Its idea is to keep it simple and extend it with new features specific to the game. 
Like Godot's philosophy, your game must not adapt itself to the controller, it's the controller who should be adapted to your game.

# Modules
The eco-fps-controller has 3 main parts: the kinematic body, the data model and the weapons.<br>
* The kinematic body is the most important node, which implements the collision detection and movements. This node contains all public parameters and signals. It is the only node needed to add in a scene. The lightweight version of the controller is composed only of the kinematic body, which includes the most important parts of the data model.
* The data model is the invisible node, more like a class, that contains all data specific to the player. This node should be a unique singleton for the whole game, as it contains persistant values transferable between scenes. When switching scenes, like for instance going to the next level, the controller must not be kept. Only the data model should be shared since it's his purpose. The data model doesn't know anything about the controller and it is totally decoupled. It has signals for when its attributes/values change, and the controller must intercept to signals.
* The weapons are divided in 3 parts: the base, the projectile and the impact. The base is a node stuck on the controller and act like a launcher for the projectile. The projectile, optional, is the bullet itself which goes from point A (the player) to point B. The impact is a node that is created when the bullet reaches a wall or an object, like an explosion.

# Kinematic Body

## Movement and camera
The controller's structure is a bit particular. It is composed of a kinematic body, including a perfectly symmetrical collision shape (capsule), and a "yaw" spatial node. 

The kinematic body doesn't rotate. It is always facing the same direction and standing up to the same vertical axis (Y axis). Its transform never change except for its origin. This is quite important to note that adding a visual mesh to this node, like a gun model for instance, would be a mistake because the mesh won't follow the camera direction. The mesh should be instead added to the yaw node.

**The yaw node is the part that rotates** following the mouse movements. That's why the camera and everything relative to the screen, like the raycast for action and nodes for weapon, are subchildren of the yaw.

This structure gives the advantage to simplify a couple of operations, because the UP axis never changes and it can be assumed as a constant in every mathematical calculation. The controller can see the world around it like a 2D plane where objects have an elevation. To calculate an angle between the controller and an object, it is only needed to consider the 2D XZ plane, which simplifies a lot the calculations. **The backdraw is however that the controller can never be upside down or having a different UP axis than Y.**

But another advantage with this structure is the possibility to restrain the allowed angles of rotations. Since the main node never rotates, the yaw can rotate only up to a certain extent on the vertical axis, which makes impossible to get the camera upside down (and which would cause some problems to the player to reset its rotation).

## Sticking to the ground
The controller uses a raycast to detect the ground. For every frame, if there is a collision, therefore a ground, the controller adjusts its elevation (Y-axis) to the ground. Exception is made when the controller is jumping.
Also, if the ground is moving, which is detected by its attribute linear velocity, the velocity vector is applied to the controller too, which makes it move exactly with the ground. That makes possible to create elevators quite simply by animating a rigidbody with custom integration (that updates automatically the linear velocity).

## Walk/Fly mode and ladders
The controller has 2 modes : Walk and fly. The walk mode is the default one, including gravity and everything. There is also a separate "Fly" mode which is a light version of the walk mode, without all the sticking to the floor code. This mode is used for when the player is climbing up/down a ladder.

To make a ladder, the easiest is to create an area around the ladder. When the controller enters the area, the mode switches to fly. And it leaves the area, it switches again to walk. This way, the player has the ability to climb up the ladder just by looking up and moving forward.

# Data Model
The data model is a mere class with only attributes and values. It's a POGO (Plain Old Godot Object, similar to the POJO of Java) and it is controller agnostic. Therefore it can be read and manipulated by any controller/view node.
It contains attributes related to the player and weapons, which can change during the game, but not to the physics properties, which should be static and specific to one controller. Of course, this is not a golden rule and the component can be extended to add physics attributes to the model. But to keep it proper, it is best to let the physics be the kinematic body's attributes.

The data model has 2 kind of attributes, the static and the dynamic ones.
### Static attributes
Those are attributes that will always exist, like life, selected weapon and walk speed. Their value is however not static.

If you have to add simple new attributes, it is advised to add them as static attributes.

### Dynamic attributes
Such attributes are usually specific to weapons. They were implemented with the idea of being able to add those attributes during the runtime and to access them with a string key.

Dynamics attributes shouldn't be extended or used unless you need a very generic data model which is tolerant to missing fields.

# Weapons
## Base

## Projectile

## Impact

# Factory
There's a factory class which provides all the projectiles and weapons to the controller. When you need to add a new weapon, bullet or impact, you must extends the standard factory and add the links to your weapon nodes in it. This way, the controller will be able to use the new weapon.

The controller has a factory name field. You can set there the name of your custom factory class.

# HUD
The display of the user interface is done via signals. The signal _attribute_changed_ returns a key/value pair which tells what changed. The key is a string and can be extended. For instance, if a new weapon is implemented, it can provide custom information through this signal.

# Sounds
The controller, projectiles and the weapon by themselves don't include any sound samples. A separate sample library must be provided to the controller.

There are various spatialsampleplayer nodes in the projectiles, weapons and the controller, because the sound must be player at a certain place. However the logic is that a common sample library is provided to the controller, which then shares it will all its subcomponents. Finally, the developer must only give a sampleplayer node with a sample library to the controller to be able to integrate sounds.