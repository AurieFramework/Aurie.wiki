Dynamically loads a module into the address space of the current process.

## Syntax
```cpp
AurieStatus MdMapImage(
    [in]  const fs::path& ImagePath,
    [out] AurieModule*&   Module
);
```

## Parameters
#### ImagePath
A const reference to a ``std::filesystem::path`` containing the absolute or relative path of the module to load.

#### Module
A reference to a pointer-sized buffer, which receives the address of the AurieModule structure corresponding to the loaded module. If the function fails, the contents of this buffer may not be preserved, depending on if the module failed to load, or if the module failed to initialize.

## Return Value
The function returns ``AURIE_SUCCESS`` on success, otherwise returns a matching error code. If the file specified by ``ImagePath`` doesn't exist, the function returns ``AURIE_FILE_NOT_FOUND``. If the module architecture doesn't match the current process, the function returns ``AURIE_INVALID_ARCH``. If the module doesn't contain the exported functions required by the framework or is otherwise corrupted, the function returns ``AURIE_INVALID_SIGNATURE``. If the module is already loaded, the function returns ``AURIE_OBJECT_ALREADY_EXISTS``. If the module fails to be mapped into memory, the function returns ``AURIE_EXTERNAL_ERROR``. If integrity checks for the module fail, the function returns ``AURIE_ACCESS_DENIED``. If the function fails to initialize, a module-specific error code is returned.