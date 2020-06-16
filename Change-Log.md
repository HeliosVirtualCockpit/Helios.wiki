# Full change log



# Helios 1.6 Changes from 1.4

There is no Helios 1.5, as this version number is historically reserved for use by Gadroc.
Changes described in this document are relative to version 1.4.2020.0315.  Any versions of 1.4 after that version 
represent a separate fork from 1.6 and may not be fully compatible with 1.6.

This document is up to date through commit: 145e3966c0f782133f90559e2d3c9128cdd01092

## New Feature: [[Interface Status]]
[text and video being created]

A new view in Profile Editor has been created to act as the hub for interface configuration and to monitor the progress of configuration of an interface or adaptation of a downloaded interface.  This new view can be recalled by the "View | Interface Status" item in the Profile Editor menu if it is not currently shown.  It is designed to be "torn off" the main view and displayed alongside the editors while working on configuring a profile, if screen space is available. 

It shows a list of all interfaces in the current profile.  Interfaces can be deleted (via Trashcan icon) or added (via Plus Sign icon) directly in this dialog.  Each inteface shows a status, which can be green (all ready to fly), orange (there are some warnings that require review), and red (configuration is invalid, it will probably not work.)

This dialog will by default be displayed automatically if any interfaces in the profile report warnings.  This behavior can be changed by configuring the "Show this View" pull down on the right side of this view.

The detail level displayed can likewise be configured by the "Filter Details" options also located on the right side of this view.

## New Feature: [[Control Center Console]]
[text and video being created]

Similar to the [[Interface Status]] view in Profile Editor, the Control Center also has a new status view.  It is called "Console" and can be called up by the switch "Console" in the Control Center main UI.  

- added warning and error log messages to status viewer
- added control center status changes to status viewer
- start now clears master caution

implemented share button for Control Center console
- anonymized some messages

## New Feature: multiple DCS installations

shared config for multiple features relating to DCS configuration
generated DCS location guesses from registry entries
- generated more DCS location guesses


## New Feature: DCS Interface support for Capt Zeen export modules
[text and video being created]

## New Feature: DCS Monitor Setup
[text and video being created]
Monitor setup now supports an option to disable viewport check
selecting third party solution for viewport mods fixed
now recommends removal of viewport provider interface(s)

improvements to combined monitor setup
- warnings now displayed and impact of generating anyway explained
- stored viewports that were generated for a different monitor layout are now
- considered stale and issue a warning
implemented combined monitor setup file

- monitor setup now shows reset monitors button when required
- monitor setup now shows save profile button when required

- required resolution now included in monitor setup status
- monitor setup now handles profile not having been saved

## New Feature: DCS Additional Viewports
[text and video being created]
F/A-18C readability patches added
added viewports for DCS F-16C

- ViewportTemplates now support changes for later DCS versions

implemented revert patches
- backup files are kept of original unpatched files in
- target location with version stamp extension
- additionally, if original file is not found, reverse
- patch is applied on revert

- if a patch set is selected from My Documents, it no longer pulls
- any inherited patches from *different* versions in the application folder
- this means you can place a full patch set into my documents for a new version of DCS
- and that is all that will be patched
- if the version of DCS is also supported by the application installed patches, patches
- continue to be inherited

patches now located in Patching\Patches and installed to Plugins\Patches

implemented viewport editing
- assigned stable colors to viewport templates
- added helios profile to generated viewport test files
implemented viewport patching UI

generation of simulator viewport templates
- some data received from Jabbers alternative DCS launcher project


## New Feature: Plugins
[text and video being created]
added support for plugin dlls other than phidgets

## New Feature: Unsupported Interfaces
Helios can now run a profile that contains unsupported interfaces
- if interfaces from plugins or later versions of Helios are not found,
- they are replaced with a dummy interface that preserves the XML and
- bindings in the profile, while doing nothing.  This permits editing and
- saving a profile without dropping all unknown interfaces.
 
## Control Center UI Changes
[text and video being created]
export.lua now reports errors to control center
- at most 1 message every helios_impl.alertInterval = 5.0 seconds

implemented high quality bitmap scaling
- option in control center preferences to use more expensive
- bitmap scaling for cases where bitmap noise is a problem using
- default linear scaling

Control Center splash screen can now be disabled in prefs
- Control Center can start instantly without it
- contributors are now shown in console if splash screen is disabled

jettison button removed from control center

command line help via --help or invalid options

control center UI changes
- added master caution
- added export status view
- added console 
- added status report sharing
- slider not hidden to maintain "real panel" look

implemented automatic loading of profile
- most recent matching profile loaded when airplane/vehicle changes on DCS
- disable in preferences

## Profile Editor UI Changes
[text and video being created]
switched to blue theme and fixed up installer
implemented panning profiled editor views with middle click drag
implemented ctrl+mousewheel zoom in profile editor
replaced old icons with Segoe MDL 2 Font in menu

moved some controls to "Custom Controls" folder: CustomDrum CustomTape CustomGauge
- PotentiometerWithTranslate (now called "Linear Potentiometer")

UI: controls now show their type in first property editor

reset monitors now supports orientation changes
- scaling will choose the larger of scaling by x or y
- if it can do so while including all controls
- this allows reset monitors from portrait to landscape and back without everything getting smaller and smaller

UI restyle
- font sizing
- bold font removal

UI restyling
- removed unnecessary use of bold fonts
- remove extra lines
- adjusted layout
- consistent font styles

command line help via --help or invalid options

### new common DCS interface UI
- interface redesigned
- added multiple DCS locations
- added vehicle impersonation
- added export module format selection
- added embedded module (profile can carry matching module inside it for less files to copy)
- switched advanced sections to collapsed groups with expander button instead of hidden

### Phantom Monitor fix configuration has been deprecated and removed from the UI.
- Please file a bug if this is a feature you were using and we will fix it and restore it to service

## New Control: Control Router
[text and video being created]
 separated linear and rotary click types


implemented control router
- interface that can have physical or virtual controls bound to channels
- each channel will claim the most recently selected rotary (for now) control
- and start controlling it according to the channel's scaling settings
- this can be used to implement a single physical knob interface controlling
- all rotaries by clicking on them

## Changed Control: all Rotary Controls
[text and video being created]

 
- massive refactoring of rotary controls
- - all rotary controls now support the same interaction styles and interfaces
- - this includes potentiometers, rotary encoders, and rotary switches
- - all can also be continuous (wrap around)
- - reimplemented all rotary controls except PotentiometerTranslateAndRotate
 
