Dynamically loads a set of modules into the address space of the current process.

## Syntax
```cpp
AurieStatus MdMapImage(
    [in] const fs::path& FolderPath,
    [in] bool            Recursive
);
```

## Parameters
#### FolderPath
A const reference to a ``std::filesystem::path`` containing the absolute or relative path of the folder, from which modules will be loaded.

The function will only load valid modules. A module file is considered valid if:
- The filename ends with the ``.dll`` extension
- The DLL file exports a ``__AurieFrameworkInit`` function (which is automatically done by including the Aurie headers)
- The DLL file exports either a ``ModulePreinitialize`` or ``ModuleInitialize`` function

Modules are loaded in order of lexicographical comparison of the paths. For more information, see [``std::filesystem::path::compare``](https://en.cppreference.com/w/cpp/filesystem/path/compare). All modules loaded by this function are marked as runtime loaded.

#### Recursive
If this value is set to true, all folders below ``FolderPath`` are also searched for valid modules.
The order in which modules are loaded is the same no matter the value of this argument.

## Return Value
The function returns ``AURIE_SUCCESS`` on success, otherwise returns a matching error code. If the folder specified by ``FolderPath`` doesn't exist, the function returns ``AURIE_FILE_NOT_FOUND``.