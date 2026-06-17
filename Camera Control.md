# SmartCam Control Endpoints

> [!NOTE]
> Working directory: `/work/www/htdocs_webon/stw-cgi-rest/`

This appears to be the directory where are available control endpoints are handled. Refer to the `Firmware Dumps` section in the wiki.

Each `php` file has multiple submenus you'll need to separetely query in order to GET/PUT configuration.

For example, *`http://192.168.0.243/stw-cgi-rest/image/overlay`* to GET/PUT the configuration for overlaying the camera time and date on the video stream.

---

## Working directory file list:

`eventsources.php` - Controls for motion/audio detection

`image.php` - Image settings (brightness, flip modes, day/night, etc)

`io.php` - Status LED and built-in audio playback

`media.php` - Microphone/Speaker volume

`network.php` - DHCP/Static address, Wi-Fi scanning/change

`ptzconfig.php` - Pan/tilt preset settings, privacy mode

`ptzcontrol.php` - Control pan/tilt movement/presets

`recording.php` - Camera recording settings

`sdcard.php` - ???

`security.php` - Changing password (length less than 15 chars.)

`system.php` - Device information, date/time, factory reset, device reboot, firmware update

`transfer.php` - Email notifications, subscription(???)

---

## Using `cURL`

> [!NOTE]
> This is for POSIX/compliant `cURL`, not the `Invoke-WebRequest` Powershell cmdlet.

`-X PUT` to change settings

`-X GET` to query settings

---

### EXAMPLE: *Set (PUT) target exposure to `40`*

```bash
#!/bin/bash

# Change IP address to your camera's
ADDRESS="192.168.0.79"

DATA='{"Channel":0,"Brightness":40}'

MENU="image"
SUBMENU="imageenhancements"

# Forseeably, the username will only ever be `admin`
USERNAME="admin"
read -sp "Password: " PASSWORD
# Wish it would newline by itself, but whatever
echo

curl -w "\n%{http_code}\n" -X PUT -d $DATA --digest -u $USERNAME:$PASSWORD http://$ADDRESS/stw-cgi-rest/$MENU/$SUBMENU
```

---

### EXAMPLE: *Query (GET) current target exposure*

```bash
#!/bin/bash

# Change IP address to your camera's
ADDRESS="192.168.0.79"

MENU="image"
SUBMENU="imageenhancements"

# Forseeably, the username will only ever be `admin`
USERNAME="admin"
read -sp "Password: " PASSWORD
# Wish it would newline by itself, but whatever
echo

curl -w "\n%{http_code}\n" -X GET --digest -u $USERNAME:$PASSWORD http://$ADDRESS/stw-cgi-rest/$MENU/$SUBMENU
```

---

## Using `python`

### EXAMPLE: *Set (PUT) target exposure to `40`*

```python
import requests
from requests.auth import HTTPDigestAuth
from getpass import getpass

# Change IP address to your camera's
address = "192.168.0.79"

data = {"Channel":0,"Brightness":40}

menu = "image"
submenu = "imageenhancements"

url = "http://" + str(address) + "/stw-cgi-rest/" + str(menu) + "/" + str(submenu)

# Forseeably, the username will only ever be `admin`
username = "admin"
password = str(getpass("Password: "))

commandResponse = requests.put(str(url), auth=HTTPDigestAuth(str(username), str(password)), data=data)
```

---

### EXAMPLE: *Query (GET) current target exposure*

```python
import requests
from requests.auth import HTTPDigestAuth
from getpass import getpass

# Change IP address to your camera's
address = "192.168.0.79"

menu = "image"
submenu = "imageenhancements"

url = "http://" + str(address) + "/stw-cgi-rest/" + str(menu) + "/" + str(submenu)

# Forseeably, the username will only ever be `admin`
username = "admin"
password = str(getpass("Password: "))

commandResponse = requests.get(str(url), auth=HTTPDigestAuth(str(username), str(password)))
print(commandResponse.text)
```
