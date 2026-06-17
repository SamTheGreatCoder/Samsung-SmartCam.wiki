# SmartCam Control Endpoints - I/O Settings (io.php)

All submenus only accept `GET`/`PUT` requests, and any other request type returns a `405` error, unless otherwise noted.

## Other Outputs submenu

> [!WARNING]
> TO FIX: functionality not yet verified.

### `StatusLED`

**Type:** `String`

`"On"`: Status LED on

`"Off"`: Status LED off

---

### Example `GET` request - *`/stw-cgi-rest/io/otherouptuts`*

```json
{"StatusLED.State":"On"}
```

*Status LED is enabled.*

---

### Example `PUT` request - *`/stw-cgi-rest/io/otheroutputs`*

```json
{"StatusLED.State":"Off"}
```

*Disable the Status LED.*

---

## Lullaby submenu

> [!WARNING]
> TO FIX: functionality not yet verified.

> [!NOTE]
> This submenu only accepts `PUT` requests. Any other request type returns an `405` error code.

### `Mode`

**Type:** `String`

`Start`: Plays the *FileName* included in the camera. Without *FileName* set, it returns a `400` error.

`Stop`: Stops playing any internal audio files.

---

### `FileName`

**Type:** `String`

`Alarm-Siren.wav`: Looping burglar alarm siren

`Dog-barking.wav`: Looping barking dog sound

`Police-siren.wav`: Looping police siren sound

---

### Example `PUT` request - *`/stw-cgi-rest/io/lullaby`*

```json
{"Mode":"Start","FileName":"Alarm-Siren.wav"}
```

*Starts playing the `Alarm-Siren.wav` file.*
