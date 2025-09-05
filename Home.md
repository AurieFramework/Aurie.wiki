Welcome to the Aurie wiki, your guidebook for working with the Aurie Framework.

## Getting started
- [Project Architecture](https://github.com/AurieFramework/YYToolkit/wiki/Next:-Understanding-the-Aurie-ecosystem)
- [Installation Guide](https://github.com/AurieFramework/Aurie/wiki/Installation-Guide)
---

## API documentation
<details>
<summary> Early Launch </summary>

- [ElIsProcessSuspended](https://github.com/AurieFramework/Aurie/wiki/API:-ElIsProcessSuspended)
</details>

<details>
<summary> Memory Management </summary>

- [MmGetFrameworkVersion](https://github.com/AurieFramework/Aurie/wiki/API:-MmGetFrameworkVersion)
- [MmAllocatePersistentMemory](https://github.com/AurieFramework/Aurie/wiki/API:-MmAllocatePersistentMemory)
- [MmAllocateMemory](https://github.com/AurieFramework/Aurie/wiki/API:-MmAllocateMemory)
- [MmFreePersistentMemory](https://github.com/AurieFramework/Aurie/wiki/API:-MmFreePersistentMemory)
- [MmFreeMemory](https://github.com/AurieFramework/Aurie/wiki/API:-MmFreeMemory)
- [MmSigscanModule](https://github.com/AurieFramework/Aurie/wiki/API:-MmSigscanModule)
- [MmSigscanRegion](https://github.com/AurieFramework/Aurie/wiki/API:-MmSigscanRegion)
- [MmCreateHook](https://github.com/AurieFramework/Aurie/wiki/API:-MmCreateHook)
- [MmCreateUnsafeHook](https://github.com/AurieFramework/Aurie/wiki/API:-MmCreateUnsafeHook)
- [MmEnableHook](https://github.com/AurieFramework/Aurie/wiki/API:-MmEnableHook)
- [MmDisableHook](https://github.com/AurieFramework/Aurie/wiki/API:-MmDisableHook)
- [MmCreateMidfunctionHook](https://github.com/AurieFramework/Aurie/wiki/API:-MmCreateMidfunctionHook)
- [MmHookExists](https://github.com/AurieFramework/Aurie/wiki/API:-MmHookExists)
- [MmGetHookTrampoline](https://github.com/AurieFramework/Aurie/wiki/API:-MmGetHookTrampoline)
- [MmRemoveHook](https://github.com/AurieFramework/Aurie/wiki/API:-MmRemoveHook)
</details>

<details>
<summary> Module Management </summary>

- [MdMapImage](https://github.com/AurieFramework/Aurie/wiki/API:-MdMapImage)
- [MdIsImagePreinitialized](https://github.com/AurieFramework/Aurie/wiki/API:-MdIsImagePreinitialized)
- [MdIsImageInitialized](https://github.com/AurieFramework/Aurie/wiki/API:-MdIsImageInitialized)
- [MdIsImageRuntimeLoaded](https://github.com/AurieFramework/Aurie/wiki/API:-MdIsImageRuntimeLoaded)
- [MdMapFolder](https://github.com/AurieFramework/Aurie/wiki/API:-MdMapFolder)
- [MdGetImageFilename](https://github.com/AurieFramework/Aurie/wiki/API:-MdGetImageFilename)
- [MdUnmapImage](https://github.com/AurieFramework/Aurie/wiki/API:-MdUnmapImage)
</details>

<details>
<summary> Object Management </summary>

- [ObCreateInterface](https://github.com/AurieFramework/Aurie/wiki/API:-ObCreateInterface)
- [ObDestroyInterface](https://github.com/AurieFramework/Aurie/wiki/API:-ObDestroyInterface)
- [ObGetInterface](https://github.com/AurieFramework/Aurie/wiki/API:-ObGetInterface)
</details>

<details>
<summary> PE Parser </summary>

- [PpQueryImageArchitecture](https://github.com/AurieFramework/Aurie/wiki/API:-PpQueryImageArchitecture)
- [PpFindFileExportByName](https://github.com/AurieFramework/Aurie/wiki/API:-PpFindFileExportByName)
- [PpGetFrameworkRoutine](https://github.com/AurieFramework/Aurie/wiki/API:-PpGetFrameworkRoutine)
- [PpGetCurrentArchitecture](https://github.com/AurieFramework/Aurie/wiki/API:-PpGetCurrentArchitecture)
- [PpGetImageSubsystem](https://github.com/AurieFramework/Aurie/wiki/API:-PpGetImageSubsystem)
</details>

## Internal API documentation
> [!WARNING]
> These functions may be altered or removed at any time without a major version increment.<br/>
> Also, documentation is mostly missing.
> **Use these functions at your own risk.** 

<details>
    <summary>Internal functions</summary>

- Memory Management
  - MmpIsAllocatedMemory
  - MmpSigscanRegion
- Module Management
  - MdpQueryModuleInformation
  - MdpGetImagePath
  - MdpGetImageFolder
  - MdpGetNextModule
  - MdpGetModuleBaseAddress
  - MdpLookupModuleByPath
- Object Manager
  - ObpSetModuleOperationCallback
  - ObpGetObjectType
- PE Parser
  - PpiFindModuleExportByName
  - PpiQueryImageArchitecture
  - PpiGetNtHeader
  - PpiGetModuleSectionBounds
  - PpiRvaToFileOffset

</details>