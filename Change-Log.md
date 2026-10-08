<details>
<summary markdown="span">Click to see details of 1.6.620</summary>

# Release 1.6.6200.7
1. New clickable Rotary Switch control introduced. #956 @BlueFinBima 
1. Clickable area for Clickable Potentiometer, Clickable Rotary Encoder and Clickable Rotary Switch controls have been changed from a rectangle to an ellipse.  @BlueFinBima 
1. New function to add opacityto the TextDisplay, NumericTextDisplay, and TextDecoration controls.  These controls also have output bindings which trigger when the Alpha channel is either at the min or max. @BlueFinBima 
1. Fix for the CH-47F MFD rockers appearing to stick.   @BlueFinBima
1. CH-47F SFD's brought up to date and given a clickable encoder.  SFDs and now auto binding. @BlueFinBima
1. CH47-F templates updated to indicate that patches are not necessary for most of the viewports.  @BlueFinBima
1. Interfaces submodule commit for the F-100D @MadKreator37      
1. Fix for a number format unhandled exception on a ParseDouble in EffectColorAdjuster  #957 @BlueFinBima
1. Add file extensions for .hpf and .helios16 to the 32 bit installer. @BlueFinBima
1. Updates for recent changes to CH-47F and UH-60L interfaces.  @MadKreator37  
1. Updates for recent changes to F-14 interfaces.  @mphillippi7804 
1. Fix to introduce InvariantCulture double parsing to the ProcessNetworkData method of the PushButton and Switch. #955 @BlueFinBima
1. Increase the maximum integer argument size when creating element IDs (Args) in the driver Lua.  @BlueFinBima
1. CH-47F Patch retirements for MFDs, CDUs and Chronometers which have been included in the base module. @BlueFinBima
1. Add F-14BU to the Mod list to allow the existing CZ profile to be used with the new module from HeatBlur. @BlueFinBima
1. Add Control Center Keyboard shortcut Ctl+S to start a profile.@BlueFinBima
1. Add a new option to the GeneratePatches -m to allow the patch-margin to be increased.  This is needed because with the default value, multiple diffs are created for the same line which can result in patches being applied but not verified. @BlueFinBima
1. Increase the toolbar TorqueBarGauge number of bars from 22 to 30.  @BlueFinBima
1. New patches for the UH-60L which are generated with -m 16. @BlueFinBima
1. Change the PushButton ProcessNetworkValue parsing to use InvariantCulture.  @BlueFinBima
1. Fix for the patch backup having a double period in the name. #953  @BlueFinBima
1. Add a new option to the GeneratePatches -m to allow the patch-margin to be increased.  This is needed because with the default value, multiple diffs are created for the same line which can result in patches being applied but not verified.  @BlueFinBima
1. Increase the toolbar UH-60L TorqueBarGauge number of bars from 22 to 30.  @BlueFinBima
1. New patches for the UH-60L VIDS which are generated with -m 16. #953 @BlueFinBima
1. Remove background material color for 3d renders as requested in #952 @BlueFinBima
1. Rework UH-60L exports to stabilize bargraphs by adding patches to the module.  @BlueFinBima
1. Change to the UH-60L IAS and VVI were also done. @BlueFinBima
1. Update the UH-60L JSON interface. @BlueFinBima
1. Changed the background colour for the bargraph displays.  @BlueFinBima
1. Changes UH-60L IAS and VVI to %0.5f  @BlueFinBima
1. Update Background colours for UH-60L IAS and VVI.  @BlueFinBima
 
### From 1.6.618  Fix 2 (which was not generally released)

1. Change IRIS Configuration to reflect current xml for the background element.  @BlueFinBima
1. Correcting RADALT font for the Chinook and Blackhawk.  @BlueFinBima
1. Adjusting horizontal position of the UFC ODU cued indicators for the hornet.  @BlueFinBima
1. Adding the Logger static to the Hornet Interface.  @BlueFinBima
1. Add Hornet interface pre-processor Warning  @BlueFinBima
1. Fix for the ellipsis issues with the Hornet IFEI RPM values.  @BlueFinBima
1. Implement brightness controls for the IFEI and UFC with associated changes to TextDisplay, GaugeImage and GaugeNeedle. @BlueFinBima
1. Add exception to the Error Logging for the Unauthorized access error loading XAML image @BlueFinBima
1. Protecting the XAML stream creation.  @BlueFinBima
1. Change to ImageManger to open external xaml readonly.  @BlueFinBima
      

</details>

<details>
<summary markdown="span">Click to see details of 1.6.619</summary>
1.6.619 only existed in Beta form and was never made available more generally.
</details>

<details>
<summary markdown="span">Click to see details of 1.6.618</summary>

# Release 1.6.6180.1
## User Notes
This release contains mostly bug fixes.  If you have already downloaded Tobsen & Eightball's AH-6J community mod, then you can make use of @MadKreator37's interface and patches which are shipped in this release.

## Developer Notes

Unless otherwise indicated the items were contributed by @BlueFinBima 

1. Add all known vehicles to the FC3 vehicle impersonation selection dialogue.

1. Give Style 1 C# interfaces the ability to be overridden by JSON and Lua.

1. Add vehicle impersonation to Style 1 C# interfaces and allow these impersonations to be generated into json interfaces

1. Restructure FC3 to enable loading of interface from JSON.

1. ImageManager fix for string comparison that failed for Turkish.

1. Patch & viewport for F-16 CMDS as requested in #949      

1. Enhancement to allow viewports to be rendered outside of the monitor area.  #948 

1. Fix to resolve issue with Reset Monitors for a profile using viewports and the DCSGeneric interface resulting in an NPE in MonitorSetupGenerator.       

1. Fix for a problem loading the alternate Circular-Shading.xaml file used for the F/A-18C ADI.

1. Graphical adjustments to the RadAlt for UH-60L and CH-47F.

1. Enable SoftInterface Lua loading for Helios internal interfaces

1. Adjustments to ImageRenderers to make using a new DrawingGroup applicable only when in design mode (ie Profile Editor).

1. Two new 5x7 dot fonts

    <img width="905" height="110" alt="image" src="https://github.com/user-attachments/assets/546a0590-5d98-42d0-80cd-76e32ab3fbed" />
    
    <img width="904" height="107" alt="image" src="https://github.com/user-attachments/assets/8342862a-c5d1-4338-8567-2639dfb2c9e9" />

1. Fix for a problem in Profile Editor with the sizing of some controls in the Preview Window.  Specifically it appears to be with Controls that specify NoEffects which is implicitly what many of the special controls do under the covers.  This fix explicitly addresses problems with the ImageDecorationRenderer. 

1. Fix issue with the NumericTextDisplay causing problems when embedded in a composite control

1.  Interface and Patches for community Mod AH-6J 1.1 @MadKreator37 

1.  Add brightness actions to the TextDisplay and NumericTextDisplay

1.  Fix for BarGauge sizing  #947

1.  Fix for significant Memory leak in ColorAdjustmentEffect #898
      
</details>

<details>
<summary markdown="span">Click to see details of 1.6.617</summary>

# Release 1.6.6170.2

## User Notes [<img width="32" height="32" alt="617_128x128" src="https://github.com/user-attachments/assets/cbc4ce0c-1250-46e8-8bcf-f06ac1c07d6d" />](https://en.wikipedia.org/wiki/No._617_Squadron_RAF)

In this release, Helios delivers and interface and Toolbox components for the new C-130J Hercules module in DCS World.  Additionally there are new modes for several controls, a few alterations to templates for other aircraft, and finally fixes for a bunch of issues raised against Helios.  Thanks as always to @MadKreator37 for is considerable contributions which in this release include artwork for Hercules gauges and **lots** of testing. 

[!NOTE] For DCS World users, this release has made several changes to `HeliosExport16.lua` with the result that Control Center **Preflight Check** will issue the message 
> The DCS export script at '%USERPROFILE%\\Saved Games\\DCS\\Scripts\\Helios\\HeliosExport16.lua does not match configuration 

and that a "DCS Setup" in one of the DCS interfaces in Profile Editor will need to be pressed.  Similarly, Profile Editor will highlight that there is a file mismatch until "DCS Setup" in one of the DCS interfaces has been pressed to resolve the mismatch.  Profile Editor issues the message
> The DCS export script at '%USERPROFILE%\\Saved Games\\DCS\\Scripts\\Helios\\HeliosExport16.lua' does not match configuration


## Developer Notes

### Modules
#### C-130J Hercules for DCS World
1. Interface for communication between Helios and the module running in DCS World. @BlueFinBima 
1. Toolbox Gauges, Panels & Viewport Templates.  Code by @BlueFinBima artwork from @MadKreator37 
    <img width="929" height="484" alt="image" src="https://github.com/user-attachments/assets/0c08e1cf-5f5a-4ef5-9e94-39716f408d12" />
