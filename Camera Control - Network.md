# SmartCam Control Endpoints - Network Settings (network.php)

All submenus only accept `GET`/`PUT` requests. Any other request type returns a `405` error.

## Interface submenu

### `IPv4Type` (DHCP/Static Addressing)

> [!NOTE]
> Static addressing has not yet been checked for functionality, and is not exposed by the Smartcam app.

**Type** `Integer`

`0`: Static IPv4 address assignment

>[!NOTE]
> `IPv4Address`, `IPv4PrefixLength`, and `IPv4Gateway` ***must*** be included in the same `PUT` request.

`1`: Automatically configure IPv4 from DHCP

>[!NOTE]
> `IPv4Address`, `IPv4PrefixLength`, and `IPv4Gateway` ***cannot*** be included in the `PUT` request.

---

### `IPV4Address` (Staticly assigned IPv4 address)

**Type**: `String`

---

### `IPv4Gateway` (IPv4 address for the network's router/gateway)

**Type**: `String`

---

### `IPv4PrefixLength` (Subnet mask in number of bits)

**Type**: `Integer`

**Valid Range**: `1` through `24`

### Example `GET` request - `/stw-cgi-rest/network/interface`

```json
```

*???*

---

### Example `PUT` request - `/stw-cgi-rest/network/interface`

```json
```

*???*

## Wi-Fi submenu

### `Enable` (Enable/Disable internal wireless)

>[!NOTE]
> If your camera does ***not*** have an Ethernet connection, you should not disable Wi-Fi.

**Type**: `Boolean`

`true`: Wi-Fi is enabled

`false`: Wi-Fi is disabled

### `Scan` (Scan for broadcasting Wi-Fi networks)

>[!NOTE]
> This submenu ***only*** accepts `GET` requests.

---

### `Connect` (Connect to a Wi-Fi network)

>[!NOTE]
> This submenu ***only*** accepts `PUT` requests, and requires `SSID`, `SecurityMode`, and if relevant, `Password` to be included in the request.

### `SSID` (Name of Wi-Fi network to connect to)

**Type**: `String`

### `SecurityMode` (Wi-Fi security)

**Type**: `String`

`"None"`: No Wi-Fi security (Open network)

>[!NOTE]
> When using None/Open security, do ***not*** include `Password` in the request.

`"WEP"`: WEP security

`"PSK"`: WPA/WPA2 security

### `Password` submenu (Wi-Fi password)

**Type**: `String`

---

### Example `GET` request - `/stw-cgi-rest/network/wifi/scan/`

```json
```

*???*

### Example `PUT` request - `/stw-cgi-rest/network/wifi`

```json
```

*???*