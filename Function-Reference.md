The scripting language contains the following global functions:

`void print(const string& in)`  
Display `in` in the console.

`Entity@ GetEntity()`  
Get the entity for which the current script is executing.

`void RegisterUpdate()`  
Register the current entity to receive update events. (The `void Update()` method will be called each frame.)

`void SendMessage(Entity@ recipient, int type)`  
Send a message to `recipient`. (The `void ReceiveMessage(int type)` method will be called.)

`Hub@ Managers()`  
Get a hub containing all the subsystems.