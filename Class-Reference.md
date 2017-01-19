The following classes can be used in scripts.

##Entity##
Refers to an entity in the scene. Contains various components.

###Methods###
`void Kill()`  
Kill the entity. A killed entity will be removed from the scene at the end of the frame.

`bool IsKilled() const`  
Get whether the entity has been killed.

`Component::Transform@ GetTransform()`  
Get the entity's transform component, if it has any. Otherwise returns null.

###Properties###
`string name`  
The name of the entity.

##Component::Transform##

###Properties###
`vec3 position`  
Position in the world.

`vec3 scale`  
Scale.

`vec3 rotation`  
Rotation (yaw, pitch, roll in degrees).