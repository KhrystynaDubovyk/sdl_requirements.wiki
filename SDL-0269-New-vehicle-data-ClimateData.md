
## Feature 1: As a Client, I want to get the current value of `ClimateData`

**Given** App is registered and activated

**When** App sends a request to obtain current value of `ClimateData`

**Then** SDL must validate the request  
**And** transfer it to HMI  
**And** respond with received resultCode from HMI to the app

**Impacted RPC**: [GetVehicleData](https://github.com/smartdevicelink/rpc_spec/blob/master/MOBILE_API.xml#L6670)

## Feature 2: As a Client, I want to subscribe to `ClimateData`

**Given** App is registered and activated

**When** App sends a request to subscribe to `ClimateData`

**Then** SDL must validate the request  
**And** transfer it to HMI  
**And** respond with received resultCode from HMI to the app

**Impacted RPC** [SubscribeVehicleData](https://github.com/smartdevicelink/rpc_spec/blob/master/MOBILE_API.xml#L6160)

## Feature 3: As a Client subscribed to `ClimateData` parameters, I want to receive notifications about `ClimateData` changes

**Given** App is registered, activated and subscribed to `ClimateData` changes notification

**When** HMI sends the notification about changes to `ClimateData` to SDL

**Then** SDL must transfer the notification with updated `ClimateData` value to subscribed mobile application

**Impacted RPC** [OnVehicleData](https://github.com/smartdevicelink/rpc_spec/blob/master/MOBILE_API.xml#L8531)

## Feature 4: As a Client subscribed to `ClimateData`, I want to unsubscribe from it

**Given** App is registered and subscribed to `ClimateData`

**When** App sends a valid request to SDL to unsubscribe from `ClimateData`

**Then** SDL must validate the request  
**And** transfer it to HMI  
**And** respond with received resultCode from HMI to the app

**Impacted RPC** [UnsubscribeVehicleData](https://github.com/smartdevicelink/rpc_spec/blob/master/MOBILE_API.xml#L6418)