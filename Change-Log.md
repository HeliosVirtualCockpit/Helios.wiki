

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
