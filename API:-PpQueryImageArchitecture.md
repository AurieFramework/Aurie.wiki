Maps a PE file into memory, retrieves the value of the ``Machine`` field from the NT header, and unmaps the file.

## Syntax
```cpp
AurieStatus PpQueryImageArchitecture(
    [in]  const std::filesystem::path& Path,
    [out] unsigned short&              ImageArchitecture
);
```

## Parameters
#### Path
A relative or fully qualified path to a PE32 / PE32+ image on-disk. This path must be accessible (readable) by the current process.

#### ImageArchitecture
A reference to a 16-bit buffer, into which the target machine architecture of the file is written. The contents of this buffer are guaranteed to remain unchanged if the function fails.

## Return Value
The function returns ``AURIE_SUCCESS`` on success, otherwise returns a matching error code. If there isn't enough memory available to map the file into the address space of the current process, the ``AURIE_INSUFFICIENT_MEMORY`` status code is returned. If the file cannot be open for reading, the ``AURIE_ACCESS_DENIED`` status code is returned. If the file is not a PE32 / PE32+ file, has a corrupted DOS header signature, or a corrupted NT header signature, the ``AURIE_INVALID_SIGNATURE`` status code is returned.