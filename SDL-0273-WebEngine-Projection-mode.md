## Use Story 1 Registration
### As a user, I want to register a WebEngine projection app with WEB_VIEW app hmi type

#### VC1 SDL must disallow to register application with `WEB_VIEW` app hmi type if the application has no permissions in policy table

#### VC2 SDL must disallow to register application with `WEB_VIEW` app hmi type only (application is not WebEngine app)

#### VC3 SDL must disallow to register application with WEB_VIEW app hmi type if WEB_VIEW HMI type isn't allowed for this app in policy

#### VC4 SDL must disallow to register application with WEB_VIEW app hmi type only if application's permissions were revoked in policy table

## Use Story 2 Activation
### As a user, I want a WebEngine projection app to be presented on HMI using system templates

#### VC1 SDL must activate WebEngine projection app with `AppHMIType=WEB_VIEW

## Use Story 3 Adding a command
### As a user, I want to be able to add a command to WebEngine application's menu

#### VC1 SDL must transfer AddCommand request from WebEngine projection app to HMI
#### VC2 SDL must transfer ShowAppMenu request from WebEngine projection app to HMI when **MENU** button is selected by the user
#### VC3 SDL must transfer CloseApplication request from WebEngine projection app to HMI if the app does not use commands

## Use Story 4 Adding sub-menu
### As a user, I want to be able to add a sub-menu to WebEngine(`WEB_VIEW`) projection application's menu

#### VC1 SDL must transfer AddSubMenu request from WebEngine(`WEB_VIEW`) projection app to HMI
#### VC2 SDL must transfer ShowAppMenu request from WebEngine(`WEB_VIEW`) projection app to HMI when **MENU** button is selected by the user
#### VC2 SDL must transfer CloseApplication request from WebEngine(`WEB_VIEW`) projection app to HMI if app does not usesub menus

[AddSubMenuWebEngineApp](https://github.com/KhrystynaDubovyk/sdl_requirements/blob/master/detailed_docs/accessories/AddSubMenuWebEngineApp.png)

## Use Story 5 Interacting with pop-ups
### As a user, I want to be able to interact with pop-ups on WEB_VIEW template

#### VC1 SDL must transfer Alet/PerformInteraction requests as assigned
[Alert](https://github.com/KhrystynaDubovyk/sdl_requirements/blob/master/detailed_docs/accessories/AlertLocalWebApp.png)

![PerformInteractionWebEngineApp](https://github.com/KhrystynaDubovyk/sdl_requirements/blob/master/detailed_docs/accessories/PerformInteractionWebEngineApp.png)

## Use Story 5 Changing template 
### As a user, I want to change a template of WebEngine app 

#### VC1 SDL must transfer Show request from WebEngine(`WEB_VIEW`) projection app to HMI

![ShowWEB_VIEW](https://github.com/KhrystynaDubovyk/sdl_requirements/blob/master/detailed_docs/accessories/ShowWEB_VIEW.png)

## Use Story 6 Adding widgets
### As a WebEngine(`WEB_VIEW`) projection app I want to add a widget 

#### VC1 SDL must transfer CreateWindow from WebEngine(`WEB_VIEW`) projection app to HMI

#### VC2 SDL must transfer CreateWindow request to create a widget duplicating main window from WebEngine(`WEB_VIEW`) projection app to HMI

#### VC3 SDL must send OnHMIStatus(hmi_level) to WebEngine(`WEB_VIEW`) projection app once widget is successfully created

#### VC4 SDL must transfer OnSystemCapabilityUpdated(affected window) from HMI to WebEngine(`WEB_VIEW`) projection app

![Create widget](https://github.com/KhrystynaDubovyk/sdl_requirements/blob/master/detailed_docs/accessories/CreateWindowLocalWebApp.png)

## Use Story 7 Deactivation
## As a user I want to deactivate WebEngine projection app 

#### VC1 SDL must send OnHMIStatus(NONE) to WebEngine(`WEB_VIEW`) projection app 

#### VC2 Once received BC.OnExitApplication with reason="RESOURCE_CONSTRAINT" from HMI  
SDL must 
* send BasicCommunication.OnAppUnregistered(unexpectedDisconnect: false) to HMI
* OnAppInterfaceUnregistered(reason="RESOURCE_CONSTRAINT") to WebEngine(`WEB_VIEW`) projection app
and close mobile connection