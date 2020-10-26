## Feature 1: Restoring Interior vehicle data subscriptions
 
#### Scenario 1: SDL resumes Interior vehicle data subscriptions when RC app re-registers with the correct `hash_ID` after unexpected disconnect or ignition cycle

**Given** RC app is registered, activated and subscribed to some Interior vehicle data  
**And** unexpected disconnect or ignition cycle occurs

**When** The app re-registers after unexpected disconnect or IGN_OFF NOT later than 3 ignition consecutive cycles with actual `hashID`

**Then** SDL must send RC.GetInteriorVehicleData (subscribe=true) to HMI during resumption data
**And** send RegisterAppInterfaceResponse(success=true,result_code=SUCCESS) response to the app
**And** send OnHashChange notification with updated `hashID` to the application  

---

#### Scenario 2: SDL does not perform Interior vehicle data resumption if app registers in the 4th ignition cycle

**When** The app re-registers after unexpected disconnect or IGN_OFF the 4th ignition cycle

**Then** SDL must NOT send RC.GetInteriorVehicleData (subscribe=true) to HMI
**And** must send RegisterAppInterfaceResponse (success=true,result_code=RESUME_FAILED) to the application

---

#### Scenario 3: SDL responds with `WARNINGS` in case an app attempts to double subscribe to already subscribed `moduleType`

**Given** RC app is registered, activated, and subscribed to `moduleType_1`

**When** The app sends GetInteriorVehicleData(subscribe = true, `moduleType_1`)

**Then** SDL must NOT transfer RC.GetInteriorVehicleData request to HMI  
**And** NOT send OnHashChange notification to the app

## Feature 2: Error handling during Interior vehicle data resumption

#### Scenario 1: SDL reverts already subscribed data and fails resumption if during resumption HMI responds with an error to GetInteriorVehicleData request 

**Given** App is subscribed to `moduleType_1` and `moduleType_2`  
**And** App re-registers after unexpected disconnect with actual `hashId`

**When** SDL sends RC.GetInteriorVehicleData(moduleType_1, default_moduleId) to HMI and gets successful response  
**And** SDL sends RC.GetInteriorVehicleData(moduleType_2, default_moduleId)  
**And** HMI sends an erroneous response or doesn't send any response  

**Then** SDL must revert already subscribed `moduleType_1`  
**And** send RegisterAppInterfaceResponse (success=true,result_code=RESUME_FAILED) to the application

--- 

#### Scenario 2: In the case that after reverting the subscription, there is no application subscribed to a certain module type, SDL should send GetInteriorVehicleData (subscribe=false) to HMI and clear cache for this module type

## Resources
#### Diagrams:
  * [one_moduleType_without_moduleId](https://github.com/KhrystynaDubovyk/sdl_requirements/blob/master/detailed_docs/accessories/01%20one_moduleType_without_moduleId.png)
  * [two_apps_different_moduleTypes](https://github.com/KhrystynaDubovyk/sdl_requirements/blob/master/detailed_docs/accessories/02%20two_apps_different_moduleTypes.png)
  * [double_subscription_without_moduleId](https://github.com/KhrystynaDubovyk/sdl_requirements/blob/master/detailed_docs/accessories/03%20double_subscription_without_moduleId.png)
  * [double_subscription_without_moduleId](https://github.com/KhrystynaDubovyk/sdl_requirements/blob/master/detailed_docs/accessories/04%20double_subscription_without_moduleId.png)
  * [RAI2_after_erroneous_response_from_HMI](https://github.com/KhrystynaDubovyk/sdl_requirements/blob/master/detailed_docs/accessories/05%20RAI2_after_erroneous_response_from_HMI.png)
  * [resumption_of_two_RPCs_AddSubMenu&GIVD](https://github.com/KhrystynaDubovyk/sdl_requirements/blob/master/detailed_docs/accessories/06%20resumption_of_two_RPCs_AddSubMenu%26GIVD.png)
  * [error_to_one_of_interior_vehicle_data_Moduletype](https://github.com/KhrystynaDubovyk/sdl_requirements/blob/master/detailed_docs/accessories/07%20error_to_one_of_interior_vehicle_data_Moduletype.png)
  * [IVD_subscription_without_response_different_moduleTypes_2_apps](https://github.com/KhrystynaDubovyk/sdl_requirements/blob/master/detailed_docs/accessories/08%20IVD_subscription_without_response_different_moduleTypes_2_apps.png)
  * [erroneous_response_same_moduleTypes_different_moduleIds_2_apps](https://github.com/KhrystynaDubovyk/sdl_requirements/blob/master/detailed_docs/accessories/09%20erroneous_response_same_moduleTypes_different_moduleIds_2_apps.png)
  * [erroneous_response_2_apps_waiting_for_IVD_response_for_app2](https://github.com/KhrystynaDubovyk/sdl_requirements/blob/master/detailed_docs/accessories/10%20erroneous_response_2_apps_waiting_for_IVD_response_for_app2.png)
#### Proposal: [SDL-0188 Interior Vehicle Data resumption](https://github.com/smartdevicelink/sdl_evolution/blob/master/proposals/0188-get-interior-data-resumption.md)