The Falcon Interface provides a way of defining what key information is needed by Helios in order for the profile to interface with Falcon BMS successfully. There are many users that have multiple versions of Falcon BMS loaded at any one time so Helios needs to know the version of BMS you're using with the current profile. The version field helps Helios find the directory for key files and some other files as well. 

## Interface Controls
### Version
The version combo box will always sort the installed Falcon BMS versions from highest numbers to lowest numbers. So 4.35 should come before 4.34 and so on. These values comes from the Windows registry.

### Key File
The key file text box allows you to select the key file that will be used with the current profile. The file selection button is to the right of the text box and when selected will take you to the user config directory of the currently selected Falcon BMS version.

### Focus Assist
This feature if checked will find the Falcon BMS window that is running and will force it into focus before sending a callback/keystoke to it. This ensures that if you've ALT-TAB'd out of the window for whatever reason that it is back in focus so any keystones that the profile sends isn't missed.

## Callback Checking
Once the key file is loaded into the interface the Falcon Interface will determine if there are any callbacks that are used in the profile that are not present in the key file. This will ensure you are aware of any bindings that may not work when selected. Any missing callbacks will be noted on the [[Interface Status]] page