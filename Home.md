# DCAN-II 6767 LIN Module
This module is part of the DCAN-II System, is ideal to simulate master/slave devices on 8 independent channels simultaneously.

## Features
- 8 independent channels.
- Up to 20kbits/s speed.
- LIN voltage range: 6-28V
- Supports 1.x, 2.x and J2602-1 LIN versions.
- USB plug-and-play.
- Can be powered thru 12V adapter or external supply.

## Pinout

![image](https://github.com/Dracma-Solutions/DCAN-II-6767-LIN-Module/assets/167721123/f8d97765-967e-48c3-8348-4b4f36925c44)

| Pin  | Description |
| ------------- | ------------- |
| 1  | LIN1  |
| 2  | LIN2  |
| 3  | LIN3  |
| 4  | LIN4  |
| 5  | LIN5  |
| 6  | LIN6  |
| 7  | LIN7  |
| 8  | LIN8  |
| 17  | GND  |
| 18  | GND  |
| 19  | GND  |
| 20  | GND  |
| 21  | VBATT  |

**NOTE!** Power supply for DCAN device must be 9V-16V and could be plugged in therminal block A (next to jack plug) **DO NOT** plug power supply in the therminal block B (next to LEDs).


![phoenix](https://github.com/Dracma-Solutions/DCAN-II-6767-LIN-Module/assets/167721123/ef5869a2-f6ec-4ed0-aa35-9ee5effd9eba)

## Setup
### Requirements
- USB A to B Cable.
- Power Adapter 12VDC/500mA or external power supply.
- Host computer.

### Instructions
Power on module by plugging in power adapter on jack connector or external supply on the therminal block, multiple DCAN-II modules could be powered thru external supply, consider min/max voltage and power consumption for each module for external power supply.

Connect module to host computer thru USB cable, device must be recognized automatically as serial port -no driver required.

Connect desired channels at DB25 connector and LIN voltage level, please follow Pinout section. Keep in mind that LIN voltage level applies to all channels.

### Serial Port Configuration
Serial port must have basic serial configuration, follow below configuration:

- Baudrate: 9600
- Data bits: 8
- Parity: None
- Flow control: 0
- Termination character not allowed.

## Commanding Manual

Dracma offers software solutions to control DCAN module such as LabVIEW and DLL files and DCommands as low level serial messages.

### DCommands

DCommands are low level command that can be send thru serial port, follow the Serial Port Configuration section to configurate the serial port.

Use **6767_config.json** file or **6767_config(String).json** if you are willing to work with strings. Both files are unde dcommands folder and contain basic frame structure for all operations on the module.

To construct a DCAN frame take the "request" property of the required operation for instance "setBaudRate" so **"05 47 04 1A"** are the first bytes of the frame.

Then take the parameters index of this operation, in this case "baudRateParametersIndex" where first paraemeter is the channel that will be configure, in this example channel 1 and must be read as hexadecimal value, so:

- "channel" byte must be 01h (1d) 

Then take rest of the parameters "bdMSB" that represents first to digits of baudrate value and "bdLSB" the 2 last ones. Baudrate must be read as hexadecimal on bits/s units, in this example channel 1 will be configure to **19200 bits/s** that yields **4B00h**  so:

- "bdMSB" byte must be 4Bh
- "bdLSB" byte must be 00h

Then set those values into frame following the position described on each property, in this case "bdMSB" 4 and "bdLSB" 5 where all positions are 0 based. So frame end up being the following:

- "05 47 04 1A 01 4B 00" all must be read as hexadecimal values so serial frame will be **547041A014B00h**

Once this message was sent, a feedback frmae must be returned, even if this frame is write only, the positive feedback is described under every operation and is constructed like request frame, in this example the positive feedback should be:

- "05 47 04 5A 01 4B 00" all must be read as hexadecimal values so serial frame will be **547045A014B00h**

This confirm that device receive frame correctly, note that service byte (position 3, 0 based) was return plus 40h and baudrate remains on same positions with the value that was set.

Feedback also contains reading data for reading requests such as send-receive LIN frames.

### LabVIEW Bundle
Download/Clone [DCAN-II 6767 repo](https://github.com/Dracma-Solutions/DCAN-II-6767-LIN-Module), you can find LabVIEW bundle at VIs folder and use DCAN LIN Panel.vi to configure LIN parameters and send/recieve LIN frames. Furthermore there are sub-VIs to build custom applications.