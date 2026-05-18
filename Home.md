> [!NOTE]
> Current documentation in the repository is currently being migrated. This wiki is **INCOMPLETE**.

Samsung announced the discontinuation of the SmartCam line of products and services on December 31, 2024. Since then, camera models sold under this line are now EOL (End-of-life), in addition to applications ceasing functions.

I still have a collection of these fullly functional cameras actively in use, and I do not plan on discarding working devices.

## Goals (in no particular order)

- [ ] Document past, present, and future work regarding these devices
- [ ] Allow cameras to be locally controlled, "Network-of-Things" devices, at without access to SmartCam servers.
- [ ] Reverse engineer firmware for discovering available control/setting endpoints
- [ ] Create a REST API to MQTT bridge for integration with other software (such as smart home controllers such as Home Assistant)
- [ ] Explore possibility of modified firwmare for devices, (such as restoring locked out functionality like ONVIF PTZ control on the SNH-V6410BN)

> [!WARNING]
> Everything is still in a very early state, still currently documenting found API controls. (See 'Camera Control')

## What works?

> [!NOTE]
> So far, these features have been tested on SNH-V6410BN/SNH-V6414BN/SNH-V6431BN models. Please share any other test results through the issue tracker.

- Connecting the device to Wi-Fi from a factory default state (WPA2 security with DHCP is the only tested method right now. None/WEP should work like normal, additionally, static IP address assignment may be possible.) **(TODO: Document)**
- Setting the `admin` user account password after successfully joining the camera to Wi-Fi. (RTSP server and streams become active after this) **(TODO: Document)**
- Controlling settings of the camera (this includes Pan/Tilt on included models) **(TODO: Document/Build list)**
- Multiple quality streams from the cameras over RTSP **(TODO: Document)**
- Two-way audio through RTSP/ONVIF Profile T (Tested with [go2rtc](https://github.com/AlexxIT/go2rtc?tab=readme-ov-file#two-way-audio) **(TODO: Document/Instruct)**

## What may not work?

- Controlling SD card recording
- Viewing recorded media on the SD Card (partially dependent on controlling SD card recording. Additionally may also be a feature that only works relayed through SmartCam servers. I did find a couple REST API endpoints relating to browsing through media on the SD Card, but if you cannot enable recording then it is ultimately useless)

## What does not work?

- Only time will tell.
