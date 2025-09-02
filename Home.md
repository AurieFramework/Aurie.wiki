Welcome to the Aurie wiki!

To get started, see the [installation guide](https://github.com/AurieFramework/Aurie/wiki/Installation-Guide).<br/>
If you're looking to mod GameMaker games, you're probably looking for the [YYToolkit wiki](https://github.com/AurieFramework/YYToolkit/wiki).

To view API documentation, see the links below:
- Early Launch
  - [ElIsProcessSuspended](https://github.com/AurieFramework/Aurie/wiki/API:-ElIsProcessSuspended)
- Memory Management
  - [MmGetFrameworkVersion](https://github.com/AurieFramework/Aurie/wiki/API:-MmGetFrameworkVersion)
  - [MmAllocatePersistentMemory](https://github.com/AurieFramework/Aurie/wiki/API:-MmAllocatePersistentMemory)
  - [MmAllocateMemory](https://github.com/AurieFramework/Aurie/wiki/API:-MmAllocateMemory)
  - [MmFreePersistentMemory](https://github.com/AurieFramework/Aurie/wiki/API:-MmFreePersistentMemory)
  - [MmFreeMemory](https://github.com/AurieFramework/Aurie/wiki/API:-MmFreeMemory)
  - [MmSigscanModule](https://github.com/AurieFramework/Aurie/wiki/API:-MmSigscanModule)
  - [MmSigscanRegion](https://github.com/AurieFramework/Aurie/wiki/API:-MmSigscanRegion)
  - [MmCreateHook](https://github.com/AurieFramework/Aurie/wiki/API:-MmCreateHook)
  - [MmCreateMidfunctionHook](https://github.com/AurieFramework/Aurie/wiki/API:-MmCreateMidfunctionHook)
  - [MmHookExists](https://github.com/AurieFramework/Aurie/wiki/API:-MmHookExists)
  - [MmGetHookTrampoline](https://github.com/AurieFramework/Aurie/wiki/API:-MmGetHookTrampoline)
  - [MmRemoveHook](https://github.com/AurieFramework/Aurie/wiki/API:-MmRemoveHook)
- Module Management
  - [MdMapImage](https://github.com/AurieFramework/Aurie/wiki/API:-MdMapImage)
  - [MdIsImagePreinitialized](https://github.com/AurieFramework/Aurie/wiki/API:-MdIsImagePreinitialized)
  - [MdIsImageInitialized](https://github.com/AurieFramework/Aurie/wiki/API:-MdIsImageInitialized)
  - [MdIsImageRuntimeLoaded](https://github.com/AurieFramework/Aurie/wiki/API:-MdIsImageRuntimeLoaded)
  - [MdMapFolder](https://github.com/AurieFramework/Aurie/wiki/API:-MdMapFolder)
  - [MdGetImageFilename](https://github.com/AurieFramework/Aurie/wiki/API:-MdGetImageFilename)
  - [MdUnmapImage](https://github.com/AurieFramework/Aurie/wiki/API:-MdUnmapImage)
- Object Manager
  - [ObCreateInterface](https://github.com/AurieFramework/Aurie/wiki/API:-ObCreateInterface)
  - [ObDestroyInterface](https://github.com/AurieFramework/Aurie/wiki/API:-ObDestroyInterface)
  - [ObGetInterface](https://github.com/AurieFramework/Aurie/wiki/API:-ObGetInterface)
- PE Parser
  - [PpQueryImageArchitecture](https://github.com/AurieFramework/Aurie/wiki/API:-PpQueryImageArchitecture)
  - [PpFindFileExportByName](https://github.com/AurieFramework/Aurie/wiki/API:-PpFindFileExportByName)
  - [PpGetFrameworkRoutine](https://github.com/AurieFramework/Aurie/wiki/API:-PpGetFrameworkRoutine)
  - [PpGetCurrentArchitecture](https://github.com/AurieFramework/Aurie/wiki/API:-PpGetCurrentArchitecture)
  - [PpGetImageSubsystem](https://github.com/AurieFramework/Aurie/wiki/API:-PpGetImageSubsystem)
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