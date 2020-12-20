This capability allows a device to specify the level of output, or position of some part of the device. In bulbs it's used to control brightness, in fans it may be the fan speed, in an automated blind it's the amount of the blind that's withdrawn.

### Change

Changes the output level of the device over a period of time.

**Options / Body**
```
{
    "Level": <level as a float between 0 and 1>,
    "Duration": <level change duration in milliseconds>
}
```
