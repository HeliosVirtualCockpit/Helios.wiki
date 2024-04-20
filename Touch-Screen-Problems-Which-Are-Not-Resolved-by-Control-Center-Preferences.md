# Windows 11 Touch Screen Problems

## Tablet PC Settings

Go to Control Panel in Windows. Find “Tablet PC” settings. 

![image](https://github.com/HeliosVirtualCockpit/Helios/assets/18526232/fa8bd199-bfc0-4027-92b1-a329897a52e8)

In there, select the touchscreen and configure it. When you put a touchscreen in, windows assumes it’s the main screen. Even though it isn’t, it will apply the touch response to the main screen instead of the screen you’re actually touching.

### Notes
If your computer cannot find **Tablet PC Settings** then you can create a new shortcut with the following target in order to gain access to the settings. 
`%windir%\explorer.exe shell:::{80F3F1D5-FECA-45F3-BC32-752C152E456E}`
