Allocates persistent heap memory in the global context.

## Syntax
```cpp
PVOID MmAllocatePersistentMemory(
    [in] size_t Size
);
```

## Parameters
#### Size
Represents the size, in bytes, of the region to be allocated by the function. 

## Return Value
On success, the function returns a pointer to an uninitialized memory region of size ``Size``, allocated in the global context.
The caller must free the memory location once done using it by calling [MmFreePersistentMemory](https://github.com/AurieFramework/Aurie/wiki/API:-MmFreePersistentMemory). If no memory is available for allocation, the function returns ``nullptr``. In such cases, the caller is still responsible for "freeing" the framework resources by calling [MmFreePersistentMemory](https://github.com/AurieFramework/Aurie/wiki/API:-MmFreePersistentMemory).