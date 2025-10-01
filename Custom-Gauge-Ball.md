## Abstract

The Custom Gauge Ball control is a 3D Sphere which was primarily introduced to provide a more realistic component for an Attitude Indicator gauge. This control can be found in the **Customer Controls** section of the Profile Editor Toolbox.

<img width="74" height="110" alt="image" src="https://github.com/user-attachments/assets/a52ebc72-3a07-496b-8738-09ad74fc235e" />

## The Texture
The texture is the rectangular image which gets wrapped around a sphere mesh.
* The top side of the rectangular image will become the North Pole.
* The bottom side of the rectangular image will become the South Pole.
* Vertical lines on the image will become lines of Longitude.
* Horizontal lines on the image will become lines of Latitude.
* Ideally the image's Width should be twice the Height.
* The image is wrapped starting at the rear of the sphere, with the central point of the rectangle sitting on the intersection of the equator and the Greenwich Meridian (ie in line with the Z-Axis), and completes the wrap at the rear of the image once again.
<img width="683" height="221" alt="image" src="https://github.com/user-attachments/assets/1351f57c-2d49-4382-bbc4-4113130884c9" />
  

## The Camera
This is the viewing position for the sphere, and is aligned at the front of the sphere along the Z-Axis.  The camera cannot be moved.

## Lighting
The sphere can be lit from a single point, with one color of light.

<img width="241" height="170" alt="image" src="https://github.com/user-attachments/assets/053cb2c3-ceb4-4da6-b4c1-d8439dd413f0" />


## Axes Orientation
Without any initial rotations applied to the sphere, (from the perspective of the camera) the Axes are as follows:
* The X-Axis runs from left to right through the centre of the sphere.
* The Y-Axis runs through the poles <kbd>*</kbd> [^1] and the centre of the sphere.
* The Z-Axis runs from the camera position straight through the centre of the sphere.

<img width="220" height="217" alt="image" src="https://github.com/user-attachments/assets/b6c565ab-6c0c-41de-84c4-58e16972c864" />

>[!Note] 
> The green circle represents the very centre of the sphere

Hopefully this is what you would expect.

>[!Note]
> Once "initial rotations" are made to get the sphere to appear in the correct position when there are no "normal" rotations, it is very likely that one or more of the axes will have also been rotated.  This can be a little confusing [^1].  In certain circumstances[^2] Helios will swap the X and Y axis in an attempt to make the rotations a little more intuitive.

>[!Tip]
> If your initial rotations are not in multiples of 90°, then it is likely that your texture image is "wonky" and you should correct the texture image in preference to correcting the problem with initial rotations.

## Rotations
All values used to rotate the Custom Gauge Ball are degrees. 

## Calibrations
Calibrations are used map the input values coming from DCS to the number of degrees needed to rotate an axis by the expected amount.  Two point Calibrations can be applied to the values arriving from an interface for each of the axes.  For example, an argument that exports a value in the range `-1 to 1` from DCS (known as the **input**) might get mapped to values from `180 to -180` degrees to match the expected axes rotation (and direction) needed by the gauge (the **output**). 


>[!Note]
> Calibrations are not applied to the "Set All Rotations" input binding because setting calibrations are already available on the [`DCS.Common.DCSBallRotation`](https://github.com/HeliosVirtualCockpit/Helios/wiki/DCS.Common.DCSBallRotation) interface function.

<img width="464" height="348" alt="image" src="https://github.com/user-attachments/assets/61214435-93e9-418d-aaac-9704324b6a13" />

## Field of View
This value can be set for the Custom Gauge Ball control, and effectively sets the size at which the sphere is rendered. 

## Performance
The 3D Sphere is a relatively expensive in performance terms, and therefore a new binding has been introduced in order to reduce the number of times the Custom Gauge Ball needs to be rendered. Using individual X, Y & Z bindings will result in 3 renders per value change, however using the "Set All Rotations" input binding will result in a single render per value change.

<img width="388" height="135" alt="image" src="https://github.com/user-attachments/assets/145f318a-1d32-40ad-9564-7729d4381da7" />

>[!Tip]
> information about how to add a "Set All Rotations" function to an interface can be found [here](https://github.com/HeliosVirtualCockpit/Helios/wiki/DCS.Common.DCSBallRotation) 
>
> If performance remains an issue, there is additional guidance / suggestions on this [page](https://github.com/HeliosVirtualCockpit/Helios/wiki/Lagging-or-Inconsistent-Gauge-Movement-in-Helios-Control-Center)


## Additional Information
The built-in texture images used by Helios for 3D spheres are vector images which improves clarity when scaling.  These images can be used with the Custom  Gauge Ball.  

| Resource Name | Image |
| :---: | :-----------------------------------------------------------------------------------------: |
| `{Helios}/Gauges/A-10/ADI/ADI-Ball.xaml` | <img width="481" height="327" alt="image" src="https://github.com/user-attachments/assets/8adea35b-541c-40d3-92c6-90f657c8b101" /> |
| `{M2000C}/Gauges/ADI/ADI_Ball.xaml` | <img width="482" height="226" alt="image" src="https://github.com/user-attachments/assets/b2b30754-444b-4eab-a0a3-b06f986bfa86" /> |
| `{FA-18C}/Gauges/ADI/ADI-Ball.xaml` | <img width="481" height="123" alt="image" src="https://github.com/user-attachments/assets/50e0b431-05c5-4f71-9b34-77a74c1c3fb1" /> |
| `{F-16C}/Gauges/ADI/Viper-ADI-Ball.xaml` | <img width="481" height="244" alt="image" src="https://github.com/user-attachments/assets/334029aa-e0b1-4b3a-9297-63ae3479d5db" /> |
| `{AH-64D}/Images/SAI/adi_ball1.xaml` | <img width="478" height="123" alt="image" src="https://github.com/user-attachments/assets/d9a829b8-32a1-4b1a-8865-75ee4dc8b15b" /> |
| `{Helios}/Gauges/Common/ChequerBoard.xaml` | <img width="482" height="245" alt="image" src="https://github.com/user-attachments/assets/f1a502dc-d27f-4c88-8f65-4a8067e01fa2" /> |


***

[^1]: An overview of the 3D characteristics can be found on [Learn Microsoft](https://learn.microsoft.com/en-us/dotnet/desktop/wpf/graphics-multimedia/3-d-graphics-overview#3d-coordinate-space)

[^2]: When the Z-Axis has an initial rotation of 90° or 270°, the X and Y axes are reversed



