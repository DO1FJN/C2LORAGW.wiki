# C2LoRa Wiki

Welcome to the C2LORAGW wiki!

## Overview

This opensource project 'C2LoRaGW' connects LoRa (SemTech SX126x) based radios with internet / ham-net based repeater software.
To transport speech data using low bandwidth / bitrates C2LoRaGW uses only Codec2 within the UDP-RTP datastream.

The datastream used in the internet / ham-net derives from a 2012 project 'HAMdLNK' and uses the same format like my D-Star
proof-of-concept software from this time. A demo software 'DV-RPTR-App' was already developed and is still in use (now with
localaudio using pipewire) to test the UDP link.

On UHF side I defined 10 modes using the lower bandwidth modulations of the LoRa IC: 10,15,20 and 31kHz to transmit with 100%
duty on a frequency within 70cm ham-radio band (430-440MHz in Germany). C2LoRaGW acts as a hotspot transmitting and receiving on
the same frequency half-duplex. There is an option to add a 2nd transceiver to it and build a full duplex relay base station.

Because the fact that not ready-to-use LoRa based radios exist, this project contains also audio in- and output using cheap I2S
modules plus display an simple UI on a TFT or OLED display.

## Quick Start

A (incomplete) quick start guide can be found here: [C2LoRa quick-start](C2LoRa-QuickStart.md)

## What Is C2LoRa?

C2LoRa stands for "Codec2 over LoRa". It utilizes a SemTech SX126x IC (SX1261, SX1262 or SX1268) as a transceiver for
digital speech data. This digital speech data is heavily compressed by an opensource vocoder "Codec2".

## What Is Codec2

Codec2 is a vocoder. Developed by David Rowe, Codec2 is a open source encoder and decoder specialized for human speech.
This algorithm is used to get speech data with only 3.2 down to 0.7 kbit/s (normal phone quality PCM audio: 64kbit/s).

## What Is HAMdLNK

HAMdLNK (ham radio digital voice link) is a protocol definition that adds a subframe definition to a UDP-RTP packet. It's a way
to uses UDP-RTP and pack some more information into it beside the speech data like sender, recipient and much more.

## What Is The 'Gateway'

C2 LoRa Gateway - the name of this project - describes the main function: A C2LoRa reception is forwarded to an IP address and
incoming HAMdLNK packets will be assembled and transmitted. The forwarded IP address can configured as an IPv4 broadcast or IPv6
multicast or as a URL (DNS resolvable name). IP base communication is done using the integrated

In the simplest scenario 2 devices are within the same local LAN. One uses a Gateway configuration, the other is in a 'dongle'
mode. With the 'dongle' device an operator can remotely receive and transmit away from the main station (roof antenna).

## How It Works

C2LoRa defines 10 slightly different modes. All modes in common are the use of a narrowish bandwidth (10-31kHz) and a very low
spreading factor (SF5 o SF6). For this reason the modulation isn't compatible with older SX127x IC's. In all modes speech will
be framed into 480ms long packets (6 or 12 Codec2 frames). These packets are transmitted using the mode-depended parameters. On
air such a packet is roughly as long as the voice (480ms) so that only minimal gaps exists and a transmission is near 100% duty.

The first packet of every transmission contains a tiny header so that the first transmission is between 520-580ms long.

Here is the mode overview: [C2LoRa modes](C2LoRa-Modes.md)

## Hardware

Used hardware, "C2LORAGW" and more [here](hardware.md)

## Firmware

Because the project is based around the ESP32-S3 (only this µC) the firmware needs only the EspressIf IDF developing environment.
As IDE there are some options, I used Microsoft VS Code. Setup like on EspressIf documentation described. This project uses
other opensource: Codec2 for example and the SemTech sx126x driver.
