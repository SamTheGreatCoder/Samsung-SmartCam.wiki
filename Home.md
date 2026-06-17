> [!NOTE]
> This wiki is ***incomplete***, as I continue work towards listed goals. This is a 100% spare-time project so activity may be delayed and infrequent. Help and collaboration is welcome!

Samsung announced the discontinuation of the SmartCam line of products and services on December 31, 2024. Since then, camera models sold under this line are now EOL (End-of-life), in addition to applications ceasing functions.

I still have a collection of these fullly functional cameras actively in use, and I do not plan on discarding working devices.

## Goals

- [ ] Reverse engineer firmware for discovering available control/setting endpoints
- [ ] Allow cameras to be locally controlled, "Network-of-Things" devices without reliance on SmartCam servers.
- [ ] Create a REST API to MQTT bridge for integration with other software (such as smart home controllers like Home Assistant)
- [ ] Explore possibility of modified firwmare for devices, such as enabling factory locked features or restoring removed functionality (like ONVIF PTZ control on the SNH-V6410BN)

## What works?

> [!NOTE]
> Currently, features are tested on SNH-V6410BN/SNH-V6414BN/SNH-V6431BN models. Please share other test results through the issue tracker/discussions.

- Device setup from factory default state - ***TODO: Document***
  - Includes joining Wi-Fi - *(see the "Packet Capture" labeled section in the meantime)*
  - Set `admin` account password after joining the device to Wi-Fi (all device functions become active following this)
- Controlling various settings of the camera - *See "Camera Control" labeled sections of the wiki.*
- Multiple quality streams from the cameras over RTSP - ***(TODO: Document)***
- Two-way audio via RTSP/ONVIF `Profile T` (Tested with [go2rtc](https://github.com/AlexxIT/go2rtc?tab=readme-ov-file#two-way-audio)) - ***(TODO: Document)***

## What may not work?

- Changing features not exposed through the REST API
  - LDC (Lens Distortion Correction)
- Viewing recorded media on the SD Card
  - May only work relayed through SmartCam servers

## What does not work?

- Only time will tell.
