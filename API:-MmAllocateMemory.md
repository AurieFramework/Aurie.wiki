Allocates heap memory in the module's context.

## Syntax
```cpp
PVOID MmAllocateMemory(
    [in] AurieModule* Owner
    [in] size_t       Size
);
```

## Parameters
#### Owner
The plugin allocating the memory. The lifetime of the allocation is dependant upon the lifetime of the owner module. Allocations are freed after the ``ModuleUnload`` routine, any module operation callbacks, and interface destructors belonging to the module return. Modules should always specify ``g_ArSelfModule``. To allocate memory that lives beyond the lifetime of the module, see [MmAllocatePersistentMemory](https://github.com/AurieFramework/Aurie/wiki/API:-MmAllocatePersistentMemory).

#### Size
Represents the size, in bytes, of the region to be allocated by the function. 

## Return Value
On success, the function returns a pointer to an uninitialized memory region of size ``Size``, allocated in the module's context.
The caller may choose to free the memory location once done using it by calling [MmFreeMemory](https://github.com/AurieFramework/Aurie/wiki/API:-MmFreeMemory). If no memory is available for allocation, the function returns ``nullptr``. In such cases, the caller is still responsible for "freeing" the framework resources by calling [MmFreeMemory](https://github.com/AurieFramework/Aurie/wiki/API:-MmFreeMemory). If the caller doesn't free the memory, the framework will free the memory upon unloading the caller module.