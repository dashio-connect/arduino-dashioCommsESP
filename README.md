# DashIO

So, what is **DashIO**? It is a quick effortless way to connect your IoT device to your phone, tablet or iPad using the free **Dash IoT** app. It allows easy setup of controls such as Dials, Text Boxes, Charts, Graphs, Notifications..., from your IoT device. You can define the look and layout of the controls on your phone from your IoT device. There are three methods to connect to your phone; Bluetooth Low Energy (BLE), TCP or MQTT.

What is **dash** then? **dash** is an IoT platform based on an MQTT server with extra bits added in to allow you to store data, manage your devices, send notifications, share your devices, and save your **Dash** app setup.

## Discord Community

[![](https://img.shields.io/discord/1313341785430429747?color=5865F2&logo=Discord&style=flat-square)](https://discord.gg/fqvhNV3GQB)

Be a part of the DashIO community by joining our [Discord Server](https://discord.gg/fqvhNV3GQB)

## Documentation

For the **DashIO** ESP32 library documentation: <a href="https://github.com/dashio-connect/arduino-dashioCommsESP">https://github.com/dashio-connect/arduino-dashioCommsESP</a>

For the big picture on **DashIO**, take a look at our website: <a href="https://dashio.io">dashio.io</a>

For all documentation and software guides: <a href="https://dashio.io/documents">dashio.io/documents</a>


## Dash IoT Application

The **Dash** app is free and available for both Apple and Android devices. Use it to create beautiful and powerful user interfaces to your IoT devices.

<img src="https://dashio.io/wp-content/uploads/2020/11/IMG_4154.jpeg" width="200" />

<img src="https://dashio.io/wp-content/uploads/2020/12/IMG_4203.jpeg" width="600" />

## Release Notes

### 1.1.0 (unreleased)

Requires **DashioESP** 1.5.0 and **Dashio** 1.3.0 or later.

- Initial release: an ESP32 as a Dash comms module, handling the BLE, TCP and MQTT connections. Either the sketch on the ESP32 has its own layout and controls (see the DashioCommsKnobDial example), or another board, the master, drives it over a serial connection and sends it the layout.
- The device's layout is identified by its hash (from Dashio 1.3.0), so the Dash app and the **dash** server see a changed layout without the revision being raised, including a new layout sent by the master.
- Passwords are never printed or logged: provisioning and message printing show \*\*\*\* (from DashioESP 1.5.0), and starting WiFi logs the network name only.
- The guide explains the partition scheme: on every ESP32 (original, S3 or C6) the example needs a scheme with more room for the app, for example Minimal SPIFFS.
- Security is always on (from DashioESP 1.5.0): BLE and TCP session security (S1), the WiFi and **dash** passwords kept encrypted, and, with a **dash** MQTT connection, a device certificate for the **dash** server login, with the server's certificate checked. *dashCommsESP.enableS2()* turns on S2: BLE and TCP use a key for the device from the **dash** server, so only Dash apps on the owner's account can connect. With session security on, *setBLEpassKey()* does nothing.
- At S1 the warning recommending S2 names *enableS2()*, Comms' own call.
- The task for the BLE button, the LEDs and their timeouts starts only when something needs it (a BLE button or LED pin, a BLE or LED timeout, or serial mode), so a sketch without them keeps about 4.7 KB more internal RAM: on an ESP32 without PSRAM that RAM is needed for the TLS connection to the **dash** server.
- The guide explains internal RAM: with PSRAM, turn it on and call *dashUsePSRAM()* (DashioESP 1.5.0) first in *setup()*, as the example now does; without PSRAM, use BLE with one of TCP or Dash MQTT, not all three.

- Not yet for the ESP32-C3: the library uses *Serial2* for the master's serial connection, and the C3 has no *Serial2*, so it doesn't build.
