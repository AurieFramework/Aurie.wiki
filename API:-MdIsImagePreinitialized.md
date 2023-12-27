Checks if an module's ``ModulePreinitialize`` function already executed.

## Syntax
```cpp
bool MdIsImagePreinitialized(
    [in] AurieModule* Module
);
```

## Parameters
#### Module
A pointer to the module whose preloading status to check.

## Return Value
The function returns ``true`` if the module's ``ModulePreinitialize`` function ran and returned a success status code, or if the module has no ``ModulePreinitialize`` function.
Otherwise, the function returns ``false``.