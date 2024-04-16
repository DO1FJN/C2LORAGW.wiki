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

tbd


## wifi

tbd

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

