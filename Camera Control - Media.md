# SmartCam Control Endpoints - Media Settings (media.php)

All submenus only accept `GET`/`PUT` requests. Any other request type returns a `405` error.

Each camera has only 1 "channel" (speaker/microphone), and the count starts from 0. Setting `Channel` for any `PUT` request is ***required*** and ***must*** be set to `0`, otherwise it returns a `400` error.

## Audio Input submenu

### `Gain` (Microphone Volume)

**Type:** `String`(?)/`Integer`

**Valid Range:** From `1` to `3`

---

### Example `GET` request - `/stw-cgi-rest/media/audioinput`

```json
{"Channel.0.Gain":"???"}
```

*Microphone gain is set to ???*

---

### Example `PUT` request - `/stw-cgi-rest/media/audioinput`

```json
{"Channel":"0","Gain":"2"}
```

*Set the microphone gain to `2`.*

## Audio Output submenu

**Type:** `String`(?)/`Integer`

**Valid Range:** From `1` to `10`

---

### Example `GET` request - `/stw-cgi-rest/media/audiooutput`

```json
{"Channel.0.Gain":"???"}
```

*Speaker gain is set to ???*

---

### Example `PUT` request - `/stw-cgi-rest/media/audiooutput`

```json
{"Channel":"0","Gain":"2"}
```

*Set the speaker gain to `2`.*