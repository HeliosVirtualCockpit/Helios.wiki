Demo Video: https://youtu.be/fEe0lDSFEgQ

A new view in Profile Editor has been created to act as the hub for interface configuration and to monitor the progress of configuration, whether you are creating a new profile or adapting a downloaded profile.  This new view can be recalled by the "View | Interface Status" item in the Profile Editor menu if it is not currently shown.  It is designed to be "torn off" the main view and displayed alongside the editors while working on configuring a profile, if screen space is available. 

It shows a list of all interfaces in the current profile.  Interfaces can be deleted via the trash can icon or added via the plus sign icon directly in this dialog.  Each interface shows a status, which can be: 

|color|meaning|
|---|---|
|green |all ready to fly|
|orange|there are some warnings that require review|
|red|configuration is invalid, it will probably not work|

To configure an interface, you can navigate directly to its editor by clicking on the gear icon.  Interfaces that do not support configuration will not show a gear icon.

The Interface Status view will by default be displayed automatically if any interfaces in the profile report warnings.  This behavior can be changed by configuring the "Show this View" pull down on the right side of this view.

The detail level displayed can likewise be configured by the "Filter Details" options also located on the right side of this view.

This view also includes a button to [[share|Status Report Sharing]] this report, via the clipboard or as a bug.
