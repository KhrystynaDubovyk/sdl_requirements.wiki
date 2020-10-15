## Use Story 1
As a mobile application, I want to get HMI capabilities from SDL after Ignition OFF/ON cycle so that I can interact with the HMI efficiently.

#### Acceptance Criteria 1: SDL must persist HMI capabilities in `HMICapabilitiesCacheFile` in _SmartDeviceLink.ini_ 

**Given** During boot up mobile application requests HMI capabilities

**When** SDL checks `HMICapabilitiesCacheFile` in _SmartDeviceLink.ini_ 

**Then** SDL Core must persist HMI Capabilities received from headunit if `HMICapabilitiesCacheFile` is present in _SmartDeviceLink.ini_

**_Impacted RPCs:_**
  * UI.GetSupportedLanguages
  * UI.GetCapabilities
  * VR.GetSupportedLanguages
  * VR.GetCapabilities
  * TTS.GetSupportedLanguages
  * TTS.GetCapabilities
  * Buttons.GetCapabilities
  * VehicleInfo.GetVehicleType
  * RC.GetCapabilities
  * UI.GetLanguage
  * VR.GetLanguage
  * TTS.GetLanguage

#### Acceptance Criteria 2: SDL must create `HMICapabilitiesCacheFile` in case it is not present in `AppStorageFolder` in _SmartDeviceLink.ini_ 

**Given** During boot up and checking `HMICapabilitiesCacheFile` in _SmartDeviceLink.ini_ 

**When** `HMICapabilitiesCacheFile` variable is null/empty in _SmartDeviceLink.ini_ 

**Then** SDL Core must create the file and send requests to get all HMI capabilities from HMI

#### Acceptance Criteria 3: SDL must load the contents of `HMICapabilitiesCacheFile` 

**Given** During boot up mobile application requests HMI capabilities

**When** `HMICapabilitiesCacheFile` file is present in _SmartDeviceLink.ini_

**Then** SDL Core must use that as current system HMI capabilities


#### Acceptance Criteria 4: SDL must request HMI capabilities missing in `HMICapabilitiesCacheFile`

**When** Any capability is missing in `HMICapabilitiesCacheFile`

**Then** SDL Core must default back to hmi_capabilities.json file for corresponding capability and should send requests to get these capabilities from HMI


#### Acceptance Criteria 5: SDL must check HMI capabilities provided in HMI response against existing capabilities in `HMICapabilitiesCacheFile`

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
      3. Still follow the rest of the launch sequence.

#### Acceptance Criteria 6: SDL must overwrite contents of received Dynamic RPC in hmi_capabilities_cache.json file

**Given** Mobile application already obtained HMI capabilities in the ignition cycle

**When** HMI sends a Dynamic RPC with changes to capabilities

**Then** Core must overwrite contents of received notifications in hmi_capabilities_cache.json file and use this data until ignition cycle is performed

**_Dynamic RPCs:_**
  * UI.OnLanguageChange
  * VR.OnLanguageChange
  * TTS.OnLanguageChange
#### UI_OnLanguageChange
![UI_OnLanguageChange](https://github.com/KhrystynaDubovyk/sdl_requirements/blob/master/detailed_docs/accessories/UI_OnLanguageChange.png)

#### Acceptance Criteria 7: SDL must delete `HMICapabilitiesCacheFile` file when a master reset is performed

**Given** All HMI Capabilities are presented in `HMICapabilitiesCacheFile` 

**When** HMI sends OnExitAllApplications with reason `MASTER_RESET`

**Then** SDL Core must delete `HMICapabilitiesCacheFile` in AppStorageFolder in _SmartDeviceLink.ini_

## Resources

#### Diagrams:
#### Req issue:
#### Proposal: [SDL-0249 Persisting HMI Capabilities specific to headunit](https://github.com/smartdevicelink/sdl_evolution/blob/master/proposals/0249-Persisting-HMI-Capabilities-specific-to-headunit.md)