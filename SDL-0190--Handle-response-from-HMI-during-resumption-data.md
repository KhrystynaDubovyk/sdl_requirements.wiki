## Feature 1: Data resumption after unexpected disconnect or ignition cycle

#### Scenario 1: SDL saves application persistence data and keeps it for 3 consecutive ignition cycles in case application was unexpectedly disconnected or if SDL was stopped during application registration

**Given** Application gets disconnected by unexpected disconnect/IGN_Off

**When** HMI sends OnExitAllApplications(SUSPEND)

**Then** SDL must perform persistence of app-related data to resumption list

---

#### Scenario 2: SDL starts data resumption process NOT earlier than `DuplicateName` and PolicyTable restrictions checks

**Given** Application re-registers after unexpected disconnect not later than 3 ignition consecutive cycles

**When** `DuplicateName` and PolicyTable restrictions check are passed successfully 

**Then** SDL must check `hashID` value of RegisterAppInterface request and start data resumption process

---

#### Scenario 3: SDL sends all required requests/notification for restoring persistent data when an app registers with the correct `hash_ID` 

**Given** Application re-registers after unexpected disconnect not later than 3 ignition consecutive cycles

**When** SDL checked that `hashID` (value of RegisterAppInterface request) equals the stored value for the application

**Then** SDL must send required requests for restoring persistent data

**_List with RPCs included to data resumption process:_**
 - AddCommand (Menu + VR)
 - AddSubMenu
 - CreateInteractionChoiceSet
 - SetGlobalProperties
 - SubscribeButton
 - SubscribeVehicleData
 - SubscribeWayPoints
 - CreateWindow
 - GetInteriorVehicleData (moduleType, moduleID, subscribe=true)

---

#### Scenario 4: SDL sends successful response to mobile application `RegisterAppInterfaceResponse(success=true,result_code=SUCCESS)` after persistence data is successfully resumed

**When** HMI sends all successful responses to SDL requests

**Then** SDL must send RegisterAppInterfaceResponse(success=true,result_code=SUCCESS) response  
**And** send OnHashChange notification with updated `hashID` to the application 

___

## Feature 2: Handling erroneous response from HMI during data resumption  

#### Scenario 1: SDL internally removes already restored data if during resumption process HMI responds with any kind of error or does not respond to any of requests

**Given** Application re-registers after unexpected disconnect not later than 3 ignition consecutive cycles

**When** SDL sends all required requests for restoring persistence data  
**And** HMI sends an erroneous response to any of the requests or doesn't send any response

**Then** SDL must revert already restored data with appropriate RPC  
**And** SDL must send RegisterAppInterfaceResponse(success=true,result_code=RESUME_FAILED) to mobile application

**_Impacted RPCs:_**
 - DeleteCommand
 - DeleteSubMenu
 - DeleteInteractionChoiceSet
 - ResetGlobalProperties
 - UnsubscribeButton
 - UnsubscribeVehicleData
 - UnsubscribeWayPoints
 - DeleteWindow
 - GetInteriorVehicleData(moduleType, moduleID, subscribe=false)

#### Scenario 2: SDL does not send unsubscribe requests to HMI in case some subscription data is already used by another application

**Given** App1 was subscribed to `data 1, 2`, App2 was subscribed to `data 2, 3, 4`  
**And** The apps got disconnected due to unexpected disconnect 

**When** Applications re-register after unexpected disconnect not later than 3 ignition consecutive cycles  
**And** SDL successfully performed resumption of App1 subscriptions (`data 1, 2`)  
**And** HMI sends an erroneous response to App2 (`data 2, 3, 4`) subscriptions resumption

**Then** SDL must not revert subscription to `data 2`  
**And** SDL must send RegisterAppInterfaceResponse(success=true,result_code=RESUME_FAILED) to App2 

___

## Feature 3: Resumption of subscriptions with multiple applications 

#### Scenario 1: If multiple applications are trying to restore the same subscription, SDL sends the only first subscription request to HMI

**Given** App1 was subscribed to `data 1, 2`, App2 was subscribed to `data 2, 3`  
**And** the apps got disconnected due to unexpected disconnect 

**When** App1, App2 re-register after unexpected disconnect (not later than 3 ignition consecutive cycles and with valid `hashID`)
**And** SDL performers resumption

**Then** SDL must send a request to subscribe to `data 2` only once, for the first application  
**And** After receiving successful response from HMI, SDL must send RegisterAppInterfaceResponse(success=true,result_code=SUCCESS) response to App1, App2

---

#### Scenario 2: If the first subscription was failed and application received `result_code=RESUME_FAILED` result code, SDL must send a request restoring the subscription for the second application

**Given** App1 was subscribed to `data 1, 2`, App2 was subscribed to `data 2, 3`  
**And** The apps got disconnected due to unexpected disconnect 

**When** SDL performers resumption for App1 `data 1, 2` and gets an erroneous response from HMI
**And** SDL must send RegisterAppInterfaceResponse(success=true,result_code=RESUME_FAILED) to App1  
**And** SDL must send a request to perform resumption for App2 `data 2, 3`


## Resources
#### Diagrams:
  * [UI.AddCommand](https://github.com/KhrystynaDubovyk/sdl_requirements/blob/master/detailed_docs/accessories/UI_AddCommand_Resumption.png)
  * [VR.AddCommand](https://github.com/KhrystynaDubovyk/sdl_requirements/blob/master/detailed_docs/accessories/AddCommandResumption.png)
  * [Navigation.SubscribeWayPoints](https://github.com/KhrystynaDubovyk/sdl_requirements/blob/master/detailed_docs/accessories/SubscribeWayPoints_Resumption.png)
  * [VehicleInfo.SubscribeVehicleData - MultipleAppCommonSubscriptions](https://github.com/KhrystynaDubovyk/sdl_requirements/blob/master/detailed_docs/accessories/MultipleAppCommonSubscriptions.png)
  * [VehicleInfo.SubscribeVehicleData - MultipleAppErrorHandling](https://github.com/KhrystynaDubovyk/sdl_requirements/blob/master/detailed_docs/accessories/MultipleAppErrorHandling.png)
  * [VehicleInfo.UnsubscribeVehicleData](https://github.com/KhrystynaDubovyk/sdl_requirements/blob/master/detailed_docs/accessories/MultipleAppErrorHandling_Unsubscribe.png)

#### Proposal: [SDL-0190 Handle response from HMI during resumption data](https://github.com/smartdevicelink/sdl_evolution/blob/master/proposals/0190-resumption-data-error-handling.md)