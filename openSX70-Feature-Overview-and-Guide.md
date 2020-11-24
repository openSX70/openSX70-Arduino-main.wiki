# Feature Overview
The openSX70 platform has many features that expand and build upon the original SX-70. The following features are subject to changes, upgrades, and removals.

* Manual control of shutter, up to a 1/2000 at f8 equivalent. 
* Full f8 external flash in manual mode
* Multiple exposures
* Self timer mode
* Bulb mode
* T mode
* PC/2.5mm flash sync
* Light meter option
* ISO selection for no dongle auto mode

# Features by Camera Modes
Camera functionality changes depending on what you have inserted in the flash socket of your SX-70 Camera.

## No Dongle or Flash Inserted
Without anything inserted in the camera, your openSX70 will act like a standard SX-70 with some minor differences depending on how you configured your camera. If the double press option is enabled on a non-sonar board, quickly double pressing the shutter button will start the built-in self timer.

When the shutter button is pressed, the camera will auto expose for whatever ISO was set as default in the settings or whatever ISO was selected via the dongle ISO change feature.

## Flashbar Mode
With a flashbar inserted, the camera will do things the same as in the no dongle mode as far as exposure and double press (if enabled).

OpenSX70 implements flash the same way as the later model sx-70 cameras through the 690 do. With a flashbar inserted, the camera will always fire the flash no matter the scene brightness in order to properly fill out and even the brightness of the scene. The camera will vary the time the shutter is open depending on light level prior to firing the flash.

## Dongle Mode