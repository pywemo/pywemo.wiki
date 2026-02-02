This is a list of known products and the pywemo status of each. This list was started in November of 2025 in response to Belkin ending WeMo support. Any entry with N/A is unreported since this table was added. If you have any of these devices and use them with PyWeMo, please let us know in [this issue](https://github.com/pywemo/pywemo/issues/773) so that we can complete this list.

Additionally, it is likely that any model with "N/A" under "PyWeMo Object" could be supported if a user is found with the given device and can help the maintainers with physical testing to get it added.  Please create a new GitHub issue to discuss if you're interested in helping.

This list is mostly from [this Belkin article](https://www.belkin.com/support-article/?articleNum=335419), but it may not be a complete list of all products. SKU's with an asterisk at the end, like F7C029V2*, are not listed in the article.

Note: the SKU unfortunately needs to be looked up on the physical device itself, the device has no API to provide this information.

| SKU's     | Description                             | PyWeMo Object        | PyWeMo Setup Status | Known Working Firmware(s) |
| --------- | --------------------------------------- | -------------------- | ------------------- | ------------------------- |
| F7C031    | Wemo Link                               | Bridge               | Works               | WeMo_WW_2.00.11057.PVT-OWRT-Link
| F7C046    | Wemo Humidifier                         | Humidifier           | N/A                 | N/A
| F7C045    | Wemo CrockPot                           | CrockPot             | N/A                 | N/A
| F7C048    | Wemo Heater B                           | N/A                  | N/A                 | N/A
| F7C049    | Wemo Air Purifier                       | N/A                  | N/A                 | N/A
| F7C047    | Wemo Heater A                           | N/A                  | N/A                 | N/A
| F7C050    | Wemo Coffee Maker (Mr. Coffee)          | CoffeeMaker          | N/A                 | N/A
| F8J007    | Wi-Fi Baby Monitor                      | N/A                  | N/A                 | N/A
| F5Z0489   | Wemo LED Lighting Bundle                | N/A                  | N/A                 | N/A
| F7C028    | Wemo Motion Sensor                      | Motion               | Works               | WeMo_WW_2.00.11851.PVT-OWRT-SNS
| F5Z0340   | Wemo Switch + Motion Sensor             | N/A                  | N/A                 | N/A
| F7C043    | Wemo Maker Module                       | Maker                | Works               | WeMo_WW_2.00.11423.PVT-OWRT-Maker
| F7C061    | Wemo Insight v2                         | Insight (maybe?)     | N/A                 | N/A
| F7C027    | Wemo Switch                             | Switch               | Works               | WeMo_WW_2.00.11851.PVT-OWRT-SNS
| F7C062    | Wemo Light Switch v2                    | LightSwitch (maybe?) | N/A                 | N/A
| F7C029    | Wemo Insight                            | Insight              | Works               | WeMo_WW_2.00.11483.PVT-OWRT-Insight
| F7C029V2* | Wemo Insight V2                         | Insight              | Works               | WeMo_WW_2.00.10062.PVT-OWRT-InsightV2<br>WeMo_WW_2.00.11851.PVT-OWRT-InsightV2
| WLS0403   | Wemo Smart Light Switch 3-Way           | LightSwitchLongPress | Works               | WeMo_WW_2.00.11563.PVT-OWRT-LIGHTV2
| WSP070    | Wemo Mini Smart Plug                    | Switch (maybe?)      | N/A                 | N/A
| WDS060    | Wemo Wi-Fi Smart Light Switch w/ Dimmer | DimmerV2             | Works               | WEMO_WW_2.00.20110904.PVT-RTOS-DimmerV2
| WLS040    | Wemo Smart Light Switch                 | LightSwitchLongPress | Works               | WeMo_WW_2.00.11563.PVT-OWRT-LIGHTV2
| F7C064    | Wemo HomeKit                            | N/A                  | N/A                 | N/A
| F7C059    | Wemo Dimmer Light Switch                | DimmerLongPress      | Works               | WeMo_WW_2.00.11453.PVT-OWRT-Dimmer
| F7C063    | Wemo Mini Plugin Switch                 | Switch               | Works               | WeMo_WW_2.00.11010.PVT-OWRT-SNSV2<br>WeMo_WW_2.00.11452.PVT-OWRT-SNSV2<br>WeMo_WW_2.00.11565.PVT-OWRT-SNSV2
| F7C030    | Wemo Light Switch                       | LightSwitchLongPress | Works               | WeMo_WW_2.00.10062.PVT-OWRT-LS<br>WeMo_WW_2.00.11408.PVT-OWRT-LS<br>WeMo_WW_2.00.11851.PVT-OWRT-LS
| WSP090    | Wemo Outdoor Plug                       | OutdoorPlug          | Works               | WEMO_WW_1.00.20081401.PVT-RTOS-OutdoorV1
| WSP080    | Wemo Mini Smart Plug                    | Switch               | Works               | WEMO_WW_4.00.20101902.PVT-RTOS-SNSV4<br>WEMO_WW_4.00.20111600.PVT-RTOS-SNSV4

Note that the following models are not listed above:
- F7C033 (Wemo Zigbee Bulb, E27) - this is a Zigbee device and thus not directly controllable by pywemo.  It can, however, be connected to a bridge (F7C031) and then indirectly controlled by pywemo.
- F5Z0489 (Wemo LED Lighting Bundle) - this is just a F7C031 and F7C033 packaged together.