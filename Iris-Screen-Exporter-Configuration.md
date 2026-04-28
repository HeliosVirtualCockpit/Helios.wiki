Helios Profile Editor's DCS Monitor Setup interface provides a tool for the creation of the two configuration files used by the Iris Screen Exporter. 

## Contents
1. [Creating the Client Configuration (used on the remote PC) Option 1](#creating-the-client-configuration-used-on-the-remote-pc-option-1)
1. [Creating the Client Configuration (used on the remote PC) Option 2](#creating-the-client-configuration-used-on-the-remote-pc-option-2)
1. [Creating the Server Configuration (on the PC which will run DCS)](#creating-the-server-configuration-on-the-pc-which-will-run-dcs)
1. [Profile Configuration]()
1. [Additional Information](#additional-information)

---
### Creating the Client Configuration (used on the remote PC) Option 1

Firstly, open the profile that will be used on the remote PC but do it on the local PC (ie the PC which will run DCS).
<img width="854" height="683" alt="010" src="https://github.com/user-attachments/assets/05301983-c3e4-426f-aecb-3d98382b0dde" title="Creating the Client Configuration" />

Select the DCS Monitor Setup interface from Profile Explorer.  You'll need to perform a "RESET MONITORS" even though you will not be running this profile on this PC.
> ⚠️ Important, do not change the scaling of the monitor when you perform the "RESET MONITORS".  Also, keep the profile layout the same as you intend to use on the remote PC (eg if you will run the profile on Monitor 1 on your remote PC, then keep the profile on Monitor 1 at this stage).

<img width="804" height="493" alt="020" src="https://github.com/user-attachments/assets/2a21a575-4e06-4e98-b2f6-d1b9064d95d1" />

Once the button title changes to "CONFIGURE", open the "Advanced Options" section of the DCS Monitor Setup interface.  Here you will find the options needed to create the configurations.

<img width="907" height="958" alt="030" src="https://github.com/user-attachments/assets/c2d854be-783b-45ab-9f5c-9c00550eac02" />

By all means, feel free to read the help text on this panel.  Select the "The current Profile will run on the remote computer running Helios" drop down option from the Iris Screen Exported section. Then press the "Configure" button.

<img width="893" height="623" alt="050" src="https://github.com/user-attachments/assets/b0995a7d-4269-4b8d-b7ba-9593f2f42c91" />

Open Windows File Explorer, and navigate to your Helios working directory (typically this will be `%userprofile%\documents\helios`).  There you will find a folder called `Iris_Partial_Configs`.  In there you will find a file called `Helios_Client.iris`.  This file needs to be copied to your remote PC.

---
### Creating the Client Configuration (used on the remote PC) Option 2
This is the same as Option 1, but you do the activity in Profile Editor on the remote PC.  In this option, you do not need to copy Helios_Client.iris to the remote PC (because it is already there), but you do need to copy `%userprofile%\documents\helios\profiles\xxxxx_Server_Viewports.hpf`to the PC which will be used to run DCS.


<img width="975" height="280" alt="060" src="https://github.com/user-attachments/assets/a6a86ff2-3ff6-415b-97fa-b2f678f4a73c" />

This file needs to be copied to the PC that will run DCS.

<img width="826" height="217" alt="070" src="https://github.com/user-attachments/assets/2b8158b2-2199-44e0-8422-37311f6fbf5f" />

---
### Creating the Server Configuration (on the PC which will run DCS)

Firstly you need to have the `Server_Viewports` profile in your profiles directory on the PC that will run DCS.  This profile is only used during the configuration, and is not run while you are playing DCS.

<img width="826" height="217" alt="070" src="https://github.com/user-attachments/assets/2b8158b2-2199-44e0-8422-37311f6fbf5f" />

Open the `Server_Viewports` profile in Helios Profile Editor on the PC that will run DCS.  This profile contains all of the viewports used by your profile, but packed together.
> ⚠️ Important, you can change the positions of these viewports, however do not change their size.

Perform a "RESET MONITORS" and place these viewports onto a spare monitor (or virtual monitor) **without scaling**

<img width="1263" height="918" alt="080" src="https://github.com/user-attachments/assets/ad4475be-52d3-4b55-bb0a-25d4e2a025ba" />

Next, go onto the "DCS Monitor Setup" interface tab, and select the "Advanced Options" section.  This time you will select the option "The current Profile contains viewports for the computer running DCS".  Then press "Configure".  This does two things, firstly, the monitor setup file used by DCS will get configured to export the viewports to the correct position, and the Iris server configuration will be created to capture the viewports from the correct piece of screen real-estate.

<img width="917" height="1208" alt="090" src="https://github.com/user-attachments/assets/116a4446-a918-466e-8ca3-dec8b08c46a9" />

This time, in the folder `%userprofile%\documents\helios\Iris_Partial_Configs` you will find the `Helios_Server.iris` file.  This is the configuration to be run by the Iris Server on the DCS machine.

<img width="836" height="291" alt="100" src="https://github.com/user-attachments/assets/cf66a1a7-29e8-4c4c-b6f9-5346b1386d89" />

---
### Profile Configuration
You can automate the starting and stopping of the Iris Client with the correct configuration by by making changes to your Helios Profile.

Firstly add the `Process Control` interface to your profile.

<img width="397" height="588" alt="110" src="https://github.com/user-attachments/assets/3bed571e-2d40-4556-b8dc-8dd0deed7339" />

Read (and if you're happy) tick the two boxes to confirm that you're happy to allow Helios Control Center to start and stop applications.

<img width="768" height="422" alt="120" src="https://github.com/user-attachments/assets/3cca7f23-1a34-4241-995f-3499d9bd7e0f" />

Use the input bindings from the `Profile` interface to Launch Iris Client when the profile is started and Kill the Iris Client when the Profile stops. 

<img width="768" height="337" alt="140" src="https://github.com/user-attachments/assets/c913d16a-eb6b-444a-b135-f08d5bfd0d48" />

---
### Additional Information
1. The Iris documentation can be found [here](https://github.com/HeliosVirtualCockpit/Iris-Screen-Exporter/blob/master/README.md)
1. To have the best chances of inter-operating Iris Screen Exporter and Helios Virtual Cockpit, it is recommended that you run [Helios at the latest level](https://github.com/HeliosVirtualCockpit/Helios/releases/latest) and [Iris Screen Exporter at the latest level](https://github.com/HeliosVirtualCockpit/Iris-Screen-Exporter/releases/latest). 

