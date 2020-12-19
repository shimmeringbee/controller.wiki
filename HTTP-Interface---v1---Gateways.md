### GET: /api/v1/gateways

The gateways endpoint returns a list of all gateways configured in the controller, and a list of the capabilities the gateway understands. The Self Device identifier references the device that can control the gateway.

### GET: /api/v1/gateways/&lt;identifier&gt;

Shows an individual gateway, as above.

### GET: /api/v1/gateways/&lt;identifier&gt;/devices

Shows a list of all devices that are present on the gateway specified. (See `/api/v1/devices/`.)