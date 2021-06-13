## Table of contents

### Enumerations

- [RemoteService](../wiki/Enumeration:%20RemoteService)
- [RemoteServiceExecutionState](../wiki/Enumeration:%20RemoteServiceExecutionState)
- [RemoteServiceExecutionStateDetailed](../wiki/Enumeration:%20RemoteServiceExecutionStateDetailed)
- [VehicleFeature](../wiki/Enumeration:%20VehicleFeature)

### Type aliases

- [GetRemoteServiceStatusResponse](../wiki/Module:%20lib/@types/interfaces#getremoteservicestatusresponse)
- [GetStatusOfAllVehiclesResponse](../wiki/Module:%20lib/@types/interfaces#getstatusofallvehiclesresponse)
- [GetVehicleDetails](../wiki/Module:%20lib/@types/interfaces#getvehicledetails)
- [GetVehiclesResponse](../wiki/Module:%20lib/@types/interfaces#getvehiclesresponse)
- [StartRemoteServiceResponse](../wiki/Module:%20lib/@types/interfaces#startremoteserviceresponse)

### Variables

- [RemoteServiceCommand](../wiki/Module:%20lib/@types/interfaces#remoteservicecommand)

## Type aliases

### GetRemoteServiceStatusResponse

Ƭ **GetRemoteServiceStatusResponse**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `event` | `Object` |
| `event.actions` | { `creationTime`: `string` ; `initStatus`: ``true`` ; `initiationError`: ``"NO_ERROR"`` \| `string` ; `rsDetailedStatus`: [RemoteServiceExecutionStateDetailed](../wiki/Enumeration:%20RemoteServiceExecutionStateDetailed) ; `rsError`: ``"NO_ERROR"`` \| `string` ; `rsStatus`: [RemoteServiceExecutionState](../wiki/Enumeration:%20RemoteServiceExecutionState)  }[] |
| `event.creationTime` | `string` |
| `event.eventId` | `string` |
| `event.lastUpdated` | `string` |
| `event.requestParams` | `string` |
| `event.rsEventStatus` | [RemoteServiceExecutionState](../wiki/Enumeration:%20RemoteServiceExecutionState) |
| `event.rsType` | [VehicleFeature](../wiki/Enumeration:%20VehicleFeature) |
| `event.rsTypeVersion` | ``"v1"`` |
| `event.uploads` | [] |
| `event.userid` | `string` |
| `event.vin` | `string` |

___

### GetStatusOfAllVehiclesResponse

Ƭ **GetStatusOfAllVehiclesResponse**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `vehicleRelationship` | { `confirmationType`: ``"FULL"`` \| `string` ; `connectivityStatus`: ``"ACTIVE"`` \| `string` ; `hasSecondaryRelation`: `boolean` ; `registrationNumber`: ``null`` ; `relationshipStatus`: ``"CONFIRMED"`` \| `string` ; `remoteServiceStatus`: ``"ACTIVE"`` \| `string` ; `subscriberStatus`: `string` ; `tokenId`: ``null`` ; `vin`: `string`  }[] |

___

### GetVehicleDetails

Ƭ **GetVehicleDetails**: { `name`: ``"cdpFeatures"`` ; `services`: ({ `name`: [VehicleFeature](../wiki/Enumeration:%20VehicleFeature) ; `portfolioId`: `string` ; `status`: ``"ACTIVE"`` \| `string`  } \| { `name`: ``"CLIMATE_FUNCTION_HEATING"`` \| ``"CLIMATE_FUNCTION_VENTILATION"`` \| ``"CLIMATE_FUNCTION_AIRCONDITIONING"`` \| ``"CLIMATE_CONTROL_ONETIME_TIMER"`` \| ``"CLIMATE_CONTROL_START_TIMER"`` \| ``"REMOTE_SERVICES"`` \| ``"INVOICES"`` \| ``"MANAGE_SMARTPHONES"`` \| ``"MYINFO"`` \| ``"MAP_INTERNET_PORTAL"`` \| ``"PAYMENT"`` \| ``"SECURITY_QUESTIONS"`` \| ``"SPM_DELETE"`` \| ``"SPM_ONLINE_CHANGE"`` \| ``"STORE"`` \| ``"OTP"``  })[]  }[]

___

### GetVehiclesResponse

Ƭ **GetVehiclesResponse**: { `basicType`: `string` ; `bodyType`: `string` ; `brand`: `string` ; `dcOnly`: `boolean` ; `doorCount`: `number` ; `driveTrain`: `string` ; `hasNavi`: `boolean` ; `hasRex`: `boolean` ; `hasSunRoof`: `boolean` ; `licensePlate`: ``null`` ; `maxFuel`: ``null`` ; `modelName`: `string` ; `modelYearNA`: ``null`` ; `series`: `string` ; `steering`: `string` ; `supportedChargingModes`: [] ; `vin`: `string`  }[]

___

### StartRemoteServiceResponse

Ƭ **StartRemoteServiceResponse**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `creationTime` | `string` |
| `eventId` | `Object` |
| `eventId.eventId` | `string` |
| `vin` | `string` |

## Variables

### RemoteServiceCommand

• `Const` **RemoteServiceCommand**: `Record`<[RemoteService](../wiki/Enumeration:%20RemoteService), [VehicleFeature](../wiki/Enumeration:%20VehicleFeature)\>
