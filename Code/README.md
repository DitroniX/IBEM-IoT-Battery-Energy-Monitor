<!-- ditronix-code-index -->
## Example index

Read the chosen example’s README, configuration and source header before building or flashing. Match its board or hardware revision, dependencies, upload port and serial settings to your setup.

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


## **Further Information**

Additional information, and other technical details on this project, may be found in the related repository pages.

**Repository Folders**

 - **Code** *(Code examples for Arduino  IDE and PlatformIO)*
 -  **Datasheets and Information** *(Component Datasheets, Schematics, Board Layouts, Photos, Technical Documentation)*
 - **Certification** *(Related Repository Project or Part, Certification Information)*

**Repository Tabs**

 - **Wiki** *(Related Repository Wiki pages and Technical User Information)*
 - **Discussions** *(Related Repository User Discussion Forum)*
 - **Issues** *(Related Repository Technical Issues and Fixes)*

***

We value our Customers, Users of our designs and STEM Communities, all over the World . Should you have any other questions, or feedback to share to others, please feel free to:

* Visit the related [Project](https://github.com/DitroniX?tab=repositories) *plus the related* **Discussions** and **Wiki** Pages.  See tab in each separate repository.
* **Project Community Information** can be found at https://www.hackster.io/DitroniX
* [DitroniX.net Website - Contact Us](https://ditronix.net/contact/)
* **Twitter**: [https://twitter.com/DitroniX](https://twitter.com/DitroniX)
* [Supporting the STEM Projects - BuyMeACoffee](https://www.buymeacoffee.com/DitroniX)
*  **LinkedIN**: [https://www.linkedin.com/in/g8puo/](https://www.linkedin.com/in/g8puo/)

***Dave Williams, Maidstone, UK.***

Electronics Engineer | Software Developer | R&D Support | RF Engineering | Product Certification and Testing | STEM Ambassador

## STEM

**Supporting [STEM Learning](https://www.stem.org.uk/)**

Life is one long exciting learning curve, help others by setting the seed to knowledge.

![DitroniX Supporting STEM](https://hackster.imgix.net/uploads/attachments/1606838/stem_ambassador_-_100_volunteer_badge_edxfxlrfbc1_bjdqharfoe1_xbqi2KUcri.png?auto=compress%2Cformat&w=540&fit=max)
