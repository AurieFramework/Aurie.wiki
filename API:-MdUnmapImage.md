Unloads a module from the address space of the current process and removes it from internal data structures.

## Syntax
```cpp
AurieStatus MdUnmapImage(
    [in] AurieModule* Module
);
```

## Parameters
#### Module
A pointer to the module to unload. The module's Unload routine will be called (if it has one), after which all interfaces, memory allocations, and callbacks registered by the module will be removed.

## Return Value
The function returns ``AURIE_SUCCESS`` on success, otherwise returns a matching error code. If the ``Module`` parameter refers to ``g_ArInitialImage``, the function returns ``AURIE_ACCESS_DENIED``.