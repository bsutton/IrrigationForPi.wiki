Welcome to the Pi-gation wiki! 
==============================

Pi-gation is an irrigation and out door lighting controller for the Raspberry PI.

To use Pi-gation you need a Raspberry PI, one or more relay boards wired up to digital IO pins and some Solinoid valves or lights that you want to control.

# Overview

As Pi-gation is a Progressive Web App which means it can be installed onto your mobile device's home screen (android, with apple support expected in the not too distant future) and launched like an a native app or accessed as a normal web page. 

![UI](https://github.com/bsutton/IrrigationForPi/blob/master/screenshots/Menu.png)


Pi-gation allows you to configure Pins on the Raspberry Pi to control various devices such as Lights and Valves for an irrigation system.

In theory the app can be used to control any device attached to a Pi but it has specific pages that are fashioned around configuring irrigation and lighting systems.

# Configuration

## End Points
To configure your Pi-gation system you start by creating an 'End Point' for each controlled device.

Once you have configured an End Point you can check that it is correctly activating the device by using the 'On/Off' toggle switch on the End Point list page to activate the Raspberry Pi Pin.

### Name
Provide an meaningful name to the End Point so you can easily identify the End Point when configuring Garden Beds or Lights. Often the End Point name and the Garden Bed name are identical and the same goes for lighting.

### Type

End Points represent one of:

* Valve - A Valve controls one irrigation line or as we call it one Garden Bed.
* Master Valve - A Master Valve is optional in an irrigation system. Master Valves are used when you have an 'upstream' valve that must be turned on to allow flow through one or more 'Valves'.
A Master valve is generally used to allow lines down stream of the Master Valve to be run as low pressure lines. Pi-gation can be configured to 'bleed' the pressure of any downstream line when shutting down a Garden Bed. This reduces the chance of having a major leak in any of the downstream lines as only the lines above the master valve need to be able to handle continuous high pressure.
* Light - A Light can turn off one or more lights attached to a single circuit. 

### Pin

Each End Point must be associated with a Raspberry PI GPIO Pin. No two End Points can control the same Pin.

### Activation

Activation describes whether the Raspberry Pin needs to be set High or Low to activate the attached device.
Most commonly used relay boards require this value to be set to Low.

## Garden Beds

Once you have configured an End Point you can then configure a Garden Bed to use the End Point.

### Label
A meaningful name for the Garden Bed.

### Valve
The End Point used to control water flow to the Garden Bed.

### Master Valve
If required you can configure a Master Vale that will be turned on when the Garden Bed begins a watering cycle and turned off at the End of the watering cycle.
If the Master Valve has the setting 'Bleed Line' set then at the end of the watering cycle the Master Valve will be turned off and then 30 seconds later the Bed's Valve will be turned off. This allows the line between the Master Valve and the Valve to be 'de-pressurised'. At the start of a watering cycle the Valve is always turned on 2 seconds before the Master Valve to again ensure that the line between the Master Valve and the Valve is always maintained at a low pressure.

# Operation
To water your garden open the Garden Beds page on the main menu and click the On/Off toggle switch.
Now sit back and watch the water flow.





