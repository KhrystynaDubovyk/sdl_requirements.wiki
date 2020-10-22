## Restoring Interior vehicle data
 
## User Story 1: As a mobile application, I want Interior vehicle data subscriptions to be restored after unexpected disconnect or ignition cycle

#### VC 1: SDL must send GetInteriorVehicleData (subscribe=true) to HMI and store data received from HMI in cache

#### VC 2: SDL must resume Interior vehicle data subscription for the app internally (OnInteriorVehicleData notification from HMI should not be transmitted to mobile application)

#### VC 3: SDL must successfully resume interior vehicle data subscriptions to same `moduleType` with different `moduleIds` or with no `moduleIds`

#### VC 4: SDL must successfully resume interior vehicle data subscriptions to all default modules (without `moduleIds`)


## UseCase 1: Resumption of interior vehicle data without `module_Id`

_Pre-conditions:_

a. SDL and HMI are started  
b. An app(REMOTE_CONTROL) is registered and activated
c. The app is subscribed to moduleType_1

_Steps:_

1. Ignition Off or Unexpected disconnect occurs
2. App reregisters with `hashID` that equals stored value for the application

_Expected:_ 

3. SDL sends RC.GetInteriorVehicleData(subscribe=true, moduleType_1 , default_moduleId) to HMI during resumption data
4. HMI sends successful RC.GetInteriorVehicleData(moduleType_1, isSubscribed = true) response to SDL
5. SDL responds RegisterAppInterface(success: true, resultCode: SUCCESS) to the app 
6. SDL sends OnHashChange notification with updated `hashID` to the app

## Use Case #2: Resumption of interior vehicle data with same `moduleType` and with different `moduleIds`

_Pre-conditions:_

a. SDL and HMI are started  
b. An app(REMOTE_CONTROL) is registered and activated
c. The app is subscribed to moduleType_1 with moduleId_1 and moduleType_1 with moduleId_2

_Steps:_
1. Ignition Off or Unexpected disconnect occurs
2. App reregisters with `hashID` that equals stored value for the application

_Expected:_ 

3. SDL sends RC.GetInteriorVehicleData(subscribe=true, moduleType_1, moduleId_1) to HMI
4. SDL sends RC.GetInteriorVehicleData(subscribe=true, moduleType_1, moduleId_2) to HMI 
5. HMI sends successful responses to all SDL requests
6. SDL responds RegisterAppInterface(success: true, resultCode: SUCCESS) to the app 
7. SDL sends OnHashChange notification with updated `hashID` to the app after successful resumption

## Use Case #3: Resumption of interior vehicle data with all default modules

_Pre-conditions:_

a. SDL and HMI are started  
b. An app(REMOTE_CONTROL) is registered and activated
c. The app is subscribed to all default modules (without moduleId)

_Steps:_
1. Ignition Off or Unexpected disconnect occurs
2. App reregisters with `hashID` that equals stored value for the application

_Expected:_
3. SDL sends RC.GetInteriorVehicleData (subscribe=true, moduleType, default_moduleId) to HMI
4. HMI sends successful RC.GetInteriorVehicleData(isSubscribed = true) response for each default module to SDL
5. SDL responds RegisterAppInterface(success: true, resultCode: SUCCESS) to the app 
6. SDL sends OnHashChange notification with updated `hashID` to the app after successful resumption
___

## Error handling during Interior vehicle data resumption

#### VC 1: If during resumption HMI responds with error to GetInteriorVehicleData(subscribe=true) request, SDL must revert already subscribed data and fail resumption

#### VC 2: In case after reverting the subscription, there is no application subscribed to a certain module type, SDL must send GetInteriorVehicleData (subscribe=false) to HMI and clear cache for this module type

#### VC 3: SDL must send GetInteriorVehicleData (success=true, resultCode=`WARNINGS`) response to mobile application if application sends a request to subscribe to a module it's already subscribed

## Resources
#### Diagrams:
[MultipleAppCommonSubscriptions](https://github.com/KhrystynaDubovyk/sdl_requirements/blob/master/detailed_docs/accessories/MultipleAppCommonSubscriptions.png)

[MultipleAppErrorHandling](https://github.com/KhrystynaDubovyk/sdl_requirements/blob/master/detailed_docs/accessories/MultipleAppErrorHandling.png)

[MultipleAppErrorHandling](https://github.com/KhrystynaDubovyk/sdl_requirements/blob/master/detailed_docs/accessories/MultipleAppErrorHandling.png)

#### Proposal: [SDL-0188 Interior Vehicle Data resumption](https://github.com/smartdevicelink/sdl_evolution/blob/master/proposals/0188-get-interior-data-resumption.md)