# Quick Start

**Attention:** This project is in a very early alpha state. It lacks in some basic features and in documentation.


## Preparation

Because the project is based around the ESP32-S3 (only this µC) the firmware needs only the EspressIf IDF developing environment.
As IDE there are some options, I used Microsoft VS Code. Setup like on EspressIf documentation described. This project uses
other opensource: Codec2 for example and the SemTech sx126x driver. These are already included as components.

## Getting Started

First: READ all available documentation (it is not much). See "documentation" folder.

Get some compatible hardware (currently supported off-the-shelf products: C2LORAGW, Heltec WiFi LoRa V3, LiliGo T_Deck^*)
or build some.

(*) = my T-Deck still not work (Lora32 module fails).

### Flash Precompiled Firmware

1. Download the [ESP32 flashing utility](https://github.com/cpq/esputil).
2. Download the precompiled firmware image (ZIP file with a few binary images)
3. Flash the stuff

tbd

### First Connection

Run the EspressIf monitor or something similar (Putty) to see C2LORAGW boot. After this, it shows a command prompt. Using typed
commands to establish a wifi connection (station mode) or change C2LORA settings, hostname, callsign and so on.

## Custom Targets

### Build Hardware

Get an ESP32-S3 wroom based dev-kit or similar. Connect a SX1262 or SX1268 based Lora module (equipped for UHF!) to it. There is
almost no constrains in pinning the SPI or the additional GPIO pins needed.

### Get Repository

* Install VS code with the EspressIf toolchain + esp-idf (or just the bare EspreeIf stuff)
* Clone the repository from here: https://github.com/DO1FJN/C2LORAGW
* copy one of the provided sdkconfig to "sdkconfig"
* Modify the GPIO and other settings in ./components/boards/breadboard.h or create a new board definition file for your target
* Config the project...  `idf.py menuconfig` (select the proper console for your target)
* Build + flash it... `idf.py flash`

tbd

## Heltec WiFi LoRa V3

tbd

## LilyGo T-Deck

My T-Deck LORA32 module doesn't work (XOSC startup error), so i stalled the development for this for now.

tbd

## Calibration

Because of the narrow bandwidth used a frequency calibration of crystal based LoRa modules is mandatory. The frequency needs to
be within a range of +/- 2.6kHz of the target value. TCXO radio modules are much better and a calibration is not required.

Calibration requires a frequency counter or an similar device to view a carrier in the 70cm band. Start calibration using the
command line:

`c2lora cali 1`

After this command the device transmits a continuous wave (unmodulated carrier). On the terminal the actual used offset value is
shown. Measure the difference between the carrier and the target frequency and add or subtract it from the shown offset. Type
in the new calculated offset:

`c2lora offset <new value>`

After this, the carrier moves to a new position.

**Warning:** Use an antenna or an dummy load while doing this!

A rule of thumb: Cheap crystal based modules have shown an initial offset of +17kHz below the target.

If done, turn of the transmitter with:

`c2lora cali 0`

### Save C2LORA Settings

All settings (frequency, mode, txpower and offset) are saved with the command

`c2lora save`
