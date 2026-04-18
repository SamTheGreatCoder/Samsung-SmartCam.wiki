# SmartCam Control Endpoints - I/O Settings (io.php)

All submenus only accept `GET`/`PUT` requests. Any other request type returns a `405` error.

## Other Outputs submenu

### `StatusLED`

**Type:** `???`

`???`: Status LED on

`???`: Status LED off

### Example `GET` request - `/stw-cgi-rest/io/otherouptuts`

```json
```

*Status LED is enabled.*

---

### Example `PUT` request - `/stw-cgi-rest/io/otheroutputs`

```json
```

*Disable the Status LED.*

## Lullaby submenu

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

### Example `GET` request - `/stw-cgi-rest/io/lullaby`

```json
```

*The camera is not playing any internal audio.*

---

### Example `PUT` request - `/stw-cgi-rest/io/lullaby`

```json
{"Mode":"Start","FileName":"Alarm-Siren.wav"}
```

*Starts playing the `Alarm-Siren.wav` file.*