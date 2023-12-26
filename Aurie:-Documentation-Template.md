Short description of what the function does.

## Syntax
```cpp
AurieStatus MyFunction(
    [in]  MyArgumentType  InputArgument
    [out] MyArgumentType* OutputArgument
);
```

## Parameters
#### InputArgument
Inputs data into the function.

#### OutputArgument
The function writes data into this buffer.

## Return Value
The function returns ``AURIE_SUCCESS`` on success, otherwise returns a matching error code.