# SmartCam Control Endpoints - System Settings (system.php)

All submenus only accept `GET`/`PUT` requests, and any other request type returns a `405` error, unless otherwise noted.

## Device Info submenu

>[!NOTE]
> This submenu ***only*** accepts `GET` requests.

### Example `GET` request - `/stw-cgi-rest/system/deviceinfo`

> [!NOTE]
> Newlines were manually inserted to improve readability.

```json
{"Model":"SNH-V6410PN",
"SerialNumber":"xxxxxxxxxxxxxxx",
"FirmwareVersion":"1.18_180413",
"BuildDate":"2018.04.13",
"DeviceType":"NWC","ConnectedMACAddress":"00:16:6C:xx:xx:xx"}
```

## Date submenu

> [!WARNING]
> TO FIX: functionality not yet verified.

### `SyncType`

>[!NOTE]
> While there is code for other options, the REST API only allows setting NTP.

**Type**: `String`

`"NTP"`: Use the network to sync the camera's internal clock

---

### `DSTEnable` *(Daylight Savings Time)*

**Type**: `Boolean`

`0`/`False`: Daylight Savings Time offset is not applied

`1`/`True`: Daylight Savings Time offset is applied

---

### `TimeZoneIndex` *(Timezone selection)*

> [!WARNING]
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

### Example `GET` request - *`/stw-cgi-rest/system/date`*

> [!NOTE]
> Newlines were manually inserted to improve readability.

```json
{"LocalTime":"2020-09-12 04:20:30",
"UTCTime":"2020-09-12 11:20:30",
"SyncType":"NTP",
"DSTEnable":true,
"TimeZoneIndex":4,
"POSIXTimeZone":"STWT8STWST,M3.2.0\/2,M11.1.0\/2:0:0"}
```

### Example `PUT` request - *`/stw-cgi-rest/system/date`*

```json
TODO
```

---

## Factory Reset submenu

> [!WARNING]
> TO FIX: functionality not yet verified.

>[!NOTE]
> This submenu ***only*** accepts `PUT` requests.

### `ExcludeSettings`

> [!NOTE]
> Do not include this case in the request and it should reset everything.

**Type**: `String`

`"Network"`: Factory reset the camera, but retain network settings

---

### Example `PUT` request - `/stw-cgi-rest/system/factoryreset`

```json
TODO
```

## Power submenu

> [!NOTE]
> This submenu ***only*** accepts `PUT` requests.

### `Type`

**Type**: `String`

`"Restart"`: Reboot the camera.

### Example `PUT` request - `/stw-cgi-rest/system/power`

```json
TODO
```

---

## Firmware Update submenu

> [!WARNING]
> TO FIX: functionality not yet verified.

> [!WARNING]
> This feature will not work considering SmartCam servers are no longer accessible. Since requests are made over plain HTTP, rebinding the DNS entry to a  different address should work.

### `Type`

**Type**: `String`

`"Normal"`: Do a "Normal" firmware update

### Example `GET` request - *`/stw-cgi-rest/system/firmwareupdate`*

```json
{"ServerFirmwareVersion":""}
```

*Since the SmartCam servers are no longer resolvable, this will return empty unless the DNS entry is remapped.*

### Example `PUT` request - *`/stw-cgi-rest/system/firmwareupdate`*

```json
{"Type":"Normal"}
```

*Performs a "Normal" firmware update???*

## Storage Information submenu

> [!WARNING]
> TO FIX: functionality not yet verified.

> [!WARNING]
> TO FIX: Not a clue how this works. Might help if I put a microSD card in and let it record some events.

> [!NOTE]
> This submenu ***also*** accepts `DELETE` requests. (It is seems for formatting the microSD card.)

### `Storage`

**Type** `Integer`

`1`: Only allowed integer

---

### `Enable`

> [!NOTE]
> Do not include this case in a `DELETE` request.

**Type:** `Boolean`

`0`/`False`: Do not enable/mount/use the microSD card.

`1`/`True`: Enable/mount and use the microSD card.

---

### Example `GET` request - *`/stw-cgi-rest/system/storageinfo`*

```json
{"UsedSpace":0,"TotalSpace":0,"Storage.1.Type":"SD","Storage.1.UsedSpace":0,"Storage.1.TotalSpace":0,"Storage.1.Enable":true}
```

*Total and used space of `0` because I do not have an SD card in the camera. (It probably looks the same way with an SD card inserted but formatted in a compatible manner.)*

---

### Example `PUT` request - *`/stw-cgi-rest/system/storageinfo`*

```json
TODO
```