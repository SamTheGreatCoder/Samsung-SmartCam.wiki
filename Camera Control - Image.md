# SmartCam Control Endpoints - Image Settings (image.php)

All submenus only accept `GET`/`PUT` requests, unless otherwise noted. Any other request returns a 405 error.

Each camera has only 1 "channel" (image sensor), and the count starts from 0. Setting `Channel` for any `PUT` request is **required** and **must** be set to `0`, otherwise it returns a 400 error.

## Camera submenu

### `CompensationMode` (Wide Dynamic Range)

**Type:** `String`/`Integer`

`"WDR"`: WDR on

`"Off"`/`0`: WDR off

---

### `DayNightMode` (Night Vision)

**Type:** `String`

`"Auto"`: Switch between color and B/W with IR night vision

`"Color"`: Color only, no IR night vision

---

### Example `GET` request - `/stw-cgi-rest/image/camera`

```json
{"Channel.0.CompensationMode":"Off","Channel.0.DayNightMode":"Auto"}
```

*WDR is set to `Off` and night vision is set to `Auto`.*

---

### Example `PUT` request - `/stw-cgi-rest/image/camera`

```json
{"Channel":"0","CompensationMode":"WDR","DayNightMode":"Color"}
```

*Enable WDR, and disable IR night vision.*

## Image Enhancements submenu

### `Brightness` (Relative Exposure Target)

**Type:** `Integer`/`String`

**Valid Range:** From `1` to `100`

---

### Example `GET` request - `/stw-cgi-rest/image/imageenhancements`

```json
{"Channel.0.Brightness":60}
```

*Exposure is set to `60`%.*

---

### Example `PUT` request - `/stw-cgi-rest/image/imageenhancements`

```json
{"Channel":"0","Brightness":"72"}
```

*Set the exposure to `72`%.*

## `flip` submenu

### `HorizontalFlipEnable` (Mirror camera view horizontally)

**Type:** `Boolean`

`false`: Normal display (no flip)

`true`: Horizontally mirrored camera display (such as when viewing a mirror's reflection)

---

### `VerticalFlipEnable` (Mirror camera view vertically)

**Type:** `Boolean`

`false`: Normal display (no flip)

`true`: Vertically mirrored camera display (such as when mounted upside down)

### Example `GET` request - `/stw-cgi-rest/image/flip`

```json
{"Channel.0.HorizontalFlipEnable":false,"Channel.0.VerticalFlipEnable":false}
```

*Horizontal (mirror) flip is disabled, and vertical (upside down) flip is disabled.*

---

### Example `PUT` request - `/stw-cgi-rest/image/flip`

```json
{"Channel":"0","HorizontalFlipEnable":true,"VerticalFlipEnable":false}
```

*Flips the image horizontally (mirror), and orients the view right side up. (Such as viewing through the reflection of a mirror)*

## `overlay` submenu

### `TimeEnable` (Watermark camera feed with timestamp)

**Type:** `Boolean`

`false`: Timestamps are not "burned-in" to camera feeds.

`true`: Timestamps are "burned-in" to camera feeds.

### Example `GET` request - `/stw-cgi-rest/image/overlay` 

```json
{"Channel.0.TimeEnable":true}
```

*Date and time will be overlayed in all video streams.*

---

### Example `PUT` request - `/stw-cgi-rest/image/overlay`

```json
{"Channel":"0","TimeEnable":false}
```

*Date and time will not be overlayed in all video streams.*


## Extra information

Line 30 is commented out in the php file, giving the option to force a B/W infared night vision mode:

```php
$DayNightMode = array(
  0 => 'Color',
//  1 => 'BW',
  2 => 'Auto'
 );

$CompensationMode = array(
  0 => "Off",
  3 => "WDR"
 );
```

Line 70 through 95 shows the shutter speed depending on the `CompensationMode` set. Default shutter speed range is 1/5 of a second up to 1/12000. Enabling WDR changes the range to 1/5 up to 1/240 of a second. It is not clear what each `ShutterSpeed` value means in regards to real shutter speed.

```php
case 'CompensationMode':
    {
        $newValue = array_search($value, $CompensationMode);
            if ($newValue === FALSE)
            {
                header("HTTP/1.1 400 Bad Request");
                return;
            }

            if ($newValue == 3) // WDR
            {
                $imgSet['ImageSetting']->imageExposure->dataInfo['LongShutterSpeed']['value'] = 4; //MinShutter = 1/5
                $imgSet['ImageSetting']->imageExposure->dataInfo['ShortShutterSpeed']['value'] = 16; //MaxShutter = 1/240
            }
            else
            {
                if ($imgSet['ImageSetting']->imageBackLight->dataInfo['Mode']['value'] == 3)
                {
                    $imgSet['ImageSetting']->imageExposure->dataInfo['LongShutterSpeed']['value'] = 4; //MinShutter = 1/5
                    $imgSet['ImageSetting']->imageExposure->dataInfo['ShortShutterSpeed']['value'] = 29; //MaxShutter = 1/12000
                }
            }

        $imgSet['ImageSetting']->imageBackLight->dataInfo['Mode']['value'] = $newValue;
    }
    break;
```
