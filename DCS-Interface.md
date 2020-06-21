[editor's note: this information should be merged with the manual, once the manual is wiki-fied]

Demo Video: https://youtu.be/tQs6-Wi7z_M

The Helios DCS interface and its associated export script have been completely re-engineered for Helios 1.6.  In addition to many other changes in the UI, the DCS interface now supports export modules provided by Capt Zeen with his profiles.  This means you no longer have to switch export scripts back and forth and you can mix and match profiles that use Helios native interfaces and Capt Zeen interfaces.  Initially, Capt Zeen modules are the only supported type of non-Helios provided module formats, but others will be added in the future.

Capt Zeen modules now can be reconfigured using the Helios UI.  For example, you can adjust the [[Export Frequency]] in order to get more updates of the Helios UI if your hardware can handle it.  You can then use the Helios Profile Editor "Setup DCS" button in the DCS Interface and it will correctly configure your exports to use those settings.  In previous versions of Helios, this step would have corrupted the export scripts because it would overwrite Capt Zeen's exports.

Capt Zeen profiles will already come configured correctly to declare their export module format and the export module file to use. 

For your own profiles, you can decide to use the Helios-provided interface (default) or select a "Module Format" in the "Profile-Specific Settings(Advanced)" collapsible section in the DCS Interface.  If you select a non-Helios format (such as Capt Zeen module Version 1), then you can directly attach the required module file (from the "Scripts\Helios\Mods" folder) into the profile, so you don't have to worry about matching these up later and installing them.  Helios will install this module file when the profile is configured via "Setup DCS" and it will also check to make sure it was installed correctly.  The module file will also be embeded in the Helios Profile (.HPF), for ease of distribution.

# Notes for specific DCS Interfaces

[[DCS M-2000C]]