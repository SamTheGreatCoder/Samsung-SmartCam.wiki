# SmartCam Control Endpoints - Media Settings (media.php)

All submenus only accept `GET`/`PUT` requests, and any other request type returns a `405` error, unless otherwise noted.

Each camera has only 1 "channel" (speaker/microphone), and the count starts from 0. Setting `Channel` for any `PUT` request is ***required*** and ***must*** be set to `0`, otherwise it returns a `400` error, unless otherwise noted.

## Audio Input submenu

### `Gain` *(Microphone Volume)*

**Type:** `Integer`

**Valid Range:** From `1` to `3`

---

### Example `GET` request - *`/stw-cgi-rest/media/audioinput`*

```json
{"Channel.0.Gain":3}
```

*Microphone gain is set to `3`.*

---

### Example `PUT` request - *`/stw-cgi-rest/media/audioinput`*

```json
{"Channel":0,"Gain":2}
```

*Set the microphone gain to `2`.*

---

## Audio Output submenu

### `Gain` *(Speaker Volume)*

**Type:** `Integer`

**Valid Range:** From `1` to `10`

---

### Example `GET` request - *`/stw-cgi-rest/media/audiooutput`*

```json
{"Channel.0.Gain":10}
```

*Speaker gain is set to `10`*

---

### Example `PUT` request - *`/stw-cgi-rest/media/audiooutput`*

```json
{"Channel":"0","Gain":"7"}
```

*Set the speaker gain to `7`.*

---

## Video profile policy submenu

> [!WARNING]
> TO FIX: functionality not yet verified.

**Type:** `Integer`

**Valid Range:** From `3` to `4`

---

### Example `GET` request - *`/stw-cgi-rest/media/videoprofilepolicy`*

```json
{"Channel.0.RecordProfile":4}
```

*The camera will record in 720p resolution to the microSD card.*

> [!NOTE]
>
> Profile `4` over RTSP is a 15fps, 720p, H.264 Main Profile, with U-LAW PCM audio stream.
>
> Profile `3` over RTSP is a MJPEG Baseline stream, with the same U-LAW PCM audio.

---

### Example `PUT` request - *`/stw-cgi-rest/media/videoprofilepolicy`*

```json
{"Channel":"0","RecordProfile":"3"}
```

*The camera will record in 360p(?) resolution to the microSD card.*
