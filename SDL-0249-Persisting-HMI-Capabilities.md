
## Use Story 1
As a mobile application I want to get HMI capabilities from SDL after Ignition OFF/ON cycle so that I can interact with the HMI efficiently.

### Acceptance Criteria 1: SDL must persist HMI capabilities in `HMICapabilitiesCacheFile` in _SmartDeviceLink.ini_ 

**Given** During boot up mobile application requests HMI capabilities

**When** SDL checks `HMICapabilitiesCacheFile` in _SmartDeviceLink.ini_ 

**Then** SDL Core must persist HMI Capabilities received from headunit if `HMICapabilitiesCacheFile` is present in _SmartDeviceLink.ini_


### Acceptance Criteria 2: SDL must create `HMICapabilitiesCacheFile` in case it is not present in `AppStorageFolder` in _SmartDeviceLink.ini_ 

**Given** During boot up and checking `HMICapabilitiesCacheFile` in _SmartDeviceLink.ini_ 

**When** `HMICapabilitiesCacheFile` variable is null/empty in _SmartDeviceLink.ini_ 

**Then** SDL Core must create the file and send requests to get all HMI capabilities from HMI

### Acceptance Criteria 3: SDL must load the contents of `HMICapabilitiesCacheFile` 

**Given** During boot up mobile application requests HMI capabilities

**When** `HMICapabilitiesCacheFile` file is present in _SmartDeviceLink.ini_

**Then** SDL Core must use that as current system HMI capabilities


### Acceptance Criteria 4: SDL must request HMI capabilities missing in `HMICapabilitiesCacheFile`

**When** Any capability is missing in `HMICapabilitiesCacheFile`

**Then** SDL Core must default back to hmi_capabilities.json file for corresponding capability and should send requests to get these capabilities from HMI


### Acceptance Criteria 5: SDL must check HMI capabilities provided in HMI response against existing capabilities in `HMICapabilitiesCacheFile`

**Given**  When receiving HMI response for any of the UI/VR/TTS/Buttons/VehicleInfo/Navigation/RC capabilities

**When** SDL checks if `HMICapabilitiesCacheFile` file already has the data set received in HMI response

**Then**
   1. If no :
      1. Write the response data to `HMICapabilitiesCacheFile` file.
      2. Do not send corresponding request to get HMI capabilities to HMI for subsequent ignition cycles, follow rest of launch sequence requests/notifications as applicable.
      3. Use this new data set for usages by apps/SDL Core communication until ignition cycle is performed.
   2. If yes : 
      1. Do not overwrite the response to `HMICapabilitiesCacheFile` file.
      2. Do not send corresponding request to get HMI capabilities to HMI for subsequent ignition cycles.
      3. Still follow rest of launch sequence.

### Acceptance Criteria 6: SDL must overwrite contents of received Dynamic APIs in hmi_capabilities_cache.json file

**Given** Mobile application already obtained HMI capabilities in the ignition cycle

**When** HMI sends UI.OnLanguageChange/TTS.OnLanguageChange/VR.OnLanguageChange with changes to capabilities

**Then** Core must overwrite contents of received notifications in hmi_capabilities_cache.json file and use this data until ignition cycle is performed.

### Acceptance Criteria 7: SDL must delete `HMICapabilitiesCacheFile` file when a master reset is performed

***

## Use Story 2
As a mobile application I want to get actual HMI capabilities from SDL after HMI SW update.

### Acceptance Criteria 1: SDL must regenerate `HMICapabilitiesCacheFile` file when system SW version changes


**Given** App sends RAI after HMI SW update 

**When** SDL's local `ccpu_version` does not match with received from BC.GetSystemInfo(`ccpu_version`)

**Then** 
* SDL must delete `HMICapabilitiesCacheFile` and 
* Send `GetCapabilities` requests for each interface (VR, TTS, UI etc) to HMI and persist the responses received from HMI to `HMICapabilitiesCacheFile`.
* SDL must set `IsHMICooperating` to true when HMI has responded to all the HMI capabilities requests.
* SDL must respond to all pending RAI requests from mobile application.


### Acceptance Criteria 2: SDL must not persist capabilities after SW update if HMI doesn't respond to `GetCapabilities` requests 

**When** HMI does not send response for one ore more `GetCapabilities` requests or HMI sends errors

**Then** 
* SDL must should fall back to default HMI Capabilities.
* SDL must NOT persist those capabilities in _cache_.
* SDL must set `IsHMICooperating` to true.
* SDL must respond to all pending RAI requests from mobile application.


## Resources:
#### Diagrams:
#### Req issue:
#### Proposal: