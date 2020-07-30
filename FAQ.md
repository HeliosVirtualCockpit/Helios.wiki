# Lots of images shown in the Profile Interface status

If you see lots of messages that say "An image used in this Profiles' controls could not be loaded from …" then you do not have the required files installed into the Images folder.

When you install a profile, it will usually come with *.hpf files that go into "My Documents\Helios\Profiles" and images, which go into "My Documents\Helios\Images".   

In Capt Zeen's Helios 1.6 profiles, for example, this means that you just copy the "Helios" folder from inside the RAR archive to your "My Documents" (or whatever that is called in your language.)   This will create files in "Profiles" and "Images."   You may get a warning that many files are about to be overwritten.  This is correct, because lots of images (for example, the kneeboards) come with multiple profiles.

# Where is the latest installer?

For 64-bit Windows (pretty much everyone)
https://github.com/HeliosVirtualCockpit/Helios/releases/latest/download/Helios_Installers.zip

The installer is inside the zip.  It is called Helios.[version number here].msi

# Where do I get profiles for 1.6?

http://www.captzeen.com/helios/downloads.asp

# I have multiple screens, but Helios is drawing my second screen content on part of my first screen

If you have the Windows display scaling (search "DPI" from the Start menu) set to different values for different screens, Helios will get confused about the coordinates and can't generate your monitor setup correctly.   Configure all screens to have the same scaling factor, preferably 100%.  If you have large resolution screens, maybe 150% across all screens.   Running different values will eventually be supported.  See https://github.com/HeliosVirtualCockpit/Helios/issues/151.   There have been reports of having to reboot Windows 10 after changing the DPI values in order for Helios to correctly retrieve the DPI value.  So please reboot after making such changes.

It is also possible that certain monitor arrangements / sizes only work with 100% scaling on all screens, so try that first.