Checks if the current process is in a suspended state, and hasn't yet run any program code.

## Syntax
```cpp
AurieStatus ElIsProcessSuspended(
    [out] bool& Suspended
);
```

## Parameters
#### Suspended
A reference to a boolean which receives the current state of the process. This value can be either ``true`` if the process is suspended and the main thread hasn't yet started execution, and ``false`` otherwise.
The contents of this boolean are guaranteed to be preserved if the function fails.

## Return Value
The function returns ``AURIE_SUCCESS`` on success, otherwise returns ``AURIE_EXTERNAL_ERROR``. This function is reported to always return ``AURIE_EXTERNAL_ERROR`` under Wine environments.