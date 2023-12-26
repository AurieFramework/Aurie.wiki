Short description of what the function does.

## Syntax
```cpp
void MmGetFrameworkVersion(
    [out, optional] short* Major,
    [out, optional] short* Minor,
    [out, optional] short* Patch
);
```

## Parameters
#### Major
An pointer to a 16-bit buffer, which receives the major version of the Aurie Framework currently running. If this parameter is ``nullptr``, the function does not output the major version of the running framework.

Major version increments are likely to break modules made for previous versions by removing or altering APIs or module requirements.
#### Minor
An pointer to a 16-bit buffer, which receives the minor version of the Aurie Framework currently running. If this parameter is ``nullptr``, the function does not output the minor version of the running framework.

Minor version increments are unlikely to break modules made for previous versions, though they may deprecate some API functions.

#### Patch
An pointer to a 16-bit buffer, which receives the patch version of the Aurie Framework currently running. If this parameter is ``nullptr``, the function does not output the patch version of the running framework.

Patch version increments should not, by definition, break any existing plugin code, and only exist to fix potential bugs in the framework.