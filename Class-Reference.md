The following classes can be used in scripts.

## Entity
Refers to an entity in the scene. Contains various components.

### Methods
`void Kill()`  
Kill the entity and its children. A killed entity will be removed from the scene at the end of the frame.

`bool IsKilled() const`  
Get whether the entity has been killed.

`Entity@ GetParent() const`  
Get the entity's parent entity if it has any. Otherwise returns null.

`Entity@ AddChild(const string& name)`  
Add a new child called `name` to this entity.

`Entity@ InstantiateScene(const string& name)`  
Instantiate a scene as a child to this entity.

`bool IsScene() const`  
Get whether this entity is an instantiated scene.

`Entity@ GetChild(const string& name) const`  
Get child based on its name. Returns null if no child with that name was found.

`Component::DirectionalLight@ AddDirectionalLight()`  
Adds a directional light component to the entity.

`Component::DirectionalLight@ GetDirectionalLight()`  
Get the entity's directional light component, if it has any. Otherwise returns null.

`Component::Lens@ AddLens()`  
Adds a lens component to the entity.

`Component::Lens@ GetLens()`  
Get the entity's lens component, if it has any. Otherwise returns null.

`Component::Listener@ AddListener()`  
Adds a listener component to the entity.

`Component::Listener@ GetListener()`  
Get the entity's listener component, if it has any. Otherwise returns null.

`Component::Physics@ AddPhysics()`  
Adds a physics component to the entity.

`Component::Physics@ GetPhysics()`  
Get the entity's physics component, if it has any. Otherwise returns null.

`Component::PointLight@ AddPointLight()`  
Adds a point light component to the entity.

`Component::PointLight@ GetPointLight()`  
Get the entity's point light component, if it has any. Otherwise returns null.

`Component::SoundSource@ AddSoundSource()`  
Adds a sound source component to the entity.

`Component::SoundSource@ GetSoundSource()`  
Get the entity's sound source component, if it has any. Otherwise returns null.

`Component::SpotLight@ AddSpotLight()`  
Adds a spot light component to the entity.

`Component::SpotLight@ GetSpotLight()`  
Get the entity's spot light component, if it has any. Otherwise returns null.

### Properties
`string name`  
The name of the entity.

`vec3 position`  
Position relative to the parent entity.

`vec3 scale`  
Scale.

`vec3 rotation`  
Rotation (yaw, pitch, roll in degrees).

## Component::DirectionalLight
A light that is infinitely far away and thus casts parallel rays. Like the sun.

### Properties
`vec3 color`  
The light color.

`float ambientCoefficient`  
Coefficient of ambient lighting (between 0.0 and 1.0).

## Component::Lens
A camera through which the world can be rendered.

### Properties
`float fieldOfView`  
Field of view, in degrees.

`float zNear`  
Near plane.

`float zFar`  
Far plane.

## Component::Listener
A sound receptor.

## Component::Physics
Component providing movement.

### Properties
`vec3 velocity`  
Velocity (in meter/second).

`float maxVelocity`  
Max velocity (in meter/second).

`vec3 angularVelocity`  
Angular velocity (in Hz).

`float maxAngularVelocity`  
Max angular velocity (in Hz).

`vec3 acceleration`  
Acceleration (in meter/second^2).

`vec3 angularAcceleration`  
Angular acceleration (in Hz/second).

`float velocityDragFactor`  
Friction factor. Describes the percentage of the velocity that is lost each second. 

`float angularDragFactor`  
Angular drag factor. Describes the percentage of the rotation that is lost each second. 

`float gravityFactor`  
Gravity factor.

`vec3 momentOfInertia`  
[Moment of inertia](https://en.wikipedia.org/wiki/List_of_moments_of_inertia). Describes how hard it is to rotate an object.

## Component::PointLight
A light emanating from a singular position in space.

### Properties
`vec3 color`  
The light color.

`float ambientCoefficient`  
Coefficient of ambient lighting (between 0.0 and 1.0).

`float attenuation`  
How fast the light loses intensity over distance.

`float intensity`  
Intensity.

## Component::SoundSource
The source of a 3D positional sound.

### Properties
`float pitch`  
The relative pitch of the sound.

`float gain`  
The volume of the sound.

`bool loop`  
Whether the sound should loop.

### Methods
`void Play()`  
Play the sound.

`void Pause()`  
Pause the sound.

`void Stop()`  
Stop the sound.

## Component::SpotLight
Similar to a point light but only lights an angle around its direction.

### Properties
`vec3 color`  
The light color.

`float ambientCoefficient`  
Coefficient of ambient lighting (between 0.0 and 1.0).

`float attenuation`  
How fast the light loses intensity over distance.

`float intensity`  
Intensity.

`float coneAngle`  
Angle of the cone (in degrees).

## Hub
Singleton class that holds all subsystems.

### Properties
`DebugDrawingManager@ debugDrawingManager`  
The debug drawing manager.

## DebugDrawingManager
Debug drawing facilities.

### Methods
`void AddPoint(const vec3& position, const vec3& color, float size, float duration = 0.0f, bool depthTesting = true)`  
Add a point to the world.

`void AddLine(const vec3& startPosition, const vec3& endPosition, const vec3& color, float width = 1.0f, float duration = 0.0f, bool depthTesting = true)`  
Add a line to the world.

`void AddAxisAlignedBoundingBox(const vec3& minCoordinates, const vec3& maxCoordinates, const vec3& color, float lineWidth = 1.0f, float duration = 0.0f, bool depthTesting = true)`  
Add an axis-aligned bounding box to the world.