[back to Developing Profiles](https://github.com/HeliosVirtualCockpit/Helios/wiki/developing-Profiles)
# Screen Replicator Control

The Screen Replicator control captures a rectangular area of screen and renders it in the profile in another position.  If also allows the option of rotating the rendered image in increments of 90 degrees.
Helios 1.6.603 enhanced this control by allowing color correction - brightness, contrast & gamma - to the image being replicated.  A typical use case is capturing a viewport exported from DCS to an area of screen outside of Helios, adjusting the image characteristics, and rendering that adjusted image into the profile.

**NOTE** The coordinates used to describe the area of the screen to capture are those used by Windows.  These coordinates may differ from the coordinate system used by DCS World.  This can happen when Windows has displays with negative coordinates for the Top Left corner of one or more displays.

![image](https://github.com/HeliosVirtualCockpit/Helios/assets/18526232/6f0d4ba4-edbc-43da-a6d2-f2ebe200071c)