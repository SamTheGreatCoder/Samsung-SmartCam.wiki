# SmartCam Control Endpoints - Recording Settings (recording.php)

All submenus only accept `GET`/`PUT` requests, and any other request type returns a `405` error, unless otherwise noted.

Each camera has only 1 "channel" (image sensor), and the count starts from 0. Setting `Channel` for any `PUT` request is ***required*** and ***must*** be set to `0`, otherwise it returns a `400` error, unless otherwise noted.

## Storage submenu

> [!WARNING]
> TO FIX: functionality not yet verified.

> [!NOTE]
> This submenu does not need a `Channel` field included in `PUT` requests. Any inclusion will return a `400` error.

### `Enable`

**Type:** `Boolean`

`0`/`False`: Do not internally record any video.

`1`/`True`: Enable internally recording any video.

---

### `OverWrite`

> [!WARNING]
> TO FIX: I do not have a mciroSD card in my camera so any PUT request involving `OverWrite` returns a `400`, no matter the value set. I will put a card in later to observe behavior.

**Type:** `Boolean`

`0`/`False`: Do not overwrite any existing video when storage is low/full.

`1`/`True`: Overwrite any existing video when storage is low/full.

---

### Example `GET` request - *`/stw-cgi-rest/recording/storage`*

```json
{"Enable":false,"OverWrite":true}
```

*Internal video recording is disabled, but is still configured to overwrite old recordings as needed.*

---

### Example `PUT` request - *`/stw-cgi-rest/recording/storage`*

```json
{"Enable":"1","OverWrite":"1"}
```

*Enable internal video recording on events, and overwrite old recordings as needed.*

## General submenu

> [!WARNING]
> TO FIX: functionality not yet verified.

> [!WARNING]
> TO FIX: Theoretically, `"Full"` is supposed to continuously record. Not really sure. I will figure it out later.

### `NormalMode`

**Type:** `Boolean`

`"Full"`: Continuously record video interally.

`"Off"`: Record video upon event triggering.

---

### Example `GET` request - *`/stw-cgi-rest/recording/general`*

```json
{"Channel":0,"NormalMode":"Off"}
```

*The camera will record video continuously???*

---

### Example `PUT` request - *`/stw-cgi-rest/recording/general`*

```json
{"Channel":0,"NormalMode":"On"}
```

*The camera will not record video continuously???*

---

## Recording Schedule submenu

> [!WARNING]
> TO FIX: functionality not yet verified.

> [!WARNING]
> TO FIX: No clue why this is a submenu because the only accepted value is `"Always"`, but maybe I am missing something.

### `Activate`

**Type**: `String`

`"Always"`: Only allowed string

---

### Example `GET` request - *`/stw-cgi-rest/recording/recordingschedule`*

```json
{"Channel":0,"Activate":"Always"}
```

*The camera will always record video???*

---

### Example `PUT` request - *`/stw-cgi-rest/recording/recordingschedule`*

```json
{"Channel":0,"Activate":"Always"}
```

*The camera will always record video???*

---

## Calendar Search submenu

> [!WARNING]
> TO FIX: functionality not yet verified.

> [!WARNING]
> TO FIX: Not a clue how this works. Might help if I put a microSD card in and let it record some events.

>[!NOTE]
> This submenu ***only*** accepts `GET` requests.

### Example `GET` request - *`/stw-cgi-rest/recording/calendarsearch`*

```json
Access Error
```

*No microSD card, so recording is disabled, and there is no recording database to read from.*

## Timeline submenu

> [!WARNING]
> TO FIX: Not a clue how this works. Might help if I put a microSD card in and let it record some events.

>[!NOTE]
> This submenu ***only*** accepts `GET` requests.

### Example `GET` request - *`/stw-cgi-rest/recording/timeline`*

```json
Access Error
```

*No microSD card, so recording is disabled, and there is no recording database to read from.*