implemented radial precision rotary interaction style
- this additional "click type" style is used to move rotary controls very precisely
- if selected as the the interaction style / click type for the control

## Changed Control: all Image Controls

XAML vector drawings from user image files are now allowed
- everywhere an image is allowed
- image picker changed accordingly

## Changed Control: Text Display
- Additional _Scaling Mode_ configuration adds new accurate automatic font scaling and ability to turn off automatic font scaling
    |Mode|Behavior|
    |----|--------|
    |none|doesn't automatically scale font|
    |legacy|behaves like Helios 1.4 TextDisplay to avoid breaking layouts|
    |height|accurately adjusts font size based on height of the Text Display|

## Changed Control: Potentiometer T+R
- This device is now called _Linear Potentiometer_ and its UI has been corrected 

## Logging and Status Reporting Changes
[text and video being created]


logging is now done via NLog
- log rotation, archive
- log timestamps now have milliseconds
- - status report items now have same timestamps
- - this will allow log correlation in the future
- bindings are logged once at info level or every time at debug level
- logs are archived at every restart and every day to Log Archive folder
- logs are kept up to 7 days (at most 30 logs)
- any warning and errors are separately logged to Control Center Problems.log
- - and Profile Editor Problems.log
- - the presence of those log files indicates a problem is present
- the default log level is now info so that useful things are
- - actually logged in the field

Lua exceptions only logged once per trigger
- no longer crushing the log with repeated exceptions when
- Lua bindings throw for all unexpected input
- this happens with older CZ profiles that use Lua to parse
- multiplexed data when they are fed with the wrong airplane
- module, making Helios freeze up

- all status report items now have timestamps
- log correlatable timestamps have a status report item flag to indicate they are precise
- added exceptions to log format
- improved display and logging of unhandled exceptions

- status report files now generated in their own temp folder for ease of location
- status mesage now shows actual git repo from which we came

removed HeliosDiag.cmd because: 
- of privacy violations
- the information gathered isn't usually actually relevant to debugging any Helios problems due to lack of any meaningful logging

## Export.lua Changes
[text and video being created]

implemented module format types
- Capt Zeen's modules can now be loaded by the same export script that also supports Helios-generated drivers
- implemented new export protocol to request module types by name

rewrote Export.lua
- now a modular loader
rewrote export generation

implemented automatic loading of profile
- most recent matching profile loaded when airplane/vehicle changes on DCS
- disable in preferences

implemented export module compatibility

## Installer Changes
[text and video being created]
changed installation location to Program Files\Helios Virtual Cockpit\Helios[Dev]
_Documents folder (documentation and licenses) is now Documents in installation directory
templates now installed into app directory in program files

## System Requirements
[text and video being created]
- .NET Framework 4.7.2
- Windows 64-bit
- or Windows 32-bit using 32 bit installer (almost no testing is done on this build)

