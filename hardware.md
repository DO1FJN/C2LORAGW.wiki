# C2LoRaGW Hardware

## Breadboard Experiments

![Breadboard](<pictures/01 BreadBoard with 2 SX1268.jpg> "Breadboard arrangement 1")
![Breadboard](<pictures/02 BreadBoard with 2 SX1268.jpg> "Breadboard arrangement 2")

Used 2 low cost SX1268 modules on the same SPI for various tests. Add

`#define SX126X_2_xxx`

for GPIO pin numbers (NSS, BUSY, DIO1), SPI device number and the default frequency offset to add the functionality.


## Prototyp 1 Board (PT01)

![Rendering](pictures/C2LoraGateway.jpg "C2LORAGA Prototype 1 Rendering")

A ready to use 80x50mm PCB *"C2LORAGW"* containing an E22-400M30S (or M33S) and a ESP32-S3 module is available. All spare IO's are
routed to a 2.54mm pin header for adding extensions. This board can be powered by an USB 2A charger or an LiPo / LiIon 1S battery.
To simplify the design this board doesn't contain a charger or power switch (can be added on a separate board).

This PCB is sized to fit into an Hammond or Fisher aluminum case, but also have 4 mounting holes (M3).

![First Board](<pictures/03 C2LORAGW PT01.jpg> "C2LORAGA Prototype 1")

### Issues

ZRXE125 polarity wrong. Part needs to be "upside down" or 180° rotated. An additional capacitor is placed on R11 to
prevent fast switch on/off at the exact trigger voltage.

The 3.3VCC supply drops below APX809S31SA trigger level, if a sudden load happen on 5V rail (turning it on or transmit)
only if the input voltage is in the range between 3.8V - 3.3V (some mV above 3.3V output).

Main TPS63000 is fixed to "power save mode" - not the best decision.

### Sheet and Layout

[Sheet PDF](docs/C2LoRaGW_sheet_PT01.pdf)

[Board Layout](docs/C2LoRaGW_pcbtop_PT01.pdf)

## Full-Duplex Relay-Addon (FDR01)

This addon is in planning stage.

tbd

## Other Optional Hardware

There is "no limit". In the moment I added support for the common MAX98357A I2S audio amplifier and an INMP441 microphone. The
BOOT key acts as a PTT. A ST7789 TFT display can be also used. I plan to put more stuff (touchscreen support) into in so that
for example a LilyGo T-Deck can be used as a handheld radio.

## Hardware Setup

This project utilizes EspressIF IDF toolchain and will compile only on a ESP32-S3 (wroom module) in the moment. This SOC is
fast enough to handle the Codec2 en- and decoding. Besides the SOC there is an module with an SX126x IC needed. In my design
it's a EByte E22-400M30S. This model is equipped with a TCXO so that the frequency is stable and even w/o calibration usable.
Module w/o a TCXO need a calibration because the frequency is very off (I measured 17kHz for my testing modules). Because of
the narrow bandwidth the modules need to be calibrated (max 2.6kHz off). Beside the power regulator(s) and a USB-C plug plus 2
buttons: That's really is it.
