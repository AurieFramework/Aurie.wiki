Looks up the RVA for a named export in the export directory of the target file.

## Syntax
```cpp
uintptr_t PpFindFileExportByName(
    [in] const fs::path& Path,
    [in] const char*     ImageExportName
);
```

## Parameters
#### Path
A relative or fully qualified path to a PE32 / PE32+ image on-disk. The current process must be able to access (read) the file.

#### ImageExportName
A pointer to a buffer containing the case-insensitive name of the export. The contents of this buffer are guaranteed to remain unchanged no matter the return value of the function.

## Return Value
The function returns ``AURIE_SUCCESS`` on success, otherwise returns a matching error code. If the process cannot access the file pointed-to by ``Path``, ``AURIE_ACCESS_DENIED`` is returned. If there isn't enough memory to map the file, ``AURIE_INSUFFICIENT_MEMORY`` is returned. If the file pointed-to by ``Path`` is corrupted, ``AURIE_INVALID_SIGNATURE`` is returned. If the file doesn't contain an export directory or any other required part of the PE structure, the ``AURIE_FILE_PART_NOT_FOUND`` status code is returned. If the file is of an unsupported architecture (ex.: Intel Itanium), the ``AURIE_INVALID_ARCH`` is returned. If the file has an export directory, but the export doesn't exist, the ``AURIE_OBJECT_NOT_FOUND`` status code is returned.