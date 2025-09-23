<img width="74" height="110" alt="image" src="https://github.com/user-attachments/assets/a52ebc72-3a07-496b-8738-09ad74fc235e" />

## The Texture
The texture is the rectangular image which gets wrapped around the sphere.
* The top side of the rectangular image will become the North Pole (where Santa lives).
* The bottom side of the rectangular image will become the South Pole (where Penguins live).
* Vertical lines on the image will become lines of Longitude.
* Horizontal lines on the image will become lines of Latitude.
* Ideally the image's Width should be twice the Height.
* The image is wrapped starting at the rear of the sphere, with the central point of the rectangle sitting on the intersection of the equator and the Greenwich Meridian (ie in line with the Z-Axis), and completes the wrap at the rear of the image once again.  

## The Camera
This is the viewing position for the sphere, and is aligned at the front of the sphere along the Z-Axis.  The camera cannot be moved.

## Lighting
The sphere can be lit from a single point, with one color of light.

## Axes Orientation
Without any initial rotations applied to the sphere, (from the perspective of the camera) the Axes are as follows:
* The X-Axis runs from left to right through the centre of the sphere.
* The Y-Axis runs through the poles and the centre of the sphere.
* The Z-Axis runs from the camera position straight through the centre of the sphere.

Hopefully this is what you would expect.

>[!Note]
> Once "initial rotations" are made to get the sphere to appear in the correct position when there are no "normal" rotations, it is very likely that one or more of the axes will have also been rotated.  This can be a little confusing[^1].  In certain circumstances[^2] Helios will swap the X and Y axis in an attempt to make the rotations a little more intuitive.

## Calibrations
Two point Calibrations can be applied to the values arriving from an interface for each of the axes.

## Field of View
This value can be set for the Custom Gauge Ball control, and effectively sets the size at which the sphere is rendered. 



[^1]: An overview of the 3D characteristics can be found on [Learn Microsoft](https://learn.microsoft.com/en-us/dotnet/desktop/wpf/graphics-multimedia/3-d-graphics-overview#3d-coordinate-space)

[^2]: When the Z-Axis has an initial rotation of 90° or 270°, the X and Y axes are reversed



