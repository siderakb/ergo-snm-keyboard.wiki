🚧 WIP

This build guide is for the ErgoSNM `Rev 1.x`.

# Parts List
I didn't prepare the PCBA files for `Rev 1.x`, so you need to order the PCB and all the components, and solder them yourself.

Here's a table of parts needed fot the build:
| Items                                                      | Qty | Description                                                                                                                                                                                                |
|------------------------------------------------------------|-----|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| ErgoSNM `Rev 1.x` PCB                                      | 2   |                                                                                                                                                                                                            |
| [Pro Micro](https://www.sparkfun.com/products/12587) board | 2   | Or compatible boards, e.g.  [Elite-C](https://deskthority.net/wiki/Elite-C), [Next μ](https://github.com/ziteh/next-micro) and [RP Micro](https://github.com/ziteh/rp-micro). 3.3V version is recommended. |
| 1N4148 diode (SOD-123 package)                             | 70  | Ghosting elimination diodes. The model number with the `W` suffix usually means SOD-123 package, i.e. 1N4148W.                                                                                             |
| MX style switch                                            | 70  | Mechanical keyboard switches.                                                                                                                                                                              |
| PJ-393 8P 3.5mm TRRS connector                             | 2   | Used to plug in the TRRS cable to connect the two sides.                                                                                                                                                   |
| TL3342 4P push button                                      | 2   | Aka 5.2*5.2mm tactile switch. Used as the RESET button.                                                                                                                                                    |
| 2.54mm 1*13P Pin socket                                    | 2   | Pro Micro board socket. *Optional*.                                                                                                                                                                        |
| 1k\~10kΩ resistor (0603 package, 1608 metric)              | 2   | RESET pull-up resistors. *Optional*.                                                                                                                                                                       |
| 4.7kΩ resistor (0603 package, 1608 metric)                 | 2   | I²C pull-up resistors. *Optional*.                                                                                                                                                                         |
| MSK-23D20-T 2P3T switch                                    | 2   | Battery switch. *Optional*.                                                                                                                                                                                |
| JST PH2.0 2P connector                                     | 2   | Battery connector. *Optional*.                                                                                                                                                                             |
| Kailh/Gateron MX style hot-swap socket                     | 70  | *Optional*.                                                                                                                                                                                                |

# Build Steps
Steps Summary
1. Prepare parts
2. Solder components
3. Mount Pro Micro board
4. Basic test
6. Complete!

`Rev 1.x` PCB is designed as left and right in one, it can be used as either the left- or right-hand side. Some components have footprints on both sides, you can choose any single side for soldering.

## 1. Prepare Parts
You must prepare all the parts and tools needed.

PCB can order from JLCPCB or PCBWay.

## 2. Solder Components
The sequence of soldering is usually determined by the height of the component, lower first. Recommended is:  
1. diodes
2. RESET button
3. resistors
4. hot-swap sockets
5. TRRS connector
6. battery switch
7. battery connector
8. Pro Micro board sockets
9. key switches

First, solder all the diodes. Diodes are unidirectional, solder them in the incorrect direction will make the keyboard not work, please note which side is anode (+) and which side is cathode (-).

The cathode side is marked by lines on the diodes, and the other side is the anode. On the PCB, there is also a line marked on the cathode side. Please solder each diode respectively according to its polarity mark on the PCB.

Next, solder RESET button (choose one of the two sides to solder). In general, the Pro Micro already has RESET pull-up resistor, so you do not need to solder `R1`, if you want to solder `R1`, 1k\~10kΩ should be fine.

If you want to use I²C as the split keyboard transport communication, than you need to solder `R2` and `R3` resistors on either side. If you don't known what that means, don't solder them. Default is not used I²C. For more info about this, please refer to [QMK - Split Keyboard](https://docs.qmk.fm/#/feature_split_keyboard).

Note the direction of placement when solder hot-swap sockets, the incorrect placement will block the hole.

If you want the Pro Micro removable, then solder the pin sockets on the PCB, so that the Pro Micro can be pluggeg in. If you don't need it to be removable, you can also just solder it to the PCB with pin headers.

> Note that the TRRS pin order in `Rev 1.0` is wrong, solder it on the PCB will short VCC and GND.

## 3. Mount Pro Micro Board
Mount Pro Mico onto PCB.

The pin sockets of `Rev 1.0` is 1*13 pins, one more pin than Pro Micro, this is reserved for the battery pins of the board with charging circuit such as [nRFMicro](https://github.com/joric/nrfmicro) or [MDBTMicro](https://github.com/ziteh/mdbt-micro).

If your board is the same as the Pro Micro, only 12 pins on one side, or the topmost (near USB) pins is not the battery pins, align your board with the bottom edge of the socket and install. Also make sure that the 3 pins marked with GND on the PCB match the GND of the board.

For the right hand side, your board need to be mount upside down.

## 4. Basic Test

## 5. Solder Key Switches and TRRS Connectors

## 6. Complete!