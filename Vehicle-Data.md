![VehicleData](https://github.com/KhrystynaDubovyk/sdl_requirements/blob/master/detailed_docs/accessories/VehicleData_UC.png)

## Feature 1: As a mobile app, I want to get the current value of VehicleData param(s)

#### Scenario 1: SDL transfers valid and allowed by Policies request to HMI

**Given** App is registered and activated

**When** App sends GetVehicleData request 

**Then** SDL must validate the request  
**And** transfer it to HMI  
**And** respond with received resultCode from HMI to the app

---

#### Scenario 2: SDL does not transfer invalid request to HMI

**Given** App sends GetVehicleData request

**When** SDL validates the request is invalid

**Then** SDL must NOT transfer this request to HMI  
**And** must respond INVALID_DATA, success:false to the app

---

#### Scenario 3: SDL does not transfer the request disallowed by Policies

**Given** App sends GetVehicleData request

**When** SDL validates the request and it's disallowed by Policies

**Then** SDL must NOT transfer this request to HMI  
**And** must respond DISALLOWED, success:false to the app

---

#### Scenario 4: SDL responds with GENERIC_ERROR if HMI responds with missed mandatory parameters

**Given** SDL sends valid allowed by Policies request to HMI

**When** HMI responds with missed mandatory parameters

**Then** SDL must respond GENERIC_ERROR, success:false to the app

---

#### Scenario 5: SDL processing request with one and-or more allowed params and one and-or more NOT-allowed params by Policies

**Given** App sends GetVehicleData request

**When** The request contains one and-or more allowed params and one and-or more NOT-allowed params by Policies

**Then** SDL must transfer request to HMI with allowed params only (ignore the NOT-allowed params)  
**And** SDL must transfered VehicleData values received from HMI with "info" parameter listing the params disallowed by policies to the application

---

#### Scenario 6: SDL processing request with "parameters" field empty in PolicyTable

**Given** App sends GetVehicleData request

**When** The request has "parameters" field empty in PolicyTable

**Then** SDL must transfer the request with all requested parameters as is to HMI  
**And** respond with received resultCode from HMI to the app

---

#### Scenario 7: SDL processing request with the params that became disallowed after PTU

**Given** App sends valid, allowed be Policies GetVehicleData (`vd_param`) request  
**And** SDL successfully responds with received resultCode from HMI to the app

**When** PTU is performed with disabling permissions for `vd_param` parameter  
**And** App sends valid, allowed be Policies GetVehicleData (`vd_param`) request

**Then** SDL must NOT transfer this request to HMI  
**And** must respond DISALLOWED, success:false to the app

## Feature 2: As a mobile app, I want to subscribe to VehicleData

#### Scenario 1: SDL transfers valid and allowed by Policies request to HMI

**Given** App is registered and activated

**When** App sends SubscribeVehicleData request to SDL

**Then** SDL must validate the request (the PRC with the params are allowed by Policies)
**And** transfer it to HMI  
**And** respond with received resultCode from HMI to the app

---

#### Scenario 2: SDL does not transfer invalid request to HMI

**Given** App sends SubscribeVehicleData request

**When** SDL validates the request, the request is invalid

**Then** SDL must NOT transfer this request to HMI  
**And** must respond INVALID_DATA, success:false to the app

---

#### Scenario 3: SDL does not transfer the request disallowed by Policies

**When** SDL validates the request, the request contains parameter(s) not allowed by policies

**Then** SDL must NOT transfer this request to HMI  
**And** must respond DISALLOWED, success:false to the app

---

#### Scenario 4: SDL processing request with the params that became disallowed after PTU

**Given** App sends valid, allowed be Policies SubscribeVehicleData (`vd_param`) request  
**And** SDL successfully responds with received resultCode from HMI to the app

**When** PTU is performed with disabling permissions for `vd_param` parameter  
**And** App sends valid, allowed be Policies SubscribeVehicleData (`vd_param`) request

**Then** SDL must NOT transfer this request to HMI  
**And** must respond DISALLOWED, success:false to the app

---

#### Scenario 5: SDL does not transfer response with invalid params from HMI 

**Given** App is registered, activated and sends valid allowed SubscribeVehicleData (`vd_param`) request  

**When** SDL transfers the request to HMI  
**And** SDL receives invalid response for <vd_param> parameter

**Then** SDL must respond GENERIC_ERROR, success:false to the app

---

#### Scenario 6: SDL ignores a request to subscribe to already subscribed VD

**Given** App is registered, activated and successfully subscribed to `vd_param` 

**When** The same app sends a valid allowed by Policies request to subscribe to the same `vd_param` 

**Then** SDL must respond IGNOREDб success:false to the app

---

#### Scenario 7: SDL processing subscription for two apps to the same `vd_param` parameter

**Given** App_1 sends valid SubscribeVehicleData(vd_param=true) request to SDL  
**And** SDL transfers this request to HMI  
**And** App_1 is successfully subscribed to `vd_param`

**When** App_2 send valid request to subscribe to the same `vd_param` as App_1

**Then** SDL must NOT transfer this request to HMI  
**And** SDL must send SubscribeVehicleData response with (success = true, resultCode = "SUCCESS") to App_2

## Feature 3: As a mobile app subscribed to VD parameters, I want to receive notifications about these parameters' change from HMI

#### Scenario 1: SDL tranfers valid and allowed by Policies notification about VD params change from HMI to the subscribed app

**Given** App is registered, activated and subscribed to VehicleData changes notification

**When** HMI sends the notification about changes to SDL

**Then** SDL must transfer the notification with updated VehicleData value to subscribed mobile application

---

#### Scenario 2: SDL does not transfer invalid notification from HMI

**Given** App is registered, activated and subscribed to VehicleData changes notification 

**When** HMI sends OnVehicleData notification with invalid data for VehicleData parameter to SDL

**Then** SDL must ignore the notification, i.e. NOT transfer it to the app

---

#### Scenario 3: SDL does not transfer notification with disallowed by Policies parameters


**Given** App is registered, activated and subscribed to VehicleData changes notification  
**And** `vd_param` is not allowed by policies for OnVehicleData RPC

**When** HMI sends valid OnVehicleData notification with `vd_param` parameter data to SDL

**Then** SDL must ignore the notification, i.e. NOT transfer it to the app

---

#### Scenario 4: SDL processing notification with the params that became disallowed after PTU

**Given** App is registered, activated, and subscribed to `vd_param` parameter  

**When** PTU is performed with disabling permissions for `vd_param` parameter  
**And** HMI sends OnVehicleData notification with the `vd_param` parameter data to SDL

**Then** SDL must ignore the notification, i.e. NOT transfer it to the app

---

#### Scenario 5: SDL does not transfer valid and allowed by Policies notification about VD params change from HMI if the app is not subscribed to this parameter

**Given** App is registered, activated and subscribed to `vd_param` parameter  
**And** SDL treansfers valid OnVehicleData notifications with updates to `vd_param` to the app

**When** App unsubscribes from `vd_param` parameter  
**And** HMI sends valid OnVehicleData notification with `vd_param` parameter data to SDL

**Then** SDL must ignore the notification, i.e. NOT transfer it to the app

---

#### Scenario 6: SDL processing notification with only mandatory sub-parameters

**Given** App is registered, activated and subscribed to `vd_param` parameter  
**And** OnVehicleData RPCs and `vd_param` parameter are allowed by policies 

**When** HMI sends valid OnVehicleData notification with `vd_param` parameter data to SDL with only mandatory sub-parameters

**Then** SDL must transfer the notification to the subscribed mobile application

---

#### Scenario 7: SDL processing notification with only mandatory sub-parameters or with missing at least one mandatory sub-parameter

**When** HMI sends OnVehicleData notification with `vd_param` parameter data to SDL without at least one mandatory sub-parameter

**Then** SDL must ignore the notification, i.e. NOT transfer it to the app


## Feature 4: As a mobile app, I want to unsubscribe from VehicleData 

#### Scenario 1: SDL transfers valid and allowed by Policies unsubscribe request to HMI

**Given** App is registered and subscribed to `vd_param` parameter

**When** App sends valid UnsubscribeVehicleData request to SDL

**Then** SDL must validate the request  
**And** transfer it to HMI  
**And** respond with received resultCode from HMI to the app

---

#### Scenario 2: SDL processing a request to unsubscribe already unsubscribed VehicleData 

**When** App sends UnsubscribeVehicleData request to unsubscribe already unsubscribed VehicleData

**Then** SDL must respond INVALID_DATA, success:false to the app