# Bug Fixes
- CustomGaugeRenderer now survives missing image
- Prevent crashes when DCS aircraft does not match profile
- Saved layouts are now discarded when upgrading to a new version of Helios that adds new UI panels instead of losing access to new panel
- UI panels can now be recovered from View menu even after loading saved layout (#216)
- Touch screen delay slider was always enabled on control center start
- Unhandled exceptions on main dispatcher now logged and displayed before program exit
- Control Center no longer overwrites settings changes from Profile Editor and vice versa
- Control Center no longer requires restart to receive latest settings from Profile Editor
- Profile Editor now shuts down cleanly if closed during profile load
- Scroll wheel now works in Profile Editor views with multiple scrollers
- Lua exceptions only logged once per trigger to prevent Helios from becoming unresponsive
- Fixed a crash that could happen if starting profile while DCS is already sending updates 
- Fixed a crash that could happen if profile was changed via Control Center UI while starting
- Dragging and dropping an item in Profile Editor while the view is zoomed now places the item accurately (#209)

# Implementation / Internal Changes
These are notes for Helios developers regarding additional changes made in the code base for 1.6:

### internal: AvalonDock
- switched to Dirkster.AvalonDock 4.x- 
- change in Avalon license to Ms-PL as a result

### internal: NLog
- log level can now be adjusted per component
- config file is NLog.config in Helios folder and can be edited in the field


### internal: Donate link now goes to wiki where we can maintain links

### internal: cleaned up project dependency tree

### internal: build.cmd now takes "test" argument instead of build number
- this will build the default build number without a tag, for build testing

### internal: support for expander-groupbox hybrid control

### internal: anonymizer utility replaces appearances of user name with variables
- support for URIs
- support for file paths

### internal: profile loading is now done in small chunks on main thread instead of separate thread
- this eliminates WPF object ownership issues
- and makes a lot of work arounds in the code obsolete
- deserializer no longer carries a dispatcher
- old profile manager API made deprecated and unimplemented
- profilemanager2 API is now default in configmanager
- Dispatcher is not necessary for synchronous work any more
- using application dispatcher for new asynchronous work

### internal: reset monitor work is now on main thread
- this fixes crashes in UI components that get notified when things move

### internal: interfaces are now removed from the profile on unload
- specifically, their Profile is set to null, so they can process this event the same as being deleted from the profile
- this means interfaces can keep resources alive as long as the profile is loaded and clean them up when the profile is replaced or Helios exits
- this helps with hardware interfaces like Phidgets

### internal: fixed crash bug on profile change via UI
- while profile was running or maybe in the process of starting, changed profile via the UI and managed to call OnProfileStopped without it having been started now ignored

### internal: added HeliosXmlModel base class
- this class can be used to directly and flexibly load/save configuration into an object in ReadXml/WriteXml

### internal: added HeliosInterfaceWithXml base class
- this interface has an XML model as its configuration data and
- provides all necessary glue

### internal: add interface dialog now supports async factories
- interface factories can optionally scan and generate available instances while the dialog is already displayed, allowing for long running searches
- async interface factories called back to shut down after Add Interface dialog completes

### internal: plugin projects can now reside outside Helios subtree
- include HeliosPlugin.targets from where ever

### internal: rewrote UDP transport to be thread safe
- various thread safety issues resolved by complete rewrite
- fixed a race condition in UDP interface under load: if starting under load, it was possible to process traffic before the protocol handler was installed and crash

### internal: implemented modal dialog boxes
- view models can now cause a modal dialog box to be displayed
- implemented share dialog for configuration check
- Modal dialog content can specify a default size and resizability for the dialog

### internal: now providing pixels per dip for font sizing
- as required by current Windows API
- no text scaling changes observed, but suspicious

### internal: added Application capability flag to start or not start keyboard server connection

### internal: provided various interface capabilities as optional interfaces that Helios interface objects can choose to implement
- IDynamicBindings
- IExtendedDescription
    - interfaces can now declare what happens if you remove them
    - interfaces can now describe what they do
- IHeliosInterfaceFactoryAsync
- IProfileAwareInterface
- IReadyCheck
- IResetMonitorsObserver
- IStatusReportNotify
- IViewportProvider

### internal: removed unused command line option to disable touchkit

### internal: removed unsafe references to ephemeral layout nodes of avalon dock

### internal: added sample program to try to build good example structure

### internal: massive refactoring of all DCS-related configuraiton

### internal: Helios UI Expander style now supports removing bottom border
- bottom border removed in toolbox expanders for readability

### internal: now using windows glyphs from icons font
- instead of drawing our own chevrons and delete button X
- instead of very low resolution legacy menu icons

### internal: added verbosity information to status messages
- this allows control center not to display too many info messages

### internal: numbered build disallowed if working directory dirty
- this avoids mismatch between build and its tag and also catches missing checkins

### internal: InitSubmodules
- as part of prebuild, InitSubmodules is compiled against git library and run to initialize submodules
- necessary since Visual Studio git client does not refresh submodules

### internal: factored XAML to use global styles for headings
- improved some layout

### internal: changes for style management
- base editor styles are now in resource dictionary in Helios
- this allows plugin dialogs to access them at design time and not rely on styles being applied by Profile Editor
- more dialogs are previewable at design time

### internal: support for DCS versions with 5 numbers
- DCS sometimes issues a release with a version number with 5 groups, i.e. a.b.c.d.e, even though windows does not recognize such version numbers
- care must be taken to handle this strangeness where DCS version numbers are processed

### internal: no longer fixing version of system packages to try to avoid dependency duplication

### internal: build configurations externalized from project files into shared files
- now building Any CPU again (not yet for installed release) to support blend and user code in design instances
- see [[Build Configurations]] topic in Wiki

### internal: command line build
- default version number changed to 1.6.1000.0
- [[build.cmd|Building a Release]] can be run as "build 1.6.BUILD.REVISION"
- this will create an installer that does major upgrade against any former build
- or "build test" to test build a dirty working directory
- all assembly version numbers now set from command line or single location
- extra rebuilds eliminated in Helios project
- removed xcopy post build steps from aircraft and helios dll

### internal: build number 1000-1999 now marks Helios as a development build
- permanent releases must be [[numbered|Version Numbers]] 1.6.3000 or higher
- will stop running 30 days after the last time ```TimeStamp.tt``` was executed
- uses "HeliosDev"
    - as the default documents folder (can be overridden from command line with -devdocuments)
    - as the product name
    - as the app instatallation folder
- using a separate upgrade code to be a different product
- shortcuts are created for Dev builds
    - these are separate from regular shortcuts and
    - no shortcuts for dev builds are put on desktop

### internal: using wild cards to no longer lists template files individually in helios project
- project files now use wildcards so they automatically include all templates or all bitmaps instead of listing each
- project has to be reloaded to recognize newly added files

### internal: stopped throwing on high DPI display
- logging an info message instead
- todo tag placed to correctly figure out why this happens
- see issue #151

### internal: implemented check in Profile Editor to avoid restoring an old layout
- that will lose new views that have been added to the software

### internal: build updates for visual studio 2019 16.5.1
- Visual Studio 19 patches required some project file fixes
- earlier Visual Studio may or may not work any more, so Visual Studio >= 2019 should always be used

### internal: Patching plugin created
- contains DCS Monitor Setup
- contains DCS Additional Viewports
- contains generic patching functionality

### internal: added private build to fork of google diff match patch
- fixed bug in diff-match-patch

### internal: factored composite visual to allow lack of auto bindings

### internal: factored TextDisplay base class to allow alternate descendants

### internal: all DCS interfaces now use DCSInterface base

### internal: removed per-user files from git
- per-user debugging settings and such were checked into the repo previously, now removed and gitignored

### internal: rebuilt control center forms
- now built from controls instead of bitmaps
- cleanup and renaming in preparation of export gen
- no more painted labels in preferences
- tighter and controllable packing for more switches
 
 ### internal: implemented hot reload functionality
- optional alternate way to start DCS Export script
- if running in this mode, the script will reload itself if
- changed on disk, without restarting DCS
- required script HeliosReload.lua is not shipped with Helios and is for developer use only

### internal: implemented ALIVE announcement from export Lua
- sent every 3 seconds if no other data is sent by export script
- this is required for Helios to discover the Export script's UDP client

### internal: tokenizer now creates extra tokens 
- to allow existing unsafe code to work without crashing

### internal: fixed RunProfile command corrupting the next/prev data

### internal: error reporting from HeliosExport16.lu
- messages are base64 encoded to defeat Helios protocol trying to parse them
- this requires "mime" lua module, which is apparently available under DCS
- if this requirement should become a problem, we can implement Base64encode ourselves easily

### internal: contributors are now shown alphabetically

### internal: image resources now checked for size
- image manager documentation corrected

### internal: fixed incorrect project settings copying too many dlls around

### internal: massive changes to control center settings
- all writable properties are now in separate file
- new file is ControlCenterPreferences.xml
- this avoids Profile Editor and Control Center both writing the same unprotected file and destroying all settings
- Control Center also resynchronizes the HeliosSettings.xml on profile start or preflight check to get latest changes that were made in Profile Editor
- control center now synchronizes helios settings file before starting profile
- reloads profile with new settings if any changes were detected

### internal: refactored Falcon interfaces into HeliosFalcon.dll plugin
- some images are duplicated in Helios.dll because they are referenced in existing profiles
- allows BMS folks to send each other just plugin for testing

### internal: implemented prebuild solution to allow a fresh clone to be built
- without requiring git command line
- builds and runs  its own git submodule update utility using libgit2sharp
- creates templates so they will be correctly added to projects when Helios.sln is opened
- removed all configurations except Release|x64 from BuildMeFirst

### internal: fixed A-10 vs A-10C controls mess
- images are still duplicated in Helios and aircraft DLL, because old profiles will refer to the images in the location where they were when the template was added to a profile
- profiles do not contain template references, so duplicate templates were removed
- all A-10 named templates and controls are now shown in "A-10C" categories in the Profile Editor, but they retain their true names so that Profiles do not break

### internal: installer build:
- SQL support now directly included in installer script
- don't stamp version into Lua: otherwise it will always be considered out of date even if it has the same contents required after upgrade

### internal: known folders
- known folders utility has properties for known folders including those that require GUIDs

# NOTE: Code from 1.4 Versions after 1.4.2020.0315 is not included in Helios 1.6

# 1.4.2020.0315 Release

* Fix for some post installation file level strangeness.  #204
* Fix for a silent failure due to a problem with RWR Bezel
* Significant restructure of the installer
* HeliosDiag.cmd Data Privacy Notice
* KeraLua update to 1.0.29.0

# 1.4.2020.0308 Release

* Regression fix for change in Lua 5.3 interpreter causing bindings to return integer #201
* Regression fix for rotary switch not working for the last position
* Installer change to make Iris and Keyboard Receiver delivery optional
* Improved diagnostics during initialisation
* New shortcuts for Control Center and Profile Editor to start with loglevel debug
* Removed Visual C++ Runtime dependency
* Control Center Version Check now checks GitHub and not gh-pages.  Also it has a better "Reminder" mechanism.  
	Version check added to "About" dropdown in Profile Editor #200

# 1.4.2020.0226 Release

#### Huge "Shout out" to derammo who was this release's primary contributor.  1.4.2020.0226 benefits from his many improvements and bugfixes.

* BMS F-16 - Altimeter fixes
	Added altimeter pressure reading
	fix for _airPressureDrum.Value only can accept 4 digits
	Added Altimeter Calibration reading from FlightData2
	Support barometric readings of altitude and pressure
	Use math.abs to get absolute value
	Read values from flightData2 to support barometric altitude and calibrated airpressure
* Keyboard Interface changes
	Bug relating to sending keys "RETURN" and "ENTER" fixed.  Both of these now send the ENTER key on
	the right of the main keyboard.  New "NUMPADENTER" sends the Enter key on the numeric keypad.
	This potentially needs profiles sending "RETURN" which previously activated the numeric pad enter
	to be changed to send "NUMPADENTER" instead #178
	New feature to force QWERTY keyboard keycodes to be sent to programs (such as BMS) which only
	understand keycodes and not keystrokes. #164
* A-10C
	fixed button command for MFCD brightness down
	Corrections to the values used by the interface for VHF AM Radio
* Bug fix for orphaned triggers and actions when there is a change in interface #173
* UDP traffic logging now only for loglevel Debug
* Fix for Reset monitors Bug where bindings don't move to the correct monitor #177 & #117
* Fix for CLR20r3 crash on release check when there is no internet connection #163
* Fix for crash on startup when Helios Settings file has been corrupted #106
* Fix for Text Display font size being incorrect when textbox is resized #146
* Fix for ArgumentOutOfRangeException on HeliosTextBox #158
* Installer changes to re-req the Visual C++ 2015-2019 Redistributable Runtime.  
	The installation is only attempted when using "Helios setup.exe".  14.24.28127.04 is the minimum level.
* Helios is now an x64-only offering
* HeliosDiag.cmd is delivered to aid the collection of diagnostic information
* Package Updates:
	* HidSharp 2.1
	* KeraLua 1.0.2.6
	* NLua 1.4.29 (including Lua 5.3)
* New Custom Drum and Custom Gauge controls added
* Fix for Reset Monitors: on reset from 5 to 3 screens, all controls lost #194

# 1.4.2019.1005 Release

* A-10C Interface
	* New devices for AN_ALR69V, TISL, DVADR and ACCELEROMETER
	* A-10C Interface completed, improvements in GuardedSwitch and CustomGauge, and new rotation option
	* Fixed:
		* "101", "IFFCC", "Ext Stores Jettison", fixed output buttom number.
		* All TISL values changed from IFFCC to the new device TISL.
		* Corrected the output buttons number of all IFF functions for the correct ones.
		* Added one missing position to Intercom, Transmitter Select Dial.

* M2000C Interface 
	* What’s new 
		* Improvement of guards on the Test and LG Panels: Made all 4 guards on this 2 panels working
		* Improvement of the Tacan Panel: add the 2 potentiometers and made them continuous and working
		* Improvement of VOR/ILS Panel: added the 2 potentiometers and made them continuous and working and made the Mode Selector working
		* Improvement of the HSI Panel: all the needles are working
	* Known issues 
  	  * Fuel Panel: the Fuel CrossFeed Switch doesn’t work, the two toggle switches don’t work (seem not to be used in DCS)
   	  * Master Caution lights Panel: still not working despite the modification with IndicatorPushButton. Seems the id is not the good one when clicking on the 2 indicators ?
          * HSI Panel: the potentiometer doesn’t work properly
          * ECM Box: the potentiometer is not working

* Controls:
	* Custom Gauge, chages to improve workflow and visuals
	* Guarded switch, added a new image for open state

* General:
	* Mousewheel support for some rotaries and pots in Control Center
	* Added a new rotation option on the editor: 180º Turn

* Interfaces DCS common:
	New DualRocker function, work like the normal rocker but this one return the actual arg value form DCS, too.

#### Bug Fixes:
* Fix for duplicate bindings #156 problem with autobindings

		
# 1.4.2019.0930 Release

* M2000C Interface 
	* Added the Fuel Panel with the 7 empty tanks indicators, the refueling indicator, the left and right neddle gauges and the JAUG and DETOT drums
	* Added the PPA Panel with the 8 indicators on the buttons, the 4 buttons and the 5 switches
	* Added the PCA Panel with the 17 indicators on the buttons, the 11 buttons, the 2 switches and the guard on the Jettison switch
	* Added the PCN	Panel with the 9 indicators, the 9 indicators buttons, the 10 keypad buttons and the Parameter selector working only from DCS to Helios
	* Added the TACAN Panel with the frequency display and the 2 switches (X/Y Mode and Mode Select) working only from DCS to Helios
	* Added the VOR/ILS Panel with the frequency display and the 2 switches (Power and Mode Select)	
	* Added the Engine Sensors Panel (still in beta) with the 2 needles and the drum
	* Added the HSI Panel (still in beta) with the drum, the 4 stop flags, the 2 needles, the green needle, the mode needle, the compass rose, the switch and the potentiometer
	* Added the ECM Box with the potentiometer and the 3 switches
	* Added the INS Panel with the 2 switches
	* Added the Test Panel with the 4 indicators, the 3 switches and the 3 guards on the switches
	* Improvement of the Engine Panel by adding the 2 guards
	* Improvement of the Landing Gear Panel by adding the guard for the gun safe switch  and the emergency landing gear lever
	* Improvement of the pictures of the cockpit to allow the new panels to work fine
	* Improvement of the Master Caution lights Panel, trying to make the 2 indicators clickable with the same solution as the PCN Panel
	* Miscellaneous: Added the Post Combustion Indicator, the 2 Fire Warning Indicators, the Demar Indicator, the 5 RWR indicators, the AOA needle

* Profile Editor now polices only adding one UDP interface.
* AV-8B Interface Elements
	* Autobinding Master Arm Panel added
	* Autobinding Gear and Flaps panel added
	* Autobinding Gear Indicator Panel added
	* Autobinding H2O Panel added
	* Autobinding Threat Indicator panel added
	* Autobinding RWR control panel added
	* Autobinding Cockpit as a single control
	* Autobinding AV-8B Radios now use text displays saving viewport exports
	* Known issues: there has had to be some breaking changes, so profiles may not work completely as they once did, but all new items are autobinding so hopefully can be fixed easily.
* Small change to UFC font to allow AV-8B decimal point 

# 1.4.2019.0908 Release

* Adjustments to the method to identify the scripts directory
* Graphical improvements to AV-8B SMC, FQIS, ODU, EDP, UFC, MFD including support for automatically
	binding the controls to the AV-8B interface if it has been added.  
	* Note:  We've tried to limit any beakages, but there are certain to be some issues with existing
	       AV-8B profiles.
* AV-8B ODU and UFC text based displays - to avoid viewports for these devices
* Fix for problem with new Export.lua not sending data after the first set of sends
* Refactoring to move images and templates from Helios.dll into aircraft specific dlls.  Any profiles which make use
	of images for M2000C, AV-8B or F/A-18C embedded within Helios will have to change references 
	from 
		`{helios}\Images\aircraft\xxxx.png`
	to 
		`{M2000C}\Images\xxxx.png, {AV-8B}\Images\xxxx.png, {FA-18C}\Images\xxxx.png`
* New Autobinding Caution Panel for Mirage 2000C
* Updates to the Interfaces for A-10C, F/A-18C, AV-8B, and Mirage 2000C to improve integration with the different
	types of DCS World installations

# 1.4.2019.0901 Release

* Profile Editor now polices only adding only one UDP interface.
* AV-8B Autobinding Cockpit as a single control
* AV-8B Radios now use text displays saving viewport exports
* A-10C DLL added and images can be referenced by `{A-10C}/Images/xxxx.png`
	
#### Shadowman's M2000C Status as of 31st August 2019

	* Caution Panel:  What is working:  all the indicators; all the switches
	* Master Caution Lights Panel:  What is working: 2 red and yellow PANNE indicators
	* Start Engine Panel:  The 5 switches work
	* Landing Gear Panel: the 3 switches, the landing gear lever, the emergency jettison lever and all the indicators are working	
	* Other:  Testing is incomplete, but more of the switches should work.				
	
	* Known Issues
		* Master Caution Lights Panel: this indicator has to be clickable to aknowledge the audio alarm and light off the 2 indicators
		* Start Engine Panel: Temporarily removed the two red Guard Covers because we are not able to use the switches/button under
		* Landing Gear Panel: two red Guard Covers removed; the emergency landing gear lever : it seems there is nothing coming from DCS
			and need to work a little on the RotarySwitch in CompositoVisual.cs

# 1.4.2019.0823 Release

* Adjustments made to templates for F-16 gauges, parts, etc in toolbox 
* Empty panel template created for toolbox
* Helios exports.lua plays nicely when in a chain of exports.
* Breaking backwards compatibility on the Hornet UFC (*** you'll need to re-add the F/A-18C Export.lua interface ***) 
*	Bug fix for Hornet UFC font (now 1.2)
*	Bug fix for datastream encoding in non-Latin locales.
* Bug fix for 10 second delay on profile start introduced in 1.4.2019.0616
* Special Guest submission from Jabbers.... Control Center size independent of the Windows scaling value - Let us know what you think 

# 1.4.2019.0616 Release

* Fixed bug stopping both Profile Editor and Control Center not running at the same time
* Extended the 0611 change log.
* Changed the Helios Update process and version checking
* Reduced the nagging frequency when there is a new release available
* Fix for Control Center window positioning not working.

# 1.4.2019.0611 Release

* Original Helios User Guide refreshed and included
* GNU LESSER GENERAL PUBLIC LICENSE file added to the distribution
* Returned missing BMS F-16 images
* New control - Potentiometer with Translate and rotate. (Rasmaninoff)
* New custom gauge providing standard way to create a new suction gauge with only one needle (Capt Zeen)
* Rectangle Fill control used to create instruments like the Su25 Fuel bars and Mi-8 doppler bars (Capt Zeen)
* Kneeboard control added (Capt Zeen)
* Black Shark Interface changes(Capt Zeen) 
	- Corrected Device numbers: PPK, ILLUMINATION INTERFACE, SIGNAL_FLARE_DISPENSER, STBY_ADI,  PSHK7, ZMS_3, K041
	- Added ACCELEROMETER device 61
	- Added CLOCK device 29
	- modified DH/DT device to NAV_SYSTEMS
	- modified Abris power swith from 1 0 to 1.0 0.0
	- Added plafond switch
	- Added lightimg auxiliar panel switch
	- Swapped values in INU fixating method swith from 1 to 0
	- Change device to the Datalink Power switch to DATALAINK
	- Corrected Pitot AOA switch
	- Corrected Pitot Hat RAM switch
	- Swapped values in Engine rotor anti-ice switch from 1 to 0
	- Added Baro QFE Knob encoder
	- Added lighting back panel switch
	- added lighting NAVG switch
	- added lighting main panel switch
	- Added lighting ADI HSI switch
	- Added UV26 Messages display
	- Added PVI message digits
	- Added EKRAN messages displays
	- Modified and corrected the Magnetic variation function
	- Modified device on Accelerometer Reset button to ACCELEROMETER and BUTTON_1
	- Corrected AC/DC Inverter switch from 01.f to 0.1f
	- Corrected fire extinguisher work/off/test guard values to float
	- Corrected EEG Power Turbine Test guard to floats
	- Magnetic variatoin selection btn_1 is a rotary encoder now
	- Latitude Correction btn_1 is a rotary encoder now
	- Added test backup adi button
	- Added Backup ADI Longitudinal Deviation Bar
	- Added Backup ADI Lateral Deviation Bar
	- Added ambient temperature
	- Corrected UV26 power guard and Test guard buttons numbers
	- Corrected System Bit selector to rotaryswitch
* Configurable reflectivity for front Glass of IFEI (derammo)
* Control Center Preference added to stop secondary mouse events that some touch screens generate afrter a touch event (derammo)
* Update Phidgets to version Phidget21 2.1.9 Build date Feb 15 2018 (KiwiLostInMelb)
* Fixed Phidgits crashing on startup and closure (KiwiLostInMelb)
* Fixed Phidgit's to handle out of range acceleration and travel entries entered in the Profile Editor (KiwiLostInMelb)
* Added events for startup, connect aircraft and shutdown - used for re-centering real guages before shutdown to a known state - needed with Phidgits interface as it doesnt remember state across restarts - eliminates broken needle issues. (KiwiLostInMelb)
* Added Key Press Receiver program (Runs on PC which is running DCS) to issue key presses on DCS machine served from Control Center running on a different PC (KiwiLostInMelb)   
* Added ability to send key presses to a different PC using TCP on port 9088 (KiwiLostInMelb)
* The usual minor bug changes

# 1.4.2019.0317 Release

* TextDisplay Control Added
* Hornet UFC updated to remove the need for a viewport
* Hornet IFEI updated to remove the need for a viewport
* Auto-binding for some devices to their intended interface
* MS33558 Font incorporated (c) Derek Higgs 2000 which some sites claim is postcardware but I was unable to find an address / email
* Seven Segment font incorporated (free for personal use) http://www.kraftilab.com/portfolio/7-segment-display-font/
* Reimplement the version checking for Control Center using HTTPS
* Minor bug fixes
* Distributing Iris Screen Exporter for people who run Control Center remotely (it is in the Helios directory in My Documents)
* Code corrected to identify destination directory for DCS, Betas and Alphas 
* Stricter version numbering which breaks the installer's version checking so previous Helios needs to be uninstalled manually.

# 1.4.2018.1008 Release

* F/A-18C Interface
* DCS Generic interface added.  This is an enabler for complex aircraft profiles from authors such as Capt Zeen.
* Prototype "Simple" interfaces for the Mirage 2000 and Mi-8
* Guard Switch (without Toggle) added to tool box controls
* A-10 NMSP and UFC Toolbox contents moved into "A-10"
* Mi-8 ADI gauge added

# 1.4.2018.0924 Beta 3 Release

* AV-8B Interface
* MiG-21Bis Partial Interface by Cylution
* Profile Editor zoom funtionality restored
* Various Profile Editor bug fixes
* New file extension for profile layout

# 1.4 Un-released (Gadroc Open Source)

* Switch to NuGet for dependency management
* Switch to open source license (GPLv3)
* Upgrade to AvalonDock 2
* Remove all traces of DRM
* Fix A-10C Master Caution Template
* Merge all "Gauge Packs" into main Helios assembly
* Upgrade Lua version

TODO
* Switch from Old Managed DirectX so SharpDX
* Move images out of assembly into filesystem
* Split Helios Assembly into Helios and HeliosUI (Move all dependencies on WPF to HeliosUI)
* Fix save/load crash bug on EOS servos
* Merge all DCS export.lua into one
* Fix value interpretation on lua expressions (Frank bug)
* Add exe scanning for CMSC, CMSP, Radio and PUI-800 (from forums)

# 1.3 Release - Build 191

* Fix crash when renaming analog inputs on EOS Devices
* Fix intermitant crash when trying to send data to EOS bus

# 1.3 Release - Build 190

* Attempt to fix always on top with DCS World 1.2.4

# 1.3 Release - Build 189

* Added "Autopilot - On Indicator" to BMS interface
* Fixed Phidgets Servo to properly configure and save servo type
* Update to EOS Bus v2
* Updated Phidgets.dlls
* Added Servo, Stepper and LED Output support to EOS bus
* Updated to properly detect DCS World 1.2.4
* Removed last references to SCSimulations (Install folder, Start menu folders)
* Removed last of license management code
* Fixed phidgets.dll in installer
* Fixed input calibaration save/load when output values are in reverse order
* Fixed setup for phidgets servo's using userdefined settings

# 1.2 Release - Build 176

* EOS Interface Enhancements
* Profile Editor: Added uncaught exception handling
* Control Center: Added uncaught exceptoin handling
* Increased EOS Direct scanning speed
* EOS Interface Editor: Added board active indicator

# 1.2 Release - Build 175

* Added EOS Interface Module

Changes
* Resolved bindings not showing up on Phidgets Servo Board

# 1.2 Release - Build 173

Changes
* Composite Controls (MFDs): Input bindings now load properly from a saved profile.

# 1.2 Release - Build 172

Changes
* A-10C Gauge Pack: Fixed colors on ADI ball
* A-10C Gauge Pack: Added Backup ADI
* Profile Editor: Moving controls up and down in the display order now reflects immediately
* General: Added ability to toggle "always on top" behavior on monitor properties
* Phidgets Servo Board: Fixed crash on exit if servo poperties where open
* Phidgets Servo Board: Fixed crash when servo was set outside it's limits.
* Profile Editor: Prevent names from having control characters added to them.
* Profile Editor: Add tool tip explaining validation errors.

Known Issues
* Old profiles may contain names with periods which cause bindings to be lost on save/load.
* DCS Black Shark Interace: VHF-1 & VHF-2 Power switches do not work as input bindings (bug in BlackShark 1.0.2 not Helios)

# 1.2 Release - Build 168

* Controls: Added Guarded Toggle Switches
* Profile Editor: Added ability for all controls to be rotated
* Profile Editor: Depricated Orientation setting on Toggle Switches (Existing profiles will load properly but new controls should use rotation)
* Profile Editor: Removed all "horizontal" control templates in favor of using rotation
* Profile Editor: Fixed crash when you create a zero width or height control
* Installer: Modified installer to check for both .Net 2.0 and Managed Direct X
* DCS Balck Shark Interface: Fixed EKRAN text extraction
* Profile Editor: Misc corrections in help text
* DCS FC2 Interface: Added support for 3rd Party scripts
* DCS Black Shark Interface: Fixed HSI rotary encoders (may require rebinding in your profile).
* DCS Black Shark Interface: Added fuel meter power switch
* DCS Black Shark Interface: Added Shkval Wiper Switch
* DCS Black Shark Interface: Added Anti-Collision Beacon switch
* DCS Black Shark Interface: Added SAI power switch
* DCS Black Shark Interface: Added rotor tip lights switch
* DCS Black Shark Interface: Added formation lights switch
* DCS Black Shark Interface: Reversed switch positin on laser range finder. (Require binding adjustment for existing profiles)
* DCS Black Shark Interface: Added fire extinghuiser controls
* DCS Black Shark Interface: Fixed AC/DC Inverter switch to be three way switch
* DCS Interfaces: Fixed guard on three way switches
* DCS Black Shark Interface: Added all indicators for PVI-800 Control Buttons
* DCS Black Shark Interface: Added LWS Power Switch, Self Test Button and ready lamp
* DCS Black Shark Interface: Added UV-26 power and self test switches
* DCS Black Shark Interface: Added VMS BIT Button
* DCS Black Shark Interface: Added PPK-800 System Prep panel switches
* DCS Black Shark Interface: Added INU Power/Heat Switches
* DCS Black Shark Interface: Added EKRAN/Hydraulics Power Switch
* DCS Black Shark Interface: Added Engine Power Indicator Export
* DCS Black Shark Interface: Added Engine/Gearbox Oil and Temperature data
* DCS Black Shark Interface: Added swing load auto / manual switch
* DCS Black Shark Interface: Added Gearbox oil reduction switch
* DCS Black Shark Interface: Added R-800 VHF-2 Test Button
* DCS Black Shark Interface: Added Magnentic Variation and Latitude Entry Controls
* DCS Black Shark Interface: Fixed Datalink ID and Master Mode Switches
* Falcon Interface: Added browse button for key file
* Falcon Interface: Fixed so callback list refreshes after changing keyfile
* Falcon Interface: Added BMS to falcon type selection
* Control Center: Removed Transparency from main window
* Control Center: Removed Transaprency from windows if background color is set.
* Profile Editor: Added ability to hide all controls by default
* Profile Editor: Toolbox Icons no longer respond to clicks.
* DCS A-10C Interface: Fixed ILS Volume and Khz frequency knob issues
* Profile Editor: Fixed arrow key movement bounds for rotated panels and controls
* Profile Editor: Fixed paste bug on checking bounds for rotated panels and controls
* Profile Editor: Removed annoying rectangle in profile explorer
* Four Way Hat Switch: Fixed hit boxes when switch is scaled.
* Profile Interface: Added action to launch an external application.
* Control Center: Added minize button, made power switch close application.
* Profile Editor: Fixed scaling of rotated panels and contorls
* Profile Editor: Fixed scaling of grouped items by corners other than bottom left
* Profile Editor: Fixed Profile Preview bug where it would mis-display monitor rectangles in some scenarios
* Profile Editor: Added reset monitors interface to allow easy switching of monitors including scaling
* Falcon Interface: Fixed light bit export for BMS 4.3.2
* DCS Interface (A-10C / Black Shark): Default axis/level items to increase acuracy of data.
* KA Gauge Pack: Fixed radar altimeter needle.
* Phidgets Interface: Added full support for Phidget Stepper controllers
* Phidgets Interface: Added beta support for Phidget Servo controllers (untested)
* Falcon Interface: Fixed nozzle position in BMS
* Falcon Interface: Fixed ftit output in BMS
* Falcon Interface: Fixed Indicated Altitude in BMS
* Control Center: Removed white border
* Profile Editor: Fixed controls not redrawing in editor
* Control Center: Added do not display again for Aero warning
* Profile Editor: Add working indicator to monitor reset
* DCS Intefaces (A-10C, KA-50, FC2): Removed log file from export.lua
* DCS A-10C Interface: Fixed UHF Radio Bindings
* DCS A-10C Interface: Added UHF Radio cover bindings
* DCS Black Shark Interface: Added support for Black Shark 2

# 1.1 Release - Build 146

* Fixes loading of profiles which have multiple DirectX interfaces of the same type

# 1.1 Release - Build 143

* DCS A-10C Interface: Fixed TACAN tens dial
* DCS A-10C Interface: Fixed Fire Bleed Air Detect button
* Profile Editor: Fixed crash bug when removing interface while it's open in the editor
* Profile Editor: Fixed error preventing multiple directx controllers with the same name from being available

# 1.1 Release - Build 142

* Profile Editor: Fixed Rotary Encoder to rotate when changing initial position
* Helios Control Center: Added addition log message at debug level
* DCS A-10C Interface: Fixed parsing error on non-english systems

# 1.1 Release - Build 140

* Profile Editor: Fixed bug where wrong data was saved in layout
* Profile Editor: Fixed crash on reload bug when invalid name is saved in layout
* DCS Interfaces: Updated Export lua to support broadcast addresses (untested)
* DCS A-10C Interface: Fixed ILS Window readout
* DCS A-10C Interface: Added IFF Reply and Test lamp 
* DCS A-10C Interface: Fixed Emergency Flood switch spelling (will require rebinding for this control)
* DCS Black Shark Interface: Fixed HSI range export
* DCS Black Shark Interface: Added PUI Station lamps to export
* Fixed bug on profile load preventing some profiles from reloading


# 1.1 Release - Build 133

* DCS Black Shark, A-10C, FC2 Interface: Added ability to remove Helios config
* DCS Black Shark, A-10C, FC2 Interface: Added ability manually set game path
* DCS Black Shark Interface: Added PUI-800 Station and Ammo displays
* Control Center: Added Donate Now button.
* Profile Editor: Added Donate Now menu item.
* Control Center: Added automatic version checking on startup.

# 1.1 Release - Build 132

* KA-50 Gauge Pack: Accelerometer
* KA-50 Gauge Pack: Radar Altimeter
* DCS Black Shark Interface: Added clock data triggers
* KA-50 Gauge Pack: Clock
* Fixed Hidden panel controls not properly redrawing when shown
* KA-50 Gauge Pack: EGT
* DCS A-10C Interface: Added PhantomMonitorFix
* Removed 10 minute time limit
* Fixed crash bug on cut & paste
* Added Phidgets Advanced LED board interface
* KA-50 Gauge Pack: ADI
* KA-50 Gauge Pack: Tachometer
* KA-50 Gauge Pack: Fuel Gauge
* DCS Black Shark Interface: Fixed tank fuel qty exports
* Phidgets Advanced LED: Fixed set brightness to automatically turn on led

# 1.1 Release - Build 124

* KA-50 Gauge Pack: Completed HSI
* DCS Black Shark Interface: Fixed HSI Commaned Course and heading exports
* KA-50 Gauge Pack: Blade Angle
* Fixed template manager causing Helios to crash
* Updated shortcut creation in installer
* Added KA-50 Gauge Pack to installer
* DCS Black Shark Interface: Added Commanded Altititude to Baro Altimeter output
* KA-50 Gauge Pack: Barometric Altimeter
* Added VC 2010 Runtime to installer
* Modified installer to not register Development version for file extensions
* KA-50 Gauge Pack: Completed Rotor RPM
* Added warning dialog for disabled Aero glass
* KA-50 Gauge Pack: Completed IAS

# 1.0 Release - Build 120

* Resolved new installer issues causing crash on start for some machines
* Installer changes to use regular shortcuts
* Additional fixes for nested panels and TouchKit
* Resovled text scaling while zooming
* Resovled F16 MFD corrupting profiles
* Resolved touckit issues with hidden panels
* Resolved a cut & paste crash bug when cut controls had bindings to it's parent panel
* Fixed Falcon Allied Forces export bug which prevented data export
* Added RWR Bezel for A10
* Fixed SAI pitch inversion

# 1.0 Release - Build 113 - 3/22/2011

* Fix for installer error causing Profile Editor to crash

# 1.0 Release - Build 112 - 3/21/2011

* DCS A-10C Interface: Reversed SAI Bank direction
* Fixed TouchKit support broken in build 111

# 1.0 Release - Build 111 - 3/21/2011

* Optimized for fewer screen redraws
* Added configuration option to adjust number of updates per second from DCS based simulations.
* DCS A-10C Gauge Pack: Resovled stuck key issue with MFDs
* Added full multi-touch capability with mutli-touch capabile touch screeen you can press and hold mutliple buttons or switch more than one switch.
* Fixed panel rotation so it works on first profile start
* Changed the way rotary switches and encoders are scaled when not uniformly scaled
* DCS A-10C Interface: Added Auxiliary Landing Gear bindings
* DCS A-10C Interface: Added Seat Arm Handle bindings
* New installer
* Consolidated all gauge packs into main Helios install.
* Small performance improvment in packet parsing
* Changed rendering loop for better performance and less laggy needles
* DCS Black Shark Interface: Fixed duplicate control issues with ARK-22 Antenna/Mode switches
* DCS Black Shark Interface: Fixed duplicate control issues with PVI Datalink Power Switch and PVI Brightness axis
* Fixed Helios so it will return itself to the top most windows every 3 seconds.
* Fixed lua script values becoming strings instead of numeric - No really I think I really fixed it this time

# 1.0 Release - Build 103 - 3/9/2011

* Fixed DCS switches to properly pass values as numbers instead of string for lua functions
* Added additional error trapping for DCS configuration
* Add additional error trapping around Add Interface dialog
* Disabled Add button on Add Interface dialog until an interface is selected
* DCS A-10C Interface: Fixed engine temperature to be more accurate
* DCS A-10C Interface: Fixed altimeter acurracy around rolling thousands altitude
* Digital Counters for gauges now properly roll digits so they are easier to read for multiples of ten being displayed
* DCS A-10C Interface: Added SAI pitch trim
* DCS Black Shark Interface: Fixed indicator push buttons to work correctly

### Experimental Add
* DCS Black Shark: Added UV-26 CMD Panel
* DCS Black Shark: Added PVI-800 Control Panel
* DCS Black Shark: Added PVTz-800 Data Link Panel
* DCS Black Shark: Added Autopilot panel
* DCS Black Shark: Added ADF ARK-22 panel
* DCS Black Shark: Added R828 Radio Panel
* DCS Black Shark: Added Signal Flare Panel
* DCS Black Shark: Added R-800 Radio Panel
* DCS Black Shark: Added Targeting Mode Control Panel
* DCS Black Shark: Added Engine Start-Up Panel
* DCS Black Shark: Added Intercom Panel
* DCS Black Shark: Added APU Panel
* DCS Black Shark: Added Electrical Panel
* DCS Black Shark: Added Fuel System Panel
* DCS Black Shark: Added Comm Power panel

# 1.0 Release Candidate 4 - 2/28/2011

Bug Fixes and Changes
* Fixed logging bugs causing crashes
* Changed default log level to Warning instead of Debug
* Added command line flags to disable touchkit integration (-t|--NoTouchKit)
* Added command line flags for log level (-l|--LogLevel [None | Error | Warning | Info | Debug])
* Fixed crash when clicking start when no profiles where available
* DCS A-10C Interface: Moved 3rd Party Script to end of Export.lua
* Added window triggers to all VHF Radio dials so you no longer have to format them in LUA Script
* Fixed DCS A-10C radio rotaries for final DCS A-10C release
* Fixed OpenFalcon crash when using shared textures
* Fixed background fill when running profile
* A-10C Gauge Pack: Fixed ADI Pitch Steering Bar and Glide Slope Indicator direction
* A-10C Gauge Pack: Fixed ADI Glide Scode Indicator scale
* A-10C Gauge Pack: Fixed Engine RPM needles
* Improved debug logging.
* DCS A-10C Interface: Added SAI value exports
* DCS A-10C, BS and FC2: Set export back to max of 30fps

# Experimental Adds
* DCS Black Shark: Added Magnetic Compass triggers/actions
* DCS Black Shark: Added Overhead Panel triggers/actions
* DCS Black Shark: Added Landing Gear Panel triggers/actions
* DCS Black Shark: Added Datalink panel triggers/actions
* DCS Black Shark: Added Laser Warning Receiver triggers/actions

# 1.0 Release Candidate 2 - 1/28/2011
* Settings and preferences are now store in My Documents Helios, so they will not be lost during upgrades
* Fixed Cut and Paste display order issues
* Fixed so you can't drag a control with negative top or left co-ordinates
* Fixed crash when opening second instance of Helios Control Center
* Fixed saving of panel rotation
* Fixed saving of monitor background fill
* Fixed reset monitors to not put panels outside monitor border
* DCS A-10C Interface: Added Secure Voice Panel, IFF Panel, Emergency Flight Control Panel, Intercom Panel
* DCS A-10C Interface: Emergency Flood switch is fixed
* DCS A-10C Interface: Fixed UHF Mode / Frequency Selector bindings
