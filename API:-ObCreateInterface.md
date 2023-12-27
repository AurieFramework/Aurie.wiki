Creates a global interface object for use by other modules.

## Syntax
```cpp
AurieStatus ObCreateInterface(
    [in] AurieModule*        Module,
    [in] AurieInterfaceBase* Interface,
    [in] const char*         InterfaceName
);
```

## Parameters
#### Module
The owner module of this interface. The interface is destroyed when this module unloads.

#### Interface
A pointer to a persistent instance of an interface inheriting from ``AurieInterfaceBase``. 
This interface must have at least the ``Create``, ``Destroy``, and ``QueryVersion`` methods defined.

#### InterfaceName
A unique name for the interface. Other modules can use this name to get a handle to the interface. This name is case-insensitive.