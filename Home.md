Welcome to the Pi-gation wiki! 
==============================

Pi-gation is an irrigation and out door lighting controller for the Raspberry PI.

To use Pi-gation you need a Raspberry PI, one or more relay boards wired up to digital IO pins and some Solinoid valves or lights that you want to control.

#Overview
As Pi-gation is a Progressive Web App which means it can be installed onto your mobile device's home screen (android, with apple support expected in the not too distant future) and launched like an a native app or accessed as a normal web page. 
![UI](https://github.com/bsutton/IrrigationForPi/blob/master/screenshots/Menu.png)


Pi-gation allows you to configure Pins on the Raspberry Pi to control various devices such as Lights and Valves for an irrigation system.

In theory the app can be used to control any device attached to a Pi but it has specific pages that are fashioned around configuring irrigation and lighting systems.

#Configuration
To configure your Pi-gation system you start by creating an 'End Point' for each controlled device.
End Points represent one of:
*Valve
*Master Valve
*Light
* Valve - A Valve controls one irrigation line or as we call it one Garden Bed.
* Master Valve - A Master Valve is optional in an irrigation system. Master Valves are used when you have an 'upstream' valve that must be turned on to allow flow through one or more 'Valves.
A Master valve is generally used to allow lines down stream of the Master Valve to be run as low pressure lines. Pi-gation can be configured to 'bleed' the pressure of any downstream line when shutting down a Garden Bed. This reduces the chance of having a major leak in any of the downstream lines as only the lines above the master valve need to be able to handle continuous high pressure.
Light - A Light can turn off one or more lights attached to a single circuit. 


