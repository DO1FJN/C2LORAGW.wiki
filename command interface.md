# Command Interface

## help

Prints a short help message for every command available.

---

## c2lora

All subcommands related to C2LORA. To make changes permanent (after reboot), use subcommand `save`.

### info

A short overview. Prints state, frequency, mode and more.

### freq

Set frequency and shift. Both values are in MHz.Format

`xxx.yyyy -/+x.y`

Shift parameter is optional (zero if not provided).

### mode

C2LORA operating mode. Use number 0 to 9 or the exact mode name as parameter. Examples:

`c2lora mode 8` -or- `c2lora mode 31kHz_2400`

### txpower

transmission power given in dBm. Ranges from -9dBm up to +22dBm for an SX1262/8 w/o PA. Is an PA involved like on the C2LORAGW
hardware (Ebyte E22-400M30S) this range differs. Higher or lower values are simply clipped. Higher value > 14dBm (w/o PA) are
in coarse steps only using SemTech given optimal values to minimize off-band noise.

Example: `c2lora txpower -9` (set power to the minimum)

### receive

Enable or disable the receiver. By default the SX126x is in standby. Only with startup mode "ONAIR" the LoRa module is set to
receiving.

Example: `c2lora receive on` (turn on continuous receiving)

### cali

Enable or disable a unmodulated carrier to calibrate the frequency. On repeater hardware with 2 boards, an additional parameter
is needed to select the module (defaults to '0').

Example: `c2lora cali on` (turn on calibration mode)

This command only works if the module is in standby (not receiving).

### offset

To calibrate the frequency use 'offset' as a value to add. While in calibration mode with a frequency counter or similar attached
enter the difference between measures value and shown frequency.

Example: `c2lora offset -1500`

### save

Save makes all parameters (freq, mode, txpower and offset) permanent.

### retransmit

*for testing*

The last transmission got from a HAMdLNK UDP connection will be send out again.

### reg

*for testing*

Read or modify SX126x internal registers (= memory). The first argument is the memory address, the next numbers are data bytes
(write to this register). W/o data bytes 'reg' will read 32 bytes.

Example: `c2lora reg 0x320`

Result:

`I (1285042) C2LORAcore: register content @0320h:`<br>
`I (1285042) C2LORAcore: 53 58 31 32 36 38 20 56 32 46 20 32 46 30 32 00`<br>
`I (1285042) C2LORAcore: 78 0d da 18 70 1f 74 bb 7a 5f 78 04 94 5a f4 47`<br>
`ASCII: SX1268 V2F 2F02.x...p.t.z_x..Z.G|`

---

## set / get

### info

Prints out some basic information.

### startup

Defines the startup operation mode of this device. Possible modes are:

`OFFLINE | DONGLE | STANDBY | ONAIR | NOWIFI`

Example: `set startup onair` after restart or powering up, the receiver is turned on.

| startup | description |
| ------- | ----------- |
| offline | no wifi nor C2LORA is active after boot |
| dongle  | wifi will be turnd on, but C2LORA is disabled = "couch device" |
| standby | (default) wifi and C2LORA are enable, but C2LORA is not receiving |
| onair   | wifi and C2LORA are enabled, C2LORA is receiving |
| nowifi  | wifi is disabled ("away from home"), but C2LORA is enabled and receiving |


### callsign

Your ham radio callsign or a special station callsign.

Example: `set callsign DO1FJN`

This setting will be transmitted within the first packet.

### recipient

A callsign of a station that is called for. Needed within a routed network (hotspot / relay). Use `CQCQCQ` if not used. Can be
later utilized to control speech message reception (if implemented).

Example: `set recipient CQCQCQ`

This setting will be transmitted within the first packet.

### KoS

Kind-Of-Station. This defines what this device is primary used. Valid values are:

`portable | mobile | station | hotspot | relay`

Default setting is "hotspot".

Example: `set kos portable` this device is carried around and equipped with an battery.

This setting will be transmitted within the first packet.

### areacode

The areacode is part oft the first packet with exceptions: C2LORA modes 0 and 1 will not transmit this information. The area
code can be a letter triplet or 2 letters followed by a number. It should be used for coarse area identification.

In Germany there are area codec number plates...

Example: `set areacode WZ`

### locator

The maidenhead grid square locator of this station. This information is part of the first packet transmitted, but *only* in
C2LORa modes 7 and 9.

Example: `set locator IO91TL` west of London (random picked location)

### hostname

Set the local hostname ("network name") of this device. Used to differentiate between 2 C2LORA devices (in a dongle + hotspot)
configuration. The hostname is also shown as command prompt.

Example: `set hostname atticantenna`

### volume

Set / get the speaker volume. Set requires a value in dB/4 steps. Get shows the volume in dB.

Example: `set volume -12` set the volume to 3dB below the reference value.

### micgain

Set / get the microphone gain. Set requires a value in dB/4 steps. Get shows the volume in dB.

Example: `set micgain 16` set the volume to 4dB above the reference value.

### udptarget

A IPv4 address or a hostname (DNS or servername) of another C2LORA device or an PC / RaspPi with a DV-RPTR-app software. Use the
special value `broadcast` (default) to transmit the all devices within the local network.

Example: `set udptarget LoraGW2.fritz.box` (define a singular target, disables broadcast)

**Warning** using 2 or more C2LORA devices within the same network AND on the same frequency will result in endless loops
(UHF <-> HAMdLNK). Be sure that only one device is active on UHF while the other is configured in dongle mode.

In the case of a pubic IPv4 address or an DynDNS two devices can "connected" (wrong word for UDP-RPT based packets) using the
internet itself...

---

## wifi

### info

Prints out a configuration file on the console.

### mode

Setup the wifi station or access point mode. For now only wifi-station is implemented.

Supported modes (for now): `off | wpa-psk | wpa-enterprise`

Example: `wifi mode wpa-psk`

### ssid

For all modes: Use this to set the "name" of your wifi network. Use quotes if any space character is withing this string.

Example: `wifi ssid "My very poor 2.4GHz Wifi"`

### preshardkey

For WPA-PSK this is the "password" / "secret" for your network. Use quotes if any space character is withing this string.

Example: `wifi presharedkey "This is not a good secret!"`


### username | password | identity

All 3 parameters are used in WPA-Enterprise mode. Use "quoted text" if your username, identity or password contains any space
characters.

Example: `wifi username "John Doe 12"`

### set

Activate changes done with upper commands by restarting wifi.

### enable

Enables (if configured) or disables wifi.

Example: `wifi enable off` turns off wifi till restart or `enable on` command.

---

## free

Print out a memory overview.

## chipinfo

Print out the ESP32-S3 revision and flash size. Additionally the used IDF version.

## restart

Guess what this command will do...

## log_level

Modifies the log level of all (*) or a specific log tag. Log levels are:

`none|error|warn|info|debug|verbose`

Example: `log_level C2LORAcore debug` add debugging message output for "C2LORacore"

Keep in mind that the highest possible log level is defined at compile time: If - for example - the compiled log level is only
"info" there is no way that "debug" messages can appear.

