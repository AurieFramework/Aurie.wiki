Checks if an module's ``ModuleInitialize`` function already executed.

## Syntax
```cpp
bool MdIsImageInitialized(
    [in] AurieModule* Module
);
```

## Parameters
#### Module
A pointer to the module whose preloading status to check.

## Return Value
The function returns ``true`` if the module's ``ModuleInitialize`` function ran and returned a success status code, or if the module has no ``ModuleInitialize`` function.
Otherwise, the function returns ``false``.