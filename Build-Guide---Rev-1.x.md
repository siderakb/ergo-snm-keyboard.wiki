🚧 WIP

This build guide is for the ErgoSNM `Rev 1.x`.

## Parts List

I didn't prepare the PCBA files for `Rev 1.x`, so you need to order the PCB and all the components, and solder them yourself.

Here's a table of parts needed fot the build:
|Items|Qty|Description|
|-|-|-|
|ErgoSNM `Rev 1.x` PCB|2||
|[Pro Micro](https://www.sparkfun.com/products/12587) board|2|Or [Elite-C](https://deskthority.net/wiki/Elite-C), [Next μ](https://github.com/ziteh/next-micro), [RP Micro](https://github.com/ziteh/rp-micro) and other compatible boards. 3.3V version is recommended.|
|1N4148 diode (SOD-123 package)|70|Ghosting elimination diodes. The model number with the `W` suffix usually means SOD-123 package, i.e. 1N4148W.|
|MX style switch|70|Mechanical keyboard switches.|
|PJ-393 8P 3.5mm TRRS connector|2|Used to plug in the TRRS cable to connect the two sides.|
|TL3342 4P tactile switch|2|Aka 5.2*5.2mm push button. Used as the RESET button.|
|2.54mm 1*13P Pin socket|2|*Optional*. Used to connect the Pro Micro board.|
|4.7kΩ resistor (0603 package, 1608 metric)|4|*Optional*. RESET and I2C pull-up resistors.|
|MSK-23D20-T 2P3T switch|2|*Optional*. Battery ON/OFF.|
|JST PH2.0 2P connector|2|*Optional*. Battery connector.|
|Kailh/Gateron MX style hot-swap socket|70|*Optional*.|

## Build Steps
Steps Summary
1. Prepare parts
2. Solder diodes
3. Install Pro Micro board
4. Basic testing
5. Solder key switches and TRRS connectors
6. Complete!

`Rev 1.x` PCB is designed as left and right in one, it can be used as either the left- or right-hand side. Some components have footprints on both sides, you can choose any single side for soldering.

### 1. Prepare Parts
You must prepare all the parts and tools needed.

PCB can order from JLCPCB or PCBWay.

### 2. Solder Diodes
First, solder all the diodes.

Diodes are unidirectional, solder them in the wrong direction will make the keyboard not work, please note which side is anode (+) and which side is cathode (-).

The cathode side is marked by lines on the diodes, and the other side is the anode. On the PCB, there is also a line marked on the cathode side. Please solder each diode respectively according to its polarity mark on the PCB.

### 3. Install Pro Micro Board
In order to check if there are defects in the parts as soon as possible, install the Pro Micro onto the keyboard and testing the keys is the straightforward way.

If you want the Pro Micro removable, then solder the pin sockets on the PCB, so that the Pro Micro can be pluggeg in. If you don't need it to be removable, you can also just solder it to the PCB with pin headers.

Solder RESET button (choose one of the two sides to solder). In general, the Pro Micro already has RESET pull-up resistor, so you do not need to solder `R1`.

### 4. Basic testing

### 5. Solder key switches and TRRS connectors

### 6. Complete!