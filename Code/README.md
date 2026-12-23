<!-- ditronix-code-index -->
## Example index

\r\n### Getting started\r\n\r\nOpen the selected example folder, review its README and configuration, then select the matching board, libraries, port and serial settings before uploading.\r\n\r\n\r\n### Getting started\r\n\r\nOpen the selected example folder, review its README and configuration, then select the matching board, libraries, port and serial settings before uploading.\r\n\r\nRead the chosen example’s README, configuration and source header before building or flashing. Match its board or hardware revision, dependencies, upload port and serial settings to your setup.

<!-- ditronix-code-introduction -->
Use this folder to explore the code and firmware for **IBEM Battery Energy Monitor**. Choose an example for your hardware, read its README, and check its dependencies and configuration before building or uploading.
<!-- /ditronix-code-introduction -->

<!-- ditronix-guide-links -->
## Find a guide

[Project overview](https://docs.ditronix.net/projects/ibem/) · [FAQ](https://docs.ditronix.net/projects/ibem/FAQ) · [Board devices](https://docs.ditronix.net/projects/ibem/Board-Devices-and-Functions) · [Board updates](https://docs.ditronix.net/projects/ibem/Updates) · [Discussions](https://github.com/DitroniX/IBEM-IoT-Battery-Energy-Monitor/discussions)
<!-- /ditronix-guide-links -->

### Metering and calibration

| Example or folder | What it provides |
| --- | --- |
| [IBEM ESP32C3 SDK ADC Test](IBEM%20ESP32C3%20SDK%20ADC%20Test/) | Read the configured analogue input and inspect the reported values. |
| [IBEM ESP32C3 SDK DC Voltage Test](IBEM%20ESP32C3%20SDK%20DC%20Voltage%20Test/) | Read and report the scaled DC voltage input. |

### Inputs, outputs and I²C peripherals

| Example or folder | What it provides |
| --- | --- |
| [IBEM ESP32C3 SDK OneWire Temperature Sensor Test](IBEM%20ESP32C3%20SDK%20OneWire%20Temperature%20Sensor%20Test/) | Exercise the 1-Wire sensor interface. |
| [IBEM ESP32C3 SDK PWM DC Meter Test](IBEM%20ESP32C3%20SDK%20PWM%20DC%20Meter%20Test/) | Drive the configured PWM output and observe its response. |
| [IBEM ESP32C3 SDK RGB LED Test](IBEM%20ESP32C3%20SDK%20RGB%20LED%20Test/) | Exercise the addressable RGB LED output. |
| [IBEM ESP32C3 SDK USER Button Interrupt Test](IBEM%20ESP32C3%20SDK%20USER%20Button%20Interrupt%20Test/) | Detect button presses using an interrupt. |
| [IBEM ESP32C3 SDK USER Button Test](IBEM%20ESP32C3%20SDK%20USER%20Button%20Test/) | Observe the user-button input and its reported state. |

### Display and storage

| Example or folder | What it provides |
| --- | --- |
| [IBEM ESP32C3 SDK OLED Test](IBEM%20ESP32C3%20SDK%20OLED%20Test/) | Exercise the OLED display and verify the output shown. |

### Integrations and applications

| Example or folder | What it provides |
| --- | --- |
| [Home Assistant](Home%20Assistant/) | Home Assistant and ESPHome configuration or component examples for this board. |

### Firmware and reference

| Example or folder | What it provides |
| --- | --- |
| [IBEM ESP32C3 SDK 1.00 Firmware](IBEM%20ESP32C3%20SDK%201.00%20Firmware/) | Board-specific firmware source and setup files. |
<!-- /ditronix-code-index -->

**IBEM ESP32C3 IoT Battery Energy Monitor SDK**

------------

This folder contains IBEM Example Source Code.

  The purpose of the test code is to cycle through the various main functions of the board, as shown below, as part of board bring up testing.

  PlatformIO code will automaticlaly load required libraries and configure board.   See platformio.ini for information,

  Remember!
  - Set the BOARD to ESP32-C3 DEV MODULE (or similar).
  - You may set the BAUD rate to 921600 to speed up flashing.
  - The SDK does NOT need external power to flash and will take Power from the USB 5V.
  
  This test code is OPEN SOURCE and formatted for easier viewing.  Although is is not intended for real world use, it may be freely used, or modified as needed.
  It is distributed on an "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.

   Compilation Warnings
  Please ignore any compilation warnings as these currently relate to ESP32 v ESP32C3 library shortlfalls.  All should compile fine.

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

<!-- codex-code-tree -->
## Code tree

```text
Code/
├── Home Assistant/
├── IBEM ESP32C3 SDK 1.00 Firmware/
├── IBEM ESP32C3 SDK ADC Test/
├── IBEM ESP32C3 SDK DC Voltage Test/
├── IBEM ESP32C3 SDK OLED Test/
├── IBEM ESP32C3 SDK OneWire Temperature Sensor Test/
├── IBEM ESP32C3 SDK PWM DC Meter Test/
├── IBEM ESP32C3 SDK RGB LED Test/
├── IBEM ESP32C3 SDK USER Button Interrupt Test/
├── IBEM ESP32C3 SDK USER Button Test/
```

This tree lists the firmware and example areas in this repository.
<!-- /codex-code-tree -->


## Firmware tree

```text
Code/
├── Home Assistant/
├── IBEM ESP32C3 SDK 1.00 Firmware/
├── IBEM ESP32C3 SDK ADC Test/
├── IBEM ESP32C3 SDK DC Voltage Test/
├── IBEM ESP32C3 SDK OLED Test/
├── IBEM ESP32C3 SDK OneWire Temperature Sensor Test/
├── IBEM ESP32C3 SDK PWM DC Meter Test/
├── IBEM ESP32C3 SDK RGB LED Test/
├── IBEM ESP32C3 SDK USER Button Interrupt Test/
├── IBEM ESP32C3 SDK USER Button Test/
```

## Reference documents

- [Board devices and functions](https://github.com/DitroniX/IBEM-IoT-Battery-Energy-Monitor/wiki/Board-Devices-and-Functions)
