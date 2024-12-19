## Description

This app scan for AP, prompt you to select AP and client and then spam forged deauth frame.

## How it work

Currently it simply scan for AP, then send deauth to boradcast (`ff:ff:ff:ff:ff:ff`) but this is not that much effective as a lot of device ignore broadcast deauth.

## How to use

### Args

* **AP mac**: Scan and select with [select_wifi_menu](https://github.com/Retr0Kr0dy/BeamStalker/blob/main/Firmware/BeamStalker/main/firmware/includes/wifi.cpp#L124)
* **Client mac**: currently locked on `ff:ff:ff:ff:ff:ff`
* **Start attack**