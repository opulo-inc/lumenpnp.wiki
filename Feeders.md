# Introduction
This project is an open source pick and place feeder. The idea is to have a relatively cheap machine that very precisely indexes standard feeder tape. It should be able to be fabricated at home with hobbyist tools, or in mass production.

# Industry Standards
There are a number of standard dimensions utilized in pick and place (pnp) machines. These mostly revolve around the tape, as this is the thing that needs to be precisely actuated, so it must be a fairly reliable constant. [Here's a document](https://drive.google.com/file/d/1e4oL62z0AR9AyXvKuzQgTTsrHTRFLdft/view?usp=sharing) laying out most of these metrics.

# Requirements
The feeder must:
* Be able to change slots in the machine/be replaceable
* BOM Cost <$50 where Order QTY = 1
* Be able to reliably index accurately enough for 0603 passives
* Interface with OpenPNP
* Accommodate tape thickness up to 0.6mm
* Accommodate tape widths [8mm,12mm,16mm,24mm]
* Accommodate reels up to 360mm diameter and 30.4mm wide
* Be <= 35mm wide
* Have manual indexing control (buttons on the feeder itself)
* Closed-loop feedback on tape positioning
* Be able to handle tape covering film

# Design Direction
## Motors
In a feeder with the requirements outlined above, we chose to use two motors for the indexing and tape peeling processes. Although there are designs that allow both functions to happen with just one motor, we're using two for reliability's sake, and reducing the complexity of printed parts.

Brushless motors are typically fairly large, relatively expensive to other motor types, and require complex driving circuitry. Steppers are great for precise movement, but are hard to find in a slim profile at a low cost. Also, the precision is useless unless there’s a mechanism to detect skipped steps. DC motors are small and cheap, easy to drive, but generally low power and have no precise movement.

Ultimately the decision was to use DC motors, as the issues with them can both be easily mitigated. The low power can be circumvented with a gearbox. Although this reduces speed, indexing tape speed is far from a bottleneck in this machine, and the tape will only be moving a few millimeters at a time. The precise movement can be achieved by adding an encoder to the feeder wheel that actually moves the tape forward.
The TT style motor is a widely used motor/gearbox combination that is very inexpensive in bulk, fairly small, and high power for its size. In order to avoid expensive and finicky worm or bevel gear systems to allow the motor to lie flat in the feeder, the TT motor is available in a 90 degree configurations.

Driving these is very easy using a simple H-bridge driver. The DRV8833 enables bi-directional control for two DC motors, which is perfect for this application.

## Connectivity
Each of these feeders needs to communicate with OpenPNP in some way. 

### Structure
The computer running OpenPNP will be connected to the motherboard. The motherboard is running a configuration of Marlin that allows for Openpnp to send it commands for feeders, and the motherboard will send the appropriate bytes over an RS-485 bus where all the feeders are attached.

### Components
Slots contain a PCB called the Feeder Floor, will come default with a 6 pin IDC connector soldered on, the same as what’s soldered into the feeder port on the motherboard. The feeder floor has a 5-pin spring finger connector which interfaces with 5 plated pads on the feeder PCB. The feeder floor will be configurable with different IDs using a 1Wire EEPROM so that the feeder knows which slot it's in, and therefore which address to listen to.

We had a lot of back and forth about how to tell the feeder what slot it's in. Voltage dividers, EEPROMs, custom single-wire protocols, adding a microcontroller to the slot, etc. This was easily the most discussed part of the project. After a lot of deliberation, we settled on using a 1Wire EEPROM. Here is the reasoning:
Pros:
* It's pretty cheap per part. Not as cheap as using resistors for a voltage divider, but manageable.
* Only one pin is required on the spring finger connector.
* It's expandable, so we can easily support more feeders on the same RS-485 bus, or even store other data in them if we want to.
* All feeder floor boards have the same BOM, which greatly simplifies production.
* It's reliable. Resistor voltage dividers would likely work well with the sufficiently precise resistors, but digital data storage is definitely preferable to analog.

Cons:
* The ID isn't visible inherently by observing the components. This can be mitigated by adding some silkscreen area on the board to write it! It also can be quickly viewed using the LEDs on the feeder.
* This method requires programming. This is acceptable only because 1) it's a one time process that only needs to happen at setup, and 2) it can be done by the feeder, so anyone can do the programming pretty easily.

## Closed-Loop Control
Because DC motors were selected for actuating the tape, there needs to be some sort of feedback to confirm that the tape has in fact moved the correct amount. The way this will be performed is by using a reflective optical sensor. Small slots will be cut into the gear that spins to push the tape forward. The reflective sensor will be mounted beneath these slots, and will be able to determine how many slots have passed by, and therefore how much tape has been actuated.

# Communication Protocol
To avoid making Marlin pay attention to the RS-485 port while performing other operations, communication is only ever initiated by the motherboard. The actual bytes sent back and forth between the feeder and controller are still changing.

A custom feeder type is being developed in OpenPnP for the Index. It will support communicating with feeders over RS-485 through Marlin, and will fit the addressing scheme used in the machine.

