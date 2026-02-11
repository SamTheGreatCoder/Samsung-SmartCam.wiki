At the time of writing, wireless packet capture only proved useful, to reverse engineer the inital setup process in SmartCam app for sending the Wi-Fi credentials to the camera. It appears once the camera is connected to the internet, both being to communicate through the Smartcam servers, using encrypted XMPP. At the moment I have been unsuccessful in trying to decrypt the XMPP TLS traffic.

## TL:DR Version

> [!NOTE] 
> This was performed with an SNH-V6414BN. Steps are identical for other cameras currently marked as tested.

SmartCam devices use WPA with TKIP for the setup wireless network. The PSK password is `smartcam`. The wireless driver seems to only allow one station to associate at a time. Once connected to the camera's setup Wi-Fi network, the app sends out an HTTP `GET` request to `http://192.168.123.1/information`. The camera responds with the model and serial number in XML format.

> [!NOTE]
> Due to discontinuation of services, I did not find out if the inital `GET` request to `http://192.168.123.1/information` is hardcoded or based on the default gateway address from DHCP.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<Information>
    <modelID>SNH-V6414BN</modelID>
    <SerialNumber>SerialNumber</SerialNumber>
</Information>
```

My assumption here is that the app checks the `modelID` value to see if it is eligible to be setup. (such as older models discontinued early)

Following that, the SmartCam sends out another HTTP `GET` request to `http://192.168.123.1/device/network/aplist`. This appears to hang for a moment as the camera performs a scan of nearby access points, before returning another XML formatted response.

***TODO: What does WEP and None look like in the security field?***

```xml
<?xml version="1.0" encoding="UTF-8"?>
<Network>
    <aplist>
        <id>1</id>
        <ssid>Network1</ssid>
        <rssi>100</rssi>
        <security>WPA</security>
    </aplist>
    <aplist>
        <id>2</id>
        <ssid>Network2</ssid>
        <rssi>100</rssi>
        <security>WPA</security>
    </aplist>
    <aplist>
        <id>3</id>
        <ssid>Network3</ssid>
        <rssi>82</rssi>
        <security>WPA</security>
    </aplist>
</Network>
```

At this stage in the SmartCam app, the user is prompted to choose the Wi-Fi network they want to connect the camera to, and to enter the encryption password for it. Once the user confirms to connect, the mobile device sends an XML formatted, HTTP `PUT` request to `http://192.168.123.1/device/network`, with the wireless credentials.

> [!WARNING]
> This is sent in plain text, and over a WPA/TKIP connection with a common shared password, technically exposing your Wi-Fi credentials to anyone that could be snooping.

***TODO: What does WEP and None look like in the security field? If `fromDHCP` is set to false, is it possible to send a static IP configuration?***

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<Network>
    <selectedNetwork>Wireless</selectedNetwork>
    <wireless>
        <fromDHCP>True</fromDHCP>
        <ssid>MyWifiName</ssid>
        <password>MyWifiPassword</password>
        <security>WPA</security>
    </wireless>
