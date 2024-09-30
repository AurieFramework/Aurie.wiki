Atomically removes a hook previously created by [MmCreateHook](https://github.com/AurieFramework/Aurie/wiki/API:-MmCreateHook) or [MmCreateMidfunctionHook](https://github.com/AurieFramework/Aurie/wiki/API:-MmCreateMidfunctionHook).

## Syntax
```cpp
AurieStatus MmRemoveHook(
    [in] AurieModule*     Module
    [in] std::string_view HookIdentifier
);
```

## Parameters
#### Module
A pointer to the owner module of the hook. This pointer must be valid and point to a valid module.

#### HookIdentifier
A unique, case-sensitive name for the hook. Hook names are module-scoped, therefore two modules can register a hook with the same name without a collision. 

## Return Value
The function returns ``AURIE_SUCCESS`` on success. The function returns ``AURIE_OBJECT_NOT_FOUND`` if the hook specified by ``HookIdentifier`` doesn't exist in ``Module``. 