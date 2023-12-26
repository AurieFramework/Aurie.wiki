Scans a target module's .text section for an array of bytes, and returns the base address of the first match.

## Syntax
```cpp
size_t MmSigscanModule(
    [in] const wchar_t*       ModuleName,
    [in] const unsigned char* Pattern,
    [in] const char*          PatternMask
);
```

## Parameters
#### ModuleName
A null-terminated widestring containing the name of the module to scan. If the file extension is omitted, the default extension of ``.dll`` is appended. The string can include a trailing dot to indicate that the module name has no extension. You may specify either an absolute or relative path to the module, or just the name of the module. The name is compared (case insensitively) to the names of modules mapped into the address space of the current process.

If this parameter is ``nullptr``, the current process (.exe file) is scanned.

#### Pattern
An array of bytes to scan for inside the ``.text`` section of the target module. To scan a custom region of memory, see the [MmSigscanRegion](https://github.com/AurieFramework/Aurie/wiki/API:-MmSigscanRegion) function.

#### PatternMask
A string depicting the mask of the ``Pattern`` array of bytes. When pattern scanning for assembly instructions, you may often not know a part of the byte array (eg. relative jump offsets, or other RIP-dependant addressing). The caller must specify ``x`` for each known byte, and ``?`` for each unknown byte, the value of which is ignored when checking for a possible match.

## Return Value
The function returns the start address of the first match found inside the region scanned. In such cases where the pattern can't be found, the function returns ``0``.