</Network>
```

Once the camera begins connecting to Wi-Fi, the SmartCam app switches to XMPP through SmartCam servers, waiting for the camera to register itself. The useful part of wireless packet capture ends here. The next part of setup in the app for the camera's admin password is not done locally.

## Wireshark (and airmon-ng)

> [!NOTE]
> This is not an in-depth tutorial about how to use airmon-ng, Wireshark, or perform packet capturing. If you wish to recreate or build upon these results, you should be familar with concepts demonstrated here.

**Test system:** Microsoft Surface Pro 8, Intel AX201 (CNVio), running Manjaro, linux-surface kernel ```6.12.7-arch1-1-surface```, `iw` version `6.9`

### Capturing wireless packets using airmon-ng

You will need a wireless NIC and driver in your packet capture system, capable of both at minimum 802.11b and operating in monitor mode. Most mainline kernel drivers seem to support monitor mode, such as ```ath9k/ath10k/ath11k```, ```iwlwifi```, and ```mt76```. Broadcom capabilites seem to depend on the driver, while NDISWrapper may not be usable for this.

```bash
iw list
```

In the output list, look in the `Supported interface modes:` section, below the `Supported Ciphers:` and `Available/Configured Antennas:` section. Specifically, look for a mention of `monitor` being a supported mode.

```bash
* monitor
```

Now the wireless NIC can be put into monitor mode. **Replace `wlp0s20f3` with the name of your wireless interface from something like `ip a`.**

```bash
airmon-ng start wlp0s20f3
```

When I performed this, the wireless interface was renamed to `wlp0s20f3mon`. You will need this updated interface name to actually start the capture with `airodump-ng` and to stop monitor mode when you're finished capturing packets.

To actually begin packet capturing, you will need to find the broadcast SSID of the camera, the wireless channel it is being broadcast on, the name of wireless monitor interface, and a place to store the captured wireless packets.

> [!NOTE]
> 1. The MAC address printed on the camera will not be the same mac address used for the setup access point network. Eg. (00:16:6C:xx:xx:xx) became (02:16:6C:xx:xx:xx).
> 2. In my tests, the camera uses channel 1 of the 2.4Ghz spectrum.
> 3. A short term packet capture should not require a significant amount of storage, though longer capture sessions can extend into multiple hundreds of megabytes.
> 4. Keep the camera, your setup device, packet capture device, and access point nearby (ideally in the same room). The SmartCam app tends to be sensitive about weak(er) wireless signals.

```bash
airodump-ng --bssid 02:16:6C:xx:xx:xx --channel 1 wlp0s20f3mon -w SNH-V6414BN_setup
```

Replace `02:16:6C:xx:xx:xx` with the BSSID of your camera, `wlp0s20f3mon` with the monitor interface of your wireless card, and `1` with the actual channel your camera is operating on.

> [!NOTE]
> You can also initiate a capture using the MAC address of the device you're using to connect and setup the camera. Newer devices use MAC address randomization based on SSID and/or time. Disable that feature before choosing to capture packets this way.
> `airodump-ng --bssid 7C:10:C9:xx:xx:xx --channel 1 wlp0s20f3mon -w airodump.ng`

```
CH  1 ][ Elapsed: 1 hour 51 mins ][ 2024-12-31 02:38 ][ WPA handshake: 02:16:6C:xx:xx:xx

 BSSID              PWR RXQ  Beacons    #Data, #/s  CH   MB   ENC CIPHER  AUTH ESSID

 02:16:6C:xx:xx:xx  -34 100    58123   192490    0   1   54e. WPA  TKIP   PSK  PGZNG1                       

 BSSID              STATION            PWR   Rate    Lost    Frames  Notes  Probes

 02:16:6C:xx:xx:xx  7C:10:C9:xx:xx:xx  -49   54e-36e     0    21946                                         
 02:16:6C:xx:xx:xx  44:78:3E:xx:xx:xx  -44   54e- 6e     0   175468  EAPOL  PGZNG1
```

Once the camera starts connecting to Wi-Fi, app communication switches to the SmartCam servers over encrypted XMPP. The only immediately useful part of setup to packet capture is connecting the camera to Wi-Fi.

### Analyzing capture in Wireshark

1. Open the file created by `airodump` in Wireshark.
2. Secondary(/right) click the first 802.11 frame shown in the list (none of the properties about the packet apply here)
3. Choose `Protocol preferences` > `IEEE 802.11 Wireless LAN` > `Decryption Keys`.
4. Add a new `wpa-pwd` key `smartcam` (matching the password for the SmartCam setup Wi-Fi network)
5. Repeat step 3, but ensure that `Enable decryption` is checked, above the `Decryption Keys` option.
6. Filter the Wireshark results with `http`
7. Done.

![Wireshark Filtered Results](PacketCaptureAssets/Wireshark_Filtered_Results.png)

The inital Wi-Fi setup process is a 6-step procedure:

1. Setup device sends a `GET` request for `/information`.

2. Camera responds with model and serial number.

![Information Query Response](PacketCaptureAssets/Information_Query_Response.png)

3. Setup device sends a `GET` request for the camera's list of detected access points (`/device/network/aplist`).

4. Camera scans for nearby access points, then responds with XML-formatted list.

![AP List Response](PacketCaptureAssets/AP_List_Response.png)

5. Setup device sends a `PUT` request with the user-specified Wi-Fi credentials.

![Network Config PUT](PacketCaptureAssets/Network_Config_PUT.png)

6. Camera (hopefully) responds with `200` and switches to station mode.
