## Getting started

Open an example from this folder, read its local README and source configuration, select the matching board and port, install the required libraries, and upload using the documented serial settings.

# IBEM ESPHome HA YAML

**ESPHome setup** · Choose the YAML for your board and example. The YAML sets the board to `esp32-c3-devkitm-1`. Fill in any required `!secret` values in your local `secrets.yaml`. Validate the YAML in ESPHome Device Builder before installing it.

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

[Project README](https://github.com/DitroniX/IBEM-IoT-Battery-Energy-Monitor#readme)

## Further information

| Project resources | Community and support |
| --- | --- |
| [Code examples](https://github.com/DitroniX/IBEM-IoT-Battery-Energy-Monitor/tree/main/Code) for firmware and sketches | [Discussions](https://github.com/DitroniX/IBEM-IoT-Battery-Energy-Monitor/discussions) for questions and feedback |
| [Datasheets and information](https://github.com/DitroniX/IBEM-IoT-Battery-Energy-Monitor/tree/main/Datasheets%20and%20Information) for hardware documentation | [Issues](https://github.com/DitroniX/IBEM-IoT-Battery-Energy-Monitor/issues) for bug reports and fixes |
| [Certification](https://github.com/DitroniX/IBEM-IoT-Battery-Energy-Monitor/tree/main/Certification) for project and component records | [Contact DitroniX](https://ditronix.net/pages/contact) |
| [Code documentation](https://ditronix.github.io/code/IBEM-IoT-Battery-Energy-Monitor/) | [Other DitroniX projects](https://github.com/DitroniX?tab=repositories) |

[Hackster](https://www.hackster.io/DitroniX) · [X / Twitter](https://twitter.com/DitroniX) · [LinkedIn](https://www.linkedin.com/in/g8puo/) · [Support the STEM projects](https://www.buymeacoffee.com/DitroniX)

**Dave Williams · Maidstone, UK**

Electronics engineer, software developer, R&D support, RF engineering, product certification and testing, and STEM ambassador.

## STEM

**Supporting [STEM Learning](https://www.stem.org.uk/)**

Life is one long exciting learning curve, help others by setting the seed to knowledge.

<p align="center"><a href="https://www.stem.org.uk/"><img src="https://raw.githubusercontent.com/DitroniX/DitroniX/main/Files/STEM%20Learning.png" alt="DitroniX supporting STEM Learning" width="49%"></a> <img src="https://raw.githubusercontent.com/DitroniX/DitroniX/main/Files/STEM%20Ambassadors%20Volunteer.png" alt="STEM Ambassadors Volunteer" width="49%"></p>