1. Autobinding capability added to all of the C-130J Toolbox items (except for the Slip Ball).  @BlueFinBima 
1. Patches for the ARC-210 radio display and for the various 7 segment displays.

#### Mirage F-1 for DCS World

1. The Mirage F1 developers have added a named viewport for the RWR called \"ALR300\ so alterations have been made to the viewport template for the F1 RWR.  The now redundant patch for the ALR300 has been removed.  This addresses the numerous reports relating to the ALR300 patch no longer applying. #901 @BlueFinBima 
<img width="171" height="130" alt="image" src="https://github.com/user-attachments/assets/1cf700ec-c397-4415-9867-b0d9f36593b6" />


#### F-4E Phantom II for DCS World
1.  Heatblur, the developers of this module, has provided named exports for all of the viewports, with the result that alterations have been made to the Viewport Templates to use the Heatblur names.  An additional Viewport Template has been added to allow enablement of this module's viewports.  [Heatblur Doumentation](https://f4.manuals.heatblur.se/dcs/screen_export.html)  @BlueFinBima 
    <img width="416" height="143" alt="image" src="https://github.com/user-attachments/assets/f33ea202-625e-4dde-98ac-177efb4db6c0" />

#### Mirage 2000C for DCS World
1. A cosmetic change has been made to the Backup ADI for this aircraft. #897 @BlueFinBima 
    <img width="150" height="150" alt="image" src="https://github.com/user-attachments/assets/9b845d45-cc7b-4c09-9351-82b7bc96ebfe" />

#### F/A-18C Hornet for DCS World
1. Restoration of the alternate night-time images for the 2D standby ADI which had been removed in the previous release. #896 @BlueFinBima 
1. Accuracy improvements for the IFEI Nozzle needles.  Previously the position was estimated using Fuel Flow, however in this release their position is derived via a more accurate method.  Advanced users please note that arguments 4019 and 4020 which were previously used for the nozzle positions have been retired.  Users of the autobinding IFEI from the toolbox should notice no difference in operation other than the needle positions better match the needles of the in-cockpit version.  All users of the F/A-18C interface will need to perform a "DCS Setup" in profile editor. @BlueFinBima

#### CH-47F Chinook for DCS World
1. Delivers new patches #894 following changes to files shipped by ED.  The center MFCD and the Pilot's MFCD's no longer need patches.  The SFDs viewports have been renamed to "LEFT_SFD" (copilot) and "RIGHT_SFD" (pilot) and the Viewport Templates have been updated accordingly. @BlueFinBima 
1. Add the status of the external doors to the interface. @BlueFinBima 

<img width="240" height="246" alt="image" src="https://github.com/user-attachments/assets/951bf5b8-f9a3-45d4-b803-ead237ddaeca" />


#### A-10C II for DCS World
1. Fix for the clear screen issue on the A-10C II ARC-210.  Users will need to re-add the radio to profiles in order for the new bindings to be created.  @BlueFinBima 

#### F-16C for DCS World
1. Changes made to the F-16C_50 interface and Lua driver to support the Fuel Flow amount as a single value. #899 @BlueFinBima  
    <img width="269" height="133" alt="image" src="https://github.com/user-attachments/assets/8578fea5-22c9-4d2b-bcfe-566a1700d746" />

### Changes to Controls
1.  A new 4 position toggle switch has been introduced.  This has three positions at 120 degrees from each other, and a center position. @BlueFinBima 

    <img width="210" height="251" alt="image" src="https://github.com/user-attachments/assets/afb417fb-2c0d-4e35-a548-cbea4d54eae7" />

1. Removed the "No Effects" Layout option in Profile Editor for special controls where is makes no sense to have them. @BlueFinBima 

1. First / Last Position Released output bindings added to the Rotary Switch control to allow implementation of Rotary Switches which have a momentary First / Last position.  @BlueFinBima 

    <img width="130" height="162" alt="image" src="https://github.com/user-attachments/assets/cad0802a-55d5-44d1-9bd4-adf9d1c72799" />
  
1. Enhancement to the Clickable Potentiometer and Clickable Encoder controls to allow the inner "Click" as if it were a pushbutton or a toggle switch. @BlueFinBima 

    <img width="392" height="92" alt="image" src="https://github.com/user-attachments/assets/adba706e-629e-443c-b3e1-8180fa926482" />

### Changes to Helios
1. Implementation of the ability to use LoGetAircraftDrawArgumentValue in the interface drivers.  This enables values from the external model to be passed into Helios.  @BlueFinBima 
### Fixes
1.  Fix for the Control Center "Start at Login" not functioning at Windows login #927 @BlueFinBima
    <img width="250" height="220" alt="image" src="https://github.com/user-attachments/assets/5baa3f52-6f65-478d-86db-661d57dd19e2" />

1. Fix to address an unnecessary missing image message from the Animated Linear Potentiometer control.  #885 @BlueFinBima 
1. several problems relating to the addition of Effects to controls within a profile.  These problems are described in issues #892 and #893. @BlueFinBima 

</details>

<details>
<summary markdown="span">Click to see details of 1.6.616</summary>

# Release 1.6.6160.2
## User Notes
In this release, we make a step forward in the appearance of ADI's (mainly) with new 3D components.  We also deliver the ability to globally alter the colors used in a profile, and this has the potential to easily deliver night versions of profiles at the flick of a switch (literally).  Additionally, there are numerous changes to interfaces, and a few bugs smashed along the way.
 
## Developer Notes

