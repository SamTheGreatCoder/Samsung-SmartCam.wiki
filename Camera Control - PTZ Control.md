# SmartCam Control Endpoints - PTZ Control Settings (ptzcontrol.php)

All submenus only accept `PUT` requests, and any other request type returns a `405` error, unless otherwise noted.

Each camera has only 1 "channel" (image sensor), and the count starts from 0. Setting `Channel` for any `PUT` request is ***required*** and ***must*** be set to `0`, otherwise it returns a `400` error, unless otherwise noted.

## Relative submenu

### `Pan`

**Type:** `Integer`

`-1`: Rotate clockwise

`1`: Rotate counterclockwise

---

### `Tilt`

**Type:** `Integer`

`-1`: Tilt upward

`1`: Tilt downward

---

### Example `PUT` request - *`/stw-cgi-rest/ptzcontrol/relative`*

```json
{"Channel":"0","Pan":"1","Tilt":"1"}
```

*Rotate the camera one step counterclockwise, and tilt downward one step.*

---

## Continuous submenu

### `Pan`

**Type:** `Integer`

`-1`: Rotate clockwise

`1`: Rotate counterclockwise

---

### `Tilt`

**Type:** `Integer`

`-1`: Tilt upward

`1`: Tilt downward

---

### Example `PUT` request - *`/stw-cgi-rest/ptzcontrol/continuous`*

```json
{"Channel":"0","Pan":"-1","Tilt":"-1"}
```

*Rotate the camera clockwise, and tilt upward.*

## Stop submenu

> [!WARNING]
> TO FIX: functionality not yet verified.

### `OperationType`

**Type**: `String`

`"All"`: Only allowed string

---

### Example `PUT` request - *`/stw-cgi-rest/ptzcontrol/stop`*

```json
{"Channel":"0","OperationType":"All"}
```

*Stop all continous pan/tilt motion.*

---

## Preset submenu

> [!WARNING]
> TO FIX: functionality not yet verified.

>[!NOTE]
> Only `Preset` or `PresetName` can be included in a request, not both. Including both returns a `400` error.

### `Preset` *(number)*

> [!NOTE]
> The limit is dependent on the `Preset` being enabled, which falls back to what presets are available in `PTZ Config`. The code limits the range from `1` to `M_PRESET_COUNT`, which happens to be `3` with the SNH-V6410PN.

**Type**: `String`(?)/`Integer`

**Valid Range:** From `1`to `3`

---

### `PresetName`

**Type**: `String`

>[!NOTE]
> The string must character match the name of an existing preset. Otherwise it returns a `400` error.

### Example `PUT` request - `/stw-cgi-rest/ptzcontrol/preset`

```json
{"Channel":"0","PresetName":"Name2"}
```

*Pan/Tilt the camera to the `Name2` preset.*
