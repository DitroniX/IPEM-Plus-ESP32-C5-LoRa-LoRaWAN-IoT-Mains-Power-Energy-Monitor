# IPEM PlatformIO examples

PlatformIO project files and examples for this repository.

## Example index

Open the individual example folder containing `platformio.ini`. Read that file for the board, dependencies and serial settings. Build with `pio run`, upload with `pio run -t upload`, and open the monitor with `pio device monitor`. Select the correct port if auto-detection fails.

### Getting started

| Example or folder | What it provides |
| --- | --- |
| [IPEM Plus ESP32-C5 Basic](IPEM%20Plus%20ESP32-C5%20Basic/) | Check basic board initialization, pin assignments and serial output before testing individual peripherals. |

### Metering and calibration

| Example or folder | What it provides |
| --- | --- |
| [ATM90E36 Test](ATM90E36_Test/) | Exercise the named ATM90-series metering chip and inspect its measurements. |
| [FliX Lite Development Code for IPEM Plus](FliX%20Lite%20Development%20Code%20for%20IPEM%20Plus/) | Metering firmware example for this board or chip variant. Follow its own build and calibration notes. |

### Inputs, outputs and I²C peripherals

| Example or folder | What it provides |
| --- | --- |
| [IPEM Plus ESP32-C5 WS2812 RGB](IPEM%20Plus%20ESP32-C5%20WS2812%20RGB/) | Exercise the addressable RGB LED output. |
| [IPEM Plus ESP32-C5 WS2812 RGB Blink](IPEM%20Plus%20ESP32-C5%20WS2812%20RGB%20Blink/) | Exercise the addressable RGB LED output. |

[All code examples](../)
