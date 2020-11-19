# Introduction
This project is an open source pick and place feeder. The idea is to have a relatively cheap machine that very precisely indexes standard feeder tape. It should be able to be fabricated at home with hobbyist tools, or in mass production.

# Industry Standards
There are a number of standard dimensions utilized in pick and place (pnp) machines. These mostly revolve around the tape, as this is the thing that needs to be precisely actuated, so it must be a fairly reliable constant. [Here's a document](https://drive.google.com/file/d/1e4oL62z0AR9AyXvKuzQgTTsrHTRFLdft/view?usp=sharing) laying out most of these metrics.

# Requirements
The feeder must:
* Be able to change slots in the machine/be replaceable
* BOM Cost <0 where Order QTY = 1
* Be able to reliably index accurately enough for 0603 passives
* Interface with OpenPNP
* Accommodate tape thickness up to 0.6mm
* Accommodate tape widths [8mm,12mm,16mm,24mm]
* Accommodate reels up to 360mm diameter and 30.4mm wide
* Be <= 35mm wide
* Indicate (and stop machine operations) when the reel is empty
* Have manual indexing control (buttons on the feeder itself)
* Closed-loop feedback on tape positioning
* Be able to handle tape covering film
* Detect end of tape

# Design Direction
## Motors
In a feeder with the requirements outlined above, only one motor is necessary. It is possible to move the tape and remove the film with just one.

Brushless motors are typically fairly large, relatively expensive to other motor types, and require complex driving circuitry. Steppers are great for precise movement, but are hard to find in a slim profile at a low cost. Also, the precision is useless unless there’s a mechanism to detect skipped steps. DC motors are small and cheap, easy to drive, but generally low power and have no precise movement.

Ultimately the decision was to use DC motors, as the issues with them can both be easily mitigated. The low power can be circumvented with a gearbox. Although this reduces speed, indexing tape speed is far from a bottleneck in this machine, and the tape will only be moving a few millimeters at a time. The precise movement can be achieved by adding an encoder to the feeder wheel that actually moves the tape forward.
The TT style motor is a widely used motor/gearbox combination that is very inexpensive in bulk, fairly small, and high power for its size. In order to avoid expensive and finicky worm or bevel gear systems to allow the motor to lie flat in the feeder, the TT motor is available in a 90 degree configurations.

Driving these is very easy using a simple H-bridge driver. The DRV8838 enables bi-directional control for a DC motor, which is perfect for this application.

## Connectivity
Each of these feeders needs to communicate with OpenPNP in some way. 

### Structure
The computer running OpenPNP will be connected to the motherboard. The motherboard is running a configuration of Marlin that allows for Openpnp to send it commands for feeders, and the motherboard will send the appropriate bytes over an RS-485 bus where all the feeders are attached.

### Components
Feeder floors will come default with a 6 pin IDC connector soldered on, the same as what’s soldered into the feeder port on the motherboard. Both the feeder floor and the feeder board will have an RJ45 connector so they can be connected together using cheap 6” ethernet patch cables.

## Closed-Loop Control
Because DC motors were selected for actuating the tape, there needs to be some sort of feedback to confirm that the tape has in fact moved the correct amount. The way this will be performed is by using a reflective optical sensor. Small slots will be cut into the gear that spins to push the tape forward. The reflective sensor will be mounted beneath these slots, and will be able to determine how many slots have passed by, and therefore how much tape has been actuated.

# Communication Protocol
Below are the different messages that can be sent over RS-485 to the feeders. To avoid having to make Marlin pay attention to the RS-485 port while performing other operations, communication is only ever initiated by the motherboard. 

The first byte sent is the address of the target feeder, and the second byte is the command. Once the feeder has either accomplished the task commanded or encountered an error, it will respond with two bytes as well; the first being the address 0x00 (the motherboard), and the second being an indication of what happened, either a confirmation or an error code. Options for the second byte sent are listed below.

## Motherboard to Feeder
`0b0DXXXXXX = MOVE`

Request to move.

* D = Direction mask, where 1 = forwards
* XXXXXX = Number of pips + 1 (ex. 000000 is one pip, 000010 is 3, MSB)
* Example: 00010110 01000001 Would command feeder at address 22 to move forward two pips.

`0b10000000 = STATE_REQUEST`

Asking Feeder to report state.

## Feeder to Motherboard
If the Motherboard sent a MOVE command, the feeder could respond with either a MOVE, TDS_ERROR, or JAM_ERROR. If the motherboard sent STATE_REQUEST, the feeder could respond with either an OKAY, TDS_ERROR, or JAM_ERROR.

`0b0DXXXXXX = MOVE`

Confirmation of move. Repeats back the command it received if accomplished without error.

* D = Direction mask, where 1 = forwards
* XXXXXX = Number of pips + 1 (ex. 000 is one pip, 010 is 3, MSB)
* Example: 00000000 01000001 Would tell the motherboard that the feeder at address 22 moved forward two pips.

`0b10000001 = OKAY`

Feeder reporting a TDS error.

`0b10000010 = TDS_ERROR`

Feeder reporting a TDS error.

`0b10000011 = JAM_ERROR`

Feeder reporting a jam error.
