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

## Setup
### Requirements
- USB A to B Cable.
- Power Adapter 12VDC/500mA or external power supply.
- Host computer.

### Instructions
Power on module by plugging in power adapter on jack connector or external supply on the therminal block, multiple DCAN-II modules could be powered thru external supply, consider min/max voltage and power consumption for each module for external power supply.

Connect module to host computer thru USB cable, device must be recognized automatically as serial port -no driver required.

Connect desired channels at DB25 connector and LIN voltage level, please follow Pinout section. Keep in mind that LIN voltage level applies to all channels.

## Commanding Manual

Dracma offers software solutions to control DCAN module such as LabVIEW and DLL files and DCommands as low level serial messages.

### LabVIEW Bundle
Download/Clone [DCAN-II 6767 repo](https://github.com/Dracma-Solutions/DCAN-II-6767-LIN-Module), you can find LabVIEW bundle at VIs folder.

You can choose weather send-received multiple frames at all desired channels using DCAN LIN Monitor.vi or send-received a DCommand (see DCommands section using the USB Terminal.vi. Furthermore, there are several sub-VIs that could be useful to develop LabVIEW projects, refer to readme file on repo for further information.