This capability allows a device to specify the color output.

### ChangeTemperature

Changes the color of the device output to be the color of [black body radiation](https://en.wikipedia.org/wiki/Black-body_radiation) of the temperature provided.

**Options / Body**
```
{
    "ChangeTemperature": <temperature in Kelvin>,
    "Duration": <colorchange duration in milliseconds>
}
```

### ChangeColor

Changes the color of the device output to be the color provided in one of many colour spaces. 

**Options / Body**
The body accepts multiple different color spaces, if multiple are provided the first in this list will be chosen: XYY, HSV, RGB

```
{
    "XYY": {
        "X": <CIE 1931 X coordinate>,
        "Y": <CIE 1931 Y coordinate (sometimes written as lower case y)>,
        "Y2": <CIE 1931 Y2 coordinate (sometimes written as upper case Y)>,
    },
    "HSV": {
        "Hue": <hue in float point degrees, 0..360>,
        "Saturation": <saturation between 0..1>,
        "Value": <value between 0..1>
    },
    "RGB": {
        "R": <red color mix, 0..255>,
        "G": <green color mix, 0..255>,
        "B": <blue color mix, 0..255>,
    },
    "Duration": <colorchange duration in milliseconds>
}
```

**Note** Some color spaces encode luminance of the color, in XYY as Y2 and in HSV as V. Some devices (particularly Zigbee) ignore this value, and instead can be controlled by Level.
