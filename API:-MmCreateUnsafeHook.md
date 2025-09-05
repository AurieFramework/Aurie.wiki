Redirects execution from a function pointed to by ``SourceFunction`` into a function of the same prototype pointed to by ``DestinationFunction``. This hook method does not preserve register contents of the processor in the hook object.<br/>
This means that hook entry is faster, but context cannot be inferred after user-code has already executed.

## Syntax
```cpp
AurieStatus MmCreateUnsafeHook(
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
A pointer to a pointer-sized buffer, into which the address of the trampoline gets written. If this parameter is ``nullptr``, the address must be fetched by calling [MmGetHookTrampoline](https://github.com/AurieFramework/Aurie/wiki/API:-MmGetHookTrampoline).

## Return Value
| **Value** | **Description** |
| --- | --- |
| `AURIE_SUCCESS` | The operation completed successfully. |
| `AURIE_OBJECT_ALREADY_EXISTS` | The specified ``HookIdentifier`` is already in use by an inline hook, unsafe hook, or midfunction hook. |
| `AURIE_INSUFFICIENT_MEMORY` | The hook cannot be created due to memory constraints. |
| `AURIE_INVALID_PARAMETER` | One of the parameters is invalid, and the hook cannot be instantiated. |