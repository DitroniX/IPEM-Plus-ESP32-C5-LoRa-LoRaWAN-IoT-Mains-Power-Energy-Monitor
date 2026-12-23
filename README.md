# IPEM Plus - ESP32-C5 | ATM90E36 | WiFi 2.4/5GHz | Zigbee | LoRa | IoT Mains Power Energy Monitor

<!-- ditronix-project-overview -->
IPEM Plus combines ESP32-C5 processing and ATM90E36 metering with wireless, LoRa and RS-485 connectivity for mains energy-monitoring projects.
<!-- /ditronix-project-overview -->

<!-- ditronix-guide-links -->
## Find a guide

[Getting started](https://docs.ditronix.net/projects/ipem-plus/ABC-of-Set-Up-and-Configuration) · [Jumper settings](https://docs.ditronix.net/projects/ipem-plus/Jumper-Configurations) · [Board devices](https://docs.ditronix.net/projects/ipem-plus/Board-Devices-and-Functions) · [Schematics](https://docs.ditronix.net/projects/ipem-plus/Schematic-Diagrams) · [Board updates](https://docs.ditronix.net/projects/ipem-plus/Updates) · [Discussions](https://github.com/DitroniX/IPEM-Plus-ESP32-C5-LoRa-LoRaWAN-IoT-Mains-Power-Energy-Monitor/discussions)
<!-- /ditronix-guide-links -->

<!-- ditronix-project-at-a-glance -->
## Board at a glance

| What it offers | Details |
| --- | --- |
| Metering | ATM90E36 for single-phase, split-phase and three-phase monitoring. |
| Sensors | CT clamp or Rogowski current inputs. |
| Connectivity | ESP32-C5 wireless networking, LoRa and RS-485. |
| Peripherals | ADC inputs, real-time clock and display expansion ports. |
| Development | Firmware examples and installation-specific jumper settings. |
<!-- /ditronix-project-at-a-glance -->

## Reference documents

- [ATM90E36 register reference](https://ditronix.github.io/projects/ipem-plus/ATM90E36-Registers)

[CT Clamps](https://github.com/DitroniX/IPEM-Plus-ESP32-C5-LoRa-LoRaWAN-IoT-Mains-Power-Energy-Monitor/wiki/AC-Current-and-Power---CT-Clamps) · [Rogowski Coils](https://github.com/DitroniX/IPEM-Plus-ESP32-C5-LoRa-LoRaWAN-IoT-Mains-Power-Energy-Monitor/wiki/AC-Current-and-Power---Rogowski-Coils) · [ATM90E36A firmware example values](https://github.com/DitroniX/IPEM-Plus-ESP32-C5-LoRa-LoRaWAN-IoT-Mains-Power-Energy-Monitor/wiki/ATM90E36A-firmware-example-values)

**Supporting STEM Electronic Internet of Things & Home Automation Technology for Smart Energy Monitoring**



![IPEM Plus Preview](https://github.com/DitroniX/IPEM-Plus-ESP32-C5-LoRa-LoRaWAN-IoT-Mains-Power-Energy-Monitor/blob/main/Images/IPEM%20Plus%20-%20Overview.png)

## Welcome to IPEM Plus

The new **IPEM Plus** STEM board has been launched, with availability in early June.

**IPEM Plus**  is a self-contained, powerful ATM90E36 based, Smart Home and Industry Automation, Real-Time, [Mains Power Energy Monitor](https://ditronix.github.io/projects/ipem-plus/What-is-a-Power-Energy-Monitor.html) Board, and Kit. 

### ATM90E32 Variant
An ATM90E32AS version of **IPEM Plus** could be provided, if required.

![IPEM Plus](https://github.com/DitroniX/IPEM-Plus-ESP32-C5-LoRa-LoRaWAN-IoT-Mains-Power-Energy-Monitor/blob/main/Images/IPEM%20Plus%20ESP32-C5%20LoRa%20SX1262%20ATM90E36.png)

### Standalone or Integrated Remote

**IPEM Plus**  has been designed to easily monitor, and offer a flexible interface too, a whole range Mains AC Power installations.

The **IPEM Plus** is a 'standalone board', where its ESP32-C5, interfaces with ESPHome firmware (as an example).. If preferred, you could easily send MQTT messages.  As it is ESP based, it will just power up and work.  No waiting to boot up.

![IPEM Plus Terminal Connections](https://github.com/DitroniX/IPEM-Plus-ESP32-C5-LoRa-LoRaWAN-IoT-Mains-Power-Energy-Monitor/blob/main/Documents/Diagrams/IPEM%20Plus%20-%20Terminal%20Connections.png)

**IPEM Plus** runs locally, or via Home Assistant, Domoticz etc., or via an IoT remote service. 

It is totally down the user as to which option is taken. Firmware is developed for example using Arduino IDE, PlatformIO (VS Code), ESP-IDF or ESPHome. Other local/remote platforms which have been used also include LabVIEW and Zabbix. Using the LoRa integration, MQTT type messages could be integrated locally or remotely. 

Using the [RS485 interface](https://ditronix.github.io/projects/ipem-plus/RS-485.html), messages could also be sent locally over a 'twisted pair', up to typical maximum distance of 1,200 meters (4000 feet). This is ideal for local hard wired installations where multiple **IPEM Plus** boards, and other RS485 devices, could sit on the same multi-point network.

Configuration has been designed to be [flexible](https://ditronix.github.io/projects/ipem-plus/ABC-of-Set-Up-and-Configuration.html) but as easy as possible to implement using the [jumpers](https://ditronix.github.io/projects/ipem-plus/Jumper-Configurations.html).

**Home | Industry | Housing | Educational | Farming | Agriculture | Solar | Energy**

Using its 2.4GHz and 5GHz Wi-Fi, Thread and Zigbee ESP32-C5 radio module, you can use the **IPEM Plus** to connect to a whole range of Smart Monitoring applications and projects.

Extending further, the built-in LoRa radio opens up long range and remote monitoring.

### How does the Power Energy Monitor Work?

A power energy monitor is a device that safely samples the [AC Voltage, and Current flow](https://ditronix.github.io/projects/ipem-plus/What-is-a-Power-Energy-Monitor.html), from one, or more, electrical phases, and from this, derives a range of accurate mains power measurements which can then be used for smart metering, or energy monitoring purposes.

These individual measurements can then be extrapolated into a range of useful real-time data such as total RMS Power, Active, Re-Active Power, Harmonic Power, Power Factor, Phase Angles, Frequency, etc.

This real-time data can then be sent via Wi-Fi, Lora, or RS485, through to IoT Home and Industrial Energy Monitoring systems like [Home Assistant](https://www.home-assistant.io/docs/energy/).

An [ABC Wiki page](https://ditronix.github.io/projects/ipem-plus/ABC-of-Set-Up-and-Configuration.html) has been added, which may also assist with information.

### Voltage and Current Monitoring

Flexible monitgoring of both AC Voltage and AC Current is important for any installation.

The below links go into more detail of these options.

[AC Voltage Monitoring](https://ditronix.github.io/projects/ipem-plus/AC-Mains-Voltage-Sense-Input.html)

[AC Current Monitoring](https://ditronix.github.io/projects/ipem-plus/AC-Current-and-Power-Monitoring.html)


### IPEM Continuity

Following in the footsteps of the original popular [IPEM boards](https://github.com/DitroniX/IPEM-IoT-Power-Energy-Monitor), this **IPEM Plus** is the latest in IoT Mains Energy Monitoring for Home and Industry Automation.

**IPEM Plus** is a self-contained ESP32-C5 based IoT monitoring board. Ideal for local, or remoting, monitoring requirements.

**IPEM Plus** connectivity allows Wi-Fi connections to 2.4GHz or 5GHz, with Bluetooth, Thread and Zigbee.  In addition, you may also use the inbuilt LoRa Radio IoT 850 MHz through to 930 MHz.

**IPEM Plus** is the replacement to the original [IPEM boards](https://github.com/DitroniX/IPEM-IoT-Power-Energy-Monitor)

## [Compare Mains Power IoT Energy Monitors](https://ditronix.net/pages/compare-mains-power-energy-monitors)

## *Preview*
![PREVIEW of IPEM Plus in DIN Enclosure Accessories](https://github.com/DitroniX/IPEM-Plus-ESP32-C5-LoRa-LoRaWAN-IoT-Mains-Power-Energy-Monitor/blob/main/Images/IPEM%20Plus%20in%20DIN%20Enclosure%20(Accessories).png)

## User Interface

**IPEM Plus** has been designed to interface the [Display User Panel](https://github.com/DitroniX/Display-User-Panel-Switches-LEDs-MicroSD)

## Overview

### Built to Reliably Stand-Alone, with Instant Power Up and Low Power

**IPEM Plus** includes the latest upgraded Espressif ESP32-C5, which has all the many features of the ESP32-C6, but with the dual band 2.4 GHz and 5 GHz Wi-fi. Bluetooth, Thread and Zigbee. 

The ESP32-C5 MCU enables the **IPEM Plus** to run as a low power, reliable, self-contained monitoring board.   Ideal for local or remoting monitoring requirements.  Powered from local DC or AC.

### Current Monitoring and Interfaces
Expanding the mains current sensors, either CT Clamps, or Rogowski Current Transformers, maybe connected. This allows for **IPEM Plus** to be used for both lower current Home systems and Industrial or commercial installations, which require higher current monitoring in hundreds of Amps.

![IPEM Plus Current Monitors](https://github.com/DitroniX/IPEM-Plus-ESP32-C5-LoRa-LoRaWAN-IoT-Mains-Power-Energy-Monitor/blob/main/Documents/Diagrams/IPEM%20Plus%20-%20Current%20Monitoring.png)


 - The accurate **[Atmel ATM90E36](https://ww1.microchip.com/downloads/en/DeviceDoc/Atmel-46004-SE-M90E36A-Datasheet.pdf)** is used for Enhanced Poly-Phase High-Performance Wide-Span Energy Metering, with fast SPI data communications to an Espressif **ESP32-C5 MCU**.
 - The board can **safely monitor a range of mains AC circuits**, from Single phase, Split or Dual phase (such as USA), and both types of Three phase, Star and Delta. Full 50 Hz and 60 Hz.
 - An onboard accurate **16bit ADC** allows for monitoring of DC voltages up to 80V.
   
 - The **RS485** port allows interfacing to other local or remote sensors and monitors.
 
 - Accurate **Real Time Clock** DS3231SN, with Battery Backup Option.
   
 - A **galvanically isolated OPTO output** can be used to safely connect or drive a range of external systems or devices.
   
 - Two **expansion ports**, SPI and I2C, facilitate an optional display panel
 
 -  **MicroSD card**, for buffering or logging data.  This is mounted in the display panel.
   
 - The IPEM Plus has been designed to be compact, with an option to fit into a **DIN enclosure**, for cabinet or rack installations.
   
 ### Safety First
As with all our boards, safety is paramount, with AC sensing being from lower voltage inputs, through galvanically isolated mains transformers. Examples are bell transformers. This allows the IPEM Plus to fully safely function at voltages below 20V.  

## AC Monitoring
All AC Mains is safely and galvanically isolated using a low voltage transformer.  Examples are bell transformers.

### Supports AC Monitoring Around The [World](https://en.wikipedia.org/wiki/Mains_electricity_by_country)

-   **Europe and UK** which typically is 230 V @ 50 Hz
    -   With ranges around 216 V to 253 V
    
-   **USA and Canada** which typically is 120 V or 230 V @ 60 Hz
    -   With ranges around 114 V to 126 V

-   **Japan** which typically is 100 V @ 50 Hz or 60 Hz
    -   Eastern Japan is 50 Hz, and Western Japan is 60 Hz
-   **World** typically is 220V-240 V @ 50 Hz

### Where can IPEM Plus be used?

The IPEM  Plus board can be used in a number of projects and installations such as:

-   Homes
    
-   Education
    
-   Offices
    
-   Commercial
    
-   Factories
    
-   Farms
    
-   EV Charging
    
-   Smart Metering
    
-   Greenhouses
    
-   Factories
    
-   Industry
    
-   Solar Farms
    
-   Wind Farms
    
-   Off Grid Systems

- Remote and/or Hill Top Sites


### LoRa Long Range IoT Data Radio Integration

In addition, to compliment the powerful C5 radio, the **IPEM Plus** has an onboard LoRa SX1262 Transceiver Radio. 

This allows **IPEM Plus** to be also used on remote Power Energy Monitoring projects, using the integrated [LoRa and LoRaWan](https://ditronix.github.io/projects/ipem-plus/Lora-Topology-Overview.html) long range wireless network. This includes networks such as [TTN](https://www.thethingsnetwork.org/), [Meshtastic](https://meshtastic.org/), [Helium](https://www.helium.com/iot) and [ChirpStack](https://www.chirpstack.io/).

![Lora Topology Overview](https://github.com/DitroniX/DitroniX/blob/main/Files/DitroniX.net%20Lora%20Topology%20Overview.png)

The LoRa radio module operates from 850 MHz through to 930 MHz, so providing worldwide capability.  This uses the LoRa module E22-900M22S, incorporating the Semtech SX1262.

Example  [bands](https://www.thethingsnetwork.org/docs/lorawan/frequencies-by-country/):

-   AS923 (AS1) band (920-923 MHz) in Japan, Malaysia, Singapore
-   AS923 (AS2) band (915–928 MHz) in Asia
-   AU915 band (915–928 MHz) in South America
-   CN779 band (779-787 MHz) in China
-   EU868 band (863–870 MHz) in Europe
-   IN865 band (865-867 MHz) in India
-   KR920 band (920-923 MHz) in Korea
-   RU864 band (864-870 MHz) in Russia
-   US915 band (902–928 MHz) in North America

### LoRa Long Satellite IoT

The **IPEM Plus** LoRa Wireless includes the expanded Satellite IoT range, enabling direct-to-satellite IoT connectivity, with suitable installation antenna.

![Lora Satellite Overview](https://github.com/DitroniX/DitroniX/blob/main/Files/DitroniX.net%20Lora%20Satellite%20Overview.png)

Suitable circular polarized antenna will be required.

This is really exciting, especially for those who wish to have really remote site monitoring and explore the available technology options.

## **Purchase**

Shop for IPEM Plus boards and check the DitroniX website for kit options, compatible DIN enclosures and display panels. Check the eBay store for current listings.

<p align="center"><a href="https://ditronix.net/"><img src="https://raw.githubusercontent.com/DitroniX/DitroniX/main/Files/DitroniX%20Shop.png" alt="DitroniX Shop" width="49%"></a> <a href="https://www.ebay.co.uk/usr/ditronixuk"><img src="https://raw.githubusercontent.com/DitroniX/DitroniX/main/Files/eBay%20Shop.png" alt="DitroniX eBay Store" width="49%"></a></p>

Note only available on eBay when in stock.

## Updates

-   26-06-30 - IPEM Plus now is stock.
-   26-06-05 - More on order and in production. ETA circa 20th June.
-   26-06-04 - First production came in and pre-orders went stright out. Really pleased with the board.
-   26-05-30 - IPEM Plus fully tested and in production.
-   26-04-14 - Finalising design process this week, in preparation for production.
-   26-04-11 - Lab testing is all but complete and the board is working really well on all fronts.
-   26-04-08 - Pre-Production Boards Arrived and now in Test.
-   26-03-29 - Preview Overview Released
-   26-03-20 - Pre-Production boards in SMT fabrication, for final testing.
-   26-03-15 - Beta Development Complete
-   26-02-15 - In Beta Development 
-   26-02-01 - Project Launched

## Preliminary Information and Spec to follow 

[Feature List Comparison](https://ditronix.net/pages/compare-mains-power-energy-monitors)

## Further information

| Project resources | Community and support |
| --- | --- |
| [Code examples](Code/) for firmware and sketches | [Discussions](https://github.com/DitroniX/IPEM-Plus-ESP32-C5-LoRa-LoRaWAN-IoT-Mains-Power-Energy-Monitor/discussions) for questions and feedback |
| [Datasheets and information](Documents/) for hardware documentation | [Issues](https://github.com/DitroniX/IPEM-Plus-ESP32-C5-LoRa-LoRaWAN-IoT-Mains-Power-Energy-Monitor/issues) for bug reports and fixes |
| [Certification](Documents/Certification/) for project and component records | [Contact DitroniX](https://ditronix.net/contact/) |
| [Project wiki](https://ditronix.github.io/projects/ipem-plus/) for setup and technical guidance | [Other DitroniX projects](https://github.com/DitroniX?tab=repositories) |

[Hackster](https://www.hackster.io/DitroniX) · [X / Twitter](https://twitter.com/DitroniX) · [LinkedIn](https://www.linkedin.com/in/g8puo/) · [Support the STEM projects](https://www.buymeacoffee.com/DitroniX)

**Dave Williams · Maidstone, UK**

Electronics engineer, software developer, R&D support, RF engineering, product certification and testing, and STEM ambassador.

Tags: 	1-3 Phase, 2.4GHz, 3P3W, 3P4W, 5GHz, 90E36, Agriculture, ATM90E36, Board, Delta, Digital Temperature Sensor, DS3231SN, EEPROM, Energy Monitor, ESP32-C5, Farming, Home, Home Assistant, Housing, Industry, IoT, IPEM, LoRa, LoRaWAN, Mains Monitoring, MicroSD, Poly-Phase Metering, Remote Monitoring, RTC, SDK, Smart Home, Smart Industrial, Solar, Star, STEM, SX1262, Thread, TMP102, UART, Wi-Fi 6, Zigbee, 2.4GHz, 5-20V DC Input, 868MHz, ADC, Agriculture, Bluetooth, DIN Enclosure, Display, DS3231SN, Educational, EEPROM, ESP32-C5, IPEM Plus, Expansion Interface, Farming, Inputs, Galvanic Isolated Output, Home Assistant, I2C Interface, Industrial, IoT, IPEM Plus, JST 12W 1mm, JST 6W 1mm, JST SH, LoRa, MicroSD, OLED, Opto Isolator, RadioLib, RGB WS2812, RS485, RS-485, DMX, DMX512, RTC, Solar Farm, SPI Interface, STEM, SX1262, Tactile Button, Thread, Type C, User Panel, Wi-Fi, WS2811, WS2812, Zigbee, Thread

## STEM

**Supporting [STEM Learning](https://www.stem.org.uk/)**

Life is one long exciting learning curve, help others by setting the seed to knowledge.

<p align="center"><a href="https://www.stem.org.uk/"><img src="https://raw.githubusercontent.com/DitroniX/DitroniX/main/Files/STEM%20Learning.png" alt="DitroniX supporting STEM Learning" width="49%"></a> <img src="https://raw.githubusercontent.com/DitroniX/DitroniX/main/Files/STEM%20Ambassadors%20Volunteer.png" alt="STEM Ambassadors Volunteer" width="49%"></p>

[DitroniX Home Assistant and ESPHome documentation](https://ditronix.github.io/projects/home-assistant/)

## Repository folders

- [Code](Code/) — firmware and examples.
- [Documents](Documents/) — schematics, datasheets, guides, diagrams, jumper illustrations and certification.
- [Images](Images/) — product photographs and branding.

The Wiki and documentation website use the shared files in this repository.
