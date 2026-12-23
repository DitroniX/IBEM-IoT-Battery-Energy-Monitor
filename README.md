# IBEM ESP32C3 IoT Battery Energy Monitor SDK Board

<!-- ditronix-project-overview -->
IBEM monitors battery-system voltage and bidirectional DC current, with documentation for the ESP32-C3 board and an ESP32-C6 redesign in progress.
<!-- /ditronix-project-overview -->

<!-- ditronix-guide-links -->
## Find a guide

[Project overview](https://docs.ditronix.net/projects/ibem/) · [Code docs](https://docs.ditronix.net/code/IBEM-IoT-Battery-Energy-Monitor/) · [FAQ](https://docs.ditronix.net/projects/ibem/FAQ) · [Board devices](https://docs.ditronix.net/projects/ibem/Board-Devices-and-Functions) · [Board updates](https://docs.ditronix.net/projects/ibem/Updates) · [Discussions](https://github.com/DitroniX/IBEM-IoT-Battery-Energy-Monitor/discussions)
<!-- /ditronix-guide-links -->

<!-- ditronix-project-at-a-glance -->
## Board at a glance

| What it offers | Details |
| --- | --- |
| Documented hardware | ESP32-C3-based battery energy monitor. |
| Sensing | Bidirectional current sensing and ADS1115 measurements. |
| Interfaces | USB-C programming, I²C and external temperature-sensor connections. |
| Power | Battery-derived DC input and USB development power. |
| Development | ESP32-C6, revised current sensing and RS-485 redesign announced; not the existing C3 specification. |
<!-- /ditronix-project-at-a-glance -->

[IBEM logo (PNG)](Datasheets%20and%20Information/IBEM%20Logo.png)

**Supporting STEM Electronic Internet of Things & Home Automation Technology for Smart Energy Monitoring**



IBEM Connections and Overview
![Display-Type-B](https://github.com/DitroniX/IBEM-IoT-Battery-Energy-Monitor/blob/main/Datasheets%20and%20Information/IBEM%20-%20IoT%20Battery%20Energy%20Monitor%20Board%20SDK%20Connections.jpg?raw=true)

IBEM-ESP32C3-SDK v1 2403-101P
![Display-Type-B](https://github.com/DitroniX/IBEM-IoT-Battery-Energy-Monitor/blob/main/Datasheets%20and%20Information/IBEM-ESP32C3-SDK%20v1%202403-101P%20TopBottom.jpg?raw=true)

_IBEM Connection Examples_
![IBEM Expanded Example Connections](https://github.com/DitroniX/IBEM-IoT-Battery-Energy-Monitor/blob/main/Datasheets%20and%20Information/IBEM%20Expanded%20Example%20Connections.png)


Prototype IBEM Proto Initial Power up Initial Commissioning and Testing.
![Display-Type-B](https://github.com/DitroniX/IBEM-IoT-Battery-Energy-Monitor/blob/main/Datasheets%20and%20Information/IBEM-ESP32C3-SDK%20v1%202403-100%20PROTO%20Studs%20Test.jpg?raw=true)

IBEM-ESP32C3-SDK v1 2403-100 PROTO Bring-Up Test 
![Display-Type-B](https://github.com/DitroniX/IBEM-IoT-Battery-Energy-Monitor/blob/main/Datasheets%20and%20Information/IBEM-ESP32C3-SDK%20v1%202403-100%20PROTO%20Bring-Up%20Test.jpg?raw=true)


IBEM-ESP32C3-SDK U.FL Version 3D (New April 2024)
![Display-Type-B](https://github.com/DitroniX/IBEM-IoT-Battery-Energy-Monitor/blob/main/Datasheets%20and%20Information/IBEM-1%20ESP32-C3-1U%20IoT%20Battery%20Energy%20Monitor%203D.jpg?raw=true)

**IBEM Overview**

IBEM is a compact, self-contained, Solar System IoT Battery Energy Monitor, which can accurately measure current flow nominally up to +-100A (+-200A Peak), and voltage up to 80V DC.  This board essentially providing a complete voltage and power monitoring solution for your 48V, 36V, 24V or 12V batteries.

Based on the new Espressif ESP32C3 Mini, which has both Wi-Fi and BT, the IBEM SDK board is provided with onboard bi-directional DC current sensor, via M8 bolt terminals, into a 16-bit ADS1115 four channel ADC.  No external shunts required.

Using the onboard 4.5 to 80V DC-DC SMPS, the board can easily be safely powered directly from the battery source – This also providing continuous monitoring of the battery voltage.

Interface for programming, and development, is thought a standard Type C USB, into the onboard UART and ESP32C3, so making development and use, completely self-contained.

Using the provided I2C interface, an OLED display can be plugged directly into the board, if required, for local monitoring and status information.

Opensource IBEM Firmware is provided on our GitHub, using the standard PlatformIO platform. This monitors Current, Voltage (and Temperature), to derive Power Energy information, which can then be sent to your Home Automation, or cloud service, via provided MQTT or Domoticz, as standard.


**IBEM Specification and Features**

- **Compatible Examples of Battery Types**
  - LI, SLD, FLD, GEL, AGM, LFP, NiCd, NiMH, LiPO, LIFePO4, VRLA.
- **MCU**
  - **Espressif ESP32-C3 Mini** - 2.4GHz Wi-Fi (802.11b/g/n) and Bluetooth 5
    - ESP32-C3-MINI-1-N4 *(PCB Antenna)*
    - ESP32-C3-MINI-1U-N4 *(External Antenna via U. FL cable)*
- **16 Bit ADC (I2C)**
  - ADS1115 (Analog to Digital Converter)
    - DC Current *(Two paralleled channels)*
    - DC Input Voltage Monitoring
    - NTC PCB Ambient Temperature
- **DC Bi-Directional Current Sensor**
  - Cross chip CC6921BSO-100A 
  - 2 Paralleled sensors providing up to +- 100A (peak +- 150A).
  - 2 x M8 Stud Terminations
  - Low Side DC Monitoring for Safety
  - Current Sensor can be configured to be FULLY electrically isolated *(PCB link)*
- **Type C Programming / Debug**
  - Type C USB Connector
  - CH340K USB UART 2Mbps Transceiver
  - Easy programming.  Select ‘ESP32C3 Dev Module’
  - BAUD rate up to 921600 to speed up Flashing
  - Serial Monitoring Debug and Remote Logging
  - Power Can Be Taken from USB 5V (when Flashing).
- **EEPROM (I2C)**
  - AT24C64 64Kbit
  - On-board logging
  - Firmware setup user parameters and configuration
- **High Voltage SMPS DC-DC**
  - Large Input Voltage Range 4.5V to 80V DC
  - SSP9481 step-down switch-mode with a built-in power MOSFET
  - Can be used on 12V, 24V, 36V and 48V Systems.
  - Resettable PCB DC Input Fuse *(100mA continuous, 250mA Trip)*
  - Board can be also powered from USB when programming
  - DC input taken from battery under test (separate positive terminal)
- **On-Board Temperature**
  - NTC Ambient PCB Temperature Sensor
- **External Temperature**
  - Dallas OneWire Interface for External Temperatures
    - *Example Probe Sensor to Battery Cells*
- **DC Moving Coil Meter**
  - PWM Output Interface to External Moving Coil Meter
  - 100uA single full scale, or centre zero
- **RGB LED - Status**
  - Configured to three GPIO’s for easy Firmware control
- **RGB LED – Power**
  - Power, UART TXD and USB Power Indicator
- **I2C OLED Connector**
  - Configurable 3V3 Pin 1 and 2 polarities
  - PCB 4 Pin Header Connector
- **Buttons**
  - Reset
  - User (Program or GP9 Detect)
- **Compact Design and Easy to Use**
  - PCB 53mm x 70mm
  - 4 x M3 mounting holes (one grounded to DC-DC ground)
  - Operating Ambient Temperature -40 to +85 °C
  - Optional Conformal Coating – on request.


## **Purchase**

Check the DitroniX website for IBEM boards, kit options and compatible accessories. Check the eBay store for current listings.

<p align="center"><a href="https://ditronix.net/"><img src="https://raw.githubusercontent.com/DitroniX/DitroniX/main/Files/DitroniX%20Shop.png" alt="DitroniX Shop" width="49%"></a> <a href="https://www.ebay.co.uk/usr/ditronixuk"><img src="https://raw.githubusercontent.com/DitroniX/DitroniX/main/Files/eBay%20Shop.png" alt="DitroniX eBay Store" width="49%"></a></p>

## Updates

- **1 December 2026 · New IBEM revision in design.** The MCU is being upgraded to ESP32-C6, with new current sensing and an RS-485 interface. Design work is in progress.

-   26-09-20 - Design being finalised.  Production targetted for end of October.
-   26-06-30 - Test of updated BOM and electrical improvements.
-   26-05-30 - BOM updates complete.  Design being progressed.
-   26-04-30 - This board is in redesign.

## **Ordering**

- **ESP32-C3-MINI-1-N4** *(PCB Antenna)*

- **ESP32-C3-MINI-1U-N4** *(External Antenna via U. FL)

## Further information

| Project resources | Community and support |
| --- | --- |
| [Code examples](Code/) for firmware and sketches | [Discussions](https://github.com/DitroniX/IBEM-IoT-Battery-Energy-Monitor/discussions) for questions and feedback |
| [Datasheets and information](Datasheets%20and%20Information/) for hardware documentation | [Issues](https://github.com/DitroniX/IBEM-IoT-Battery-Energy-Monitor/issues) for bug reports and fixes |
| [Certification](Certification/) for project and component records | [Contact DitroniX](https://ditronix.net/contact/) |
| [Project wiki](https://github.com/DitroniX/IBEM-IoT-Battery-Energy-Monitor/wiki) for setup and technical guidance | [Other DitroniX projects](https://github.com/DitroniX?tab=repositories) |

[Hackster](https://www.hackster.io/DitroniX) · [X / Twitter](https://twitter.com/DitroniX) · [LinkedIn](https://www.linkedin.com/in/g8puo/) · [Support the STEM projects](https://www.buymeacoffee.com/DitroniX)

**Dave Williams · Maidstone, UK**

Electronics engineer, software developer, R&D support, RF engineering, product certification and testing, and STEM ambassador.

## STEM

**Supporting [STEM Learning](https://www.stem.org.uk/)**

Life is one long exciting learning curve, help others by setting the seed to knowledge.

<p align="center"><a href="https://www.stem.org.uk/"><img src="https://raw.githubusercontent.com/DitroniX/DitroniX/main/Files/STEM%20Learning.png" alt="DitroniX supporting STEM Learning" width="49%"></a> <img src="https://raw.githubusercontent.com/DitroniX/DitroniX/main/Files/STEM%20Ambassadors%20Volunteer.png" alt="STEM Ambassadors Volunteer" width="49%"></p>
