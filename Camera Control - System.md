# SmartCam Control Endpoints - System Settings (system.php)

All submenus only accept `GET`/`PUT` requests. Any other request type returns a `405` error.

## Device Info submenu

>[!NOTE]
> This submenu ***only*** accepts `GET` requests.

### Example `GET` request - `/stw-cgi-rest/system/deviceinfo`

```json
```

*???*

## Date submenu

### `SyncType`

>[!NOTE]
> NTP is the only option allowed

**Type**: `String`

`"NTP"`: Use the network to sync the camera's internal clock

---

### `DSTEnable` (Daylight Savings Time)

**Type**: `Boolean`

`true`: Daylight Savings Time offset is applied

`false`: Daylight Savings Time offset is not applied

---

### `TimeZoneIndex` (Timezone selection)

>[!NOTE]
> I do not think this index table is correct.

**Type**: `Integer`

**Valid Range**: `0` through `100`

| Timezone | Index Value |
| - | - |
(GMT-11:00) Samoa',9
(GMT-09:00) Alaska',3
(GMT-08:00) Pacific Time (US & Canada)',3
(GMT-08:00) Baja California',4
(GMT-07:00) Chihuahua, La Paz, Mazatlan',4
(GMT-07:00) Mountain Time (US & Canada)',3
(GMT-06:00) Central Time (US & Canada)',3
(GMT-06:00) Guadalajara, Mexico City, Monterrey',4
(GMT-05:00) Eastern Time (US & Canada)',3
(GMT-04:00) Atlantic Time (Canada)',3
(GMT-04:00) Cuiaba',10
(GMT-04:00) Santiago',10
(GMT-04:00) Asuncion',10
(GMT-03:30) Newfoundland',3
(GMT-03:00) Brasilia',10
(GMT-03:00) Greenland',3
(GMT-03:00) Montevideo',10
(GMT-02:00) Mid-Atlantic',3
(GMT-01:00) Azores',3
(GMT) Greenwich Mean Time : Dublin, Edinburgh, Lisbon, London',3
(GMT+01:00) Belgrade, Bratislava, Budapest, Ljubljana, Prague',3
(GMT+01:00) Sarajevo, Skopje, Warsaw, Zagreb',3
(GMT+01:00) Brussels, Copenhagen, Madrid, Paris',3
(GMT+01:00) Amsterdam, Berlin, Bern, Rome, Stockholm, Vienna',3
(GMT+02:00) Minsk',3
(GMT+02:00) Cairo',4
(GMT+02:00) Helsinki, Kyiv, Riga, Sofia, Tallinn, Vilnius',3
(GMT+02:00) Athens, Bucharest, Istanbul',3
(GMT+02:00) Jerusalem',3
(GMT+02:00) Amman',3
(GMT+02:00) Beirut',3
(GMT+02:00) Windhoek',4
(GMT+03:00) Moscow, St. Petersburg, Volgograd',3
(GMT+03:30) Tehran',3
(GMT+04:00) Yerevan',3
(GMT+04:00) Baku',3
(GMT+05:00) Ekaterinburg',3
(GMT+06:00) Dhaka',3
(GMT+06:00) Novosibirsk',3
(GMT+07:00) Krasnoyarsk',3
(GMT+08:00) Irkutsk',3
(GMT+09:00) Yakutsk',3
(GMT+09:30) Adelaide',10
(GMT+10:00) Canberra, Melbourne, Sydney',10
(GMT+10:00) Hobart',10
(GMT+10:00) Vladivostok',3
(GMT+12:00) Fiji',11
(GMT+12:00) Petropavlovsk-Kamchatsky',3
(GMT+12:00) Auckland, Wellington',9

---

### Example `GET` request - `/stw-cgi-rest/system/date`

```json
```

*???*

### Example `PUT` request - `/stw-cgi-rest/system/date`

```json
```

*???*

---

## Factory Reset submenu

### `ExcludeSettings`

> [!NOTE]
> Do not include this in the request and it should reset everything.

**Type**: `String`

`"Network"`: Factory reset the camera, but retain network settings

---

## Example `GET` request - `/stw-cgi-rest/system/factoryreset`

```json
```

*???*

### Example `PUT` request - `/stw-cgi-rest/system/factoryreset`

```json
```

*???*

## Power submenu

>[!NOTE]
> This submenu ***only*** accepts `PUT` requests.

### `Type`

**Type**: `String`

`"Restart"`: Reboot the camera.

### Example `PUT` request - `/stw-cgi-rest/system/power`

```json
```

*???*

## Firmware Update submenu

### `Type`

**Type**: `String`

`"Normal"`: Do a "Normal" firmware update

### Example `GET` request - `/stw-cgi-rest/system/firmwareupdate`

```json
```

*???*

### Example `PUT` request - `/stw-cgi-rest/system/firmwareupdate`

```json
```

*???*