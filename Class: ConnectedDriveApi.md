[index](../wiki/Module:%20index).ConnectedDriveApi

SDK class that expose the Connected Drive API.
It is not necessary to call login explicitly. The SDK will lazily call `login()` to (re)authenticate when necessary.

## Table of contents

### Constructors

- [constructor](../wiki/Class:%20ConnectedDriveApi#constructor)

### Methods

- [executeRemoteService](../wiki/Class:%20ConnectedDriveApi#executeremoteservice)
- [getStatusOfAllVehicles](../wiki/Class:%20ConnectedDriveApi#getstatusofallvehicles)
- [getVehicleDetails](../wiki/Class:%20ConnectedDriveApi#getvehicledetails)
- [getVehicles](../wiki/Class:%20ConnectedDriveApi#getvehicles)
- [login](../wiki/Class:%20ConnectedDriveApi#login)

## Constructors

### constructor

• **new ConnectedDriveApi**(`username`, `password`, `configuration?`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `username` | `string` |
| `password` | `string` |
| `configuration?` | `Configuration`<``true``\> \| `Configuration`<``false``\> |

## Methods

### executeRemoteService

▸ **executeRemoteService**(`vehicleVin`, `service`): `Promise`<void\>

Execute a Connected Drive remote service. This may throw if:
- specified vin isn't registered on the user
- remote services aren't activated on the car
- the car isn't online
- the car-user relation hasn't been confirmed
- the remote service takes too long time to complete. Default timeout 1 min.
- if a new remote service command is sent to the car before this action has completed.

#### Parameters

| Name | Type |
| :------ | :------ |
| `vehicleVin` | `string` |
| `service` | [RemoteService](../wiki/Enumeration:%20RemoteService) |

#### Returns

`Promise`<void\>

___

### getStatusOfAllVehicles

▸ **getStatusOfAllVehicles**(): `Promise`<[GetStatusOfAllVehiclesResponse](../wiki/Module:%20lib/@types/interfaces#getstatusofallvehiclesresponse)\>

Returns a list specifying the connectivity and Connected Drive service status of vehicles associated with the login credentials.

#### Returns

`Promise`<[GetStatusOfAllVehiclesResponse](../wiki/Module:%20lib/@types/interfaces#getstatusofallvehiclesresponse)\>

___

### getVehicleDetails

▸ **getVehicleDetails**(`vehicleVin`): `Promise`<[GetVehicleDetails](../wiki/Module:%20lib/@types/interfaces#getvehicledetails)\>

Returns details about a specific vehicle's supported Connected Drive services.

#### Parameters

| Name | Type |
| :------ | :------ |
| `vehicleVin` | `string` |

#### Returns

`Promise`<[GetVehicleDetails](../wiki/Module:%20lib/@types/interfaces#getvehicledetails)\>

___

### getVehicles

▸ **getVehicles**(): `Promise`<[GetVehiclesResponse](../wiki/Module:%20lib/@types/interfaces#getvehiclesresponse)\>

Returns a list specifying the physical configuration of vehicles associated with the login credentials.

#### Returns

`Promise`<[GetVehiclesResponse](../wiki/Module:%20lib/@types/interfaces#getvehiclesresponse)\>

___

### login

▸ **login**(): `Promise`<void\>

Authenticate with the Connected Drive API and store the resulting access_token on 'this'. This function is also called lazily by the SDK when necessary.

#### Returns

`Promise`<void\>
