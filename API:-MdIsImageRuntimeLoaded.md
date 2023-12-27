Checks if a module was loaded at runtime, or at boot-time.

## Syntax
```cpp
bool MdIsImageRuntimeLoaded(
    [in] AurieModule* Module
);
```
Such modules' ``ModulePreinitialize`` functions don't run before the executable's entrypoint is invoked, but instead runs right after the framework finishes setting up the module's internal state. Modules may use this function in their ``ModulePreinitialize`` function, to check whether or not the main executable has already started executing code. If the executable has already started executing code, some functionality (such as hooks that fire off very early in the initialization of the executable) may never be invoked. Modules that depend on this functionality can reject being loaded by returning an error code if this function returns true. 

## Parameters
#### Module
A pointer to the module whose status to check.

## Return Value
The function returns ``true`` if the module was loaded at runtime. If the module is loaded at boot-time, the function returns ``false``.

> [!IMPORTANT]
> Modules that depend on time-critical functionality (such as hooking initialization functions in the main executable) can use this function as a means of detecting improper initialization. 
>
> It is, however, possible for this function to return ``true`` when the module is loaded dynamically from another module's ``ModulePreinitialize`` function - if loaded like this, time-critical functionality is not affected. To check for this case, the module should also check the process status by calling [ElIsProcessSuspended](https://github.com/AurieFramework/Aurie/wiki/API:-ElIsProcessSuspended).