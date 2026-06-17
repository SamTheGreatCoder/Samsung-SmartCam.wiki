# SmartCam Control Endpoints - Image Settings (image.php)

All submenus only accept `GET`/`PUT` requests. Any other request type returns a `405` error.

Each camera has only 1 "channel" (image sensor), and the count starts from 0. Setting `Channel` for any `PUT` request is ***required*** and ***must*** be set to `0`, otherwise it returns a `400` error, unless otherwise noted.

## Camera submenu

### `CompensationMode` *(Wide Dynamic Range)*

**Type:** `String`(/`Integer`?)

`0`: `"Off"`: *(Disable WDR)*

`3`: `"WDR"`: *(Enable WDR)*

---

### `DayNightMode` *(Night Vision)*

> [!WARNING]
> `1`/`"BW"` is disabled (commented-out) in the factory firmware

**Type:** `String`(/`Integer`?)

`0`: `"Color"` *(Do not switch to black/white + IR night vision mode)*

`1`: `"BW"` *(Force enable black/white mode)*

`2`: `"Auto"` *(Automatically switch between color and black/white + IR night vision mode. Note: the set brightness target controls the threshold for switching.)*

---

### Example `GET` request - *`/stw-cgi-rest/image/camera`*

```json
{"Channel.0.CompensationMode":"Off","Channel.0.DayNightMode":"Auto"}
```

*WDR is set to `Off` and night vision is set to `Auto`.*

---

### Example `PUT` request - *`/stw-cgi-rest/image/camera`*

```json
{"Channel":0,"CompensationMode":"WDR","DayNightMode":"Color"}
```

*Enable WDR, and disable IR night vision.*

---

## Image Enhancements submenu

### `Brightness` *(Relative Exposure Target)*

**Type:** `Integer`

**Valid Range:** From `1` to `100`

---

### Example `GET` request - *`/stw-cgi-rest/image/imageenhancements`*

```json
{"Channel.0.Brightness":60}
```

*Exposure is set to `60`%.*

---

### Example `PUT` request - *`/stw-cgi-rest/image/imageenhancements`*

```json
{"Channel":0,"Brightness":72}
```

*Sets the exposure to `72`%.*

## Flip submenu

### `HorizontalFlipEnable` *(Mirror camera view horizontally)*

**Type:** `Boolean`

`0`/`False`: Normal display *(no flip)*

`1`/`True`: Horizontally mirrored camera display *(such as when viewing a mirror's reflection)*

---

### `VerticalFlipEnable` *(Mirror camera view vertically)*

**Type:** `Boolean`

`0`/`False`: Normal display *(no flip)*

`1`/`True`: Vertically mirrored camera display *(such as when mounted upside down)*

---

### Example `GET` request - *`/stw-cgi-rest/image/flip`*

```json
{"Channel.0.HorizontalFlipEnable":false,"Channel.0.VerticalFlipEnable":true}
```

*Horizontal (mirror) flip is disabled, and vertical (upside down) flip is enabled.*

---

### Example `PUT` request - *`/stw-cgi-rest/image/flip`*

```json
{"Channel":"0","HorizontalFlipEnable":true,"VerticalFlipEnable":false}
```

*Flips the image horizontally (mirror), and orients the view right side up, (such as viewing through the reflection of a mirror).*

---

## Overlay submenu

### `TimeEnable` *(Watermark camera feed with timestamp)*

**Type:** `Boolean`

`0`/`False`: Timestamps are not "burned-in" to camera feeds.

`1`/`True`: Timestamps are "burned-in" to camera feeds.

---

### Example `GET` request - *`/stw-cgi-rest/image/overlay`*

```json
{"Channel.0.TimeEnable":true}
```

*Date and time will be overlayed in all video streams.*

---

### Example `PUT` request - *`/stw-cgi-rest/image/overlay`*

```json
{"Channel":"0","TimeEnable":false}
```

*Date and time will not be overlayed in all video streams.*

---

## Extra information

Code comments indicate with WDR disabled, the shutter speed range is from 1/5 up to 1/12000 of a second. Enabling WDR changes the range from 1/5 up to 1/240 of a second. It is not clear what the `ShutterSpeed` variable value correlates to in  real shutter speed.