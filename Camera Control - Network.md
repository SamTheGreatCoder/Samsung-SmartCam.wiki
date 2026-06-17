# SmartCam Control Endpoints - Network Settings (network.php)

All submenus only accept `GET`/`PUT` requests, and any other request type returns a `405` error, unless otherwise noted.

## Interface submenu

### `IPv4Type` *(DHCP/Static Addressing)*

> [!WARNING]
> TO FIX: functionality not yet verified.

**Type** `String`

`"Manual"`: Static IPv4 address assignment

> [!NOTE]
> `IPv4Address`, `IPv4PrefixLength`, and `IPv4Gateway` ***must*** be included in the same `PUT` request.

`"DHCP"`: Automatically configure IPv4 from DHCP

> [!NOTE]
> `IPv4Address`, `IPv4PrefixLength`, and `IPv4Gateway` ***cannot*** be included in the `PUT` request.

---

### `IPV4Address` *(Staticly assigned IPv4 address)*

> [!NOTE]
> Do ***not*** include this case when configuring `IPv4Type` to `1`/`DHCP`.

**Type**: `String`

---

### `IPv4Gateway` *(IPv4 address for the network's router/gateway)*

> [!NOTE]
> Do ***not*** include this case when configuring `IPv4Type` to `1`/`DHCP`.

**Type**: `String`

---

### `IPv4PrefixLength` *(Subnet mask in number of bits)*

> [!NOTE]
> Do ***not*** include this case when configuring `IPv4Type` to `1`/`DHCP`.

**Type**: `Integer`

**Valid Range**: `1` through `24` *(Yes, really.)*

---

### Example `GET` request - *`/stw-cgi-rest/network/interface`*

> [!NOTE]
> The broadcast address is not listing corectly.

```json
{"InterfaceName":"Network1","MACAddress":"1A:2B:3C:4D:5E:6F","LinkStatus":"Connected","InterfaceType":"Ethernet","BroadcastAddress":"127.0.0.1","IPv4Type":"DHCP","IPv4Address":"192.168.0.123","IPv4PrefixLength":24,"IPv4Gateway":"192.168.0.1"}
```

*(MAC address replaced for privacy), using the DHCP configuration acquired during factory Wi-Fi setup, on a Class C IP address space.*

---

### Example `PUT` request - *`/stw-cgi-rest/network/interface`*

```json
TODO
```

---

## Wi-Fi submenu

### `Enable` *(Enable/Disable internal wireless)*

> [!WARNING]
> TO FIX: functionality not yet verified.

>[!WARNING]
> You probably should ***not*** disable Wi-Fi.

**Type**: `Boolean`

`0`/`False`: Wi-Fi is disabled

`1`/`True`: Wi-Fi is enabled

---

### `Scan` *(Scan for broadcasting Wi-Fi networks)*

>[!NOTE]
> This submenu ***only*** accepts `GET` requests.

---

### `Connect` *(Connect to a Wi-Fi network)*

>[!NOTE]
> This submenu ***only*** accepts `PUT` requests, and requires `SSID`, `SecurityMode`, and if relevant, `Password` to be included in the request.

---

### `SSID` *(Name of Wi-Fi network to connect to)*

**Type**: `String`

---

### `SecurityMode` *(Wi-Fi security)*

**Type**: `String`

>[!NOTE]
> When using None/Open security, do ***not*** include `Password` in the request.

`"None"`: No Wi-Fi security (Open network)

`"WEP"`: WEP security

`"PSK"`: WPA/WPA2 security

---

### `Password` submenu *(Wi-Fi password)*

**Type**: `String`

---

### Example `GET` request - *`/stw-cgi-rest/network/wifi/scan`*

> [!NOTE]
> SSID have been rewritten generically for privacy, and newlines were manually inserted to improve readability.

```json
[
{"AvailableNetworks.1.SSID":"Wifi1","AvailableNetworks.1.SecurityMode":"PSK","AvailableNetworks.1.SignalStrength":60},
{"AvailableNetworks.2.SSID":"Wifi2","AvailableNetworks.2.SecurityMode":"PSK","AvailableNetworks.2.SignalStrength":56},
{"AvailableNetworks.3.SSID":"Wifi3","AvailableNetworks.3.SecurityMode":"PSK","AvailableNetworks.3.SignalStrength":52},
{"AvailableNetworks.4.SSID":"Wifi4","AvailableNetworks.4.SecurityMode":"PSK","AvailableNetworks.4.SignalStrength":48},
{"AvailableNetworks.5.SSID":"Wifi5","AvailableNetworks.5.SecurityMode":"PSK","AvailableNetworks.5.SignalStrength":90},
{"AvailableNetworks.6.SSID":"Wifi6","AvailableNetworks.6.SecurityMode":"PSK","AvailableNetworks.6.SignalStrength":60},
{"AvailableNetworks.7.SSID":"Wifi7","AvailableNetworks.7.SecurityMode":"PSK","AvailableNetworks.7.SignalStrength":44},
{"AvailableNetworks.8.SSID":"Wifi8","AvailableNetworks.8.SecurityMode":"PSK","AvailableNetworks.8.SignalStrength":48}
]
```

### Example `PUT` request - *`/stw-cgi-rest/network/wifi`*

```json
TODO
```