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
The function returns ``true`` if the module's ``ModulePreinitialize`` function ran and returned a success status code.
If the module doesn't have a ``ModulePreinitialize`` function, this value is set to true after the function would have ran (had it existed).
Otherwise, the function returns ``false``.