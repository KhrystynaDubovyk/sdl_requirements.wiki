## User Story 1 As a mobile application, I want the data to be restored after unexpected disconnect or ignition cycle

#### VC 1: SDL must save application persistent data and keep it for 3 ignition cycles in case application was unexpectedly disconnected or if SDL was stopped during application registration

#### VC 2: SDL must perform the check of `hashID` value of RegisterAppInterface request NOT earlier than DuplicateName and PolicyTable restrictions check during application registration

#### VC 3: SDL must send all required requests/notification for restoring persistent data when an app registers with correct `hash_ID` 

**_Impacted RPCs:_**
 - AddCommand (Menu + VR)
 - AddSubMenu
 - CreateInteractionChoiceSet
 - SetGlobalProperties
 - SubscribeButton
 - SubscribeVehicleData
 - SubscribeWayPoints ![]()
 - CreateWindow
 - GetInteriorVehicleData (moduleType, moduleID, subscribe=true)
![AddCommandResumption](https://github.com/KhrystynaDubovyk/sdl_requirements/blob/master/detailed_docs/accessories/AddCommandResumption.png)
![SubscribeWayPoints_Resumption](https://github.com/KhrystynaDubovyk/sdl_requirements/blob/master/detailed_docs/accessories/SubscribeWayPoints_Resumption.png)

#### VC 4: SDL must send successful response to mobile application `RegisterAppInterfaceResponse(success=true,result_code=SUCCESS)` after successful responses are received for all requests sent to HMI

#### VC 5: SDL must send OnHashChange notification with updated `hashID` to mobile application

## UseCase 1: App data resumption after Ignition Off or Unexpected disconnect

_Pre-conditions:_

a.	SDL and HMI are started  
b.	Mobile application is running on SDL  
c.	Mobile application has some data that can be resumed  
e. 	Disconnection on Ignition Off or Unexpected transport disconnect occurs

_Steps:_

1.	App sends RegisterAppInterface request (not later than 3 consecutive ignition cycles)

_Expected:_

2.	Policies rules and DUPLICATE_NAME check is performed
3.	App passed Policies check successfully, registration is valid
4.	SDL validates `hashID` provided with RegisterAppInterface request
5.	`hashID` equals stored value for the application
6.	SDL resumes app persistent data sending all required _RPCs from resumption list_
7.	SDL responds RegisterAppInterface(success: true, resultCode: SUCCESS) to the app 
8.  SDL notifies HMI by OnAppRegistered (resumeVrGrammars:true) to restore VRgrammars persisted on HMI

**Exception 1**  
3.1.a App registration is invalid due to Policies rules  
3.2.b SDL does not register the app and returns RegisterAppInterface(DUPLICATE_NAME, success: false) response  
3.2.c SDL does not clean up resumption data

**Exception 2**  
5.1.a `hashID` does not equal stored value  
5.1.b SDL interrupts data resumption process  
5.1.c SDL responds RegisterAppInterface (success: true, resultCode: RESUME_FAILED) to the app  
5.1.d SDL notifies HMI by OnAppRegistered (resumeVrGrammars:false) to restore VRgrammars persisted on HMI  
5.1.e SDL cleans up all stored application related data  
5.1.f SDL starts data persistence process from the beginning after app re-sends all application data to SDL 

**Alternative flow 1:** App doesn’t register during 3 consecutive ignition cycles  
1.a.1 App sends RegisterAppInterface request on the 4th ignition on  
1.a.2 SDL clears all corresponding application-related data used for resumption

___

## User Story 2: As a mobile application, I want the data to be correctly handled when during resumption process HMI responds with error to requests to add persistent data or doesn't respond at all

#### VC 1: SDL must revert (internally remove) already restored data if during resumption process HMI responds with any kind of error or does not respond to any requests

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

#### VC 2: SDL must send RegisterAppInterfaceResponse(success=true,result_code=RESUME_FAILED) to mobile application after reverting persistent data

#### VC 3: SDL must revert restored data if HMI responds with erroneous resultCode to one request and successful resultCode to others

#### VC 4: SDL must not send unsubscribe requests to HMI in case some data, like a subscription, is already used by other applications

## UseCase 2: Handle response from HMI during resumption data  
_Pre-conditions:_

a. SDL and HMI are started  
b. App with valid `hashID` reregisters after Ignition Off or Unexpected disconnect  

_Steps:_
1. App sends any RPC from resumption list  
2. HMI responds with any kind of error or does not respond

_Expected:_
3. SDL reverts already restored data with appropriate RPC  
4. After reverting persistent data SDL responds RegisterAppInterfaceResponse(success=true,result_code=RESUME_FAILED) to the app

**Exception 1**  
In the case some subscription data is already used by other applications, this means that the subscription is actual and 
SDL should not send unsubscribe requests to HMI.
___

## Resumption of subscriptions with multiple applications 

#### VC 5: If multiple applications are trying to restore the same subscription, SDL must send the only first subscription request to HMI

#### VC 6: If the first subscription was failed and application received `result_code=RESUME_FAILED` result code, SDL must send a request restoring the subscription for the second application

## UseCase 3: Multiple apps subscription data resumption
_Pre-conditions:_

a. SDL and HMI are started  
b. App_1, App_2 are running on SDL    
c. App_1 is subscribed to vehicle data (`param_1`, `param_2`);  
   App_2 is subscribed to (`param_2`, `param_3`)  
d. Ignition Off or Unexpected disconnect occurs

_Steps:_ 
1. App_1, App_2 reregister with `hashID`
2. App_1 sends request to restore subscriptions (`param_1`, `param_2`) during resumption
3. SDL transfers request to HMI  
4. HMI responds with error resultCode  
5. SDL responds RegisterAppInterfaceResponse(success=true,result_code=RESUME_FAILED) to App_1  
6. App_2 sends request to restore subscriptions (`param_2`, `param_3`)  

_Expected:_  
7. SDL transfers request to HMI  
8. HMI responds with success resultCode  
9. SDL restores vehicle data (`param_2`, `param_3`) for App_2  
10. SDL responds RegisterAppInterfaceResponse(success=true,result_code=SUCCESS) to App_2

___

## Restoring Interior vehicle data
 
## User Story 3: As a mobile application, I want Interior vehicle data subscriptions to be restored after unexpected disconnect or ignition cycle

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

![MultipleAppCommonSubscriptions](https://github.com/KhrystynaDubovyk/sdl_requirements/blob/master/detailed_docs/accessories/MultipleAppCommonSubscriptions.png)

![MultipleAppErrorHandling](https://github.com/KhrystynaDubovyk/sdl_requirements/blob/master/detailed_docs/accessories/MultipleAppErrorHandling.png)

![MultipleAppErrorHandling](https://github.com/KhrystynaDubovyk/sdl_requirements/blob/master/detailed_docs/accessories/MultipleAppErrorHandling.png)
___

## Error handling during Interior vehicle data resumption

#### VC 1: If during resumption HMI responds with error to GetInteriorVehicleData(subscribe=true) request, SDL must revert already subscribed data and fail resumption

#### VC 2: In case after reverting the subscription, there is no application subscribed to a certain module type, SDL must send GetInteriorVehicleData (subscribe=false) to HMI and clear cache for this module type

#### VC 3: SDL must send GetInteriorVehicleData (success=true, resultCode=`WARNINGS`) response to mobile application if application sends a request to subscribe to a module it's already subscribed