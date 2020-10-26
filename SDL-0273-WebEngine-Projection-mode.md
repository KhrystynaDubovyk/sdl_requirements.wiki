## Feature 1: Registration of WebEngine projection app with WEB_VIEW app hmi type

#### Scenario 1: SDL disallows to register application with `WEB_VIEW` app hmi type if the application has no permissions in policy table

#### Scenario 2: SDL disallows to register application with `WEB_VIEW` app hmi type only (application is not WebEngine app)

#### Scenario 3: SDL disallows to register application with WEB_VIEW app hmi type if WEB_VIEW HMI type isn't allowed for this app in policy

#### VC4 SDL must disallow to register application with WEB_VIEW app hmi type only if application's permissions were revoked in policy table

## Feature 2: WebEngine(WEB_VIEW) Application Activation
### As a user, I want a WebEngine projection app to be presented on HMI using system templates

#### Scenario 1: SDL must activate WebEngine projection app with `AppHMIType=WEB_VIEW

## Feature 3: WebEngine(WEB_VIEW) Application Adding a command
### As a user, I want to be able to add a command to WebEngine application's menu

#### VC1 SDL must transfer AddCommand request from WebEngine projection app to HMI
#### VC2 SDL must transfer ShowAppMenu request from WebEngine projection app to HMI when **MENU** button is selected by the user
#### VC3 SDL must transfer CloseApplication request from WebEngine projection app to HMI if the app does not use commands

## Feature 4: WebEngine(WEB_VIEW) Application Adding sub-menu
### As a user, I want to be able to add a sub-menu to WebEngine(`WEB_VIEW`) projection application's menu

#### VC1 SDL must transfer AddSubMenu request from WebEngine(`WEB_VIEW`) projection app to HMI
#### VC2 SDL must transfer ShowAppMenu request from WebEngine(`WEB_VIEW`) projection app to HMI when **MENU** button is selected by the user
#### VC2 SDL must transfer CloseApplication request from WebEngine(`WEB_VIEW`) projection app to HMI if app does not usesub menus

## Feature 5: WebEngine(WEB_VIEW) Application Interacting with pop-ups on WEB_VIEW template

#### VC1 SDL must transfer Alet/PerformInteraction requests as assigned

## Feature 6: WebEngine(WEB_VIEW) Application Changing template 

#### VC1 SDL must transfer Show request from WebEngine(`WEB_VIEW`) projection app to HMI

## Feature 7: WebEngine(WEB_VIEW) Application Adding widgets
### As a WebEngine(`WEB_VIEW`) projection app I want to add a widget 

#### VC1 SDL must transfer CreateWindow from WebEngine(`WEB_VIEW`) projection app to HMI

#### VC2 SDL must transfer CreateWindow request to create a widget duplicating main window from WebEngine(`WEB_VIEW`) projection app to HMI

#### VC3 SDL must send OnHMIStatus(hmi_level) to WebEngine(`WEB_VIEW`) projection app once widget is successfully created

#### VC4 SDL must transfer OnSystemCapabilityUpdated(affected window) from HMI to WebEngine(`WEB_VIEW`) projection app

## Feature 8: WebEngine(WEB_VIEW) Application Deactivation

#### VC1 SDL must send OnHMIStatus(NONE) to WebEngine(`WEB_VIEW`) projection app 

#### VC2 Once received BC.OnExitApplication with reason="RESOURCE_CONSTRAINT" from HMI  
SDL must 
* send BasicCommunication.OnAppUnregistered(unexpectedDisconnect: false) to HMI
* OnAppInterfaceUnregistered(reason="RESOURCE_CONSTRAINT") to WebEngine(`WEB_VIEW`) projection app
and close mobile connection

## Resources
#### Diagrams:
  * [AddSubMenuWebEngineApp](https://github.com/KhrystynaDubovyk/sdl_requirements/blob/master/detailed_docs/accessories/AddSubMenuWebEngineApp.png)
  * [AlertWebEngineApp](https://github.com/KhrystynaDubovyk/sdl_requirements/blob/master/detailed_docs/accessories/AlertLocalWebApp.png)
  * [PerformInteractionWebEngineApp](https://github.com/KhrystynaDubovyk/sdl_requirements/blob/master/detailed_docs/accessories/PerformInteractionWebEngineApp.png)
  * [ShowWebEngineApp](https://github.com/KhrystynaDubovyk/sdl_requirements/blob/master/detailed_docs/accessories/ShowWEB_VIEW.png)
  * [Create widget](https://github.com/KhrystynaDubovyk/sdl_requirements/blob/master/detailed_docs/accessories/CreateWindowLocalWebApp.png)
#### Proposal: [SDL-0273 WebEngine Projection mode](https://github.com/smartdevicelink/sdl_evolution/blob/master/proposals/0273-webengine-projection-mode.md)