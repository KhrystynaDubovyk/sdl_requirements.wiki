## Use Story 2
As a mobile application, I want to get actual HMI capabilities from SDL after HMI SW update.

### Acceptance Criteria 1: SDL must regenerate `HMICapabilitiesCacheFile` file when system SW version changes


**Given** App sends RAI after HMI SW update 

**When** SDL's local `ccpu_version` does not match with received from BC.GetSystemInfo(`ccpu_version`)

**Then** 
* SDL must delete `HMICapabilitiesCacheFile` and 
* Send `GetCapabilities` requests for each interface (VR, TTS, UI, etc) to HMI and persist the responses received from HMI to `HMICapabilitiesCacheFile`.
* SDL must set `IsHMICooperating` to true when HMI has responded to all the HMI capabilities requests.
* SDL must respond to all pending RAI requests from mobile applications.

### Acceptance Criteria 2: SDL must not persist capabilities after SW update if HMI doesn't respond to `GetCapabilities` requests 

**When** HMI does not send response for one ore more `GetCapabilities` requests or HMI sends errors

**Then** 
* SDL must fall back to default HMI Capabilities.
* SDL must NOT persist those capabilities in _cache_.
* SDL must set `IsHMICooperating` to true.
* SDL must respond to all pending RAI requests from mobile applications.

## Resources:
#### Diagrams:
#### Req issue:
#### Proposal: