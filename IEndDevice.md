## Summary
A physical device. This interface is implemented by TECDevice and TECValve.

## Properties
### Guid
Used for reflection purposes, same as Guid in ITECObject.

### Connection Methods
A list of IProtocol that represents the different methods that the device can connect.

### Name
### Description

## Development Notes
v1.8 It is intended that TECSubScope will observe the Connection Methods of its IEndDevices and let its parent connection choose an appropriate single IProtocol.