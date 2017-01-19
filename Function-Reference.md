The scripting language contains the following global functions:

`void print(const string &in)`  
Display `in` in the console.

`Entity@ GetEntity()`  
Get the entity for which the current script is executing.

`void RegisterUpdate()`  
Register the current entity to receive update events. (The `void Update()` function will be called each frame.)