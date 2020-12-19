### GET: /api/v1/devices

The devices endpoint returns a list of all devices on the controller.

### GET: /api/v1/devices/&lt;identifier&gt;

Shows an individual device.

### PATCH: /api/v1/devices/&lt;identifier&gt;

Update metadata about the device, specific to the controller.

```
{
    "Name": <custom friendly name for device>
}
```

### POST: /api/v1/devices/&lt;identifier&gt;/capabilities/&lt;capability&gt;/&lt;action&gt;

Submits a action to be executed by the capability/action it was directed at, the body must match that expected by the action.