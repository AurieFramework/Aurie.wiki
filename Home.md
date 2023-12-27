Welcome to the Aurie wiki!

To get started, see the [installation guide](https://github.com/AurieFramework/Aurie/wiki/Installation-Guide).

To view API documentation, see the links below:
- Early Launch
  - [ElIsProcessSuspended](https://github.com/AurieFramework/Aurie/wiki/API:-ElIsProcessSuspended)
- Memory Management
  - [MmGetFrameworkVersion](https://github.com/AurieFramework/Aurie/wiki/API:-MmGetFrameworkVersion)
  - [MmAllocatePersistentMemory](https://github.com/AurieFramework/Aurie/wiki/API:-MmAllocatePersistentMemory)
  - MmAllocateMemory
  - MmFreePersistentMemory
  - MmFreeMemory
  - [MmSigscanModule](https://github.com/AurieFramework/Aurie/wiki/API:-MmSigscanModule)
  - MmSigscanRegion
  - [MmCreateHook](https://github.com/AurieFramework/Aurie/wiki/API:-MmCreateHook)
  - MmHookExists
  - MmGetHookTrampoline
  - MmRemoveHook
- Module Management
  - [MdMapImage](https://github.com/AurieFramework/Aurie/wiki/API:-MdMapImage)
  - [MdIsImagePreinitialized](https://github.com/AurieFramework/Aurie/wiki/API:-MdIsImagePreinitialized)
  - [MdIsImageInitialized](https://github.com/AurieFramework/Aurie/wiki/API:-MdIsImageInitialized)
  - [MdIsImageRuntimeLoaded](https://github.com/AurieFramework/Aurie/wiki/API:-MdIsImageRuntimeLoaded)
  - MdMapFolder
  - MdGetImageFilename
  - [MdUnmapImage](https://github.com/AurieFramework/Aurie/wiki/API:-MdUnmapImage)
- Object Manager
  - [ObCreateInterface](https://github.com/AurieFramework/Aurie/wiki/API:-ObCreateInterface)
  - ObDestroyInterface
  - [ObGetInterface](https://github.com/AurieFramework/Aurie/wiki/API:-ObGetInterface)
- PE Parser
  - PpQueryImageArchitecture
  - PpFindFileExportByName
  - PpGetFrameworkRoutine
  - PpGetCurrentArchitecture
  - PpGetImageSubsystem
---
For internal API documentation, see the links below:
> [!WARNING]
> These functions may be altered or removed at any time without a major version increment. 
>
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