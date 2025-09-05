Disables a newly-created or previously enabled hook without freeing resources pertaining to it.

## Syntax
```cpp
AurieStatus MmDisableHook(
    [in] AurieModule*     Module,
    [in] std::string_view HookIdentifier
);
```

## Parameters
#### Module
A pointer to the owner module of the hook.

#### HookIdentifier
A unique, case-sensitive name for the hook. The identifier can refer to any type of hook, so long as the owner module matches.

## Return Value
| **Value** | **Description** |
| --- | --- |
| `AURIE_SUCCESS` | The operation completed successfully. |
| `AURIE_OBJECT_NOT_FOUND` | The specified ``HookIdentifier`` is not in use by an inline hook, unsafe hook, or midfunction hook. |
| `AURIE_EXTERNAL_ERROR` | The hook cannot be disabled. |