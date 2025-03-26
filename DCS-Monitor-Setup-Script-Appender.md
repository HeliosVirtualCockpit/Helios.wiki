# DCS Monitor Setup Script Appender Control

This control is provided to allow users who wish to have Helios maintain their DCS Monitor Setup files, to be able to append addition Lua to their files.

The data being appended **MUST** be valid Lua code and follow Lua syntax.
 
![image](https://github.com/user-attachments/assets/dc2405a6-e8ce-4722-9b76-50a7f91ed1ea)

### Examples of DCS Monitor Setup Script Appender Control

* ![image](https://github.com/user-attachments/assets/b7ddc73b-8f01-4dca-a998-71febd6ddda2)
The *Export MFD in VR* control is one supplied example of this control which appends the following to the Monitor Setup script
```
-- Added by Helios Monitor Setup Script Appender
   VR_allow_MFD_out_of_HMD = true
```
