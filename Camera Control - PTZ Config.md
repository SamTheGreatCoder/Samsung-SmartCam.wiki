# SmartCam Control Endpoints - PTZ Config Settings (ptzconfig.php)

All submenus only accept `GET`/`PUT` requests, and any other request type returns a `405` error, unless otherwise noted.

Each camera has only 1 "channel" (image sensor), and the count starts from 0. Setting `Channel` for any `PUT` request is ***required*** and ***must*** be set to `0`, otherwise it returns a `400` error, unless otherwise noted.

## Preset submenu

> [!WARNING]
> TO FIX: functionality not yet verified.

> [!NOTE]
> This submenu also accepts a `DELETE` request. It *may* only allow to delete all of the presets, rather than clearing an individual one. **TODO**

### `Preset` *(Slot number)*

> [!NOTE]
> The code limits the range from `1` to `M_PRESET_COUNT`, which happens to be `3` with the SNH-V6410PN.

**Type:** `Integer`

**Valid Range:** From `1` to `3`

---

### `Name` *(Name for preset slot number)*

**Type**: `String`

**Valid Length**: <15 characters

---

### Example `GET` request - *`/stw-cgi-rest/ptzconfig/preset`*

```json
{"Channel.0.Preset.1.Name":"Name1","Channel.0.Preset.2.Name":"Name2","Channel.0.Preset.3.Name":"Name3"}
```

---

### Example `PUT` request - *`/stw-cgi-rest/ptzconfig/preset`*

```json
TODO
```

### Example `DELETE` request - *`/stw-cgi-rest/ptzconfig/preset`*

```json
TODO
```

## Privacy submenu

> [!WARNING]
> TO FIX: functionality not yet verified.

### `Enable` *(Enable/disable privacy mode)*

**Type**: `Integer`

`0`: Disable privacy mode

`1`: Enable privacy mode

---

### Example `GET` request - *`/stw-cgi-rest/ptzconfig/privacy`*

> [!NOTE]
> Newlines were manually inserted to improve readability.

```json
{"Channel":0,"Enable":false,
"SUN":{"10":0,"0":0,"1":0,"2":0,"3":0,"4":0,"5":0,"6":0,"7":0,"8":0,"9":0,"11":0,"12":0,"13":0,"14":0,"15":0,"16":0,"17":0,"18":0,"19":0,"20":0,"21":0,"22":0,"23":0},
"MON":{"10":0,"0":0,"1":0,"2":0,"3":0,"4":0,"5":0,"6":0,"7":0,"8":0,"9":0,"11":0,"12":0,"13":0,"14":0,"15":0,"16":0,"17":0,"18":0,"19":0,"20":0,"21":0,"22":0,"23":0},
"TUE":{"10":0,"0":0,"1":0,"2":0,"3":0,"4":0,"5":0,"6":0,"7":0,"8":0,"9":0,"11":0,"12":0,"13":0,"14":0,"15":0,"16":0,"17":0,"18":0,"19":0,"20":0,"21":0,"22":0,"23":0},
"WED":{"10":0,"0":0,"1":0,"2":0,"3":0,"4":0,"5":0,"6":0,"7":0,"8":0,"9":0,"11":0,"12":0,"13":0,"14":0,"15":0,"16":0,"17":0,"18":0,"19":0,"20":0,"21":0,"22":0,"23":0},
"THU":{"10":0,"0":0,"1":0,"2":0,"3":0,"4":0,"5":0,"6":0,"7":0,"8":0,"9":0,"11":0,"12":0,"13":0,"14":0,"15":0,"16":0,"17":0,"18":0,"19":0,"20":0,"21":0,"22":0,"23":0},
"FRI":{"10":0,"0":0,"1":0,"2":0,"3":0,"4":0,"5":0,"6":0,"7":0,"8":0,"9":0,"11":0,"12":0,"13":0,"14":0,"15":0,"16":0,"17":0,"18":0,"19":0,"20":0,"21":0,"22":0,"23":0},
"SAT":{"10":0,"0":0,"1":0,"2":0,"3":0,"4":0,"5":0,"6":0,"7":0,"8":0,"9":0,"11":0,"12":0,"13":0,"14":0,"15":0,"16":0,"17":0,"18":0,"19":0,"20":0,"21":0,"22":0,"23":0}}
```

*That is a lot to explain. I will do it eventually.*

### Example `PUT` request - *`/stw-cgi-rest/ptzconfig/privacy`*

```json
TODO
```

## Resume submenu

> [!WARNING]
> TO FIX: functionality not yet verified.

> [!NOTE]
> This submenu only accepts ***empty*** `PUT` requests.

### Example `PUT` request - *`/stw-cgi-rest/ptzconfig/resume`*

```json
TODO
```
