# Zigbee2MQTT Zigbee Device Support

Ongoing discussion here: https://github.com/Koenkk/zigbee2mqtt/issues/52

## Supported Devices

| Device| Description | Firmware | Example |
| --- | --- | --- | --- |
| **CC2531** | (_Default Option in getting started wiki_). USB connected Zigbee sniffer based on CC2531 with PCB antenna and no RF frontend. A very cheap option but has limited range | [Firmware](https://github.com/Koenkk/zigbee2mqtt/tree/master/firmware) | ![CC2531](https://ae01.alicdn.com/kf/HTB1Httue3vD8KJjSsplq6yIEFXaJ/Wireless-Zigbee-CC2531-Sniffer-Bare-Board-Packet-Protocol-Analyzer-Module-USB-Interface-Dongle-Capture-Packet.jpg_640x640.jpg) |
| **CC2530** | Serial connected Zigbee sniffer based on CC2530 with either PCB antenna OR external antenna, and no RF frontend. A very cheap option with potentially increased range with external antenna. More difficult to connect unless paired with serial-USB | [Firmware](https://github.com/kirovilya/files/blob/master/CC2530ZNP-Pro-Secure_LinkKeyJoin.hex) | ![CC2530](https://makerfabs.com/image/cache/makerfabs/CC2530%20Zigbee%20Module/CC2530%20Zigbee%20Module-1000x750.jpg) |
| **CC2530 + CC2591** | Serial connected Zigbee sniffer based on CC2530 with CC2591 RF frontend and external antenna. A more expensive option with increased range and higher sensitivity. More difficult to connect unless paired with serial-USB |  [Firmware](https://github.com/kirovilya/files/blob/master/CC2530ZNP-Test_for_CC2591.hex) |![CC2530 + CC2591](http://img.dxcdn.com/productimages/sku_429601_4.jpg)|
| **CC2530 with RFX2401** | Serial connected Zigbee sniffer based on CC2530 with RFX2401 RF frontend and external antenna. A more expensive option with increased range and higher sensitivity. More difficult to connect unless paired with serial-USB | [Firmware](https://github.com/kirovilya/files/blob/master/CC2530ZNP-Test_for_CC2591.hex) | Image |

## Unsupported Devices
* **CC2531 with any RF front end (CC2591 or RFX2401)**