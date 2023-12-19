# HA_VanPiEnabler
the HA_VanPiEnabler is an Home Assistant Addon. It modifies the Raspberry PI config.txt File which contains configurations and settings on Systemboot. This Settings are nessesary for the communication with the PeKaWay Relay Board. (https://pekaway.de/collections/alle-produkte/products/van-pi-relayboard)

So you can run and use Home Assistant directly on the Relay Board and control your smart Van with it.

# HA_VanPi
the HA_VanPi Home Assistant Addon then does the job and integrates a modified Node Red Instance in your Home Assistant. 

Following VanPi provided Node Red Flows are working / will be implemented:
* Temperature Sensors (1-wire)
* Autotherm D2 Heater Control, communication over USB
* all 8 Relays NC, NOC
* PeKaWay smartShunt - communication over serial bus
* Display control - communication over serial bus
* Dimmy Board - via i2C Bus
* other SmartShunts, BT Batteries should be added natively to the Home Assistant System.