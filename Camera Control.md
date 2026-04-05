# SmartCam Control Endpoints

> [!NOTE]
> (Seemingly) working directory: `/work/www/htdocs_webon/stw-cgi-rest/`

This appears to be the directory where are all of the available control endpoints are documented. You can look for yourself under the extracted firmwre dump in the `Firmware Dumps` folder in the repository.

Each `php` file has multiple submenus you'll need to separetely query in order to GET/PUT configuration.

Eg. `http://192.168.0.243/stw-cgi-rest/image/overlay` to GET/PUT the configuration for overlaying the camera time and date on the video stream.

The list of files in the working directory are as shows:

`eventsources.php` - Controls for motion/audio detection

`image.php` - Image settings (brightness, flip modes, day/night, etc)

`io.php` - Status LED and built-in audio playback

`media.php` - Microphone/Speaker volume

`network.php` - DHCP/Static address, Wi-Fi scanning/change

`security.php` - Changing password (length less than 15 chars.)

`system.php` - Device information, date/time, factory reset, device reboot, firmware update

`transfer.php` - Email notifications, subscription(???)

## Using `cURL`

> [!NOTE]
> This is for POSIX/compliant `cURL`, not the `Invoke-WebRequest` Powershell cmdlet.

`-X PUT` to change settings

`-X GET` to query settings

### *EXAMPLE:* Set (PUT) target exposure to `60`

```bash
#!/bin/bash

# Change IP address to your camera's
ADDRESS="192.168.0.79"

DATA='{"Channel":"0","Brightness":"40"}'

MENU="image"
SUBMENU="imageenhancements"

# Forseeably, the username will only ever be `admin`
USERNAME="admin"
read -sp "Password: " PASSWORD
# Wish it would newline by itself, but whatever
echo

curl -w "\n%{http_code}\n" -X PUT -d $DATA --digest -u $USERNAME:$PASSWORD http://$ADDRESS/stw-cgi-rest/$MENU/$SUBMENU
```

### *EXAMPLE:* Query (GET) current target exposure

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

## Using `python`

### *EXAMPLE:* Set (PUT) target exposure to `60`

```python
import requests
from requests.auth import HTTPDigestAuth
from getpass import getpass

# Change IP address to your camera's
address = "192.168.0.79"

data = {"Channel":"0","Brightness":"40"}

menu = "image"
submenu = "imageenhancements"

url = "http://" + str(address) + "/stw-cgi-rest/" + str(menu) + "/" + str(submenu)

# Forseeably, the username will only ever be `admin`
username = "admin"
password = str(getpass("Password: "))

commandResponse = requests.put(str(url), auth=HTTPDigestAuth(str(username), str(password)), data=data)
```

### *EXAMPLE:* Query (GET) current target exposure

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

## Using `Powershell`

`TODO` - just use Python/POSIX cURL in the meantime.