The openSX70 platform is highly customizable and has many different settings that change the overall functionality. The process of customization can be confusing for new users who have just had an openSX70 board installed, which is why we have made pre-configured builds based on the current PCB versions that exist. These are located in the BUILDS folder in the repository root and contain baseline settings without any experimental features. While the files in the BUILDS folder should be set and forget, you may want to change certain settings in order to get the functionality you want out of your openSX70 board. The aim of this guide is to walk you through the configuration and programming process.

# Setup
The first step in configuring and programming your openSX70 board is to ensure you have the proper software installed. We recommend the [Arduino IDE](https://www.arduino.cc/en/software) to configure and program the board.

Once you have the Arduino IDE installed on your computer, download the repository [here](https://github.com/openSX70/openSX70-Arduino-main/archive/refs/heads/master.zip). Unzip the downloaded file and locate the build you wish to base your configuration on in the BUILDS folder. Run the Arduino IDE and open the opensx70_lib.ino file that is in the build folder you wish to use. Opening the proper opensx70_lib.ino file will also open all of the other required opensx70 files.

# Configuring settings.h
Select the settings.h tab located at the top section of the Arduino IDE. This file contains all of the debug options as well as configurable features that the opensx70 platform offers. The following sections will detail the functionality of each setting alongside the valid values for each.

### Debug
The debug settings are mostly for anyone who wishes to help track down bugs. Using the included FPC cable, FTDI board, and the arduino IDE you can monitor the output logging over the serial port. These options should NOT be on when the camera is in standard operation. Even without the FTDI cable the camera will attempt to write over the serial port. This takes time and will make operation sluggish.

Setting Name | Possible values | Description
------------ | --------------- | -----------
DEBUG | 1 , 0 | Turns debug over serial on or off. Required for following debug options.
SIMPLEDEBUG | 1 , 0 | Gives details of non-physical camera operations
ADVANCEDEBUG | 1 , 0 | Higher level of detail than SIMPLEDEBUG. Used to see dongle selectors.
BASICDEBUG | 1 , 0 | Outputs basic camera functions. Mirror up, Mirror down, Shutter closed, etc.
MXDEBUG | 1 , 0 | Multi exp. Debug
LMDEBUG | 1 , 0 | Light Meter (auto exposure) Debug
LMHELPERDEBUG | 1 , 0 | Light meter debug
ROTARYDEBUG | 1 , 0 | Dongle rotary switch debug
STATEDEBUG | 1 , 0 | Debugs and outputs state machine transitions
FOCUSDEBUG | 1 , 0 | Debugs the autofocus of the sonar cameras
FFDEBUG | 1 , 0 | Debugs the fill flash function

### PCB Options
In the PCB options section there are several settings that either need to be commented out or uncommented depending on the board you have. If you have a TSL237T sensor on your board (edwin and older meroe boards) then uncomment the `#define TSL237T` line and comment out the `#define TCS3200` line. Most boards going forward (Meroe C, Land, Sonar boards) should be TCS3200.

#### Sensor Selection
Setting Name | Possible values | Description
------------ | --------------- | -----------
TCS3200 | 1 , 0 | 1 if the board sensor is the TCS3200
TSL237T | 1 , 0 | 1 if the board sensor is the TSL237T
TSL235R | 1 , 0 | 1 if the board sensor is the TSL235R

#### Board Version
Setting Name | Possible values | Description
------------ | --------------- | -----------
MEROE_PCB | 1 , 0 | 1 if the board is a Meroe PCB
LAND_PCB | 1 , 0 | 1 if the board is a Land PCB
SONAR_PCB | 1 , 0 | 1 if the board is a Sonar PCB
EDWIN_PCB | 1 , 0 | 1 if the board is an Edwin PCB
ALPHA2_PCB | 1 , 0 | 1 if the board is an Alpha 2 PCB
ECM_PCB| 1 , 0 | 1 if the board is an ECM PCB

#### Camera Options
Setting Name | Possible values | Description
------------ | --------------- | -----------
S1Logic | HIGH , LOW | HIGH for Sonar cameras, LOW for cameras without sonar.
ALPHA | 1 , 0 | 1 if Alpha model camera, 0 if Sonar. Sets proper pins for the ATMEGA chip. Must be set either 1 or 0. Do not remove.
SONAR | 1 , 0 | 1 if Sonar model camera, 0 if Alpha. Sets proper pins for the ATMEGA chip. Must be set either 1 or 0. Do not remove.

#### Dongle Options
Setting Name | Possible values | Description
------------ | --------------- | -----------
FLIP_ORDER | 1 , 0 | Old style uDongle. "A600 A100 T B" rather than "T B A600 A100" for the selectors.
ORIGAMI | 1 , 0 | For old style origami dongle. Keep 0.
ORIGAMIV1 | 1 , 0 | For old style origami dongle. Keep 0.
UDONGLE | 1 , 0 | Should work with both new analogworks "origami" dongle as well as standard Udongle. Keep 1.

#### Feature Toggles

Setting Name | Possible values | Description
------------ | --------------- | -----------
DOUBLECLICK | 1 , 0 | Turns the double press for self timer without dongle on or off.
SHUTTERDARKSLIDE | 1 , 0 | Camera waits to eject darkslide until the shutter button is pressed.
APERTURE_PRIORITY | 1 , 0 | Enables SOL2 when taking a picture for experimental aperture priority mode. Needs modified focus wheel.
COUNTER_BLINK | 1 , 0 | Makes dongle LED blink for remaining shots in pack rather than the current selected ISO.
TIMER_MIRROR_UP | 1 , 0 | Flips mirror up at beginning of self timer to reduce mirror shake.
EIGHT_SHOT_PACK | 1 , 0 | Makes all counter-based functions work based on an 8 shot pack rather than 10.
LIGHTMETER_HELPER | 1 , 0 | Enables viewfinder light meter helper.
EJECT_AFTER_DEPRESSING | 1 , 0 | Enables user to hold the shutter button to prevent photo ejection. 

### ISO Values
Setting Name | Possible values | Description
------------ | --------------- | -----------
ISO_SX70 | INT | SX70 ISO value. This is only used for comparisons. THIS IS NOT THE MAGIC NUMBER.
ISO_600 | INT | 600 ISO value. This is only used for comparisons. THIS IS NOT THE MAGIC NUMBER.
DEFAULT_ISO | ISO_SX70 , ISO_600 | Sets the default ISO. This gets overwritten when using the dongle ISO save feature.

### Magic Numbers
The "magic numbers" dictate when the shutter will close based on the lighting the sensor detects. If you are having exposure issues on one or both of the ISO options, changing these numbers can help you get a better exposure on your specific camera. Higher numbers are less sensitive (the shutter will stay open longer) and smaller numbers are more sensitive (the shutter will close sooner). Only change the magic numbers for the sensor you have selected in the previous sections. Changing the others will have no affect on your exposure.

The current default magic number values per sensor are as follows:

SENSOR | A100 | A600
------ | ---- | ----
TCS3200 | 400 | 150
TSL237T | 950 | 420
TSL235R | 485 | 225

Setting Name | Possible values | Description
------------ | --------------- | -----------
A100 | INT | Can be any number higher than 0. Take photos and adjust this to your preference.
A600 | INT | Can be any number higher than 0. Take photos and adjust this to your preference.

### Shutter Settings
Currently only one setting in this section. SELECTOR_LIMIT_VARIANCE dictates what manual selectors will have a variable shutter timing. The reason for the variance is due to the design of the sx-70's shutter. We recommend to NOT change this setting from the default.

Setting Name | Possible values | Description
------------ | --------------- | -----------
SELECTOR_LIMIT_VARIANCE | 0 - 11 | Default set to 6. 

### Meter Settings
These manage how the in-viewfinder metering and PCB LED funtion.

Setting Name | Possible values | Description
------------ | --------------- | -----------
METER_INTERVAL | INT | This is the interval (in milliseconds) where the meter will sample the current light. Higher values take longer samples.
METER_AUTO_WARNING | INT | If the predicted exposure time is over this value (in milliseconds), the LED will light up red. Only for auto modes.
METER_PREDICTION_OFFSET | INT | The offset in MS for the prediction function. Default is 20ms.
METER_SLOPE_HANDICAP | INT | Unused. Leave at 0.

### Multiple Exposure Settings

Setting Name | Possible values | Description
------------ | --------------- | -----------
MULTIPLE_EXPOSURES_TIMEOUT_ENABLED | 1 , 0 | When enabled the MEXP mode will finish after a timeout to protect the shutter solenoid.
MULTIPLE_EXPOSURES_TIMEOUT | INT | Time in MS before timeout occurs.


# Programming the openSX70 board
Now that you have edited and saved your configurations, it is time to upload the new code to your openSX70 board. This guide assumes you have a board with a bootloader already flashed to your ATMEGA chip. If you soldered this board yourself you will first need to flash a bootloader to the board via the ICSP headers on your openSX70 board. Consult that guide if this is the case.

1. Plug the FPC connector into the openSX70 PCB and the FTDI converter. 
1. Ensure the FTDI converter is set properly. If the board is installed in a camera set it to SX-70 and insert a battery in the camera, if it is outside set it to USB.
1. Plug the FTDI converter into your computer with a micro USB cable.
1. In the Arduino IDE in the toolbar, go to `tools > board > Arduino AVR Boards` and select `Arduino pro or pro mini`.
1. Go back to the toolbar and go to `tools > processor` and select `ATMEGA328P (3.3v 8 MHz)`
1. Go to the toolbar once again and go to `tools > port` and select the port your FTDI connector was assigned. If you don't know the port, unplug it and see which one goes away.
1. Press the right arrow button in the top left of the Arduino IDE to upload the code to the board. The FTDI converter should flash a ton as it uploads the code.