1. Custom Gauge Ball control added to the Custom Controls section of the Toolbox to give the ability to use a 3D sphere in your gauges.  The 3D Sphere can rotate around all three axes, and can have the lighting direction adjusted.  There is a Wiki page relating to this control [here](https://github.com/HeliosVirtualCockpit/Helios/wiki/Custom-Gauge-Ball) 
1. Custom Gauge Cylinder control added to the Custom Controls section of the Toolbox.  This gives the ability to use a 3D cylinder in your gauges which will help with the likes of compasses and some ADIs.  There is a Wiki page relating to this control [here](https://github.com/HeliosVirtualCockpit/Helios/wiki/Custom-Gauge-Cylinder) 
1. Color Adjustment Effect Control has been added to the Special Controls section of the Toolbox.  When added to a profile, it provides the ability to adjust the colors used in the profile.  Other controls can be bound to the Color Adjustment Effect control so that when the profile is running, the colors can be enabled/disabled, or individual color channels dynamically adjusted.  There is a Wiki page relating to this control [here](https://github.com/HeliosVirtualCockpit/Helios/wiki/Color-Adjustment-Effect) 
1. The F-16, M-2000C, AV-8B, A-10C, F/A-18C, AH-64D and UH-60L attitude indicator gauges in the toolbox have been upgraded to be 3D.
    <img width="1622" height="193" alt="image" src="https://github.com/user-attachments/assets/caa46173-86c1-4c07-9c2a-3a8050f190f0" />

1. Fix for a bug where reflections on some gauges (notably in the AV-8B) were not being scaled correctly.
1. The M-2000C interface has been fixed to resolve a long-standing mis-calibration for the ADI Pitch.
1. The "Missing Image" image has been changed from the old black cross on a red background to have words, and converted to xaml to improve scaling.  
    <img width="92" height="115" alt="image" src="https://github.com/user-attachments/assets/e4be4395-a8ad-4ad6-824a-aa3471cbe821" />

1. The UH-60L VSI has been created with associated interface elements.  This gauge autobinds to all of the H-60 interfaces. 
1. Significant improvements to the DCS UH-1H Huey interface. @MadKreator37 
1. F-5E interface has been altered to address an incorrect function for the ADI Pitch Trim Knob described in [#19](https://github.com/HeliosVirtualCockpit/HeliosInterfaces/issues/19) @MadKreator37 
1. F-4U interface change to add the F-4U Water Gauge @MadKreator37 
1. Add support for LuaScript bindings to optionally have UTF-8 string encoding. (#888).  This allows binding non-Latin text values in values returned from Luascript bindings.
    
    <img width="282" height="380" alt="image" src="https://github.com/user-attachments/assets/c5b2f0ea-7c54-408d-b455-062989a318e1" />

1.  Enhancement to add the Fuel Gauge Totalizer to the DCS F-16C_50 Interface #889
    <img width="1112" height="200" alt="image" src="https://github.com/user-attachments/assets/84db259e-81df-410b-b441-519b0ae39ab7" />

1.  A new message has been added to explicitly describe the location where an interface is loaded from.
1. FIx for the pilot  "Radio Remote Channel Switcher", "Mode Switch" argument 44 in the Mosquito interface.  @MadKreator37 
1. Fix for #883 which also moves the code into Helios.Controls (leaving a stub in DH98Mosquito for backwards compatibility).  The toolbox Locking Three Way Toggle Switch is now a Helios.Base.LockingThreeWayToggleSwitch instead of Helios.DH98Mosquito.LockingThreeWayToggleSwitch which was previously the case in 1.6.6150.2.

Unless otherwise indicated, the items in this release were contributed by @BlueFinBima 

Thanks to @linknetx for guidance & testing of the changes to the BMS Falcon F-16 ADI.

Thanks (as always) to @MadKreator37 for his willingness to test new functions, and flush out obscure bugs.

***

</details>
<details>
<summary markdown="span">Click to see details of 1.6.615</summary>
# Release 1.6.615
## User Notes
This release delivers an interface for the DCS DH98 Mosquito FB Mk. VI as well as many auto-binding gauges and a Lever Panel.  There is fix for the erroneous "Not All Patches Have Been Installed" pop-up which can sometimes appear when DCS Patches are applied.  There is a new version of the Three-Way Toggle which has the ability to block movement into a switch position, and finally the limit on the Screen Replicator Controls refresh frequency has been raised from 10Hz to 60Hz, however higher refresh rates will impact performance.

## Developer Notes

1. Interface and auto-binding Toolbox controls for the DCS Mosquito FB Mk. VI.  It is **not** anticipated that every gauge will appear in the Toolbox over time.  @BlueFinBima & @MadKreator37
<img width="865" height="314" alt="image" src="https://github.com/user-attachments/assets/47d51191-a3d0-4191-a68d-294fecd68691" />

1. Doc files for many plugins have been converted to MarkDown format and the instructions corrected.

1. New Locking Three Way toggle which allows profiles to block switch positions.  @BlueFinBima 

1. Fix for #877 which is the pop-up dialog saying "Not All Patches Have Been Applied" - typically for the Community Mods PatchSet when no patches can be applied or have been excluded.  @BlueFinBima 

1. Raise the Screen Replicator Control Frequency to 60Hz (from 10Hz) as requested by @MadKreator37 and Discord user @ Eli (176864240060203008) @BlueFinBima 
</details>
<details>
<summary markdown="span">Click to see details of 1.6.614</summary>

# Release 1.6.6140.1
## User Notes
This release delivers an interface for the new DCS F4U-1D Corsair as well as changes to the interfaces for the DCS CH-47F Chinook and DCS FW-190 A8.  The BMS Caution Panel has also been updated, and there have been some changes made to some DCS F/A-18C gauges.  Finally a new ClickType has been added to the Helios rotary controls.  Thanks to all contributors.   

## Developer Notes

<details>
<summary markdown="span">Click to see more information about this release</summary>

1. New F4U-1D Corsair interface and RP22 BatBomb viewport template @MadKreator37 .
1. Corrections to CH-47F interface required by ED changes at 2.9.17.11733.  @MadKreator37 
1. Improvements to the FW-190 A8 interface @MadKreator37 
1. Refactoring of Falcon BMS Caution Panel component and missing file for Falcon Caution Panel added.  @Todd1215 
1. Reduced duplicate code in Falcon BMS Caution Panel component. Implemented a more dynamically generated code. #868 @Todd1215 
1. New needles for the DCS F/A-18C Hornet VVI and IAS gauges. @BlueFinBima
1. DCS F/A-18C Hornet VVI and RadAlt re-recalibration.  @BlueFinBima 
1. Reverse swipe clicktype added to rotary controls.  @BlueFinBima
 
</details>

</details>

<details>
<summary markdown="span">Click to see details of 1.6.613</summary>

# Release 1.6.6130.1
## User Notes
This release contains a little reprise for the F/A-18C toolbox controls to give more auto-binding, and the capability to switch to a more night appropriate image set.  The DCS Additional Viewport Interface now has the ability to patch community mods which have been installed into the Saved Games directory.  Finally there are a few bug fixes to the F/A-18C and A-10C interfaces.  

## Developer Notes

<details>
<summary markdown="span">Click to see more information about this release</summary>

1.  A-10C and A-10C II interface fixes to resolve switch operation of the Oxygen Energency Lever and the Electrical Inverter switch #864 @BlueFinBima @MadKreator37 
2. New capability for the DCS Additional Viewport interface to allow patches to be applied to community mods. @BlueFinBima 
3. Implementation of alternate image capability for the F/A-18C hornet and added AutoBinding capability for F/A-18C Gauges and MFCDs (#863).  Many images for this supplied by @niru-27 .   @BlueFinBima 
4. All of the Helios supplied F/A-18C toolbox components now have NVG capabilities @BlueFinBima 
5. The F/A-18C MPCDs have had Viewport Extents added to them. @BlueFinBima 
6. F/A-18C IAS VVI and Radar Altimeter recalibrations to improve the accuracy of the gauges.  @BlueFinBima  
7. CompositeVisual has been extended to allow the creation of default input bindings which have a luascript trigger. @BlueFinBima 
8. F/A-18C vertical velocity indicator in the toolbox has been resized to 300x300.
9. Fix for the background of the F/A-18C Barometric Altimeter.
10. FA-18C JSON Interface Centerline Switch label correction. #858 @MadKreator37
11. Anti-clockwise potentiometer rotation enablement (non-continuous) @BlueFinBima
12. Add reverse swipe clicktype to rotary controls.  @BlueFinBima 
11. The Iris Partial Configuration filename created by the DCS Monitor Setup interface now has a more reasonable file name.  @BlueFinBima 
13. AH-64D Altimeter gauge now has the hundreds drum digit set to 0 to match the in-game altimeter. @BlueFinBima     
</details>

</details>

<details>
<summary markdown="span">Click to see details of 1.6.612</summary>

# Release 1.6.6120.1

## User Notes

This release includes the DCS interface for the community mod OH-6A Cayuse from Tobsen and Eightball.  It also contains a RWR patch and template for the F-5E **2024**.  There are a number of bug fixes included in this release. 

## Developer Notes

1. Implement hostname support for DCS interfaces.  _The Hostname needs to resolve to an IP V4 address_.  This will require a Setup DCS to be performed to rewrite HeliosExport16.lua (#857) @BlueFinBima 
1. Fix to support the change to the ED Hornet UFC cueing indicator character mentioned in #854  @BlueFinBima 
1. Fix for #848 to correct the function of the PotentiometerIndicatorClickable  @BlueFinBima 
1. Corrections to the CH-47F CDU needed because of ED module changes.  @MadKreator37  @BlueFinBima 
1. Add F-5E 2024 RWR viewport template.  @BlueFinBima 
1. New Patch level for 2.9.10.4160 which changes the RWR for the Hornet and CH-47F, and adds viewport patch for the "F-5E 2024" @MadKreator37  @BlueFinBima 
1. Fix for #854 which was caused by the width of the apostrophe character being too great.  @BlueFinBima 
1. Fix for "Reset Monitors" problem described in #847.  This fix reintroduces a problem with the Lock Aspect Ratio tick box, but this is of lesser consequence.  This fix has appeared in 1.6.611 Hotfix 1.  @BlueFinBima 
1.  Pilot Callsign not populated in Falcon Interface #852 @Todd1215 
1. AH-64D - Change of the name for the standby altimeter **_which might require minor changes to existing Apache profiles._**  @BlueFinBima 
1. Fix for deserialisation error on the AH-64D MFDs. @BlueFinBima 
1. Additional flight control elements added to the interface of the CH-47F @MadKreator37  @BlueFinBima 
1. Add the OH-6A Cayuse / Loach Soft Interface from Tobsen and Eightball.  @MadKreator37
1. Fix for #846 which reports that some/most output binding for the CH-47F are no longer working after 2.9.9.2280 changed the `devices.lua` in a non-backward compatible manner. @BlueFinBima
1. Fix for Hornet ADF switch problem in the F/A-18C type 1 interface and also the JSON version  #844  @BlueFinBima
1. Fix for empty rectangle being passed to ConvertToDCS in MonitorSetupGenerator when simulate monitor in profile tool is selected.  #584  @BlueFinBima
1. Tighten up the profile monitor checking against the physical displays in `HeliosProfile` because it was returning a match when the profile only contained a subset of the real monitors.  Now the number of Monitors in the profile must match the number of displays.  @BlueFinBima
</details>

<details>
<summary markdown="span">Click to see details of 1.6.611</summary>

# Release 1.6.6110.3
## User Notes
This release is generally fixing bugs, however there are a number of functional changes to controls.  Finally, this release ships viewport patches and templates for the OH-58D Kiowa Warrior.

## Developer Notes

<details>
<summary markdown="span">Click to see more information about this release</summary>

* Addition of Rotary Encoder and Rotary Potentiometer controls with a clickable center section.  There are also versions with indicator images.  @BlueFinBima 
* OH-58D Kiowa Warrior patches and templates.  Core data and testing by @Klitsmell  
* Fixes for `FileSystemWatcher` for changes to images made outside of Profile Editor. #837  @BlueFinBima 
* Fix for private fonts not being restored correctly from the `Use Stored Font` button in the Font Chooser.  @BlueFinBima 
* Changes to the naming of files for the IRIS configuration.  @BlueFinBima 
* Fix for calibrations being incorrectly defined without max values.  Chinook RadAlt, and F-16 Fuel Gauge fixed, and changes made to Chinook, Strike Eagle and Viper DCS interfaces.  @BlueFinBima 
* Fix for exception thrown in Switch due to the deserialization of arg 395 in the AH-64D JSON interface.  This is caused by the Export format not being available when deserialising the JSON interface.  @BlueFinBima 
* #839 Fix to correct `Allow Interaction` on the Indicator.  The default was also incorrectly set to True, and this has also been corrected.  Serialization and Deserialization have also been changed to set the default to false.   @BlueFinBima
* Fixed incorrect font name in the Green Light template.  @BlueFinBima 
* Add DCS interface to the minimal Iris viewport profile so that the MonitorSetup config knows which vehicle is being configured.  @BlueFinBima
 * Change to code in Linear Potentiometer Animated (with Detent)  which calculates whether new triggers need to be added when a new detent has been added.  This was needed due to a new trigger which was not related to a detent. @BlueFinBima
* Fix for Exception in DCS Monitor setup when combining viewports after 1.6.6100.4  @BlueFinBima 
   
### CH-47F Chinook
* Changes to the CH-47F interface to reverse operation of the parking brake, and the pull function of the Fire Handles. @BlueFinBima
* Minor changes to the CH-47F interface and Longitudinal stick position gauge. @BlueFinBima
* Change to arg 1460 to ScaledNetworkValue & expose the unscaled number.  @BlueFinBima 
* Longitudinal Stick Position indicator gauge added.  @BlueFinBima
* CH-47F Interface - Export precision increased for VHF Radio args 1223, 1229 - 1232.  The latter changed from Binding Type Text to Numeric. @BlueFinBima
* Changes to the CH-47F interface Interphone ICS  to work with the PotentiometerClickable. @BlueFinBima
* Minor adjustments to the artwork for the CH-47F CDU to allow some buttons to be better aligned.  @MadKreator37 
* Minor changes to Switch control to correct issues with the  incrementalPulseSwitch functionality.  Change made to CH-47F Radio Preset Frequency arg 1223 to make use of this. @BlueFinBima
* ConditionalImageRefresh altered in IRefreshableImage controls to protect against null strings for images.  Also fixed the setting of CH-47F SFD indicator OffImage being incorrectly set to null.  #837 @BlueFinBima
* Engine Power lever autobinding control added to the toolbox. @BlueFinBima
 
</details>

[Full change notes from previous releases](https://github.com/HeliosVirtualCockpit/Helios/wiki/Change-Log)

Iris Screen Exporter can be downloaded [here](https://github.com/HeliosVirtualCockpit/Iris-Screen-Exporter/releases/latest) 
</details>

<details>

<summary markdown="span">Click to see details of 1.6.610</summary>

# Release 1.6.6100.1
## User Notes
This release contains an interface and associated artefacts for the CH-47F Chinook from Eagle Dynamics.  Since the CH-47F is still in Early Access, it is anticipated that future changes by ED will require further updates to Helios.  There are changes to the Falcon BMS F-16 MFDs and Hydraulic Pressure gauges as well as support for Version 21.
There have been changes to several Helios controls to enable easier implementation of advanced binding in profiles.  There has also been a number of bug fixes
## Developer Notes

<details>
<summary markdown="span">Click to see more information about this release</summary>

### CH-47F Chinook

* Interface for the DCS CH-47F Chinook from Eagle Dynamics @bluefinbima
* MFD controls (autobinding).  Artwork & Testing @MadKreator37, implemented by @BlueFinBima
* Two-part CDU (autobinding) added.  Artwork & Testing @MadKreator37, implemented by @BlueFinBima
* Complete the SFDs and RWR.  Artwork & Testing @MadKreator37, implemented by @BlueFinBima
* RADALT and Temperature gauges added.  @bluefinbima
![image](https://github.com/user-attachments/assets/0fadb0c9-9faf-4d1f-a7b3-193688f35d9b)

* Added CH-47F Patches and Viewport Templates.  Patch changes supplied by @madkreator37 and implemented by @bluefinbima

### Falcon BMS
* Added header version 21 @Todd1215 
* Tacan ILS Frequency @Todd1215 
* Refactored the BMS Hydraulic Pressure Gauge to reduce code duplication. @Todd1215 
* Falcon Simulator F-16 MFDs Code Simplification @linknetx 
* Falcon Simulator F-16 MFDs Added Release Triggers @linknetx 

### AH-64D Apache    
* Fix for AH-64D Apache TEDAC viewport have not being "TEDAC" #834 @BlueFinBima
* Fix for AH-64D KU and CMWS displays #829 @BlueFinBima
* Fixes for Apache Left Hand Grip toggles being incorrectly defined in the interface. @BlueFinBima

### A-10C
* A-10C Change to ArgId 62 because it had a duplicate name.  @BlueFinBima
* The Backup ADI gauge has had the direction of the pitch adjustment reversed and the artwork for the tape and wings has been updated.  This change has necessitated a minor change to arg ID 66 in the both of the versions of the A-10C.  This change is from a RotaryEncoder to an Axis.  #832  @BlueFinBima 

### Profile Editor
* Viewport and ViewportTemplate models altered to allow category names to be specified, and F/A-18C, AV8B, AH64D and a few others have had their categories changed to reduce the number of toolbox folders. @BlueFinBima
* Recategorized Falcon Simulator controls and gauges to Falcon BMS  @Todd1215 
* Fix for Iris configuration creation not working for remote. @BlueFinBima
* Corrections to Iris configuration causing Iris-Server to issue an exception due to missing 'GlobalImageAdjustment' elements.  @BlueFinBima
* LinearPotentiometerDetentAnimated changes to support triggering when detents are hit and also when the detent has been pushed through. @BlueFinBima
![image](https://github.com/user-attachments/assets/23388e22-2041-47c7-a5a4-58195fc089a7)

* RotaryEncoder changes to support two button interface elements. @BlueFinBima
* New variant of the Rotary Encoder to allow rotation of the image when the in-game encoder moves. @BlueFinBima
![image](https://github.com/user-attachments/assets/29d70f6d-1a41-43db-b1d3-597361e55cb4)

* Reversal of swipe direction added to the two 'Animated Linear Potentiometers'. @BlueFinBima
![image](https://github.com/user-attachments/assets/b9278758-b5d1-4ec3-9971-dde8b72fd561)

* #801 Feature request to have private fonts appear in the Font Chooser.  @bluefinbima
![image](https://github.com/user-attachments/assets/925c5496-74bc-48c9-b82d-2c56f5848960)

* Implement Stretch property for fonts which is a fix for part of #801 .  @BlueFinBima
* Added an APN209 font, and changes made to the RadAlts for the CH-47F and the UH-60L to use it. @BlueFinBima
* Add a 'Released' trigger to the Potentiometer knob. @BlueFinBima
![image](https://github.com/user-attachments/assets/d79f4e02-3d98-4f8f-9166-c622cea7dc3f)

* Changes to the DCS monitor setup Lua for combined profiles to allow the same Viewport name to be used in different positions with different vehicles.  @BlueFinBima

</details>

</details>
<details>

<summary markdown="span">Click to see details of 1.6.609</summary>

# Release 1.6.6090.2
## User Notes
Main items for this release are Gauges for the F-5E-3 aswell as various assets for the Tiger II have been added to this release.  **Early** patches and viewport templates for HeatBlur's F-4E Phantom have been incorporated into Helios.  As usual, there is a smattering of bug fixes too (see Developer Notes)

## Developer Notes

<details>
* Patches and Viewport Templates for HeatBlur's F-4E.  The DSCG viewports appear to just export as green screens at this point in Early Access.  _If you know of an improvement to the DSCG patches, then please let us know._  @BlueFinBima Testing by @usagiyon

* F-5E-3 Gauges.  Visuals by @MadKreator37 and Gauge coding with interface changes by @BlueFinBima #595
![image](https://github.com/HeliosVirtualCockpit/Helios/assets/18526232/80f8cf73-03f0-48cc-827f-8d4175a27bf4)

* F-5E-3 Toolbox knobs, switch, button templates and assorted indicator images by @MadKreator37    
* Falcon Simulator controls moved in the Toolbox to more relavant catagories. You'll find F-16 specific controls / guages under Falcon Simulator F-16. Common controls will be under Falcon Simulator.  @Todd1215 
* F-16C_50 interface fix to resolve duplicate errors for 184 and 185.  @BlueFinBima https://github.com/HeliosVirtualCockpit/HeliosInterfaces/issues/17 @BlueFinBima 
* Update the Mirage F1 patches and Viewports.  #810 @BlueFinBima 
* Profile Editor "Aspect Locking" for controls Visual.  This setting is deliberately not persisted in the profile.  @BlueFinBima       
![image](https://github.com/HeliosVirtualCockpit/Helios/assets/18526232/aad0e781-8ed8-45d1-9492-ebac92c5a76d)
* Refactoring the F-15E UFC to simplify the images, and hopefully cure the disappearing background images. @BlueFinBima 
* Darken the background colours of the F-16C-50 Fuel gauge.  @BlueFinBima 
</details>

[Full change notes from previous releases](https://github.com/HeliosVirtualCockpit/Helios/wiki/Change-Log)

Iris Screen Exporter can be downloaded [here](https://github.com/HeliosVirtualCockpit/Iris-Screen-Exporter/releases/latest)

</details>

<details>

<summary markdown="span">Click to see details of 1.6.608</summary>
# Release 1.6.6080.5

## Uninstall the F-15E Plugin (if it is installed) **before** installing this release of Helios!

## User Notes
This release is mainly minor adjustments and bug fixes across many components from Falcon/BMS to Mi-24P.  See the details section if you want to know more.  
The F-15E Plug-in has now been withdrawn from this release and the contents of this plugin are contained within the main Helios installation.

## Developer Notes
* "Lock Aspect Ratio" layout setting to assist with resizing controls in Profile Editor.  @BlueFinBima 
* Refactor for the F-15E UFC to simplify the images, and hopefully cure the disappearing background images.  @BlueFinBima 
* Added "Enable" action and alternating False/True "Tick Tock" trigger for the Metronome control.  There is also a trigger which is the inverse of TickTock. @BlueFinBima 
* Mi-24P interface changes for R60.  @usagiyon
* Mi-24P patches and viewports - Map & TV.  The TV remains a work in progress so please don't open any issues relating to the partial implementation.  @BlueFinBima
* Changes to the DCS BIOS F-16 JSON interface. @medievalbunny
* Improvements and corrections to the Mirage-F1 EE interface. @NoNoBear
* New Mirage-F1 patches added to move the destination folder for those patches #810.  @BlueFinBima
* F-16C project creation and assets moved into new dll (with re-directions).  @BlueFinBima
* Added F-16C Block 50 Fuel gauge #811.  @BlueFinBima
* Adding hidden & untested DCS F-16C interface.  @BlueFinBima     
* Fix for #821 which is an unhandled DirectX exception when the device is unplugged from the computer when the DirectX interface for that device is open in Profile Editor.  @BlueFinBima
* Removal of old VendorUsbCommunications project files.  @BlueFinBima
* AV-8B Front Cockpit "Mega-gauge" did not allow access to the gain rocker on the right MPD because it was being eclipsed by the Flight Instruments panel.  Re-ordered the sub-panels, moving the Right MPD to be in front of the flight instruments.  @BlueFinBima
*  Fix for #819 which is a problem with the A-10C CDU brightness rocker. @BlueFinBima 
*  Fix for #816 which is a problem introduced by a Mirage 2000C module change to the way in which the display data in the PCN is exported.  This change interprets the segments and translates to characters which can be displayed using a font.   @BlueFinBima
*  Move the F-15E into the main Helios installer.  @BlueFinBima
*  AH-64D Interface TEDAC display mode switch positions reversed to address #814.  @BlueFinBima 
*  Refactoring the Calibrations for the gauges in the DCS F-15E Interface.  @BlueFinBima 
*  Improved handling of exception during Initialization caused by invalid ImagePath making the creation of a URI fail #813.  @BlueFinBima 
*  AH-64D EUFD - Rename IDM rocker to DL rocker in line with change in 2.9.3.51704.  @BlueFinBima 
*  F-15E ODU Fix for missing ILS decimal point.  @BlueFinBima
### Falcon BMS
*  Added Exception handling of missing HUD Behavior elements for Falcon/BMS.  @Todd1215 
*  Falcon Texture Display - Add ability to flip the image in the horizontal & vertical planes.  @Todd1215

[Full change notes from previous releases](https://github.com/HeliosVirtualCockpit/Helios/wiki/Change-Log)

</details>
<details>
<summary markdown="span">Click to see details of 1.6.607</summary>

# Release 1.6.6070.2
## User Notes
This release is predominantly bug fixes affecting AH-64D, AJS-37, F-15E, A-10C, along with new fucntion for Falcon BMS and the ability to use individual display lines for the F-15E ODU.  There are significant changes to the AJS-37 Viggen which were contributed by @usagiyon.

## Developer Notes

<details>
<summary markdown="span">Click to see more information about this release</summary>

* AH-64D EUFD - Rename IDM rocker to DL rocker in line with change in 2.9.3.51704   @BlueFinBima 
* F-15E ODU Fix for missing ILS decimal point. @BlueFinBima 
* Added Exception handling of missing HUD Behavior elements @Todd1215 
* Added Vertical Flip option along with one function that will flip one or all axis @Todd1215 
* Exposing the Glass Opacity and Requires Patches properties on AH-64D CMWS, MFD, EUFD & TADS controls. @BlueFinBima 
* #808 Add UFC Buttons for ECCM and IDM R/T to the A-10C II interface @BlueFinBima 
* Multiple AJS37 interface changes @usagiyon
* AJS37 Argument 464 fix in the softinterface reported in [Discord](https://discord.com/channels/434241908492075010/772501636777508934/1206236029930184774)  @usagiyon
* Correction for #800 virpil indicator issue BY Removal of the test for ProductName and replaced it with a test against part of the interface path @BlueFinBima 
* SoftInterface Change mirroring the Helios change in #805. @BlueFinBima 
* Fix to address problems in the AH-64D Keyboard Unit scratchpad relating to clearing and blinking #805 @BlueFinBima 
* Fix for https://github.com/HeliosProfiles/DCS-F-15E-Profile-by-MadKreator37/issues/10 F-15E Arg 524 Left BulkHead NCTR Enable switch has no OUTPUT to DCS. Input is now functioning correctly. @BlueFinBima   
* Adjutments to F-15E UFC Display Line to allow it to be used as a template.  The template is also included but disabled using the file externsion of `.prototype`.  *Note* The F-15E UFC font needs to be installed on the Windows machine to allow this template to work.  @BlueFinBima 
* Add opacity control to the CMWS display, and integrate the AH-64D-KU and AH-64D-CMWS TTF fonts (from @Shaftoe62 ) into the KU's and CMWS including resizing of the text portions of both.  #799  @BlueFinBima 
* Adjusting the serialize/deserialize for the AH-64D TEDAC, as well as the template for the TEDAC. @BlueFinBima 
* Correct Vehicle Impersonation Status messaging in Profile Editor's Interface Status panel - mainly related to non-impersonation.  @BlueFinBima 
* Added missing License Text for RectpackSharp @BlueFinBima 
* Update Interfaces Submodule for pick up P-47D switch position changes for 2139, 2141 & 2143 @BlueFinBima 
</details>

</details>
<details>
<summary markdown="span">Click to see details of 1.6.606</summary>

# Release 1.6.6060.3
## User Notes
Another release with a mixture of bug fixes and minor improvements.  One significant change is to DCS drivers for interfaces which declare multiple variants (examples are the `DCS F-14B`, `DCS P-47D`, & `DCS P-51D` but there are others). 
### Note
Changes made in this release **will** result DCS users needing to perform "Setup DCS" in one of their DCS interfaces to remove the preflight 
warning that HeliosExport16.lua has been changed.  Users of interfaces which have been declared with multiple vehicles will also need to perform "Setup DCS" in that interface in Profile Editor to update the drivers of affected interfaces.
![image](https://github.com/HeliosVirtualCockpit/Helios/assets/18526232/048c34e9-0dfd-4fba-93f1-f5ef74a6dbda)

## Developer Notes

1. Impersonation Capability for DCS SoftInterfaces  #791 #794 #765  This allows interfaces to be used by variants of the DCS module which
have different vehicle names.  @BlueFinBima 
1. Helios Information interface now exposes the vehicle name which is in use by DCS  @BlueFinBima 
     <details>

    ![image](https://github.com/HeliosVirtualCockpit/Helios/assets/18526232/6bd0d99d-5cee-41c9-8835-6e5511153ec8)
    </details>

1. Various P-47D JSON soft interface improvements and additions.  @MadKreator37 
1. Various fixes to the DCS F-14B soft interface #784 @MedievalBunny 
1. #791 Fixed calibration issues with KA-50 BS3 gauges and fix for weapon type display as weapon names has changed in DCS @usagiyon 
1. #786 Implemented Magnetic Yaw in Simulator Telemetry interface as "T6"  @BlueFinBima 
    <details>
    
    ![image](https://github.com/HeliosVirtualCockpit/Helios/assets/18526232/38804987-4879-4276-8f37-da5a91051f52)
    </details>

1. Telemetry interface arguments T1, T2, T3 & T6 have had their precision increased to three decimal places #789  @BlueFinBima 
1. Additions to the existing 4-way hat switch to allow independent horizontal and vertical interface elements to be used.  #783  @BlueFinBima 
    <details>
    
    ![image](https://github.com/HeliosVirtualCockpit/Helios/assets/18526232/0fac8f1a-19a2-4a01-9f77-79ac0c313994)
    </details>

1. Fix for bug #796 in Rotary Switch.  The Exit trigger now fires when the switch moves out of the final switch position  @BlueFinBima 
1. AH-64D Apache Glass Reflection Opacity control in Profile Editor added to MFDs, TEDAC, and EUFDs  @BlueFinBima 
    <details>
    
    ![image](https://github.com/HeliosVirtualCockpit/Helios/assets/18526232/7ad2c8b6-8856-4ee1-a7b2-adfd3728ab19)
    </details>

1. Metronome control to provide a regular trigger at a configurable frequency.  This is located in the "Special Controls" section of the Profile Editor Toolbox.   @BlueFinBima  Artwork contributed by @Shaftoe62
    <details>

    ![image](https://github.com/HeliosVirtualCockpit/Helios/assets/18526232/d4ca192a-ec6b-4cea-94a0-7ee8b67433fb)
    </details>

1. Fix for #788 which is a problem with an error message put out by the animated Linear Potentiometer control.  @BlueFinBima 
1. Falcon Interface - Correction to Radio2 and IffTransponder FightData2 Entries @linknetx
 
</details>


<details>
<summary markdown="span">Click to see details of 1.6.605</summary>

# Release 1.6.6050.1
## User Notes
This is a minor release primarily to address the fact that an AH-64D Apache patch no longer installs after changes made in DCS 2.9.2.49629.  There are also minor changes relating to the A-10C II and the F-15E UFC.

## Developer Notes

<details>
<summary markdown="span">Click to see more information about this release</summary>

* Ctrl+I can now be used as a keyboard shortcut for "Add Interface" in Profile Editor
* New set of patches added for DCS 2.9.2.49629 to address the AH-64D TEDAC no longer applying #778
* F-15E UFCs - Addition of Pilot and WSO ODU and Keyboard units for the UFC for minimal profiles (requires the F-15E Plugin to be installed) #775
![image](https://github.com/HeliosVirtualCockpit/Helios/assets/18526232/ed9f65d4-0b99-47bf-8a8d-2db708f73650)
![image](https://github.com/HeliosVirtualCockpit/Helios/assets/18526232/b9274ec7-6af5-417c-8da2-3df109bb540d)

* #
* Addition of A-10C II ARC-210 related UFC Button Images and templates.  #777
![image](https://github.com/HeliosVirtualCockpit/Helios/assets/18526232/ea3f3b0e-28b2-4aa4-85d4-89d0608d0e36)

* Interface correction for issue where the 3 way toggles on the A-10C CMSP were not sending commands to DCS correctly.  The Engine start switches were also changed even though they seem to be working OK.   #774
![image](https://github.com/HeliosVirtualCockpit/Helios/assets/18526232/921aab01-8aae-4d14-9d0b-db6a81b1dea1)

</details>

[Full change notes from previous releases](https://github.com/HeliosVirtualCockpit/Helios/wiki/Change-Log)

Iris Screen Exporter can be downloaded [here](https://github.com/HeliosVirtualCockpit/Iris-Screen-Exporter/releases/latest)

</details>
<details>
<summary markdown="span">Click to see details of 1.6.604</summary>

# Release 1.6.6040.0 
## User Notes 
This release is a mix of bug fixes and minor improvements.  There are minor changes in the Falcon interface as well as F-15E & M-2000C.  One new function relates to Profile Editor detecting images being changed outside of Profile Editor and reloading the image.

## Developer Notes 
### Profile Editor and Control Center changes
1. New function in Profile Editor to reload images which have been changed outside of Profile Editor.  The intention is to allow profile developers who are simultaneously editing a small number of images while developing their profiles.  #648
1. Improve tooltip for DCS 3D views in DCS Monitor Setup Interface.
1. XAML version of the RWR rings added in addition to a template for the toolbox. 
<details>
<summary markdown="span">Click to see screenshot</summary>

![image](https://github.com/HeliosVirtualCockpit/Helios/assets/18526232/6f086f87-c245-4a05-b6a6-c39df6cfe02b)
</details>
  
4. Help improved for LuaScript Binding global variable descriptions in profile editor.
1. Improve the handling of problematic DirectX devices.     #772      
1. Assignment to `ProfileName` Lua variable did not escape apostrophe characters.  Fix for #770
1. Moved `ProfileName` Grid.Row down one to correct the layout of the panel.  @Todd1215 
1. Fixed `ButtonImageEnabled`.   It was always defaulting to true in Button properties Dialog even if previously set to false. @Todd1215 
1. Fix for incorrectly named Global Option `LogDCSFunctionDictionary`
1. Fix for "Simulator Viewport" & "DCS Monitor Setup Script Appender" incorrectly displaying "Rotation" in the Layout section.  #767
### Falcon Interface
1. Added Radio 2 for Falcon Interface. Compatible with Falcon BMS 4.37.3+ only.  @Todd1215 
### F-15E Changes
1. Fix for #773 which describes non-functional F-15E interface elements due to Terrain Following RADAR changes implemented by the module developer.   **This will require updating the Helios F-15E Plugin to release 1.6.604 which is available as a download in this release**
### M-2000C Changes
1. Enable M-2000C Clock outer bezel
1. Fix for the M-2000C Rad Alt Min knob template being a potentiometer instead of an encoder
1. Add missing Appearance Editor to the M-2000C Accelerometer.

All content in this release contributed by @BlueFinBima unless otherwise indicated.
</details>

<details>
<summary markdown="span">Click to see details of 1.6.603</summary>

# Release 1.6.6030.0 
## User Notes 
This release has a focus on viewports with a new control to allow adjustment of viewport images using the Screen Exporter control.  These image adjustments are similar to the latest release of [Iris Screen Exporter](https://github.com/HeliosVirtualCockpit/Iris-Screen-Exporter/releases/latest) which also has the ability to adjust image characteristics.  The DCS Monitor Setup interface now contains helper functionality which aids the creation of the configurations needed by Iris Screen Exporter.

The Control Center now has the ability to transfer control to another profile, as well as improvements to the command line options.  Profile Editor also has improvements to the command line.

The new Mirage 2000C profile from @Soyouz2000 exposed bugs and omissions in the interface which have now been addressed and new gauges have been added.  Patches for the F-5E RWR & RADAR have been added along with new viewports, and some minor bugs have been resolved in the F-15E functionality.   

## Developer Notes 

### Profile Editor, Control Center & Controls

- Iris configuration Helper for DCS to assist with the creation of the configuration files for Iris Screen Exporter

![image](https://github.com/HeliosVirtualCockpit/Helios/assets/18526232/308ee562-3e6e-441d-b34c-78be1f1399cd)
<details>
<summary markdown="span">Click to see more information about the Iris Configuration Helper</summary>

#### While not mandatory, it is strongly recommended that the following steps are performed on Profile Editor on the computer running DCS.  This reduces the number of manual changes needed to the Iris configurations following the creation of the Iris Partial configurations.
1. The Iris client runs on the remote computer where the Helios profile will be running in the Control Center.  The Iris client needs a configuration which tells Iris where to render the viewports it receives over the network.  
1. The Iris server runs on the computer where DCS runs.  The Iris server needs a configuration which tells Iris where to capture the viewports exported from DCS and also the IP address where to send the captured viewport data.
1. Start by opening the Helios profile which will be run in Control Center on the remote computer 
and selecting "**The current Profile will be run on the remote computer running Helios**" 
from the dropdown.  This will result in a partial Iris configuration being
created for the remote computer in the folder `%userprofile%/Documents/Helios/Iris_Partial_Configs/`.  It will also create a "compact profile"
containing only the viewports needed on the DCS (local) computer in the folder `%userprofile%/Documents/Helios/Profiles/`.
1. Open the compact profile in profile editor, and "**Reset Monitors**" ensuring that 
"**No Scaling**" is also specified.  
1. A second partial Iris configuration will be 
produced when "**The current profile contains viewports for the computer running DCS**"
is selected in the dropdown.  This partial configuration is written to the folder `%userprofile%/Documents/Helios/Iris_Partial_Configs/`.  This is used on the DCS (local) computer and 
this will match the Monitor Setup file which is also configured in this interface.
</details>

- Profile Chaining as submitted by @finbarlay in #760 which is a new output binding on the Profile interface which allows Control Center to transfer control from one profile to another 

![image](https://github.com/HeliosVirtualCockpit/Helios/assets/18526232/c73bae12-409d-45ca-98ad-59dae0720224)

- `ProfileName` Lua global variable made available to Lua Script binding values 

![image](https://github.com/HeliosVirtualCockpit/Helios/assets/18526232/ee4a252a-a339-4e0e-879c-c1c981a9148b)

- `Active Profile Name` trigger added to the Helios Information interface 
- Allow Control Center to loop round the profiles using the Prev / Next buttons rather than stopping at the first / last
- Add in new darker versions of the standard wheel images.
- Fix for the Inverted Vertical processing for the linear potentiometer.
- Exposed the Inverted Vertical and Inverted Horizontal as checkboxes in the behaviour for the linear potentiometer.

![image](https://github.com/HeliosVirtualCockpit/Helios/assets/18526232/41d79548-eff2-4d61-b229-cbfedfc5cbe6)

- Adjustable Screen Replicator control added to allow image adjustments to be made to screen captures such as viewports.

![image](https://github.com/HeliosVirtualCockpit/Helios/assets/18526232/6f0d4ba4-edbc-43da-a6d2-f2ebe200071c)

- #755 Profile Editor and Control Center command line improvements
1. Help text improved and Usage examples added.
1. Attempt is made to find the profile specified on the command line of the Control Center and Profile editor in the Profile directory and secondary profile directory as taken from the HeliosSettings

![image](https://github.com/HeliosVirtualCockpit/Helios/assets/18526232/752a2224-b535-48b1-8e22-bad490d238a3)

![image](https://github.com/HeliosVirtualCockpit/Helios/assets/18526232/401d5af7-b351-4a80-8be3-10d520333bb2)


### F-15E Strike Eagle
-Minor changes to F-15E interface and controls to fix problems with WSO Caution Panel and UFC Reject toggle switch.  

### F-5E Tiger II
- F-5E Patches for RWR and RADAR.  Viewports for these also.

![image](https://github.com/HeliosVirtualCockpit/Helios/assets/18526232/e79c6c71-6650-4634-a689-e1fcc2bbc25d)

### M-2000C

- M-2000C Interface corrections from @Soyouz2000,  Also addition of more missing values from the interface
- Fix for M-2000C HSI Mode Selector knob not changing the Mode needle to move correctly in the composite control.    
- Changes to the interface calibration of the 397,398,399 and LOx.    
- ![image](https://github.com/HeliosVirtualCockpit/Helios/assets/18526232/6e63ba41-c574-49fe-aba3-8c5173281a05)Auto binding M-2000C Clock / Stopwatch gauge completion. 
- ![image](https://github.com/HeliosVirtualCockpit/Helios/assets/18526232/72d982a3-195e-4a55-8ee3-4bfc272dcc93)Auto Binding of the Backup ADI for M2000C 
- ![image](https://github.com/HeliosVirtualCockpit/Helios/assets/18526232/290bf0ac-40fa-4e55-bbb5-7c83f2c25f5c)Auto binding Accelerometer Gauge 
- ![image](https://github.com/HeliosVirtualCockpit/Helios/assets/18526232/03794356-5f57-4925-96ff-62f212fe4cf5)VVI Gauge 
- Templates for M-2000C gauges.

</details>

<details>
<summary markdown="span">Click to see details of 1.6.602</summary>

# Release 1.6.6020.0 
## User Notes 
This is a minor release completing the F-15E Strike Eagle interface and gauges.  The interface now includes the ability to manipulate the Laser Guided Bomb code controls #750.  There is also now an auto binding magnetic compass in the toolbox for the F-15E Strike Eagle (note: the binding names for the compass pitch and roll have changed since 1.6.6010 so will need to be rebound if you have already made use of them.

One niche enhancement is being delivered to enable exporting MFD viewports when in Mixed/Augmented reality.  See #742  for more details.  

Finally there were problems with the naming of the interfaces for the Mirage F1 - these should now be fixed.  The JSON interfaces themselves still need considerable work, however changes to the JSON interface should now be picked up. 
## Developer Notes 
    
* Various F-15E interface changes, mainly for emergency functions
* Several changes to the F-15E WSO ADI and Altimeter.  Also Name case changes for the two Mirage F1 interfaces.
* Enhancement to address #750 LGB Panel support in the F-15E interface
* F-15E Strike Eagle Magnetic Compass gauge.

* Fixing Mirage F1 interface naming.
* Fix for invalid export codes in the Mirage F1 interfaces

* Fix for one invalid export code in the Helios F-16 interface.
</details>
<details>
<summary markdown="span">Click to see details of 1.6.601</summary>

# Helios Release 1.6.6010.4 and Helios F-15E Plugin 
## User Notes 
This release contains enablement for an **optional, separately installable** Helios Plugin for the DCS F-15E Strike Eagle from Razbam.  
The F-15E Plugin contains the interface, as well as multiple Toolbox gauges and controls, the majority of which will auto-bind to the F-15E interface if it has previously been added to a profile.  A new set of patches to support the exporting of the F-15E cockpit displays is available in the base Helios program.
The F-15E Plugin work in this Helios release benefited greatly from the assistance of @MadKreator37 who did a stellar job testing the interface and components, as well as providing graphical elements and suggestions for improvements.
Release numbering for Helios changed last release, but was not obvious.  Helios releases will effectively be numbered "x.y.zzzh.r" instead of the previous "x.y.zzhh.r" (where "h" is the hotfix number and "r" is the development rebuild number).  So this release is **1.6.601** in common terms.
### Installing the F-15E Plugin:
The F-15E plugin requires that Helios 1.6.6010 is installed first, and the plugin needs to be downloaded from the Assets below and installed in the __same directory location as the Helios product__.
### Note:  
The F-15E Strike Eagle module is still under active development by Razbam, and Razbam do not maintain backwards compatibility which means that DCS updates may require changes to the F-15E code within Helios in order to retain functionality.  
   
## Developer Notes 
Unless otherwise indicated, content was created by @BlueFinBima 
### DCS F-15E Interface #741 
* Autobinding Multi Function Displays
![image](https://github.com/HeliosVirtualCockpit/Helios/assets/18526232/a5c7ecec-cc1a-476e-bdf0-ff2daf39d7ac)

* Up Front Controllers for Pilot and WSO
![image](https://github.com/HeliosVirtualCockpit/Helios/assets/18526232/cf0b6995-68bc-4d9b-b03d-06d48956cc24)

* Fuel Monitor Panel
![image](https://github.com/HeliosVirtualCockpit/Helios/assets/18526232/14dbefa1-529c-46dd-8a6c-409d50f78cff)

* Engine Monitor Panel
* UFC font added
![image](https://github.com/HeliosVirtualCockpit/Helios/assets/18526232/675b2fb0-61d5-4bbe-a1a7-4bb1e9df2cdb)
* Gauges: Barometric Altimeter; Cabin Pressure; AoA; VVI; IAS; ADI; Hydraulics; Pitch Ratio; WSO Fuel; Oxygen Pressure and clocks
![image](https://github.com/HeliosVirtualCockpit/Helios/assets/18526232/1af64d5d-8c47-4216-8427-c962fb8fd440)

* Caution Panels for Pilot and WSO
![image](https://github.com/HeliosVirtualCockpit/Helios/assets/18526232/8ee61959-a24e-4d2e-991d-95876c941c87)

* Viewport templates added to the Toolbox
![image](https://github.com/HeliosVirtualCockpit/Helios/assets/18526232/f4b5ef75-9104-4eaa-b01f-ae1bbfcc7bb3)
* Patches added based on Razbam's changes delivered in DCS 2.8.7.42583
 ### A-10C Interface & Gauge Changes
* Image fix for A-10C MFD SYM Rocker images being incorrect.
* The ARC-210 Exports for the A-10C II have been changed to a lower frequency

 ### AH-64D Interface & Gauge Changes
* Change to AH-64D Exports to reduce the size of the CMWS Flare and Chaff text.  This addresses a problem with the CMWS text for Flare and Chaff counts resulting in elipses.
* AH-64D CP/G Left and Right handgrip controls added to the interface.

### M-2000C Interface and Components
* Visual assets and templates added to Helios so the "Helios Asset" pack for the M-2000C is no  longer needed *(M-2000C.V1.0.3.helios16.asset.package.zip)*.

### MH-60R Interface
* H-60 functions added to allow the creation of an interface for the community MH-60R which is based on the community UH-60L interface. #717 

### Profile Editor and Control Center changes
* Viewport patches updated to 002_008_00007_42583_00000
* _"The viewport '{name}' is not tracked automatically because it is contained within a gauge, control or panel."_  message has been downgraded to **Info** from **Warning**.
* A new "Save DCS Interface Functions to Log" Global Option allows logging of the DCS Interface dictionaries which should be beneficial for interface auditing and allowing profile creators to know which category each interface element resides within.
![image](https://github.com/HeliosVirtualCockpit/Helios/assets/18526232/b2579807-e28d-42d5-b9e0-51d534742158)    
* Developer Tool "GenerateImageTemplates" added to create Helios Image templates from a directory of .png files.
* Fix to address the Exception that is thrown when the version number in the `autoupdate.cfg` for the DCS installation is invalid.  #667 
* Fix to the Custom Tape Off Flag Image being incorrectly saved and restored.  
# Release 1.6.6002.0 
A new patch set is delivered at level 002_008_00004_38947_00000 to resolve patch application issues following a change to the AV-8B N/A DCS module. https://github.com/HeliosVirtualCockpit/Helios/issues/728
</details>
<details>
<summary markdown="span">Click to see details of 1.6.600</summary>

# Release 1.6.6001.0 
## User Notes 
Please refer to notes for [1.6.6000](https://github.com/HeliosVirtualCockpit/Helios/releases/tag/1.6.6000.0).
This release is **Fix 1** for 1.6.600 and addresses challenges with integrating the viewport into Captain Zeen's A-10C II profile due to the need to "tunnel" through underlying panels.  This fix level addresses the problems by delivering a much improved textual mode for the ARC-210 radio. 
## Developer Notes 
The textual display for the ARC-210 radio in this fix level removes the dedicated arguments for some of the text areas used by the ARC-210 radio and delivered in 1.6.6000.  Two new fonts are also delivered in this release for the ARC-210 to make the characters in the ARC-210 look similar to the characters used in the DCS module.  The problem with the channel selector knob on the ARC-210 not decrementing has also been resolved #727

Fixed is a bug which resulted in the monitor setup file being incorrectly detected as having been changed when viewports are not defined directly as a child of the monitor in Profile Editor.  This can happen when the viewport is included in a panel, or within a composite  visual control or gauge.  

Fixed in this level is a problem whereby the  AH-64D background images for some gauges were not replaceable, and the text for the embedded viewports was exceptionally large.  Specifically the CMWS,EUFD, MFDs KSs and TEDAC.
      
There is a fix for Mirage-F1 duplicate UDP elements 194 and 195 in the interfaces caused by duplicates in the module lua.  This also updates the interfaces submodule with the same fix.

# Release 1.6.6000.0 
## User Notes 
This release delivers support for the new ARC-210 radio on the A-10C II.  There is a new "Simple Computation Wire" control, and a number of bug fixes.  The DCS Patches have also been updated.

Recent changes to the M-2000C mean that the User notes from 1.6.5500-1.6.5700 should be reviewed if you have skipped those releases.

## Developer Notes 
*Unless otherwise attributed, the changes were contributed by @BlueFinBima*

- Added A-10C II ARC-210 Radio to the interface, added a new viewport template and patch for the display in this device.
- Added ARC-210 Radio auto-binding gauge to the A-10C Gauges folder in the toolbox
![image](https://user-images.githubusercontent.com/18526232/228241909-401d4ee4-9d2a-4672-9e1b-2307407f09e9.png)
- DCS Patches refreshed to 2.8.3.37854 
- New Simple Computation Wire added to allow triggering following simple arithmetic operations as well as the result of Exclusive Or boolean operations
- New "Special Controls" folder in the Toolbox which has had the following controls moved into it
![image](https://user-images.githubusercontent.com/18526232/228241131-b79585da-7bb1-4052-bb66-14e74ecbddd5.png) 
- `File a Bug` option in Helios now includes the Helios Version in the text body, and the GitHub Issue template is used  to improve the quality of the information in the first Issue submission 
- Falcon Interface - Additional Null Checks for Shared Memory String Data added by @linknetx (#719)
- Change Log link added to the distributed `readme` file.


### Bug Fixes
- Mirage-F1 duplicate UDP elements 194 and 195 in both of the interfaces caused by duplicates in the DCS module lua files.) 
- Profile Editor -> Invalid viewport name breaks Helios.lua file #721
- Removal of the `-- changes to this viewport are not tracked automatically.` comments in the generated monitor Lua file which caused the Lua file to be detected as changed. 
- Fixed problem with several AH-64D gauges which would not allow the background image to be changed.  Over-sized viewport names have also been reduced in size.  Specifically, the changes were made to the EUFDs, MFDs, KUs, CMWS and TEDAC.   

**Full Changelog**: https://github.com/HeliosVirtualCockpit/Helios/compare/1.6.5800.0...1.6.6000.0
</details>
<details>
<summary markdown="span">Click to see details of 1.6.590</summary>

# Release 1.6.5900.1 
## User Notes 
This release brings the ability to control external indicators on your Virpil controllers.  There are enhancements to the Falcon Interface,  Proto-type and (untested) interfaces for DCS Mirage F1 CE & EE, support for the DCS Super Hornet Mod from Chiller Juice Studios, and dummy Interface entries for VSN's F-4B & C Phantom module. 

Recent changes to the M-2000C mean that the User notes from 1.6.5500-1.6.5700 should be reviewed if you have skipped
those releases.

## Developer Notes 

1. Support for setting indicators on Virpil controllers.  This was a collaboration between @BlueFinBima & @ryanwoodcox       
[![image](https://user-images.githubusercontent.com/18526232/216792559-a10d736a-007c-4bd2-9c19-f25e1c62d0d3.png)](https://www.youtube.com/watch?v=JTkHguGaTNs)
1.   Proto-type (and untested) interfaces for the DCS Mirage F1 @BlueFinBima 
1.   002_008_00002_35759_00000 New patches for Mirage F1, and removing the incorrect files in the Viper, M-2000C and A-10C II which existed in the previous two generations of the patches.  #703  @BlueFinBima 
1.  Option to store settings for Color and Font selections in Profile Editor  (#709) @BlueFinBima 

    ![image](https://user-images.githubusercontent.com/18526232/216814663-3a36eadb-aff6-4459-a929-efcefcaaf236.png)

1.  Falcon Interface - Added EHSI Control 45 Degree Markers Image Change  @linknetx
1.  Falcon Interface - Update Global BMS Falcon Path Parameter (#705) @linknetx
1.  Added additional exception checks to ReadBMSConfig to cope with the directory being absent. @Todd1215 
1.  Falcon Interface - Check for RTT Config Parameter @linknetx and @Todd1215 
1.  A-10C (1 and 2)  ILS switch is the wrong way round @BlueFinBima 
1.  F/A-18C interface change to correct  the INS rotary and the IR cooling switch @davidmontpellier 
1.  Add the Super Hornet mod JSON interfaces and corrected the comment associated with the helios_module_names table @BlueFinBima
1.  Added dummy JSON interfaces for VSN's F-4B&C module @BlueFinBima  
1.  DCS AH-64D Apache patches now include LEFT_MFCD and RIGHT_MFCD viewport names for the co-pilot's MFDs. 
1.  Change to the internal generation of viewport templates tool to allow for existing viewport names, even when there are patches.  This is initially to support the Mirage F1 interfaces which have common viewport devices.   
</details>
<details>
<summary markdown="span">Click to see details of 1.6.580</summary>

# Release 1.6.5800.0 
## User Notes 
New in this release are Bindings for BMS 4.3.7 and better handling of Falcon registry sub-keys.  For all those
Thrustmater Warthog owners, the setting of the indicators on the throttle is now supported.  For a full list of 
changes in this release, please see below.
Recent changes to the M-2000C mean that the User notes from 1.6.5500-1.6.5700 should be reviewed if you have skipped 
those releases. 
## Developer Notes 

#### Falcon Interface

1. Added New Shared Memory Bindings For BMS 4.37 (#694) @linknetx
1. Check For No Subkeys In Falcon BMS Registry Key  @linknetx
1. Added ECM/IDIAS Panel Selection Binding (#693)  @linknetx 
    
#### F/A-18C Interface 

1. Restore accidentally deleted HUD Brightness axis from the Hornet Interface. and update the interfaces submodule.  
1. Fix for Interface problems for the hornet with the launch bar and field bypass toggles.
1. Change to he Hornet interface UFC Comms rotaries
1. Change to Fuel switches @kcharlie2

#### Profile Editor, Control Center, Gauges and/or Controls
1. The Helios interface for the Thrustmaster Warthog Throttle now has actions to allow the indicators and backlight to be set as well as their brightness. #133
1. Merge "Buttons" and "Push Button Indicators" categories into the single "Push Buttons" category in the toolbox
1. Change to Indicator Control so that AllowInteraction is backwardly compatible - ie it is only serialized if it is false. Secondary issue reported in #697
</details>       

[Older Change Log Entries](https://github.com/HeliosVirtualCockpit/Helios/wiki/Change-Log-(up-to-end-2022))