Traps execution of a given instruction, saves CPU context, and invokes a target handler allowing context modification.

## Syntax
```cpp
AurieStatus MmCreateMidfunctionHook(
    [in] AurieModule*         Module,
    [in] std::string_view     HookIdentifier,
    [in] PVOID                SourceAddress,
    [in] AurieMidHookFunction TargetHandler
);
```

## Parameters
#### Module
A pointer to the owner module of the hook. The hook is automatically removed and resources associated with it are freed once this module unloads. This pointer must be valid and point to a valid module.

#### HookIdentifier
A unique, case-sensitive name for the hook. Hook names are module-scoped, therefore two modules can register a hook with the same name without a collision.
Modules cannot list the hooks made by other modules, unless they get a pointer to the target's ``AurieModule`` object.

#### SourceAddress
The base address of the instruction whose execution will be trapped.

#### TargetHandler
A pointer to a function which will handle the instruction trap. This function will be invoked once for each execution of the instruction.

For x64 versions of Aurie, the function has the following prototype:
```cpp
void FunctionForX64(
    [in, out] ProcessorContext64& ProcessorContext
);
```
For x86 versions of Aurie, the function has the following prototype: 
```cpp
void FunctionForX86(
    [in, out] ProcessorContext32& ProcessorContext
);
```

In both cases, the ``ProcessorContext`` parameter contains the SSE register state (XMM0-XMM15 for x64, XMM0-XMM7 for x86), copies of the general-purpose registers, the FLAGS register, and the trampoline stack-pointer (``TrampolineRSP`` for x64, ``TrampolineESP`` for x86).

In a mid-function hook, the architecture-specific ``RIP`` equivalent points to a trampoline containing the original instructions at ``SourceAddress`` (they were overwritten in the process of hook creation).
The architecture-specific ``RSP`` is marked as read-only, and any modifications to it are ignored. To modify the stack pointer, the ``TrampolineRSP``-equivalent member should be modified instead.

> [!IMPORTANT]  
> When modifying the architecture-specific ``TrampolineRSP``-equivalent member, you must ensure that the top of the stack contains the resume address (where the hook returns to after it runs).


## Return Value
The function returns ``AURIE_SUCCESS`` on success, otherwise returns a matching error code. If the specified ``HookIdentifier`` is already in-use, the function returns ``AURIE_OBJECT_ALREADY_EXISTS``. If the hook can't be created due to memory constraints, the function returns ``AURIE_INSUFFICIENT_MEMORY``. If the hook cannot be instantiated, the function returns ``AURIE_INVALID_PARAMETER``. 