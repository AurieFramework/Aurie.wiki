Checks if an module's ``ModuleInitialize`` function already executed.

## Syntax
```cpp
bool MdIsImageInitialized(
    [in] AurieModule* Module
);
```

## Parameters
#### Module
A pointer to the module whose initialization status to check.

## Return Value
The function returns ``true`` if the module's ``ModuleInitialize`` function ran and returned a success status code. If the module doesn't have a ``ModuleInitialize`` function, this value is set to true after the function would have ran (had it existed).
Otherwise, the function returns ``false``.