Creates an inline hook to redirect function execution to your own 

## Syntax
```cpp
AurieStatus MmCreateHook(
    [in]            AurieModule*     Module,
    [in]            std::string_view HookIdentifier,
    [in]            PVOID            SourceFunction,
    [in]            PVOID            DestinationFunction,
    [out, optional] PVOID*           Trampoline
);
```

## Parameters
#### Module
A pointer to the owner module of the hook. The hook is automatically removed and resources associated with it are freed once this module unloads. This pointer must be valid and point to a valid module.

#### HookIdentifier
A unique, case-sensitive name for the hook. Hook names are module-scoped, therefore two modules can register a hook with the same name without a collision.
Modules cannot list the hooks made by other modules, unless they get a pointer to the target's ``AurieModule`` object.

#### SourceFunction
A pointer to the beginning of the function to hook.

#### DestinationFunction
A pointer to the beginning of the function, into which execution is redirected from ``SourceFunction``.

#### Trampoline
A pointer to a pointer-sized buffer, into which the address of the trampoline gets written. If this parameter is ``nullptr``, the address must be fetched by calling [MmGetHookTrampoline](https://github.com/AurieFramework/Aurie/wiki/API:-MmGetHookTrampoline)

## Return Value
The function returns ``AURIE_SUCCESS`` on success, otherwise returns a matching error code. If the specified ``HookIdentifier`` is already in-use, the function returns ``AURIE_OBJECT_ALREADY_EXISTS``. If the hook can't be created due to memory constraints, the function returns ``AURIE_INSUFFICIENT_MEMORY``. If the hook cannot be instantiated, the function returns ``AURIE_INVALID_PARAMETER``. 