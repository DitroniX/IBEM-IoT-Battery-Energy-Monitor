# IBEM ESPHome HA YAML

<!-- ditronix-code-index -->
## Example index

Read the selected example’s configuration and any companion setup notes before validating or installing it. Check board pins, calibration, network settings and your own credentials before flashing.

### Files in this folder

- [ibem-battery-monitor.yaml](ibem-battery-monitor.yaml)
- [ibem-test.yaml](ibem-test.yaml)
<!-- /ditronix-code-index -->

A simple integration script for use with the IBEM and HA / ESPHome

IBEM Examples in Home Assistant using ESPHome
![IBEM](https://github.com/DitroniX/IBEM-IoT-Battery-Energy-Monitor/blob/main/Datasheets%20and%20Information/ESPHome%20Dash%20IBEM%20Example.png?raw=true)

![IBEM](https://github.com/DitroniX/IBEM-IoT-Battery-Energy-Monitor/blob/main/Datasheets%20and%20Information/IBEM%20Home%20Assistant%20ESPHome%20OLED.jpg?raw=true)

# Options
There is a substitution option to display the Raw voltage levevls coming form the A to D
ShowRAWADVals: True / False

# Dependencies
Requires the Arial.ttf file or other font for display routines

Example information of uploading fonts.  The filename is case-sensitive.
https://quinled.info/esphome-font-upload/ 

NB.In IBEM, the font(s) are stored in /homeassistant/esphome/fonts
