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
The function returns ``0`` on failure, or returns the RVA from the image base for the given export.

## Remarks
Given that an RVA is returned instead of a file offset, plugins that operate with files on-disk may need to convert the RVA into a file offset via the ``PpiRvaToFileOffset`` internal function.

Upon loading a PE file, you may use the offset returned by this function as an offset from the base address of the image.