Enables a previously disabled hook.

## Syntax
```cpp
AurieStatus MmEnableHook(
    [in] AurieModule*     Module,
    [in] std::string_view HookIdentifier
);
```

## Parameters
#### Module
A pointer to the owner module of the hook. The hook is automatically removed and resources associated with it are freed once this module unloads. This pointer must be valid and point to a valid module.

#### HookIdentifier
A unique, case-sensitive name for the hook. The identifier can refer to any type of hook, so long as the owner module matches.

## Return Value
| **Value** | **Description** |
| --- | --- |
| `AURIE_SUCCESS` | The operation completed successfully. |
| `AURIE_OBJECT_NOT_FOUND` | The specified ``HookIdentifier`` is not in use by an inline hook, unsafe hook, or midfunction hook. |
| `AURIE_EXTERNAL_ERROR` | The hook cannot be enabled. |