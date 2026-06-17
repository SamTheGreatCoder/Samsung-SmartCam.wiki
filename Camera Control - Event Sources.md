# SmartCam Control Endpoints - Event Sources Settings (eventsources.php)

All submenus only accept `GET`/`PUT` requests. Any other request type returns a `405` error.

> [!NOTE]
> Each camera has only 1 "channel" (image sensor), and the count starts from 0. Setting `Channel` for any `PUT` request is ***required*** and ***must*** be set to `0`, otherwise it returns a `400` error, unless otherwise noted.

## Video Analysis submenu

> [!WARNING]
> TO FIX: functionality not yet verified.

> [!NOTE]
> This submenu ***also*** accepts `DELETE` requests, but when using ***only*** the `RIOIndex` case.

### `DetectionType`

> [!WARNING]
> `"IntelligentVideo"` and`"MDandIV"` is disabled (commented-out) in the factory firmware

**Type:** `Integer`(/`String`?)

`0`: `"Motion Detection"` *(Classic motion detection)*

`1`: `"IntelligentVideo"` *(??? - Disabled anyway)*

`2`: `"MDandIV"` *(??? - Motion Detection and Intellignt Video combination? - Disabled anyway)*

`3`: `"Off"` *(No motion detection)*

---

### `Sensitivity`

**Type:** `String`

`"VeryLow"`

`"Low"`

`"Medium"`

`"High"`

`"VeryHigh"`

---

### `MinimumObjectSize`

> [!WARNING]
> TO FIX: This case wants two, comma separated, integers but it is not clear if it is plotted as a decimal or X/Y coordinates. (I think it is the latter)

**Type:** `Integer`

**Valid Range:** From `0` to `99`

---

### `MaximumObjectSize`

> [!WARNING]
> TO FIX: This case wants two, comma separated, integers but it is not clear if it is plotted as a decimal or X/Y coordinates. (I think it is the latter)

**Type:** `Integer`

**Valid Range:** From `0` to `99`

---

### `DetectionResultOverlay`

**Type:** `Boolean`

`0`/`False`: Do not overlay a (red?) box where motion is detected.

`1`/`True`: Overlay a (red?) box where motion is detected.

---

### `ROIMode` (Region-of-Interest)

**Type:** `Integer`(/`String`?)

`0`: `"Outside"` *(ROI boxes are excluded from motion detection, so motion inside the box is ignored)*

`1`: `"Inside"`: *(Only boxes are used for motion detection, so areas not covered by box are ignored)*

---

### `ROI.x.Coordinate`

> [!WARNING]
> TO FIX: This case seems to expect eight values, but I am not sure of their relation or order.

> [!NOTE]
> Substitute `x` for an `Integer` ranged `1` through `3`. (Up to three regions to simultaneously include or exclude)

**Type:** `Integer`

**Valid Range:** `???`

---

### `ROIIndex`

> [!WARNING]
> TO FIX: Not totally sure if this is correct.

**Type:** `Integer`/`String`

**Valid Range:** `1` to `3` *(Delete one of the created ROIs)*

> [!WARNING]
> TO FIX: Attempting to delete an unconfigured ROI results in a 400 error code???

`"All"`: Delete all saved ROIs

---

### Example `GET` request - *`/stw-cgi-rest/eventsources/videoanalysis`*

```json
{"Channel.0.DetectionType":"Off","Channel.0.DetectionResultOverlay":false,"Channel.0.Sensitivity":"Medium","Channel.0.MinimumObjectSize":"4,4","Channel.0.MaximumObjectSize":"90,90","Channel.0.ROIMode":"Inside"}
```

*Motion detection is `Off`, detection results are not overlayed in the video feed, motion sensitivity is set to `Medium`, with a minimum detection size of `4.4`, maximum of `90.90`, while looking `Inside` of any marked ROI (region-of-interest)*

---

### Example `PUT` request - *`/stw-cgi-rest/eventsources/videoanalysis`*

```json
TODO
```

---

## Audio Detection submenu

> [!WARNING]
> TO FIX: functionality not yet verified.

### `Enable`

**Type:** `Boolean`

`0`/`False`: Do not triger any events from noise levels.

`1`/`True`: Triger an event when sound is detected above the configured`InputThresholdLevel`.

---

### `InputThresholdLevel` *(Sensitivity)*

> [!NOTE]
> As a reminder, this is a threshold, so a lower `InputThresholdLevel`, correlates to a higher sensitivity, and vice-versa.

**Type:** `Integer`

**Valid Range:** `1` to `5`

---

### Example `GET` request - *`/stw-cgi-rest/eventsources/audiodetection`*

```json
{"Channel.0.Enable":false,"Channel.0.InputThresholdLevel":3}
```

*Volume threshold event triggering is disabled, but if it was enabled, it is set to the middle sensitivity, `3`.*

---

### Example `PUT` request - *`/stw-cgi-rest/eventsources/audiodetection`*

```json
{"Channel":0,"Enable":true,"InputThresholdLevel":5}
```

*Enable volume threshold event triggering, and set the threshold to the lowest sensitivity, `5`*
